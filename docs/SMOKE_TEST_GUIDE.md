# Smoke Test 流程与 Key 管理指南

> **文档版本**：v1.0 · **更新时间**：2026-12-21 · **适用仓库**：`nvd11/my-higress-svc`
>
> 本文说明 **Post-Deploy Smoke Test（部署后冒烟契约测试）** 的完整流程、本地/CI 运行方式、
> 专用 `smoke` Virtual Key 的管理与轮换，以及与单元测试的边界。
> Virtual Key 的完整真源运维细节另见 [`VIRTUAL_KEY_MANAGEMENT.md`](./VIRTUAL_KEY_MANAGEMENT.md)。

---

## 目录

1. [测试定位：Smoke vs Unit](#1-测试定位smoke-vs-unit)
2. [整体流程图](#2-整体流程图)
3. [Smoke 脚本与断言内容](#3-smoke-脚本与断言内容)
4. [本地 Main PC / 开发机运行](#4-本地-main-pc--开发机运行)
5. [CI/CD 自动 Smoke（GitHub Actions）](#5-cicd-自动-smokegithub-actions)
6. [smoke Key 的管理策略](#6-smoke-key-的管理策略)
7. [创建 / 轮换 / 撤销 smoke Key](#7-创建--轮换--撤销-smoke-key)
8. [故障排查](#8-故障排查)
9. [安全红线与检查清单](#9-安全红线与检查清单)
10. [附录：关键文件与配置索引](#10-附录关键文件与配置索引)

---

## 1. 测试定位：Smoke vs Unit

| 维度 | 单元测试（Go） | Smoke Test（Bash） |
|---|---|---|
| **文件** | `plugins/*/**/*_test.go`、`services/dashboard-api/**/*_test.go` | `scripts/smoke.sh` |
| **工具链** | `go test ./...`（Go 1.26；Wasm 插件可用普通 Go 跑单测） | Bash + `curl` + `jq` |
| **运行时机** | push / PR 阶段，构建镜像之前 | **部署之后**（GitOps 同步完成后） |
| **测试对象** | 代码内部逻辑（鉴权/准入/计费/API handler/修补逻辑） | **真实线上网关的外部 HTTP 契约** |
| **环境依赖** | 无集群依赖，mock/单测夹具 | 真实网关 URL + 有效 Virtual Key + 真实上游模型 |
| **CI 位置** | `wasm-plugin-ci-cd.yml` 的 `test` job；`backend-ci-cd.yml` 的 `test` job | `wasm-plugin-ci-cd.yml` 的 `smoke` job |
| **本地运行** | `CGO_ENABLED=0 go test ./...` | `bash scripts/smoke.sh` |

一句话：**Go 单测守住代码逻辑，Bash smoke 守住线上契约**；Smoke 刻意不碰集群、数据库，只从客户端视角做黑盒验证。

---

## 2. 整体流程图

```mermaid
flowchart TD
    subgraph Dev["本地开发 / 提交"]
        L1["cp .env.example .env<br/>填入 BASE_URL / SMOKE_API_KEY"] --> L2["bash scripts/smoke.sh<br/>(自动加载 repo .env)"]
        L2 --> L3["6 项契约断言<br/>G1 / G1-b / G2 / G5 / G6"]
    end

    subgraph CI["GitHub Actions: wasm-plugin-ci-cd.yml"]
        C1["job1 test<br/>Drift Guard / secret scan / 单测 / WasmPlugin 规格校验"]
        C1 --> C2["job2 build-and-deploy<br/>编译 Wasm / 推 GHCR / 签名 / GitOps 钉 SHA"]
        C2 --> C3["job3 smoke (仅 main + SMOKE_BASE_URL 非空)<br/>env: BASE_URL / SMOKE_API_KEY / EXPECTED_MODELS"]
        C3 --> C4["bash scripts/smoke.sh<br/>等待 ArgoCD 同步就绪 (轮询 /v1/models)"]
    end

    subgraph KS["Key 真源链路"]
        K1["OCI Vault<br/>higress-virtual-keys-json"] --> K2["ExternalSecret<br/>higress-ai-secrets / HIGRESS_VIRTUAL_KEYS_JSON"]
        K2 --> K3["key-sync Job<br/>(ArgoCD PostSync Hook)"]
        K3 --> K4["WasmPlugin/ai-gatekeeper<br/>+ finops-audit<br/>defaultConfig.virtual_keys"]
        K4 --> K5["Envoy 热加载 → 网关鉴权"]
    end

    GH1["GitHub Secret: SMOKE_API_KEY<br/>GitHub Variables: SMOKE_BASE_URL, SMOKE_EXPECTED_MODELS"] --> C3
    ENV1["仓库根 .env (gitignored)<br/>BASE_URL / SMOKE_API_KEY / EXPECTED_MODELS"] --> L2
    K5 --> L2
    K5 --> C4

    C1 --> C2
    C2 -->|"部署/同步"| K4
```

---

## 3. Smoke 脚本与断言内容

脚本：`scripts/smoke.sh`

### 3.1 输入环境变量

| 变量 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `BASE_URL` | ✅ | — | 网关根地址，**不要带 `/v1`**，例如 `https://higress.jppwl.asia` |
| `SMOKE_API_KEY` | ✅ | — | 有效的 Virtual Key（推荐专用 `smoke` key，alias=`smoke`） |
| `EXPECTED_MODELS` | ❌ | `12` | `/v1/models` 期望返回的主名数量，与 `config.yaml` 主名数保持一致 |
| `WAIT_ATTEMPTS` | ❌ | `6` | 等待网关可达的重试次数 |
| `WAIT_INTERVAL` | ❌ | `20` | 每次重试间隔（秒） |
| `SMOKE_ENV_FILE` | ❌ | `$REPO_ROOT/.env` | 指定要加载的 env 文件路径（不存在则直接报错退出） |

### 3.2 自动加载 `.env` 的行为

脚本开头内置轻量 dotenv 加载器：

- 默认读取**仓库根目录 `.env`**（该文件已被 `.gitignore:29` 忽略）；
- **已存在的进程环境变量优先**，不会被 `.env` 覆盖（对齐 `python-dotenv` 的 `override=False`）；
- 支持：`KEY=VALUE`、`export KEY=VALUE`、单/双引号、空行、`#` 注释、未加引号值的行尾 ` #` 注释、CRLF；
- **不执行** `.env` 里的 shell 代码（安全解析）；
- 传了 `SMOKE_ENV_FILE` 但文件不存在 → 立即 `exit 1`。

### 3.3 断言矩阵

| 编号 | 请求 | 期望结果 | 说明 |
|---|---|---|---|
| 就绪探测 | `GET /v1/models`（无 Key，循环直到非 000） | 任意可达状态码 | 等网关/ArgoCD 就绪 |
| **G1** | `POST /v1/chat/completions`（无 Authorization） | `401`，body 含 `unauthorized` | 未带 Key 边缘拒绝，**上游调用次数=0** |
| **G1-b** | 同上 + `Authorization: Bearer sk-forged-key-should-never-pass` | `401`，body 含 `unauthorized` | 伪造 Key 边缘拒绝 |
| **G2** | `POST /v1/chat/completions`（合法 Key + `model: definitely-not-a-model`） | `400`，body 含 `model_not_found` | 未纳管模型边缘拒绝 |
| **G5** | `GET /v1/models`（合法 Key） | `200`；`data` 长度 == `EXPECTED_MODELS`；不包含别名 `kimi` | 本地 `/v1/models` 仅暴露主名 |
| **G6** | `POST /v1/chat/completions`（合法 Key + `model: deepseek-v4.1-flash-1017`，`max_tokens: 8`） | `200` | 真实上游推理链路可用 |

退出码：`0` = 全部通过；非 `0` = 至少一个断言失败。输出末尾会打印 `N 通过 / M 失败`。

> 注意：
> - G6 会真实调用上游模型并产生账单/Tokens，归属使用的是 `SMOKE_API_KEY` 对应的 alias（专属 `smoke` key → `api_key_alias=smoke`）；
> - G2 使用合法 Key 只是为了让请求通过鉴权、进入模型准入分支；它应被 `ai-gatekeeper` 在 400 处拦截，**不会命中上游**。

### 3.4 `.env` 文件兼容性示例

```dotenv
# 仓库根 .env (chmod 600, gitignored)
BASE_URL=https://higress.jppwl.asia
SMOKE_API_KEY=sk-REDACTED-see-OCI-Vault
EXPECTED_MODELS=12
```

---

## 4. 本地 Main PC / 开发机运行

### 4.1 首次准备

```bash
cd /path/to/my-higress-svc
cp .env.example .env
chmod 600 .env
# 编辑 .env，填入真实 BASE_URL 与 SMOKE_API_KEY（见第 6/7 节获取 key）
```

确认 `.env` 不会被 Git 跟踪：

```bash
git check-ignore -v .env   # 预期输出 .gitignore:29:.env
```

### 4.2 一键运行

```bash
bash scripts/smoke.sh
```

不需要先 `source`，脚本会自动加载仓库根 `.env`。

### 4.3 覆盖优先级（三种方式）

```bash
# A) 直接传环境变量（优先级最高，覆盖 .env）
BASE_URL=https://higress.jppwl.asia SMOKE_API_KEY='sk-...' bash scripts/smoke.sh

# B) 使用仓库根 .env（默认）
bash scripts/smoke.sh

# C) 指定仓库外的私有 env 文件
SMOKE_ENV_FILE=~/.config/higress/smoke.env bash scripts/smoke.sh
```

优先级：**进程环境变量 > env 文件值**。如需临时调整断言数量测试：

```bash
EXPECTED_MODELS=99 bash scripts/smoke.sh   # 会覆盖 .env 里的 12，G5 预期失败
```

### 4.4 建议的本地验收标准

```text
▶ 等待网关就绪: https://higress.jppwl.asia
...
──────── 结果: 6 通过 / 0 失败 ────────
smoke_exit=0
```

---

## 5. CI/CD 自动 Smoke（GitHub Actions）

### 5.1 触发与依赖

文件：`.github/workflows/wasm-plugin-ci-cd.yml`

```text
job1 test (push / PR)
   └─ Drift Guard (gen-pricing 重新生成后检查 diff)
   └─ scripts/secret-scan.py
   └─ WasmPlugin 规格校验
   └─ go vet / go test (ai-gatekeeper + finops-audit)
          ↓
job2 build-and-deploy (needs: test)
   └─ 编译 wasm / 推 GHCR / cosign 签名 / GitOps 钉 SHA
          ↓
job3 smoke (needs: build-and-deploy)
   └─ 条件: github.ref == 'refs/heads/main' && vars.SMOKE_BASE_URL != ''
   └─ env: BASE_URL=vars.SMOKE_BASE_URL
           SMOKE_API_KEY=secrets.SMOKE_API_KEY
           EXPECTED_MODELS=vars.SMOKE_EXPECTED_MODELS || '12'
   └─ run: bash scripts/smoke.sh
```

- `smoke` job 只跑在 `main` 分支；PR 只跑 `test`（不推镜像、不碰线上）；
- 如果 `SMOKE_BASE_URL` 为空，`smoke` job 会显示 **skipped**（不是失败）；
- 如果 smoke 失败，说明部署后的线上契约被破坏，需要检查 ArgoCD 同步、WasmPlugin 配置、Virtual Keys 等。

### 5.2 GitHub 仓库配置

仓库 `nvd11/my-higress-svc` → Settings → Secrets and variables → Actions：

| 类型 | 名称 | 说明 / 示例 |
|---|---|---|
| **Variable** | `SMOKE_BASE_URL` | `https://higress.jppwl.asia`（**不带 `/v1`**） |
| **Variable**（可选） | `SMOKE_EXPECTED_MODELS` | `12`（与 `config.yaml` 主名数一致） |
| **Secret** | `SMOKE_API_KEY` | 专用 `smoke` Virtual Key（明文只在 Secret 内） |

CLI 设置（推荐用 stdin 传 Secret，避免进 shell history）：

```bash
cd /path/to/my-higress-svc
gh variable set SMOKE_BASE_URL --body "https://higress.jppwl.asia"
gh variable set SMOKE_EXPECTED_MODELS --body "12"
gh secret set SMOKE_API_KEY < /path/to/secret-key-file
```

### 5.3 手动触发验证

```bash
gh workflow run wasm-plugin-ci-cd.yml --ref main
# 查看运行结果（应看到 Post-Deploy Smoke Test: success）
gh run list --workflow wasm-plugin-ci-cd.yml --limit 3
```

配置正确时，`smoke` job 会把上述 6 项契约断言全部跑一遍（约 15 秒）。

---

## 6. smoke Key 的管理策略

### 6.1 为什么用专用 `smoke` key

- **不污染真实使用者流水**：所有 smoke 请求在 MySQL / Dashboard 里统一显示 `api_key_alias=smoke`，不会混入 Cindy/Yui/Aurora 等真实用户账单；
- **独立生命周期**：可独立轮换 / 撤销 / 限额，不影响任何 Agent / 业务端；
- **最小权限语义**：一把 key 只做外部契约验证，不用于个人/生产业务。

### 6.2 Key 存放在哪些地方

| 位置 | 存什么 | 是否敏感 | 维护方式 |
|---|---|---|---|
| OCI Vault `shared-secrets-vault / higress-virtual-keys-json` | 完整 JSON 映射表（唯一真源） | ✅ 敏感 | 只通过 OCI Console/CLI 创建新 secret version |
| ExternalSecret → K8s Secret `higress-ai-secrets` | `HIGRESS_VIRTUAL_KEYS_JSON`（Base64） | ✅ 敏感 | ESO 自动从 Vault 同步（默认 1h，可 `force-sync`） |
| `WasmPlugin/ai-gatekeeper` & `finops-audit` | `defaultConfig.virtual_keys`（内存鉴权） | ✅ 敏感（仅集群内） | 由 `higress-provider-key-sync` Job 整体替换回填 |
| GitHub Actions `SMOKE_API_KEY` | 仅 `smoke` 这一把 key | ✅ 敏感 | GitHub Secret（写后不可回读，日志自动脱敏） |
| 本地仓库根 `.env` / `SMOKE_ENV_FILE` | `BASE_URL` + `SMOKE_API_KEY` | ✅ 敏感 | 开发者本机文件，`chmod 600`，被 `.gitignore` 忽略 |
| Git 仓库 / 文档 / CI 日志 | **不允许任何真实 key** | ❌ | `scripts/secret-scan.py` 强制扫描阻断 |

> GitHub 上的 `SMOKE_BASE_URL` / `SMOKE_EXPECTED_MODELS` 是非敏感配置，放 **Variable**；`SMOKE_API_KEY` 必须放 **Secret**。
> 本地 `.env` 与 GitHub 使用的是**同一把**专用 `smoke` key；轮换/撤销时要两处同步更新。

### 6.3 真源链路（为什么不能直接改集群）

```text
OCI Vault (higress-virtual-keys-json)
  → ExternalSecret (higress-ai-secrets / HIGRESS_VIRTUAL_KEYS_JSON)
  → key-sync Job (ArgoCD PostSync Hook; JSON Patch add 整体替换)
  → WasmPlugin ai-gatekeeper + finops-audit (defaultConfig.virtual_keys)
  → Higress Controller xDS → Envoy 热加载
```

- 直接改 `wasm-plugin.yaml` → 明文进公开 Git + 被同步覆盖；
- 直接 `kubectl patch` → 下次 key-sync 全量替换后消失；
- 直接改 K8s Secret → ExternalSecret 下次刷新被 Vault 覆盖；
- 必须走 OCI Vault；详细命令见 [`VIRTUAL_KEY_MANAGEMENT.md`](./VIRTUAL_KEY_MANAGEMENT.md)。

### 6.4 Alias 约定

- 当前专用 alias：`smoke`；
- 建议 alias 小写、稳定、可读，例如 `smoke` / `cindy-v2` / `team-xxx`；
- 审计字段：`llm_request_logs.api_key_alias = smoke`、`x-consumer: smoke`；
- 同一把 key 只能对应一个 alias，不要用 `smoke` key 跑真实业务。

---

## 7. 创建 / 轮换 / 撤销 smoke Key

> 完整细节与命令较长，请以 [`VIRTUAL_KEY_MANAGEMENT.md`](./VIRTUAL_KEY_MANAGEMENT.md) 为准；下面是 smoke 专属摘要。

### 7.1 首次创建（已执行过一次）

1. 生成高熵随机 key：`sk-$(openssl rand -hex 24)`（值不打印、不落库）；
2. 在 OCI Vault `shared-secrets-vault / higress-virtual-keys-json` 创建新 secret version，追加 `"<new_sk>": "smoke"`；
3. 刷新 ExternalSecret（等 1h 或 `force-sync`），确认 K8s Secret 中 JSON 数量 +1；
4. 触发 key-sync（ArgoCD 同步或手动重新 apply `key-sync-job.yaml`），确认两个 WasmPlugin 都回读通过且数量 +1；
5. 用新 key 验证 `/v1/models` 200 + 本地/CI smoke 6/6；
6. 写入 GitHub Secret `SMOKE_API_KEY` 与本地 `.env`；
7. 清理临时 key 文件（`shred -u`）。

### 7.2 轮换（不中断 CI/本地）

1. 生成新 key，Vault JSON 中**同时保留旧 key 和新 key**（都映射到 alias `smoke`，或新 key 用 `smoke`、旧 key 暂留到切换完成）；
2. 同步 ExternalSecret + key-sync，确认两个 WasmPlugin 同时包含两把 key；
3. 更新 GitHub Secret `SMOKE_API_KEY`、本地 `.env`；
4. 用新 key 跑一次 smoke（6/6）；
5. 从 Vault JSON 删除旧 key，再次同步，验证旧 key 返回 401；
6. 更新后检查 CI 的 `gh run list` 或触发一次 `workflow_dispatch` 确认 smoke job 成功。

### 7.3 撤销 / 泄露应急

1. 立刻在 OCI Vault 删除该 key 条目（新 secret version）；
2. `force-sync` ExternalSecret → 运行 key-sync（或 ArgoCD sync），确认两个 WasmPlugin 数量 -1；
3. 验证旧 key 请求返回 `401 unauthorized`；
4. 同步更新 GitHub Secret `SMOKE_API_KEY` 与本地 `.env`（如仍在使用）；
5. 审计泄露范围：检查仓库是否被提交（`git log -S` / `secret-scan.py`），必要时重新评估其他 key 是否需要轮换。

### 7.4 校验命令（不输出明文）

```bash
# Vault / K8s Secret 数量
kubectl -n higress-system get secret higress-ai-secrets \
  -o jsonpath='{.data.HIGRESS_VIRTUAL_KEYS_JSON}' | base64 -d \
  | python3 -c 'import json,sys; d=json.load(sys.stdin); print("count:", len(d), "smoke:", sum(1 for v in d.values() if v=="smoke"))'

# 两个插件回填数量 + alias 列表
for p in ai-gatekeeper finops-audit; do
  kubectl -n higress-system get wasmplugin "$p" \
    -o go-template='{{.metadata.name}}: count={{len .spec.defaultConfig.virtual_keys}} aliases={{range $k,$v := .spec.defaultConfig.virtual_keys}}{{$v}} {{end}}{{"\n"}}'
done

# 新 key 是否生效（用 .env 自动加载）
bash scripts/smoke.sh
```

---

## 8. 故障排查

| 现象 | 可能原因 | 处理 |
|---|---|---|
| smoke job 一直 **skipped** | 仓库 Variable `SMOKE_BASE_URL` 未设置；或不是 `main` 分支 | 设置 `SMOKE_BASE_URL=https://higress.jppwl.asia`；`workflow_dispatch` 需在 main 上 |
| 本地报 `BASE_URL 未设置` | 根 `.env` 不存在 / 文件名不对 / 未复制 `.env.example` | `cp .env.example .env`，确认在仓库根执行脚本；或用 `SMOKE_ENV_FILE` 指定 |
| 本地报 `SMOKE_API_KEY 未设置` | `.env` 里没有该行 / key 被环境变量空值覆盖 | 检查组名与值；用 `grep -c '^SMOKE_API_KEY=' .env`（不要打印值） |
| **G1/G1-b/G2 失败** | 网关 404/5xx、路由/Ingress/WasmPlugin 异常、Key 配置漂移 | 检查网关 `/v1/models` 可达性、ArgoCD `higress-svc` 状态、WasmPlugin 镜像/配置；查看 gateway 日志 |
| **G5 失败（长度不对）** | `EXPECTED_MODELS` 与 `config.yaml` 当前主名数不一致 | 同步更新 `.env` 的 `EXPECTED_MODELS` 与 GitHub Variable `SMOKE_EXPECTED_MODELS` |
| **G5 出现别名 `kimi`** | `ai-gatekeeper` 未按 `canonical_models` 返回，或错误命中了旧网关 | 检查 WasmPlugin 镜像是否最新、`models_gen.go` 主名列表是否正确 |
| **G6 失败 401** | `SMOKE_API_KEY` 不在 `ai-gatekeeper.virtual_keys` | 检查 Vault→ExternalSecret→key-sync 链路是否完成；确认两个插件数量 |
| **G6 失败 4xx/5xx** | 上游模型渠道异常 / 模型已下线 / `config.yaml` 中 `deepseek-v4.1-flash-1017` 被移除 | 检查 `config.yaml`、上游 A6 状态；必要时调整 smoke 使用的模型名（需同步文档） |
| **G6 超时** | 上游慢 / 等待时间不足 / 网关未就绪 | 增加 `WAIT_ATTEMPTS`；检查 `higress-gateway` 与上游连通性 |
| key 刚加完后过一会失效 | 有人绕过真源直接改集群，被 ExternalSecret/key-sync 覆盖 | 按 `VIRTUAL_KEY_MANAGEMENT.md` 走 OCI Vault 真源 |
| 本地 `.env` 生效但 CI 仍 401 | GitHub Secret `SMOKE_API_KEY` 还是旧 key | 更新 GitHub Secret（`gh secret set`）；本地 `.env` 与 GitHub 同步轮换 |

### 常用只读诊断

```bash
# 网关外部探针
curl -s -o /dev/null -w 'no_key=%{http_code}\n' https://higress.jppwl.asia/v1/models
curl -s -o /dev/null -w 'models=%{http_code}\n' -H "Authorization: Bearer $SMOKE_API_KEY" https://higress.jppwl.asia/v1/models

# CI 最近运行
gh run list --workflow wasm-plugin-ci-cd.yml --limit 5

# ArgoCD 应用状态（在 ArgoCD 控制面）
kubectl -n argocd get app higress-svc higress-dashboard-backend
```

---

## 9. 安全红线与检查清单

### 9.1 安全红线

1. **真实 key 永不进 Git / 文档 / CI 日志 / 聊天**；仓库只允许 `.env.example` 占位符；
2. `.env` 必须在 `.gitignore` 内且权限 `600`；**严禁 `git add -f .env`**；
3. GitHub `SMOKE_API_KEY` 只放 Secret，不放 Variable；日志会自动脱敏，但不要主动打印；
4. 专用 `smoke` key 不复用于真实业务；泄露立即按 7.3 撤销并轮换；
5. `scripts/secret-scan.py` 必须保持通过；不要在文件里用占位符白名单绕过真实密钥检测；
6. 临时 key/JSON 文件用 `umask 077`、`chmod 600`，用完 `shred -u` 或删除。

### 9.2 上线/变更检查清单

- [ ] OCI Vault `higress-virtual-keys-json` 新 secret version 为 `ACTIVE`，JSON 合法且 alias 唯一
- [ ] ExternalSecret 刷新成功，K8s Secret `HIGRESS_VIRTUAL_KEYS_JSON` 数量已更新
- [ ] `higress-provider-key-sync` Job 成功，`ai-gatekeeper` 与 `finops-audit` 回读校验数量一致
- [ ] 本地 `bash scripts/smoke.sh` 6/6 通过（自动加载 `.env`）
- [ ] GitHub Variables/Secret 已同步：`SMOKE_BASE_URL`、`SMOKE_EXPECTED_MODELS`、`SMOKE_API_KEY`
- [ ] CI `Post-Deploy Smoke Test` 状态 = success（不是 skipped）
- [ ] 审计记录里 `api_key_alias = smoke`
- [ ] 临时敏感文件已清理；`python3 scripts/secret-scan.py` 通过

---

## 10. 附录：关键文件与配置索引

| 文件 / 配置 | 作用 |
|---|---|
| `scripts/smoke.sh` | 冒烟脚本：内置 dotenv 加载、就绪等待、6 项契约断言 |
| `.env.example` | 本地 `.env` 模板（占位符，不含真实值） |
| `.gitignore` | 忽略 `.env` 等本地敏感文件 |
| `.github/workflows/wasm-plugin-ci-cd.yml` | `test` → `build-and-deploy` → `smoke` 流水线；读取 `vars.SMOKE_*` / `secrets.SMOKE_API_KEY` |
| `docs/VIRTUAL_KEY_MANAGEMENT.md` | Virtual Key 完整 SOP（创建/轮换/撤销/排障） |
| `secrets.yaml` | ExternalSecret `higress-ai-secrets`（`HIGRESS_VIRTUAL_KEYS_JSON` ↔ Vault `higress-virtual-keys-json`） |
| `key-sync-job.yaml` | ArgoCD PostSync Hook：回填 `virtual_keys` + 回读校验 |
| `wasm-plugin.yaml` | 两个 WasmPlugin 定义（`virtual_keys: {}` 占位；`ai-gatekeeper` FAIL_CLOSE） |
| `plugins/ai-gatekeeper/main.go` | Bearer 鉴权、模型准入、`x-consumer` 注入 |
| `config.yaml` | 模型清单唯一真源（决定 `/v1/models` 主名数与 smoke G6 可用模型） |
| GitHub Variables | `SMOKE_BASE_URL`、`SMOKE_EXPECTED_MODELS` |
| GitHub Secret | `SMOKE_API_KEY`（专用 `smoke` Virtual Key） |

---

*本文档随 smoke 脚本、CI workflow 与 Virtual Key 管理流程同步维护。*

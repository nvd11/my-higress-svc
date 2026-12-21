# Virtual Key 管理指南（创建 / 轮换 / 撤销 / 排障）

> **文档版本**：v1.0 · **更新时间**：2026-12-21 · **适用仓库**：`nvd11/my-higress-svc`
>
> 本文是 Higress AI Gateway **Virtual Key（客户端访问网关的 `sk-...` 凭证）** 的唯一操作手册。
> 所有新增、轮换、撤销操作都必须走本文的 **OCI Vault → ExternalSecret → key-sync Job → WasmPlugin** 链路；
> 严禁把明文 Key 写进 Git、WasmPlugin 清单、脚本、文档或聊天记录。

---

## 目录

1. [它是什么：数据模型与真源链路](#1-它是什么数据模型与真源链路)
2. [为什么不能直接改 WasmPlugin / K8s Secret](#2-为什么不能直接改-wasmplugin--k8s-secret)
3. [前置条件与权限](#3-前置条件与权限)
4. [创建新的 Virtual Key（标准 SOP）](#4-创建新的-virtual-key标准-sop)
5. [验证新 Key 是否生效](#5-验证新-key-是否生效)
6. [轮换与撤销](#6-轮换与撤销)
7. [客户端配置（GitHub Actions / 本机）](#7-客户端配置github-actions--本机)
8. [常见故障排查](#8-常见故障排查)
9. [安全红线与审计要求](#9-安全红线与审计要求)
10. [附录：相关文件与字段索引](#10-附录相关文件与字段索引)

---

## 1. 它是什么：数据模型与真源链路

### 1.1 鉴权数据模型

Virtual Key 是一张 **`key → alias`** 的字符串映射表（JSON Object）：

```json
{
  "sk-<随机Key1>": "cindy-v2",
  "sk-<随机Key2>": "yui-v2",
  "sk-<随机Key3>": "smoke"
}
```

- **key**：客户端放在 `Authorization: Bearer <key>` 或 `x-api-key` 中的随机密钥；
- **alias**：消费者别名，鉴权通过后由 `ai-gatekeeper` 注入 `x-consumer: <alias>`，
  最终写入 MySQL `llm_request_logs.api_key_alias`，用于 FinOps 计费与大屏审计；
- 线上同一把 key 只应映射唯一 alias；建议一把 key 对应一个明确的使用方（个人 / 服务 / CI）。

### 1.2 唯一真源与同步链路

```mermaid
flowchart TD
    A["OCI Vault<br/>shared-secrets-vault / higress-virtual-keys-json<br/>(JSON 映射表, 唯一真源)"] --> B["ExternalSecret higress-ai-secrets<br/>refreshInterval: 1h<br/>(oci-litellm-vault-store)"]
    B --> C["K8s Secret higress-system/higress-ai-secrets<br/>data.HIGRESS_VIRTUAL_KEYS_JSON"]
    C --> D["Job higress-provider-key-sync<br/>(ArgoCD PostSync Hook)"]
    D -->|"JSON Patch: add 整体替换"| E["WasmPlugin/ai-gatekeeper<br/>spec.defaultConfig.virtual_keys"]
    D -->|"JSON Patch: add 整体替换"| F["WasmPlugin/finops-audit<br/>spec.defaultConfig.virtual_keys"]
    E --> G["Higress Controller 监听 CRD<br/>xDS 下发配置"]
    F --> G
    G --> H["Envoy 热加载 Wasm 插件<br/>(不重启 gateway Pod)"]
    H --> I["ai-gatekeeper parseConfig()<br/>重建内存 VirtualKeys map"]
    I --> J["请求 Bearer <key> → 命中 map<br/>注入 x-consumer: <alias> → 放行"]
```

关键事实：

| 组件 | 位置 / 名称 | 作用 |
|---|---|---|
| **真源 Secret** | OCI Vault `shared-secrets-vault / higress-virtual-keys-json` | 保存完整 JSON 映射表，唯一可以人工修改的源 |
| **ExternalSecret** | `secrets.yaml` → `higress-system/higress-ai-secrets` | 每 `1h` 轮询 Vault，同步到 K8s Secret 的 `HIGRESS_VIRTUAL_KEYS_JSON` 键 |
| **key-sync Job** | `key-sync-job.yaml` → `higress-provider-key-sync` | ArgoCD PostSync Hook；读取 K8s Secret 并用 JSON Patch `add`（整体替换）写入两个 WasmPlugin |
| **门卫插件** | `plugins/ai-gatekeeper`（priority `900`，`FAIL_CLOSE`） | 实际鉴权点：校验 Bearer Key，失败返回 401，成功注入 `x-consumer` |
| **审计插件** | `plugins/finops-audit`（priority `90`，`FAIL_OPEN`） | 旁路审计/计量；`virtual_keys` 保持同步，兼容旧鉴权兜底逻辑 |
| **WasmPlugin 清单** | `wasm-plugin.yaml` 中 `virtual_keys: {}` | 仅占位，**严禁写明文**；真实值由 key-sync Job 在运行时 patch |

> 当前已被 ArgoCD `ignoreDifferences` 忽略的字段：
> `WasmPlugin/ai-gatekeeper` 的 `/spec/defaultConfig/virtual_keys` 与 `upstream_keys`，
> `WasmPlugin/finops-audit` 的 `/spec/defaultConfig/virtual_keys`。
> 这是为了避免 ArgoCD selfHeal 把运行时回填的钥匙清空导致全站 401。

---

## 2. 为什么不能直接改 WasmPlugin / K8s Secret

| 做法 | 后果 |
|---|---|
| ❌ 直接改 `wasm-plugin.yaml` 里的 `virtual_keys` | 明文进入公开 Git 仓库 → 密钥泄露；且与真源不一致，下次同步会被覆盖 |
| ❌ 直接 `kubectl patch wasmplugin` 写一把新 key | 集群暂时生效但 Vault / K8s Secret 没有记录；下次 key-sync 全量替换后 key 消失；无法审计/轮换 |
| ❌ 直接改 K8s Secret `higress-ai-secrets` | ExternalSecret 下一次轮询（≤1h）会用 Vault 内容覆盖回去 |
| ✅ 在 OCI Vault 更新 JSON → 刷新 ExternalSecret → 跑 key-sync Job | 真源唯一、可回滚、可审计，且无需重启网关 |

---

## 3. 前置条件与权限

执行前确认：

- [ ] 有 OCI 控制台 / OCI CLI 权限修改 `shared-secrets-vault` 的 `higress-virtual-keys-json` secret version；
  - 本机 CLI 凭证：`~/.oci/config` + 对应 API private key（如 `alice-sa.pem`）；
  - 若 API key 的 policy 没有 Vault 写权限，改用 OCI Console 创建新 secret version。
- [ ] 有 `higress-system` 命名空间的 `kubectl` 权限（读取 Secret / patch WasmPlugin / 执行 Job）；
- [ ] 有 ArgoCD `higress-svc` 应用的同步权限（或可直接 apply `key-sync-job.yaml`）；
- [ ] 如果要让 CI 自动跑 smoke：有 GitHub 仓库 `nvd11/my-higress-svc` 的 Variables / Secrets 写权限。

> **环境提示**：本文命令中的 `kubectl` 默认指向业务集群 `tencent-dp1-cluster`（`higress-system` 所在集群）。
> 如果从 Main PC 远程操作，请确保 kubeconfig 已指向该集群，或通过约定的跳板机执行。

---

## 4. 创建新的 Virtual Key（标准 SOP）

下面以创建一把给 CI 冒烟测试专用的 **`smoke`** key 为例（其它用途替换 alias 即可）。

### Step 0 · 选择 alias 并确认不重复

- alias 建议使用小写字母、数字、连字符：如 `smoke`、`cindy-v2`、`team-xxx`；
- 先确认当前没有同名 alias（只输出 alias，不输出 key 明文）：

```bash
kubectl -n higress-system get wasmplugin ai-gatekeeper \
  -o go-template='{{range $k,$v := .spec.defaultConfig.virtual_keys}}{{$v}}{{"\n"}}{{end}}' | sort
```

### Step 1 · 生成高熵随机 Key

```bash
umask 077
NEW_KEY="sk-$(openssl rand -hex 24)"
printf '%s' "$NEW_KEY" > /tmp/higress-new-key.txt
chmod 600 /tmp/higress-new-key.txt
echo "new key length: ${#NEW_KEY} (value hidden)"
```

要求：

- 长度 ≥ 20 个字符（建议 `sk-` + 48 位 hex）；
- **key 字面量中不要包含 `smoke` / `example` / `redacted` 等占位词**；
  避免以后如果被误写入仓库时命中 `scripts/secret-scan.py` 的白名单而被放过；
- 不要把 `$NEW_KEY` 打印到 CI 日志、聊天或 Git 中。

### Step 2 · 读取当前 Vault 内容并追加映射

先在 OCI Console 或 CLI 中找到 `higress-virtual-keys-json` 的 **Secret OCID**（`<SECRET_OCID>`）。
以下以 OCI CLI 为例（无 CLI 写权限时可直接在 Console 中编辑 secret 内容并保存为新版本）：

```bash
umask 077
export SECRET_OCID='ocid1.vaultsecret.oc1....'   # 替换为实际 OCID

# 1) 读取当前最新版本内容（Base64 解码）
oci vault secret get --secret-id "$SECRET_OCID" \
  --query 'data.content.content' --raw-output \
  | base64 -d > /tmp/higress-virtual-keys.json

# 2) 备份并校验当前内容是合法 JSON
cp /tmp/higress-virtual-keys.json /tmp/higress-virtual-keys.bak.json
python3 - <<'PY'
import json
d = json.load(open('/tmp/higress-virtual-keys.json'))
assert isinstance(d, dict) and all(isinstance(k, str) and isinstance(v, str) for k, v in d.items())
assert len({v for v in d.values()}) == len(d.values()), 'alias must be unique'
print('existing key count:', len(d))
PY
```

追加新映射（保持所有旧条目不变）：

```bash
python3 - "$(cat /tmp/higress-new-key.txt)" <<'PY'
import json, sys
new_key = sys.argv[1]
path = '/tmp/higress-virtual-keys.json'
d = json.load(open(path))
assert new_key not in d, 'key already exists'
d[new_key] = 'smoke'   # ← 这里改成新 alias
# 确认 alias 不冲突（如需严格唯一）
assert sum(1 for v in d.values() if v == 'smoke') == 1, 'alias already used'
json.dump(d, open('/tmp/higress-virtual-keys.new.json', 'w'), ensure_ascii=False, indent=2)
print('new key count:', len(d))
PY
```

把新 JSON 作为**新的 secret version** 写回 OCI Vault（保留旧版本天然可回滚）：

```bash
# `content` 必须是 base64 字符串
B64="$(base64 -w0 /tmp/higress-virtual-keys.new.json)"
oci vault secret update --secret-id "$SECRET_OCID" \
  --secret-content "{\"content\":\"${B64}\",\"contentType\":\"BASE64\",\"stage\":\"CURRENT\"}"
```

**OCI Console 等价操作**：Vault → `shared-secrets-vault` → `higress-virtual-keys-json` →
创建新 secret version → 粘贴完整 JSON（就是完整映射表，不是只填新 key）→ 保存。
等待状态变为 `ACTIVE`。

> ⚠️ 改动后立即清理临时文件中的明文 key：
> `rm -f /tmp/higress-new-key.txt /tmp/higress-virtual-keys.new.json`
> （保留加密/权限 600 的临时 JSON 直到下一步校验完成即可；不要提交到仓库）

### Step 3 · 刷新 ExternalSecret 并校验 K8s Secret

ExternalSecret `refreshInterval` 为 **1 小时**；如果要立即生效，给它打 `force-sync` 注解：

```bash
kubectl -n higress-system annotate externalsecret higress-ai-secrets \
  "force-sync=$(date +%s)" --overwrite
```

等待几秒后校验 K8s Secret 已拿到最新映射表（只检查结构/数量，不打印明文）：

```bash
kubectl -n higress-system get secret higress-ai-secrets \
  -o jsonpath='{.data.HIGRESS_VIRTUAL_KEYS_JSON}' | base64 -d \
  | python3 -c 'import json,sys; d=json.load(sys.stdin); print("k8s secret key count:", len(d)); print("alias smoke:", sum(1 for v in d.values() if v=="smoke"))'
```

若数量未更新：

```bash
kubectl -n higress-system describe externalsecret higress-ai-secrets | tail -30
kubectl -n external-secrets logs deploy/external-secrets --tail=50 2>/dev/null || true
```

> 注意：ExternalSecret 引用的 `remoteRef.key` 必须在 Vault 中存在；否则应用会 Degraded。

### Step 4 · 运行 key-sync Job 回填两个 WasmPlugin

key-sync Job 是 ArgoCD `PostSync` Hook，**不会因为 Vault 变化自动运行**，需触发一次。

#### 方式 A（推荐）：让 ArgoCD 同步 `higress-svc`

在 ArgoCD UI 点 `higress-svc` → Refresh → Sync，或使用 CLI / 注解触发。
同步完成后 PostSync hook 会自动重建并运行 `higress-provider-key-sync`，日志确认回读校验通过。

#### 方式 B（手动执行）：重新 apply Job

```bash
kubectl -n higress-system delete job higress-provider-key-sync --ignore-not-found
kubectl apply -f key-sync-job.yaml
kubectl -n higress-system wait --for=condition=complete job/higress-provider-key-sync --timeout=120s
kubectl -n higress-system logs job/higress-provider-key-sync | tail -20
```

预期日志片段：

```text
WasmPlugin/ai-gatekeeper virtual_keys updated
WasmPlugin/finops-audit virtual_keys updated
WasmPlugin/ai-gatekeeper virtual_keys 回读校验通过 (N 把钥匙)
WasmPlugin/finops-audit virtual_keys 回读校验通过 (N 把钥匙)
```

校验两个插件的 map 已更新（数量应为原数量 +1；只看数量与 alias，不输出 key）：

```bash
for p in ai-gatekeeper finops-audit; do
  n=$(kubectl -n higress-system get wasmplugin "$p" \
    -o go-template='{{len .spec.defaultConfig.virtual_keys}}')
  aliases=$(kubectl -n higress-system get wasmplugin "$p" \
    -o go-template='{{range $k,$v := .spec.defaultConfig.virtual_keys}}{{$v}} {{end}}')
  echo "$p: count=$n aliases=$aliases"
done
```

两个插件的 `count` 必须一致（每次 key-sync 都是**整体替换**，不是 merge，撤销的 key 不会残留）。

### Step 5 · 等网关热加载

`WasmPlugin` 更新后由 Higress Controller 通过 xDS 下发给 Envoy，通常秒级生效，**不需要重启 `higress-gateway` Pod**。
如果迟迟不生效可检查：

```bash
kubectl -n higress-system logs deploy/higress-gateway --tail=50
kubectl -n higress-system get wasmplugin ai-gatekeeper -o jsonpath='{.spec.url}{"\n"}'
```

---

## 5. 验证新 Key 是否生效

### 5.1 用新 key 直接探测

```bash
curl -sS -o /tmp/models.out -w 'HTTP %{http_code}\n' \
  -H "Authorization: Bearer $(cat /tmp/higress-new-key.txt)" \
  https://higress.jppwl.asia/v1/models
python3 - <<'PY'
import json
d = json.load(open('/tmp/models.out'))
print('models:', len(d.get('data', [])))
PY
```

预期：`HTTP 200`，`models: 12`（与 `config.yaml` 当前主名数一致）。

### 5.2 错误场景对比

```bash
# 无 Key → 401
curl -s -o /dev/null -w 'no_key=%{http_code}\n' https://higress.jppwl.asia/v1/models

# 伪造 Key → 401（code=unauthorized）
curl -s -o /dev/null -w 'bad_key=%{http_code}\n' \
  -H 'Authorization: Bearer sk-forged-key-should-never-pass' \
  https://higress.jppwl.asia/v1/models

# 合法 Key + 未纳管模型 → 400 model_not_found
curl -s -o /dev/null -w 'bad_model=%{http_code}\n' \
  -H "Authorization: Bearer $(cat /tmp/higress-new-key.txt)" \
  -H 'Content-Type: application/json' \
  -d '{"model":"definitely-not-a-model","messages":[{"role":"user","content":"ping"}]}' \
  https://higress.jppwl.asia/v1/chat/completions
```

### 5.3 跑官方冒烟脚本

```bash
cd /path/to/my-higress-svc
BASE_URL=https://higress.jppwl.asia \
SMOKE_API_KEY="$(cat /tmp/higress-new-key.txt)" \
bash scripts/smoke.sh
```

预期：`6 通过 / 0 失败`（G1 / G1-b / G2 / G5 / G6 全绿）。

### 5.4 审计别名验证

发一次真实调用后查看 MySQL 账本 / Dashboard 大屏，或直接查日志接口：

- `api_key_alias` 应为新 alias（如 `smoke`）；
- `model_requested` / `model_used` / `provider` / `token` / `cost` 正常落库。

### 5.5 清理临时敏感文件

```bash
shred -u /tmp/higress-new-key.txt 2>/dev/null || rm -f /tmp/higress-new-key.txt
rm -f /tmp/higress-virtual-keys.json /tmp/higress-virtual-keys.new.json /tmp/models.out
```

---

## 6. 轮换与撤销

### 6.1 轮换（不中断业务）

目标：旧 key 失效前给客户端足够切换时间，可用零中断流程：

1. 按第 4 节生成 `NEW_KEY`，在 Vault JSON 中**保留旧 key**、追加 `NEW_KEY` → 同一 alias（或新 alias）；
2. 执行步骤 3-4 同步，确认两个 WasmPlugin 同时有新旧两把 key（count 原 +1）；
3. 把新 key 下发给对应客户端 / 更新 GitHub Secret / 本机 env；
4. 观察审计流水确认新 key 已被使用；
5. 从 Vault JSON 中**删除旧 key**，再次同步（步骤 3-4）；
6. 验证旧 key 返回 401，新 key 返回 200。

### 6.2 撤销 / 吊销

1. 从 OCI Vault `higress-virtual-keys-json` 中删除该 key 条目（创建新 secret version）；
2. 刷新 ExternalSecret + 运行 key-sync Job；
3. 验证两个 WasmPlugin 的 `count` 减少 1，且旧 key `Authorization` 请求返回 401；
4. 如果是 GitHub `SMOKE_API_KEY` / 本机 `smoke.env` 使用中，记得同时更换对应 Secret / env 文件。

> key-sync Job 使用 JSON Patch 的 `add` 整体替换 `virtual_keys`，
> 因此**删除条目后不会残留旧 key**；切勿改成 merge patch。

---

## 7. 客户端配置（GitHub Actions / 本机）

### 7.1 GitHub Actions（自动 Post-Deploy Smoke）

仓库 `nvd11/my-higress-svc` → **Settings → Secrets and variables → Actions**：

| 类型 | 名称 | 值 |
|---|---|---|
| Variable | `SMOKE_BASE_URL` | `https://higress.jppwl.asia`（**不带 `/v1`**） |
| Variable | `SMOKE_EXPECTED_MODELS`（可选） | `12`（与 `config.yaml` 主名数同步） |
| Secret | `SMOKE_API_KEY` | 新建的 `smoke` Virtual Key（或现有有效 key） |

CLI 配置（推荐，避免 key 进 shell history）：

```bash
cd /path/to/my-higress-svc
gh variable set SMOKE_BASE_URL --body "https://higress.jppwl.asia"
gh variable set SMOKE_EXPECTED_MODELS --body "12"
# 通过 stdin 传入，避免 secret 出现在命令行参数 / shell history：
gh secret set SMOKE_API_KEY < /tmp/higress-new-key.txt
```

配置后，下一次 `main` 分支的 wasm workflow / `workflow_dispatch` 会执行 `Post-Deploy Smoke Test`（不再 skipped）。

### 7.2 本机手工 smoke（`.env` 自动加载）

`scripts/smoke.sh` 已兼容 dotenv 习惯：**默认自动读取仓库根目录 `.env`**（gitignored），
且**已存在的环境变量优先，不会被 `.env` 覆盖**（对齐 `python-dotenv` 的 `override=False` 行为）。

方式 A · 仓库根目录 `.env`（推荐，仓库内零提交明文）：

```bash
cd /path/to/my-higress-svc
cp .env.example .env
chmod 600 .env
# 编辑 .env 填入真实值（BASE_URL / SMOKE_API_KEY，可选 EXPECTED_MODELS）
./scripts/smoke.sh        # 或 bash scripts/smoke.sh
```

`.env` 已被仓库 `.gitignore` 忽略（可用 `git check-ignore -v .env` 确认），
**严禁 `git add -f .env`**；公开仓库尤其不要把它加入版本库。

方式 B · 临时环境变量（优先级最高，可覆盖 `.env`）：

```bash
BASE_URL=https://higress.jppwl.asia SMOKE_API_KEY='sk-...' bash scripts/smoke.sh
```

方式 C · 外部私有 env 文件（脚本外位置）：

```bash
SMOKE_ENV_FILE=~/.config/higress/smoke.env bash scripts/smoke.sh
```

也可以继续手动加载：

```bash
set -a; source ~/.config/higress/smoke.env; set +a
bash scripts/smoke.sh
```

> 加载器说明：`scripts/smoke.sh` 内置轻量 dotenv 解析器，支持空行、`#` 注释、
> `KEY=VALUE`、`export KEY=VALUE`、单/双引号；**不执行文件中的任意 shell 代码**；
> 已导出的进程环境变量优先于文件值。`SMOKE_ENV_FILE` 可指定任意 env 文件路径。

---

## 8. 常见故障排查

| 现象 | 可能原因 | 排查 / 处理 |
|---|---|---|
| 新 key 请求返回 **401 `unauthorized`** | Vault 更新了但 ExternalSecret 还没刷新 | 检查 `higress-ai-secrets` 的 `HIGRESS_VIRTUAL_KEYS_JSON` 是否已包含新 key（数量/alias）；`force-sync` + 等 5-10s |
| 同上 | key-sync Job 没运行（ArgoCD PostSync 未触发） | 看 `WasmPlugin` 的 `virtual_keys` 数量是否 +1；按 4.4 方式 A/B 重新跑 key-sync |
| 同上 | 新 key JSON 格式错误 / 没作为新 secret version 生效 | 回 OCI Vault 看 secret version 状态 `ACTIVE`，确认写入的是完整 JSON，不是单条片段 |
| **所有请求都 401** | `virtual_keys` 被清空（`ai-gatekeeper` 是 `FAIL_CLOSE`） | 立刻检查 `key-sync` 是否失败；回滚 Vault 到上一个 secret version → 刷新 ExternalSecret → 跑 key-sync；看 `kubectl logs job/higress-provider-key-sync` |
| key-sync Job 报 `FATAL ... virtual_keys 为空` | Secret `higress-ai-secrets` 缺少 `HIGRESS_VIRTUAL_KEYS_JSON` | 检查 `secrets.yaml` / ExternalSecret 同步状态；必要时恢复 Vault 版本 |
| `GET /v1/models` 返回 200 但数量不对 | `SMOKE_EXPECTED_MODELS` 与 `config.yaml` 不同步 | 更新 GitHub Variable；确认 `/v1/models` 由 `ai-gatekeeper` 本地直出 |
| 请求返回 400 `model_not_found` | 不是 key 问题，是模型名未在 `config.yaml` 声明 | 查 `config.yaml` model_list / `models_gen.go` |
| 新 key 加完过一会又失效 | 有人直接改了 K8s Secret/WasmPlugin，被 ExternalSecret/key-sync 覆盖回真源 | 按本文走 Vault 真源；不要绕过 |
| ArgoCD 显示 Degraded | ExternalSecret 引用不存在的 Vault key | 核对 `secrets.yaml` 的 `remoteRef.key` 与 OCI Vault 中的 secret 名称 |
| 网关 Pod 未重建但 key 已生效 | 这是正常现象 | WasmPlugin 通过 xDS 热加载，不需要重启 gateway |

### 常用只读诊断命令

```bash
# 外部版本与密钥数量（不打印明文）
kubectl -n higress-system describe externalsecret higress-ai-secrets | tail -20
kubectl -n higress-system get wasmplugin ai-gatekeeper \
  -o go-template='{{len .spec.defaultConfig.virtual_keys}} ({{range $v := .spec.defaultConfig.virtual_keys}}{{$v}} {{end}}){{"\n"}}'
kubectl -n higress-system get wasmplugin finops-audit \
  -o go-template='{{len .spec.defaultConfig.virtual_keys}} ({{range $v := .spec.defaultConfig.virtual_keys}}{{$v}} {{end}}){{"\n"}}'
kubectl -n higress-system logs job/higress-provider-key-sync | tail -30
```

---

## 9. 安全红线与审计要求

1. **明文永不落 Git**：`wasm-plugin.yaml` 只允许 `virtual_keys: {}` 占位；
   任何 `sk-...` 不得出现在提交、PR、Issue、CI 日志、Markdown 文档里。
2. **不要打印 Key 全文**：校验脚本只输出长度、数量、alias；排查时勿 `cat` 密钥文件到聊天/终端记录。
3. **临时文件最小化**：`umask 077`、`chmod 600`、用完 `shred -u`/`rm -f`；
   临时文件放 `/tmp` 并限制在本次操作生命周期。
4. **alias 唯一且语义清晰**：一把 key 一个用途；CI 用专用 `smoke`，不要复用个人 alias 做公共自动化。
5. **Vault 版本可回滚**：更新 secret 时总是创建新版本；异常时通过 OCI Console/CLI 恢复上一个版本再同步。
6. **CI 扫描**：`scripts/secret-scan.py` 在 wasm workflow 的 `test` job 强制运行；
   新增 key 格式/样例不得触发误报，也不得利用 `ALLOWLIST` 藏匿真实钥匙。
7. **最小权限**：只把新 key 提供给需要的客户端/Secret；人员/服务下线时按第 6.2 节及时吊销。
8. **审计可追踪**：所有通过网关门卫的请求都会带 `x-consumer` 与 `api_key_alias`，确保 alias 可映射到真实负责人。

---

## 10. 附录：相关文件与字段索引

| 文件 | 相关位置 / 职责 |
|---|---|
| `secrets.yaml` | `ExternalSecret/higress-ai-secrets` 的 `HIGRESS_VIRTUAL_KEYS_JSON` → `remoteRef.key: higress-virtual-keys-json` |
| `key-sync-job.yaml` | PostSync Hook：读取 Secret 并 JSON Patch 回填 `ai-gatekeeper` / `finops-audit` 的 `virtual_keys`；回读数量校验 |
| `wasm-plugin.yaml` | 两个 WasmPlugin 定义；`virtual_keys: {}` 占位；`ai-gatekeeper` 为 `priority: 900` / `FAIL_CLOSE`，`finops-audit` 为 `priority: 90` / `FAIL_OPEN` |
| `plugins/ai-gatekeeper/main.go` | `extractBearerToken`、`VirtualKeys` 查表、`x-consumer` 注入、401/400 标准响应、拒绝留痕 |
| `plugins/finops-audit/main.go` | 读取 `x-consumer` 记录 `api_key_alias`；读取 `x-original-model` 计费 |
| `scripts/smoke.sh` | 部署后契约冒烟：G1/G1-b/G2/G5/G6，读取 `BASE_URL` / `SMOKE_API_KEY` / `EXPECTED_MODELS` |
| `.github/workflows/wasm-plugin-ci-cd.yml` | `test`（Drift Guard / secret scan / 单测）→ `build-and-deploy` → `smoke`（需 `vars.SMOKE_BASE_URL` 与 `secrets.SMOKE_API_KEY`） |
| `docs/CICD_PIPELINE.md` §7 | 凭证与密钥注入（ExternalSecret / key-sync / ignoreDifferences） |
| `docs/COMPATIBILITY.md` §2 | Virtual Key 鉴权契约与 `api_key_alias` 字段映射 |
| `docs/MODEL_GOVERNANCE_PLAN_V3.md` | 门卫 `ai-gatekeeper` 规则、`FAIL_CLOSE` 空配置语义、验收项 G1/G5/G7 |

---

*本文档随代码库维护；如流程实现变更（例如后续改用 Vault 动态 secret 或新增自动化脚本），请同步更新本文并提交 PR。*

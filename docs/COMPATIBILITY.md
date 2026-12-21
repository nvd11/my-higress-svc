# my-higress-svc 资产兼容契约手册 (Compatibility Contract)

> **文档版本**：v1.1.0 · **更新日期**：2026-12-21 · **核心维护者**：Jason & Aurora ❤️
> **核心原则**：严格保证与旧版 `my-litellm-service` 数据库结构、报文格式及看板交互 100% 平滑兼容。
>
> **现状对齐（2026-12-21）**：模型清单与价目唯一真源为 `config.yaml`（当前 13 个主名 + 16 个别名，
> provider 为 `a6api` 与 `opencode-go`）；鉴权已改为 `ai-gatekeeper` + WasmPlugin `defaultConfig.virtual_keys`
> （由 `key-sync-job.yaml` 从 OCI Vault 回填），不再使用 Consumer CRD；Gemini / Yui / Rin 等条目为历史示例。

---

## 1. 数据库兼容契约 (MySQL HeatWave: `llm_request_logs`)

### 1.1 完整 DDL 结构 (含 `reasoning_tokens` 升级方案)

```sql
CREATE TABLE IF NOT EXISTS `llm_request_logs` (
  `id` VARCHAR(36) NOT NULL COMMENT '记录唯一标识符 (UUID4)',
  `request_id` VARCHAR(128) NOT NULL COMMENT 'API 请求 ID',
  `api_key_alias` VARCHAR(64) NOT NULL DEFAULT 'default' COMMENT '客户端 Key 别名 / 团队标识',
  `model_requested` VARCHAR(64) NOT NULL COMMENT '客户端请求的模型别名',
  `model_used` VARCHAR(64) NOT NULL COMMENT '实际命中的上游模型 ID (追踪降级轨迹)',
  `provider` VARCHAR(64) NOT NULL DEFAULT 'unknown' COMMENT '上游真实供应商标识 (如 google-gemini, a6api.com)',
  `provider_key_alias` VARCHAR(64) NOT NULL DEFAULT 'unknown' COMMENT '调用上游使用的 API Key 别名',
  `prompt_tokens` INT NOT NULL DEFAULT 0 COMMENT '输入/提示 Token 数',
  `completion_tokens` INT NOT NULL DEFAULT 0 COMMENT '输出/补全 Token 数',
  `reasoning_tokens` INT NOT NULL DEFAULT 0 COMMENT '深度思考/推理 Token 数 (reasoning 已含在 completion 内, 不另计费)',
  `cache_read_tokens` INT NOT NULL DEFAULT 0 COMMENT '缓存命中的 Prompt Token 数',
  `total_tokens` INT NOT NULL DEFAULT 0 COMMENT '总 Token 消耗数',
  `prompt_unit_price_usd` DECIMAL(16, 8) NOT NULL DEFAULT 0 COMMENT '输入单价 (USD / 1M tokens)',
  `cache_unit_price_usd` DECIMAL(16, 8) NOT NULL DEFAULT 0 COMMENT '缓存读单价 (USD / 1M tokens)',
  `completion_unit_price_usd` DECIMAL(16, 8) NOT NULL DEFAULT 0 COMMENT '输出单价 (USD / 1M tokens)',
  `cost_usd` DECIMAL(10, 6) NOT NULL DEFAULT 0.000000 COMMENT '美金开销 (USD)',
  `cost_cny` DECIMAL(10, 6) NOT NULL DEFAULT 0.000000 COMMENT '折合人民币开销 (RMB)',
  `fx_rate` DECIMAL(8, 4) NOT NULL DEFAULT 7.2300 COMMENT '结算采用的 USD/CNY 汇率',
  `latency_ms` INT NOT NULL DEFAULT 0 COMMENT '请求响应耗时 (毫秒)',
  `status_code` INT NOT NULL DEFAULT 200 COMMENT 'HTTP 响应状态码 (真实状态码)',
  `error_msg` TEXT DEFAULT NULL COMMENT 'API 调用失败的具体异常信息',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '记录落库时间',
  PRIMARY KEY (`id`),
  INDEX `idx_logs_created_at` (`created_at`),
  INDEX `idx_logs_model_used` (`model_used`),
  INDEX `idx_logs_provider` (`provider`),
  INDEX `idx_logs_provider_key` (`provider_key_alias`),
  INDEX `idx_logs_status_code` (`status_code`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='大模型请求审计与计费流水表';
```

---

## 2. 多租户 Virtual Key 鉴权与字段映射 (Zero-DB Key Management)

### 2.1 鉴权机制与字段映射
- **旧系统映射**：在旧版 LiteLLM 中，每个 API Key 在 PostgreSQL `lite_llm_keys` 中拥有一条记录，对应的 `key_alias`（例如 `cindy`）在记录请求时写入 `llm_request_logs.api_key_alias`；
- **新系统规范**：`ai-gatekeeper` Wasm 插件（priority 900，`FAIL_CLOSE`）在 Envoy 内存中查 `VirtualKeys map[string]string`（即 `defaultConfig.virtual_keys`）完成鉴权：
  - 客户端携带：`Authorization: Bearer <VIRTUAL_KEY>`；
  - 命中映射后注入 `x-consumer: <alias>`，`finops-audit` 读取该头写入 `llm_request_logs.api_key_alias`；
  - 未携带 / 不匹配 / `virtual_keys` 为空配置 ➔ 立即返回 HTTP 401（`code=unauthorized`），上游调用次数为 0；
  - 鉴权在 Wasm 内存中完成，无外部网络 I/O。
- **凭证真源与注入**：明文 Virtual Keys 不落 Git，唯一真源为 OCI Vault 的 `higress-virtual-keys-json` ➔ ExternalSecret `HIGRESS_VIRTUAL_KEYS_JSON` ➔ `key-sync-job.yaml`（ArgoCD PostSync Hook）整体替换写入 `ai-gatekeeper` / `finops-audit` 的 `defaultConfig.virtual_keys`。

### 2.2 Virtual Keys 配置格式 (WasmPlugin defaultConfig 片段)
```yaml
spec:
  defaultConfig:
    virtual_keys:
      # 示意: 真实 key 由 key-sync Job 从 OCI Vault 回填, Git 中只保留 {}
      "sk-<VIRTUAL_KEY_ALIAS>": "<alias>"   # alias 即 llm_request_logs.api_key_alias
```

---

## 3. 报文冷归档格式 (StarFive VictoriaLogs)

### 3.1 投递协议与 Endpoint
- **写入端点**：`POST http://10.0.1.227:9428/insert/jsonline`（注意：必须为 `jsonline` 规范端点）
- **传输压缩**：`Content-Encoding: gzip`
- **Stream 标签**：`_stream: '{env="prod",service="litellm",type="payload"}'`（100% 保持与老系统一致，确保 LogsQL 联合检索不脱节）
- **分片阈值**：`vlogs.go` 常量 `DefaultChunkSize = 800,000` 字符、`SafeSingleEntryLimit = 1,200,000` 字符；超过安全上限时对 prompt 做保守切片，多分片通过 `shard_index` / `total_shards` 标识，读取时重组。
- **读侧折叠**：Dashboard API 返回 payload 时默认执行 Base64 图片折叠与超长安全截断（`logic.TruncateContentRecursively`），仅当显式传 `full=true` 时返回完整报文。

### 3.2 JSONLine 结构定义 (含分块支持)

```json
{
  "_time": "2026-10-03T12:00:00.000Z",
  "_stream": "{env=\"prod\",service=\"litellm\",type=\"payload\"}",
  "_msg": "LLM 调用日志: request_id=chatcmpl-xxxx, model=kimi-k3, status=200, latency=352ms",
  "env": "prod",
  "service": "litellm",
  "type": "payload",
  "request_id": "chatcmpl-xxxx-xxxx",
  "model": "kimi-k3",
  "key_alias": "cindy",
  "status_code": 200,
  "latency_ms": 352,
  "prompt_tokens": 12,
  "completion_tokens": 8,
  "reasoning_tokens": 0,
  "total_tokens": 20,
  "spend": 0.000039,
  "shard_index": 1,
  "total_shards": 1,
  "prompt_chunk": "[{\"role\": \"user\", \"content\": \"Hello\"}]",
  "prompt": "[{\"role\": \"user\", \"content\": \"Hello\"}]",
  "response": "Hello! How can I assist you today?"
}
```

---

## 4. Redis L2 Payload 热缓存契约 (抽屉透视秒开引擎)

为了保证 React 18 看板在点击历史记录时享受 **< 5ms** 的抽屉（Payload Drawer）瞬间滑开体验，系统必须同步维护 Redis 热缓存：

### 4.1 缓存规范与生命周期
- **缓存 Key 格式**：`litellm:payload:{request_id}`
- **TTL 过期时间**：`259,200 秒`（严格对齐老系统的 3 天保存周期 `86400 * 3`）
- **压缩与编码协议**：
  1. 报文预处理：剔除/折叠图片超长 Base64；
  2. 格式装配：序列化为 JSON 字符串 `{"prompt": <dict>, "response": <dict>}`；
  3. 内存极速压缩：使用 `gzip.compress(..., compresslevel=1)`（相比裸 JSON 体积压减 80%~95%）；
  4. 文本转码：通过 `base64.b64encode` 转为 ASCII 字符串写入 Redis；
- **抽屉读取降级链路**：
  - 第一步：`GET litellm:payload:{request_id}` ➔ 若命中，内存 Base64 解码 + Gzip 解压，**<1ms 极速直出**；
  - 第二步：若未命中（缓存过期或重启），自动从 MySQL 获取 `created_at` 日期分区，向 VictoriaLogs 发起 LogsQL 聚合检索还原分片，作为兜底。

---

## 5. 汇率折算与模型单价对账规范 (FinOps Pricing)

### 5.1 结算汇率与计算公式 (FX Rate Engine)
1. **汇率来源**：Wasm 插件 `defaultConfig.default_fx_rate`（`wasm-plugin.yaml` 当前配置 `7.2300`），`dashboard-api` 亦支持环境变量 `DEFAULT_USD_TO_CNY_RATE`；当前**不再**动态拉取中国银行牌价；
2. **计算公式**（由 `pkg/finops/core.go: CalculateCost` 实现）：
   $$\text{cost\_usd} = \frac{(\text{prompt\_tokens} - \text{cache\_read\_tokens}) \times P_{\text{in}} + \text{cache\_read\_tokens} \times P_{\text{cache}} + \text{completion\_tokens} \times P_{\text{out}}}{10^6}$$
   $$\text{cost\_cny} = \text{cost\_usd} \times \text{fx\_rate}$$
   - `reasoning_tokens` 已包含在 `completion_tokens` 内，不重复计费；
   - 未在 `config.yaml` 声明的模型不兜底定价（`declared=false`, 费用为 0）。

### 5.2 当前单价矩阵 (每 1M Tokens, 币种: USD; 真源为 `config.yaml`)

| 模型主名 | Provider | Prompt | Completion | Cache Read |
| :--- | :--- | ---: | ---: | ---: |
| `kimi-k3` | a6api | 0.010595 | 0.052974 | 0.010595 |
| `glm-5.3` | a6api | 0.0102 | 0.032057 | 0.0102 |
| `glm-5.3-flash` | a6api | 0.00538 | 0.017911 | 0.001079 |
| `deepseek-v4.1-flash` | opencode-go | 0.15 | 0.60 | 0.003 |
| `deepseek-v4.1-flash-1017` | a6api | 0.006644 | 0.026577 | 0.000133 |
| `deepseek-v4-flash-0731` | a6api | 0 | 0 | 0 |
| `hy3` | a6api | 0 | 0 | 0 |
| `gpt-5.6-luna` | a6api | 0.0096 | 0.0096 | 0.0096 |
| `deepseek-v4-pro` | a6api | 0.00096 | 0.00354 | 0.0000295 |
| `deepseek-v4-pro-0813` | a6api | 0.00096 | 0.00354 | 0.0000295 |
| `deepseek-v4.1-flash-1017-oc` | opencode-go | 0.15 | 0.60 | 0.003 |
| `hy4-flash-free-oc` | opencode-go | 0 | 0 | 0 |
| `subq-savant-1.4-free-oc` | opencode-go | 0 | 0 | 0 |

> 价目变更只需修改 `config.yaml` 并运行 `bash scripts/gen-pricing.sh`，不要在本表手工维护价格。

---

## 6. 可观测性看板后端 API 契约 (Dashboard API)

迁移后的 `dashboard-api` 需保持以下 RESTful 端点契约 100% 不变：

### 6.1 查询近期调用流水
- **端点**：`GET /api/v1/logs`
- **参数**：`page` (默认 1), `page_size` (默认 20, 上限 100), `model` / `model_used`, `status_code`, `key_alias` / `api_key_alias`, `search` (VictoriaLogs 关键词检索), `date` (YYYY-MM-DD, 东八区自然日), `start_date`, `end_date`
- **响应**：
  ```json
  {
    "total": 1280,
    "page": 1,
    "page_size": 20,
    "items": [
      {
        "id": "md5(request_id|created_at) 32位十六进制",
        "request_id": "chatcmpl-xxxx",
        "api_key_alias": "cindy",
        "model_requested": "kimi",
        "model_used": "kimi-k3",
        "provider": "a6api",
        "provider_key_alias": "A6_API_KEY",
        "prompt_tokens": 120,
        "completion_tokens": 45,
        "reasoning_tokens": 0,
        "cache_read_tokens": 0,
        "total_tokens": 165,
        "cost_usd": 0.003655,
        "cost_cny": 0.026425,
        "fx_rate": 7.23,
        "latency_ms": 482,
        "status_code": 200,
        "created_at": "2026-12-21T12:00:00Z"
      }
    ]
  }
  ```

### 6.2 财务指标大屏统计
- **端点**：`GET /api/v1/metrics/summary`
- **参数**：`date` (YYYY-MM-DD, 默认当天东八区), `api_key_alias`, `model_used`, `status_code`
- **响应**：当日请求数、成功率、总 Token、USD/CNY 开销、平均延迟，以及 `active_keys` / `models_breakdown` 聚合。

### 6.3 抽屉式原始报文秒级透视 (Payload Drawer)
- **端点**：`GET /api/v1/logs/{request_id}/payload`
- **参数**：`date` (可选, 用于 VictoriaLogs 分区加速), `full` (默认 `false`)
- **逻辑**：优先读 Redis L2 热缓存；未命中则查 MySQL `created_at` 取日期分区，向 StarFive VictoriaLogs 检索并重组分片；读侧执行幂等整形（裸 OpenAI/Anthropic 报文补齐 `system_prompt` / `user_prompt`，裸 SSE 聚合 `reply` / `tool_calls`）；`full=false` 时做 Base64 折叠与超长截断。

### 6.4 Wasm 审计内部接收端点
- **端点**：`POST /api/v1/internal/audit-log`
- **权限**：仅限 K8s Pod 内网访问
- **作用**：接收 Wasm 插件异步发送的结构化审计对象；回 200 前先同步写 Redis WAL（`audit:wip:{request_id}`），随后异步幂等落盘 MySQL 账本（`ON DUPLICATE KEY`）+ Redis 3天热缓存 + VictoriaLogs 冷存储，三处全成功才销账，失败由 WAL replay 协程重试（最多 5 次，超限转死信 `audit:dead:*`）。

### 6.5 前端 SPA 静态资产契约 (Frontend Routing Contract)
- **挂载根路径**：`base: "/dashboard/"`（所有静态 CSS/JS 资源统一以 `/dashboard/` 前缀请求）；
- **SPA Fallback 规则**：由前端 Nginx 对 `/dashboard/*` 内部重定向至 `index.html`，支持页面在深层路径刷新不白屏；
- **同域相对调用**：所有前端 Ajax 请求统一采用相对路径 `/api/v1/*`，由上层网关无缝转发给 Go 后台引擎，杜绝 CORS 跨域。

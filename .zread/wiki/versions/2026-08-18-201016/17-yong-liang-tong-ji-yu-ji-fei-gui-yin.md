本页深入剖析 claude-code-router 的用量统计与计费归因子系统。它解决的核心问题是：**当一次模型请求流经网关、经过路由决策与协议翻译后，如何精确记录"谁用了哪个模型、消耗了多少 token、花了多少钱"，并正确归因到逻辑模型、物理模型、供应商与凭据**。这个子系统横跨四个独立模块——`usage/` 目录下的存储、归一化、模型归因与计费同步，以及 `models/pricing-service.ts` 中的价格目录服务——共同构成了从"请求响应字节"到"账单金额"的完整数据管线。

## 总体架构与数据流

用量子系统采用**双入口采集、单库聚合**的设计。网关请求流水线在响应完成时同步采集用量（主路径），同时内部 Fusion 网关通过一个受令牌保护的 HTTP 端点异步回传计费事件（辅助路径）；两条路径最终都写入同一个 SQLite 数据库 `usage.sqlite`，再由统计查询层聚合成快照供 UI 消费。

```mermaid
flowchart TB
    subgraph Client["客户端请求"]
        A[Claude Code / Codex / 其他客户端]
    end

    subgraph Pipeline["网关请求流水线 pipeline.ts"]
        B[响应完成] --> C[recordUsage 采集]
        C --> D[recordCapture 入口]
    end

    subgraph Store["UsageStore usage/store.ts"]
        D --> E[归一化<br/>normalization.ts]
        E --> F[模型归因<br/>model-attribution.ts]
        F --> G[record 落库<br/>usage.sqlite]
        G --> H[统计查询 getStats]
    end

    subgraph Fusion["内部 Fusion 网关"]
        I[模型生成事件] --> J[billing-usage-sync 端点]
        J --> K[GatewayBillingSynchronizer]
        K --> G
    end

    subgraph Pricing["价格服务 pricing-service.ts"]
        L[LiteLLM / models.dev / OpenRouter] --> M[价格目录缓存]
        M --> N[estimateUsageCostUsd]
        N --> G
    end

    H --> O[getUsageStats 快照]
    O --> P[Electron IPC / Web UI]
```

两条采集路径的差异值得强调：流水线路径从**上游供应商的计费响应头与响应体**中提取 token 计数，属于"被动观察"；而 Fusion 路径接收的是 Fusion 网关自身产生的**结构化计费事件**，携带权威的成本数字（`cost.total`），属于"主动上报"。两者通过 `requestId`（事件 ID）去重，确保同一请求不会被重复计费。

Sources: [store.ts](packages/core/src/usage/store.ts#L1-L200) [billing-sync.ts](packages/core/src/usage/billing-sync.ts#L1-L100)

## 数据模型与存储层

用量事件的持久化以 `usage_events` 表为核心，每条记录对应一次模型请求。表结构的设计围绕**归因维度**与**计量维度**展开：归因维度包括 `client`、`model`、`logical_model`、`provider`、`credential_id`、`path`，计量维度则包括 `input_tokens`、`output_tokens`、`cache_read_tokens`、`cache_write_tokens`、`total_tokens`、`duration_ms`、`status_code`，以及成本字段 `cost_usd` 与 `cost_source`。

```mermaid
erDiagram
    USAGE_EVENTS {
        INTEGER id PK
        TEXT created_at
        TEXT request_id
        TEXT client
        TEXT method
        TEXT path
        TEXT model
        TEXT logical_model
        TEXT provider
        TEXT credential_id
        INTEGER status_code
        INTEGER duration_ms
        INTEGER input_tokens
        INTEGER output_tokens
        INTEGER cache_read_tokens
        INTEGER cache_write_tokens
        INTEGER total_tokens
        REAL cost_usd
        TEXT cost_source
    }
```

值得注意的设计细节是 `logical_model` 与 `model` 的分离：`logical_model` 记录客户端请求时使用的逻辑选择器（如 `Fusion/kimisearch`），而 `model` 记录归因后的**实际物理模型**（如 `kimi-for-coding`）。这一分离使统计面板既能按用户视角的逻辑模型分组，也能按真实上游模型分组。表结构通过 `ensureUsageSchema` 实现增量迁移，旧版本数据库会在打开时自动补齐缺失列（如 `client`、`cost_usd`、`credential_id`），并用复合索引加速按供应商、模型、凭据维度的过滤查询。

Sources: [store.ts](packages/core/src/usage/store.ts#L320-L460) [store.ts](packages/core/src/usage/store.ts#L460-L500)

## Token 计数归一化

归一化是整个子系统中最精细、也最容易被误解的部分。核心问题在于：**不同协议对"输入 token 是否包含缓存 token"的约定不同**。Anthropic 的 `input_tokens` 不包含缓存读取与缓存写入 token，而 OpenAI 与 Gemini 的 `prompt_tokens` 则包含缓存 token。当网关在协议间翻译时（例如把 Anthropic 响应转发给使用 OpenAI 上游的客户端），同一个请求会同时携带"缓存不包含"的响应体计数与"缓存包含"的计费头计数。

`normalizeUsageInputTokens` 通过 `UsageConventionSource` 区分两个来源，并分别应用各自的判定规则：

```mermaid
flowchart TD
    A[usage 快照] --> B{source 类型}
    B -->|responseBody| C[响应体自带约定<br/>忽略上游协议]
    B -->|providerBilling| D[上游协议决定约定<br/>anthropic 不含缓存<br/>openai/gemini 含缓存]
    C --> E{inputIncludesCacheTokens}
    D --> F{协议判定}
    E -->|true| G[inputTokens -= cacheRead + cacheWrite]
    E -->|false| H[保持原值]
    F -->|true| G
    F -->|false| H
```

响应体路径的注释明确解释了为什么不能在上游协议下二次扣减：读取翻译后的响应体时若套用上游规则，会在缓存命中超过新输入 token 的轮次（这是大多数情况）把输入 token 扣到零。因此响应体路径只信任响应体自身声明的字段名，计费头路径才信任上游协议。这一层归一化在流水线采集（`recordCapture`）和 Fusion 事件接入（`billing-sync`）中都被调用，确保两条路径产出的 token 计数处于同一坐标系。

Sources: [normalization.ts](packages/core/src/usage/normalization.ts#L1-L122)

## 模型归因与虚拟模型解析

归因的核心挑战是：客户端请求的模型选择器可能经过虚拟模型别名（virtual model profile）重写后才映射到真实上游模型。`resolveUsageModelAttribution` 负责把逻辑选择器还原为（物理模型、供应商）二元组，其优先级顺序与网关的路由解析保持一致：

| 优先级 | 匹配类型 | 说明 |
|--------|----------|------|
| 1 | 精确别名（exactAliases） | 完全匹配虚拟模型的精确别名 |
| 2 | 后缀匹配（suffixes） | 取最长后缀匹配的虚拟模型 |
| 3 | 前缀匹配（prefixes） | 取最长前缀匹配的虚拟模型 |
| 4 | 直接解析 | 通过模型注册表解析为供应商模型 |
| 5 | 选择器字符串解析 | 从 `provider/model` 形式中拆分 |

虚拟模型匹配成功后，会根据 `baseModel.mode` 决定目标：`fixed` 模式返回配置的固定模型；`request` 模式返回原始选择器。前缀/后缀匹配还会执行**目标重写**——把选择器中去掉前缀/后缀 token 后的剩余部分作为目标模型名。测试用例验证了这一优先级：`web-special-base` 同时命中 `web-` 前缀与 `web-special-` 前缀时，选择更长的后者；`-tail` 后缀匹配优于前缀匹配。

此外还有一个 `physicalModel` 选项：当响应体中已携带真实的物理模型 ID（可能含斜杠，如 `accounts/fireworks/models/llama-v3p2-11b`），归因直接返回该 ID，不再经过虚拟模型解析。这是为了避免把物理模型 ID 误当作逻辑选择器而错误拆解。

Sources: [model-attribution.ts](packages/core/src/usage/model-attribution.ts#L1-L151) [usage-store.test.mjs](packages/core/test/integration/usage/usage-store.test.mjs#L38-L92)

## 计费成本计算

成本计算遵循**显式优先、估算兜底**的分层策略。当事件携带权威成本（Fusion 计费事件的 `cost.total`，或已配置的供应商计费单价）时直接采用；否则回退到基于远程价格目录的估算。价格目录聚合三个上游数据源，以 24 小时为 TTL 周期刷新：

| 数据源 | 覆盖范围 | 特色字段 |
|--------|----------|----------|
| LiteLLM | 最广泛，含社区模型 | 缓存读/写、1 小时缓存写分级 |
| models.dev | 按供应商组织 | 5 分钟/1 小时缓存写分级 |
| OpenRouter | OpenRouter 专有模型 | 精确的缓存读/写/1h 分级 |

价格查找时，OpenRouter 供应商优先使用 openrouter 源，其余供应商按 `models.dev → litellm → openrouter` 的顺序尝试，并通过 `provider/model`、`model`、路径末段等多种候选键做归一化匹配。成本计算支持**缓存写 token 的分级计价**：5 分钟缓存写、1 小时缓存写与未分类缓存写分别使用不同单价，未分类的缓存写默认按 5 分钟价格计。

成本来源被记录为 `cost_source` 字段，取值包括 `gateway_billing`（Fusion 权威成本）、`custom`（自定义单价）、`litellm`/`models.dev`/`openrouter`（估算）以及 `request_log`（从请求日志回填）。这一字段让用户可以追溯每笔成本数字的可信度。

Sources: [pricing-service.ts](packages/core/src/models/pricing-service.ts#L1-L200) [pricing-service.ts](packages/core/src/models/pricing-service.ts#L399-L546)

## 双路径采集与去重

主采集路径位于网关请求流水线中。`recordUsage` 在响应完成时被调用，传入响应头、采样后的响应体文本、路由模型、供应商协议等上下文。`recordCapture` 内部先并行提取两个来源的用量——计费响应头（`x-gateway-billing-*` 系列）与响应体（支持 JSON 与 SSE 流式格式），各自按约定归一化后再合并。

```mermaid
sequenceDiagram
    participant P as 流水线 pipeline.ts
    participant S as UsageStore
    participant DB as usage.sqlite
    participant F as Fusion 网关

    P->>P: 响应完成 recordUsage
    P->>S: recordCapture(bodyText, headers, ...)
    S->>S: 提取计费头 + 响应体用量
    S->>S: 各自归一化后合并
    S->>S: 模型归因 resolveUsageModelAttribution
    S->>DB: record 落库

    F->>F: 模型生成完成
    F->>S: POST /__ccr/billing-usage-sync
    S->>S: 校验 token 与 schema
    S->>S: ingest 校验事件
    S->>DB: hasRequestId 查重 → record
```

辅助路径 `GatewayBillingSynchronizer` 接收 Fusion 网关的计费事件，通过 `x-ccr-billing-usage-token` 头做令牌鉴权（令牌在网关启动时随机生成，通过 `compileCoreGatewayConfig` 注入 Fusion 网关配置）。事件需满足 `ccr.fusion-usage.v1` schema，且 `source.adapterKey` 必须是模型生成类适配器（`anthropic_messages`、`openai_responses` 等八个之一）。去重依赖两层机制：内存中的 `seenEventIds` 集合（容量 1000）与数据库的 `hasRequestId` 查询，后者保证跨进程重启也不会重复计费。

Sources: [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L198-L205) [store.ts](packages/core/src/usage/store.ts#L236-L280) [billing-sync.ts](packages/core/src/usage/billing-sync.ts#L30-L130)

## 权威成本判定与零成本保护

Fusion 事件携带的 `cost.total` 可能为 `0`，但这可能意味着"真实成本就是零"（如使用自有模型的本地供应商），也可能意味着"Fusion 没有配置计费单价，成本未知"。`authoritativeUsageCost` 函数区分这两种情况：当上报成本为零但存在有效 token 用量，且没有任何已配置的计费单价（供应商级 `byModel`、全局 `billing.rates`、环境变量 `*_INPUT_PRICE_PER_1M` 等）时，放弃零成本，回退到估算。

这一"零成本保护"避免了把"未知成本"误记为"免费"，确保统计面板的 `cost_usd` 聚合值只包含可信数字。供应商级计费单价通过 `providerModelPricingForUsage` 从配置的 `modelMetadata.pricing` 中提取，支持 `inputUsdPerMillionTokens`、`outputUsdPerMillionTokens`、缓存读/写分级单价等字段，与 `ProviderModelPricing` 契约一一对应。

Sources: [billing-sync.ts](packages/core/src/usage/billing-sync.ts#L216-L347) [app.ts](packages/core/src/contracts/app.ts#L203-L214)

## 统计聚合与快照

统计查询层把原始事件聚合为多维度快照 `UsageStatsSnapshot`，供 UI 直接消费。快照包含六个维度：

| 维度字段 | 分组键 | 说明 |
|----------|--------|------|
| `totals` | 无（全局） | 总量、成功率、缓存命中率、平均耗时 |
| `models` | provider + model | 按供应商+模型分组，前 8 条 |
| `providerModels` | provider + credential + model | 按供应商+凭据+模型分组，前 25 条 |
| `clientModels` | client + provider + credential + model | 按客户端+供应商+凭据+模型分组，前 25 条 |
| `series` | 时间桶（小时/天） | 时间序列，`today`/`24h` 按小时，`7d`/`30d` 按天 |
| `recentRequests` | 单条事件 | 最近 10 条请求明细 |

聚合全部在 SQL 层完成（`COUNT`、`SUM`、`CASE WHEN` 等），避免把事件加载到内存。`computed_total_tokens` 采用"取最大值"策略处理总 token 与分项 token 不一致的情况；`cacheRatio`（缓存命中率）定义为缓存读 token 占提示 token 的比例；`successRate` 以 HTTP 2xx/3xx 状态码为准。时间桶用 `strftime` 按本地时间生成，`buildBuckets` 会补齐空桶，保证时间序列的连续性。

与请求日志的关系通过**回填机制**维系：`UsageStore` 构造时持有 `request-logs.sqlite` 的路径，查询统计前会 `ATTACH` 请求日志数据库，把其中 `source_usage_id IS NULL` 且尚未计入用量的记录复制过来（成本来源标记为 `request_log`）。这一机制让用量统计在请求日志已采集但用量采集遗漏时仍能补齐数据，且用 `request_id` 或 `created_at + path + model` 组合去重避免重复。

Sources: [store.ts](packages/core/src/usage/store.ts#L300-L400) [store.ts](packages/core/src/usage/store.ts#L598-L900) [store.ts](packages/core/src/usage/store.ts#L900-L1000)

## 暴露层与 UI 集成

统计快照通过两条通道暴露给消费者。Electron 主进程注册 `ccr:app:get-usage-stats` IPC 通道，直接调用 `getUsageStats(range, filter)`，预加载脚本透传给渲染进程的 `TrayApp`、`TrayDetailApp` 与 `Home App`。Web 管理服务则通过 `getCliAppInfo` 把 `usageDbFile` 路径暴露给 Web 客户端，由客户端桥接层读取。过滤器 `UsageStatsFilter` 支持按 `credential`、`provider`、`model` 精确匹配，默认排除 `provider = "proxy"` 的本地代理流量，除非显式设置 `includeProxy`。

```mermaid
flowchart LR
    S[UsageStore.getStats] -->|UsageStatsSnapshot| I[Electron IPC]
    S -->|UsageStatsSnapshot| W[Web 管理服务]
    I --> T[TrayApp / Home App]
    W --> H[Web 客户端桥接]
    T --> U[用量面板 UI]
    H --> U
```

这一层的关键约束是**只读消费**：UI 与 IPC 层不直接写 `usage_events` 表，所有写入都通过 `UsageStore.record` 或 `recordCapture` 入口，保证了数据一致性与 `usageEvents` 事件发射器的完整性。`onUsageRecorded` 提供订阅钩子，供内部组件在写入后触发刷新。

Sources: [ipc.ts](packages/electron/src/main/ipc.ts#L130-L130) [management-server.ts](packages/core/src/web/management-server.ts#L341-L341) [app.ts](packages/core/src/contracts/app.ts#L2171-L2218)

## 小结与阅读建议

用量统计与计费归因子系统以"精确计量、可信归因、可追溯成本"为设计目标，通过双路径采集、按来源归一化、分层计费与 SQL 聚合四个环节，把网关的每次模型调用转化为可审计的用量记录。其核心难点——协议翻译下的 token 口径不一致、虚拟模型别名下的归因模糊、未知成本与零成本的边界——都通过显式的约定声明与来源标记得到解决。

如需理解请求日志与用量统计的联动细节，请阅读 [请求日志与原始追踪](16-qing-qiu-ri-zhi-yu-yuan-shi-zhui-zong)；如需了解路由配置如何产生虚拟模型别名，请阅读 [路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi)；如需了解凭据如何被记录到用量事件中，请阅读 [凭据池、限流与冷却机制](11-ping-ju-chi-xian-liu-yu-leng-que-ji-zhi)。
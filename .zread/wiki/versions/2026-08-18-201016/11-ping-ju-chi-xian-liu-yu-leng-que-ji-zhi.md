本页深入解析 CCR 网关如何在单个供应商背后管理多个 API 凭据（credential），并通过三层机制——**凭据池选择（credential pool selection）**、**滑动窗口限流（window limiter）**与**冷却降级（cooldown）**——实现多钥匙的智能轮换、过载保护与故障隔离。这三层机制紧密耦合在 `executor.ts` 的上游请求执行路径中，是 CCR 区别于单钥匙直连网关的核心能力之一。本文面向已理解[路由策略引擎](8-lu-you-ce-lue-yin-qing-yu-jiao-ben-yun-xing-shi)与[协议适配](9-xie-yi-gua-pei-yu-mo-xing-zhong-xie)的高级开发者，聚焦于凭据维度的运行时调度逻辑。

Sources: [credential-pool.ts](packages/core/src/providers/credential-pool.ts#L1-L113)

## 机制总览与数据流

凭据池、限流与冷却并非三个孤立模块，而是一条贯穿「请求准备 → 上游执行 → 结果归因」的闭环流水线。每次上游尝试（attempt）的生命周期可抽象为以下阶段：首先在 `prepareUpstreamCredentialAttempt` 中根据当前请求的预估用量对候选凭据打分排序，生成有序的凭据链（credential chain）；随后在 `fetchUpstreamWithFallback` 的执行循环中依次尝试这些凭据，失败时依据 HTTP 状态码与冷却状态切换到下一个候选；最终在 `recordProviderCredentialOutcome` 中根据响应结果更新限流计数器或写入冷却状态，形成反馈闭环。

```mermaid
flowchart LR
    subgraph Prepare["请求准备 (prepareUpstreamCredentialAttempt)"]
        A[estimateLimitUsage<br/>预估 tokens/images] --> B[selectProviderCredentials<br/>打分排序]
        B --> C[credentialChain<br/>credentialIds]
    end
    subgraph Execute["上游执行 (fetchUpstreamWithFallback)"]
        C --> D[按链依次尝试]
        D --> E{响应状态}
        E -->|fallback 状态| F[recordProviderCredentialOutcome]
        F --> G[delay + 下一个候选]
        G --> D
    end
    subgraph Feedback["反馈闭环"]
        F --> H[成功: 递增计数器 / 清冷却]
        F --> I[失败: 写冷却 60s]
    end
    I -.冷却状态.- B
    H -.利用率.- B
```

图中箭头 `I --> B` 与 `H --> B` 揭示了本机制最关键的架构特征：**限流与冷却的结果会反向影响下一次请求的凭据选择**，形成一个跨请求的有状态调度系统。计数器的键与冷却表的键都以 `provider.name` 加凭据运行时 ID 构成，确保了状态的精确归因。

Sources: [executor.ts](packages/core/src/gateway/upstream/executor.ts#L583-L660)

## 凭据池：多钥匙的优先级与权重排序

一个 `GatewayProviderConfig` 可携带多个凭据（`credentials: ProviderCredentialConfig[]`），每个凭据通过 `api_key`（或其别名 `apiKey`/`apikey`）提供独立的密钥，并可声明 `priority`、`weight`、`limits`、`enabled` 与 `id`/`name`/`label` 等属性。只有同时满足「供应商启用、凭据自身 `enabled !== false`、且持有非空 api_key」的凭据才会进入池，这一过滤由 `activeProviderCredentials` 完成。

```mermaid
flowchart TD
    A[GatewayProviderConfig.credentials] --> B{供应商 enabled?}
    B -->|否| X[排除]
    B -->|是| C{credential.enabled !== false}
    C -->|否| X
    C -->|是| D{有 api_key?}
    D -->|否| X
    D -->|是| E[进入活跃凭据池]
    E --> F[selectProviderCredentials 打分]
```

凭据排序采用四级比较器：先按 `priority` 升序（未显式指定时回退为数组索引 `index + 1`），再按限流利用率（utilization）升序，再按 `weight` 降序（权重默认至少为 1），最后按原始索引兜底以保证稳定性。这个四级键的设计意味着：**优先级是最强约束，利用率是次强约束**，权重仅在利用率相当时才发挥作用，从而让低负载钥匙优先被选中。

Sources: [runtime-topology.ts](packages/core/src/providers/runtime-topology.ts#L89-L105), [executor.ts](packages/core/src/gateway/upstream/executor.ts#L961-L1020)

### 溢出（spillover）阈值与饱和标记

当所有同优先级候选凭据的利用率都达到 0.8（`providerCredentialSpilloverThreshold`）时，排序策略会切换：此时利用率升为第一排序键，优先级降为第二键，允许请求「溢出」到更低优先级的凭据上。这一设计避免了高优先级钥匙被单一请求打满后，其余钥匙却闲置的情况。若最终没有任何凭据可用（全部处于冷却或已阻塞），返回结果会携带 `saturated: true`，并在请求头写入 `x-ccr-provider-credential-saturated: true`，让下游可观测到「凭据全饱和」这一状态。

```mermaid
flowchart TD
    A[候选凭据] --> B{有可用凭据<br/>非冷却且未阻塞?}
    B -->|是| C[按 priority → utilization → weight 排序]
    B -->|否| D[退回全量候选排序<br/>saturated = true]
    C --> E{同优先级利用率<br/>全部 ≥ 0.8?}
    E -->|是| F[切换为 utilization 优先<br/>触发跨优先级溢出]
    E -->|否| G[维持 priority 优先]
```

Sources: [executor.ts](packages/core/src/gateway/upstream/executor.ts#L26-L26), [executor.ts](packages/core/src/gateway/upstream/executor.ts#L1005-L1020)

## 滑动窗口限流：用量预估与计数器

限流的核心是 `window-limiter.ts`，它定义了一个全局的内存计数器表 `apiKeyLimitCounters`，以「键 → 窗口计数器」的映射存储。每个计数器记录 `value`（已累计用量）、`windowStart`（窗口起点）与 `expiresAt`（过期时间，为窗口长度的 `apiKeyLimitCounterRetentionWindows = 2` 倍），过期后由 `pruneExpiredCounters` 惰性清理。

### 限流规则的类型体系

`ApiKeyLimitConfig` 声明了十二种可配置的限流维度，`limitRules` 函数将其展开为统一的 `ApiKeyLimitRule[]`。每个规则由 `name`、`metric`（`requests`/`tokens`/`images`）、`windowMs` 与 `limit` 四元组描述：

| 配置字段 | 规则名 | 指标 | 窗口长度 | 说明 |
|---------|--------|------|---------|------|
| `windowMs` + `maxRequests` | `requests` | requests | 自定义 | 通用请求数窗口 |
| `rpm` | `rpm` | requests | 60s | 每分钟请求数 |
| `rph` | `rph` | requests | 1h | 每小时请求数 |
| `rpd` | `rpd` | requests | 24h | 每天请求数 |
| `tpm` | `tpm` | tokens | 60s | 每分钟令牌数 |
| `tph` | `tph` | tokens | 1h | 每小时令牌数 |
| `tpd` | `tpd` | tokens | 24h | 每天令牌数 |
| `ipm` | `ipm` | images | 60s | 每分钟图片数 |
| `iph` | `iph` | images | 1h | 每小时图片数 |
| `ipd` | `ipd` | images | 24h | 每天图片数 |
| `quotaWindowMs` + `maxTokens` | `quota` | tokens | 自定义 | 总令牌配额 |

未配置（`undefined`）或非正值的字段会被 `addLimitRule` 跳过，因此可任意组合。每个规则携带 `requested` 字段，表示「当前这个请求」所请求的用量，用于在检查时预判 `counter.value + requested` 是否越界。

Sources: [contracts/app.ts](packages/core/src/contracts/app.ts#L1582-L1594), [window-limiter.ts](packages/core/src/gateway/limits/window-limiter.ts#L9-L36)

### 用量预估的启发式方法

由于令牌精确计数需要模型推理，CCR 采用**请求前的启发式预估**：`estimateLimitUsage` 仅对 POST 且携带非空 body 的请求生效，否则返回零用量。对于聊天请求体，它将 `messages`、`system`、`tools` 的字符数求和，除以 4 并向上取整得到输入令牌数；输出令牌则读取 `max_tokens` 或 `max_output_tokens`，未指定时回退为 1024。图片计数通过递归遍历 JSON 结构，识别 `type` 为 `image`/`image_url`/`input_image` 或携带 `image_url`/`input_image` 字段的节点。

这一「字符数 ÷ 4」的估算规则体现了 CCR 对预估成本的取舍：它不追求与上游计费完全一致，而是提供一个**保守且低成本**的上界近似，足以支撑限流判断而无需在每次请求前消耗额外的模型调用。

Sources: [window-limiter.ts](packages/core/src/gateway/limits/window-limiter.ts#L49-L75)

### 限流状态判定与计数器键

`providerCredentialLimitState` 将预估用量与所有规则逐一比对：对每条规则，计算当前窗口起点 `Math.floor(now / windowMs) * windowMs`，读取计数器，若 `counter.value + rule.requested > rule.limit` 则标记 `blocked = true`；同时取所有规则中利用率的最大值作为该凭据的 `utilization`。这个 `utilization` 正是排序与溢出判断的输入。计数器的键由 `provider-credential`、供应商名、凭据运行时 ID、规则名、指标、窗口长度与窗口起点七段拼接而成，保证了不同凭据、不同规则、不同时间窗口的计数器彼此隔离。

Sources: [credential-pool.ts](packages/core/src/providers/credential-pool.ts#L19-L36), [credential-pool.ts](packages/core/src/providers/credential-pool.ts#L79-L91)

## 冷却机制：故障后的短暂隔离

冷却（cooldown）是独立于限流计数器的另一套状态，存储于 `providerCredentialCooldowns` 这个 `Map<string, { reason; until }>` 中。其设计目标与限流不同：限流回答「是否还有额度」，冷却回答「这把钥匙最近是否出现了故障，应暂时回避」。

### 触发条件与持续时间

`recordProviderCredentialOutcome` 在每次上游尝试结束后被调用，它先通过响应头 `x-ccr-provider-credential-id` 精确定位实际生效的凭据（该头由 `rewriteCapabilityResponseHeaders` 在响应阶段写入），若缺失则回退到凭据链的第一个候选。判定逻辑如下：

| 响应状态 | 动作 |
|---------|------|
| `200 ≤ code < 500`，且非 401/403/429 | 递增限流计数器，并**清除**该凭据的冷却 |
| `401` / `403` / `429` / `code ≥ 500` | 写入 60s 冷却，原因为 `HTTP <status>` |

冷却持续时间为硬编码的 `providerCredentialCooldownMs = 60_000`（60 秒）。401/403 通常意味着密钥失效或无权限，429 意味着上游限流，5xx 意味着服务端故障——这些状态都值得暂时避开该凭据，避免后续请求反复命中同一把坏钥匙。

Sources: [credential-pool.ts](packages/core/src/providers/credential-pool.ts#L39-L64), [executor.ts](packages/core/src/gateway/upstream/executor.ts#L243-L277)

### 冷却状态的读取与过期

`readProviderCredentialCooldown` 采用惰性过期策略：读取时若 `until <= now` 则主动删除并返回 `undefined`，否则返回冷却记录。在 `selectProviderCredentials` 中，处于冷却的凭据会被移出 `available` 集合，除非所有凭据都不可用，此时退回全量候选（`saturated = true`），避免因全部冷却而直接拒绝请求。

```mermaid
stateDiagram-v2
    [*] --> Active: 初始
    Active --> Cooling: 401/403/429/5xx 响应
    Cooling --> Active: 成功响应 (2xx/3xx) 清除
    Cooling --> Active: 60s 到期 (惰性过期)
    Cooling --> Cooling: 再次失败 (重置 until)
```

Sources: [credential-pool.ts](packages/core/src/providers/credential-pool.ts#L67-L76), [executor.ts](packages/core/src/gateway/upstream/executor.ts#L978-L985)

## 重试与冷却的协同：执行循环

凭据链生成后，`fetchUpstreamWithFallback` 的执行循环按链依次尝试。每次尝试失败后，通过 `shouldFallbackAfterStatus` 判断是否继续下一个候选，该判断委托给 `failure-classifier` 的 `classifyRouteFailure`：状态码 429 归为 `rate-limit`，408/409 归为 `retryable`，5xx 归为 `server`，其余为 `client`。在默认的 `retry` 回退模式下，只有 `retryable`/`rate-limit`/`server` 三类会触发回退，而在 `model-chain` 模式下任何 `code ≥ 400` 都会触发。

```mermaid
flowchart TD
    A[发起上游请求] --> B{hasNextAttempt 且<br/>shouldFallbackAfterStatus?}
    B -->|否| C[返回结果<br/>recordProviderCredentialOutcome]
    B -->|是| D[recordProviderCredentialOutcome<br/>写入计数或冷却]
    D --> E[计算退避延迟]
    E --> F[delay]
    F --> G[下一个凭据候选]
    G --> A
```

### 指数退避与 Retry-After

两次尝试之间的延迟由 `retry-policy.ts` 计算：若上游返回 `retry-after` 头（支持秒数与 HTTP 日期两种格式），则采用该值并夹紧到 `[1ms, 60s]`；否则使用指数退避 `1000 * 2^index`，指数封顶为 10，延迟封顶为 30s。网络错误（如连接失败、超时）同样走指数退避，但仅在前一次尝试失败后仍有后续候选且信号未被中止时才延迟。

| 场景 | 延迟来源 | 上限 |
|------|---------|------|
| 响应含 `retry-after` | 上游指定值 | 60s |
| 响应无 `retry-after`（HTTP 失败） | `1000 * 2^index` | 30s |
| 网络错误 | `1000 * 2^index` | 30s |

Sources: [failure-classifier.ts](packages/core/src/routing/failure-classifier.ts#L7-L20), [retry-policy.ts](packages/core/src/gateway/upstream/retry-policy.ts#L10-L48), [executor.ts](packages/core/src/gateway/upstream/executor.ts#L480-L570)

## 限流基础设施的复用：API Key 授权

`window-limiter.ts` 的计数基础设施并非凭据池独享——网关自身的入站 API Key 授权（`api-key-authorizer.ts`）复用同一套 `limitRules`、`readWindowCounter` 与 `estimateLimitUsage`。区别仅在于计数器键的前缀：授权路径使用 `api-key|{id}`，凭据池使用 `provider-credential|{provider}|{credentialId}`，且授权路径在超限时直接返回 429 响应（携带 `rate_limit_exceeded` 错误码与用量详情），而凭据池则通过 `blocked` 标记引导选择器避开该凭据。这一复用体现了限流规则的「声明即用」特性：同一份 `ApiKeyLimitConfig` 语义在入口鉴权与出口凭据调度两个层面一致生效。

Sources: [api-key-authorizer.ts](packages/core/src/gateway/auth/api-key-authorizer.ts#L95-L135), [window-limiter.ts](packages/core/src/gateway/limits/window-limiter.ts#L40-L48)

## 关键常量与状态总结

为便于快速查阅，将本机制的核心可调参数与内存状态集中如下：

| 项 | 值/位置 | 说明 |
|----|--------|------|
| 冷却时长 | `60_000` ms（硬编码） | `providerCredentialCooldownMs` |
| 溢出阈值 | `0.8` | `providerCredentialSpilloverThreshold` |
| 计数器保留窗口数 | `2` | `apiKeyLimitCounterRetentionWindows` |
| 退避基础延迟 | `1_000` ms | `upstreamRetryBackoffBaseMs` |
| 退避最大延迟 | `30_000` ms | `upstreamRetryBackoffMaxMs` |
| Retry-After 上限 | `60_000` ms | `upstreamRetryAfterMaxMs` |
| 冷却状态存储 | `Map<string, {reason, until}>` | 内存态，进程内共享 |
| 计数器存储 | `Map<string, ApiKeyWindowCounter>` | 内存态，惰性清理 |

值得注意：冷却表与计数器表均为**进程内存态**，在多实例部署或进程重启后不会持久化，这是理解 CCR 限流语义边界的关键前提。

Sources: [credential-pool.ts](packages/core/src/providers/credential-pool.ts#L16-L18), [executor.ts](packages/core/src/gateway/upstream/executor.ts#L26-L26), [window-limiter.ts](packages/core/src/gateway/limits/window-limiter.ts#L11-L12), [retry-policy.ts](packages/core/src/gateway/upstream/retry-policy.ts#L6-L8)

## 阅读指引

本页聚焦凭据维度的运行时调度，其上下游语境建议按以下顺序延伸阅读：上游的[供应商预设与目录体系](10-gong-ying-shang-yu-she-yu-mu-lu-ti-xi)解释了凭据如何被声明与解析为 `ProviderCredentialConfig`；下游的[账户服务与模型自动刷新](12-zhang-hu-fu-wu-yu-mo-xing-zi-dong-shua-xin)则基于这些凭据的账户配额信息进一步动态调整可用模型集。若需理解凭据链如何进入整体请求处理，可回溯[网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian)与[路由策略引擎](8-lu-you-ce-lue-yin-qing-yu-jiao-ben-yun-xing-shi)。
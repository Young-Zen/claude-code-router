本页阐述 CCR 中两条独立但相互配合的后台能力：**账户服务**（`account-service.ts`）负责从供应商处抓取账户余额、订阅与配额信息，并生成带缓存、状态分级与过期重取的快照；**模型自动刷新**（`model-auto-refresh.ts`）负责周期性地探测开启了 `autoFetchModels` 的供应商，将新发现模型合并进配置并同步更新 Profile 的模型白名单。两者都由配置变更驱动，通过 Electron 主进程与 Web 管理服务各自接入，共同支撑了"配置一次、持续同步"的运维体验。

## 两个服务在系统中的定位

账户服务与模型自动刷新分属 `packages/core/src/providers/` 目录，是核心包对外暴露的纯业务逻辑层。它们不直接处理网络请求的路由，而是作为旁路（sidecar）服务运行：账户服务在 UI 主动查询时惰性抓取；模型自动刷新则由定时器周期触发。二者的生命周期都锚定在应用配置（`AppConfig`）之上，一旦配置中供应商的 `account` 或 `autoFetchModels` 字段变化，服务就会被重新同步。

账户服务与模型自动刷新共享相同的供应商配置入口——`GatewayProviderConfig`。账户信息挂在 `provider.account`（以及每个凭据 `credential.account`）上，自动刷新开关与已知模型基线则分别由 `provider.autoFetchModels` 与 `provider.autoFetchKnownModels` 表达。

Sources: [app.ts](packages/core/src/contracts/app.ts#L161-L177)

```mermaid
flowchart LR
    subgraph Config["AppConfig 配置"]
        P[GatewayProviderConfig]
        P --> A[provider.account<br/>账户连接器]
        P --> M[provider.autoFetchModels<br/>模型自动刷新开关]
    end

    subgraph Core["packages/core/src/providers"]
        AS[account-service.ts<br/>账户快照服务]
        AR[model-auto-refresh.ts<br/>模型刷新服务]
    end

    subgraph Host["运行时宿主"]
        IPC[Electron ipc.ts / main-app.ts]
        WEB[Web management-server.ts]
    end

    subgraph UI["界面"]
        TRAY[Tray 托盘用量]
        HOME[Home 管理页]
    end

    A --> AS
    M --> AR
    IPC --> AS
    IPC --> AR
    WEB --> AS
    WEB --> AR
    AS --> TRAY
    AR --> HOME
```

## 账户服务：连接器与快照模型

账户服务的核心任务是回答一个问题："这个供应商账户还剩多少余额 / 配额，何时重置？"由于不同供应商的账户接口形态迥异，服务抽象出一套**连接器（connector）**体系，将"如何取数据"与"取到什么数据"解耦。

五种连接器类型由 `ProviderAccountConnectorSource` 定义：

| 连接器类型 | 用途 | 典型场景 |
| --- | --- | --- |
| `standard` | 尝试一组标准化账户端点（`/.well-known/ccr/account`、`/v1/account/limits`），逐端回退 | 遵循 CCR 账户规范的自建网关 |
| `http-json` | 请求任意 HTTP JSON 端点，通过 `mapping` 字段映射出计量器（meter），或套用内置 parser | 自定义 API、中转站 |
| `webcontent-json` | 通过内置浏览器会话（Electron 的 `WebContentsView`）加载页面并执行 JS 抓取，用于需要登录态的场景 | 需要 Cookie 登录态的账户页 |
| `plugin` | 委托给插件注册的连接器，由插件返回计量器或快照 | 第三方插件扩展 |
| `local-estimate` | 不请求网络，直接读取本地用量统计（`getUsageTotalsSince`）估算已用量 | 无法远程查询时的本地兜底 |

Sources: [app.ts](packages/core/src/contracts/app.ts#L243-L316)

每个连接器最终产出统一的**计量器（`ProviderAccountMeter`）**，包含 `kind`（balance/subscription/quota/tokens/requests/time_window）、`unit`、`limit`、`used`、`remaining` 与 `resetAt` 等字段。多个连接器的结果在 `mergeConnectorResults` 中按 `meter.id` 去重合并，再由 `statusFromMeters` 依据剩余比例推算整体状态：剩余比例 ≤5% 记为 `critical`，≤20% 记为 `warning`，否则为 `ok`；无计量器且无错误则归为 `unsupported`。

Sources: [app.ts](packages/core/src/contracts/app.ts#L357-L369), [account-service.ts](packages/core/src/providers/account-service.ts#L2187-L2220)

```mermaid
flowchart TD
    A[ProviderAccountConfig.connectors] --> N{normalizeConnectors}
    N -->|standard| S[resolveStandardConnector<br/>遍历标准端点]
    N -->|http-json| H[resolveHttpJsonConnector<br/>fetchJson + parser/mapping]
    N -->|webcontent-json| W[resolveWebContentJsonConnector<br/>内置浏览器抓取]
    N -->|plugin| P[resolvePluginConnector<br/>pluginService 委托]
    N -->|local-estimate| L[resolveLocalEstimateConnector<br/>本地用量估算]
    S --> M[mergeConnectorResults<br/>按 id 去重合并]
    H --> M
    W --> M
    P --> M
    L --> M
    M --> G[statusFromMeters<br/>状态分级]
    M --> O[ProviderAccountSnapshot]
```

## 账户服务：缓存、过期重取与并发去重

账户抓取是代价高昂的网络操作，服务内置了三层缓存与并发控制机制，避免同一账户被重复请求。

缓存条目 `CacheEntry` 记录两个时间点：`expiresAt`（快照新鲜期，在此之前直接返回缓存）与 `staleUntil`（过期但可容忍的窗口，在此期间先返回旧快照、同时后台静默刷新）。`resolveProviderAccountSnapshot` 据此实现**stale-while-revalidate** 策略：若缓存未过期直接返回；若已过期但仍在 stale 窗口内，返回旧值并触发一次后台刷新；若彻底过期则同步等待新结果。

Sources: [account-service.ts](packages/core/src/providers/account-service.ts#L58-L62), [account-service.ts](packages/core/src/providers/account-service.ts#L333-L366)

并发去重由 `inFlightRefreshes`（`Map<key, Promise>`）保证：同一缓存键的多个并发调用共享同一个 in-flight Promise。缓存键 `providerAccountCacheKey` 将敏感值（API Key）哈希后再拼入，避免明文泄露，同时把 baseUrl、连接器、credentialId 与刷新间隔纳入键，确保不同凭据或不同连接器配置不会错误命中同一缓存。

Sources: [account-service.ts](packages/core/src/providers/account-service.ts#L423-L471)

```mermaid
sequenceDiagram
    participant UI as UI 查询
    participant SVC as account-service
    participant NET as 供应商端点

    UI->>SVC: getProviderAccountSnapshots()
    SVC->>SVC: 检查 cache（expiresAt / staleUntil）
    alt 缓存未过期
        SVC-->>UI: 返回缓存快照
    else 过期但在 stale 窗口
        SVC-->>UI: 返回旧快照
        SVC->>NET: 后台静默刷新（inFlight 去重）
    else 彻底过期
        SVC->>NET: 同步抓取（forceRefresh）
        NET-->>SVC: JSON payload
        SVC->>SVC: mergeConnectorResults + 写缓存
        SVC-->>UI: 返回新快照
    end
```

错误与空结果的 TTL 会缩短：当快照状态为 `error` 或没有计量器时，缓存 TTL 被钳制到 `maxErrorRefreshIntervalMs`（60 秒），避免对失效端点进行长时间的错误缓存。

Sources: [account-service.ts](packages/core/src/providers/account-service.ts#L438-L443)

## 账户服务：本地代理凭据与 OAuth 刷新

账户服务不仅能使用供应商 API Key，还能为**本地代理供应商**（Codex、Claude Code、Grok、Kimi、ZCode 等）解析 OAuth 凭据。当供应商的 API Key 等于本地代理占位符 `localAgentProviderApiKey` 时，`materializeProviderAccountRequest` 会调用 `localAgentProviderAccountCredential`，遍历 `config.providerPlugins` 中匹配的本地代理插件，从中读取对应的 OAuth 凭据或刷新令牌。

Sources: [account-service.ts](packages/core/src/providers/account-service.ts#L1455-L1528)

以 Codex 为例，`localCodexAccountCredential` 优先读取 Codex CLI/App 的实时认证文件 `readCodexAuth()`，而非插件中冻结的旧令牌；若令牌过期或缺少必需 scope，则通过 `refreshCodexAccountToken` 调用 `https://auth.openai.com/oauth/token` 进行刷新。令牌过期判断基于 JWT 声明的过期时间（`codexAccessTokenExpired`）与必需 scope 校验（`codexOauthRequiredScopes`），刷新结果缓存在 `codexOauthCache` 中。

Sources: [account-service.ts](packages/core/src/providers/account-service.ts#L1593-L1600), [account-service.ts](packages/core/src/providers/account-service.ts#L1641-L1660)

`webcontent-json` 连接器则依赖宿主注入的抓取处理器 `setProviderAccountWebContentFetchHandler`。Electron 主进程通过 `registerProviderAccountWebContentFetchHandler` 注册一个基于隐藏 `BrowserWindow` + `WebContentsView` 的实现，使用独立持久化分区 `persist:ccr-built-in-browser`，在沙箱模式下加载登录页并 `executeJavaScript` 抓取账户数据，从而复用浏览器的登录态。

Sources: [provider-account-webcontent.ts](packages/electron/src/main/provider-account-webcontent.ts#L58-L100)

## 模型自动刷新：探测、合并与白名单同步

模型自动刷新的核心入口是 `refreshAutoFetchProviderModels`。它遍历配置中所有开启了 `autoFetchModels` 且启用的供应商，对每个供应商调用 `probeGatewayProvider`（`mode: "models"`、`forceRefresh: true`）探测当前可用的模型列表，再将探测结果与本地目录快照合并。

关键设计是**增量识别而非全量覆盖**：服务通过 `autoFetchKnownModels` 字段记录"已知模型基线"。每次刷新时，将探测到的模型与基线求差集（`modelsNotIn`）得到**新增模型**，只把这些新增模型追加到 `provider.models`，避免用户手动配置的模型被自动覆盖或移除。基线本身则持续累积（`mergeModelLists(knownModels, fetchedModels)`），确保已见过的模型不会重复触发变更。

Sources: [model-auto-refresh.ts](packages/core/src/providers/model-auto-refresh.ts#L106-L182)

```mermaid
flowchart TD
    A[遍历 provider<br/>autoFetchModels = true] --> B[probeGatewayProvider<br/>mode=models]
    B --> C[合并本地目录快照<br/>mergeProviderModelCatalogSnapshots]
    C --> D{fetchedModels vs<br/>autoFetchKnownModels}
    D -->|求差集| E[addedModels 新增模型]
    E --> F[mergeModelLists<br/>provider.models + added]
    F --> G[更新 modelDisplayNames / modelMetadata]
    G --> H[同步 Profile availableModels<br/>白名单追加]
    H --> I{changed?}
    I -->|是| J[saveConfig + onConfigChanged]
    I -->|否| K[跳过写入]
```

合并结果不仅更新供应商的模型列表，还会同步更新 Profile 的 `availableModels` 白名单。`profileAllowlistsWithAutoFetchedModels` 通过模型注册表解析 Profile 使用的模型选择器，判断该 Profile 是否引用了发生新增的供应商；若是，则以 `provider.name/model` 形式把新增模型追加到白名单，实现"供应商出了新模型，使用该供应商的 Profile 自动可见"。

Sources: [model-auto-refresh.ts](packages/core/src/providers/model-auto-refresh.ts#L516-L552)

## 模型自动刷新：并发安全与配置合并

自动刷新写回配置存在**竞态风险**：刷新探测耗时较长，期间用户可能已经修改了配置。`runProviderModelAutoRefresh` 采用"探测 → 重读 → 合并 → 保存"四步来处理这一问题。

它先基于旧配置探测出结果，随后重新 `loadConfig()` 读取最新配置，再通过 `mergeProviderModelAutoRefreshResult` 将结果合并到最新配置上。合并时用 `canApplyProviderModelRefresh` 做安全校验——只有当目标供应商的身份（id/name+baseUrl）、API Key、协议与插件签名均未发生变化时，才允许应用该供应商的刷新结果，防止把过期探测结果错误地写入已变更的供应商。

Sources: [model-auto-refresh.ts](packages/core/src/providers/model-auto-refresh.ts#L209-L233), [model-auto-refresh.ts](packages/core/src/providers/model-auto-refresh.ts#L337-L357)

定时器由 `scheduleProviderModelAutoRefresh` 管理，固定间隔为 `providerModelAutoRefreshIntervalMs`（10 分钟）。`runProviderModelAutoRefreshNow` 通过 `autoRefreshInFlight` 变量保证同一时刻只有一个刷新任务在运行，重复调用直接复用 in-flight Promise。定时器句柄通过 `unref()` 释放，避免阻止进程退出。

Sources: [model-auto-refresh.ts](packages/core/src/providers/model-auto-refresh.ts#L25-L25), [model-auto-refresh.ts](packages/core/src/providers/model-auto-refresh.ts#L89-L104), [model-auto-refresh.ts](packages/core/src/providers/model-auto-refresh.ts#L388-L406)

```mermaid
sequenceDiagram
    participant T as 定时器
    participant R as runProviderModelAutoRefreshNow
    participant F as refreshAutoFetchProviderModels
    participant S as saveConfig

    T->>R: 10 分钟周期触发
    R->>R: autoRefreshInFlight 去重
    R->>F: 基于当前配置探测
    F-->>R: result(基于旧配置)
    R->>R: 重新 loadConfig 获取最新配置
    R->>R: mergeProviderModelAutoRefreshResult(安全合并)
    alt 配置发生变化
        R->>S: saveConfig(mergedConfig)
        S-->>R: savedConfig
        R->>R: onConfigChanged(savedConfig)
    else 无变化
        R-->>T: 跳过写入
    end
```

## 宿主接入与生命周期

两个服务在 Electron 主进程与 Web 管理服务中各自接入，触发时机与副作用略有差异。

在 Electron 主进程中，`ipc.ts` 通过 `syncProviderModelAutoRefreshService` 启动刷新定时器，`onConfigChanged` 回调会在配置写回后执行四件事：更新网关运行配置、若服务在运行则重新应用 Profile、使账户快照缓存失效、刷新托盘用量标题。账户快照则通过 IPC 通道 `appGetProviderAccountSnapshots` 暴露给渲染层，配置变更与 Codex 额度重置后都会调用 `invalidateProviderAccountSnapshotCache` 强制缓存失效。

Sources: [ipc.ts](packages/electron/src/main/ipc.ts#L427-L437), [ipc.ts](packages/electron/src/main/ipc.ts#L290-L294)

Web 管理服务（`management-server.ts`）采取相同的接入模式：`syncProviderModelAutoRefresh` 在 `onConfigChanged` 中更新网关并失效账户缓存。它与 Electron 的差别在于没有托盘与内置浏览器依赖，因此 `webcontent-json` 连接器在纯 Web 宿主下不可用，仅由 Electron 主进程注册抓取处理器。

Sources: [management-server.ts](packages/core/src/web/management-server.ts#L533-L542)

```mermaid
flowchart TB
    subgraph Electron["Electron 主进程"]
        IPC[ipc.ts]
        IPC -->|appGetProviderAccountSnapshots| AS1[account-service]
        IPC -->|syncProviderModelAutoRefreshService| AR1[model-auto-refresh]
        IPC -->|registerProviderAccountWebContentFetchHandler| WC[webcontent 抓取]
    end

    subgraph Web["Web 管理服务"]
        MS[management-server.ts]
        MS -->|getProviderAccountSnapshots| AS2[account-service]
        MS -->|syncProviderModelAutoRefreshService| AR2[model-auto-refresh]
    end

    AS1 --> INV[invalidateProviderAccountSnapshotCache]
    AR1 --> INV
    AR1 --> GW[gatewayService.updateConfig]
    AR1 --> PROFILE[applyProfileConfig]
```

## 关键常量与阈值速查

下表汇总两个服务中最关键的配置常量与阈值，便于理解其行为边界。

| 常量 | 值 | 含义 |
| --- | --- | --- |
| `defaultRefreshIntervalMs` | 5 分钟 | 账户快照默认刷新间隔 |
| `minRefreshIntervalMs` | 30 秒 | 账户刷新最小间隔（stale 窗口下限） |
| `maxErrorRefreshIntervalMs` | 60 秒 | 错误/空结果快照的缓存 TTL 上限 |
| `maxStaleAccountSnapshotMs` | 2 分钟 | stale-while-revalidate 窗口上限 |
| `maxCacheEntries` | 500 | 账户缓存最大条目数（超出按 staleUntil 淘汰） |
| `providerModelAutoRefreshIntervalMs` | 10 分钟 | 模型自动刷新定时器间隔 |
| `codexOauthDefaultTimeoutMs` | 8 秒 | Codex OAuth 令牌刷新默认超时 |

Sources: [account-service.ts](packages/core/src/providers/account-service.ts#L119-L133), [model-auto-refresh.ts](packages/core/src/providers/model-auto-refresh.ts#L25-L25)

这些阈值揭示了两个服务在"实时性"与"资源开销"之间的取舍：账户数据允许 5 分钟的新鲜期并配合 2 分钟 stale 窗口做静默刷新，既降低了网络压力又保证了 UI 的即时响应；模型刷新采用更长的 10 分钟周期，因为模型目录变化频率低、探测成本高，不值得高频轮询。

## 小结与延伸阅读

账户服务与模型自动刷新共同构成了 CCR 的**被动同步层**——它们不参与请求主链路的转发，而是围绕供应商配置持续收集账户额度与模型目录两类元数据。账户服务以连接器抽象 + 分层缓存 + OAuth 凭据解析应对异构供应商，模型自动刷新以基线差集 + 竞态安全合并实现无侵入的模型演进。

要理解这两类元数据如何被路由系统消费，可继续阅读 [凭据池、限流与冷却机制](11-ping-ju-chi-xian-liu-yu-leng-que-ji-zhi)（账户凭据在请求层的使用）与 [路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi)（模型列表如何被编译为路由规则）；要了解账户用量如何与本地统计关联，可参考 [用量统计与计费归因](17-yong-liang-tong-ji-yu-ji-fei-gui-yin)（`local-estimate` 连接器的数据来源）。
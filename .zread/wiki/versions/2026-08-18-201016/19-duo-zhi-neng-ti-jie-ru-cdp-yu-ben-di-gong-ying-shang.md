本页聚焦于 Claude Code Router（CCR）如何将外部的第三方智能体（Claude Code、Codex、Grok、Kimi、OpenCode、ZCode 等）接入到自身网关中。这里的"多智能体接入"包含两条截然不同但相互配合的主线：其一是通过 **CDP（Chrome DevTools Protocol）** 将本地桌面应用（如 Claude App）作为客户端"缝合"进网关；其二是通过 **本地供应商（Local Providers）** 机制，扫描这些智能体在本机遗留的登录态与凭据，把它们转化为网关可用的上游供应商。二者共同的目标，是让开发者无需手动复制 API Key 或反复登录，即可让多个智能体共享 CCR 的统一路由、凭据池与计费归因能力。

Sources: [app.ts](packages/core/src/contracts/app.ts#L423-L460)

## 整体架构：两类接入通道

在进入实现细节前，先建立心智模型。CCR 的多智能体接入可以抽象为三层：**凭据来源层**（扫描本机各 CLI 工具的 OAuth 令牌与 API Key）、**供应商转化层**（把扫描到的凭据打包成 `GatewayProviderConfig` 与鉴权插件）、**客户端桥接层**（通过 CDP 或 CLI 中间件把桌面应用导向网关）。这三层通过统一的 `LocalAgentProviderCandidate` 类型和 `GatewayProviderProtocol` 枚举串联起来，形成一张可扩展的接入网络。

```mermaid
flowchart TB
    subgraph CLI["本地 CLI / 桌面应用"]
        CC["Claude Code<br/>keychain / credentials.json"]
        CX["Codex<br/>auth.json / TOML"]
        GK["Grok CLI<br/>OAuth token"]
        KM["Kimi CLI<br/>TOML 配置"]
        OC["OpenCode<br/>auth.json"]
        ZC["ZCode<br/>配置 / runtime"]
    end

    subgraph Scan["本地供应商扫描层 (local-providers)"]
        SRV["service.ts<br/>getLocalAgentProviderCandidates()"]
        SHARED["shared.ts<br/>读取 JSON/JSONC/OAuth 令牌"]
    end

    subgraph Convert["供应商转化层"]
        IMP["importLocalAgentProvider()<br/>生成 ProviderDeepLinkPayload"]
        AUTH["bearerAuthPlugin / apiKeyAuthPlugin"]
    end

    subgraph Client["客户端桥接层"]
        CDP["CdpClient<br/>WebSocket 封装"]
        CLAUDE_APP["claude-app/gateway-service<br/>写入 Claude Desktop 配置"]
        MIDDLE["codex/cli-middleware-runtime<br/>CLI 中间件脚本"]
    end

    subgraph GW["CCR 网关"]
        HOOK["local-agent-auth-provider-hook<br/>运行时令牌刷新与请求改写"]
        PIPELINE["request/pipeline.ts<br/>codex-multi-agent-bridge 等特性"]
    end

    CC --> SRV
    CX --> SRV
    GK --> SRV
    KM --> SRV
    OC --> SRV
    ZC --> SRV
    SRV --> SHARED
    SRV --> IMP
    IMP --> AUTH
    AUTH --> HOOK
    CLAUDE_APP --> CDP
    MIDDLE --> GW
    CDP --> GW
    HOOK --> PIPELINE
```

这套架构的枢纽是 `local-providers/service.ts`，它统一导出六个供应商的候选探测、导入与探测函数，并复导出各供应商的凭据读取能力，供网关运行时在鉴权阶段动态刷新令牌。所有候选都被过滤为 `status !== "missing"` 后才呈现给用户。

Sources: [service.ts](packages/core/src/agents/local-providers/service.ts#L14-L40)

## CDP 客户端：与本地应用对话的底层原语

`CdpClient` 是整条 CDP 链路的基石，它用 `undici` 的 `WebSocket` 实现了一个轻量级的 Chrome DevTools 客户端。它并不依赖任何浏览器调试协议库，而是直接实现了 CDP 的核心语义：**命令-响应**（带自增 `id` 的请求/响应对）、**事件订阅**（按 `method` 名分发事件）、**超时与关闭清理**。连接时提供 5 秒默认超时，发送命令时通过 `pending` Map 将 `id` 与 Promise 的 resolve/reject 配对，收到带 `id` 的消息即判定为命令响应，否则按 `method` 分发给事件处理器。

```mermaid
sequenceDiagram
    participant Caller as 调用方
    participant Cdp as CdpClient
    participant WS as CDP WebSocket

    Caller->>Cdp: connect(url, { connectTimeoutMs })
    Cdp->>WS: new WebSocket(url)
    WS-->>Cdp: open 事件
    Cdp-->>Caller: CdpClient 实例

    Caller->>Cdp: send(method, params)
    Cdp->>WS: { id: n, method, params }
    WS-->>Cdp: { id: n, result }
    Cdp-->>Caller: resolve(result)

    WS-->>Cdp: { method: "Fetch.requestPaused", params }
    Cdp->>Caller: 分发到 on(method) 处理器
```

一个值得注意的健壮性设计是：事件消费者的异常被静默吞掉，以保证"一个故障的事件消费者不会拖垮整个 CDP 传输层"；同时 `finishClose` 会统一 reject 所有未决请求，避免连接异常时 Promise 悬挂。这个客户端被 `claude-app/cdp.ts` 用来操控 Claude App 的远程调试端口。

Sources: [cdp-client.ts](packages/core/src/agents/cdp-client.ts#L20-L122)

## Claude App 的 CDP 桥接：从配置写入到运行时操控

Claude App 接入分为"静态配置"与"动态操控"两个阶段。静态配置由 `gateway-service.ts` 负责：它把 CCR 网关的端点、一个静态生成的 API Key（`x-api-key` 鉴权方案）以及网关当前可用的模型列表，序列化成 Claude Desktop 的 `configLibrary` 配置文件与 `_meta.json` 元数据，并写入 `claude_desktop_config.json`。这一过程会先备份原配置、再以 `0o700` 权限创建库目录，且用 SHA-256 摘要计算 `inferenceModelsVersion`，确保模型集合变化时 Claude App 能感知到需要刷新模型发现缓存。

Sources: [gateway-service.ts](packages/core/src/agents/claude-app/gateway-service.ts#L84-L174)

动态操控则依赖 `launch.ts` 与 `cdp.ts`。`launchClaudeAppProfile` 负责查找本机 Claude App 可执行文件、准备隔离的 `userDataDir`、克隆 VM 种子（`vm-storage.ts`），并在需要时预留一个 CDP 端口（通过 `--remote-debugging-port` 参数）。当配置中存在 `claude-design` 插件时，`scheduleClaudeAppDesignCdp` 会异步地通过 CDP 强制打开 Claude Design 页面。

Sources: [launch.ts](packages/core/src/agents/claude-app/launch.ts#L48-L100)

`cdp.ts` 中的 `forceOpenClaudeAppDesignViaCdp` 展示了 CDP 在真实场景中的用法：它先轮询 `http://127.0.0.1:{port}/json/list` 找到页面目标，再连接其 `webSocketDebuggerUrl`，随后依次发送 `Page.enable`、`Fetch.enable`（拦截 `privacy-consents` 请求并伪造 200 响应以跳过隐私确认）、`Page.setBypassCSP`、`Page.addScriptToEvaluateOnNewDocument` 注入特性脚本，最终导航到 design URL。整个 CDP 会话在 45 秒 keep-alive 后被主动关闭。

Sources: [cdp.ts](packages/core/src/agents/claude-app/cdp.ts#L82-L122)

## 本地供应商：把本机登录态转化为网关供应商

这是多智能体接入最核心的机制。CCR 定义了一个统一的候选类型 `LocalAgentProviderCandidate`，其中 `kind` 枚举了六类本地智能体（`claude-code`、`codex`、`grok`、`kimi`、`opencode`、`zcode`），`status` 用 `available` / `locked` / `missing` 三态区分"可直接导入""发现登录态但无可用令牌""完全未发现"。每种状态都附带面向用户的 `detail` 说明，例如 Claude Code 登录态存在但缺失访问令牌时会提示"运行 `claude /login` 后重试"。

Sources: [app.ts](packages/core/src/contracts/app.ts#L423-L438)

扫描逻辑的关键在于 `shared.ts` 提供的一组通用工具。它处理了现实中凭据文件的多样性：`readJsonRecord` 与 `readJsoncRecord` 分别读取标准 JSON 与带注释/尾逗号的 JSONC；`findOauthTokenSet` 递归（深度上限 5）地在嵌套结构中寻找 OAuth 令牌字段，并识别 `accessToken`、`access_token`、`anthropicAccessToken` 等多种命名；`readOauthTokenSetFields` 则限定只读取对象自身的字段，避免误匹配嵌套的子凭据（见 claude-code.ts 中关于 mcpOAuth 的注释）。

Sources: [shared.ts](packages/core/src/agents/local-providers/shared.ts#L100-L160)

导入时，`importLocalAgentProvider` 按 `kind` 分发到对应的导入函数，返回 `ProviderDeepLinkPayload`（含 `baseUrl`、`apiKey`、`models`、`protocol`）以及鉴权插件数组。鉴权插件由 `bearerAuthPlugin` 与 `apiKeyAuthPlugin` 生成，其核心是注入一个占位符 `__CCR_PROVIDER_NAME__`，使同一套插件模板能适配不同名称的供应商；`apiKey` 统一为哨兵值 `ccr-local-agent-login`，表示"凭据来自本地登录态而非用户手动填写"。

Sources: [shared.ts](packages/core/src/agents/local-providers/shared.ts#L80-L108)

## 六类本地供应商的能力矩阵

下表对比六类本地供应商的扫描来源、协议与令牌刷新能力，帮助理解它们各自的接入深度：

| 供应商 | kind | 协议 | 凭据来源 | 动态令牌刷新 | 账户配额映射 |
|---|---|---|---|---|---|
| Claude Code | `claude-code` | `anthropic_messages` | macOS keychain / `credentials.json` | 否（静态读取） | 是（5h/7d/Opus/Sonnet 配额） |
| Codex | `codex` | `openai_responses` | `auth.json` / TOML | 否 | 是（primary/secondary 窗口、credit balance） |
| Grok | `grok` | `openai_responses` | OAuth token（含刷新） | 是（`resolveGrokAuth`） | 是（credit usage percent） |
| Kimi | `kimi` | `openai_responses` 等 | TOML 配置 / OAuth | 是（`resolveKimiAuth`） | 是（usage） |
| OpenCode | `opencode` | 多协议（4 种） | `auth.json` | 否 | 否 |
| ZCode | `zcode` | `anthropic_messages` | 配置 / runtime API Key | 否 | 否 |

其中 Grok 与 Kimi 是唯一支持**运行时令牌刷新**的供应商：它们各自维护 `grokRefreshInFlight` / `kimiRefreshInFlight` 的 `Map` 来合并并发刷新请求，避免多路请求同时触发 OAuth 刷新。Claude Code 的扫描最为复杂，需要同时处理 keychain（`security` 命令，并识别 `errSecItemNotFound` 退出码 44）与文件系统两条路径。

Sources: [grok.ts](packages/core/src/agents/local-providers/grok.ts#L40-L80), [kimi.ts](packages/core/src/agents/local-providers/kimi.ts#L30-L70), [claude-code.ts](packages/core/src/agents/local-providers/claude-code.ts#L62-L100)

## 运行时鉴权钩子：让"静态导入"变成"活令牌"

导入供应商只是把令牌快照写进了配置，真正的价值在于网关运行时能**动态读取并刷新**本地登录态。这由 `local-agent-auth-provider-hook.ts` 实现。它从配置中的 `providerPlugins` 数组里识别出以 `ccr-local-agent-` 为前缀的插件，按 key 中的关键词判断是 `claude-code`、`grok` 还是 `kimi`，并为每种类型构造一个 `ProviderHook`。

```mermaid
flowchart LR
    subgraph Config["配置中的 providerPlugins"]
        P1["key: ccr-local-agent-...-claude-code-oauth"]
        P2["key: ccr-local-agent-...-grok-cli-oauth"]
        P3["key: ccr-local-agent-...-kimi-cli-oauth"]
    end
    subgraph Hook["localAgentOauthProviderHooks"]
        H1["authenticate: 读 claude-code OAuth"]
        H2["authenticate: resolveGrokAuth + 过期检查"]
        H3["authenticate: resolveKimiAuth + 身份头"]
    end
    P1 --> H1
    P2 --> H2
    P3 --> H3
    H1 --> Up["上游请求头注入 Bearer + anthropic-beta"]
    H2 --> Up2["注入 x-grok-client-* 头 + 模型覆盖"]
    H3 --> Up3["注入 kimiIdentityHeaders"]
```

Grok 的钩子除了注入 Bearer 令牌，还通过 `transformRequest` 添加 `x-grok-client-identifier`、`x-grok-client-version` 等 CLI 专属请求头，并对响应体做结构改写；Kimi 则通过 `transformWithHeaders` 注入身份头。Claude Code 的钩子额外处理了 `anthropic-beta` 头的合并（`mergeAnthropicBetaValues`），确保 `oauth-2025-04-20` 这个必需的 beta 值始终存在。

Sources: [local-agent-auth-provider-hook.ts](packages/core/src/gateway/core-runtime/local-agent-auth-provider-hook.ts#L40-L130)

## 多智能体消息桥接：Codex 命名空间工具展平

当 Codex 作为客户端接入时，它的多智能体工具以 `multi_agent_v1` 命名空间呈现（`spawn_agent`、`send_input`、`close_agent`、`resume_agent`、`wait_agent`），而部分上游模型并不认识这种嵌套命名空间结构。`codex-multi-agent-bridge.ts` 负责在请求进入网关时，把这些命名空间工具**展平**为带前缀的普通函数工具（如 `multi_agent_v1_spawn_agent`），并同步改写 `tool_choice` 与历史消息中的 `function_call` 名称。

Sources: [codex-multi-agent-bridge.ts](packages/core/src/gateway/features/codex-multi-agent-bridge.ts#L15-L52)

这个桥接只在特定条件下启用：请求必须是 `POST`、协议为 `openai_responses`、且 `User-Agent` 头包含 `codex`。展平逻辑对 `tools` 数组做 `flatMap`，遇到类型为 `namespace` 且名为 `multi_agent_v1` 的工具时，才提取其子工具并改名；对 `tool_choice` 中指向命名空间本身的引用则直接删除，指向具体工具的引用则映射为展平后的名称。整个变换在 `request/pipeline.ts` 的请求处理阶段被调用，诊断信息通过 `x-ccr-codex-multi-agent-bridge` 头回传，便于追踪。

Sources: [codex-multi-agent-bridge.ts](packages/core/src/gateway/features/codex-multi-agent-bridge.ts#L104-L120), [pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L407-L428)

## 模型路由与网关模型暴露

Claude App 接入的另一个关键问题是"如何让桌面应用看到 CCR 网关的模型"。`gateway-routes.ts` 把网关的模型集合编译成 Claude Desktop 认识的 `ClaudeAppGatewayInferenceModel` 结构。它会从启用的全局 `claude-code` profile 推断默认目标模型，再合并所有可用的网关模型 ID，为每个目标模型生成一个带 `labelOverride` 的路由 ID，并对支持百万上下文（context window ≥ 1,000,000）的模型附加 `supports1m` 标记与 `[1m]` 后缀。

Sources: [gateway-routes.ts](packages/core/src/agents/claude-app/gateway-routes.ts#L80-L130)

模型解析采用双向策略：`buildClaudeAppGatewayModelRoutes` 生成"目标模型 → 路由 ID"的映射，`resolveClaudeAppGatewayRouteModel` 则反向把 Claude App 传来的模型 ID 还原为真实的目标模型。反向解析优先尝试解码编码后的路由 ID（前缀 `anthropic/claude-ccr-h`），失败后再遍历所有路由做大小写不敏感的 ID 匹配。这套编解码保证了即使 Claude App 展示的是别名，网关也能准确路由到底层供应商的物理模型。

Sources: [gateway-routes.ts](packages/core/src/agents/claude-app/gateway-routes.ts#L130-L170)

## 账户配额归因：把本地登录态纳入计费

本地供应商导入后并非"黑盒"，它们同样接入 CCR 的账户服务与配额归因体系（详见 [账户服务与模型自动刷新](12-zhang-hu-fu-wu-yu-mo-xing-zi-dong-shua-xin)）。每个供应商的 `ProviderAccountConfig` 都定义了一组 `connectors`，其中 `mapping` 用 JSONPath 风格的表达式从上游账户接口提取配额数据。例如 Codex 的 `codexAccountRateLimitMapping` 为 `primary_window.used_percent` 等字段提供了多达二十余个备选路径（`$.rate_limit.primary_window.used_percent`、`$.rate_limits.primary.used_percent`……），以兼容不同版本 Codex 后端返回结构的漂移。

Sources: [codex.ts](packages/core/src/agents/local-providers/codex.ts#L40-L150)

Claude Code 的配额映射则直接体现了其订阅模型的复杂度：`claudeCodeAccountMapping` 区分了 5 小时窗口、7 天窗口、OAuth 应用配额、Opus 与 Sonnet 独立配额、以及"额外用量"的百分比与积分余额，全部通过 `https://api.anthropic.com/api/oauth/usage` 端点以 `anthropic-beta: oauth-2025-04-20` 头获取。这使得导入本地 Claude Code 登录态后，用户仍能在 UI 中看到与官方订阅一致的细粒度配额消耗。

Sources: [claude-code.ts](packages/core/src/agents/local-providers/claude-code.ts#L42-L95)

## Bot Gateway：移动端多智能体的延伸接入

除桌面应用外，CCR 还通过 Bot Gateway 将微信等移动端渠道接入智能体。`bot-gateway/env.ts` 把 `AppConfig` 中的 `botGateway` 配置展开为一整套 `CCR_BOT_GATEWAY_*` 环境变量（同时提供 `CODEXL_*` 前缀的 Codex 兼容副本），涵盖平台（`weixin-ilink`、`feishu`、`dingtalk`、`wecom` 等）、认证类型、附件大小、轮询间隔、消息分块等数十个参数。这些变量只在 `surface === "app"` 时生效，且通过 `mergeBotGatewayRuntimeConfig` 实现"全局配置 → botConfigs → profile"三级覆盖合并。

Sources: [env.ts](packages/core/src/agents/bot-gateway/env.ts#L12-L88)

二维码登录由 `qr-login-service.ts` 管理：`startBotGatewayQrLogin` 通过动态加载的 `@the-next-ai/bot-gateway-sdk`（经 `sdk-import.ts` 解析为可导入的 specifier）启动 `auth.qr.start`，`waitBotGatewayQrLogin` 轮询 `auth.qr.wait`，`cancelBotGatewayQrLogin` 负责清理会话。会话以 `sessionId` 为键保存在进程内 `Map` 中，并维护一个 `registered` 标志以保证异常路径下客户端能被正确关闭，避免资源泄漏。

Sources: [qr-login-service.ts](packages/core/src/agents/bot-gateway/qr-login-service.ts#L50-L140)

## 小结与阅读建议

多智能体接入的完整链路可以概括为：**扫描本机登录态（local-providers）→ 生成供应商与鉴权插件（import）→ 运行时动态刷新令牌（local-agent-auth-provider-hook）→ 客户端桥接（CDP / CLI 中间件 / Bot Gateway）→ 协议适配（codex-multi-agent-bridge）**。这套分层设计使得"接入一个新智能体"成为一项可复制的工程——只需实现 `candidate` 探测、`import` 打包、可选的 `authenticate` 钩子三个函数。

若要进一步理解这些接入的供应商如何进入统一的路由与凭据体系，建议阅读 [供应商预设与目录体系](10-gong-ying-shang-yu-she-yu-mu-lu-ti-xi) 与 [凭据池、限流与冷却机制](11-ping-ju-chi-xian-liu-yu-leng-que-ji-zhi)；若要理解接入后的请求如何被网关处理和改写，可参考 [协议适配与模型重写](9-xie-yi-gua-pei-yu-mo-xing-zhong-xie) 与 [网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian)。桌面应用侧的启动与 IPC 细节则见 [Electron 桌面应用架构](20-electron-zhuo-mian-ying-yong-jia-gou)。
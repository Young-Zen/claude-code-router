本章解析 Claude Code Router（CCR）的 Web 管理面：一个由 `packages/core/src/web/management-server.ts` 实现的自包含 HTTP 服务，它既静态托管管理 UI 的构建产物，又暴露一个 JSON-RPC 风格的 `/api/ccr/rpc` 端点，让浏览器中的 UI 能直接调用后端核心能力。这是 CCR 三种运行形态（CLI 服务、Electron 桌面应用、纯 core server）共享的同一套渲染层与后端契约，UI 代码只编写一次，通过「桥接层」在浏览器与 Electron 两个宿主间无缝切换。

Sources: [management-server.ts](packages/core/src/web/management-server.ts#L1-L130)

## 架构总览：单服务双职责

管理服务的核心设计是一个进程承载两种截然不同的角色——静态文件服务器与 RPC 后端。它用 Node 原生的 `http.createServer` 实现，不依赖 Express 等框架，因此在 CLI 与 Electron 环境下都能零依赖启动。服务默认监听 `127.0.0.1:3458`，端口被占用时自动向后探测最多 20 个端口（`listenWithFallback`），保证多实例不会互相冲突。

```mermaid
graph TD
    subgraph 进程["CCR 进程（CLI / Electron / core server）"]
        MS["WebManagementServer<br/>http.createServer"]
        GW["gatewayService<br/>核心网关"]
        CFG["配置仓库<br/>loadAppConfig/saveAppConfig"]
    end

    subgraph 静态["静态托管"]
        HTML["pages/home/index.html"]
        ASSET["assets/*.js / *.css"]
    end

    subgraph RPC["RPC 端点 /api/ccr/rpc"]
        H["rpcHandlers 注册表<br/>~80 个方法"]
    end

    subgraph UI["浏览器管理界面"]
        B["window.ccr 桥<br/>web-client-bridge.js"]
        R["React 应用<br/>pages/home/main.tsx"]
    end

    B -->|"POST JSON {method,args}"| MS
    MS --> H
    H --> GW
    H --> CFG
    MS -->|"GET / 与 /assets/*"| 静态
    R -->|"window.ccr.*()"| B
```

服务在启动时即可选择是否顺带拉起网关（`startGateway` 选项），默认行为是「启动 Web 服务的同时启动网关」，除非显式传入 `--no-gateway`。启动完成后，服务会构造一个携带认证 token 的完整 URL 返回给调用方，用于浏览器打开或打印到终端。关闭时则反向执行清理：停止网关、还原 Claude App 网关配置、关闭请求日志运行时。

Sources: [management-server.ts](packages/core/src/web/management-server.ts#L114-L168)

## 安全模型：认证、主机校验与 CORS

Web 管理服务直接暴露对配置、网关、凭据池的写操作，因此安全边界是设计的第一优先级。它采用三重防护，且各自独立生效。

**第一重：基于 token 的 RPC 认证。** 服务启动时生成（或从 `CCR_WEB_AUTH_TOKEN` 环境变量读取）一个随机的 `base64url` token。该 token 通过两种方式传递给浏览器——作为 URL 查询参数 `ccr_web_token` 注入启动链接，或作为请求头 `x-ccr-web-auth`。RPC 端点对每个请求用 `timingSafeEqual` 做常数时间比较，防止时序侧信道攻击。前端桥接层会从 URL 中提取 token 存入 `sessionStorage`，并主动用 `history.replaceState` 把 token 从地址栏抹除，避免泄露到历史记录。

**第二重：主机头校验。** 服务只接受来自 `localhost`、`127.0.0.1`、`::1` 及绑定的主机名的请求（`isAllowedWebRequestHost`）。如果以通配地址（`0.0.0.0` 或 `::`）绑定，则额外允许任意 IP 字面量主机访问，但 token 认证仍然生效——这是远程部署场景的关键防线。

**第三重：CORS 源限制。** 为了支持文档站配置向导等跨源工具调用 RPC，服务对 `Origin` 进行白名单校验：无条件放行 loopback 源（任意端口），远程源则需显式列入 `CCR_WEB_ALLOWED_ORIGINS`。CORS 的放宽只解除浏览器同源策略，`x-ccr-web-auth` token 仍然强制授权 `/api/ccr/rpc`。

```mermaid
flowchart LR
    Req["HTTP 请求"] --> H1{"主机头合法?"}
    H1 -- 否 --> R403["403 Forbidden host"]
    H1 -- 是 --> CORS{"跨源 Origin?"}
    CORS -- 是 --> HDR["写 CORS 头"]
    HDR --> PATH
    CORS -- 否 --> PATH{"路径?"}
    PATH -- /api/ccr/rpc --> AUTH{"token 有效?"}
    AUTH -- 否 --> R401["401 Unauthorized"]
    AUTH -- 是 --> RPC["分发到 rpcHandlers"]
    PATH -- 静态资源 --> STATIC["sendStaticFile<br/>路径穿越防护"]
```

静态文件的路径穿越防护同样严谨：`sendStaticFile` 将请求路径解析为绝对路径后，校验其必须位于渲染资源根目录之下（`file.startsWith(resolvedRoot + path.sep)`），否则返回 403。所有响应统一附带 `cache-control: no-store` 与 `x-content-type-options: nosniff`，防止敏感配置被缓存或被 MIME 嗅探。

Sources: [management-server.ts](packages/core/src/web/management-server.ts#L170-L247) | [management-server.ts](packages/core/src/web/management-server.ts#L597-L759) | [web-client-bridge.ts](packages/ui/src/web-client-bridge.ts#L60-L88)

## RPC 分发机制与处理器注册表

RPC 协议刻意保持极简：客户端向 `/api/ccr/rpc` 发起 `POST`，请求体为 `{ method: string, args: unknown[] }`，服务端返回 `{ ok: true, value }` 或 `{ ok: false, error }`。这种「一个方法名对应一个函数」的扁平结构，避免了复杂的路由与序列化框架，也让前后端的契约对齐只需维护一份类型定义。

请求处理的守卫链清晰：必须是 `POST`（否则 405）→ 必须是 `application/json`（否则 415）→ token 必须有效（否则 401）→ JSON 解析（失败 400）→ 方法名必须在注册表中（否则 404）。请求体大小上限为 8MB（`maxRpcBodyBytes`），超限即销毁连接，防止内存滥用。

核心是 `rpcHandlers` 这个静态注册表——一个 `Record<string, RpcHandler>`，约 80 个方法，覆盖了 UI 所需的全部后端能力。这些处理器本质上是对 `@ccr/core` 各领域模块的薄封装，真正业务逻辑仍归属各自的模块。下表按领域归类了代表性方法：

| 领域 | 代表性 RPC 方法 | 委托的后端模块 |
| --- | --- | --- |
| 配置 | `getConfig` / `saveConfig` / `saveApiKeys` | `config/config` |
| 网关生命周期 | `startGateway` / `stopGateway` / `restartGateway` | `gateway/service` |
| 供应商 | `probeProvider` / `getProviderPresets` / `checkProviderConnectivity` | `providers/*` |
| 账户与凭据 | `getProviderAccountSnapshots` / `resetCodexRateLimitCredit` | `providers/account-service` |
| 代理 | `getProxyStatus` / `installProxyCertificate` / `restartProxy` | `proxy/service` |
| 可观测性 | `getRequestLogs` / `getRequestLogDetail` / `getAgentAnalysis` | `observability/request-log-store` |
| 用量 | `getUsageStats` | `usage/store` |
| Profile | `applyProfile` / `openProfile` / `stopProfile` | `profiles/*` |
| 插件 | `getPluginMarketplace` / `selectPluginDirectory` | `plugins/*` |
| 路由脚本 | `testRouteScript` / `validateRouteScript` | `gateway/service` |
| 本地代理 | `getLocalAgentProviderCandidates` / `probeLocalAgentProvider` | `agents/local-providers/service` |

值得注意的一个设计细节：`saveConfig` 处理器在真正落盘前会做「代理证书前置检查」——若新配置启用了代理但系统尚未信任 CA 证书，则直接抛错拒绝保存，从源头避免「配置成功但代理无法工作」的静默失败。保存成功后会同步判断是否需要重启网关（`shouldRestartGatewayForRuntimeConfigChange`）、应用 Profile 配置、同步模型自动刷新服务，形成一个完整的配置变更编排流程。

Sources: [management-server.ts](packages/core/src/web/management-server.ts#L247-L322) | [management-server.ts](packages/core/src/web/management-server.ts#L416-L470)

## 前端桥接层：window.ccr 的统一契约

前端 UI 不直接调用 `fetch`，而是通过一个全局的 `window.ccr` 对象访问后端能力。这个对象的类型定义（`Window["ccr"]`）在 `packages/ui/src/types/electron.d.ts` 中集中声明，所有方法签名引用 `@ccr/core/contracts/app` 中的请求/响应类型，因此前后端共享同一套类型约束，方法签名变更会在编译期暴露。

关键在于这个契约存在**两个实现**，UI 对此无感知：

1. **浏览器桥接（web-client-bridge.ts）**：把每个 `window.ccr.xxx()` 方法映射为对 `/api/ccr/rpc` 的 `fetch` 调用。它负责 token 的读取与存储、`trimTrailingUndefined` 参数清洗、以及统一错误处理（404 时给出「CCR 管理服务不可用」的友好提示）。对于 Electron 独有的能力（如 `closeTray`、`showMainWindow`、`onProviderDeepLink` 订阅等），浏览器桥接直接返回空操作或空 Promise，实现「能力降级」。

2. **Electron 预加载桥接（preload.ts）**：通过 `contextBridge` 暴露 `window.ccr`，每个方法转发到对应的 IPC 通道（`@ccr/core/contracts/ipc-channels`）。Electron 版本还额外提供了浏览器环境没有的能力，如 `captureElementPng`、`renderHtmlPng`、`getFilePath`、`onThemePreferenceChanged` 等窗口与文件系统操作。

这种「同一契约、双桥实现」的架构，正是 UI 代码只维护一份、却能同时服务于浏览器模式（`ccr ui`）与桌面模式（Electron）的根本原因。UI 组件只需检查 `window.ccr` 是否存在即可判断当前宿主，并在缺失时（如纯静态预览）回退到 `fallbackConfig` 等兜底数据。

Sources: [electron.d.ts](packages/ui/src/types/electron.d.ts#L95-L173) | [web-client-bridge.ts](packages/ui/src/web-client-bridge.ts#L100-L187)

## UI 渲染层：React 应用与状态编排

管理 UI 是 `packages/ui/src/pages/home` 下的一个 React 18 应用，使用 Base UI（`baseui`）+ Styletron + Tailwind 构建，入口为 `main.tsx`。它被设计成三个独立的「页面」（home、browser、tray），其中 home 是主管理界面，browser 是内置浏览器页，tray 是托盘弹窗页——三者共享 `components/ui` 的基础组件库与 `styles/globals.css`。

主应用 `App.tsx` 是一个庞大的状态编排组件（3000+ 行），持有全局草稿配置（`draftConfig`）、网关状态、代理状态、供应商快照、Profile 运行时状态等数十个 state。它的核心模式是「草稿式编辑 + 显式保存」：用户在 UI 中修改的是本地草稿，点击保存时才调用 `window.ccr.saveConfig()` 将整个配置对象提交后端。这种设计让多标签页编辑、表单校验、以及保存前的本地预处理（如供应商插件占位符替换、Profile 规范化）都能在客户端完成，后端只需原子地接收完整配置。

```mermaid
flowchart TD
    User["用户操作"] --> Draft["本地草稿 draftConfig"]
    Draft --> Validate["客户端规范化<br/>normalizeConfig 等"]
    Validate --> Save["window.ccr.saveConfig()"]
    Save --> Backend["RPC saveConfig 处理器"]
    Backend -->|"落盘 + 重启判断"| GW["网关重启/更新"]
    Backend -->|"applyProfile"| Profile["Profile 应用"]
    Backend -->|"invalidateCache"| Acct["账户快照失效"]
    GW --> Poll["startVisiblePolling 轮询刷新"]
```

状态刷新采用「可见性感知轮询」：`startVisiblePolling` 在文档隐藏时暂停轮询、恢复可见时立即刷新，且通过 `preserveEqualPollingSnapshot` 做深度相等比较，仅在快照真正变化时触发 React 重渲染，避免高频轮询造成无谓的性能开销。这种轮询驱动（而非 WebSocket 推送）的选择，使得浏览器模式与 Electron 模式共用同一套刷新逻辑，降低了实现复杂度。

导航结构按「Workspace / Setup / Monitor / Advanced」四个分组组织，将 Overview（工作台）、Providers/Profile/Routing（配置）、Logs/Observability（监控）、Virtual-models/Models/Api-keys/Extensions（高级）等视图归类呈现，形成清晰的信息架构。

Sources: [main.tsx](packages/ui/src/pages/home/main.tsx#L1-L19) | [App.tsx](packages/ui/src/pages/home/App.tsx#L168-L200) | [polling.ts](packages/ui/src/pages/home/shared/polling.ts#L1-L92) | [layout.tsx](packages/ui/src/pages/home/components/layout.tsx#L27-L42)

## 构建与装配：从源码到 renderer 产物

Web 管理服务本身不包含 UI 源码，而是从 `__dirname/../renderer` 目录读取**预构建的**静态产物。这意味着 UI 必须先通过 `npm run build:assets`（调用 `build/build.mjs`）编译打包，管理服务才能正常托管。

装配的关键在 `build/esbuild.config.mjs`：它把 `pages/home/index.html` 复制到 renderer 输出目录，并在 HTML 的模块脚本标签之前**注入** `<script src="../../assets/web-client-bridge.js"></script>`。这个桥接脚本单独从 `packages/ui/src/web-client-bridge.ts` 用 esbuild 编译为 `assets/web-client-bridge.js`，因此它先于 React 应用加载、先于任何 UI 组件初始化 `window.ccr`，保证 React 挂载时桥已就绪。

管理服务端 `sendHomeHtml` 也做了防御性处理：若 HTML 中缺少 `web-client-bridge.js` 引用（例如旧版构建产物），会在服务时动态注入，并在 HTML 缺失时返回明确的错误提示「Run npm run build:assets first」。这种「构建期注入 + 服务期兜底」的双保险，确保桥接层永远存在。

```mermaid
flowchart LR
    subgraph Build["构建期 npm run build:assets"]
        TS["web-client-bridge.ts"] -->|esbuild| BRIDGE["assets/web-client-bridge.js"]
        HTML["pages/home/index.html"] -->|copyRendererHtml<br/>注入 script 标签| OUT["renderer/pages/home/index.html"]
    end
    subgraph Runtime["运行期 management-server"]
        OUT -->|sendHomeHtml| HTTP["HTTP 响应"]
        BRIDGE -->|sendStaticFile| HTTP
    end
```

`index.html` 中声明了严格的 CSP（Content Security Policy）：`script-src 'self'` 禁止内联脚本、`connect-src` 仅允许 `self` 与 loopback 的 HTTP/WS 连接、`object-src 'none'` 禁用对象嵌入。这套 CSP 与前述的安全模型相互印证，共同构成纵深防御。

Sources: [esbuild.config.mjs](build/esbuild.config.mjs#L60-L160) | [management-server.ts](packages/core/src/web/management-server.ts#L570-L596) | [index.html](packages/ui/src/pages/home/index.html#L1-L17)

## 三种运行入口：同一服务的不同宿主

`startWebManagementServer` 被三处调用，分别对应 CCR 的三种运行形态：

**1. CLI 服务模式（`ccr ui` / `ccr start`）。** `packages/cli/src/cli.ts` 中的 `runWebServer` 直接调用管理服务。它引入了「守护子进程」概念：`ccr start` 会 `spawn` 一个 detached 子进程（携带 `CCR_SERVICE_INSTANCE_TOKEN`），将服务状态（pid、url、token）写入 `service.json` 文件，后续 `ccr ui` 通过 `verifyServiceState` 检测已有服务并复用，避免重复启动。若服务因空闲超时（Profile 网关无租约超过宽限期）自动关闭，子进程的 lease 监视器会优雅退出。

**2. Electron 桌面模式。** Electron 的 `windows.ts` 用 `loadURL` 直接以 `file://` 协议加载 `renderer/pages/home/index.html`，此时 `window.ccr` 由 `preload.ts` 通过 IPC 提供，而非 web-client-bridge。也就是说，Electron 模式下**不启动** HTTP 管理服务，UI 直接与主进程 IPC 通信。

**3. 纯 core server 模式（`ccr-core-server`）。** `packages/core/src/entrypoints/server.ts` 是一个最小化的独立入口，仅解析命令行参数（`--host`、`--port`、`--no-gateway`）后启动管理服务，适用于 Docker 或远程部署场景，由环境变量 `CCR_WEB_AUTH_TOKEN` 提供 token。

| 运行形态 | 入口文件 | UI 加载方式 | window.ccr 实现 |
| --- | --- | --- | --- |
| `ccr ui` / `ccr start` | `packages/cli/src/cli.ts` | HTTP 服务托管 | web-client-bridge |
| Electron 桌面 | `packages/electron/src/main/windows.ts` | file:// 直载 | preload.ts（IPC） |
| `ccr-core-server` | `packages/core/src/entrypoints/server.ts` | HTTP 服务托管 | web-client-bridge |

这种「服务与宿主解耦」的分层，让核心网关逻辑、管理 UI、以及 HTTP 服务各自独立演进：CLI 与 core server 共享完整的 HTTP 栈，Electron 则以更直接的 IPC 路径复用同一套 UI 与契约类型。

Sources: [cli.ts](packages/cli/src/cli.ts#L371-L450) | [cli.ts](packages/cli/src/cli.ts#L480-L540) | [server.ts](packages/core/src/entrypoints/server.ts#L1-L60) | [windows.ts](packages/electron/src/main/windows.ts#L101-L101)

## 小结与延伸阅读

Web 管理服务与 UI 是 CCR「前后端一体」的典型体现：一个无框架的 Node HTTP 服务同时承担静态托管与 RPC 后端，一份 React UI 通过双桥实现同时服务浏览器与 Electron 宿主，安全模型（token 认证 + 主机校验 + CORS + CSP + 路径穿越防护）贯穿始终。理解本章后，建议沿以下路径深入：

- 若想了解 UI 中供应商、路由、Profile 等视图操作背后调用的核心逻辑，请阅读 [供应商预设与目录体系](10-gong-ying-shang-yu-she-yu-mu-lu-ti-xi) 与 [路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi)。
- 若想理解 Electron 模式下 `window.ccr` 的 IPC 实现细节，请阅读 [IPC 通道与主进程服务](21-ipc-tong-dao-yu-zhu-jin-cheng-fu-wu) 与 [Electron 桌面应用架构](20-electron-zhuo-mian-ying-yong-jia-gou)。
- 若想了解 `ccr ui` 背后的守护进程与配置文件管理，请阅读 [CLI 入口与配置文件管理](23-cli-ru-kou-yu-pei-zhi-wen-jian-guan-li)。
- 若想了解 UI 构建产物如何被打包进各发行版，请阅读 [构建、打包与发布流程](24-gou-jian-da-bao-yu-fa-bu-liu-cheng)。
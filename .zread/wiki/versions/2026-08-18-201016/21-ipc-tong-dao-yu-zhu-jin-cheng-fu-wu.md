本文档剖析 Claude Code Router（CCR）桌面应用的主进程架构：渲染进程如何通过受限的 IPC 通道调用主进程能力，以及主进程如何编排核心服务（网关、代理、托盘、更新、内置浏览器等）的生命周期。核心结论是：**主进程是一层薄薄的"门面（facade）"**，几乎所有业务逻辑都下沉到 `@ccr/core` 包，Electron 主进程只负责把操作系统级能力（对话框、窗口、托盘、系统证书、shell）暴露给渲染层，并统一管理服务的启动、重启与优雅退出。

Sources: [main.ts](packages/electron/src/main/main.ts#L1-L99)

## 进程边界与安全模型

主进程入口 `main.ts` 的职责极为克制：它在应用 `ready` 之前只做三件事——注入 socket 兼容层、标记桌面运行时、解析并设置运行时路径（`appData`、`home`、`userData`）。真正的初始化逻辑被延迟加载到 `main-app.js`，这种**动态导入（`void import("./main-app.js")`）** 设计让主进程能在加载任何重型依赖之前先挂载全局异常处理，从而在 `better-sqlite3` 等原生模块加载失败时弹出可读的错误对话框而不是直接崩溃。此外，它还通过 `CCR_INTERNAL_APP_DATA_DIR`、`CCR_INTERNAL_HOME_DIR`、`CCR_INTERNAL_USER_DATA_DIR` 三个环境变量允许外部覆盖运行时路径，并在 userData 目录不一致时自动迁移目录内容。

Sources: [main.ts](packages/electron/src/main/main.ts#L11-L73)

渲染进程的安全边界由 `windows.ts` 中的 `webPreferences` 严格约束。主窗口与插件应用窗口都设置了 `contextIsolation: true`、`nodeIntegration: false`、`sandbox: true`、`webSecurity: true`，这意味着渲染进程运行在沙箱中，**无法直接访问 Node.js API 或 Electron 原生模块**，唯一的桥接途径就是通过 preload 脚本注入到 `window` 全局对象上的受控 API。主窗口加载的 preload 是 `preload.js`，而插件应用窗口则使用独立的 session 分区（`partition: pluginAppSessionPartition`）以隔离其缓存、Cookie 和本地存储。

Sources: [windows.ts](packages/electron/src/main/windows.ts#L61-L80)

```mermaid
graph LR
    subgraph Renderer["渲染进程（沙箱）"]
        UI["Web UI<br/>window.ccr"]
        BROWSER["内置浏览器<br/>window.ccrBrowser"]
    end
    subgraph Preload["Preload 脚本"]
        P1["preload.ts<br/>contextBridge"]
        P2["browser-preload.ts<br/>contextBridge"]
    end
    subgraph Main["主进程"]
        IPC["ipc.ts<br/>ipcMain.handle 注册"]
        SRV["核心服务门面<br/>gatewayService / proxyService"]
        OS["OS 能力<br/>dialog / shell / tray / windows"]
    end
    UI -->|"invoke(channel)"| P1 -->|"ipcRenderer.invoke"| IPC
    BROWSER -->|"invoke(channel)"| P2 -->|"ipcRenderer.invoke"| IPC
    IPC --> SRV
    IPC --> OS
    SRV -->|"push: webContents.send"| P1
    SRV -->|"push: webContents.send"| P2
```

## IPC 通道契约：单一事实来源

所有通道名都集中定义在 `packages/core/src/contracts/ipc-channels.ts` 的 `IPC_CHANNELS` 常量对象中，并统一以 `ccr:app:*` 和 `ccr:browser:*` 命名空间前缀区分。这是一个关键架构决策：**通道字符串不是散落在各处硬编码，而是放在 `@ccr/core` 包中作为"契约"**，供主进程（`ipcMain.handle`）、preload（`ipcRenderer.invoke`）与类型定义（`contracts/app.ts` 的请求/响应类型）三方共享引用。这种集中化保证了主进程注册的通道与 preload 暴露的方法名、参数类型永远对齐，任何通道增删都只需改这一处。

Sources: [ipc-channels.ts](packages/core/src/contracts/ipc-channels.ts#L1-L94)

通道分为两大族类，约 82 个 `app` 通道（涵盖配置、网关、代理、供应商、日志、更新、托盘等）与 13 个 `browser` 通道（内置浏览器的导航与标签管理）。下表归纳了通道的主要功能域与代表性通道：

| 功能域 | 命名前缀示例 | 典型通道 | 主进程处理器依赖的服务 |
| --- | --- | --- | --- |
| 应用元信息 | `appGetInfo` | 返回版本、平台、可执行路径 | 无（纯读取） |
| 配置读写 | `appGetConfig` / `appSaveConfig` | 加载/保存应用配置 | `loadAppConfig` / `saveAppConfig` |
| 网关生命周期 | `appStartGateway` / `appRestartGateway` / `appStopGateway` | 控制核心网关进程 | `gatewayService` |
| 代理与证书 | `appGetProxyStatus` / `appInstallProxyCertificate` | 查询代理状态、安装 CA | `proxyService` |
| 供应商管理 | `appGetProviderPresets` / `appProbeProvider` | 获取预设、探测供应商 | `@ccr/core/providers/*` |
| 可观测性 | `appGetRequestLogs` / `appGetUsageStats` | 查询请求日志与用量 | `@ccr/core/observability` / `usage` |
| 更新服务 | `appUpdateCheck` / `appUpdateDownload` | 检查、下载、安装更新 | `appUpdateService` |
| 系统集成 | `appOpenExternal` / `appSelectPluginDirectory` | 打开外部链接、选择目录 | `shell` / `dialog` |

Sources: [ipc-channels.ts](packages/core/src/contracts/ipc-channels.ts#L1-L94)

## 请求/响应通道：`ipcMain.handle` 与 `invoke` 模式

绝大多数通道采用 Electron 的**请求/响应（request/response）语义**，通过 `ipcMain.handle(channel, handler)` 注册一个返回 Promise 的处理器，渲染进程用 `ipcRenderer.invoke(channel, ...args)` 发起调用并等待结果。`ipc.ts` 中的处理器签名高度统一：`(event, request) => result`，其中 `event.sender` 用于反向定位发起调用的窗口，例如 `appSelectPluginDirectory` 通过 `BrowserWindow.fromWebContents(event.sender)` 获取父窗口以正确挂载对话框。

Sources: [ipc.ts](packages/electron/src/main/ipc.ts#L69-L193)

处理器几乎不做业务逻辑，而是**直接委托给 `@ccr/core` 包导出的函数或本地服务对象**。一个典型案例是 `appSaveConfig`：它依次执行「读取旧配置 → 校验证书 → 保存配置 → 同步启动项 → 同步 Claude App 网关配置 → 判断是否需要重启网关 → 应用 profile → 同步内置浏览器代理 → 刷新托盘图标 → 失效账户快照缓存 → 触发模型自动刷新」，这条链清晰地展示了主进程作为**编排器**而非实现者的定位——真正的配置持久化（`saveAppConfig`）、网关重启判断（`shouldRestartGatewayForRuntimeConfigChange`）、profile 应用（`applyProfileConfig`）全部来自 core 包。

Sources: [ipc.ts](packages/electron/src/main/ipc.ts#L312-L359)

对于需要**访问操作系统能力**的通道，主进程才会亲自处理。`appSelectPluginDirectory` 使用 `dialog.showOpenDialog` 打开原生目录选择器并检查插件目录结构；`appOpenExternal` 用 `shell.openExternal` 打开外部链接，但会先用 `new URL()` 校验协议，只放行 `http:` 与 `https:`，防止渲染层诱导主进程打开任意危险协议。

Sources: [ipc.ts](packages/electron/src/main/ipc.ts#L174-L193)

## 事件推送通道：`webContents.send` 反向通知

除请求/响应外，主进程还通过 `webContents.send` 主动向渲染进程**推送**状态变更。这些推送事件与请求通道同样复用 `IPC_CHANNELS` 中的常量名，但方向相反。主要推送点如下：

| 推送通道 | 发送者 | 触发场景 |
| --- | --- | --- |
| `appThemePreferenceChanged` | `tray-controller.ts` | 主题偏好变更后刷新托盘窗口材质 |
| `appUpdateStatusChanged` | `update-service.ts` | 更新状态（检查/下载/安装进度）变化 |
| `appProviderDeepLink` | `deep-link.ts` | 收到供应商 OAuth 深链接回调 |
| `appBeforeQuit` | `windows.ts` | 应用即将退出时广播 |
| `appOpenSettings` / `appOpenUpdate` | `app-menu.ts` | 菜单栏触发打开设置/更新页 |
| `browserStateChanged` | `built-in-browser.ts` | 内置浏览器标签/导航状态变化 |

Sources: [tray-controller.ts](packages/electron/src/main/tray-controller.ts#L145-L153), [update-service.ts](packages/electron/src/main/update-service.ts#L313), [deep-link.ts](packages/electron/src/main/deep-link.ts#L91), [windows.ts](packages/electron/src/main/windows.ts#L271-L277)

广播机制统一由 `windowsManager.broadcast(channel, payload)` 提供，它会遍历所有存活窗口并逐个 `webContents.send`。而 `built-in-browser.ts` 的 `sendState()` 则做**定点推送**，只发给内置浏览器窗口自身，且通过 `assertBrowserSender` 校验请求确实来自该窗口，防止其他渲染上下文冒用浏览器控制通道。

Sources: [windows.ts](packages/electron/src/main/windows.ts#L271-L277), [built-in-browser.ts](packages/electron/src/main/built-in-browser.ts#L881-L891)

## Preload 桥接层：`contextBridge` 与错误本地化

`preload.ts` 通过 `contextBridge.exposeInMainWorld("ccr", {...})` 把约 70 个方法注入到 `window.ccr`，每个方法都是对 `invoke(IPC_CHANNELS.xxx, ...args)` 的薄封装。`invoke` 辅助函数做了两件关键的事：其一，用 `ipcRenderer.invoke` 发起调用；其二，在 `.catch` 中通过 `localizedIpcError` 把主进程抛出的错误**翻译成本地化语言**——它调用 `formatLocalizedErrorMessage(browserErrorI18nLanguage(), error)` 生成本地化消息，并保留原始错误堆栈（仅替换消息文本），这样 UI 层既能显示用户可读的错误，又不丢失调试信息。

Sources: [preload.ts](packages/electron/src/main/preload.ts#L89-L101)

preload 还暴露了一组 **`on*` 事件订阅方法**，用于接收主进程的推送。它们的共同模式是：注册 `ipcRenderer.on(channel, handler)` 监听，并**返回一个取消订阅函数**（内部调用 `removeListener`），供 React 组件的 `useEffect` 清理函数使用，避免内存泄漏。值得注意的是 `getFilePath` 方法没有走 IPC 通道，而是直接调用 `webUtils.getPathForFile`——这是 Electron 提供的同步 API，用于把渲染层拖拽得到的 `File` 对象转换为真实文件系统路径。

Sources: [preload.ts](packages/electron/src/main/preload.ts#L179-L209)

内置浏览器使用**独立的 preload 脚本** `browser-preload.ts`，暴露的是 `window.ccrBrowser` 命名空间，与主 UI 的 `window.ccr` 完全隔离。它只暴露 13 个与浏览器导航/标签相关的方法（`navigate`、`back`、`forward`、`reload`、`newTab`、`closeTab`、`selectTab`、`getState` 等）以及一个 `onStateChanged` 订阅。这种**双 preload 分离**确保了内置浏览器窗口（加载的是受控网页内容）无法访问主 UI 的敏感能力（如配置保存、证书安装）。

Sources: [browser-preload.ts](packages/electron/src/main/browser-preload.ts#L5-L22)

## 主进程服务编排：`main-app.ts` 生命周期

`main-app.ts` 是主进程的**编排中枢**，负责把各个独立服务组装成协调一致的生命周期。它首先通过 `app.requestSingleInstanceLock()` 实现单实例锁：若拿不到锁则直接退出，否则进入 `startPrimaryInstance()`。在 `app.whenReady()` 回调中，它按严格顺序初始化：加载配置 → 应用原生主题 → 配置代理桌面集成 → 准备 CLI 启动器 → 设置应用菜单 → 创建主窗口 → 启动托盘与更新服务 → 启动受配置的服务。

Sources: [main-app.ts](packages/electron/src/main/main-app.ts#L23-L120)

`startConfiguredServices` 是服务启动的核心，它通过 `startServicesPromise` 保证**启动流程幂等**（并发调用只执行一次）。启动链依次：同步 Claude App 网关配置 → 确保 CLI 启动器 → 同步开机启动项 → `gatewayService.ensureStarted(config)` 启动网关 → 网关运行后应用 profile → 按需激活系统代理 → 同步模型自动刷新。每一步都用独立的 `try/catch` 包裹，单步失败不会阻断后续步骤，只在控制台记录错误。

Sources: [main-app.ts](packages/electron/src/main/main-app.ts#L213-L259)

优雅退出是主进程服务编排的另一个重点。`before-quit` 与 `will-quit` 事件都会被 `preventDefault` 拦截，转而进入 `prepareAndQuit → stopServicesForQuit` 流程，该流程通过 `quitPrepared` 标志防止重复退出。`stopServicesForQuit` 的清理顺序体现了依赖的反向：先停止模型自动刷新 → 停止网关（`gatewayService.stop` 内部会级联停止代理、插件、后端服务）→ 刷新并关闭请求日志 → 恢复全局 profile 配置 → 恢复 Claude App 网关配置 → 销毁托盘。更新安装场景（`prepareForUpdateInstall`）复用同一清理链路，确保安装更新前服务已完全停止。

Sources: [main-app.ts](packages/electron/src/main/main-app.ts#L96-L211)

## 核心服务对象：网关、代理与本地服务

主进程持有的核心服务对象可分为两类：**来自 `@ccr/core` 的共享单例**与**Electron 专属的本地服务**。`gatewayService` 是前者最重要的代表——它负责管理子进程形式的核心网关（`ensureStarted`/`restart`/`stop`/`updateConfig`/`getStatus`），并接受两个 Electron 专属集成注入：`setBrowserAutomationMcpIntegration(browserAutomationMcpService)` 与 `setBrowserWebSearchMcpIntegration(browserWebSearchMcpService)`，这两个注入发生在 `startPrimaryInstance` 的最开头，使核心网关能够通过 Electron 窗口执行浏览器自动化与网页搜索 MCP 能力。

Sources: [main-app.ts](packages/electron/src/main/main-app.ts#L37-L40), [gateway-service.ts](packages/core/src/gateway/application/gateway-service.ts#L119-L123)

```mermaid
graph TB
    subgraph Electron["Electron 专属本地服务（packages/electron/src/main）"]
        TRAY["tray-controller"]
        UPD["update-service"]
        WIN["windows"]
        DL["deep-link"]
        BIB["built-in-browser"]
        MNU["app-menu"]
        NT["native-theme"]
        LAL["launch-at-login"]
        BA["browser-automation-mcp"]
        WS["electron-web-search-mcp"]
    end
    subgraph Core["@ccr/core 共享单例"]
        GW["gatewayService"]
        PX["proxyService"]
        CFG["config / onboarding"]
        ACC["account-service"]
        PRV["providers/*"]
        OBS["observability / usage"]
    end
    IPC["ipc.ts"] --> GW
    IPC --> PX
    IPC --> TRAY
    IPC --> UPD
    IPC --> WIN
    IPC --> BIB
    GW -->|"注入集成"| BA
    GW -->|"注入集成"| WS
    PX -->|"setDesktopIntegration"| WIN
    MNU --> WIN
    TRAY --> WIN
```

`proxyService` 的桌面集成通过 `setDesktopIntegration` 回调注入——它告诉代理服务"如何在 macOS 上请求证书安装权限"以及"如何用文件管理器定位证书文件"，把平台特定的 UI 行为（`dialog.showMessageBox`、`shell.showItemInFolder`）从 core 包中解耦出去。`appSaveConfig` 在启用代理时会先检查证书信任状态，若证书未被信任则直接抛出错误并回滚，避免配置了不可用的代理模式。

Sources: [main-app.ts](packages/electron/src/main/main-app.ts#L122-L145), [ipc.ts](packages/electron/src/main/ipc.ts#L312-L319)

## 窗口管理与内置浏览器 IPC 表面

`WindowsManager` 用一个 `Map<WindowName, BrowserWindow>` 管理所有窗口，窗口名以 `main` 或 `plugin-app:{id}` 区分。主窗口采用 `show: false` + `ready-to-show` 延迟显示策略避免白屏闪烁；关闭行为按平台区分——非 macOS 上 `window-all-closed` 会退出应用，而 macOS 上主窗口关闭时只是隐藏（通过拦截 `close` 事件并 `preventDefault`）。`resolveRendererUrl` 通过 `pathToFileURL` 把渲染产物路径解析为 `file://` URL，指向构建目录下的 `renderer/pages/home/index.html`。

Sources: [windows.ts](packages/electron/src/main/windows.ts#L44-L118)

内置浏览器的 IPC 表面（`ccrBrowser`）由 `built-in-browser.ts` 服务实现，它用 `WebContentsView` 管理标签页。`browserStateChanged` 推送的触发点是 `sendState()`，它在每次导航、标签切换后调用，把最新的 `BuiltInBrowserState`（包含标签列表、当前选中标签、导航状态等）同步给渲染层。所有浏览器控制通道都先经过 `assertBrowserSender` 校验，确认请求确实来自内置浏览器窗口的 `webContents`，否则抛出"仅内置浏览器窗口可用"的错误，从而把浏览器控制能力限制在可信上下文内。

Sources: [built-in-browser.ts](packages/electron/src/main/built-in-browser.ts#L881-L895)

## 小结与阅读建议

IPC 通道与主进程服务的架构可以概括为一句话：**契约集中在 core 包、实现下沉到 core 包、Electron 主进程只做操作系统能力的门面与生命周期的编排**。理解这一层之后，建议按以下顺序继续深入：

- 若要理解 `gatewayService` 背后子进程网关的启动与监督机制，阅读 [整体架构与 Monorepo 结构](5-zheng-ti-jia-gou-yu-monorepo-jie-gou) 与 [网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian)。
- 若要理解 `proxyService` 与系统证书的桌面集成细节，阅读 [本地代理与系统证书](18-ben-di-dai-li-yu-xi-tong-zheng-shu)。
- 若要理解 `appUpdateService`、托盘、窗口等桌面专属能力的完整行为，阅读 [Electron 桌面应用架构](20-electron-zhuo-mian-ying-yong-jia-gou)。
- 若要理解渲染层（Web UI）如何消费 `window.ccr` 与 `window.ccrBrowser`，阅读 [Web 管理服务与 UI](22-web-guan-li-fu-wu-yu-ui)。
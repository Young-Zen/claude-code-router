本页深入剖析 Claude Code Router 的 Electron 桌面外壳（`@claude-code-router/electron` 包）的整体架构。桌面应用并非独立的业务实现，而是一个「宿主层」——它把 `@ccr/core` 中的网关、供应商、代理、用量统计等核心服务装配进 Electron 主进程，再通过受控的 IPC 桥接暴露给沙箱化的渲染层 UI。理解这一层的关键在于把握三条主线：**启动与生命周期编排**（主进程如何按序拉起服务并优雅退出）、**窗口与渲染层隔离**（多窗口管理 + preload 桥接）、以及**系统集成能力**（托盘、深链、自动更新、代理证书等）。

```mermaid
flowchart TB
    subgraph ElectronMain["Electron 主进程 (packages/electron/src/main)"]
        main["main.ts<br/>运行时初始化与路径迁移"]
        mainapp["main-app.ts<br/>生命周期编排与服务装配"]
        ipc["ipc.ts<br/>IPC 通道注册"]
        windows["windows.ts<br/>窗口管理器"]
        tray["tray-controller.ts<br/>托盘与用量弹窗"]
        update["update-service.ts<br/>自动更新"]
        deeplink["deep-link.ts<br/>ccr:// 深链"]
    end

    subgraph Core["@ccr/core (跨运行时核心服务)"]
        gateway["gatewayService 网关"]
        proxy["proxyService 本地代理"]
        config["config 配置与存储"]
        usage["usage/store 用量统计"]
        providers["providers 供应商/账户"]
    end

    subgraph Renderer["渲染层 (packages/ui)"]
        home["pages/home 主界面"]
        trayUI["pages/tray 托盘弹窗"]
        browserUI["pages/browser 内置浏览器"]
    end

    main --> mainapp
    mainapp --> ipc
    mainapp --> windows
    mainapp --> tray
    mainapp --> update
    mainapp --> deeplink
    mainapp --> gateway
    mainapp --> proxy
    mainapp --> config
    mainapp --> usage
    mainapp --> providers
    ipc --> gateway
    ipc --> proxy
    ipc --> usage
    windows --> home
    tray --> trayUI
    ipc -. "preload 桥接" .-> home
    ipc -. "preload 桥接" .-> trayUI
```

## 运行时初始化与单实例约束

桌面应用的真正入口是 `main.ts`，它在导入 `main-app.ts` 之前先完成三项「地基」工作：安装 `Socket.setTypeOfService` 的兼容补丁（规避某些平台对网络 socket QoS 设置抛出的 `EINVAL` 错误）、通过环境变量 `CCR_DESKTOP_APP` 标记当前为桌面运行时、以及设置运行时路径。路径设置尤为关键——桌面应用通过 `setRuntimeAppPaths` 将 Electron 的 `appData`、`home`、`userData` 路径注入核心运行时，并在 `configureRuntimeUserDataPath` 中执行一次性的数据目录迁移：若 Electron 默认的 `userData` 与共享数据目录不在同一文件系统路径，则把旧目录内容拷贝到新目录并重设 `app.setPath("userData")`。这一步保证了桌面版与 CLI 版共享同一份配置与数据库。启动阶段的任何异常（包括 `better-sqlite3` 原生模块加载失败）都会被 `reportFatalStartupError` 捕获，以平台对话框形式呈现后调用 `app.exit(1)` 退出。

Sources: [main.ts](packages/electron/src/main/main.ts#L1-L99)

单实例锁在 `main-app.ts` 中通过 `app.requestSingleInstanceLock()` 获取：若未能拿到锁则直接退出，否则进入 `startPrimaryInstance`。当用户二次启动应用时，`second-instance` 事件会唤起主窗口、将新命令行参数交给深链服务处理，并确保已配置的系统代理模式处于激活状态。这种「单主进程 + 事件驱动的再激活」模式避免了多个网关实例争抢同一端口或系统代理。

Sources: [main-app.ts](packages/electron/src/main/main-app.ts#L25-L80)

## 主进程生命周期与服务编排

`main-app.ts` 是整个桌面应用的「编排中枢」，其职责是把 `@ccr/core` 提供的服务按正确顺序装配并注入 Electron 特有的集成能力。`app.whenReady()` 后的启动序列为：加载应用配置 → 应用原生主题偏好 → 读取 onboarding 完成状态 → 配置代理的桌面集成回调（macOS 证书安装授权弹窗、在文件管理器中定位文件）→ 准备 `ccr` CLI 启动器 → 构建应用菜单 → 创建主窗口 → 启动托盘控制器与自动更新服务 → 最后通过 `startConfiguredServices` 拉起核心服务。

Sources: [main-app.ts](packages/electron/src/main/main-app.ts#L54-L106)

`startConfiguredServices` 是核心服务的统一启动入口，以 Promise 单例化避免重复启动。其内部顺序为：同步 Claude App 网关配置 → 安装 `ccr` CLI 启动器 → 同步开机自启设置 → `gatewayService.ensureStarted(config)` 启动网关 → 网关运行成功后应用 profile 配置（排除 `zcode` 客户端）→ 若启用系统代理则 `ensureSystemProxyActive` → 最后同步供应商模型自动刷新。网关的浏览器自动化 MCP 与网络搜索 MCP 集成在更早阶段就已通过 `gatewayService.setBrowserAutomationMcpIntegration` 和 `setBrowserWebSearchMcpIntegration` 注入，这使得桌面版能够利用 Electron 的浏览器能力为网关提供 MCP 服务。

Sources: [main-app.ts](packages/electron/src/main/main-app.ts#L30-L33)

退出流程同样经过精心编排。`before-quit` 与 `will-quit` 事件会触发 `prepareAndQuit`，它调用 `stopServicesForQuit` 执行逆序清理：停止供应商模型自动刷新 → `gatewayService.stop`（带 30 秒的代理恢复超时）→ 刷新请求日志运行时 → 恢复全局 profile 配置 → 恢复 Claude App 网关配置 → 销毁托盘控制器。整个过程通过 `quitPrepared` 标志防止重复执行，而 `SIGINT`/`SIGTERM` 信号则走独立的 `handleTerminationSignal` 路径，以 `130`/`143` 退出码结束进程。

Sources: [main-app.ts](packages/electron/src/main/main-app.ts#L118-L200)

## 窗口管理器与渲染层隔离

`windows.ts` 中的 `WindowsManager` 采用单例模式，用一个 `Map<WindowName, BrowserWindow>` 维护所有窗口。桌面应用包含两类窗口：**主窗口**（加载 `pages/home/index.html`，即 Web 管理 UI）与**插件应用窗口**（`plugin-app:<id>` 命名，加载各插件自身的远程页面）。两类窗口共享一致的安全基线——`contextIsolation: true`、`nodeIntegration: false`、`sandbox: true`、`webSecurity: true`，渲染进程只能通过 preload 脚本暴露的白名单 API 与主进程交互。

Sources: [windows.ts](packages/electron/src/main/windows.ts#L60-L120)

主窗口的尺寸策略体现了两阶段 UX：onboarding 未完成时窗口以默认 1180×760 的居中尺寸出现，完成后则 `getMainWindowScreenBounds` 直接铺满主显示器工作区。macOS 下主窗口采用 `titleBarStyle: "hiddenInset"` 隐藏标题栏并自定义红绿灯位置；Windows 平台则在关闭窗口时拦截 `close` 事件改为隐藏（`shouldHideMainWindowOnClose`），使应用常驻托盘。插件应用窗口额外使用独立的持久化 session 分区（`persist:ccr-plugin-app-<id>`）隔离各插件的 Cookie 与存储，并通过 `setWindowOpenHandler`、`will-navigate`、`did-fail-load` 等事件做导航安全控制——外部链接一律交给系统浏览器打开，加载失败则渲染内联的错误页。

Sources: [windows.ts](packages/electron/src/main/windows.ts#L120-L290)

## IPC 桥接与 preload 契约

`preload.ts` 是渲染层与主进程之间的唯一通信契约。它通过 `contextBridge.exposeInMainWorld("ccr", ...)` 暴露一个类型安全的方法集，每个方法内部都调用 `ipcRenderer.invoke(channel, ...args)`，并在错误发生时用 `formatLocalizedErrorMessage` 将错误信息本地化后重新抛出。这个 `ccr` 对象覆盖了配置读写（`getConfig`/`saveConfig`/`saveApiKeys`）、网关控制（`startGateway`/`stopGateway`/`restartGateway`）、供应商探测（`probeProvider`/`checkProviderConnectivity`）、用量与日志查询（`getUsageStats`/`getRequestLogs`）、代理管理（`installProxyCertificate`/`getProxyStatus`）等数十个能力，同时还提供了 `onBeforeQuit`、`onProviderDeepLink`、`onThemePreferenceChanged` 等主进程向渲染层推送事件的订阅接口。

Sources: [preload.ts](packages/electron/src/main/preload.ts#L65-L210)

主进程侧的 `ipc.ts` 是 `preload` 调用的落地实现，规模庞大（约 1500 行），采用「薄封装」模式——绝大多数 handler 只是把参数透传给 `@ccr/core` 的对应服务并返回结果，Electron 特有逻辑（如文件对话框、窗口定位、系统对话框）才在这里实现。例如 `appSelectPluginDirectory` 使用 `dialog.showOpenDialog` 选择插件目录，`appCaptureElementPng` 需要从 `event.sender` 反查所属 `BrowserWindow` 再截图。这种「核心逻辑下沉到 core、Electron 适配留在主进程」的分层，使得同一套核心服务可以同时驱动 CLI、Web 与桌面三种入口。

Sources: [ipc.ts](packages/electron/src/main/ipc.ts#L1-L200)

## 托盘控制器与用量弹窗

`tray-controller.ts` 实现了桌面版最贴近用户日常的功能——系统托盘。托盘图标支持多种偏好：`random`（每日随机紫/橙/青三种吉祥物图标）、固定图标、以及 `progress`（按账户余额进度渲染图标）。托盘标题实时显示当日 Token 用量总量，通过 `onUsageRecorded` 订阅用量写入事件并结合 15 秒的定时器周期刷新。

Sources: [tray-controller.ts](packages/electron/src/main/tray-controller.ts#L45-L85)

托盘交互分为三层：单击切换用量弹窗（`popover`）、双击唤起主窗口、右键弹出上下文菜单（打开应用/显示用量/退出）。用量弹窗是一个 `alwaysOnTop` 的无边框 `BrowserWindow`，加载 `pages/tray` 渲染层，设置 `setVisibleOnAllWorkspaces` 使其在所有工作区可见，并通过 blur 事件在失焦时自动隐藏。macOS 下托盘激活会短暂抑制主窗口的自动唤起（`trayActivationSuppressMs = 750`），避免用户点击托盘时主窗口抢占焦点。

Sources: [tray-controller.ts](packages/electron/src/main/tray-controller.ts#L200-L300)

## 深链服务与插件应用唤起

`deep-link.ts` 处理 `ccr://` 协议，它注册应用为默认协议客户端并监听 `open-url` 事件。深链分为两类：**供应商导入深链**（provider deep link）会被暂存到 `pendingProviderRequests` 队列，待渲染层就绪后通过 `appGetPendingProviderDeepLinks` 消费；**插件应用深链**（`ccr://plugin/<id>/...`）则触发 `openPluginRequest`，其流程为：同步 Claude App 网关配置 → 解析插件应用 → 确保网关运行 → 探测插件应用 URL 可达性（必要时重启网关）→ 调用 `windowsManager.openPluginAppWindow` 打开独立窗口。对于 `claude-design` 这类需要浏览器自动化的插件，还会额外装配 CDP 后端选项。

Sources: [deep-link.ts](packages/electron/src/main/deep-link.ts#L28-L160)

## 自动更新服务

`update-service.ts` 封装了 `electron-updater`，实现了「检查 → 下载 → 安装」的完整更新状态机。默认更新源为 GitHub Releases（通过 `electron-builder.json` 的 `publish` 配置），也支持通过 `CCR_UPDATE_FEED_URL` 环境变量切换到 generic feed。关键设计是 `autoDownload = false` 与 `autoInstallOnAppQuit = false`——下载与安装完全由用户从 UI 触发，避免后台静默更新带来的不可控。安装更新前会先调用 `prepareInstall` 回调（即 `main-app.ts` 中的 `prepareForUpdateInstall`）执行完整的服务停止清理，再调用 `autoUpdater.quitAndInstall`。启动后 12 秒会进行一次静默检查，失败时静默恢复原状态而不打扰用户。

Sources: [update-service.ts](packages/electron/src/main/update-service.ts#L20-L200)

## 打包与构建集成

桌面版的构建由 `build/esbuild.config.mjs` 统一编排，将 `packages/electron/src` 编译到 `dist/main`，将 `packages/ui` 的渲染层产物同步到 `dist/renderer`。构建过程会特别处理三件事：将 `@the-next-ai/ai-gateway` 的网关运行时与 `@the-next-ai/bot-gateway-sdk` 一并打包进 Electron 产物；复制 `bundled-plugins`（`claude-design`、`claude-ship` 两个内置运行时插件）；以及复制模型目录 `models.json` 与托盘图标资源。

Sources: [esbuild.config.mjs](build/esbuild.config.mjs#L30-L80)

`electron-builder.json` 定义了最终安装包形态：`asar` 打包但解包 `.node` 原生模块与 `dist/bundled-plugins`（原生模块如 `better-sqlite3` 无法从 asar 中加载，必须解包）。多平台目标分别为 macOS 的 `dmg`/`zip`（启用 hardenedRuntime、代码签名与公证）、Windows 的 NSIS 安装器（x64）、Linux 的 AppImage。`protocols` 配置声明了 `ccr` 协议，使深链功能在安装后即可用；`afterPack`、`afterSign`、`afterAllArtifactBuild` 三个钩子分别在打包后、签名后、制品生成后执行校验脚本，保证发布质量。

Sources: [electron-builder.json](electron-builder.json#L1-L81)

## 关键模块职责速览

下表汇总了 `packages/electron/src/main` 下各模块的职责与规模，便于快速定位代码：

| 模块 | 职责 | 规模 |
| --- | --- | --- |
| `main.ts` | 运行时初始化、路径迁移、致命错误上报 | 98 行 |
| `main-app.ts` | 生命周期编排、服务装配、优雅退出 | 330 行 |
| `ipc.ts` | IPC handler 注册，薄封装 core 服务 | 1547 行 |
| `windows.ts` | 主窗口与插件窗口管理、导航安全 | 728 行 |
| `tray-controller.ts` | 托盘图标、用量弹窗、上下文菜单 | 812 行 |
| `deep-link.ts` | `ccr://` 协议解析与插件应用唤起 | 443 行 |
| `update-service.ts` | 自动更新状态机 | 392 行 |
| `built-in-browser.ts` | 内置浏览器（WebContentsView 多标签） | 1067 行 |
| `browser-automation-mcp.ts` | 浏览器自动化 MCP 集成 | 3544 行 |
| `preload.ts` | 渲染层安全桥接契约 | 209 行 |

Sources: [main](packages/electron/src/main)

## 阅读延伸

掌握桌面应用架构后，建议按以下顺序继续深入：若要理解渲染层如何通过 IPC 调用主进程能力的完整契约，请阅读 [IPC 通道与主进程服务](21-ipc-tong-dao-yu-zhu-jin-cheng-fu-wu)；若要理解桌面版与 Web 版共享的 UI 渲染层及管理服务，请阅读 [Web 管理服务与 UI](22-web-guan-li-fu-wu-yu-ui)；若要了解桌面版如何与 CLI 入口共享配置与数据库文件，请阅读 [CLI 入口与配置文件管理](23-cli-ru-kou-yu-pei-zhi-wen-jian-guan-li)；若关注桌面安装包的构建与发布流水线细节，请阅读 [构建、打包与发布流程](24-gou-jian-da-bao-yu-fa-bu-liu-cheng)。
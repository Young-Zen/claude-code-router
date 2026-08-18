本文档面向中级开发者，系统性地拆解 Claude Code Router（CCR）的代码仓库布局、四个工作区包之间的依赖关系、构建管线以及架构约束。阅读完本文后，你将能够在不迷失于目录树的前提下，准确判断"某段逻辑应该落在哪个包、由哪条构建管线产出、通过何种边界与其它包通信"。若你尚未了解 CCR 的定位与能力范围，建议先阅读 [项目概览](1-xiang-mu-gai-lan)，再回到本文建立结构化的心智模型。

## 仓库全景：单一网关，四个包，两种运行时

Claude Code Router 的根 `package.json` 是一个 `private: true` 的 monorepo 根，通过 npm workspaces 声明 `packages/*` 下的四个工作区，并对外统一暴露一个可发布的 CLI 包。整个项目的核心使命可以概括为一句话：**在一个本地进程中，把来自不同编程 Agent 的请求统一接入、路由、增强并观测**。为了达成这一目标，仓库被划分为四个职责边界清晰的包，它们之间以 `@claude-code-router/*` 和 `@musistudio/*` 的 workspace 别名相互引用，而不是通过相对路径跨越包边界。

Source: [package.json](package.json#L1-L38)

```mermaid
flowchart TB
    subgraph Consumers["外部消费方"]
        A1["Claude Code / Codex<br/>Grok CLI / Kimi CLI<br/>Kilo / OpenCode / Pi"]
        A2["桌面端用户<br/>(Electron App)"]
        A3["CLI 用户<br/>(ccr 命令)"]
    end

    subgraph Monorepo["claude-code-router-monorepo"]
        subgraph UI["@claude-code-router/ui"]
            U1["React 渲染器<br/>home / tray / browser"]
            U2["web-client-bridge"]
        end
        subgraph Electron["@claude-code-router/electron"]
            E1["主进程 main.ts<br/>IPC / 托盘 / 更新"]
        end
        subgraph Core["@claude-code-router/core"]
            C1["gateway 网关服务"]
            C2["routing / providers / mcp"]
            C3["storage / observability / usage"]
            C4["web management-server"]
        end
        subgraph CLI["@musistudio/claude-code-router"]
            L1["cli.ts 入口<br/>start / ui / profile"]
        end
    end

    A1 --> C1
    A2 --> E1 --> C4
    A3 --> L1 --> C4
    E1 --> U1
    C4 --> U1
    L1 --> C1
    E1 --> C1

    style Core fill:#e0f2fe,stroke:#0284c7
    style UI fill:#fef9c3,stroke:#ca8a04
    style Electron fill:#dcfce7,stroke:#16a34a
    style CLI fill:#fce7f3,stroke:#db2777
```

上图中，`@claude-code-router/core` 是整个系统的**中枢**：它既承载本地 HTTP 网关（gateway）、路由引擎、供应商管理与 MCP 扩展，也承载 Web 管理服务（management-server）。`@claude-code-router/electron` 是桌面壳层，负责主进程生命周期、托盘、系统证书与自动更新；`@musistudio/claude-code-router` 是面向命令行用户的可发布入口；`@claude-code-router/ui` 则是纯前端的 React 渲染器，被 core 与 electron 各自托管。依赖方向严格单向：**ui 不依赖任何包，electron、cli 依赖 core，core 自包含**，这一约束由架构测试强制保证。

Source: [tests/architecture/package-boundaries.test.mjs](tests/architecture/package-boundaries.test.mjs#L1-L49)

## 四个工作区包：职责与依赖边界

四个包在 `package.json` 层面存在鲜明的"发布态"差异。`@musistudio/claude-code-router` 是唯一带有完整 `bin`、`files`、`publishConfig` 的公开可发布包，其 `prepack` 钩子会回退到根目录执行模型目录更新与资源构建，保证发布前产物始终新鲜；`@claude-code-router/core` 虽声明了 `ccr-core-server` 二进制入口，但 `private: true` 意味着它只作为内部依赖被嵌入，而不直接发布到 npm。这种"单发布包、多私有包"的结构，将对外分发面收敛到 CLI 一处，同时保留内部包的完整模块化边界。

Source: [packages/cli/package.json](packages/cli/package.json#L1-L51)

| 包名 | 可见性 | 核心职责 | 关键入口 |
|------|--------|----------|----------|
| `@claude-code-router/core` | private | 网关、路由、供应商、MCP、存储、观测、用量 | `src/gateway/`、`src/routing/`、`src/web/management-server.ts` |
| `@claude-code-router/electron` | private | 桌面主进程、IPC、托盘、系统集成 | `src/main/main.ts` |
| `@musistudio/claude-code-router` | public | CLI 命令入口、服务编排 | `src/cli.ts` |
| `@claude-code-router/ui` | private | React 管理界面渲染器 | `src/pages/`、`src/web-client-bridge.ts` |

值得特别注意的是，`core` 包虽然是网关与业务逻辑的宿主，但它**并不直接实现 HTTP 网关的底层协议栈**——真正处理上游请求的核心网关运行时来自外部依赖 `@the-next-ai/ai-gateway`。CCR 的角色是在其之上做配置编译、进程监督与特性扩展：`gateway-service.ts` 通过 `spawnGatewayProcess` 启动一个子进程，把编译后的配置经 IPC 注入 `gateway-bootstrap.ts`，再由后者加载 `@the-next-ai/ai-gateway` 的运行时入口。这种"核心引擎外置、控制平面内置"的架构，是理解 CCR 代码组织的关键钥匙。

Source: [packages/core/src/gateway/application/gateway-service.ts](packages/core/src/gateway/application/gateway-service.ts#L1-L200)

## core 包的内部领域划分

`core` 包是整个 monorepo 中代码量最大、领域最多的包，其 `src` 目录按领域垂直切分，形成清晰的模块边界。这些目录并非简单的"工具函数收集"，而是对应着独立的功能子系统，且彼此之间通过 `@ccr/core/*` 别名引用，配合 TypeScript 的 `paths` 映射提供类型安全的跨模块跳转。

Source: [tsconfig.json](tsconfig.json#L13-L20)

```mermaid
flowchart LR
    subgraph Core["packages/core/src"]
        direction TB
        GW["gateway<br/>网关服务与请求管线"]
        RT["routing<br/>路由编译/策略/协议适配"]
        PV["providers<br/>供应商/凭据/账户"]
        MC["mcp<br/>Fusion 视觉/搜索/工具"]
        ST["storage<br/>SQLite 与迁移"]
        OB["observability<br/>请求日志/原始追踪"]
        US["usage<br/>用量统计/计费归因"]
        AG["agents<br/>各 Agent 适配层"]
        CF["config<br/>配置仓库/默认配置"]
        PX["proxy<br/>本地代理/系统证书"]
        CT["contracts<br/>共享类型契约"]
    end

    CT -.-> GW
    CT -.-> RT
    GW --> RT
    GW --> PV
    GW --> MC
    GW --> OB
    GW --> US
    AG --> CF
    AG --> PX
    OB --> ST
    US --> ST

    style GW fill:#bfdbfe,stroke:#2563eb
    style CT fill:#fde68a,stroke:#d97706
```

其中几个目录需要特别强调其定位。`gateway/` 是网关服务的组装层，它包含 `application/gateway-service.ts`（门面编排）、`request/pipeline.ts`（请求处理流水线）、`http/request-handler.ts`（HTTP 处理器）以及 `core-runtime/`（子进程监督与配置注入）。`routing/` 则承载路由配置编译、模型解析、策略引擎与脚本运行时，是下一组文档 [路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi) 与 [路由策略引擎与脚本运行时](8-lu-you-ce-lue-yin-qing-yu-jiao-ben-yun-xing-shi) 的物理载体。`contracts/` 目录定义了贯穿全仓库的共享类型契约（如 `AppConfig`、`GatewayProviderConfig`），是整个系统的"类型中枢"，其单文件 `app.ts` 就长达两千余行，集中了配置、协议、媒体、账号等几乎所有跨模块类型。

Source: [packages/core/src/contracts/app.ts](packages/core/src/contracts/app.ts#L1-L200)

## 构建管线：多入口、多目标的 esbuild 图

CCR 没有使用单独的构建工具（如 tsc + webpack 组合），而是统一采用 esbuild，通过 `build/esbuild.config.mjs` 中声明式定义的多个 build 选项函数，产出一张**多入口、多目标、多平台**的产物图。根目录的 `build/build.mjs` 是编排入口，它先执行清理与资源拷贝，再并行触发主进程、渲染器、托盘渲染器、浏览器渲染器、Web 客户端桥接、请求日志 Worker 与样式七类构建，最后把 UI 渲染器产物同步到各运行时包的 `dist/renderer` 目录。

Source: [build/build.mjs](build/build.mjs#L1-L26)

```mermaid
flowchart TB
    B["build/build.mjs 编排"] --> Clean["cleanDist + 拷贝资源/模型目录"]
    Clean --> Parallel["Promise.all 并行构建"]
    Parallel --> Main["buildMain<br/>electron 主进程 + core 子进程<br/>(node, cjs, target node22)"]
    Parallel --> Renderer["buildRenderer<br/>home 渲染器<br/>(browser, esm, chrome120)"]
    Parallel --> Tray["buildTrayRenderer<br/>托盘渲染器"]
    Parallel --> Browser["buildBrowserRenderer<br/>浏览器渲染器"]
    Parallel --> Bridge["buildWebClientBridge<br/>iife 桥接脚本"]
    Parallel --> Worker["buildRequestLogBodyWorker<br/>日志体 Worker"]
    Parallel --> Styles["buildStyles<br/>CSS"]
    Parallel --> Sync["syncUiRendererToRuntimeDists<br/>同步 UI 到 cli/core/electron 的 dist"]
    Main --> Out["packages/electron/dist/main"]
    Renderer --> UiOut["packages/ui/dist/renderer"]
```

构建配置中最具架构价值的是"入口复用"现象。`createMainBuildOptions`、`createCliBuildOptions` 与 `createCoreServerBuildOptions` 三者的 entryPoints 高度重合：它们都打包 `core/src/gateway/core-runtime/gateway-bootstrap.ts`、各 MCP 子进程入口（fusion-vision、media-tools、toolhub 等）、`request-log-worker.ts` 与 `route-script-worker.ts`。这意味着这些**需要以独立子进程运行的模块，会被重复打包进 electron、cli、core 三套运行时产物中**，而非作为共享 chunk 存在。electron 主进程构建还额外包含 `browser-preload.ts`、`preload.ts` 以及外部网关运行时 `next-ai-gateway.js` 的拷贝，而 cli/core 构建则通过 `forbidCliElectronPlugin` 显式禁止 electron 依赖渗入纯 Node 产物。

Source: [build/esbuild.config.mjs](build/esbuild.config.mjs#L234-L330)

## 运行时子进程与轻量 MCP 边界

构建产物之所以需要"多份重复打包"，根源在于 CCR 大量使用**子进程隔离**来运行不同类型的逻辑。核心网关运行时、路由脚本、MCP 工具、请求日志 Worker 都在独立进程中执行，彼此通过 IPC 或 stdio 通信。构建配置为这些子进程设定了严格的边界约束：`forbiddenLightweightMcpInputs` 数组明确禁止 MCP 子进程打包 `config/`、`storage/`、`electron/`、`ui/` 等模块，以及 `better-sqlite3`、`electron` 等原生/桌面依赖。这一约束的动机很清晰——**MCP 子进程必须是轻量的纯 Node stdio 程序，不能拖入 SQLite 原生绑定或 Electron 运行时副作用**。

Source: [build/esbuild.config.mjs](build/esbuild.config.mjs#L106-L118)

`gateway-bootstrap.ts` 是理解子进程机制的最佳样本。它以 IPC 接收 `gateway:start` 消息，随后通过 monkey-patch `fs.existsSync`、`readFileSync`、`writeFileSync`、`renameSync` 四个方法，在子进程内**虚拟出一个由 CCR 管理的配置文件**——网关运行时读写该配置路径时会命中内存中的编译结果，而任何对受管配置文件的写入都会被拒绝并抛出"配置由 CCR 管理"的错误。这种"虚拟文件系统 + IPC 注入"的设计，让外部网关引擎无需感知 CCR 的存在，就能获得 CCR 编译好的完整配置。

Source: [packages/core/src/gateway/core-runtime/gateway-bootstrap.ts](packages/core/src/gateway/core-runtime/gateway-bootstrap.ts#L1-L116)

## 架构约束的自动化守护

上述"单向依赖、禁止相对路径跨包、禁止轻量子进程引入重依赖"等设计，并非仅靠团队约定维持，而是由 `tests/architecture/` 下的测试以断言形式固化。`package-boundaries.test.mjs` 验证了三件事：每个工作区包都必须暴露 `test` 脚本并拥有 `test` 目录；任何包的源码与测试都不得通过 `packages/*/src/` 形式的相对路径直接触达其它包源码；不再残留旧式的 `tests/main`、`tests/renderer` 目录。这些测试作为"架构的编译期守护"，确保了 monorepo 的边界不会被一次随意的 `import` 悄然侵蚀。

Source: [tests/architecture/package-boundaries.test.mjs](tests/architecture/package-boundaries.test.mjs#L1-L49)

配合根目录的 `test:architecture` 脚本（`node build/test.mjs architecture`），这套架构测试在 CI 与本地开发中都会执行。此外，`tsconfig.json` 的 `paths` 映射（`@ccr/core/*`、`@ccr/ui/*` 等）从类型系统层面引导开发者使用规范的别名而非相对路径，而 `packages/*/src/**/*.ts` 的 `include` 范围则确保全仓类型检查覆盖到每一个包的源码。TypeScript 的严格模式（`strict: true`）加上 `noUnusedLocals`、`noUnusedParameters`，进一步提升了跨包引用的整洁度。

Source: [tsconfig.json](tsconfig.json#L1-L35)

## 阅读路径建议

现在你已经掌握了 CCR 的包结构、依赖方向与构建管线。接下来建议沿着"核心网关"这条主线深入：先阅读 [网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian) 理解请求如何在 `gateway/request/pipeline.ts` 中流转，再进入 [路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi) 与 [路由策略引擎与脚本运行时](8-lu-you-ce-lue-yin-qing-yu-jiao-ben-yun-xing-shi) 掌握 `routing/` 目录的内部机制。若你更关心各包如何被打包发布，可转向 [构建、打包与发布流程](24-gou-jian-da-bao-yu-fa-bu-liu-cheng)；若想了解这些架构约束在测试中的完整落地方式，请阅读 [测试策略与架构约束](26-ce-shi-ce-lue-yu-jia-gou-yue-shu)。

Source: [package.json](package.json#L78-L101)
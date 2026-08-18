本页深入剖析 Claude Code Router（CCR）的 `ccr` 命令行入口如何被构建、解析和分发，以及配置文件从传统 JSON 演进到 SQLite 存储的完整生命周期。作为理解 CCR 运行时行为的最后一环，本页解释了"命令如何变成服务"和"配置如何被加载、归一化与持久化"两大核心问题。掌握本页内容后，你将能够追溯从终端敲下 `ccr start` 到网关进程就绪、从磁盘上的旧 `config.json` 到内存中规范化 `AppConfig` 的完整链路。

## CLI 入口：从源码到可执行命令

`ccr` 命令只有一个真正的源码文件 `packages/cli/src/cli.ts`，它是一个以 `#!/usr/bin/env node` 开头的 Node.js 脚本，通过 `package.json` 的 `bin` 字段对外暴露为 `ccr` 命令，主入口指向构建产物 `dist/main/cli.js`。

Sources: [cli.ts](packages/cli/src/cli.ts#L1-L2), [package.json](packages/cli/package.json#L24-L27)

这个薄入口文件是整个 CLI 的**门面（facade）**：它自身几乎不承载业务逻辑，而是通过 `@ccr/core` 包的导出来复用配置加载、Profile 启动、网关保障、Web 管理服务等重型能力。构建系统 `build/esbuild.config.mjs` 将 `packages/cli/src/cli.ts` 作为入口点打包到 `dist/main` 目录，并在 Electron 构建阶段把同一个 `cli.js` 复制到 Electron 主进程输出目录，从而让桌面应用也能复用同一份 CLI 运行时。

Sources: [esbuild.config.mjs](build/esbuild.config.mjs#L265-L281), [esbuild.config.mjs](build/esbuild.config.mjs#L495-L497)

入口执行的第一步是 `installSocketTypeOfServiceCompat()`，用于解决 Node.js 与某些运行环境的 `Socket` 类型兼容问题，随后立即进入 `main()` 函数。`main()` 采用**命令分发（command dispatch）**模式：通过 `parseArgs` 解析 `process.argv`，根据首参数将执行流路由到 `start`、`ui`、`stop`、`web`（或 `serve` 别名）以及默认的 `profile` 五条路径。

Sources: [cli.ts](packages/cli/src/cli.ts#L17-L73)

命令分发的心智模型可以概括为"**服务生命周期命令**"与"**Profile 启动命令**"两类：

| 命令 | 类型 | 语义 |
| --- | --- | --- |
| `ccr start` | 服务生命周期 | 以守护进程方式启动后台服务（Web 管理 + 可选网关），记录 `service.json` 状态 |
| `ccr ui` | 服务生命周期 | 确保服务运行后打开浏览器管理界面 |
| `ccr stop` | 服务生命周期 | 通过 RPC 请求后台服务优雅退出 |
| `ccr serve` / `ccr web` | 服务生命周期 | 前台运行 Web 管理服务器（`serve` 的别名） |
| `ccr <profile> [cli\|app] [-- <args>]` | Profile 启动 | 加载配置后按指定 Profile 启动外部智能体（Claude Code、Codex、ZCode 等） |

Sources: [cli.ts](packages/cli/src/cli.ts#L560-L598)

`parseArgs` 对 profile 命令采用了一个关键约定：以 `--` 作为分隔符，其后的所有参数都被视为**透传给外部智能体的参数**（`agentArgs`），而 `--app`、`--cli` 及位置参数 `app`/`cli` 则用于指定 Profile 的启动表面（surface）。

Sources: [cli.ts](packages/cli/src/cli.ts#L237-L278)

## 后台服务生命周期与状态管理

`ccr start` 的实现体现了一个健壮的守护进程管理范式。`startService` 首先通过 `acquireServiceStartLock()` 获取一个基于文件系统、以 `flag: "wx"` 原子写入实现的**启动锁**（`service-start.lock`），防止并发启动竞争；随后读取 `service.json` 状态文件，若已有存活的服务则直接复用，否则以 `detached: true` 方式派生一个子进程执行 `serve --daemon-child`。

Sources: [cli.ts](packages/cli/src/cli.ts#L357-L420), [cli.ts](packages/cli/src/cli.ts#L777-L828)

子进程通过环境变量 `CCR_SERVICE_INSTANCE_TOKEN` 接收一个随机生成的**服务令牌**，这是父子进程之间建立信任的关键：子进程启动 Web 服务器后将 `service.json` 写入配置目录，其中包含 `pid`、`url`、`serviceToken` 等字段。

Sources: [cli.ts](packages/cli/src/cli.ts#L31-L63), [cli.ts](packages/cli/src/cli.ts#L469-L493)

服务状态的验证采用**分层信任机制**（`verifyServiceState`）：先检查 PID 是否存活，若状态中带有 `serviceToken`，则通过 `getServiceIdentity` RPC 校验令牌是否匹配；否则退化为通过 `getAppInfo` RPC 确认应用名称为 "Claude Code Router"。

Sources: [cli.ts](packages/cli/src/cli.ts#L890-L918)

CLI 与后台服务之间的所有交互都通过 **RPC over HTTP** 完成：`callServiceRpc` 向 `<url>/api/ccr/rpc` 发送 POST 请求，请求头携带 `x-ccr-web-auth` 鉴权头，请求体为 `{ method, args }`。`ccr stop` 调用 `quitApp` 方法并轮询等待进程退出，`ccr start` 在服务已存在时调用 `startGateway` 方法按需拉起网关。

Sources: [cli.ts](packages/cli/src/cli.ts#L954-L994)

## Profile 启动与网关租约机制

`ccr <profile>` 命令是 CLI 中最复杂的路径。它首先调用 `loadAppConfig()` 加载并规范化配置，再通过 `findProfileForOpen` 定位目标 Profile，解析出启动表面（`cli` 或 `app`）。

Sources: [cli.ts](packages/cli/src/cli.ts#L108-L118)

对于需要网关的 Profile，CLI 采用**网关租约（gateway lease）**模式：`acquireManagedProfileGatewayLease` 检查是否存在 `profileManaged` 服务，若存在则创建一个租约文件（位于 `profile-gateway-leases` 目录）。当所有客户端进程退出后，`profileManaged` 服务会检测到租约数量归零，并在**空闲宽限期**（`profileGatewayIdleGraceMs = 2000ms`）后自动关闭自身，避免网关进程残留。

Sources: [cli.ts](packages/cli/src/cli.ts#L745-L805), [cli.ts](packages/cli/src/cli.ts#L511-L551)

针对不同智能体类型，启动路径分叉：Claude Code 的 `app` 表面需要先写入网关配置并启动桌面应用，ZCode 桌面应用直接调用 `launchZcodeAppProfile`，而 CLI 表面则通过 `buildProfileLaunchPlan` 构造启动计划并 `spawn` 子进程，将 `childEnv`（包含进程环境、Profile 环境变量与 bot 网关环境）注入子进程。

Sources: [cli.ts](packages/cli/src/cli.ts#L140-L232)

## 配置文件存储：从 JSON 到 SQLite 的演进

配置文件管理是 CCR 架构中最体现工程演进的部分。当前版本的核心存储是位于配置目录的 **`config.sqlite`**（`APP_CONFIG_DB_FILE`），而历史版本遗留了三个 JSON 配置文件路径与两个旧 SQLite 数据库文件，它们共同构成了需要迁移的"遗产层"。

Sources: [constants.ts](packages/core/src/config/constants.ts#L6-L21)

配置目录与数据目录的解析由 `app-paths.ts` 统一管理。`CONFIGDIR` 在 Linux/macOS 下为 `~/.claude-code-router`，在 Windows 下为 `%APPDATA%/claude-code-router`；`DATADIR` 则用于存放证书、请求日志、用量统计等运行时数据。这些路径可以通过 `CCR_INTERNAL_HOME_DIR`、`CCR_INTERNAL_APP_DATA_DIR`、`CCR_INTERNAL_USER_DATA_DIR` 三个环境变量覆盖，主要用于 Electron 桌面环境隔离。

Sources: [app-paths.ts](packages/core/src/runtime/app-paths.ts#L11-L62)

下表汇总了配置体系中的关键路径常量及其用途：

| 常量 | 路径 | 用途 |
| --- | --- | --- |
| `CONFIGDIR` | `~/.claude-code-router` | 主配置目录 |
| `APP_CONFIG_DB_FILE` | `<CONFIGDIR>/config.sqlite` | 当前统一配置存储（SQLite） |
| `LEGACY_ACTIVE_CONFIG_FILE` | `<CONFIGDIR>/config.json` | 旧版 JSON 配置（当前活跃位置） |
| `LEGACY_CONFIG_FILE` | `~/.claude-code-router/config.json` | 旧版 JSON 配置（home 目录） |
| `LEGACY_WINDOWS_CONFIG_FILE` | `%APPDATA%/Claude Code Router/config.json` | Windows 旧版 JSON 配置 |
| `DATADIR` | `<CONFIGDIR>/app-data` | 运行时数据目录 |

Sources: [constants.ts](packages/core/src/config/constants.ts#L10-L21)

## 配置加载流水线：归一化与回填

`loadAppConfig` 是整个配置系统的中枢，其执行流程可以被抽象为一条**四级加载 + 深度归一化**流水线：

```mermaid
flowchart TD
    A[loadAppConfig] --> B[loadRawAppConfig]
    B --> C{SQLite 有配置?}
    C -->|是| D[source: sqlite]
    C -->|否| E{存在旧 JSON?}
    E -->|是| F[source: legacy-json<br/>环境变量插值]
    E -->|否| G[source: default<br/>空配置]
    D --> H[interpolateRawAppConfigEnvVars]
    F --> H
    G --> H
    H --> I[pickConfig<br/>字段解析与类型转换]
    I --> J[与 DEFAULT_CONFIG 深度合并]
    J --> K[合并 API Keys<br/>sqlite + config 文件]
    K --> L[ensureGatewayApiKeys<br/>无 Key 时自动生成]
    L --> M{需要回写?}
    M -->|是| N[replacePersistedConfigSnapshot]
    M -->|否| O[返回 AppConfig]
```

Sources: [config.ts](packages/core/src/config/config.ts#L243-L372), [config.ts](packages/core/src/config/config.ts#L670-L698)

加载优先级遵循"**SQLite 优先、JSON 兜底、默认值填充**"的原则。`loadRawAppConfig` 依次尝试读取 SQLite 持久化配置、扫描三个旧 JSON 文件、最终返回空对象。旧 JSON 配置会经历一次**环境变量插值**（`interpolateEnvVars`），支持 `${VAR}` 与 `$VAR` 两种语法，使旧格式配置文件中的密钥可以通过环境变量注入。

Sources: [config.ts](packages/core/src/config/config.ts#L4109-L4136)

`pickConfig` 是归一化的核心：它对原始配置对象逐字段解析，将 `PORT`、`HOST`、`APIKEY` 等标量字段与 `Providers`、`Router`、`botGateway`、`profile` 等复杂字段分别转换为强类型结构。这一层还处理了 `bot_gateway`/`bot`、`apiKeys`/`APIKEYS` 等**大小写与命名变体**的兼容。

Sources: [config.ts](packages/core/src/config/config.ts#L761-L820)

归一化的最后一步是与 `DEFAULT_CONFIG` 深度合并。值得注意的两个关键细节：`corePort` 通过 `nextPort(port)` 计算为 `port + 1`（默认 3457），使网关核心与 Web 管理端口天然错开；`APIKEYS` 的合并会同时纳入 SQLite 持久化 Key 与配置文件中的 Key，并经过去重与"默认种子 Key"（`sk-123`）过滤。

Sources: [config.ts](packages/core/src/config/config.ts#L256-L260), [config.ts](packages/core/src/config/config.ts#L4151-L4153)

## 配置持久化与写队列

`saveAppConfig` 通过 `enqueueAppConfigWrite` 将所有写操作串行化到一个**写队列**上，避免并发写入导致 SQLite 竞争。实际写入前会执行 `sanitizeConfigForDisk`，将敏感的 `APIKEY` 字段清空、`APIKEYS` 置空数组，因为密钥单独存储在 `api_keys` 表中而非主配置里。

Sources: [config.ts](packages/core/src/config/config.ts#L375-L403), [config.ts](packages/core/src/config/config.ts#L687-L710)

API Key 采用**分离存储**策略：`saveApiKeysConfig` 直接调用 `replacePersistedApiKeys` 将密钥写入 SQLite 的 `api_keys` 表，而主配置的 `APIKEY`/`APIKEYS` 字段在持久化时被清空，仅在内存中的 `AppConfig` 里保留。`config-repository.ts` 的 `replaceConfigSnapshot` 在单个事务中同时更新主配置与密钥表，保证一致性。

Sources: [config.ts](packages/core/src/config/config.ts#L664-L668), [config-repository.ts](packages/core/src/config/config-repository.ts#L121-L130)

密钥表当前使用 `plain` 存储加密方式（`plainStorage`），`toApiKeyConfig` 在读取时若发现非 `plain` 的加密方式会输出警告并跳过该 Key，提示用户重新保存以迁移。这为未来引入真正加密（如 OS keychain 或对称加密）预留了 `encryption` 字段的扩展点。

Sources: [config-repository.ts](packages/core/src/config/config-repository.ts#L638-L675)

## 存储迁移与安全加固

`ConfigRepository.open()` 是 SQLite 存储的初始化入口，它在打开数据库后依次执行**建表、旧库迁移、旧标记迁移、清理队列排空**四步。建表使用 `CREATE TABLE IF NOT EXISTS` 定义了 `app_config`、`api_keys`、`runtime_state`、`config_schema_migrations`、`legacy_storage_backups`、`legacy_storage_cleanup` 六张表。

Sources: [config-repository.ts](packages/core/src/config/config-repository.ts#L169-L216), [config-repository.ts](packages/core/src/config/config-repository.ts#L217-L305)

迁移采用**备份先行**策略：`migrateLegacySqliteStores` 在写入新表之前，先通过 `collectFileBackups` 将旧 SQLite 文件（含 `-wal`/`-shm` 附属文件）的内容以 SHA-256 摘要形式归档到 `legacy_storage_backups` 表，确保迁移失败时可以回滚。迁移完成后通过 `config_schema_migrations` 表中的 `unifiedConfigMigrationId` 标记迁移状态，若存在未完成的文件则删除该标记以允许重试。

Sources: [config-repository.ts](packages/core/src/config/config-repository.ts#L305-L357)

安全加固贯穿整个存储层：配置目录以 `0o700` 权限创建，数据库文件与状态文件以 `0o600` 权限写入，确保凭据不会因默认权限泄露给同机其他用户。SQLite 使用 WAL 日志模式与 `busy_timeout = 5000`，兼顾并发读取性能与写入互斥。

Sources: [config-repository.ts](packages/core/src/config/config-repository.ts#L784-L812), [config-repository.ts](packages/core/src/config/config-repository.ts#L784-L788)

## 配置加载的容错与自愈

`loadAppConfig` 的 `catch` 分支体现了一个重要的设计原则：**配置损坏不应导致程序崩溃**。当加载或归一化过程中抛出异常时，它会记录警告并返回一个仅包含默认值加持久化 API Key 的"最小可用配置"，同时确保网关 Key 已生成。

Sources: [config.ts](packages/core/src/config/config.ts#L349-L371)

配置加载还内建了**自愈回写**机制：当检测到配置来源不是 SQLite、配置文件中包含 API Key、存在不支持的 NVIDIA 能力、或插件配置需要迁移时，加载函数会主动调用 `replacePersistedConfigSnapshot` 将规范化后的配置回写到 SQLite。对于 `legacy-json` 来源，加载完成后还会将旧 JSON 文件归档（`archiveLegacyJsonConfigFiles`），实现"读一次、迁移到新存储"的平滑升级。

Sources: [config.ts](packages/core/src/config/config.ts#L336-L348)

## 与相关页面的衔接

CLI 入口的 Profile 启动最终会将控制权交给各类外部智能体的启动器，这部分与本地代理、桌面应用架构紧密相关，可参阅 [Electron 桌面应用架构](20-electron-zhuo-mian-ying-yong-jia-gou) 了解桌面端如何复用同一 CLI 运行时。Web 管理服务器的启动逻辑（`startWebManagementServer`）与 RPC 通道的完整实现，详见 [Web 管理服务与 UI](22-web-guan-li-fu-wu-yu-ui) 和 [IPC 通道与主进程服务](21-ipc-tong-dao-yu-zhu-jin-cheng-fu-wu)。配置中 `Router`、`Providers` 等字段的语义与编译过程，则属于 [路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi) 的范畴。
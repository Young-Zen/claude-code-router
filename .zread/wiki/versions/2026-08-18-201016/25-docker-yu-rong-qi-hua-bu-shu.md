本页聚焦 Claude Code Router（CCR）的容器化部署方案：镜像的多阶段构建原理、Nginx 单一入口的端口拓扑、entrypoint 的配置引导逻辑、持久化数据布局，以及基于 Compose 与裸 `docker run` 的运维实践。Docker 镜像面向常驻网关与浏览器管理场景，不包含 Electron 桌面端、`ccr` CLI 命令、系统托盘与桌面自动更新等桌面专属能力。读者在阅读本页前，建议先理解网关进程与 Web 管理服务的职责划分（参见 [Web 管理服务与 UI](22-web-guan-li-fu-wu-yu-ui)），以及配置的编译与存储机制（参见 [CLI 入口与配置文件管理](23-cli-ru-kou-yu-pei-zhi-wen-jian-guan-li)）。

Sources: [docker/README.md](docker/README.md#L1-L10)

## 镜像架构与端口拓扑

Docker 镜像在运行时由 PM2 同时托管两个进程：`ccr-core-server` 负责核心服务与网关、`ccr-nginx` 以 `daemon off` 模式运行 Nginx。Nginx 是容器对外的唯一入口，浏览器管理 UI、管理 RPC、网关 API 与健康检查全部共享一个已发布的端口。三个内部监听端口（管理服务 `3459`、网关 `3456`、网关核心 `3457`）属于容器内部实现细节，不应单独暴露到宿主机。

```mermaid
flowchart LR
    subgraph Host["宿主机"]
        Client["浏览器 / API 客户端"]
    end
    subgraph Container["容器内部"]
        Nginx["Nginx :8080"]
        Web["管理服务 127.0.0.1:3459"]
        Gateway["网关 127.0.0.1:3456"]
        Core["网关核心 127.0.0.1:3457"]
    end
    Client -->|"host:3458"| Nginx
    Nginx -->|"静态 UI / RPC"| Web
    Nginx -->|"模型请求 / health"| Gateway
    Gateway -->|"内部通信"| Core
```

PM2 配置将 `ccr-core-server` 的启动脚本指向构建产物 `/app/packages/core/dist/main/server.js`，并传入 `--host`、`--port` 与 `--no-open` 参数；`CCR_NO_GATEWAY` 为真值时追加 `--no-gateway`，仅启动管理服务而不拉起网关。`ccr-nginx` 进程以 `interpreter: "none"` 方式直接运行 Nginx 二进制。这一双进程拓扑保证了即使网关尚未配置模型，管理 UI 依然可访问。

Sources: [docker/pm2.config.cjs](docker/pm2.config.cjs#L1-L33)

## 多阶段构建流程

Dockerfile 采用三阶段构建，在镜像体积、构建缓存与运行时安全之间取得平衡。构建基镜像与运行时基镜像均可通过 `--build-arg` 覆盖，默认分别为 `node:22-bookworm`（完整版，用于编译原生依赖）与 `node:22-bookworm-slim`（精简版，用于运行时）。

```mermaid
flowchart TD
    subgraph Stage1["stage 1: build"]
        A1["COPY package*.json"]
        A2["npm ci"]
        A3["COPY 源码"]
        A4["npm run build:docker"]
        A1 --> A2 --> A3 --> A4
    end
    subgraph Stage2["stage 2: production-deps"]
        B1["COPY core package.json"]
        B2["npm ci --omit=dev（仅 core workspace）"]
        B1 --> B2
    end
    subgraph Stage3["stage 3: runtime（slim）"]
        C1["apt 安装 nginx + 清理工具链"]
        C2["COPY node_modules + dist + UI"]
        C3["COPY entrypoint + pm2 配置"]
        C4["HEALTHCHECK / ENTRYPOINT"]
        C1 --> C2 --> C3 --> C4
    end
    A4 -->|"packages/core/dist"| C2
    A4 -->|"packages/ui/dist/renderer"| C2
    B2 -->|"node_modules"| C2
```

第一阶段安装全部 workspace 依赖后执行 `npm run build:docker`，该脚本清理产物目录、复制模型目录与 HTML 模板，并并行构建核心服务、浏览器渲染器、桌面渲染器、托盘渲染器、Web 客户端桥接与样式。第二阶段仅针对 `@claude-code-router/core` 安装生产依赖，避免把 CLI、Electron、UI 的运行时依赖带入最终镜像。第三阶段在 slim 镜像上安装 Nginx 与运行时原生库（`ca-certificates`、`libstdc++6`），随后主动删除 npm、yarn、corepack 及 Node 头文件等工具链，缩小攻击面与镜像体积。

Sources: [Dockerfile](Dockerfile#L1-L75), [build/docker-build.mjs](build/docker-build.mjs#L1-L34)

## Entrypoint 与配置引导

容器启动后，`ccr-docker-entrypoint` 脚本依次完成三件事：生成/接管认证 Token、初始化或同步配置、渲染 Nginx 反向代理配置。脚本以 `set -eu` 保证任何一步失败都会终止启动。

**认证 Token 生成**：若未设置 `CCR_WEB_AUTH_TOKEN`，脚本用 Node 的 `crypto.randomBytes(32)` 生成一个 base64url 随机 Token，并对其做 URL 编码后注入 Nginx 配置。这意味着无固定 Token 时，每次容器重建都会产生新 Token，管理 URL 也随之变化。`HOME` 被重写为 `CCR_DATA_DIR`（默认 `/data`），使核心服务的所有持久化数据都落在挂载卷内。

**配置初始化与同步**分两阶段。第一阶段是首启引导：仅当 `config.json` 与 `config.sqlite` 都不存在时，写入一份最小化的 legacy `config.json`，内容包含网关监听地址、核心端口与 `routerEndpoint`（即公开地址），文件权限为 `0600`。第二阶段是端点同步：默认每次启动都会把已存在的 JSON 或 SQLite 配置中的 `HOST`、`PORT`、`gateway` 与 `routerEndpoint` 字段强制对齐到 Docker 环境变量所指定的值，从而保证容器重建后公开地址与端口映射保持一致性。

```mermaid
flowchart TD
    Start["容器启动"] --> Token{"CCR_WEB_AUTH_TOKEN 已设置?"}
    Token -->|否| Gen["生成随机 Token"]
    Token -->|是| Init
    Gen --> Init{"config.json 或 config.sqlite 存在?"}
    Init -->|均不存在| Bootstrap["写入最小 legacy config.json"]
    Init -->|已存在| Sync
    Bootstrap --> Sync{"CCR_DOCKER_SYNC_PUBLIC_ENDPOINT = 1?"}
    Sync -->|是| SyncConfig["同步 JSON + SQLite 中的监听与公开端点"]
    Sync -->|否| Render
    SyncConfig --> Render["渲染 Nginx default.conf"]
    Render --> Exec{"有额外参数?"}
    Exec -->|是| RunCmd["exec 用户命令"]
    Exec -->|否| RunPm2["exec pm2-runtime"]
```

Sources: [docker/entrypoint.sh](docker/entrypoint.sh#L1-L200)

## Nginx 反向代理与路由规则

Entrypoint 在启动时动态生成 `/etc/nginx/conf.d/default.conf`，将全部公开能力收敛到单一的 `listen ${CCR_NGINX_PORT}` 端口。不同路径被路由到不同的内部服务，且针对流式响应做了专门优化。

| 公开路由 | 用途 | 代理目标 |
| --- | --- | --- |
| `/` | 302 跳转到带 `ccr_web_token` 的管理页面 | 静态文件 |
| `/pages/home/index.html` | 管理 UI 入口（缺 Token 时回退 302） | 静态文件 |
| `/api/ccr/rpc` | 经认证的管理 RPC | `127.0.0.1:3459` |
| `/health` | 网关健康检查（非容器健康） | `127.0.0.1:3456` |
| `/v1/*`、`/v1beta/*`、`/messages`、`/chat/completions`、`/responses`、`/interactions`、`/mcp/*` | 模型与 MCP 网关请求 | `127.0.0.1:3456` |

模型网关路由的代理配置尤其关键：`proxy_buffering off` 与 `proxy_request_buffering off` 关闭了双向缓冲，`proxy_read_timeout` 与 `proxy_send_timeout` 被提升到 3600 秒，且显式清空 `Connection` 头，以确保 SSE 与长流式响应不被中断。根路径的 302 跳转是预期行为而非错误——Nginx 借此把管理 Token 编码进 URL，浏览器随后以该 Token 访问 RPC。

Sources: [docker/entrypoint.sh](docker/entrypoint.sh#L138-L197)

## 数据持久化与卷管理

`VOLUME ["/data"]` 声明了数据根目录，`HOME=/data` 使核心服务将配置与运行数据统一写入该目录。数据布局以 `.claude-code-router` 目录为核心：

```text
/data/.claude-code-router/
├── config.sqlite          # SQLite 权威配置（UI 保存后生效）
├── gateway.config.json    # 网关运行时配置
├── app-data/
│   ├── api-keys.sqlite    # CCR 客户端 API Key
│   ├── request-logs.sqlite# 请求日志
│   ├── usage.sqlite       # 用量统计
│   └── certs/             # 生成的本地证书
├── profiles/              # Agent 配置
└── bin/
```

存储采用「JSON → SQLite」的渐进迁移策略：首启引导写入最小 legacy `config.json`，当 UI 保存当前设置后 SQLite 成为权威数据源。这一行为在烟雾测试中被显式验证——测试断言保存配置后 `config.sqlite` 存在而 legacy `config.json` 已被移除。由于卷内包含供应商凭据、客户端 Key 与请求数据，`/data` 及其备份必须按敏感数据保护，且不应被两个运行中的 CCR 容器共享。

Sources: [docker/README.md](docker/README.md#L1-L120), [tests/system/docker-smoke.mjs](tests/system/docker-smoke.mjs#L1-L20)

## 环境变量参考

绝大多数部署只需设置 `CCR_WEB_AUTH_TOKEN`、`CCR_PUBLIC_BASE_URL` 与端口映射，内部监听值通常保持默认。下表汇总了完整的环境变量契约。

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `CCR_WEB_AUTH_TOKEN` | 每次启动随机 | 管理 UI/RPC Token，持久或远程部署应设为固定强值 |
| `CCR_PUBLIC_BASE_URL` | `http://127.0.0.1:3458` | 写入 CCR 配置的公开网关/UI 地址，覆盖 HOST/PORT 派生值 |
| `CCR_PUBLIC_HOST` | `127.0.0.1` | 仅用于未设完整 URL 时派生公开地址 |
| `CCR_PUBLIC_PORT` | `3458` | 仅用于未设完整 URL 时派生公开地址 |
| `CCR_DATA_DIR` | `/data` | 容器数据根目录，同时是进程 `HOME` |
| `CCR_NGINX_PORT` | `8080` | 容器内 Nginx 监听端口，需与映射的容器侧一致 |
| `CCR_WEB_HOST` / `CCR_WEB_PORT` | `127.0.0.1` / `3459` | 容器内管理服务监听地址 |
| `CCR_GATEWAY_HOST` / `CCR_GATEWAY_PORT` | `127.0.0.1` / `3456` | 容器内网关监听地址（Nginx 代理目标） |
| `CCR_GATEWAY_CORE_PORT` | `3457` | 容器内核心网关运行时端口 |
| `CCR_NO_GATEWAY` | `0` | 设为 `1`/`true`/`yes` 时启动管理 UI 但不拉起网关 |
| `CCR_DOCKER_INIT_CONFIG` | `1` | 设为 `0` 禁用首启 `config.json` 引导 |
| `CCR_DOCKER_SYNC_PUBLIC_ENDPOINT` | `1` | 设为 `0` 停止启动时同步监听与公开端点字段 |

值得注意的是 `CCR_PUBLIC_BASE_URL` 的语义：它只负责把客户端应使用的地址写入 CCR 的 `routerEndpoint`，并不会自动发布 Docker 端口。当宿主端口、域名或协议变化时，必须同步更新该变量并重建容器。

Sources: [Dockerfile](Dockerfile#L26-L36), [docker/README.md](docker/README.md#L1-L120)

## 使用 Compose 与 docker run 部署

仓库根目录的 `docker-compose.yml` 提供了最小可用的 Compose 配置：构建本地镜像、发布 `3458:8080`、挂载命名卷 `ccr-data`，并设置 `restart: unless-stopped`。默认映射不带宿主 IP，会监听宿主机所有网卡；仅本机访问时应改为 `"127.0.0.1:3458:8080"`。

```sh
# Compose 快速启动
docker compose up -d --build
docker compose logs -f ccr
```

裸 `docker run` 与 Compose 等价，且仓库提供了便捷脚本 `npm run docker:build` 与 `npm run docker:run`（后者使用 `--rm` 运行临时容器，无固定名称与重启策略）。两者都应在首次启动后打开 `http://127.0.0.1:3458`，添加供应商与模型、在 **API Keys** 页面创建 CCR 客户端 Key，再从 **Server** 页面启动网关。

Sources: [docker-compose.yml](docker-compose.yml#L1-L15), [package.json](package.json#L50-L51)

## 升级、备份与回滚

升级流程遵循「先备份、再重建、后验证」的原则。数据迁移在持久卷上自动执行，但回滚时不能假设新版本数据库总可被旧构建读取，因此必须保留升级前的备份。

```sh
# 升级前完整备份（先停止写入）
docker compose stop ccr
docker compose cp ccr:/data/. ./ccr-data-backup/
docker compose start ccr

# 升级
git pull
docker compose build --pull
docker compose up -d
docker compose ps
docker compose logs --tail=200 ccr
```

应用层最安全的备份是 **Settings → Export data**；完整卷备份则需先停止写入。恢复时应复制到新的空卷或空 `/data` 目录，不要把旧备份覆盖到仍有新数据的活跃卷上——残留的 SQLite WAL/SHM 文件与新运行时文件会导致状态不一致。`docker compose down` 默认保留命名卷，`docker compose down --volumes` 才会删除持久化数据。

Sources: [docker/README.md](docker/README.md#L1-L120)

## 认证与网络安全

容器存在两类相互独立的认证层：`CCR_WEB_AUTH_TOKEN` 保护管理 RPC（Nginx 将其注入管理页 URL，浏览器以 `x-ccr-web-auth` 头回传），而 **API Keys** 页面创建的 CCR 客户端 Key 保护模型网关请求，二者都与上游供应商凭据分离。无固定 Token 时每次启动都会生成新随机值，打开 `/` 仍能工作（Nginx 重定向到 tokenized URL），但持久或远程部署必须设置稳定强 Token。

安全实践上，应将发布端口绑定到 `127.0.0.1`，除非明确需要局域网或远程访问；切勿在无 TLS、防火墙与固定强 Token 的情况下将管理 UI 暴露到不受信网络。tokenized 管理 URL 应视为机密——它可能被记录在浏览器历史、代理日志与截图中。暴露网关路由前应先创建作用域化的 CCR 客户端 Key，不要复用上游供应商凭据作为客户端 Key。

Sources: [docker/README.md](docker/README.md#L1-L80)

## 镜像发布流水线

Docker Hub 镜像 `musistudio/claude-code-router` 的发布由 GitHub Actions 工作流驱动，采用手动触发（`workflow_dispatch`）并要求输入 Git ref 与版本号。工作流首先校验输入的版本号与 `package.json` 版本一致、ref 与版本号匹配，随后通过 QEMU 与 Buildx 构建 `linux/amd64` 与 `linux/arm64` 双平台镜像，同时推送 `:version`、`:major.minor` 与 `:latest` 三个标签，并利用 GitHub Actions 缓存加速后续构建。

```mermaid
flowchart LR
    A["手动触发 ref + version"] --> B["校验版本与 package.json 一致"]
    B --> C["QEMU + Buildx 双平台构建"]
    C --> D["推送 :version :major.minor :latest"]
    D --> E["imagetools inspect 校验"]
```

Sources: [.github/workflows/docker-release.yml](.github/workflows/docker-release.yml#L1-L70)

## 烟雾测试与故障排查

仓库提供了隔离的 Docker 烟雾测试 `npm run test:docker`，它会构建镜像、启动临时容器与卷、验证只有 Nginx 端口被发布、检查 UI/RPC 认证、测试公开端点迁移、启动配置好的网关并检查 `/health`，最后清理资源。该测试对「仅发布 Nginx 端口」「首启 302 跳转」「未配置模型时 `/health` 返回 502」等行为做了精确断言，可作为镜像正确性的金标准。可用 `CCR_DOCKER_TEST_SKIP_BUILD=1` 复用现有镜像，或用 `CCR_DOCKER_TEST_IMAGE` 指定其它本地标签。

常见故障现象与原因如下表所示，其中 `/` 返回 302 与未配置模型时 `/health` 返回 502 均为预期行为而非故障。

| 现象 | 原因与处理 |
| --- | --- |
| `/` 返回 302 | 预期行为，Nginx 重定向到带管理 Token 的页面 |
| `/health` 返回 502 | 检查的是模型网关，未配置模型/未启动网关时属预期 |
| 改 Token 后 UI 返回 401 | 重新打开不带参数的根地址，关闭使用旧 Token 的标签页 |
| 客户端仍用旧端口/主机名 | 更新 `CCR_PUBLIC_BASE_URL` 并重建容器，保持端点同步开启 |
| 重建后配置消失 | 确认 `/data` 已挂载且复用了同一卷，勿误用 `--volumes` |
| 容器健康但模型请求失败 | 容器健康仅验证 Nginx/UI 可达，需检查服务状态、供应商连通性、客户端 Key 与请求日志 |

Sources: [tests/system/docker-smoke.mjs](tests/system/docker-smoke.mjs#L1-L60), [docker/README.md](docker/README.md#L1-L40)

## 阅读建议

本页已覆盖容器化部署的完整生命周期。若需深入理解网关请求如何在容器内被处理与路由，可参阅 [网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian) 与 [路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi)；若要理解 `config.json` 与 `config.sqlite` 的存储与迁移机制，可参阅 [CLI 入口与配置文件管理](23-cli-ru-kou-yu-pei-zhi-wen-jian-guan-li)；若要了解管理 RPC 与 Web UI 的职责划分，可参阅 [Web 管理服务与 UI](22-web-guan-li-fu-wu-yu-ui)；若关注非容器化的构建打包流程，可参阅 [构建、打包与发布流程](24-gou-jian-da-bao-yu-fa-bu-liu-cheng)。
Claude Code Router（简称 CCR）是一个**运行在本地的模型网关与控制平面**，它面向编程类 Agent（Claude Code、Codex、Grok CLI、Kimi CLI 等十余款客户端）提供一个统一的本地入口。本页面面向初次接触 CCR 的开发者，回答三个最根本的问题：**它是什么、它由哪些部分组成、它的代码长什么样**。读完本页后，你将能理解 CCR 的整体定位与代码布局，并知道接下来该按什么顺序深入各个子系统。

Sources: [README_zh.md](README_zh.md#L1-L120)

## CCR 是什么：一个"本地路由器"

CCR 的核心价值可以概括为一句话：**让所有 Agent 共享同一个稳定的本地出口，把"连哪个供应商、用哪个模型、失败了怎么办"这些决策集中到一个地方处理**。在实际使用中，所有 Agent 客户端不再直连各自供应商，而是把请求统一发送到 CCR 监听的本地端口 `http://127.0.0.1:3456`，由 CCR 完成路由、降级、增强与观测后，再转发到最终命中的供应商。

这种设计解决了一个普遍痛点：以往每个 Agent 都要各自维护一套供应商密钥和模型配置，切换供应商意味着反复修改多个配置文件。CCR 让开发者**只改一处配置**，即可让所有客户端同步生效。它的能力范围从 README 的核心能力表中可以直观看出：Agent 配置档案、供应商预设、模型与路由、工具与扩展（Fusion/ToolHub）、访问与额度、日志与观测，以及通过微信/Slack/Discord 等渠道接力 Agent 的 AgentClaw 功能。

Sources: [README_zh.md](README_zh.md#L58-L75), [README_zh.md](README_zh.md#L247-L260)

从数据流的角度看，CCR 处于一个清晰的中间位置，可以用下面的图来表达它的定位：

```mermaid
flowchart LR
    subgraph Agents["Agent 客户端"]
        A1["Claude Code"]
        A2["Codex"]
        A3["Kimi CLI"]
        A4["兼容 API 客户端"]
    end
    CCR["Claude Code Router<br/>本地网关 :3456<br/>路由 · 凭据 · 工具 · 日志"]
    subgraph Providers["供应商"]
        P1["Anthropic"]
        P2["OpenAI"]
        P3["Gemini"]
        P4["自定义兼容端点"]
    end
    A1 --> CCR
    A2 --> CCR
    A3 --> CCR
    A4 --> CCR
    CCR --> P1
    CCR --> P2
    CCR --> P3
    CCR --> P4
```

上面的拓扑正是 README「工作方式」一节所描述的结构——所有客户端收敛到 CCR 的 `:3456` 端口，再由 CCR 分发到命中的供应商与账号。

Sources: [README_zh.md](README_zh.md#L241-L246)

## 项目由哪些部分组成：Monorepo 结构

CCR 是一个采用 **npm workspaces** 组织的 monorepo，根 `package.json` 声明了 `packages/*` 作为工作区，并设置了 `node >= 22` 的运行环境要求。四个子包各司其职，共同构成完整的应用：

| 子包 | 包名 | 职责 | 关键入口 |
| --- | --- | --- | --- |
| `packages/core` | `@claude-code-router/core` | 网关核心、路由、供应商、存储服务 | `dist/main/server.js` |
| `packages/cli` | `@musistudio/claude-code-router` | CLI 入口（`ccr` 命令） | `dist/main/cli.js` |
| `packages/electron` | `@claude-code-router/electron` | Electron 桌面应用外壳 | `dist/main/main.js` |
| `packages/ui` | `@claude-code-router/ui` | Web 管理界面（React + BaseUI） | — |

Sources: [package.json](package.json#L1-L20), [packages/core/package.json](packages/core/package.json#L1-L14), [packages/cli/package.json](packages/cli/package.json#L1-L20)

四个包的分工体现了清晰的**分层边界**：`core` 是纯逻辑核心，不依赖任何 UI 框架；`ui` 是纯前端界面；`electron` 负责把 `core` 和 `ui` 装进桌面容器；`cli` 则提供不依赖 Electron 的轻量启动方式。这种边界由架构测试（`tests/architecture/package-boundaries.test.mjs`）显式约束。

Sources: [tests/architecture/package-boundaries.test.mjs](tests/architecture/package-boundaries.test.mjs#L1-L30)

从目录树可以更直观地看到整个仓库的布局：

```
claude-code-router/
├── packages/            # 核心源码（core / cli / electron / ui）
│   └── core/src/        # 网关核心（最重要的目录）
│       ├── gateway/     # 网关服务与请求流水线
│       ├── routing/     # 路由配置编译与模型解析
│       ├── providers/   # 供应商预设与凭据池
│       ├── mcp/         # Fusion / ToolHub 等 MCP 集成
│       ├── observability/ # 请求日志与原始追踪
│       ├── usage/       # 用量统计与计费归因
│       ├── proxy/       # 本地代理与系统证书
│       ├── agents/      # 各 Agent 客户端集成
│       └── storage/     # SQLite 存储
├── docs/                # 文档站点（Astro + 国际化）
├── build/               # 构建、打包与测试脚本
├── docker/              # Docker 部署配置
├── extension/chrome/    # Chrome 扩展
└── tests/               # 架构、E2E、系统测试
```

Sources: [packages/core/src](packages/core/src), [package.json](package.json#L1-L50)

## 核心代码长什么样：网关与数据流

CCR 的"心脏"位于 `packages/core/src`，其目录结构与文档目录几乎一一对应。理解这个结构，就等于拿到了阅读整个项目的**地图**。

首先看**网关的启动与请求处理**。网关的对外门面是 `gateway/service.ts`，它只是一个历史兼容的再导出模块，真正的实现被拆到 `gateway/application/gateway-service.ts` 这个 571 行的核心类 `GatewayService` 中。这个类负责编排一切：加载配置、启动代理服务、编译路由、管理路由脚本运行时、同步账单与原始追踪等。

Sources: [packages/core/src/gateway/service.ts](packages/core/src/gateway/service.ts#L1-L19), [packages/core/src/gateway/application/gateway-service.ts](packages/core/src/gateway/application/gateway-service.ts#L1-L70)

请求进入网关后，实际的**处理流水线**集中在 `gateway/request/pipeline.ts`（990 行）这一个文件里。从它的 import 清单就能看出一次请求会经历哪些阶段：协议适配（`protocol-adapter`）、上下文归档（`context-archive`）、凭据池记录（`credential-pool`）、模型发现（`model-discovery`）、用量归因（`pricing-service`）、上游回退执行（`upstream/executor`）、路由判定（`protocol-endpoints`）等。整个流水线的处理顺序是理解 CCR 运行原理的关键，详细展开见后续的[网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian)。

Sources: [packages/core/src/gateway/request/pipeline.ts](packages/core/src/gateway/request/pipeline.ts#L1-L50)

**路由配置如何生效**是另一个核心问题。`routing/config-compiler.ts` 中的 `compileRouterConfig` 函数揭示了路由的编译流程：先构建 `ModelRegistry`（模型注册表），再编译规则（rules）与配置档案（profiles），最后汇总诊断信息（diagnostics）与 fallback 配置。这意味着路由配置不是运行时逐条解释的，而是**先编译成结构化对象**再执行，这正是后续[路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi)要展开的内容。

Sources: [packages/core/src/routing/config-compiler.ts](packages/core/src/routing/config-compiler.ts#L1-L60)

最后看**持久化层**。CCR 用 SQLite 存储各类数据，从 `config/constants.ts` 可以看到所有数据库文件的位置：`config.sqlite`（应用配置）、`request-logs.sqlite`（请求日志）、`usage.sqlite`（用量统计）、`context-archive.sqlite`（上下文归档）等。这些文件分别对应了文档目录中"可观测性与用量"和"上下文归档"等章节。

Sources: [packages/core/src/config/constants.ts](packages/core/src/config/constants.ts#L20-L31)

## 三种运行方式：桌面端、CLI 与 Docker

CCR 提供了三种等价的运行方式，共享同一套核心逻辑（`core` 包），区别只在于外层容器：

| 运行方式 | 启动入口 | 管理界面端口 | 网关端口 | 适用场景 |
| --- | --- | --- | --- | --- |
| 桌面端（推荐） | Electron 应用 | 内置界面 | `127.0.0.1:3456` | 日常开发，图形化管理 |
| CLI | `ccr ui` 命令 | `127.0.0.1:3458` | `127.0.0.1:3456` | 服务器或轻量环境 |
| Docker | `docker compose up -d --build` | 宿主机 `3458`（映射到容器 `8080`） | `3456` | 容器化部署 |

Sources: [README_zh.md](README_zh.md#L203-L235), [docker-compose.yml](docker-compose.yml#L9-L10), [docker/entrypoint.sh](docker/entrypoint.sh#L7-L12)

三种方式的核心服务器入口都是 `packages/core/src/entrypoints/server.ts`，它调用 `startWebManagementServer` 启动统一服务，并支持 `--startGateway` 参数控制是否同时启动网关运行时。这一统一入口保证了不同运行方式下行为的一致性。

Sources: [packages/core/src/entrypoints/server.ts](packages/core/src/entrypoints/server.ts#L1-L60)

## 接下来读什么

按照文档目录的认知递进关系，建议你按下述顺序深入。先掌握**最基础的使用流程**，再理解**核心的网关与路由机制**，最后根据兴趣探索**扩展能力与工程化**。

**第一步（快速上手）**：从[快速开始](2-kuai-su-kai-shi)了解如何启动 CCR 并完成第一次请求，然后阅读[安装与运行方式](3-an-zhuang-yu-yun-xing-fang-shi)掌握三种运行方式的差异，最后通过[配置模型与供应商](4-pei-zhi-mo-xing-yu-gong-ying-shang)完成初始配置。

**第二步（深入理解）**：从[整体架构与 Monorepo 结构](5-zheng-ti-jia-gou-yu-monorepo-jie-gou)建立代码层面的全局认知，随后进入核心网关章节，依次理解[网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian)、[路由配置编译与模型解析](7-lu-you-pei-zhi-bian-yi-yu-mo-xing-jie-xi)和[路由策略引擎与脚本运行时](8-lu-you-ce-lue-yin-qing-yu-jiao-ben-yun-xing-shi)。

**第三步（按需探索）**：若你关心供应商如何接入，读[供应商预设与目录体系](10-gong-ying-shang-yu-she-yu-mu-lu-ti-xi)；若你关注扩展能力，读[Fusion 视觉与网络搜索 MCP](13-fusion-shi-jue-yu-wang-luo-sou-suo-mcp)；若你需要观测真实运行情况，读[请求日志与原始追踪](16-qing-qiu-ri-zhi-yu-yuan-shi-zhui-zong)。
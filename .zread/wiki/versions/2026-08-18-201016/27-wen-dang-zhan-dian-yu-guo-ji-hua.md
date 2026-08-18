本文档页面剖析 Claude Code Router（CCR）官方文档站点的架构设计与国际化（i18n）实现。站点基于 Astro 构建，采用「单一数据源 + 双语言内容镜像 + 声明式结构注册」的架构：所有页面通过一个中心化的 `docs-structure.ts` 注册表驱动，中文与英文内容以完全对称的 Markdown 目录组织，路由、侧边栏、语言切换、搜索索引均由同一套配置数据派生而来。这一设计的核心价值在于——新增一页文档只需在一处登记，两个语言版本的路由、导航、上下页链接与搜索索引即自动生成，彻底消除了手工同步双语元数据带来的漂移风险。

Sources: [astro.config.mjs](docs/astro.config.mjs#L1-L114)

## 整体架构与数据流

文档站点遵循「配置即真相（configuration-as-truth）」原则。真正的内容存放在 `src/content/docs/{zh,en}/` 两个语言目录中，而所有结构性元数据（页面 key、路径、导航标签、侧边栏分组、章节归属）则集中在 `docs-structure.ts` 这一份 TypeScript 注册表里。渲染层由 `DocPage.astro` 组件统一承接：它接收一个 `locale` 和一个 `pageKey`，据此查找对应的 Markdown 模块与结构定义，再把解析后的数据注入 `DocsLayout.astro` 完成页面装配。

下面的 Mermaid 图展示了从源码到最终静态站点的完整数据流：

```mermaid
flowchart TB
    subgraph Source["内容源（双语镜像）"]
        ZH["src/content/docs/zh/**/*.md"]
        EN["src/content/docs/en/**/*.md"]
    end

    subgraph Registry["声明式注册表"]
        STRUCT["docs-structure.ts<br/>docPages / docSections<br/>路径·标签·侧边栏·章节"]
        I18N["i18n/content.ts<br/>UI 文案·语言选项"]
        GLOB["section-docs.ts<br/>configuration-docs.ts<br/>agentclaw-docs.ts<br/>import.meta.glob 预加载"]
    end

    subgraph Render["渲染层"]
        PAGE["pages/*.astro<br/>按 locale 分流<br/>getStaticPaths 枚举 slug"]
        DOC["components/DocPage.astro<br/>统一装配 props"]
        LAYOUT["layouts/DocsLayout.astro<br/>顶栏·侧边栏·搜索·语言切换"]
    end

    subgraph Output["静态产物"]
        SEARCH["search-index-[locale].json<br/>按语言生成搜索索引"]
        SITE["静态 HTML<br/>sitemap · hreflang · canonical"]
    end

    ZH --> GLOB
    EN --> GLOB
    STRUCT --> DOC
    I18N --> DOC
    GLOB --> PAGE
    PAGE --> DOC
    DOC --> LAYOUT
    STRUCT --> SEARCH
    DOC --> SEARCH
    LAYOUT --> SITE
```

三个 `*-docs.ts` 模块通过 `import.meta.glob(..., { eager: true })` 在构建期预加载各自目录下的全部 Markdown 文件，配合 Astro 的 `getStaticPaths` 静态生成每一页。这意味着站点是纯静态输出（`output: "static"`），无需服务端运行时，适合直接部署到 GitHub Pages。

Sources: [docs-structure.ts](docs/src/docs-structure.ts#L658-L671) [section-docs.ts](docs/src/section-docs.ts#L1-L28) [configuration-docs.ts](docs/src/configuration-docs.ts#L1-L39) [agentclaw-docs.ts](docs/src/agentclaw-docs.ts#L1-L42)

## 中心化结构注册表：docs-structure.ts

整个站点的骨架由 `docs-structure.ts` 中的三个核心数据结构定义，它们是国际化得以「一处修改、双语生效」的基石。

### 页面注册表 docPages

`docPages` 是一个 `DocPageDef[]` 数组，每个条目定义一个文档页面，其关键字段采用 `LocaleText` 类型——即 `{ zh: string; en: string }` 的双语值对象：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `key` | `string` | 稳定的页面标识，如 `configuration/providers`，与语言无关 |
| `section` | `DocSectionKey` | 所属章节，决定侧边栏归属与上下页范围 |
| `label` | `LocaleText` | 双语的显示名称 |
| `path` | `LocaleText` | 双语的 URL 路径，如 `{ zh: "/configuration/providers/", en: "/en/configuration/providers/" }` |
| `source` | `LocaleText` | 双语的 Markdown 相对路径，指向各自语言目录 |

路径设计有一个明确的约定：中文是根路径（`/...`），英文统一加 `/en/` 前缀（`/en/...`）。这一约定贯穿语言切换逻辑与路由解析。

Sources: [docs-structure.ts](docs/src/docs-structure.ts#L10-L35) [docs-structure.ts](docs/src/docs-structure.ts#L115-L126)

### 章节注册表 docSections

`docSections` 定义了顶栏导航与侧边栏的分组结构。每个章节通过 `navLabel` 和 `navPath` 提供双语导航信息，并可携带三个关键修饰符：

- **`standalone`**：标记独立功能章节（如 Fusion、ToolHub、智能路由、AgentClaw），这些章节渲染扁平的单章节侧边栏，而不进入跨章节的目录树。
- **`feature`**：将章节提升为顶栏「主要入口」，包含 `featured` 标志控制其是否优先展示。
- **`inSidebarTree`**：标记章节是否出现在跨章节侧边目录树中（仅 `documentation`、`guides` 等少数章节开启）。

章节内部的 `groups` 数组进一步组织侧边栏条目，每个条目要么通过 `pageItem(key)` 引用 `docPages` 中的页面，要么声明为 `anchor` 锚点。这种「按 key 引用」而非「按文本引用」的设计，保证了侧边栏条目标识永不依赖翻译后的标题文本。

Sources: [docs-structure.ts](docs/src/docs-structure.ts#L37-L68) [docs-structure.ts](docs/src/docs-structure.ts#L398-L470)

### 派生函数与语言映射

注册表之上，一系列纯函数负责把声明数据「编译」为渲染所需的各种形态。其中对国际化最关键的是 `zhToEnPath` 与 `enToZhPath` 两个映射表——它们由 `docPages` 通过 `Object.fromEntries` 直接派生，建立了中英路径的双向对应关系，成为语言切换器的数据源：

```typescript
export const zhToEnPath: Record<string, string> = Object.fromEntries(
  docPages.map((page) => [page.path.zh, page.path.en])
);
export const enToZhPath: Record<string, string> = Object.fromEntries(
  docPages.map((page) => [page.path.en, page.path.zh])
);
```

此外，`getPrevNext` 依据页面在 `docPages` 数组中的顺序计算上下页，并严格限制在同一章节内（跨章节不产生上一页/下一页）；`resolveSidebarGroups` 把侧边栏分组的页面引用解析为当前语言下的标签与路径；`pageKeyFromSlug` 则反向从 URL 末段还原页面 key，供动态路由 `[slug].astro` 定位活跃侧边栏项。

Sources: [docs-structure.ts](docs/src/docs-structure.ts#L726-L752) [docs-structure.ts](docs/src/docs-structure.ts#L631-L643) [docs-structure.ts](docs/src/docs-structure.ts#L687-L724)

## UI 文案与国际化资源：i18n/content.ts

`i18n/content.ts` 是界面文案（而非正文内容）的国际化仓库。它导出 `docsContent` 对象，以 `zh` 和 `en` 为键，每个语言包含四类资源：

- **页面级元数据**：`htmlLang`（`zh-CN` / `en`）、`pageTitle`、`metaDescription`，用于设置 `<html lang>` 属性与 SEO 描述。
- **导航数据**：`navItems` 与 `featureNavItems`，通过调用 `docs-structure.ts` 中的 `navItems(locale)` 与 `featureNavItems(locale)` 函数动态生成，按当前语言返回导航项。
- **目录标题**：`tocTitle`（「本页内容」/「On this page」）。
- **UI 交互文案**：`ui` 对象聚合了搜索框占位符、复制按钮、主题切换、上下页、GitHub 链接等几十条界面字符串。

`languageOptions` 数组是语言切换器的配置源，定义了两个可选语言及其首页路径（中文 `/`、英文 `/en/`）。整个 `docsContent` 以 `as const` 声明，提供完整的字面量类型推导，确保在使用侧对缺失字段进行编译期检查。

Sources: [i18n/content.ts](docs/src/i18n/content.ts#L1-L71)

## 双语内容镜像目录

正文内容以「完全镜像」的目录结构组织在两个语言目录下，文件相对路径一一对应。例如 `configuration/providers` 页面在两侧分别是：

| 语言 | 路径 | 说明 |
| --- | --- | --- |
| 中文 | `src/content/docs/zh/configuration/providers.md` | 根路径 `/configuration/providers/` |
| 英文 | `src/content/docs/en/configuration/providers.md` | 加前缀 `/en/configuration/providers/` |

`docs-structure.ts` 中每个页面的 `source` 字段（`{ zh: "...", en: "..." }`）指向这两份对称文件。`docModule(locale, source)` 函数根据语言从对应的 `import.meta.glob` 结果集中取出模块，若找不到则抛出明确错误，从而在构建期暴露「某语言缺少某页面」的同步问题。

Markdown 的 frontmatter 定义了 `title`、`pageTitle`、`eyebrow`、`lead` 四个字段，其中 `title` 作为页面主标题与文档标题，`lead` 作为页面的描述性导语。Markdown 标题（`##` / `###`）会自动生成右侧目录（TOC），代码块由 Shiki 以双主题（亮色 `github-light`、暗色 `github-dark`）高亮。

Sources: [docs-structure.ts](docs/src/docs-structure.ts#L672-L684) [index.md](docs/src/content/docs/zh/index.md#L1-L8) [astro.config.mjs](docs/astro.config.mjs#L101-L113)

## 路由与渲染层

### 按 locale 分流的页面入口

Astro 的文件系统路由与 locale 目录结构自然对应。首页是一个极简入口，仅向 `DocPage` 传入语言标识：

```astro
<!-- src/pages/index.astro -->
<DocPage locale="zh" />
<!-- src/pages/en/index.astro -->
<DocPage locale="en" />
```

动态页面则采用 `getStaticPaths` 枚举。以 guides 章节为例，`[slug].astro` 通过 `sectionSlugFromPath` 从预加载的 Markdown 模块中提取 slug，再经 `pageKeyFromSlug` 反查活跃侧边栏项，最终渲染 `DocPage`。中文与英文各有一份 `[slug].astro`，分别遍历 `zhGuideDocs` 与 `enGuideDocs`，形成对称的路由入口。其中 `provider`、`agent-profile`、`observability` 三个页面因内嵌交互式 UI 而走专用页面入口，被 `getStaticPaths` 显式过滤。

Sources: [index.astro](docs/src/pages/index.astro#L1-L6) [en/index.astro](docs/src/pages/en/index.astro#L1-L6) [guides/[slug].astro](docs/src/pages/guides/[slug].astro#L1-L25) [en/guides/[slug].astro](docs/src/pages/en/guides/[slug].astro#L1-L25)

### DocPage：统一装配组件

`DocPage.astro` 是国际化渲染的中枢。它接收 `locale` 与 `pageKey`（或直接传入的 `doc` 模块），完成以下关键工作：

1. **资源解析**：通过 `docsContent[locale]` 取出当前语言的 UI 文案与导航；通过 `getSection(pageKey)` 与 `docModule(locale, ...)` 取出结构定义与内容模块。
2. **导航本地化**：调用 `resolveSidebarGroups`、`buildSectionTree` 等函数，把侧边栏条目解析为当前语言的标签与路径。
3. **上下页计算**：`getPrevNext` 返回同章节的前后页，再经 `toPageNavLink` 映射为当前语言的标签与路径。
4. **编辑链接生成**：`editUrl` 拼接出当前语言源文件的 GitHub 编辑地址，使「在 GitHub 上编辑此页」跳转精确到对应语言的 Markdown。
5. **首屏标记**：`isHome` 仅当 `pageKey === "documentation"` 且渲染的是章节索引文档时为真，控制首页特殊的标题展示。

这种集中式的装配意味着「语言」只是一系列解析函数的输入参数，渲染逻辑本身完全与语言无关，从根本上避免了模板中散落的 `if (locale === "zh")` 分支。

Sources: [DocPage.astro](docs/src/components/DocPage.astro#L1-L177)

### DocsLayout 与语言切换器

`DocsLayout.astro` 负责顶栏、侧边栏、搜索框、主题切换的最终呈现。其语言切换逻辑是国际化闭环的关键——它不依赖硬编码，而是通过三个纯函数动态计算目标语言路径：

- `toEnglishPath(path)`：把中文路径映射到英文路径。根路径 `/` 特判为 `/en/`，其余路径优先查 `zhToEnPath` 映射表，未命中则回退到 `/en/`。
- `toChinesePath(path)`：反向映射，`/en/` 特判为 `/`，其余剥离 `/en` 前缀。
- `languageHref(option)`：根据选项的语言调用上述函数，生成当前页在目标语言下的 URL。

这一设计保证了「切换语言」不是跳回语言首页，而是精确跳转到**当前页面的对应语言版本**。同时，布局在 `<head>` 中为每个语言输出 `rel="alternate" hreflang` 链接，并在每个页面注入 `canonical` URL，为搜索引擎提供完整的语言关系声明。布局还基于 `locale` 生成按语言区分的搜索索引 URL（`/search-index-${locale}.json`），使每个语言版本加载自己的索引。

Sources: [DocsLayout.astro](docs/src/layouts/DocsLayout.astro#L63-L117) [DocsLayout.astro](docs/src/layouts/DocsLayout.astro#L120-L132) [DocsLayout.astro](docs/src/layouts/DocsLayout.astro#L148-L158)

## 搜索索引的按语言生成

搜索功能采用了「构建期生成静态索引 + 客户端纯文本检索」的方案。`search-index-[locale].json.ts` 是一个 Astro 端点，通过 `getStaticPaths` 声明生成 `zh` 与 `en` 两个语言版本的索引文件。其 `GET` 处理器遍历 `docPages`，对每个页面调用 `docModule(locale, page.source[locale])` 取出**对应语言**的内容，产出两类索引条目：

- **page 条目**：包含标题、面包屑、路径、标题列表与正文摘要（截取前 300 字符）。
- **section 条目**：通过 `sectionSlices` 函数按 `h2`/`h3` 标题把正文切分为片段，每个片段携带标题锚点路径（如 `/configuration/providers/#某标题`），实现「搜索直达小节」。

`stripMarkdown` 函数负责清洗 Markdown 语法——丢弃围栏代码块内容、去除 HTML 标签、图片与链接语法、行内代码、列表与标题标记、加粗斜体等，将正文还原为纯文本以供检索。客户端在 `DocsLayout` 的内联脚本中惰性加载对应语言的索引文件，用「标题 + 面包屑 + 摘要」组合的 haystack 做包含匹配，并按命中位置打分排序。

Sources: [search-index-[locale].json.ts](docs/src/pages/search-index-[locale].json.ts#L1-L112) [DocsLayout.astro](docs/src/layouts/DocsLayout.astro#L640-L686)

## 遗留 URL 重定向与站点配置

站点在演进过程中经历了路径重构（例如 `/configuration/` 这类旧路径被迁移为章节首页），为保持旧链接可用，采用了「重定向占位页 + sitemap 过滤」的策略。

`astro.config.mjs` 中维护了一个 `redirectPaths` 集合，显式列出所有遗留 URL（含中文与英文两个语言版本，以及 AgentClaw 各平台的中英旧路径）。该集合服务于两个目的：其一，`sitemap` 集成的 `filter` 函数会排除这些重定向页，避免它们污染站点地图；其二，对应的 `.astro` 页面（如 `src/pages/en/configuration.astro`）渲染 `Redirect.astro` 组件，通过 `<meta http-equiv="refresh">` 与 `window.location.replace` 双保险跳转到新地址。

`Redirect.astro` 组件接收 `target`、`lang`、`label` 三个参数，生成一个携带 `canonical` 链接的极简 HTML 页，并尊重 `ASTRO_BASE` 前缀进行路径拼接。值得注意的是，客户端脚本使用 `window.location.replace` 而非 `location.href`，避免在浏览器历史中残留重定向记录。

Sources: [astro.config.mjs](docs/astro.config.mjs#L44-L81) [astro.config.mjs](docs/astro.config.mjs#L83-L96) [Redirect.astro](docs/src/components/Redirect.astro#L1-L30) [en/configuration.astro](docs/src/pages/en/configuration.astro#L1-L6)

## UI 包的资源复用与构建集成

文档站点不仅承载文字内容，还直接复用 monorepo 中 `packages/ui` 的 React 组件（通过交互式演示组件如 `LogsViewDemo.tsx`、`ObservabilityViewDemo.tsx` 等内嵌到 guides 页面）。这带来一个构建层面的关键问题：UI 包内部以 `import url from "@/assets/x.png"` 方式导入图片，期望得到 URL 字符串，而 Astro 的 `astro:assets` 会拦截这些导入并返回 `{ src, ... }` 元数据对象，导致图片渲染为 `[object Object]`。

为解决这一冲突，`astro.config.mjs` 中定义了一个自定义 Vite 插件 `uiAssetsAsUrlPlugin`，它在 `resolveId` 阶段（`enforce: "pre"`）拦截所有来自 `packages/ui/src/assets` 目录且扩展名匹配图片正则的导入，强制追加 `?url` 查询参数，使其走 Vite 的普通 URL 字符串路径。同时通过 `resolve.alias` 将 `@` 别名指向 UI 包源码、`@ccr/core` 指向 core 包源码，使文档站点能直接消费 monorepo 内的共享代码。

Sources: [astro.config.mjs](docs/astro.config.mjs#L13-L40) [astro.config.mjs](docs/astro.config.mjs#L86-L100)

## 构建与部署流程

文档站点的 CI 部署由 `.github/workflows/docs.yml` 驱动，采用「构建 + 部署」两阶段 Job。构建阶段在路径过滤下触发（仅 `docs/**` 或工作流自身变更时运行），使用 `withastro/action@v6` 官方 Action 在 `docs` 子目录下执行构建，并通过环境变量注入 `ASTRO_SITE: https://ccrdesk.top` 与 `ASTRO_BASE: /`。部署阶段依赖构建产物，通过 `actions/deploy-pages@v5` 发布到 GitHub Pages，且配置了 `concurrency: { group: pages }` 防止并发部署冲突。

由于站点是纯静态输出（`output: "static"`），构建产物不依赖任何服务端运行时，这与 GitHub Pages 的静态托管模型完全契合。本地开发则通过 `npm run dev` 启动 Astro 开发服务器，`npm run build` 与 `npm run preview` 分别用于构建与预览。

Sources: [docs.yml](.github/workflows/docs.yml#L1-L59) [README.md](docs/README.md#L1-L34) [package.json](docs/package.json#L1-L33)

## 架构要点总结

文档站点的国际化架构可以用「一个中心、两套镜像、纯函数派生」来概括。`docs-structure.ts` 作为唯一的结构真相源，用 `LocaleText` 类型把双语元数据内聚在每一个页面与章节定义中；`i18n/content.ts` 负责界面文案；两个对称的 `content/docs/{zh,en}` 目录承载正文。渲染层通过 `DocPage` + `DocsLayout` 的组合，以 `locale` 作为贯穿始终的解析参数，把声明数据编译为导航、侧边栏、上下页、编辑链接与语言切换目标。搜索索引与 sitemap 均按语言独立生成，重定向与资源复用问题通过配置层面的显式处理得到解决。这套设计的可维护性源于一个简单事实：**新增或修改任何页面，双语的结构一致性由注册表与构建期校验共同保证，而非依赖开发者手工同步**。

Sources: [docs-structure.ts](docs/src/docs-structure.ts#L1-L752) [i18n/content.ts](docs/src/i18n/content.ts#L1-L71) [DocPage.astro](docs/src/components/DocPage.astro#L1-L177)

## 延伸阅读

文档站点是 CCR 工程化体系的一环，若想理解文档所描述的产品能力本身，建议按以下路径继续深入：

- 站点结构注册表背后的构建与发布机制，见 [构建、打包与发布流程](24-gou-jian-da-bao-yu-fa-bu-liu-cheng)
- 文档中反复出现的「网关请求处理」核心概念，见 [网关请求处理流水线](6-wang-guan-qing-qiu-chu-li-liu-shui-xian)
- 文档章节「Fusion」「ToolHub」所描述的能力实现，见 [Fusion 视觉与网络搜索 MCP](13-fusion-shi-jue-yu-wang-luo-sou-suo-mcp) 与 [工具发现与 ToolHub 集成](14-gong-ju-fa-xian-yu-toolhub-ji-cheng)
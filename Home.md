Welcome to the LiteratureMap wiki!

***

## 1. 项目概览

* **定位**：纯前端（无后端、无构建步骤、无 npm 运行时依赖）的文献引用关系可视化工具。

* **核心能力**：输入文献 DOI，经 CrossRef / OpenAlex 两个公开 API 抓取元数据、参考文献与被引文献，递归构建引用网络，并用 D3.js 力导向图可视化。支持多卡片组（双向引用图 / 多源共引图）、时间排列、口袋共引分析等进阶功能。

* **数据边界**：所有数据（文献节点、卡片、探索历史、上传的 PDF）只保存在浏览器本地（IndexedDB + localStorage），对外仅访问上述两个文献 API（OpenCitations 已于 v7 整体移除），不涉及任何大模型接口。

* **语言/风格**：原生 JavaScript (ES6+)，全局作用域脚本（无模块打包器），DOM 直接操作，CSS 依赖 Tailwind（CDN）+ 少量自定义样式。

***

## 2. 技术栈与外部依赖

### 2.1 运行时外部库（index.html 中通过 CDN 引入）

| 库            | 版本        | 用途                                                                                                             |
| ------------ | --------- | -------------------------------------------------------------------------------------------------------------- |
| Tailwind CSS | CDN（play） | UI 布局与主题色（自定义 primary/secondary 等色板在 `tailwind.config` 中定义）                                                    |
| Font Awesome | 4.7       | 图标                                                                                                             |
| D3.js        | v7        | 力导向引用关系图渲染（`d3.forceSimulation`、`d3.zoom`、`d3.drag` 等）；**按需懒加载**，不随首屏下载，首次渲染图时经 `ensureD3Loaded`（graph.js）动态注入 |

> 历史：早期版本曾通过 CDN 加载 pdf.js / marked / DOMPurify，但源码中并未调用（PDF 以 Blob 存储于 IndexedDB，无内置预览；文本输出已通过 `escapeHtml` 自处理），已在代码优化中**移除**，不再产生无谓的网络请求。

### 2.2 外部数据 API

| API                | 端点                                                            | 能力                                                           |
| ------------------ | ------------------------------------------------------------- | ------------------------------------------------------------ |
| CrossRef REST      | `https://api.crossref.org/works/{doi}`                        | 主元数据源：标题、作者、期刊、出版社、年份、摘要、参考文献列表（无被引接口）                       |
| OpenAlex           | `https://api.openalex.org/works/https://doi.org/{doi}`        | 元数据补充源 + 被引数权威来源（`cited_by_count`）+ 被引列表（`cited_by_api_url` 游标分页） |

> OpenCitations 已于 v7 整体移除（曾作为被引关系源，返回"谁引用了该文献"的 citing DOI 列表），不再作为数据源。

### 2.3 本地服务依赖

* Python 3（标准库，用于 `proxy-server.py` 静态文件服务；`start_server.bat` 会排除 `WindowsApps` 目录下的伪 Python）。

***

## 3. 整体架构

### 3.1 架构分层（概念视图）

```
┌────────────────────────── 浏览器（纯前端） ──────────────────────────┐
│                                                                     │
│  index.html ── 页面骨架 + CDN 依赖 + 10 个全局脚本（按依赖序加载）       │
│  （全屏引用关系图 + 顶部/左右/底部悬浮面板 + 左右边条导航）              │
│                                                                     │
│  ┌────────────── UI / 交互层 ──────────────┐                        │
│  │  main.js（应用入口/面板交互/组切换/导入导出）│                        │
│  │  cards.js（卡片组渲染/文献详情/PDF管理菜单）│                        │
│  │  graph.js（D3 图渲染/筛选/时间排列/探索图）  │                        │
│  └──────────────────┬──────────────────────┘                        │
│                     │ 调用                                          │
│  ┌──────────────────▼──────────────────────┐                        │
│  │ 业务逻辑 / 状态层                         │                        │
│  │  query.js（查询/关系更新/无效DOI处理/续查） │                        │
│  │  data-sources.js（多源适配/限速/元数据合并）│                        │
│  │  task-queue.js（统一任务队列/按源泵调度）    │                        │
│  └──────────────────┬──────────────────────┘                        │
│                     │ 读写（markDirty / loadAll / PDF API）          │
│  ┌──────────────────▼──────────────────────┐                        │
│  │ 持久化 / 状态管理层                       │                        │
│  │  state.js（全局状态/设置/卡片工厂/口袋）     │                        │
│  │  persistence.js（统一持久化网关：分层存储/   │                        │
│  │   增量哨兵/调度器/PDF大文件）               │                        │
│  └──────────────────┬──────────────────────┘                        │
│                     │                                              │
│  ┌──────────────────▼──────────────────────┐                        │
│  │ 通用工具层                              │                        │
│  │  utils.js（统一日志/脚本加载/DOI校验/消息） │                        │
│  └─────────────────────────────────────────┘                       │
│                                                                     │
│  本地存储：IndexedDB（DB: citation-graph-db, v6）│ localStorage（设置）│
└─────────────────────────────────────────────────────────────────────┘
        │
        ▼  HTTP(S)
  CrossRef API │ OpenAlex API
```

### 3.2 脚本加载与依赖顺序

`index.html` 尾部按固定顺序加载（**顺序即依赖关系**，后续脚本可安全调用前序脚本定义的全局函数/变量）：

```
utils.js → persistence.js → state.js → data-sources.js → task-queue.js → query.js → graph.js → cards.js → main.js → trace.js
```

| 顺序 | 脚本              | 被谁依赖                                                                                                                                                     |
| -- | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1  | utils.js        | 所有模块（Logger、loadScript、showMessage、isValidDoi、debounce、escapeHtml、copyCitation、simulateDbClick）                                                          |
| 2  | persistence.js  | 定义 `window.Persistence`（统一持久化网关）；被 state/main/其它所有需落盘的模块调用                                                                                               |
| 3  | state.js        | 依赖 persistence（`notifyDataChanged → Persistence.markDirty`）；定义全局状态（literatureData/cardsCollection/distanceMap/exploreHistory/cocitationPockets/settings） |
| 4  | data-sources.js | 依赖 settings；被 query.js / task-queue.js 调用（适配器 + 限速器 + 请求统计）                                                                                              |
| 5  | task-queue.js   | 依赖 state/query（`literatureData`/`isNodeSourceQueried`）与 data-sources（`DataSourceAdapters`/批量预热/`fetchOpenalexCitedDois`/`renderSourceStatsBar`）；被 query.js / main.js 调用 |
| 6  | query.js        | 依赖 state/persistence/data-sources/task-queue/utils                                                                                                    |
| 7  | graph.js        | 依赖 state/query/utils（D3 在首次渲染时懒加载）                                                                                                                       |
| 8  | cards.js        | 依赖 state/query/graph/utils                                                                                                                               |
| 9  | main.js         | 依赖全部前序模块（应用入口，绑定 DOM 事件与面板交互）                                                                                                                            |
| 10 | trace.js        | **关键函数追踪**：加载于所有业务脚本之后，扫描 `window` / `window.Persistence` 上命中白名单 `TRACE_KEY_FNS` 的函数并包装，执行时打印 `[fn] 函数名()` 到控制台                                          |

> 注意：全部脚本共享全局作用域，函数声明全局可用，模块边界靠"注释 + 命名约定"而非 ES Module。

### 3.3 核心数据流

1. **新增文献**：用户在"新增文献"输入 DOI → `addNewNode` → `queryAndSetFocus` → `queryDoi` → `querySourceWork`（CrossRef+OpenAlex 双源元数据并行合并）→ 写入 `literatureData.nodes` → `updateRefsAndCountCited` 更新引用边/被引次数/距离图 → `setAsFocus` 建卡片。
2. **图渲染**：`ruleFilter`（基于 BFS 距离的规则筛选）→ `dateFilter`（年份区间筛选）→ `updateGraph`（D3 力导向图增量更新）。
3. **继续查询**：`continueQueryReferences/CitedBy` → 先 `prewarmOpenalex`（OpenAlex 批量预热）+ `prefetchCrossrefBatch`（CrossRef 列表预取，命中缓存零单查）→ 统一任务队列（`enqueueBatchBySource` 双源入队，源各自按 50/100 批取查，队列不可用时回退 `batchQueryDoi` 直查）→ 完成后 `refreshCardsForDoi` 刷新所有关联卡片。
4. **持久化**：任何数据改动调用 `notifyDataChanged` → `Persistence.markDirty('*')`（或按域标记）→ 调度器防抖 800ms / 节流兜底 5s → 串行 `flush` → 各域哨兵比对后增量写 IndexedDB / localStorage；页面关闭前 `beforeunload/pagehide/visibilitychange` 强制落盘。

***

## 4. 目录结构

```
citation5/
├── index.html                 # 页面入口：UI 结构（全屏图 + 悬浮面板）、CDN 依赖、设置弹窗、脚本加载顺序
├── start_server.bat           # Windows 一键启动批处理（占位释放端口 + 查找 Python + 启动服务）
├── proxy-server.py            # 本地静态文件服务器（Python 标准库，默认端口 7852）
├── README.md                  # 用户文档（功能特性/快速开始/使用说明）
├── CODE_WIKI.md               # 本文件
└── src/
    ├── css/
    │   └── styles.css         # 自定义样式（面板布局、按钮样式、滚动条、图例、隐藏滚动条工具类）
    └── js/                    # 10 个全局脚本模块（见 §3.2 加载顺序）
        ├── utils.js           # 通用工具（统一日志 Logger / loadScript / 消息 / DOI 校验）
        ├── persistence.js     # 统一持久化模块（分层存储 + 增量哨兵 + 调度器 + PDF 大文件，见 §5.3）
        ├── state.js           # 全局状态 + 设置 + 卡片工厂 + 口袋状态
        ├── data-sources.js    # 双源适配/限速/计数/批量预热
        ├── task-queue.js      # 统一任务队列（源×类型待查表 + 单飞泵 + 错误分级，见 §5.4.1）
        ├── query.js           # 查询逻辑/关系更新/续查/进度状态机
        ├── graph.js           # D3 图渲染（懒加载）/筛选/时间排列/共引筛选/探索历史图
        ├── cards.js           # 卡片组渲染/详情/列表/PDF 管理/口袋管理/卡片组编辑
        ├── main.js            # 应用入口/面板交互/组切换/导入导出/设置面板
        └── trace.js           # 关键函数追踪（白名单控制台日志）
```

***

## 5. 模块职责与关键函数

### 5.1 utils.js — 通用工具模块

| 函数                                                                          | 签名                           | 职责                                                                                                         |
| --------------------------------------------------------------------------- | ---------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `LogLevel` / `Logger`                                                       | —                            | **统一分级日志**：DEBUG/INFO/WARN/ERROR 四级，可整体开关；供全部模块调用，替代散落的 console.\*                                         |
| `loadScript`                                                                | `(src) => Promise`           | **动态脚本加载**：注入 `<script>`，去重（已加载直接 resolve），用于 D3 等依赖的按需懒加载                                                 |
| 全局错误捕获                                                                      | —                            | `window.error` / `unhandledrejection` 兜底记录，统一入 Logger                                                      |
| `escapeHtml`                                                                | `(str) => string`            | HTML 转义，防 XSS / 样式破坏（`&<>"'`）                                                                              |
| `escapeAttr`                                                                | `(str) => string`            | 属性值转义（HTML 转义 + 引号处理），全站属性输出统一入口（从 cards.js 归位至 utils）                                                     |
| `getNodeTitle(node)`                                                        | `(node) => string`           | 节点标题（取 `title[0]` 剥 HTML 标签；无标题回退 DOI）                                                                     |
| `getNodeAuthors(node)` / `getNodeMetaParts(node)` / `getNodeMetaLine(node)` | 字段工具族                        | 作者拼装 / 期刊·出版社·日期展示片段 / 展示行（供左右面板、被引列表、24h 弹层等共用，消除同类字段提取重复）                                                |
| `cleanAbstract(node)`                                                       | `(node) => string`           | 摘要纯文本化：移除 `<jats:title>` 与 HTML 标签（左右面板与 24h 弹层统一走此函数）                                                     |
| `entryDoi(x)`                                                               | `(x) => string`              | **条目 DOI 统一提取**：对象条目 `{DOI, openalexID}` 取 `.DOI`，旧库残留纯字符串兜底提取（按 **DOI**，绝不用 openalexID）；被引读取/合并/隐藏判定全链路使用 |
| `openModal(id)` / `closeModal(id)`                                          | `(id) => void`               | 统一弹层开关（切换 `hidden` 类），替换口袋管理 / 24h 更新 / 卡片组编辑三处散落的 classList 操作                                            |
| `showMessage`                                                               | `(content, type='info')`     | 右下角提示消息（success/warning/error/info 四色），3s 自动消失                                                             |
| `debounce`                                                                  | `(func, delay) => function`  | 防抖包装（用于图更新、日期筛选、自动保存）                                                                                      |
| `isValidDoi`                                                                | `(doi) => boolean`           | 校验 DOI 格式 `^10\.\d{4,}(\.\d+)*\/[\-._;()/:<>\w]+$`；后缀含 `<>` 兼容 Angew Chem 等经典格式                            |
| `getRandomOffset`                                                           | `(base, range=20) => number` | 随机偏移（新节点初始坐标）                                                                                              |
| `copyCitation`                                                              | `(details) => string`        | 生成 Nature 风格引用文本（作者/期刊/卷/页码/年份，含 HTML 斜体加粗）                                                                |
| `simulateDbClick`                                                           | `(doi) => void`              | 模拟双击当前聚焦卡片图中的指定节点：直接调用 `handleNodeDblClick`（与手动双击同一代码路径），用于"设为选中文献"                                        |

### 5.2 state.js — 全局状态管理模块

**全局状态变量（供所有模块直接读写）：**

| 变量                     | 类型                                                            | 含义                                                                                            |
| ---------------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `literatureData`       | `{ nodes: Map<DOI,node>, edges: Array }`                      | 全部文献节点与引用边（主图数据源；节点主键 = 规范化大写 DOI）                                                            |
| `edgeSet`              | `Set<"src\|tgt">`                                             | 主图边集合（O(1) 判重，与 literatureData.edges 同步维护）                                                    |
| `distanceMap`          | `Map<DOI, {DOI, citedby[], ref[], distance}>`                 | 普通引用关系图（距离/邻接信息，BFS 与建边依据；**不落盘**，加载时由 `deriveIndexes` 派生）                                    |
| `exploreDistanceMap`   | `Map<DOI, {...}>`                                             | 探索历史图的距离图（与 distanceMap 结构一致）                                                                 |
| `currentGroupId`       | `number`                                                      | 当前显示的卡片组索引（0 起；左右边条 ◀/▶ 切换）                                                                   |
| `cardsCollection`      | `Array<card>`                                                 | 全部卡片（每卡 = 聚焦文献 + 引用关系图 + 选中文献）                                                                |
| `exploreHistory`       | `{ nodes: Map, edges: [] }`                                   | 探索历史（Focus 轨迹）图数据；节点轻量化为 `{ DOI, links[], timestamp }`（links = 历史探索路径 / 导航边真源，timestamp = 时间） |
| `exploreHistoryD3Data` | `{ zoom, pan, simulation, container, svg, g, width, height }` | 探索历史图的 D3 运行时引用                                                                               |
| `cocitationPockets`    | `Array<{id, nodes, name}>`                                    | 共引用分析口袋（默认 1 个空袋，末袋非空时自动追加新空袋）                                                                |
| `nextPocketId`         | `number`                                                      | 口袋 id 分配器（递增不复用，保证共引卡绑定稳定）                                                                    |
| `nextCardId`           | `number`                                                      | 卡片 id 分配器（创建时分配、永不变更，见 §6.2）                                                                  |
| `inputData`            | `{ inputDoi, maxQueryRefs }`                                  | 输入框与最大查询数量                                                                                    |
| `settings`             | `object`                                                      | 应用设置（localStorage 持久化）                                                                        |

**设置（localStorage，key =** **`citation-graph-settings`）：**

> 双源（CrossRef / OpenAlex）固定参与、无"数据源开关"与"自动停用"机制（v7 起移除）。`loadSettings` 仍会**清理历史遗留的** **`metadataPrimary`** **/** **`citationSource`** **等废弃键**（OpenCitations 移除后其遗留键一并清理）。

| 字段                         | 默认值     | 说明                                                                                |
| -------------------------- | ------- | --------------------------------------------------------------------------------- |
| `maxQueryRefs`             | `100`   | 每次"继续查询"最大数量                                                                      |
| `timeArrangeGlobalEnabled` | `false` | "时间排列"全局开关（跨组保持，默认随卡片继承）                                                          |
| `hideFocusLinks`           | `true`  | 双向引用图中是否隐藏"与聚焦文献直接相连的连线"（默认隐藏，设置面板可切换）                                            |
| `autoUpdateEnabled`        | `false` | 自动更新被引文献开关（**默认关闭**）：开启后，距上次自动更新 **≥23h** 的窗口内自动同步聚焦历史的被引文献（失败后每 1h 自动重试，成功才重置计时） |
| `lastUpdatedTime`          | `0`     | **上次自动更新成功**的时间戳（毫秒；0 = 从未自动更新过）：驱动 ≥23h 触发窗口                                     |
| `lastAutoUpdateAttemptAt`  | `0`     | **上次自动更新尝试**时间戳（成功/失败均记录）：不足 1h 防抖跳过，失败后每小时窗口命中自动重试                               |
| `openalexMailto`           | `''`    | OpenAlex 礼貌池邮箱（可选）                                                                |
| `crossrefMailto`           | `''`    | CrossRef 礼貌池邮箱（可选）                                                                |
| `displayMode`              | `'auto'` | 显示模式：`'auto'` 自动测宽判定 / `'desktop'` 强制电脑 / `'mobile'` 强制手机（设置面板三按钮切换，手动短路自动判定，见 §9 第 28 条） |
| `significanceGamma` | `50` | 文献重要性偏好三档（0=经典优先 / 50=均衡 / 100=热点优先），γ 由 `gammaToValue` 换算（0.25 / 0.55 / 0.85），见 §9 第 39 条 |
| `suppressStrength`  | `50` | 综述抑制强度三档（0=温和 / 50=标准 / 100=强力），A（最大惩罚增量）由 `suppressionToValue` 换算（0.5 / 1.0 / 3.0），惩罚曲线为 Hermite 平滑阶跃、显式过渡带 [90,110] 文献数（拐点恰在 R=100），见 §9 第 39 条 |
| `logScore`          | `true` | 突出重点两档：`true`=平衡（节点分值取 `ln(1+S)`）/ `false`=突出（不取对数，分差更陡），见 §9 第 39 条 |
| `nodeMetric`        | `false` | 主图节点标题下方显示「评分输入量」行（引用数 R / 被引数 C / 分数 S）：默认关闭，设置面板开关开启后即时重绘，见 §9 第 43 条 |
| `pagedProgress`     | `true`  | 信息栏右侧查询进度「分页」显示（**默认开**）：按源分条——CrossRef / OpenAlex 各一行「源名 N/M + 迷你进度条」；关闭则合并为单条 cur/total。开关即时切档并持久化，渲染逻辑见 §5.5 `renderPageQueryBar` |
|  `settingsVersion`   | 缺省   | 设置存储版本标记（仅旧数据存在；`null` 视为 v1 旧版、`2` 视为 v2，加载时一次性强制迁移三档评分为新默认并写 `3`），见 §9 第 41 条 |

**关键函数：**

| 函数                                                                                                                                                     | 职责                                                                                                                                                                                                                                                                                  |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `loadSettings()` / `saveSettings()`                                                                                                                    | 从/向 localStorage 读取/写入设置（与默认值深合并；写入经 `notifyDataChanged` 统一调度）                                                                                                                                                                                                                      |
| `createCard(position)`                                                                                                                                 | 卡片结构工厂：`{ id（allocateCardId 分配，永不变更）, order（显示顺序，可重排）, type（'ref'\|'cocitation'）, sources（共引源 DOI），focusCard, d3Data, selectedCard, timeBarPosition, ruleFilteredLiteratureData, dateFilteredLiteratureData, timeArrange }`；新建卡 `order = position + 1`，`timeArrange.enabled` 继承全局开关 |
| `allocateCardId()` / `resetNextCardId()`                                                                                                               | 卡片稳定 id 分配 / 依据现有卡 id 重置分配器（避免恢复出的 id 被新建覆盖）                                                                                                                                                                                                                                        |
| `createDefaultTimeBarPosition()`                                                                                                                       | 时间条默认位置（startYear/endYear/userSet\*/minStartYear/maxEndYear）                                                                                                                                                                                                                        |
| `savePockets()` / `renamePocket(pocketId, name)` / `addNodeToPocket(doi, pocketId)` / `deleteNodeFromPocket(pocketId, doi)` / `deletePocket(pocketId)` | 口袋管理：自动清理非末尾空袋、末尾自动补空袋、增删袋内文献、删除口袋（**连带删除绑定的共引卡**）；增删文献后调用 `syncCocitationCardForPocket` 同步绑定共引卡                                                                                                                                                                                    |
| `notifyDataChanged()`                                                                                                                                  | 标记脏位并调度保存：内部调用 `Persistence.markDirty('*')`（防抖 800ms / 节流兜底 5s）                                                                                                                                                                                                                     |
| `flushSave()`                                                                                                                                          | 立即落盘（内部调用 `Persistence.flush()`）                                                                                                                                                                                                                                                    |
| 页面事件                                                                                                                                                   | `beforeunload`/`pagehide`/`visibilitychange(hidden)` 均调用 `flushSave`                                                                                                                                                                                                                |

### 5.3 persistence.js — 统一持久化模块

**定位**：全项目唯一的数据读写入口（`window.Persistence`），对外提供"调度 (markDirty/flush) + 恢复 (loadAll) + 清空 (clearAll) + 序列化 + PDF 大文件"五类 API。

**存储分层**：

| 后端                                    | 域                                         | 内容                                                                                                                                                                                                                          |
| ------------------------------------- | ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| localStorage                          | `settings`（key=`citation-graph-settings`） | 应用设置（maxQueryRefs、timeArrangeGlobalEnabled、hideFocusLinks、autoUpdateEnabled、lastUpdatedTime、lastAutoUpdateAttemptAt、openalexMailto、crossrefMailto、三档评分、nodeMetric、pagedProgress；**无数据源开关**——双源固定参与，`loadSettings` 会清理遗留的 `metadataPrimary` / `citationSource` 废弃键） |
| localStorage                          | `uiState`（key=`citation-graph-ui`）        | UI 状态（页面标题 document.title、共引口袋 cocitationPockets、当前组、面板开合/选中节点镜像 uiViewPanelState / uiViewSelected 等）                                                                                                      |
| IndexedDB（`citation-graph-db`，**v6**） | `works`                                   | 文献节点（keyPath=**DOI**；**v6 平铺 schema**，主键唯一 = node.DOI（cleanDoi 规范化，无 `doi`/`key` 别名））                                                                                                                                       |
| IndexedDB                             | `worksDetail`                             | **（v6 已物理删除）** v5 平铺 schema 下无独立 detail 存储恒为空，v6 升级路径（游标耗尽回调/同步）将其 `deleteObjectStore` 清除；仅旧库迁移路径短期兼容                                                                                                                       |
| IndexedDB                             | `cards`                                   | 卡片视图参数（不含动态 d3Data；含 id/order/pocketId/cocitationMode/type/sources 等）                                                                                                                                                       |
| IndexedDB                             | `exploreHistory`                          | 探索历史（单条 `{key:'history', nodes, edges}`）；节点轻量化为 `{ DOI, links[], timestamp }`（links=历史探索路径/导航边真源，timestamp=时间）                                                                                                              |
| IndexedDB                             | `meta`                                    | 元数据 store（哨兵/指纹表 + 自动更新历史 `autoUpdatedHistory` 单条记录，供「24h 更新」弹层展示）                                                                                                                                                          |
| IndexedDB                             | `files`                                   | 上传的补充 PDF（1MB 分片存储）                                                                                                                                                                                                         |
| 派生恢复                                  | `edges` / `distanceMap`                   | 不再落盘，加载时由 `deriveIndexes()` 从节点 `reference[]` / `is-referenced-by.data`（唯一真源）重建                                                                                                                                             |

**关键函数（对外 API）：**

| 函数                                                                                                                                                     | 职责                                                                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 后端统一接口                                                                                                                                                 | **三后端（IndexedDB / Memory 降级 / Local）统一** `get`（按主键单条读取）与 `scanKeys`（键游标迭代只返回主键不加载 value，支持 `{lower, upper}` 闭区间），文件范围查询与轻量恢复的基础；`bulkGet`/`scan` 等旧法已删除         |
| `markDirty(domainName='*')` / `flush()`                                                                                                                | 标记脏域并调度保存（防抖 800ms + 全局最大间隔 5s 兜底 + 串行写入队列）/ 立即刷新全部脏域（返回 Promise）                                                                                               |
| `loadAll()`                                                                                                                                            | 从 IndexedDB + localStorage 恢复完整数据并初始化哨兵表；同时做**内容指纹去重与物理清理**（`cardFingerprint` 同指纹只留第一份，其余 key 经 diffWrite 物理删除）；files 域经 `scanKeys` 键游标重建 pdfIndex，不把 blob 载入内存 |
| `clearAll()`                                                                                                                                           | 清空全部 store 与 localStorage 键（含 PDF 分片级联清理），重置引擎状态                                                                                                                |
| `syncSentinels()`                                                                                                                                      | 用当前内存数据重算各域哨兵与 key 集（`applyImportedData` 成功 / 清空后调用，避免刷新后首次保存全量重写）                                                                                              |
| `serializeNode` / `serializeCard` / `cardFingerprint` / `normalizeEdgesForStorage`                                                                     | 序列化辅助（全局唯一入口）；`cardFingerprint`（type + 聚焦 DOI + 共引源排序 + 口袋 id 归一化指纹）用于加载去重，`serializeNode` 供 works 域**惰性序列化**（capture 返回节点引用零拷贝，仅哨兵命中变化的 puts 项与首量写才浅拷贝快照）      |
| `saveFile` / `listFiles` / `readFile` / `deleteFile` / `getPdfStatus` / `listAllFileMetas` / `resetPdfIndex` / `restorePdfIndex` / `deleteFilesForDoi` | PDF 大文件 API（1MB 分片、元数据与分片分离、删除级联清理分片；saveFile 由逐片各开事务改为一次 diffWrite 批量提交全部分片 + 元数据；全部文件操作经 `scanKeys` 键范围命中 + 按需 get，非目标文件零扫描）                                  |
| `isSupported` / `isDegraded` / `getStatus` / `onStatusChange`                                                                                          | 存储状态上报（saving/saved/failed/degraded 状态机 + 可挂接回调）                                                                                                                |

**增量引擎（关键项目约定）**：

| 约定          | 说明                                                                                                                                                                                                                                                                                                           |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 后置哨兵        | 哨兵更新必须发生在写入成功之后，写失败时哨兵保持旧值以便下次重试（防止数据永久丢失）                                                                                                                                                                                                                                                                   |
| O(1) 标量哨兵   | works 域逐节点哨兵（采样双源标记 `_crossref-queried`/`_openalex-queried`、`_is-referenced-by-queried-openalex`、`lastUpdated`、平铺关系数组长度 `reference / is-referenced-by.data / hidden-reference / hidden-is-referenced-by`），数组内容变化一律伴随 lastUpdated 刷新；**无** **`detailVer`**（work 节点即完整数据，不再有独立 detail） |
| 分块提交        | 大批次写按 300 条/事务分块串行提交，避免单事务过大                                                                                                                                                                                                                                                                                 |
| works 惰性序列化 | capture 返回节点引用（零拷贝），仅哨兵命中变化的 puts 项与首量全量写才经 `serializeItem`（=serializeNode）浅拷贝快照，避免每次 flush 全量复制大对象数组                                                                                                                                                                                                        |
| 加载去重与物理清理   | `cardFingerprint()`（type + 聚焦 DOI + 共引源排序 + 口袋 id 归一化指纹）在 `loadAll` 中对内容指纹相同的记录只保留第一份，其余 key 经 `diffWrite` 从 IndexedDB 物理删除；`restoreCards` 重编号前先按同一指纹去重，覆盖 IndexedDB 重载与 JSON 导入路径                                                                                                                           |
| 恢复后同步哨兵     | loadAll / applyImportedData 成功后用内存数据重算哨兵表，避免首次保存全量重写                                                                                                                                                                                                                                                         |
| 降级兜底        | IndexedDB 不可用时自动降级为 MemoryBackend（会话内内存，刷新不保留）并上报 degraded                                                                                                                                                                                                                                                   |
| 卸载同步冲刷       | `flushOnUnload`：监听 `beforeunload`/`pagehide`/`visibilitychange(hidden)`，存在脏域时先对 meta/settings 两个 localStorage 域**同步** `flushDomain`（LocalBackend 的 putAll/diffWrite 函数体内同步 setItem，不等 promise 链），再尽力 `runFlush()` 冲刷 IndexedDB 域（强刷场景可能来不及）——防抖定时器在快速刷新/切走页面时来不及触发、导致的高频小数据（口袋、面板开合/选中节点）永久丢失 |

### 5.4 data-sources.js — 多数据源适配模块

**常量**：`REQUEST_TIMEOUT=12000ms`、`CROSSREF_BATCH_LIMIT=50`（CrossRef 列表预取每批 DOI 数，官方未规定每批上限，取 URL 长度安全值）、`OPENALEX_BATCH_LIMIT=100`（OpenAlex 批量每批值数，官方现行文档 filter-entity-lists：单个 filter 最多合并 100 个值，旧版 50 已过时）＋各源 60s 滑动窗口上限（见下）；`fetchOpenalexCitedDois`（被引查全入口，内部以 `fetchOpenalexCitedByPages` 为退避重试载体）内部 `CITED_SELECT` 局部常量（cites 分页 select 顶层字段集：`doi,id,title,authorships,primary_location,biblio,type,publication_date,publication_year,abstract_inverted_index`，随 cites 查询一并返回被引元数据 `md`——**嵌套点号路径 select 会 400**，仅顶层字段）。

**限速器**：`class RateLimiter` 为**互斥排队式**——内部维护 Promise 链，每次 `acquire()` 排队在上一请求时间槽（`lastCall + minIntervalMs`）之后，并发 `acquire`（如 `Promise.all` 批量）严格串行，避免并发绕过限速（否则 CrossRef 会被 429）。**滑动窗口累计上限**：构造器/acquire 第二参 `windowCap` 记录 60s 窗口内已放行请求数，窗口打满时等待最老请求滑出再放行，把单源窗口内请求累计量钉在安全线内（`windowSlots` 时间戳数组按 60s 过期过滤；`windowCap=0` 不限窗口）。`rateLimiters = { crossref, openalex }`；间隔按"设置中有无合法且非禁用的邮箱"动态选择（`isPoliteMailto` + `getCrossrefInterval` / `getOpenalexInterval` / `getCrossrefListInterval`），窗口上限同步切换（`getCrossrefWindowCap`）：CrossRef 单条 public **1000ms**（≈1 req/s，公共池安全线；原 333ms 实测仍触发 429 已降） / polite 120ms，CrossRef 列表 public **2000ms** / polite **500ms**（列表是官方 429 高发点，已降半频），OpenAlex public 1000ms / polite 150ms；窗口上限 CrossRef public 60 / polite 480、OpenAlex public 60 / polite 400（≈60s 内单源请求总量上限）。仅 `isPoliteMailto`（合法且未命中 `BLOCKED_MAILTOS` 禁用名单——页面公开联系邮箱在名单内）才由 `buildApiUrl` 附加 `mailto=` 进入礼貌池（非法/禁用邮箱不附加、可能被源端封锁）。

> **双源固定并行**（v7+，OpenCitations 已整体移除）：CrossRef 固定主元数据源、OpenAlex 元数据补缺 + 被引列表/被引数来源；无源开关、两源皆不可停用。元数据适配器统一输出"字段片段" `{ fields, sourceCitedCount, openalexID }`，由 `mergeSchema` 合并（`sourceCitedCount` 为片段内遗留中间字段，仅参与 mergeSchema 兜底，**不写回节点、非被引数口径**——被引数唯一口径见 §9 第 3 条）。被引列表统一由 OpenAlex cites 提供（主查阶段不拉被引列表，续查被引 / 自动更新 / 数据升级时经 `fetchOpenalexCitedDois` 拉取；**全量（未截断）拉取完成后按实时返回条数回写 `cited-by-count-from-openalex`**——cites 是实时结果、works 的 cited_by_count 是静态快照滞后，故以实时条数为准，见 §9 第 3 条）。

**关键函数/对象：**

| 名称                                                                                                                     | 职责                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ---------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `fetchJson(url, options)`                                                                                              | 带超时（AbortController）的 JSON 请求；HTTP 非 2xx 时抛出挂载 `status` 的错误；**429 限流时读取** **`Retry-After`** **头（秒）挂到** **`err.retryAfter`** 供重试按服务器要求等待。**唯一的请求计数点**：每次实际请求（含重试）先 `logApiRequest` 计入请求数，再按结果成功 `recordSourceResult(key, true)` / 失败 `recordSourceResult(key, false)`；缓存命中与批量预热不发起请求不计                                                                                                                                                                                      |
| `detectApiSource(url)` / `logApiRequest(url)` / `apiRequestCounts` / `getCallerNameFromStack` / `renderSourceStatsBar` | **API 请求日志与计数**（会话内内存，不持久化）：`detectApiSource` 按 URL 域名识别 CrossRef / OpenAlex（未知归 `other`）；`logApiRequest` 打印控制台 `[api] <源> · 发起函数 <fn>() → GET <url>` + `apiRequestCounts` 累加 + 刷新信息栏统计条；`getCallerNameFromStack` 解析调用栈返回发起请求的业务函数名；`renderSourceStatsBar` 每源一行展示"请求数 + ✓成功 + ✗失败"，并经 `sourceQueuePending`（读 task-queue.js `QUEUES` 各类型 Map 求和 + `PUMPING` 泵状态）追加该源**待查 N** 徽章（队列非空/泵运行中时黄色 `src-pending` + 条目 `.busy` 脉冲高亮）；其它如 `<script>` CDN 加载不经此入口                                                                                                                                              |
| `sourceQueuePending(srcKey)` | **该源队列在途状态（纯显示层）**：从统一任务队列（task-queue.js）读取待查篇数（`QUEUES[srcKey]` 各类型 Map size 之和）与 busy（任一类型队列非空或泵运行中）；队列未加载/无该源队列时返回 null（降级不显示待查段，兼容未走队列的直查链路） |
| `recordSourceResult(srcKey, success)`                                                                                  | **仅由 fetchJson 内部调用**，按实际请求结果刷新信息栏统计（会话内，不持久化，刷新清零）。**统计口径：请求数 / ✓成功 / ✗失败 三者均按实际 fetch 请求计**（含重试、404/410、超时、断网）；✓ 每次成功请求 +1、✗ 每次失败请求 +1                                                                                                                                                                                                                                                                                                                                   |
| `isNotFoundError(e)`                                                                                                   | 判断是否为权威"不存在"（404/410）而非瞬时故障                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `cleanDoi(raw)`                                                                                                        | **DOI 归一化统一入口**：去 `https://doi.org/` / `doi:` 前缀、去尾斜杠、转小写                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `doiPathEncode(doi)`                                                                                                   | DOI 作为 URL 路径段编码（保留斜杠，仅编码不安全字符）                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `buildApiUrl(base, mailto, params)` / `buildOpenAlexUrl` / `buildCrossrefUrl`                                          | 拼 API URL：可选 mailto 礼貌池参数（仅 `isPoliteMailto`——合法且未命中 `BLOCKED_MAILTOS` 禁用名单才附加）+ 查询参数（统一编码）                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `invertAbstract(invertedIndex)`                                                                                        | OpenAlex 倒排索引摘要还原为正文                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `datePartsToString(dateParts)` / `normalizeCrossrefWork(message, doi)`                                                 | CrossRef 数据归一化为平铺字段片段：`reference[]` 统一为 `[{DOI, info}]`（info 优先 CrossRef `unstructured` 引用原文，缺失由作者/年份/标题/期刊/卷/期/页码拼装，无效 DOI 置空不建边）；author 映射 `{ORCID(https), author_position(first/last/middle), given, family}`；空 `is-referenced-by`；**无 related 字段**                                                                                                                                                                                                                     |
| `normalizeOpenAlexWork(work, doi)`                                                                                     | OpenAlex 数据归一化为平铺字段片段；**丢弃** **`referenced_works`** **/** **`related_works`**（均只返回 W 号、无引用原文价值，reference 保持 CrossRef 主源）；author 映射 `{ORCID, author_position, given, family}`（`display_name` 拆 given/family 兜底）                                                                                                                                                                                                                                                             |
| `mergeSchema(target, supplement)`                                                                                      | **平铺字段合并**（替代旧 `mergeMetadata`）：以 target（CrossRef 主源）为基础，supplement（OpenAlex）按"缺失才补、主源优先不覆盖"补全——一级简单字段白名单补缺；`author` 数组级空则整体替换、非空按索引逐子字段（ORCID/author\_position/given/family）补缺；`reference` 无有效条目时才用 supplement；`is-referenced-by` 无 data 时整体采用 supplement（含其 queried flag）；DOI 恒以主源为准                                                                                                                                                                                     |
| `DataSourceAdapters`                                                                                                   | 双源适配器统一接口 `{ key, name, supportsMetadata, supportsCitationList, fetchWork, fetchCitations }`：crossref（元数据主源）/ openalex（元数据补缺 + 被引列表源）                                                                                                                                                                                                                                                                                                         |
| `openalexBatchCache` / `openalexWorkInFlight` / `OPENALEX_BATCH_LIMIT(=100)`                                            | **OpenAlex 会话内缓存去重**：批量预热结果缓存（不持久化，刷新清零）；单 DOI `fetchWork` 命中缓存零请求、未命中时经 `openalexWorkInFlight` 合并元数据/被引两链路的并发请求为同一次                                                                                                                                                                                                                                                                                                                                                       |
| `resolveOpenalexWorkId(doi)`                                                                                           | DOI → OpenAlex Work ID 解析（cites filter 只接受 W 号）：优先序「会话缓存 → **节点已有 openalexID**（格式校验通过零请求）→ works/{doi} 解析」；成功进 `openalexWorkIdCache`；失败进 `openalexWorkIdMissing` 黑名单（本轮不再重试）                                                                                                                                                                                                                                                                                               |
| `prewarmOpenalex(dois)`                                                                                                | **OpenAlex 批量预热**（续查引用用）：未缓存 DOI 按 ≤100 个分批用 `filter=doi:<d1>\|<d2>\|…` 批量查询，结果写入 `openalexBatchCache`（后续单 DOI `fetchWork` 命中缓存零请求）；单批失败不阻塞，回退单 DOI 查询                                                                                                                                                                                                                                                                                                                      |
| `prefetchCrossrefBatch(dois)`                                                                                          | **CrossRef 列表批量预取**（续查/自动更新完善新增节点前调用）：按 ≤50 个/批用 `filter=doi:<d1>,doi:<d2>,…`（pair-list 语法，**每段必须带** **`doi:`** **前缀**，否则 400 `pair-list-form-invalid`）批量查询，结果经 `normalizeCrossrefWork` 归一化写入会话级缓存 `crossrefBatchCache`（doi → work，刷新清零），后续单查 `fetchWork` 命中缓存零请求；失败仅打印日志、降级单查不丢数据                                                                                                                                                                                         |
| `fetchOpenalexCitedDois(doi, opts)`                                                                                    | **OpenAlex 被引列表整轮分页拉取**（公共函数，「续查被引」步骤 1、自动更新 groupA/groupB 与数据升级 Phase 3.5 共用）：先 `resolveOpenalexWorkId` 解析 W 号，再 `filter=cites:…&select=CITED_SELECT` 按 cursor 分页（每页 100）。**opts 控制**（2026-09-08 重构）：`sort`——`'cited_by_count:desc'` 被引数降序（默认，新查询顺序以此为准，旧数据不动）/ 自动更新传 `'publication_date:desc'` 出版日期降序"新的在前"；`limit`——0/缺省=全量（游标至 `next_cursor` 耗尽，不设篇数上限），>0=首批封顶条数（per-page 按剩余量、拉满即停）；`stopWhenOlderThan`=`'YYYY-MM-DD'`——查新截断（出版日期降序下滚动翻页，一旦遇到早于该日期的条目即停，当天及更新的被引已全部收入；该模式 limit 仅为初始窗口，前 limit 条全在当天或之后时继续翻页）。返回数组挂 `truncated` 属性：**false=拉取完整**（调用方据此把 `cited-by-count-from-openalex` 回写为实时条数）、**true=有意截断**（限量/查新窗口，条数小于真实被引数、不得回写）。分页逻辑抽为内部函数 `fetchOpenalexCitedByPages`（任一分页失败 throw），主函数整个包入 `fetchWithRetry(...,3)` 指数退避重试（429 按 Retry-After，404/410 不重试），**绝不返回半截结果**，失败整体返回 null。返回 `{DOI, openalexID, md}` 列表：有 DOI 条目同时携带 cites 响应元数据 `md`（=normalizeOpenAlexWork 字段，供节点补空填充，**不进入 is-referenced-by.data**），仅 W 号条目 `md:null` |
| `buildSourceOrder()`                                                                                                   | 构建元数据查询顺序：固定 `['crossref', 'openalex']`（无源开关概念，始终两者参与）                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `querySourceWork(doi, skipOpts)`                                                                                        | **统一元数据查询入口**：并发查询 CrossRef + OpenAlex 元数据并按序 `mergeSchema` 合并，返回 `{found, work, sourceOk}`（`sourceOk` 记录各源成功集）；`skipOpts` 为 `{skipSrc: Set<srcKey>}`（**兼容旧布尔 `skipOpenalex`**）——在该层过滤掉已跳过源，全跳过时返回 `{found:true, work:null, sourceOk:{}, skippedAll:true}`（不漏报 not-found）；404/410 视为权威"不存在"。执行层过滤统一收敛于此（配合 query.js `queryAndMergeNode` 的 `autoSkipQueried` 按 `isNodeSourceQueried` 收集 skipSrc）                                                                                                                                                                                                                                                                         |
| `fetchWithRetry(fn, maxRetries=3, onFail)`                                                                             | **指数退避重试**：404/410 不重试直接失败；**429 优先按服务器** **`Retry-After`** **头等待**（缺失时退化为指数退避）；**网络级错误**（无 HTTP status：ERR_HTTP2_PROTOCOL_ERROR / 连接重置 / 断网等连接/域名级故障，群体性且可持续 10~30s）**放宽档**：`2^n×1.5s`（1.5/3/6/12s）退避且最多 4 次重试，覆盖连接故障恢复窗口（防止批量节点在恢复前耗尽重试而标记"未查询"被中央图滤出）；HTTP 状态级维持 `2^n` 秒（1/2/4s）+0\~300ms 抖动、最多 3 次；每次失败回调 `onFail`                                                                                                                          |

> 历史上曾存在主查阶段被引查询 `queryCitationInfo`（仅 OpenCitations），已随 v7 移除——主查阶段不拉被引列表，OpenAlex cites 由「续查被引」/自动更新一次全量补齐（工作流约定，避免混源污染语义）。

### 5.4.1 task-queue.js — 统一任务队列模块（新增）

**模块定位**：把「按源查询」收敛为两级调度——**入队层**（`enqueueTask` / `enqueueWork` / `enqueueCites` / `enqueueCitedCount` / `enqueueBatchBySource`）任意时刻可提交查询请求（主查/续查引用/续查被引/补查/自动更新/数据升级均可），登记进「源 × 类型」全局待查列表；**泵层**（`schedulePump` / `pumpWorkBatch` / `pumpCitesSerial` / `pumpCitedCountBatch`）每「源 × 类型」独立 single-flight，从统一队列取批执行。数据源适配与限速仍在 data-sources.js，队列只做调度，**请求并发与限速解耦**（调度并发、请求经同一 RateLimiter 串行）。

**数据结构**：`QUEUES = { crossref:{work:Map}, openalex:{work:Map, cites:Map, 'cited-count':Map} }`（key=cleanDoi）；`PUMPING` 按「源 × 类型」布尔单飞；`MAX_RETRIES=2`。任务类型：`work`（元数据）、`cites`（OpenAlex 被引全量游标，队列只拉取 resolve `{ok, fresh}`，合并由调用方 `mergeCitedDoisIntoNode` 完成）、`cited-count`（被引数批量回补）。

**幂等入队与统一过滤**：同 (源, 类型, DOI) 只入队一次、等待者共享同一结果 Promise（callbacks 合并）；`isTaskDone(srcKey, type, doi)` 命中（work→该源已查 / cites→被引列表已同步 / cited-count→权威被引数字段已存在）即零请求 `{ok, skipped}`——**过滤统一在入队与取批两层收敛，不重复不漏**（需求 2 的执行层再过滤由 data-sources.js `querySourceWork` 的 `skipSrc` 承担）。

**泵内错误分级处理（各源一致）**：
- **notFound（404/410）**：置该源已查标记（work 型）或 resolve `{ok:false, notFound:true}`（cites 型）——权威"不存在"防反复重查（400 不置，防参数问题误判）。
- **权威 200 但 fields 空**：视为确认查无，同样置已查标记。
- **瞬时故障（429/超时/网络级）**：entry.retries < 2 放回队尾（批内下一轮取批再试），≥2 次 softFail resolve 失败交调用方兜底处理。429 退避统一在 data-sources.js `fetchWithRetry`（尊重 Retry-After、指数退避 ≤3 次）。
- **批大小**：CrossRef work ≤`CROSSREF_BATCH_LIMIT`(50)、OpenAlex work/cited-count ≤`OPENALEX_BATCH_LIMIT`(100)；cites 逐篇串行（长游标不分批并发）。

**单源写回**：`mergeWorkIntoNode`（crossref 覆盖平铺字段、`is-referenced-by`/DOI 主键不动、reference 剔除 hidden-reference；openalex 补缺 + `openalexID` 权威覆写——**`cited-by-count-from-openalex` 不列为权威键**（2026-09-08：works 的 `cited_by_count` 是静态快照滞后于 cites 实时回写，不应覆盖已有值，仅补缺；cites 查询有独立回写路径 `if (!fresh.truncated) node['cited-by-count-from-openalex'] = fresh.length`））；`mergeCitedDoisIntoNode`（被引两源并集合并共享基元，续查被引步骤 1 与自动更新共用）。写回后 `updateRefsAndCountCited` + `notifyDataChanged` 触发落盘；批尾 `scheduleStatsRefresh`（150ms 防抖）刷新信息栏「待查 N」/busy。

**接入点**：`requeryUnqueried`（默认走 `enqueueBatchBySource`，`opts.viaQueue===false` 回退原链路）、`continueQueryReferences`/`continueQueryCitedBy` 的逐批补查、main.js 数据升级 Phase 0（`enqueueCitedCount` 批量）。主查询 `queryAndMergeNode` 仍走直查（泵与直查共享同一限速器与适配器，行为等价）。

### 5.5 query.js — 查询逻辑模块

| 函数                                                              | 职责                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `createEmptyNode(doi)`                                          | 新建未查询空节点：**v5 平铺 schema 结构**（主键 = `DOI`，元数据字段空值 + `reference`/`is-referenced-by` + `_hidden`/隐藏数组 + 双源标记 `_*`；**无** **`key`/`doi`/`related`** **别名**），见 §6.1                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `isNodeQueried(node)`                                           | 判断节点是否"已查询"：`_crossref-queried && _openalex-queried` 两者全 true（双源，无源开关概念，任一源失败该节点视为未查询；`_opencitation-queried` 已随 OpenCitations 移除，兼容加载时清理）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `nullifyInvalidDoiInReferences(invalidDoi)`                     | **无效 DOI 置空**：① 扫描全部节点把 `reference[]` 中该 DOI 置空（保留条目结构）、并对 `is-referenced-by.data` 中匹配该 DOI 的条目统一剔除（按 `entryDoi`/`cleanDoi` 比对对象条目）；**隐藏数组一并同步清理**——`hidden-reference` 中该 DOI 置空、`hidden-is-referenced-by` 中该 DOI 剔除（避免"指向已删除空节点的幽灵条目"在下次 reconcile 时被移回主列表复活、防复活判定随之失效）；② 清理距离表；③ 仅在该 DOI 未查询成功（空节点）时删除节点并剥离边；④ 同步探索历史图、`rebuildEdges` + 刷新卡片 + 落盘（清理条目后刷新节点 `lastUpdated` 确保落盘）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `queryDoi(doi, opts)`                                           | **单篇查询核心**：cleanDoi → 空值/格式校验（非法置空）→ in-flight 去重 → `_queryDoi`。opts：`skipOpenalex`（被引篇跳过 OpenAlex works）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `_queryDoi(doi, opts)`                                          | 主查询实际逻辑：调 `queryAndMergeNode` 双源并行合并写节点 → `updateRefsAndCountCited` 更新关系；404/410 置空删节点、网络故障不置空                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `queryAndMergeNode(node, doi, opts)`                            | **双源并行查询并合并写回节点**（不建边/不提示）：`querySourceWork` 并发查询 CrossRef + OpenAlex 元数据（`Promise.all`）并按序 `mergeSchema` 合并写节点；写入元数据字段、置双源查询标记（`autoSkipQueried` 按 `isNodeSourceQueried` 收集 skipSrc 给执行层过滤）。**主查不拉被引列表**（OpenAlex cites 由续查/自动更新全量补齐）。**隐藏数组防复活**：主查重查（输入已存在 DOI）时引用列表覆盖剔除 `hidden-reference` 已含 DOI 的条目、被引合并排除 `hidden-is-referenced-by` 已含 DOI 的条目（与续查被引/自动更新的 deletedSet 语义统一，隐藏条目不复活）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `updateRefsAndCountCited(node)`                                 | **更新关系（v5 平铺结构）**：出向 = `node.reference[]` 有效 DOI → distanceMap.ref + 边 node→ref（缺失建空节点）；入向 = `node['is-referenced-by'].data[]`（对象数组按 `entryDoi` 提取 DOI）有效 → distanceMap.citedby + 边 citing→node；**不再单独写入被引计数字段**（被引数取值见 graph.js `getNodeSizeValue`，OpenAlex 权威字段）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `batchQueryDoi(dois, startIndex, totalCount, onProgress, opts)` | 批量并发查询（Promise.all）并回调进度；默认 `skipOpenalex:false`（批量补查只补数据不扩散相关文献）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `getUnqueriedReferences(doi)` / `getUnqueriedCitedBy(doi)`      | 取未查询的参考文献 / 被引 DOI 列表（未查询 = 无节点或其双源查询标记未全 true，见 `isNodeQueried`；被引篇补查仅 CrossRef 成功即算其源已查）；无效（已置空）DOI 不外发查询                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `refreshCardsForDoi(doi)`                                       | 刷新所有以该 DOI 为焦点/选中的卡片（解决多卡片不同步问题）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `continueQueryReferences(cardId, which)`                        | **续查参考文献**（which='focus'/'selected'）：互斥防重入（`runningContinueQueries`）→ `prewarmOpenalex` 批量预热 + `prefetchCrossrefBatch` 列表预取（命中缓存零单查，降低 CrossRef 压力）→ 统一任务队列 `enqueueBatchBySource(['crossref','openalex'], ...)` 双源入队（队列不可用时回退 `batchQueryDoi` 20/批直查）→ `refreshCardsForDoi`；进度经 `markPageQueryDone` 逐篇推进                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `continueQueryCitedBy(cardId, which)`                           | **续查被引**：① `_is-referenced-by-queried-openalex=false` 时 `fetchOpenalexCitedDois` 拉取 OpenAlex cites 列表（条目携带元数据 `md`，供建节点补空填充、**不进入 data**），与本地 `is-referenced-by.data`（历史 OpenAlex cites 合并结果）**并集去重合并**（`fresh` 优先、`oldData` 后沉；不互为兜底/替换——同 DOI 条目用 OpenAlex W 号补写本地空 openalexID、手动删除的 `hidden-is-referenced-by` 不复活——隐藏条目 openalexID 并入 pairs 经 `syncCitedOpenalexIds` 全表联动刷新），`data` 写为 `{DOI, openalexID}` 对象数组（含仅 W 号 `{DOI:'', openalexID:'W…'}`），`syncCitedOpenalexIds` 联动回填全部节点被引条目，缺失被引建空节点（`md` 补空填充）+ 置 `_openalex-queried=true`（拉取失败本轮中止不置空）；② 再按"未查询过滤 + limit + 分批"补查（**仅 CrossRef，`skipOpenalex:true`**，经 `enqueueBatchBySource(['crossref'], ...)` 或回退 `batchQueryDoi` 50/批），末尾 `requeryUnqueried` 对仍未查询的节点补一轮重试                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `autoUpdatedHistory`                                            | 自动更新历史全局变量 `[{date, literature:[{DOI, openalexID}]}, ...]`（条目为对象数组，含仅 W 号 `{DOI:'', openalexID:'W…'}`；上限 `max(100, 100×距上次更新天数+100)` 整组保留不截断；persistence.js **meta 域**落盘，供「24h 更新」弹层时间倒序展示）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `startAutoUpdateScheduler()`                                    | **自动更新调度器**：重载 1min 后首次 `runAutoUpdateCheck()`，随后 `setInterval` 每 1h 检查一次（是否真正执行由 `runAutoUpdateCheck` 的开关 + ≥23h 窗口 + 1h 防抖判断）；main.js DOMContentLoaded 无条件启动（开关属性在 runAutoUpdateCheck 内部判定）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `runAutoUpdateCheck(force)`                                     | **自动更新一轮检查**（`autoUpdateRunning` 防重入）：`force=false` 需 `settings.autoUpdateEnabled` 开启、距上次成功更新 **≥23h**（不设 24h 上限，失败不推进计时、后续每小时调度点自然重试）、且距上次尝试（`lastAutoUpdateAttemptAt`）**≥1h** 才执行；`force=true`（设置面板「立即更新」测试按钮）无条件执行一轮。流程：① **直查 cites（2026-09-08 重构，删除 works 计数预检）**：聚焦历史中双源均已查询（`isNodeQueried`）的文献**全部直接拉 cites**（OpenAlex works 的 `cited_by_count` 是静态快照、与实时 cites 存在固有偏差——不再拉 `fetchOpenalexCitedCountBatch` 做计数对比、也不再有"无变化跳过"分支），统一传查新窗口参数 `{sort:'publication_date:desc', limit:50, stopWhenOlderThan:当天UTC}`——出版日期降序滚动翻页，遇到早于当天日期的条目即停（当天及更新的被引已全部收入，平均 1 页请求；返回挂 `truncated=true`，此时**不回写**被引数）；② 按 `_is-referenced-by-queried-openalex` 分两组——groupA（false）`fetchOpenalexCitedDois` 后 `mergeOpenalexCited` 两源并集合并**立即写 data**（仅合并写回 + 建空节点回填 W 号/`md` 补空填充，**不批量补查、不计入 autoUpdatedHistory**，仅 `groupAMerged` 计数提示）；groupB（true）拉 cites 用 `compareOpenalexCited` \*\*双键比对（DOI + openalexID）\*\*只收集新增，cites 响应携带的元数据 `md` 随比对阶段收集（`newOpenalexMap`/`groupBNewMd`，**不再发额外 OpenAlex works 请求**），`!fresh.truncated`（全量）时以实时 cites 条数回写 `cited-by-count-from-openalex`、截断不回写；③+④ 有新增时 groupB 聚焦文献把新增条目（有 DOI + 仅 W 号）写回 `is-referenced-by.data` 并 `updateRefsAndCountCited`，新增被引建空节点回填 openalexID + `md` 补空填充 + 置 `_openalex-queried=true`，`syncCitedOpenalexIds` 联动同步；⑤ 新增节点先 `prefetchCrossrefBatch` 列表预取，再按每批 20 串行 `batchQueryDoi(..., {skipOpenalex:true})` 以 CrossRef 为主完善元数据（**不再对新增节点发起 OpenAlex works/cites 请求**）；⑥ 新增条目（含仅 W 号）计入 `autoUpdatedHistory`（`{DOI, openalexID}` 对象数组）、刷新节点数/相关卡片；⑦ **至少一篇聚焦文献成功拉取才推进** **`settings.lastUpdatedTime = now`** **并落盘**（整轮失败不推进，1h 后窗口内自动重试；增量判定与时间推进解耦）；无新增时同样刷新 UI（`updateNodeCount` + `refreshCardsForDoi`）防"2a 补充后左面板/中央图不更新"。整轮注册信息栏独立任务 `autoUpdate`（检查→批量→完善三阶段进度） |
| `compareOpenalexCited(node, fresh)`                             | **OpenAlex 最新被引 vs 本地双键比对（自动更新 groupB 用，Set 哈希最快 O(n)）**：本地被引（`is-referenced-by.data`）+ 手动删除（`hidden-is-referenced-by`，不复活）构建 **DOI Set + openalexID Set**；有 DOI 条目按规范化 DOI 判新旧，仅 W 号条目（无 DOI）按 openalexID 判新旧——本地/隐藏出现过、或以"有 DOI 条目"形态存在同作品的 W 号**不算新增**（防误判，重查到的同一 W 号永不进新增集合）；返回 `{dois: [DOI], oaOnly: [{DOI:'', openalexID}]}` 仅收集本轮新增                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `mergeOpenalexCited(node, fresh)`                               | **两源被引合并（自动更新 groupA 用，复用「续查被引」步骤 1 合并语义）**：OpenAlex 最新列表与本地被引列表并集去重（`fresh` 优先，同 DOI 用 OpenAlex W 号补写本地空 openalexID；旧库残留纯 DOI 字符串条目收敛为对象；不互为兜底/替换、手动删除不复活，隐藏条目 openalexID 并入 pairs 经 `syncCitedOpenalexIds` 全表联动刷新），`data` 写为 `{DOI, openalexID}` 对象数组（含仅 W 号 `{DOI:'', openalexID:'W…'}`，仅条目级不建节点），`syncCitedOpenalexIds` 联动回填、缺失被引建空节点（`md` 补空填充 + `_openalex-queried=true`），`updateRefsAndCountCited` 同步距离表/入向边/被引数；**全量未截断（!fresh.truncated）时以实时 cites 条数回写 `cited-by-count-from-openalex`**（works 快照滞后，见 §9 第 3 条）；返回 `{dois, oaOnly}` 本轮新增（自动更新中仅 `groupAMerged` 计数提示，不补查、不进 autoUpdatedHistory）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `requeryUnqueried(dois, opts)`                                  | **未查询节点补一轮重试（续查引用/被引补查末尾共用）**：过滤仍非 `isNodeQueried` 的节点（网络抖动 429/超时留下"半查询"态、被 graph.js `ruleFilter` 的 `isNodeQueried` 门控排除在中央图外——现象即"续查完成后图没有更新"），仅对失败节点 `batchQueryDoi` 补一轮；已查询成功节点零请求跳过，避免放大请求量                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `syncCitedOpenalexIds(pairs)`                                   | **被引条目 openalexID 联动同步**：`pairs` = `Map(doi→openalexID)`，一次全表扫描把各节点 `is-referenced-by.data` **主列表与** **`hidden-is-referenced-by`** **隐藏列表**中匹配该 DOI 的条目 openalexID 改写为对应值（主列表条目与节点自身字段保持一致，避免被引列表 W 号缺失/过期；隐藏条目同样刷新为最新 W 号但条目不复活）；仅改写发生变化的条目并刷新节点 `lastUpdated`，供持久化哨兵捕获落盘；`entryDoi` 提取条目兼容旧库残留纯字符串（有 DOI 条目一并升级为 `{DOI, openalexID}` 对象）。合并路径（`mergeOpenalexCited` / 续查被引步骤 1）中**命中的隐藏条目（被删除不复活）由调用方并入** **`pairs`** **统一处理**，覆盖本节点及其它节点隐藏数组中的同 DOI 条目                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

**信息栏右侧页面查询进度（自包含状态机，与全局任务表/自动更新彻底解耦）：**

| 名称 | 职责 |
| --- | --- |
| `pageQueryProgress` | 全局 Map（键=卡片组 id），每方向 `{ planned:Set, done:Set, active:boolean }`——计划/完成数由 `Set.size` 派生（无独立计数器，杜绝双轨漂移）；「方向是否仍在查询」由 `active` 标志表达（open→finally 收尾 close），不再读取 `infoBar._tasks`（历史三次打补丁后从根上解耦）；跨页切换保留该页本轮记账 |
| `openPageQueryRound(groupId, direction, dois)` | 开启该页该方向（refs/cited）新一轮：以本轮要查的文献**重置** planned/done（替换不累加）、置 `active=true` 并立即渲染 0/N；补查重试不重新登记（仍属本轮） |
| `markPageQueryDone(groupId, direction, doi)` | 单篇进入完成集：仅当 `isNodeQueried`（双源完成；被引篇 skipOpenalex 时 CrossRef 成功即算）成立、且在本轮 planned 内才计入（失败篇停在低位，补查成功后补计；done 集合按 DOI 去重防重计） |
| `closePageQueryRound(groupId, direction)` | 该方向本轮收尾（置 `active=false`）并重渲染——另一方向仍 active 则继续展示合并进度，两方向都结束才隐藏 |
| `renderPageQueryBar(groupId)` / `syncPageQueryProgressToGroup(groupId)` | 仅当前页渲染。**双档**：分页模式（`settings.pagedProgress` 默认 true）按源分条——CrossRef/OpenAlex 各一行「源名 N/M + 迷你条」，分母=active 方向 planned size 之和（与合并档口径一致），分子渲染时直接数该源 `_{src}-queried` 标记（不维护双轨计数器；被引方向 `skipOpenalex` 时被引篇 `_openalex-queried` 已由 cites 全量置 true，OpenAlex 行自然显示完成）；合并模式显示单条 cur/total + marked-done 记账。`setGroup` 切图时调用 sync 跟随当前页恢复/隐藏 |

### 5.6 graph.js — 图渲染与筛选模块

**节点删除 / 恢复（v5 隐藏机制）：**

> v5 起删除节点不再从其它节点 `reference` / `is-referenced-by.data` 剥离数据，而是**节点级隐藏标记** + **隐藏关系数组对移**：`hideNode` 置 `node._hidden=true` 后由 `reconcileHiddenRelations()` 把其它可见节点关系数组中"指向该隐藏节点"的完整条目（`reference` / `is-referenced-by.data`）无损移入对应的 `hidden-reference` / `hidden-is-referenced-by`，恢复时（`_hidden=false`）自动移回，无需额外还原逻辑。

| 函数                                                                                        | 职责                                                                                                                                                                                                                          |
| ----------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `closeNodeContextMenu()` / `showNodeContextMenu(event, doi, mode)`                        | 节点右键菜单，按 mode 区分：**`'main'`**（默认，主图）按钮「隐藏该文献」→ `hideNode`（隐藏可恢复）；**`'explore'`**（聚焦历史图）按钮「删除该记录」→ `deleteExploreHistoryRecord`（仅删历史记录）。菜单关闭监听全部采用**捕获阶段**（mousedown/wheel/dblclick/scroll），保证空白区点击/拖动缩放时也能关闭                |
| `deleteExploreHistoryRecord(doi)`                                                         | **删除探索历史记录**（聚焦历史图右键）：仅从 `exploreHistory.nodes` 移除该记录，并清理其余节点 `links`（导航边真源）中指向它的项、`exploreDistanceMap` 对该 DOI 的引用，`rebuildExploreHistoryEdges` 重建连线后重绘历史图并刷新计数；不影响文献库节点（不设 `_hidden`、不动卡片组、不删 PDF），重新聚焦时会再次加入历史            |
| `deselectNodeIfSelected(doi)`                                                             | 删除前若某卡片以该节点为选中文献，先模拟去选中（复原透明度/描边）                                                                                                                                                                                           |
| `hideNode(doi)`                                                                           | **软删除（隐藏）**：置 `node._hidden=true` + 刷新 lastUpdated → `reconcileHiddenRelations()` 动态对移关系条目 → `rebuildEdges`（跳过隐藏节点）→ 同步探索历史图隐藏标记；联动 `deleteFilesForDoi` 回收其 PDF 附件；若该节点是某卡片组聚焦文献，`deleteGroupsWhoseFocusIs` 一并删除对应卡片组并收敛组索引 |
| `restoreNode(doi)`                                                                        | **恢复**：`node._hidden=false` → `reconcileHiddenRelations()` 把 hidden-\* 中的条目无损移回主数组（去重）→ 以各节点现状 `openalexID` 为基准 `syncCitedOpenalexIds` 全表联动（统一主/隐藏列表同 DOI 条目 W 号，消除恢复条目携带的过期 W 号）→ 重建边、同步探索历史图、刷新卡片                         |
| `nodeHiddenListsContain(node, doi)` / `reconcileEntryArray(node, mainField, hiddenField)` | 判断某隐藏数组是否含指定 DOI（供删除列表/恢复判断）；单条目的"主数组 ↔ 隐藏数组"对移（`reference` ↔ `hidden-reference` 为 `{DOI, info}` 对象，`is-referenced-by.data` ↔ `hidden-is-referenced-by` 为 `{DOI, openalexID}` 对象；保序、去重、无损；`entryDoi`/`doiOf` 兼容旧库残留纯字符串条目）  |
| `reconcileHiddenRelations()`                                                              | 扫描全部节点动态对齐主关系数组与 hidden-\* 数组（历史删除/恢复、切图渲染均调用，幂等）；对移后同步 distanceMap 与被引次数（隐藏条目不计入）。`referenceDois`/`citedByDois` 供取主数组有效 DOI                                                                                                |
| `deleteGroupsWhoseFocusIs(doi)`                                                           | 删除节点时联动：移除聚焦文献为该节点的全部卡片组（返回是否删除了组），并重新渲染                                                                                                                                                                                    |
| `rebuildEdges()` / `rebuildExploreHistoryEdges()`                                         | 依据当前 nodes + distanceMap 重建主图/探索历史图连线（跳过隐藏节点）                                                                                                                                                                               |
| `collectDeletedDetailCards(doi)`                                                          | 收集"焦点/选中文献的隐藏列表（`nodeHiddenListsContain`）含该 DOI"的卡片 id（恢复时详情重绘用）                                                                                                                                                            |
| `refreshAllCardsAfterMutation(doi, preDetailCardIds, hadInExplore)`                       | 删除/恢复后**只刷新受影响卡片**，避免无关卡片重复 BFS 与整卡重建                                                                                                                                                                                       |
| `getNodeYear(node)`                                                                       | 从 `node.publication_date`（'YYYY\[-MM\[-DD]]'）取年份；`referenceDois`/`citedByDois` 分别取 reference\[] / is-referenced-by.data\[] 的有效 DOI                                                                                          |
| `getNodeDateValue(node)`                                                                  | 提取完整日期排序值（`publication_date` → `y*10000+m*100+d`；缺月补 1、缺日补 1，即无月份日期的文献视为当年 01-01；无有效年份返回 null）。供时间排列同一年内「1 月在左、12 月在右 / 列内上方晚、下方早」排序比较                                                                                      |
| `getNodeSizeValue(node, withinLibCount)`                                                  | 节点大小取值：**仅 OpenAlex 权威被引数** `cited-by-count-from-openalex`（缺失返回 0，**完全无兜底**——不回退数组长度/图内计数；`withinLibCount` 参数弃用仅保留签名），见 §9 第 3/40 条                                                                                      |

**深色模式桥接（SVG presentation attr 不接受 CSS var）：**

> `nodeEdgeColor()` 运行期读 `documentElement` 计算样式的 `--node-edge`（media 覆盖后取最终值），节点 circle 的创建 / 聚焦刷新 / hover 恢复共 4 处 `stroke` 均改由它提供（浅 `#fff` / 深 `rgba(255,255,255,.28)` 柔化）；节点标签加 `class="node-label"`、年份轴文字加 `class="year-axis-label"`，fill / 描边交由 styles.css 规则控制（`var(--ink)` / `var(--ink-2)` + `paint-order:stroke` + `stroke:var(--halo)`），并**删除原 attr fill**（attr 优先级高于 CSS，不删则变量不生效）——深浅模式下文字与描边自动换色。

**筛选与时间条：**

| 函数                                            | 职责                                                                                                                                                                                                                                                                                                                                |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `normalizeYearRange(tb)`                      | 时间范围规范化：将 userSet\* 双向钳制到 \[minStartYear, maxEndYear] 并保证 lo<=hi（滑块显示与过滤共用，避免不一致）                                                                                                                                                                                                                                                 |
| `updateTimeRange(cardId)`                     | 依据规则筛选后数据更新时间条：收集节点实际年份（去重升序）缓存 `card.timeBarYears`，`minStartYear/maxEndYear` 更新为数据年份首末（**文献时间范围，随查询自动扩展**）；规范化后把 startYear/endYear 吸附到最近存在年份保证滑块与 dateFilter 一致，最后调 `syncTimeRangeSliders`。**userSet\* 只由滑块拖动写入（main.js），此处绝不覆盖**——未自定义（默认 1800/2100）时经 [normalizeYearRange](#) 动态钳制到最新数据范围实现查询后自动扩展，自定义后保持用户选择（区分文献时间范围与用户设定范围） |
| `getTimeYearOptions(cardId)`                  | 返回滑块可用年份数组（去重升序，即 `card.timeBarYears`）；未计算（无年份数据）时回退 1800..2100 连续全集。**滑块域 = 该数组下标**，不存在的年份不占轨道空间                                                                                                                                                                                                                                 |
| `nearestYearIndex(years, year)`               | 有序年份数组中二分查找离给定年份最近的下标（相等优先，距离相等取较小值；空数组返回 -1），用于把状态年份吸附到滑块下标                                                                                                                                                                                                                                                                      |
| `syncTimeRangeSliders(cardId)`                | 把卡片时间条位置同步到滑块控件：`min/max` 设为存在年份数组下标域 `0..len-1`，`value` 为吸附后的下标，标签显示下标对应的真实年份                                                                                                                                                                                                                                                    |
| `ruleFilter(cardId)`                          | **规则筛选（双向引用图）**：以聚焦文献为中心做 BFS 距离计算，仅保留 `focusDistance <= 1` 的节点（聚焦文献本身及直接引用/被引邻居），边保留两端节点均在集合中的；结果存 `ruleFilteredLiteratureData`                                                                                                                                                                                                  |
| `cocitationRuleFilter(cardId)`                | **共引卡片筛选**：以口袋源文献为多源中心，按"距离和 ≤2 严格 / ≤3 宽松"（mode 存于 `card.cocitationMode`）过滤节点/边；函数开头对绑定口袋做懒同步（`card.sources = [...pocket.nodes]`）                                                                                                                                                                                                |
| `dateFilter(cardId)`                          | **日期筛选**：按规范化年份区间过滤，结果存 `dateFilteredLiteratureData`                                                                                                                                                                                                                                                                              |
| `calculateDistanceMapBFS(doi, map, maxDepth)` | BFS 计算最短距离（深拷贝 + 队列），供 ruleFilter 使用                                                                                                                                                                                                                                                                                              |
| `deriveIndexes()`                             | 从 `literatureData.nodes` 的 \*\*`reference[]` / `is-referenced-by.data`（唯一真源）\*\*重建 `distanceMap`、`edges` 与 `edgeSet`，并双向派生互补的 ref/citedby 反向引用链；探索历史图由持久化的导航边反向生成 `exploreDistanceMap`（加载/导入后调用；distanceMap/edges 不落盘）                                                                                                            |

**时间排列（按年份分列布局）：**

| 函数                                                           | 职责                                                                                                                                                                                                                             |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `toggleTimeArrange(cardId)` / `centerTimeArrange(cardId)`    | 开启/关闭本次序、居中复位（内部用列槽中心）；**取消时间排列后主图自动居中，圆心取图几何中心 `{w/2, h/2}`（与首屏 `_centerOnce` 一致），不取选中节点的列坐标**——取消瞬间节点仍停在列坐标，按它居中会导致松弛后整团质心偏侧                                                                                                                                                                                                         |
| `buildYearColumns(nodes, lo, hi, width)`                     | 统计筛选范围内实际出现的年份（升序），按当年节点数分配列槽：`slotCount = max(1, ceil(节点数/5))`（≤5 占 1 列，6–10 占 2 列…），生成各亚列 x（`subXs`），列标签 x 取多列跨度中心，返回 `Map<year, {year, x, slotCount, subXs}>`                                                               |
| `getTimeArrangeCenterX(card)`                                | 计算整排年份布局的列槽中心 x（累加所有年份 slotCount，取总跨度中点），供居中/复位用                                                                                                                                                                               |
| `updateYearAxisPosition(svg, nodes, sizeScale)`              | tick 时刷新年份轴标签位置                                                                                                                                                                                                                |
| `__yearX` / `__yearY` 节点字段                                   | 时间排列下的固定列坐标：`__yearX` 为该节点所在亚列 x（同一年先按节点 `dateKey` 升序排序后每 5 个划入一个亚列，1 月在前/最左、12 月在后/最右），`__yearY` 为列内日期槽位 y（组内最早在最下方、最晚在最上方，间距 `TIME_ARRANGE_ROW_GAP`）；tick 在 `getFixX` 守卫内同时归位 x 与 y（拖拽中 `fx/fy` 不干预）。无法归列（无年份/超区间）节点两者为 null |
| `computeVisibleLinks(card, links, selDoi)`                   | 统一计算最终渲染/施力的连线集合：非时间排列走 `hideFocusLinks` 过滤（共引图不受影响）；时间排列**忽略该设置**，无双击选中返回空数组，有选中仅保留一端连着选中节点 DOI 的边                                                                                                                            |
| `refreshArrangeLinks(card, svg, simulation, cardId, selDoi)` | 时间排列下轻量刷新连线层（重建 links → `computeVisibleLinks` 过滤 → 更新连线 DOM 与力数据，并 `alpha(max(alpha,0.2)).restart()` 轻量激活模拟器为新连线赋坐标），供双击/按钮选中或取消后调用，避免整图重绘                                                                                     |

| `recenterMainGraph(cardId)`                                  | 主图重新居中：时间排列直接返回（由 updateGraph 内部 `centerTimeArrange` 自动双向居中，避免双动画叠加）；非时间排列以图几何中心 `(w/2, h/2)` 调 `resetToCenter` 复位，保持当前缩放。供旋转 / 显示模式切换后由 main.js（refreshResponsive / applyDisplayMode / settleAndRecenter）调用                                                                                                                                                                                                                             |

**D3 懒加载与初始化：**

| 函数                                                                                                | 职责                                                                                        |
| ------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `ensureD3Loaded()`                                                                                | **D3 懒加载**：首次调用经 `loadScript(D3_CDN_URL)` 注入 d3.v7.min.js，返回 Promise，幂等（后续直接复用同一 Promise） |
| `createZoomBehavior(svg, g, saveTarget)`                                                          | 创建 d3.zoom 行为（0.1–10），缩放/平移状态写入 saveTarget（`d3Data` / `exploreHistoryD3Data`）             |
| `createCardSimulation(cardId, width, height)`                                                     | 创建力导向模拟器（link/charge/center/collision/x/y），幂等复用已存在 simulation                             |
| `createCardSvg(cardId, width, height)`                                                            | 创建/复用卡片 SVG 容器（含箭头 defs 与 links/nodes/labels 图层），幂等                                       |
| `addZoomControls(graphContainer, cardId)`                                                         | 生成右下角缩放控制按钮（放大/缩小/居中）                                                                     |
| `handleSvgDblClick(cardId)`                                                                       | SVG 空白区双击：清空选中态                                                                           |
| `getCenterNode(card, simulation)`                                                                 | **center 中心定位**：优先选中文节点，否则图中心（x=width/2, y=height/2）                                      |
| `zoomAroundCenter(svg, zoom, center, factor)` / `resetToCenter(svg, zoom, center, width, height)` | 围绕指定中心缩放 / 复位视图                                                                           |
| `bindCardZoomControls(cardId, svg, zoom, card)`                                                   | 绑定缩放按钮事件 + 窗口 resize 时同步 center 位置                                                        |

**图渲染（共享辅助函数，主图与探索历史图复用）：**

| 函数                                                                                                               | 职责                                                                                                                                                                       |        |        |
| ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------ | ------ |
| `getNodeSizeValue(node, withinLibCount)`                                                                         | 节点被引数：仅 OpenAlex 权威 `cited-by-count-from-openalex`（同 §5.6 主表行，无数组长度/图内兜底），见 §9 第 40 条                                                                                                                                       |        |        |
| `collectCurrentPositions(simulation)`                                                                            | 收集当前节点位置，供增量更新时保持位置不弹跳                                                                                                                                                   |        |        |
| `buildGraphData(filteredData, positions, centerX, centerY, getCount)`                                            | 由筛选后数据 + 位置表拼装 D3 节点/连线数据；节点除 `id/name/year/citations` 外携带 `dateKey`（= `getNodeDateValue`，缺月日兜底当年 01-01，无年份 null），供时间排列同年日期排序；`citations` 字段 = 文献重要性分值（`significanceScore`，见 §9 第 39 条）→ 按 `settings.logScore` 取 `ln(1+S)`（平衡）或 `S`（突出） |        |        |
| `generateLinkId(d)`                                                                                              | 生成稳定连线 id（source                                                                                                                                                         | target | index） |
| `updateLinks(svg, links, markerUrl)`                                                                             | 连线 data-join 增量更新（箭头 defs 复用）                                                                                                                                            |        |        |
| `buildScales(nodes, minYear, maxYear)`                                                                           | 构建节点大小 / 年份颜色比例尺（**基于当前显示的时间范围**）                                                                                                                                        |        |        |
| `updateNodes(svg, nodes, simulation, sizeScale, getColor, nodeBorderWidth, dblclickHandler, contextmenuHandler)` | 节点 data-join：大小、颜色、拖动（d3.drag）、双击 / 右键绑定                                                                                                                                 |        |        |
| `updateLabels(svg, nodes, sizeScale)`                                                                            | 标签 data-join（DOI 显示）                                                                                                                                                     |        |        |
| `createTicked(svg, sizeScale, nodeBorderWidth)`                                                                  | tick 回调：按节点半径计算连线起终点偏移（贴合节点圆）                                                                                                                                            |        |        |
| `handleNodeDblClick(event, d, card, svg, cardId)`                                                                | 节点双击：选中/取消 + 高亮相连节点与边。取消选中分支的右面板状态处理：**未固定右面板时不再无条件添加** **`right-open`**——面板已展开（非 `collapsed-right`）保持展开、仅清空右面板内容；面板已收回则保持收回（避免双击事件序列中 `collapseRight` 收回后被同步重开、"收回再弹出"） |        |        |
| `highlightSelectedNode(svg, card)`                                                                               | 恢复选中节点及其相连节点/连线的高亮                                                                                                                                                       |        |        |
| `initExploreHistoryGraph()`                                                                                      | 初始化探索历史图（Focus 历史）：`ensureD3Loaded` 后建 SVG/simulation/缩放控制                                                                                                               |        |        |
| `bindExploreControls(graphContainer, svg, zoom)`                                                                 | 探索历史图右下角缩放控制按钮                                                                                                                                                           |        |        |
| `updateExploreCount()`                                                                                           | 更新探索历史节点计数徽标                                                                                                                                                             |        |        |
| `resizeGraph(cardId)` / `resizeExploreHistoryGraph()`                                                            | 窗口尺寸变化时重设容器尺寸并重绘                                                                                                                                                         |        |        |

**手势整合（GESTURE 常量 + 双击 / 长按统一控制器）：**

> 单击、拖动、双击、右键、ctrl+拖动、长按、长按后拖动等交互的魔法数字（500ms、10px、320ms、8000ms 等）集中到 `GESTURE` 常量对象（graph.js 头部）；双击合成与长按会话 / 幽灵副本分别收敛为统一控制器，主图与探索图共用，差异仅靠配置开关。

| 函数                                                     | 职责                                                                                                                                                                                                                                                                                                                                                                                             |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GESTURE`                                              | 手势阈值常量表：`LONG_PRESS_MS(500)` / `MOVE_TOLERANCE(10)` / `DOUBLE_TAP_GAP_MS(320)` / `SUPPRESS_DBL_MS(400)` / `SUPPRESS_CLICK_MS(350)` / `GHOST_SESSION_EXPIRE_MS(1500)` / `CTX_SUPPRESS_MS(8000)` / `CTX_DEBOUNCE_MS(600)` / `BTN_DBLTAP_MS(280)`；main.js `bindToggleBtnDblTap` 引用 `BTN_DBLTAP_MS`                                                                                                                                                             |
| `createDoubleTapDetector(options)`                      | 用 pointerdown/move/up 合成双击（鼠标交回原生 dblclick），内置微动判定、双击合成窗、`window.__suppressClickUntil` 抑制窗（供 main.js 捕获层拦截 click2 冒泡防面板误折叠）、`consumeSuppressedDblclick()` 吞掉窗口内原生 dblclick；节点双击（updateNodes）与 SVG 空白双击（createCardSvg）共用，`writeProtection:false` 走无抑制窗分支；实例挂 svg 节点（`svgEl.__dblTapCtrl`）复用——circle 级回调仅在 enter 绑定一次，实例地址必须稳定，重绘不重建 |
| `createLongPressController(svg, opts)`                  | 收敛长按会话状态机（会话起点 / 确认 / 微动 / 滚动守卫 / document 捕获层 / 幽灵副本触发 / 1.5s 会话过期兜底 / 多路径收尾）与原生 contextmenu 抑制（`consumeNativeContextmenu` 撤销 8s 窗 + 600ms 去重窗）；主图 / 探索图差异仅靠 `opts.pocketDrag` 与 `opts.enabled`（pocketDrag:false 仅弹菜单；true 武装捕获层生成浮动副本）；实例挂 `svgEl.__lastLongPressCtrl`，重绘前先 `reset()` 清理残留捕获层 / 滚动守卫 / 武装类，circle 级回调经 `currentLongPress()` 间接取当前实例                                    |
| `resolveGhostProto(svgSel, holder, fallbackD)`          | 从命中元素（circle 或 label text）解析幽灵副本源样式原型（r / fill / zoom k / stroke-width），桌面 ctrl+拖动（bindPocketDragToSvg）与触屏长按后拖动共用；bindPocketDragToSvg 内联原型解析代码删除并改调用该函数                                                                                                                                                                                                                          |

### 5.7 cards.js — 卡片渲染与文献详情模块

**续查按钮互斥：**

| 函数                                                    | 职责                                          |
| ----------------------------------------------------- | ------------------------------------------- |
| `toggleContinueBtnLoading(btn, loading)`              | 按钮加载态：固定 minWidth 防尺寸变化、旋转图标 + `text-xs` 文案 |
| `beginContinueQuery(cardId, kind, refsBtn, citedBtn)` | 卡片级互斥：占用查询权（owner），当前按钮 loading、另一按钮禁用      |
| `endContinueQuery(cardId, kind, refsBtn, citedBtn)`   | 释放查询权，恢复按钮                                  |

**PDF 管理菜单（支持多选 / 增删）：**

| 函数                                     | 职责                                                        |
| -------------------------------------- | --------------------------------------------------------- |
| `pdfButtonsHTML(doi)`                  | 生成"正文PDF / SI PDF"按钮 HTML（按 `getPdfStatus` 返回的数量显示徽标）     |
| `bindPdfUploadButtons(container)`      | 为容器内 PDF 按钮绑定：点击始终弹出管理菜单（计数头 + 文件列表带删除 + 底部"添加 PDF 可多选"）  |
| `pickPdfFile(doi, kind)`               | **多选上传**：`input.multiple` 逐文件 `savePdfFile`，自动忽略非 PDF 并提示 |
| `closePdfMenu()` / `refreshPdfViews()` | 关闭 PDF 管理菜单 / 重新渲染全部 PDF 视图（左、右面板）                        |

**列表构建（参考文献 / 被引文献 / 已删除列表）：**

| 函数                                                                                   | 职责                                                                                                                                                                                                               |
| ------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `buildRelationItemHTML(kind, refOrDoi, index, node)`                                 | ref/cited 共用的文献条目构建（kind 取 `'ref'`/`'cited'`）：已查询（`isNodeQueried`）统一走 `buildQueriedRelationItemHTML` 详情模板；未查询分支按 kind 差异化——ref 解析 `ref.info` 引用原文/`parseRefInfo` 拼装（含无有效 DOI 时的"添加DOI"按钮），cited 简单显示"未查询"+DOI 链接 |
| `buildQueriedRelationItemHTML(node, doi, index)`                                     | 已查询文献条目的公共 HTML（标题 / 作者 / `getNodeYear` 年份 / DOI 链接 / 设为选中 / PDF 按钮），refs/cited 共用                                                                                                                               |
| `buildDeletedListHTML(items, kind)` / `generateDeletedListsHTML(node)`               | 已隐藏（删除）列表 + "恢复"按钮：**v5 从** **`hidden-reference`** **/** **`hidden-is-referenced-by`（完整条目对象）取 DOI + 节点 title 展示**，无则返回空串                                                                                         |
| `bindRestoreButtons(container)`                                                      | 绑定恢复按钮 → `restoreNode`                                                                                                                                                                                           |
| `generateReferencesList(panelType, cardId)` / `generateCitedList(panelType, cardId)` | 参考文献 / 被引文献列表生成器（按 panelType 取聚焦/选中文献，内部调 `buildRelationItemHTML`）                                                                                                                                               |

**标签（手动 tag）：**

| 函数                                   | 职责                       |
| ------------------------------------ | ------------------------ |
| `renderTagEditorHTML(node)`          | 渲染可编辑标签区（chip 删除 + 输入添加） |
| `deleteTagFromNode` / `addTagOnNode` | 增删标签并刷新详情 + 落盘           |
| `bindTagEditor(container, doi)`      | 绑定标签区删除/添加/回车事件          |

**卡片组渲染与文献操作（新 UI：全屏图 + 悬浮面板）：**

| 函数                                                                           | 职责                                                                                                                        |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `parseRefInfo(ref)`                                                          | 解析参考文献原始条目（提取 DOI / 缺失信息）                                                                                                 |
| `emptyPanelHTML(title, sub)`                                                 | 悬浮面板空状态占位 HTML                                                                                                            |
| `continueQueryButtonsHTML(cardId, which, refsCount, citedCount)`             | 生成续查按钮组 HTML（含未查询数量徽标）：**被引角标** = 被引数组为空且权威被引数（`cited-by-count-from-openalex`）可用 → 显示全部被引数提示可查；数组非空 → 显示真正未查询篇数（`getUnqueriedCitedBy`，`_crossref-queried=false` 视为未查询）；数组为空且无权威计数 → `citedCount=null` 省略角标（仅保留按钮文字） |
| `bindContinueQueryButtons(container, cardId, which)`                         | 绑定续查按钮 → `continueQueryReferences/CitedBy`                                                                                |
| `renderActiveCard()` / `renderCurrentGroup(opts)`                            | 渲染当前卡片组（恢复/导入后轻量重渲，新 UI 仅渲染当前组）/ 完整的当前组渲染（中央全屏图 + 左/右/下悬浮面板）                                                              |
| `renderCard(card, opts)`                                                     | 渲染一张卡片的三个区域（聚焦文献 / 引用关系图 / 选中文献），绑定续查 / 设为聚焦按钮                                                                            |
| `removeAndAddCard(position)`                                                 | 截取 position 之前卡片 + 新增一张卡片，移除其后 DOM 卡片                                                                                     |
| `setAsFocus(doi)`                                                            | **设为聚焦**：若未查询则 `queryAndSetFocus`；否则记录探索历史（节点+边）、新建卡片、设置 focusCard、计算 countAllRef/countQuiredRef、渲染                       |
| `setAsSelected(doi, year, cardId)`                                           | 设置选中文献并刷新详情                                                                                                               |
| `updateFocusLiteratureInfo(cardId)` / `updateSelectedLiteratureInfo(cardId)` | 渲染左/右悬浮面板的文献详情（标题/作者/期刊/出版社/日期/DOI/复制引用/PDF/标签/摘要/引用列表/被引列表/已删除列表），绑定复制引用（ClipboardItem HTML+纯文本）、设为选中、添加DOI、PDF、标签、恢复等事件 |
| `refreshDetailCardsForDoi(doi)`                                              | 按 DOI 刷新以该文献为焦点/选中的卡片详情视图                                                                                                 |
| `bindCopyCitation(container, detail)`                                        | 公共绑定："复制引用"按钮（同时写入 HTML 与纯文本两种剪贴板格式）                                                                                      |
| `bindSetAsSelectedButtons(container)`                                        | 公共绑定：列表内"设为选中文献"按钮 → `simulateDbClick`                                                                                    |
| `addNewNode(doi)` / `queryAndSetFocus(doi)`                                  | 新增节点入口：查重 → 查询（按钮 loading）→ 成功后 `setAsFocus`                                                                              |

**卡片组管理（点击左右边条指示器** **`1 / n`** **进入编辑弹层）：**

| 函数                               | 职责                                                                                                                                                                     |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `renderCardEditList()`           | 渲染卡片组编辑列表（复选框 + 标题 + 右侧拖拽把手），并绑定拖拽 / 双击事件                                                                                                                              |
| `bindCardEditDrag()`             | 绑定排序拖拽（**pointer 事件统一鼠标与触屏**）：pointerdown 仅命中行右侧 `.card-edit-handle`（`touch-action:none`）才启动拖拽，pointermove 按光标位置动态插行，pointerup / pointercancel 收尾；点行其它区域走双击跳转 / 复选框删除 |
| `onCardEditPointerUp()`          | 拖拽排序结束处理：捕获索引快照、按光标位置动态插行、重建 `cardsCollection` → `renumberCardOrders` 重排 order → 收敛 `currentGroupId` → 销毁图 DOM 重建 → `notifyDataChanged`；**无实际重排时不重建 DOM**（保住双击事件的目标元素） |
| `bindCardEditDblTap(body)`       | **触屏双击跳转**：复用 graph.js `createDoubleTapDetector({writeProtection:true})`（实例挂 `window.__cardEditDblTap`）在 `#cardEditBody` 上以 pointer 流合成触屏双击，鼠标交回原生 dblclick；`pointerup` 包装先快照轻点行到 `lastCardEditTapRow`（合成回调不带事件目标），拖拽位移超阈值自动不计轻点 |
| `jumpToCardGroup(row)`           | 双击跳转核心逻辑（原生 dblclick 与触屏合成共用）：关闭弹层 + `setGroup(idx)`；`onCardEditDoubleClick` 开头先 `consumeSuppressedDblclick(ev)` 吞掉合成后迟到的仿真 dblclick 防双触发 |
| `renumberCardOrders()`（graph.js） | 仅重写受影响卡片的 `order` 字段（= 数组下标 + 1），id 保持不变                                                                                                                               |
| `deleteCheckedCardEdits()`       | 批量删除：逆序调用 `deleteCardAt`（自动持久化与重绘），提示删除结果                                                                                                                              |
| `deleteCardAt(index)`            | **通用卡片删除**（卡片组管理、删除口袋时删除绑定共引卡共用），自动重绘并收敛 `currentGroupId`                                                                                                              |

**口袋管理 / 共引分析（底部面板口袋区 + 共引卡片）：**

| 函数                                            | 职责                                                                                                                                                                                               |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `openPocketManage(pocketId)`                  | 打开口袋管理弹层（源文献列表 + 增删 + 重命名 + 生成/跳转共引分析按钮）                                                                                                                                                         |
| `findCocitationCardIndexForPocket(pocketId)`  | 查询绑定该口袋的共引卡在 `cardsCollection` 中的索引（没有则 -1）                                                                                                                                                      |
| `syncCocitationCardForPocket(pocketId, mode)` | 口袋变化同步：更新绑定共引卡的 `card.sources`/`card.cocitationMode` 并落盘；若该卡是当前组则立即重绘                                                                                                                            |
| `updateRunCocitationBtn()`                    | 弹层底部按钮动态文案："生成共引分析"（无绑定图）/ "跳转共引分析图"（已有绑定图）                                                                                                                                                      |
| `runCocitationAnalysis()`                     | 生成共引卡（写入 `pocketId`、`cocitationMode`、`type:'cocitation'`）并跳转；已存在绑定图则直接 `setGroup` 跳转                                                                                                             |
| `updateLeftPocketSlot(card)`                  | 共引卡左面板口袋名字按钮（`#leftPocketSlot` 插槽，位于 panel-head 最左侧）：有有效口袋时渲染按钮并给 `#leftPanel` 加 `pocket-title-mode`（隐藏"聚焦的文献"标题文本、按钮占据标题位，剩余顶部按钮靠右），无则清空插槽并移除 class；点击 `stopPropagation` → 仅弹出口袋管理面板（不展开聚焦历史面板） |

**24h 更新弹层（信息栏最右「24h 更新」按钮 →** **`#recentUpdateModal`，展示自动更新历史记录）：**

| 函数                                | 职责                                                                                                                                                                                                                                                                                                                                           |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `openRecentUpdateModal()`         | **打开弹层（纯本地渲染，不发任何请求）**：读取全局 `autoUpdatedHistory`（IndexedDB meta 域，每次自动更新计入的一轮新增被引条目）按时间倒序渲染——每条记录为「自动更新 · 新增 N 篇被引文献」+ 时间（`formatRecentTimestamp`）+ 每篇文献完整条目（`renderRecentUpdateDoc` 生成）；无记录显示空态说明（提示开启「自动更新被引文献」后，距上次自动更新满 ≥23h 时后台自动同步，有新增后在此展示）。摘要点击展开/收起经 body 事件委托绑定一次（`__absBound` 防重复）切换 `.expanded`。弹层底部无按钮区（已删除「更新」/「取消」），仅右上角 × 关闭 |
| `renderRecentUpdateDoc(doi, idx)` | 渲染单篇文献条目：左侧序号徽标，字段与聚焦文献面板一致——标题（去 HTML 标签）、作者（given+family）、期刊·出版社·日期（加粗）、DOI 链接、摘要（剥离 `<jats:title>` 与 HTML 标签，默认 3 行截断，点击 `.expanded` 展开全部，展开态箭头变 `⌃` 置灰）；**不渲染**标签编辑器、参考文献列表、被引列表、已隐藏列表；有 DOI 的条目节点缺失或未查询完成时退化为纯 DOI 链接（`recent-item-doi`）；**仅 W 号条目**（`{DOI:'', openalexID}`）退化显示 openalex.org 链接，不建节点                                   |
| `formatRecentTimestamp(ts)`       | 自动更新记录时间戳本地化格式化（如 `2026-08-29 14:30`）                                                                                                                                                                                                                                                                                                        |
| `closeRecentUpdateModal()`        | 关闭弹层（`#closeRecentUpdateModal` 右上角 ×）                                                                                                                                                                                                                                                                                                        |

### 5.8 main.js — 应用入口模块

| 函数                                                                                                  | 职责                                                                                                                                                                                                                                                                                                    |
| --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DOM 引用                                                                                              | 顶部统一定义所有控件引用（save/import/settings/clear/newDoiInput/sliders/selects/modal 等），供各模块共享                                                                                                                                                                                                                   |
| 面板折叠/展开                                                                                             | `collapseTop/expandTop`、`collapseBottom/expandBottom`、`collapseLeft/expandLeft`、`collapseRight/expandRight`：切换 body 上的 `collapsed-*` 类；折叠左右面板时同步 `updateToggleButtons`                                                                                                                                |
| `togglePin(which)`                                                                                  | **固定面板**：切换 pin 状态（body 上 `pinned-*` 类），固定后点击空白区域不自动折叠，再次点击解除                                                                                                                                                                                                                                         |
| `toggleLeftPanel()` / `toggleRightPanel()`                                                          | 左右面板展开/折叠切换（供左右边条按钮调用）                                                                                                                                                                                                                                                                                |
| `updateToggleButtons()`                                                                             | 依据折叠状态同步边条上的面板开关按钮文案                                                                                                                                                                                                                                                                                  |
| `clearSelection()`                                                                                  | 清除选中文献并刷新左右面板与图高亮                                                                                                                                                                                                                                                                                     |
| `syncPanelTops()`                                                                                   | 左右面板顶部与顶部面板底部对齐（避免重叠，窗口 resize 时防抖调用）                                                                                                                                                                                                                                                                 |
| `syncMobileMode()`（顶层）                                                                                | **显示模式判定**：`displayMode` 手动分支优先——`'mobile'` 强制置 `html[data-mobile="1"]`、`'desktop'` 强制移除，均直接短路返回；`'auto'` 回退自动测宽（基于电脑模式样式的实测宽 > `DESKTOP_INPUT_MIN_W(=225)` + 10 判电脑否则手机）。从 `bindPanelInteractions` 提升为顶层函数，供设置切换 / resize / load / rAF / 250ms 重判共用                                                                                                                                                                            |
| `applyDisplayMode(mode)`                                                                             | 设置面板模式切换的**确定性生效链路**：显式落 `data-mobile`（mobile→设 / desktop→清 / auto→交回 `syncMobileMode`）→ `void htmlEl.offsetHeight` 强制同步重排 → `syncPanelTops()` + `updateGraph()` 重绘当前组（完成后经 `.then` 调 `recenterMainGraph(currentGroupId)` 以新布局几何中心重新居中）→ rAF 次帧再同步一次（覆盖字体 / Tailwind 注入等次帧布局漂移）                                                                                                                                                                       |
| `refreshResponsive()`                                                                                | **响应式统一刷新入口**（resize debounce 150ms、`orientationchange` 立即 + 350ms 收敛调用）：`syncMobileMode`（先确立 data-mobile）→ `updateCompactLayout`（按新模式判定紧凑布局）→ `syncPanelTops` → 重读 `#graphSvg` 容器尺寸写入 `card.d3Data.width/height` 并同步 svg attr → `updateGraph(currentGroupId)` 按当前模式重建时间排列布局（横竖屏 / 显示模式切换自动切换分列·行布局、年份轴回位）；闭包记忆上次视口尺寸与模式（`lastViewW/H`、`lastViewMobile`），尺寸或模式任一变化时追加 `settleAndRecenter` 做转场稳定后的最终居中校正，未变化不重复居中（不打断用户手动平移）                                                                                                      |
| 紧凑布局模块                                                                                             | `updateCompactLayout()`（固定几何判定：`bottomH=max(50vh,250)`、`bottomTop=vh-108-bottomH` 与 `topBottom=12+topPanel.offsetHeight` 碰撞 → 紧凑；顶栏手动折叠时不重复触发）、`enterCompactLayout()` / `exitCompactLayout()`（`autoCollapsedTop` 追踪自动折叠态、退出时自动恢复顶栏）、`moveRecentUpdateBtn()`（「24h 更新」按钮物理迁移右工具栏，appendChild 保留监听）；结果只随窗口高度/顶栏高度变化，不随当前 compact 状态变化，杜绝往返振荡。触发点：resize / load / 首帧 rAF / DOMContentLoaded 250ms / `applyDisplayMode`。手机模式直接退出紧凑                                                                                                            |
| `createToolbarButton()`                                                                              | 工具栏按钮工厂，文字包进 `<span class="btn-txt">`，使手机模式 `.toolbar-btn .btn-txt{display:none}` 规则生效（工具栏按钮仅显示图标）                                                                                                                                                                                                           |
| `settleAndRecenter(cardId)`                                                                            | **转场稳定后居中校正**：尺寸或模式变化时（`sizeChanged || modeChanged`）调度一次，用 rAF 轮询 `#graphSvg` 尺寸——连续 2 帧一致视为转场稳定（或 40 帧 ≈670ms 兜底）后，再执行 `updateGraph + recenterMainGraph` 做最终精确校正（时间排列由 updateGraph 内部 centerTimeArrange 已居中、recenter 跳过）；稳定前每次触发重置轮询，把连续多次变化合并成一次校正；尺寸/模式未变化不调度（不打断用户手动平移）                                                                                                                                                                   |
| `setGroup(i)` / `updateIndicator()`                                                                 | **卡片组切换**：设置当前组并渲染该组；更新左右边条指示器 `1 / n`；指示器点击进入卡片组编辑弹层（见 §5.7）                                                                                                                                                                                                                                         |
| `saveData()`                                                                                        | **导出 JSON**：拼装 `{version:'2.0', dataUpgradeVersion, literatureData, exploreHistory, inputData, cardsCollection, distanceMap, exploreDistanceMap, uiState, autoUpdatedHistory, files}`（2026-09-08 新增顶层 `dataUpgradeVersion` = localStorage[_dataUpgradeVersion] | 0，供导入方判断「已为当前版本则跳过升级」），Blob 下载；文件名带时间戳，标题非默认时以 document.title 命名                                                      |
| `updateNodeCount()`                                                                                 | 更新右下角总节点数徽标（读取 `literatureData.nodes.size`；查询 / 添加 / 删除节点后调用）                                                                                                                                                                                                                                         |
| `resetGlobalData()`                                                                                 | 重置全部全局数据（导入 / 清空前调用）                                                                                                                                                                                                                                                                                  |
| `restoreGlobalData(data)` / `restoreCards(data)`                                                    | 从数据对象恢复文献节点/探索历史/口袋，及重建带运行时 d3Data 的卡片数组（按 `order` 排序、id 归一化、`cardFingerprint` 去重）。**v5 完全切换**：与 IndexedDB 重载一致，导入数据中的旧结构节点（`detail`/`refs`/`citedBy`/`deleted*`，`isOldStructureNode` 判定）一律丢弃，并按 `node.reference` / `node['is-referenced-by'].data`（唯一真源）由 `deriveIndexes` 派生关系，不落盘 distanceMap/edges。**迁移期双源标记补齐（2026-09-08）**：旧数据（v7 前）节点即使已被 OpenAlex 查询过也可能缺失 `_openalex-queried` 标记（`isNodeQueried` 双源判定误判为未查询→被引列表"未查询排最前"占满展开窗口）——对**有 `openalexID` 或 `cited-by-count-from-openalex` 为 number**（二者的存在均为 OpenAlex 已查询的确定证据）且缺失标记的节点补 `_openalex-queried=true`；`_crossref-queried` 无等价证据保守不补（防误标跳过查询） |
| `applyImportedData(data, opts)`                                                                     | **统一恢复/重绘**：`resetGlobalData` → `restoreGlobalData` → `restoreCards` → 逐卡 ruleFilter/cocitationRuleFilter + dateFilter → 渲染第一组 → `initExploreHistoryGraph` → `Persistence.syncSentinels` + 收敛孤儿共引卡（JSON 导入与 IndexedDB 重载共用）                                                                           |
| `refreshAllGraphData()`                                                                              | **升级/回补后全量重建并重绘（不依赖手工刷新）**：数据升级写回全部节点权威被引数/openalexID 等字段，影响每张卡片图数据与面板——对全部卡片 `ruleFilter`（空卡跳过）→ `dateFilter`，再 `updateGraph`（当前组）+ `renderActiveCard` + `updateIndicator` + `updateNodeCount`。与 `refreshCardsForDoi`（单篇聚焦/选中卡）互补                                                                              |
| `runDataUpgradeIfNeeded(force)`                                                                      | **数据升级唯一入口**（IndexedDB 重载 / JSON 导入后调用）：**版本号一次性判定**（2026-09-08 改）——`DATA_UPGRADE_VERSION_KEY='_dataUpgradeVersion'` / `DATA_UPGRADE_LATEST=9`，仅「本地版本号未达最新」才执行（删除逐节点字段/条数扫描；杜绝"条数与权威被引数固有偏差 → 永不收敛 → 每次启动升级→reload→再升级"死循环）；无聚焦文献分支与升级成功（Phase 4）均写最新版本号；JSON 导入 `force=true` 完整升级（2026-09-08 起由导入方先判版本：JSON 自带 `dataUpgradeVersion` ≥ 最新 9 时直接跳过、不再调用本函数，见 `importData` 行）；整体失败不写版本号、清 pending、下次启动自动重试。流程：Phase 0 批量回补「已 `_openalex-queried` 却缺 `cited-by-count-from-openalex`」节点被引数（任务队列 `enqueueCitedCount` 100/批，队列缺失回退 `fetchOpenalexCitedCountBatch`）→ Phase 1 聚焦文献被引数（batch cited_by_count）→ Phase 2 引用聚焦文献的文献被引数 → Phase 3 聚焦文献被引/参考文献元数据批量预热回补（`prewarmOpenalex` + `prefetchCrossrefBatch` + 合并）→ **Phase 3.5 重查不完整被引列表**（`_is-referenced-by-queried-openalex=true` 且 data 条数 < 权威被引数的节点逐篇 `fetchOpenalexCitedDois` 全量重拉 → `mergeOpenalexCited` 合并重建，复用续查逻辑、添空节点、失败静默跳过幂等重试）→ Phase 4 持久化 + 收尾：标 `SCHEMA_UPGRADE_FLAG`（pending→成功清除），finally 调 `refreshAllGraphData()` 即时呈现新数据 + 延迟 500ms `location.reload()` 双保险（升级幂等重载后自动跳过）；失败保留遮罩 + toast、不重载。全程全屏遮罩「正在升级数据…」阻挡交互（`showUpgradeOverlay` / `updateUpgradeProgress`）                                                                  |
| `importData()`                                                                                      | 读取 JSON 文件 → 校验 `literatureData` → `applyImportedData` → 恢复 PDF 索引 → **版本判断（2026-09-08）**：JSON 自带 `dataUpgradeVersion` ≥ `DATA_UPGRADE_LATEST(9)` 则 Logger 提示跳过升级，否则 `runDataUpgradeIfNeeded(true)` 完整升级 → **导入完成重载（2026-09-08）**：`Persistence.flush` 冲刷落盘后再 500ms `location.reload`（升级成功路径内部自带 500ms reload，先触发的刷新会打断后一个，无副作用；升级失败路径此前不重载，本逻辑使其重载后按幂等自动重试）|
| `applySettingsToForm()` / `openSettingsModal()` / `closeSettingsModal()` / `initSettingsBindings()` | 设置面板：表单同步（maxQueryRefs / openalexMailto / crossrefMailto / hideFocusLinks / autoUpdateEnabled / displayMode / 三档评分 / nodeMetric / pagedProgress）与改动即保存并回显；mailto 输入框（`type="text"` + `inputmode="email"`、无 `pattern`/`title`，杜绝原生实时校验气泡）经内部 `bindMailtoSave(inputEl, key, label)` 绑定：`input`/`change` 静默保存——值非空但不合法或命中 `BLOCKED_MAILTOS` 禁用名单（页面公开联系邮箱）时直接 return，不写 `settings` 不弹提示，合法才写入并 `saveSettings`；`blur` 时值非法/禁用才 `showMessage`「…邮箱不合法或为禁用联系邮箱，未保存」单次提示（输入全程零打扰）；`hideFocusLinks` 变更后立即 `updateGraph` 重绘当前组；三档评分开关、`nodeMetric`（R/C/S 行）、`pagedProgress`（进度分档）变更均保存即即时生效（nodeMetric → 立即 `updateGraph` 重绘、pagedProgress → 即时切换信息栏进度渲染档）；`autoUpdateEnabled` 变更仅保存并提示（调度由 `runAutoUpdateCheck` 内部判定）；`displayMode` 三按钮组切换经 `applyDisplayMode` 即时生效；「立即更新」按钮（`#autoUpdateNowBtn`）点击 `runAutoUpdateCheck(true)` 无条件执行一轮（防重入，期间 disabled，异常捕获提示）            |
| `syncTimeRangeUI(cardId)`                                                                           | 薄包装：转发 `syncTimeRangeSliders(cardId)` 将卡片时间条同步到滑块控件（滑块域 = 存在年份数组下标）                                                                                                                                                                                                                                   |
| `clearAllData()`                                                                                    | **清空数据**：确认 → `Persistence.clearAll()`（清空全部 IndexedDB store + localStorage）+ `resetGlobalData` + 清空 DOM + 重置设置/时间条 + 重建探索历史图                                                                                                                                                                          |
| `bindPanelInteractions()`                                                                           | 绑定面板/把手/边条/全局点击（折叠、固定、组切换、设置弹窗数据管理按钮）交互；全局点击守卫新增 `#recentUpdateModal`：弹层内点击不折叠，弹层打开时点弹层外仅关闭该弹层（`closeRecentUpdateModal`）                                                                                                                                                                              |
| 信息栏 `infoBar`（main.js 顶部对象） | **左侧全局状态**「文献查询中 / 就绪」（`beginTask`/`endTask`/`busy`/`ok` 管理；`ok()` 清合并档与分页档两处进度显示）；**右侧两档进度渲染**：`showPageProgress(total, done)` 合并单条（`#progressText` + `#miniBarWrap`）、`showPageProgressRows(rows)` 按源逐行「源名 N/M + `prow-bar` 迷你条」（`#pageProgressRows` 容器，容器缺失时降级合并档）；`hidePageProgress` 同时清两档。渲染/隐藏时机由 query.js 进度状态机驱动（见 §5.5 `renderPageQueryBar` 双档） |
| `DOMContentLoaded` 初始化                                                                              | 时间条初始化 → applySettingsToForm + initSettingsBindings + bindPanelInteractions → `file://` 检测（黄色安全提示横幅，支持右侧叉关闭并记忆）→ `Persistence.loadAll()` 恢复（成功则 `applyImportedData`，否则 `initExploreHistoryGraph`）→ **`runDataUpgradeIfNeeded(upgradeWasPending)` 数据升级**（版本号未达最新或上次中断残留 pending 才执行，成功即 `refreshAllGraphData` + 500ms reload 双保险；loadAll 成功且无 works/cards 等空库场景也正常跳过）→ `startAutoUpdateScheduler()` 启动自动更新调度（重载 1min 后首次检查，之后每 1h；是否执行由开关 + ≥23h 窗口 + 1h 防抖判定）            |
| 事件绑定                                                                                                | 导入/保存/清空按钮、DOI 输入（回车）、`maxQueryRefs` 输入校验（1–1000）、年份滑块（防抖筛选 + 即时落盘）、`#recentUpdateBtn` 点击（`ev.stopPropagation()` 防冒泡到全局 click 导致"刚打开即收起"，调 `openRecentUpdateModal`）、`#closeRecentUpdateModal`（关闭弹层）、`#autoUpdateNowBtn`（立即更新测试）                                                                       |

### 5.9 面板交互与卡片组导航（UI/交互层，旧 horizontal-scroll.js 已删除）

* 新 UI 为"中央全屏引用关系图 + 顶部/左右/底部悬浮面板"，卡片组切换由**左右边条按钮**（`prevBtn` / `nextBtn`）完成（main.js `setGroup`），不再使用横向滚动吸附。

* 折叠/展开交互：顶部/底部通过把手（`topGrip` / `tabTop` / `bottomGrip` / `tabBottom`）切换；左右面板通过标题栏折叠按钮与边条开关按钮切换。

* **全局点击折叠**：点击面板以外区域时自动折叠左/右/下面板；已固定（`pinned-*`）的面板不折叠；排除列表含各面板、设置弹窗、边条、图缩放按钮、右键菜单/PDF 菜单与展开把手 `.tab`（避免"点开即收起"）。

* 旧 `horizontal-scroll.js`（滚轮横向滚动 + 吸附对齐）已在 UI 重构中移除，其能力由边条导航替代。

### 5.10 proxy-server.py — 本地静态服务器

* 纯 Python 标准库（`http.server.SimpleHTTPRequestHandler` + `socketserver.ThreadingTCPServer`），无第三方依赖。

* 默认端口 **7852**，可传参覆盖；`WEB_ROOT` = 脚本所在目录；日志写 stderr（规避 Windows 控制台编码问题）。

* 已移除 LLM 代理功能（历史遗留说明在模块 docstring 中）。

### 5.11 start\_server.bat — 一键启动脚本

1. 检查/强制释放 7852 端口（`netstat` + `taskkill`）；
2. 通过 `where python` 查找 Python，**排除 WindowsApps 目录**的伪 Python；
3. 校验 Python 可执行 → 校验 `proxy-server.py` 存在；
4. 浏览器打开 `http://localhost:7852` 并前台运行服务器。

***

## 6. 核心数据结构（数据模型）

### 6.1 文献节点（literatureData.nodes 的 value）

> **v5 平铺 schema**：节点为扁平单层结构（无 `detail` 子对象、无独立 `refs`/`citedBy`），主键 = 规范化大写 `node.DOI`（**无** **`key`** **/ 小写** **`doi`** **别名**，IndexedDB `works` store keyPath 同步）。元数据字段直接平铺在节点上，关系字段为内联子数组，内部字段以下划线前缀区分。

```js
{
  DOI: '10.xxxx/xxxx',            // 主键（cleanDoi 规范化）
  // —— 元数据字段（CrossRef 主源 + OpenAlex 补缺，平铺存储，无 detail 子对象）——
  openalexID: '',                 // OpenAlex 作品 ID（https://openalex.org/W...）
  'cited-by-count-from-openalex': null,  // 被引数权威来源（OpenAlex cited_by_count；随 OpenAlex works 元数据片段写入 / cites 响应 md 携带（CITED_SELECT 含 cited_by_count，2026-09-08 补入）/ 数据升级 Phase 0 批量回补 / 续查被引与自动更新 cites 全量未截断时按实时条数回写；works 不权威覆写已有值（仅补缺）；**唯一被引数口径，无兜底**，缺失不显示/返回 0）
  title: [],                      // 标题 string[]
  author: [],                     // 作者 [{ORCID, author_position, given, family}]（CrossRef 主值优先，OpenAlex 逐子字段补缺，再无空串）
  'container-title': [],          // 期刊名
  'short-container-title': [],    // 期刊短名
  publisher: '',                  // 出版社
  issue: '',                      // 期
  volume: '',                     // 卷
  type: '',                       // 文献类型
  ISSN: '',                       // ISSN（多个以 ', ' 拼接）
  pages: '',                      // 页码
  publication_date: '',           // 出版日期 'YYYY[-MM[-DD]]' 字符串
  abstract: '',                   // 摘要
  // —— 关系字段 ——
  reference: [],                  // 出向引用（CrossRef 主源）：[{DOI, info}]（info=显示文本，DOI 无效置空不建边）
  'is-referenced-by': {           // 入向被引
    data: [],                //   [{DOI, openalexID}]（对象数组）：主查不拉被引列表；「续查被引」/自动更新由 OpenAlex cites 全量并集合并写入（fresh 优先、oldData 后沉；条目不互为兜底/替换），条目 openalexID 与对应被引节点自身字段经 syncCitedOpenalexIds 联动同步；支持仅 W 号条目 {DOI:'', openalexID:'W…'}（仅条目级展示 openalex 链接，不建节点）
    '_is-referenced-by-queried-openalex': false //   OpenAlex cites 是否已并入（并入一次后置 true）
  },
  // —— 内部字段（下划线前缀，随节点落盘但不属展示 schema）——
  _hidden: false,                 // 是否被软删除（右键删除置 true）
  'hidden-reference': [],         // 隐藏的引用条目（存完整 {DOI, info}，与 reference 对移）
  'hidden-is-referenced-by': [],  // 隐藏的被引条目（存对象条目 [{DOI, openalexID}]，与 is-referenced-by.data 对移）
  '_crossref-queried': false,     // 双源查询标记 ×2（isNodeQueried 判定：两者全 true 才算已查询）
  '_openalex-queried': false,     // 已查 OpenAlex（被引篇 skipOpenalex 时由 cites 全量置 true）
  lastUpdated: Date.now()         // 变更时间戳（持久化增量指纹依赖）
}
```

> 说明：被引数**唯一口径** = `cited-by-count-from-openalex`（OpenAlex 权威 `cited_by_count`，无任何兜底）：`graph.js getNodeSizeValue` 仅取该字段、缺失返回 0，标题/角标展示仅认该字段（缺失不显示数字）。历史片段字段 `sourceCitedCount`（适配器输出、`mergeSchema` 合并）与 `citedCount`（`is-referenced-by.data` 长度动态写）均已废弃不再写收口，见 §9 第 3/40 条。

### 6.2 卡片（cardsCollection 的元素）

```js
{
  id: 1,                            // 卡片 id：创建时由 allocateCardId 分配、之后永不变更（持久化主键）
  order: 1,                         // 显示顺序（= 数组下标 + 1，拖拽重排/增删后由 renumberCardOrders 重排；与 id 解耦）
  type: 'ref',                      // 卡片类型：'ref' 双向引用（默认）| 'cocitation' 多源共引关系
  sources: [],                      // 共引卡的源文献 DOI 列表（普通卡为空；渲染时这些节点亮蓝）
  pocketId: null,                   // 共引卡绑定的口袋 id（删除口袋时连带删除该卡）
  cocitationMode: 'strict',         // 共引卡筛选模式（'strict' 距离和 ≤2 / 'loose' ≤3），继承全局默认
  focusCard: { DOI, year, countAllRef, countQuiredRef },  // 序列化时统一为大写 DOI 字段（persistence.js focusOf）
  d3Data: { zoom, pan:{x,y}, simulation, svg, g, width, height },  // 运行时对象，不持久化
  selectedCard: { DOI, year },
  timeBarPosition: { startYear, endYear, userSetStartYear, userSetEndYear, minStartYear, maxEndYear },
  timeArrange: { enabled },         // 时间排列开关（新建卡继承全局开关）
  ruleFilteredLiteratureData: { nodes: Map, edges: [] },   // 规则筛选后
  dateFilteredLiteratureData: { nodes: Map, edges: [] }    // 日期筛选后（实际渲染用）
}
```

### 6.3 距离图条目（distanceMap / exploreDistanceMap 的 value）

```js
{ DOI, citedby: [], ref: [], distance: Infinity }   // distance 由 BFS 计算
```

### 6.4 边

`{ source: doi, target: doi }`（`A→B` 表示 A 引用了 B）。持久化时规范化为 `{ id: 'src|target|index', source, target, index }`。

### 6.5 自动更新历史（autoUpdatedHistory，24h 更新）

「24h 更新」弹层（信息栏最右按钮 → `openRecentUpdateModal`）的数据源是 query.js 的全局变量 `autoUpdatedHistory`（数组）。每次自动更新把**本轮新增**的被引文献记一条记录，结构为：

```js
autoUpdatedHistory = [
  {
    date: 1725750000000,          // 本轮自动更新时间戳（Date.now() 毫秒，push 递增追加，展示时时间倒序）
    literature: [                 // 本轮新增的被引文献条目（对象数组）
      { DOI: '10.xxxx/xxxx', openalexID: 'W1234567890' },  // 有 DOI 的新增被引（DOI 为 cleanDoi 规范化）
      { DOI: '', openalexID: 'W0987654321' }               // 仅 W 号新增（无 DOI：不建节点，弹层退化为 openalex.org 链接）
    ]
  }
  // …更多记录
]
```

字段说明：
- `date`：本轮自动更新的时间戳（毫秒）。展示时按时间倒序。
- `literature[].DOI`：新增被引的规范化 DOI；仅 W 号条目为空串。
- `literature[].openalexID`：记录时 OpenAlex cites 响应收集的 W 号（可能为空串——该 DOI 条目本轮未见 W 号，节点后续查询后可回填）。

* 写入点：`runAutoUpdateCheck` 步骤 6 —— `autoUpdatedHistory.push({ date: now, literature: newDoiEntries })`；`newDoiEntries` 由 groupB 本轮新增有 DOI 条目 `{DOI, openalexID}` + 仅 W 号条目 `{DOI:'', openalexID}` 拼接，随后 `saveSettings()`（= `notifyDataChanged` → `markDirty('*')`）触发落盘。groupA 的合并写回只计数（`groupAMerged`）、不进历史。
* 上限策略：保留 `max(100, 100 × 距上次更新天数 + 100)` 条记录（`lastUpdatedDays = floor((now − settings.lastUpdatedTime) / 86400000)`），超出时 `splice` 按**整条记录**从头部（最旧）移除，保留组内条目不拆。

**四问速答：**

| 问题 | 答案 |
| --- | --- |
| 保存在什么位置 | IndexedDB（DB `citation-graph-db`）`meta` store，单条记录 key=`autoUpdatedHistory`（value 即上述数组，无额外包装） |
| 如何持久化 | persistence.js 的 `autoUpdatedHistory` 域（backend=`idb`、store=`meta`、单 key、`jsonSentinel` 哨兵、`capture` 读全局变量）统一落盘：写入点在 query.js 步骤 6 调 `saveSettings()` 标记脏，走 800ms 防抖 + 5s 兜底 + 串行写队列，哨兵后置成功才更新；页面卸载前随 meta 域尽力冲刷 |
| 导出时是否保存 | **保存**（2026-09-08 起）——JSON 导出（main.js `saveData` 的 dataToSave）序列化顶层 `autoUpdatedHistory` 字段，导出文件包含 24h 更新历史 |
| 导入时是否恢复 | **恢复**——`restoreGlobalData` 支持顶层 `data.autoUpdatedHistory`（数组则整体赋回全局变量，见 §5.8），IndexedDB 重载（`Persistence.loadAll` 从 meta store 读出拼入 `data.autoUpdatedHistory`）与 JSON 导入共用同一处恢复逻辑；导出带该字段后 JSON 导入即可带回历史（旧 JSON 无该字段则保持空，新轮自动更新重新积累） |

***

## 7. 依赖关系

### 7.1 模块间调用依赖（运行时）

| 调用方             | 依赖的被调用方（跨模块）                                                                                                                                                                                                                          |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| data-sources.js | `settings`（state.js）、`QUEUES/PUMPING`（task-queue.js，只读判忙，sourceQueuePending 显示层用）                                                                                                                                                     |
| task-queue.js   | `DataSourceAdapters[srcKey].fetchWork / fetchOpenalexCitedDois / fetchOpenalexCitedCountBatch`（data-sources，泵内执行具体拉取）                                                                                                                      |
| query.js        | `showMessage/cleanDoi/isValidDoi`（utils/data-sources）、`literatureData/distanceMap/cardsCollection/exploreHistory/notifyDataChanged`（state）、`window.Persistence`（persistence）、`enqueueBatchBySource`（task-queue）                                  |
| graph.js        | `literatureData/distanceMap/cardsCollection/exploreHistory/settings`、`cleanDoi/debounce/simulateDbClick`（utils）、`updateFocusLiteratureInfo/updateSelectedLiteratureInfo/setAsFocus`（cards）、`ensureD3Loaded/loadScript`（utils 动态加载 D3） |
| cards.js        | `literatureData/cardsCollection/.../Persistence.getPdfStatus/listFiles/deleteFile`（persistence）、`queryDoi`、`simulateDbClick`、`ruleFilter/cocitationRuleFilter/dateFilter/updateGraph/restoreNode`、`copyCitation`                      |
| main.js         | 全部模块（`Persistence.loadAll/clearAll/syncSentinels`、`applySettingsToForm`、`notifyDataChanged`、`ruleFilter/dateFilter/updateGraph`、`initExploreHistoryGraph`、数据升级 Phase 0 的 `enqueueCitedCount`（task-queue）等）                              |

### 7.2 数据流依赖

```
用户输入 → queryDoi → updateRefsAndCountCited
   ├── literatureData（内存真相）
   ├── distanceMap（BFS/建边依据，不落盘，deriveIndexes 派生）
   ├── ruleFilter/cocitationRuleFilter → dateFilter → updateGraph（渲染）
   └── notifyDataChanged → Persistence.markDirty → flush（持久化真相）
```

### 7.3 外部依赖（见 §2）

***

## 8. 数据持久化机制（重点设计）

### 8.1 分层存储

* **localStorage**：`settings`（key=`citation-graph-settings`）+ `uiState`（key=`citation-graph-ui`，**meta 域**：当前图组 / 共引口袋 `cocitationPockets` / 页面标题 + 高频 UI 状态——左右面板开合一览 `uiViewPanelState` 与每页选中节点 `uiViewSelected`（按 card.id 键控的镜像 Map，不随卡片数据落盘））。

* **IndexedDB**（DB `citation-graph-db` **v6**，5 个 store）：`works`（节点，keyPath=`DOI`，**v5 平铺 schema** 无独立 detail）、`cards`（卡片）、`exploreHistory`（轻量化节点 `{DOI, links[], timestamp}`）、`meta`（哨兵/指纹表 + 自动更新历史 `autoUpdatedHistory` 单条记录，供「24h 更新」弹层展示）、`files`（PDF 分片）。废弃的 `worksDetail` store 已在 **v6 升级时物理删除**（v5 平铺 schema 下恒为空；迁移路径处理游标竞态：`oldVersion<4` 在 v3→v4 游标耗尽回调中删除、`oldVersion≥4` 同步删除）。

* **派生存量**：`edges` / `distanceMap` **不再落盘**，恢复后由 `deriveIndexes()` 从节点 `reference[]` / `is-referenced-by.data`（唯一真源）重建，消除数据重复。

### 8.2 自动保存调度（persistence.js）

* 任何改动调用 `notifyDataChanged()` → `Persistence.markDirty(domain)`：按**域**标记脏 → 防抖 800ms（`SAVE_DEBOUNCE_MS`）；距上次成功保存 ≥5s（`SAVE_MAX_INTERVAL_MS`）则强制立即保存（节流兜底）。

* 串行写入队列（`runFlush` Promise 链）保证并发触发不互踩；**后置哨兵**：哨兵在 diffWrite/putAll 成功后才更新，写失败时保留脏位并在下次改动/关闭时重试。

* 页面 `beforeunload` / `pagehide` / `visibilitychange(hidden)` 强制冲刷：meta/settings 两个 localStorage 域**同步**落盘（等不及防抖与 promise 链），IndexedDB 域尽力 `runFlush()`（强刷场景可能来不及）——快速连续刷新不丢口袋 / 面板状态等最近改动。

* 失败连续时置 `failed` 状态并触发 UI 提示；IndexedDB 不可用降级 MemoryBackend（`degraded`）。

### 8.3 写入策略（增量引擎）

* **works**：逐节点 **O(1) 标量哨兵**（v5 采样双源查询标记 `_crossref-queried`/`_openalex-queried` + `_is-referenced-by-queried-openalex` / 各平铺关系数组长度 / `lastUpdated`，无 `detailVer`），首次 `putAll` 对账，此后仅写变化条目、删除消失条目；数组内容变化一律伴随 `lastUpdated` 刷新（哨兵可控）。

* **worksDetail**：**v6 已从物理层删除**（v5 平铺 schema 下无独立 detail 域，恒为空），不再有该 store/哨兵/捕获逻辑。

* **cards**：按 `serializeCard + order` 序列化指纹仅写入变化卡片，diffWrite 对账删除不再存在的卡片；拖拽重排只触发受影响卡的 `order` 增量写盘。

* **exploreHistory**：轻量哨兵（节点数 | 边数 | 最大 lastUpdated），未变化时跳过序列化与写盘。

* **分块提交**：大批次写按 `WRITE_CHUNK_SIZE=300` 条/事务分块串行，避免单事务过大。

* **状态上报**：saving / saved / failed / degraded 状态机，可 `onStatusChange` 挂接回调。

### 8.4 恢复流程

`main.js` DOMContentLoaded → `Persistence.loadAll()` 并发读各 store → 无数据（或无 works+cards）返回 false（空白初始化）；**v5 完全切换：检测到旧结构节点（v4 及更早的** **`detail`/`refs`/`citedBy`/`deletedRefs`/`deletedCitedBy`** **结构）一律按空库启动、不做迁移**（残留旧记录在下次首次全量保存时被覆盖清除）；有符合 v5 的结构则拼装 JSON-like 对象 → `applyImportedData`（与 JSON 导入共用同一套恢复/重绘逻辑，含 `cardFingerprint` 去重 + `syncSentinels` + 孤儿共引卡清理）。**不再调用** **`normalizeHistoricalDois`**（旧结构已按空库丢弃，新数据主键已规范化大写 DOI）。**共引口袋恢复前置**：`data.uiState.cocitationPockets` 必须在卡片筛选重算**之前**恢复（`cocitationRuleFilter` 懒同步 `card.sources` 依赖口袋，先算会把共引卡同步成空源导致空图）；加载末尾按口袋 id 收敛孤儿共引卡（绑定口袋不存在的卡直接剔除并收敛组索引）——口袋若因未落盘丢失会连带删除对应共引图（防护见 §9 第 34 条）。

***

## 9. 关键机制与设计要点

1. **DOI 归一化**：`cleanDoi` 是所有 DOI 的统一入口（去前缀、小写、去尾斜杠）。v5 起节点主键统一为规范化大写 DOI，**不再有历史数据迁移**（旧结构按空库丢弃，见 §8.4）。查询前、持久化前均做"使用时兜底"。
2. **无效 DOI 处理（硬约束）**：格式非法或数据库权威返回 404/410（`isNotFoundError`）→ `nullifyInvalidDoiInReferences` 置空并移除空节点、剥离关系；**网络故障/超时不置空不删节点**；空 DOI 不建图节点。
3. **被引次数策略（唯一口径）**：被引数**唯一权威来源** = OpenAlex `cited_by_count`（节点字段 `cited-by-count-from-openalex`）。回写渠道（2026-09-08 收口）：随 OpenAlex works 元数据片段写入、数据升级 **Phase 0**（`enqueueCitedCount` 批量回补旧数据）、续查被引/自动更新在 **cites 全量（未截断 `!truncated`）拉取完成后按实时返回条数**回写（cites 是实时结果、works 快照滞后，以实时为准）；限量/查新窗口（`truncated=true`）**不回写**，防被引数被压成窗口条数。**无任何兜底**——缺失不上报、节点尺寸返回 0；`sourceCitedCount`（适配器输出）/ `citedCount`（数组长度动态写）均已废弃不再写收口。存储/展示处不再允许用数组长度替代。
4. **元数据合并**：CrossRef 固定主源、OpenAlex 补充补全缺失字段，用 `mergeSchema` 按"缺失才补、主源优先不覆盖"合并平铺字段片段；`buildSourceOrder` 固定返回 `['crossref','openalex']`（无源开关概念，两源始终参与）。
5. **限速器**：每数据源独立 `RateLimiter`（**互斥排队式**——内部维护 Promise 链，并发 `acquire`（如 `Promise.all` 批量）严格串行，避免绕过限速），`fetchJson` 带 12s 超时。**滑动窗口累计上限**（构造器/acquire 第二参 `windowCap`，60s 窗口内已放行请求数到顶时等待最老请求滑出再放行，把单源窗口内请求累计量钉在安全线内；`windowCap=0` 不限）。间隔按设置中有无合法且非禁用的邮箱动态选择（`isPoliteMailto` + `getCrossrefInterval`/`getOpenalexInterval`/`getCrossrefListInterval`）：CrossRef 单条 public **1000ms** / polite 120ms，CrossRef 列表 public **2000ms** / polite **500ms**（列表是官方 429 高发点，已降半频），OpenAlex public 1000ms / polite 150ms；窗口上限 CrossRef public **60** / polite 480、OpenAlex public 60 / polite 400（≈60s 内单源请求总量上限）。仅 `isPoliteMailto`（合法且未命中 `BLOCKED_MAILTOS` 禁用名单——页面公开联系邮箱在名单内）才由 `buildApiUrl` 附加 `mailto=` 进入礼貌池（非法/空/禁用邮箱不附加，无效邮箱可能被源端封锁）。
6. **被引列表获取（v6，主查不拉被引，OpenAlex cites 单源提供；OpenCitations 已移除）**：**主查询阶段不发起任何被引列表请求**（引用侧由 CrossRef `reference` 提供）；**被引列表唯一来源 = OpenAlex cites**——由「续查被引」`fetchOpenalexCitedDois(doi, opts)` **（默认全量：`while(true)` 游标分页直至 `next_cursor` 耗尽、无截断、`sort='cited_by_count:desc'`；opts 支持 `sort/limit/stopWhenOlderThan`——自动更新查新窗口时截断并挂 `truncated=true`，见 §5.4 与 §6.5 引用链）**拉取后与本地 `is-referenced-by.data` 并集去重合并（`fresh` 优先、`oldData` 后沉；不互为兜底/替换——同 DOI 条目用 OpenAlex W 号补写本地空 openalexID、手动删除的 `hidden-is-referenced-by` 不复活——但隐藏条目的 openalexID 经 `syncCitedOpenalexIds` 全表联动持续刷新（合并路径命中的隐藏条目并入 pairs 一并处理），隐藏快照保持最新；置 `_is-referenced-by-queried-openalex=true`，并入一次后不再重复全量拉取；**未截断（`!truncated`）时按实时条数回写 `cited-by-count-from-openalex`**）。重试：超时/5xx 走 `fetchWithRetry` 指数退避（`2^n` 秒，最多 3 次；429 优先按 `Retry-After` 头等待），404/410 视为权威"不存在"不重试。OpenAlex 批量元数据（`filter=doi:…` 每批 ≤**100**）由续查/补查路径 `prewarmOpenalex` 预热进 `openalexBatchCache` 会话缓存，单 DOI 命中缓存零请求。**信息栏双源统计**（`sourceStats` = crossref/openalex）：请求数 / ✓成功 / ✗失败均按**实际 fetch 请求**计——`fetchJson` 为唯一计数点，每次实际请求（含重试、404/410、超时、断网）计一次，缓存命中与批量预热不发请求不计；会话内累计、不持久化，刷新清零。**续查被引角标策略**（左面板动作栏）：角标 = **未查询被引篇数**——① 被引列表数组为空但 OpenAlex 权威被引数（`cited-by-count-from-openalex`）可用 → 显示全部被引数提示可查；② 列表非空 → 真正未查询篇数（`getUnqueriedCitedBy`：无节点或 `_crossref-queried=false` 视为未查询），按量分次（≤`maxQueryRefs` 默认 100）续查逐轮递减至零；③ 均不可得 → `citedCount=null` 不渲染角标（仅保留按钮文字）。引用侧角标 = 未查询参考文献篇数，不受影响。
7. **多卡片一致性**：`refreshCardsForDoi` / `refreshAllCardsAfterMutation` 只刷新受影响卡片，避免"第二个卡片不更新"及无关卡片重复 BFS。
8. **续查互斥**：`runningContinueQueries`（query.js 层）防止同卡同模式并发；`beginContinueQuery/endContinueQuery`（cards.js 层）实现卡片内两个按钮互斥，`finally` 保证释放。
9. **节点软删除（v5 隐藏机制）**：删除仅置 `node._hidden=true`，由 `reconcileHiddenRelations()` 把其它节点关系数组中指向该节点的完整条目对移入 `hidden-reference`/`hidden-is-referenced-by`，可无损恢复（`_hidden=false` 自动移回）；**不再维护** **`deletedRefs`/`deletedCitedBy`/`deletedReferenceEntries`**（已移除）；删除前自动去选中。
10. **右键菜单关闭**：捕获阶段监听 mousedown/wheel/dblclick/scroll，保证空白区交互时菜单必关。
11. **文件协议检测**：`file://` 下插入黄色安全提示横幅（含右侧关闭叉，关闭状态经 localStorage 记忆），提示使用本地服务器（IndexedDB/剪贴板在 file:// 下受限）。
12. **按需渲染与 D3 懒加载**：重载/导入后仅渲染当前组（`renderCurrentGroup`）；D3 不在首屏下载，首次渲染图时经 `ensureD3Loaded → loadScript` 动态注入，降低首屏开销。
13. **统一日志与错误捕获**：全部模块经 `Logger` 分级输出（DEBUG/INFO/WARN/ERROR），`window.error` / `unhandledrejection` 全局兜底，便于排查。
14. **面板交互**：折叠/展开由 body 类（`collapsed-*`）驱动；点击空白区域自动折叠左/右/下面板，`pinned-*` 固定面板除外；卡片组通过左右边条按钮切换（`setGroup`）。
15. **增量写入（防抖节流 + 哨兵跳过）**：`notifyDataChanged` 防抖 800ms / 节流兜底 5s；works 逐节点 O(1) 哨兵（双源查询标记 + `_is-referenced-by-queried-openalex` + 平铺关系数组长度 + lastUpdated）、cards 按卡片序列化指纹 diffWrite、exploreHistory 轻量哨兵跳过（**worksDetail 已于 v6 物理删除，无独立 detail 写盘**），最小化写盘；哨兵后置提交防丢失。
16. **时间排列**：年份分列布局，某年节点 >5 时按 `ceil(n/5)` 分配列槽并横向展开；居中/复位按**列槽总跨度中点**计算（`getTimeArrangeCenterX`），避免偏向某一年份列；`centerTimeArrange` **双向居中**（水平中心按模式取——电脑列布局 = 列槽中心、手机转置行布局 = 图宽中心 `w/2`；垂直统一图高中心 `h/2`，平移 `translate(w/2 - cx·k, h/2 - (h/2)·k)` 保持缩放 + 400ms 过渡），且居中调用位于 updateGraph 时间排列分支**手机/电脑两分支之外的公共区**——两种时间排列布局在每次 updateGraph（旋转、切模式、时间条拖动、筛选变化）都双向居中；取消时间排列由 `recenterMainGraph` 以图几何中心复位。启用时的连线规则：**忽略** **`hideFocusLinks`** **设置**，无双击选中节点则连线全部隐藏（DOM 移除 + link 力归零 `strength(0)`），有选中则仅显示一端连着选中节点的边（仅作显示、不施力）；双击选中/取消通过 `refreshArrangeLinks` 轻量刷新连线层；`updateGraph` 在连线集合计算前统一同步 `card.timeArrange.enabled`，双击选中分支显式传 `selDoi` 避免时序偏差。
17. **卡片顺序与 id 解耦**：卡片 id 创建时分配、永不变更，`order` 字段表达显示顺序；拖拽重排仅改受影响卡的 `order`，写盘量 O(n)→O(k)，且不因排序变化误判"内容变化"。
18. **共引卡片懒同步**：口袋/筛选模式变化不在变化瞬间重算，而是在**图显示/切换到该图**时由 `cocitationRuleFilter` 开头同步 `card.sources` / `card.cocitationMode`；口袋删除连带删除绑定共引卡，加载时清理孤儿卡，避免污染卡片列表。
19. **卡片组管理弹层陷阱**：弹层内任何"点击后需重渲染弹层体"的处理器必须 `stopPropagation`（同步重渲染使被点击元素脱离 DOM，会被全局 click 误判为弹层外点击而关闭）；拖拽排序无实际重排时不重建 DOM，确保双击跳转的两次点击落在同一元素上。**触屏双击跳转**：原生 dblclick 在触摸设备不派发（iOS Safari 等），`bindCardEditDblTap` 复用 `createDoubleTapDetector({writeProtection:true})`（实例挂 `window.__cardEditDblTap`，pointer 流两次轻点 <320ms、位移 <10px 合成，鼠标交回原生 dblclick）→ `jumpToCardGroup(row)`（关闭弹层 + `setGroup`）；handle 拖拽位移超阈值自动不计轻点、二者互不干扰；合成双击后迟到的仿真原生 dblclick 由 `onCardEditDoubleClick` 开头 `consumeSuppressedDblclick` 坐标校验吞掉防双触发；`writeProtection` 抑制窗拦截双击后 click2，避免误触发文档级面板折叠。
20. **隐藏聚焦文献连线**：设置项 `hideFocusLinks`（默认 true）**仅在非时间排列时**对双向引用图生效，`updateGraph` 构建 links 后过滤与聚焦文献直接相连的边（渲染与力导向共用 `visibleLinks`）；时间排列启用时该设置被忽略，连线规则改由"一端连着双击选中节点"决定（见第 16 条），共引图不受影响。
21. **关键函数追踪（trace.js）**：最后加载，扫描 `window` / `window.Persistence` 上命中白名单 `TRACE_KEY_FNS` 的函数并包装，执行时打印 `[fn] 函数名()`；白名单外（含原生函数）不包裹，不破坏原有逻辑。
22. **自动更新被引（聚焦历史文献，≥23h 窗口）**：调度器 `startAutoUpdateScheduler` 重载 1 分钟后首次检查、之后 `setInterval` 每小时检查一次；`runAutoUpdateCheck(force)` 默认需 **开关** **`settings.autoUpdateEnabled`** **开启**、**距上次成功更新 ≥23h**（不设 24h 上限——失败/错过窗口不推进计时，后续每小时调度点自然命中重试）、且 **距上次尝试 ≥1h**（`settings.lastAutoUpdateAttemptAt`，成功/失败均记录，防 reload 首查齐射）才执行一轮（`force=true` 的「立即更新」测试按钮无条件执行）。一轮流程：① **直查 cites（2026-09-08 删除 works 计数预检）**：聚焦历史中**双源均已查询**（`isNodeQueried`）的文献**全部直接拉 cites**（works 快照与实际 cites 存在固有偏差——不再 `fetchOpenalexCitedCountBatch` 做计数对比、也无"无变化跳过"分支），统一传查新窗口参数 `{sort:'publication_date:desc', limit:50, stopWhenOlderThan:当天UTC}`（出版日期降序滚动翻页、遇早于当天日期条目即停，当天及更新者已全部收入；截断窗口不回写被引数，`!truncated` 全量时按实时条数回写）；② 按 `_is-referenced-by-queried-openalex` 分两组——groupA（false）逐篇 `fetchOpenalexCitedDois` 后 `mergeOpenalexCited` 与本地被引**两源并集合并**立即写 data（仅合并写回 + 建空节点回填 W 号/`md` 补空填充，**不批量补查、不计入 autoUpdatedHistory**，仅 `groupAMerged` 计数提示）；groupB（true）逐篇拉 cites 用 `compareOpenalexCited` **双键比对**（有 DOI 按 DOI、仅 W 号按 openalexID，防"删除过的同一 W 号重查误判新增"）只收集新增，cites 响应携带的元数据 `md` 随比对阶段收集（`newOpenalexMap`/`groupBNewMd`）——**不再发额外 OpenAlex works 请求**；③+④ 有新增时 groupB 聚焦文献把新增条目（有 DOI + 仅 W 号 `{DOI:'', openalexID:'W…'}`）写回 `is-referenced-by.data` 并 `updateRefsAndCountCited`，新增被引建空节点回填 openalexID + `md` 补空填充 + 置 `_openalex-queried=true`，`syncCitedOpenalexIds` 联动同步各节点被引条目；⑤ 新增节点先 `prefetchCrossrefBatch` 列表预取再按每批 20 串行 `batchQueryDoi(..., {skipOpenalex:true})` 以 CrossRef 为主完善元数据（**不再对新增节点发起 OpenAlex works/cites 请求**）；⑥ 新增条目计入 `autoUpdatedHistory`（`{DOI, openalexID}` 对象数组，上限 `max(100, 100×距上次更新天数+100)` 整组保留，供「24h 更新」弹层展示）+ 刷新节点数/相关卡片；⑦ **至少一篇聚焦文献成功拉取才推进** **`settings.lastUpdatedTime = now`** **并落盘**（全部失败——断网/服务不可用——不推进，1h 后窗口内自动重试；增量判定与时间推进解耦，避免任务悬挂）；无新增时同样刷新 UI（`updateNodeCount` + `refreshCardsForDoi`），防"2a 补充后左面板/中央图未更新"。整轮在左下角信息栏注册独立任务 `autoUpdate`（检查/批量/完善三阶段进度），与用户续查任务隔离；手动「立即更新」同样推进 `lastUpdatedTime`（下次自动窗口从该时刻起算 ≥23h）。
23. **手机模式判定与整体布局**：`syncMobileMode`（main.js）仅在低频时机（resize 结束 debounce 150ms、`load`、首帧、加载后 250ms）判定一次：基于电脑模式样式（先撤销 `data-mobile` 强制重排）测量 `.topbar-row1` 是否实际换行——取 `.add-group` 与 `.actions` 的水平间距与垂直中心差（垂直差 ≤12px 视为同排），判据 `w > minW + 10`（10px 缓冲吸收亚像素抖动），命中则置 `html[data-mobile="1"]`；加沉降循环（最多 2 轮）保证单次调用状态自洽；`document.fonts.ready` 与 window load 后重算，防止图标/系统字体晚加载导致按钮宽度测量失真。手机模式下工具栏全部按钮只显示图标（`.toolbar-btn .btn-txt{display:none}`）、电脑模式全部图文；左栏「时间排列」与右栏「共引分析」无 JS 折叠/抽屉逻辑，按钮始终显示。
24. **手机模式面板行为**：左右面板宽度 `calc(100vw - 104px)` + `max-width:440px`（两侧各留 52px），聚焦历史面板宽度与左右面板完全一致、高度 `calc(50vh - 120px)`（上边界不高于屏幕一半、底部 108px 避让工具栏，左右面板底部同避让留 8px）；左右面板互斥开合（打开一侧关闭另一侧）、pin 固定状态互斥并记忆恢复——打开非固定面板时关闭固定面板并记忆，关闭非固定面板后重新打开记忆的固定面板；聚焦历史面板头部紧凑化（panel-head 约 30px、pin/collapse 按钮 22×22px），口袋卡片 80×40px 仅显示口袋名与计数（`.pocket-items` 隐藏）；手机模式「聚焦文献」/「选择文献」开关按钮双击抑制（280ms 内两次点击取消 toggle、单击延迟 280ms 执行，`bindToggleBtnDblTap`，touchend 不可靠故基于 pointer 事件合成）。
25. **手机模式手势体系（三阶段整合后）**：手势阈值集中于 `GESTURE` 常量表（LONG_PRESS_MS 500 / MOVE_TOLERANCE 10 / DOUBLE_TAP_GAP_MS 320 / SUPPRESS_DBL_MS 400 / SUPPRESS_CLICK_MS 350 / GHOST_SESSION_EXPIRE_MS 1500 / CTX_SUPPRESS_MS 8000 / CTX_DEBOUNCE_MS 600 / BTN_DBLTAP_MS 280）；双击由 `createDoubleTapDetector` 统一合成、长按会话与幽灵副本由 `createLongPressController` 收敛、源原型解析走 `resolveGhostProto`（差异仅 `opts.pocketDrag` / `opts.enabled`，见 §5.6）。主图与探索图 svg 及其全部子元素 `touch-action:none`（styles.css），常驻 `installGraphTouchGuard` 在 document 捕获阶段对两 svg 区域的 `touchstart`/`touchmove` 直接 `preventDefault`（`capture:true, passive:false`），从第一帧阻断浏览器滚动判定（消除 d3 Intervention 告警）。双击选中节点：由 `pointerdown/move/up/cancel` 合成（两次 pointerup 间隔 <320ms、位移 <10px），保留原生 dblclick + 400ms 抑制窗防双执行，电脑双击后 350ms 点击抑制窗拦全局 click 防面板被误收。**探索图（聚焦历史）**：长按节点 500ms 弹右键菜单（微动不影响长按确认），长按后拖动生成浮动副本入袋（拖动启动时先关闭已弹菜单；副本直径 `(protoR·zoomK + strokeW/2)·2` 与源节点任意缩放下视觉等大），长按会话起点为 svg 冒泡级 `pointerdown`（Edge 仿真 touch 坐标恒 NaN 故用 pointer 坐标）；`long-ghost-armed` 类（svg 全树 `touch-action:none`）+ document 捕获守卫（touch/pointer/mouse 三系 `preventDefault`）阻断画布平移，`touchcancel`/`pointercancel` 不中断会话（ghost 已启动仅收尾），1.5s 超时与全部取消路径均移除武装状态；双击窗口内（<320ms）按下直接放弃长按会话防误弹菜单。**主图**：长按 500ms 弹右键菜单（传 `{pocketDrag:false}`，按住即触发），无附加逻辑、拖动回落 d3 正常行为；右键菜单 `.node-context-menu` z-index 200（styles.css 单一控制，移除 Tailwind `z-50` 防覆盖）。
26. **手机模式时间排列转置**：电脑模式横向年份列（左→右：早→晚，见第 16 条）；手机模式（`isMobileMode()`）整排**逆时针转置 90°**——原横向年份列镜像为纵向行，`rowY = height/2 - (sub - 行带中心)`（早年份在下、晚年份在上），行距 = 原列距 `TIME_ARRANGE_YEAR_GAP=124`；列内槽位（上晚下早）变行内槽位（左晚右早，`x = width/2 + (s - 中位)*TIME_ARRANGE_ROW_GAP`）；**相邻行初始位置不再交错**（取消电脑 stagger），改行内间隔节点上下交替偏移行距 1/8（`TIME_ARRANGE_ROW_OFFSET = round(124/8) = 16`，存 `__yearY = rowY ± 16`、行基准 `__yearRow` 供排序分组）；力约束互换（`forceY` 0 强度 + 取消 center + `forceX(__yearX)` 0.5 软约束槽位 + 连线 0 力），`getFixY` 固定含偏移的行位置（拖拽中 fy 存在不干预）；排序保护走 `applyYearRowClamp`（按 `__yearRow` 分组、按 `__yearX` 排序钳制 x，保证"左晚右早"）；年份轴竖排于图最左端（旋转后原"上方"），`drawYearAxis` 按同公式锚定各行 y、`updateYearAxisPosition` 每 tick 推送 x 至所有节点最左沿 -20；亚列切分公共逻辑 `buildYearSubCols` 两模式共用；行带中心 = 图高中心、槽位中心 = 图宽中心，布局天然居中（`_centerOnce` 直接走图几何中心，不再调 `getTimeArrangeCenterX`）。
27. **OpenCitations 数据源开关**：~~设置面板「使用 OpenCitations 数据源」开关与 `settings.opencitationsEnabled`~~ **已随 OpenCitations 移除（v7）作废**——数据源仅 CrossRef/OpenAlex 双源，无源开关概念（见第 4/6 条）；加载时对旧数据中残留的 `opencitationsEnabled` 设置与 `_opencitation-queried` 节点标记做清理（main.js / persistence.js 兼容处理）。
28. **显示模式手动切换（设置面板三档）**：`settings.displayMode`（`'auto'`/`'desktop'`/`'mobile'`，默认 `'auto'`），旧数据自动补默认值。`applyDisplayMode(mode)` 为确定性生效链路——显式落 `html[data-mobile]`（mobile→设 / desktop→清 / auto→交回 `syncMobileMode`）→ `void offsetHeight` 强制同步重排 → `syncPanelTops` + `updateGraph(currentGroupId)` 重绘当前组（完成后经 `.then` 调 `recenterMainGraph` 以新布局几何中心重新居中）→ rAF 次帧再同步一次（覆盖字体/图标/Tailwind 注入等次帧布局漂移）。`syncMobileMode` 已提升为 main.js 顶层函数：手动分支短路（不参与自动测宽/重判），auto 回退自动判定（实测宽 > `DESKTOP_INPUT_MIN_W=225` + 10 为电脑模式，判据与 `.text-input` 的 `min-width:min(225px,100%)` 同步，改 CSS 需同步改常量）。
29. **紧凑布局（矮窗口自动收纳，电脑模式）**：三面板最小高度 250px；`updateCompactLayout` 用固定几何判定重合——`bottomH=max(50vh,250)`、`bottomTop=vh-108-bottomH`、`topBottom=12+topPanel.offsetHeight`，`bottomTop < topBottom+4` 判定碰撞（不作实物测量防抖动）。进入紧凑：`body.compact-layout` 驱动信息栏 `translateY(calc(100%+24px))` 下折、「24h 更新」按钮由 `moveRecentUpdateBtn` **物理迁移**至右工具栏（appendChild 保留监听）、`#graphToolbar` 沉底、三面板 `bottom:60px` 让位、`.zoom-ctrl` bottom 52px / `#tabBottom` bottom 4px 顺势下移。`autoCollapsedTop` 追踪顶栏自动折叠态，退出紧凑条件自动恢复展开；分叉逻辑：collide 为真且顶栏非**用户手动**折叠 → 进入/保持紧凑，collide 为假才退出（顶栏手动折叠时保持现状尊重用户），判定结果只随窗口高度/顶栏高度变化不随当前状态变化，杜绝"收起后又被自动恢复"的振荡。触发点：resize（先紧凑后面板 top）、load、首帧 rAF、DOMContentLoaded 250ms、`applyDisplayMode`；手动手机模式直接退出。
30. **面板图层高度顺序**：24h 更新面板(`#recentUpdateModal` 130) > 卡片组管理(`#cardEditModal` 125) > 口袋管理(`.pocket-modal` 120) > 下面板(`#bottomPanel` 51) > 顶面板(`#topPanel` 45) > 右面板(44) > 左面板(43) > 工具栏 + 边条 + 下面板展开 bar `#tabBottom` + 主图缩放 `.zoom-ctrl` + 图标题（统一 42） > 底部信息栏(`#infoBar` 41)；右键菜单/拖拽 ghost 200、toast 80、弹层遮罩 60/体 70 不参与排序。同层 z 值按声明顺序：`#tabBottom` 后置声明保证覆盖工具条之上可点击。
31. **左右面板内容分块 + 列表折叠**：详情六块 = ① 标题信息（含复制引用 + 添加 PDF 按钮行）② 摘要 ③ 参考文献 ④ 被引文献 ⑤ 隐藏的参考文献 ⑥ 隐藏的被引文献；⑤⑥ 与 ③④ 样式一致（`panel-block` + `sec-h` + `ul`）。四个文献列表经 `collapsibleListHTML(listKey, itemsHTML, count, limit=3, maxItems)` 输出：**maxItems 新语义（2026-09-08，移除 200 条上限）**——仅当 `maxItems>0` 且 `count>maxItems` 才追加「…共 N 条，仅显示前 M 条」省略提示；传 0/省略 = **展开条数不设上限、无省略提示**（参考文献/被引列表展开后显示全部条目，`buildDeletedListHTML` 顺带修复了该作用域引用未定义 `MAX_LIST_ITEMS` 的 ReferenceError）。条数 >3 时默认折叠（实测全高存 `data-full`、前 3 条 li 底缘存 `data-fold`，设 max-height 折叠），附加浅蓝胶囊 `.fold-more-btn`「▾ 展开全部 (N)」，`initCollapsibleLists(root)` 绑定 click toggle（max-height 切换 + 文案/箭头旋转）；条数 ≤3 不折叠。电脑模式下左面板聚焦文献标题若发生换行（渲染高 > 单行行高）则整段隐藏（`updateLiteratureInfo` 检测 `#leftPanel .panel-head h3`）。**被引列表显示排序（2026-09-08）**：已查询条目保持原序优先展示、未查询（非 `isNodeQueried`）排最后（仅调整显示顺序不改数据源），配合迁移期 `_openalex-queried` 标记补齐（见 §5.8 restoreGlobalData）避免误判条目占满展开窗口。
32. **深浅色主题（CSS 变量语义化 + SVG 运行期桥接）**：`:root` 定义主题语义变量（浅色默认，如 `--bg`/`--stage-bg`/`--stage-bg-cocit`/`--surface*`/`--hair*`/`--track`/`--slider-track`/`--thumb`/`--dashed`/`--mask`/`--bar-bg`/`--halo`/`--node-edge`/`--fade`/`--chip-bg`/`--primary-strong`/`--link-hover`/`--danger-soft`/`--switch-bg`/`--shadow-lg` + `color-scheme:light`），机械替换全部中性硬编码色；**品牌色（primary/secondary/danger/状态绿红）与反白文字保留原值**。文件末尾 `@media (prefers-color-scheme:dark){:root{...}}` 覆盖同一组变量 + `color-scheme:dark` 即自动换肤（深色块另声明输入框 `background:var(--panel)` 与面板一致）。SVG（attr 不接受 var()）：graph.js `nodeEdgeColor()` 运行期读计算样式 `--node-edge`、节点 4 处 stroke 改用它；节点标签/年份轴文字 `class` 化后由 CSS 变量控制 fill/描边并删 attr fill；占位符显式 `color:var(--ink-3)`。年份滑块轨道自绘（`-webkit-appearance:none` + `::-webkit-slider-thumb` 双内核），颜色走 `--slider-track`/`--surface`。替换事故教训：`#fff` 前缀会吞掉 `#fff4f4` 之类后缀，replace_all 后须逐一复核，开关白点还原 `#fff`。
33. **响应式重排 refreshResponsive**：resize（debounce 150ms）与 `orientationchange`（立即 + 350ms 收敛，覆盖 iOS 只发 orientationchange / 旋转后尺寸分批到位）统一入口 = `syncMobileMode`（先确立 data-mobile，消除"按旧模式退出紧凑布局"的转场错位）→ `updateCompactLayout` → `syncPanelTops` → 重读 `#graphSvg` 容器尺寸写入 `card.d3Data.width/height` 并同步 svg attr → `updateGraph(currentGroupId)` 按当前模式重建时间排列布局（`buildYearColumns` + 手机转置/电脑分列分支 + force 覆盖切换，年份轴回位）。闭包记忆上次视口尺寸与模式（`lastViewW/H`、`lastViewMobile`），尺寸或模式任一变化时追加 `settleAndRecenter`——rAF 轮询 `#graphSvg` 尺寸，**连续 2 帧一致视为转场稳定（或 40 帧 ≈670ms 兜底）**后再执行 `updateGraph + recenterMainGraph` 做最终精确校正（转场结束容器尺寸定格在中间值时补最后一次居中；稳定前每次触发重置轮询，连续多次变化合并为一次校正），尺寸/模式未变化不调度（不打断用户手动平移）。手动显示模式分支对旋转同样生效。
34. **卸载同步冲刷防快速刷新丢数据**：`flushOnUnload`（persistence.js）监听 `beforeunload`/`pagehide`/`visibilitychange(hidden)`，存在脏域时先对 meta/settings 两个 localStorage 域**同步**执行 `flushDomain`（LocalBackend 的 putAll/diffWrite 函数体内同步 setItem、调用返回前已落盘，等不及 promise 链），再尽力 `runFlush()` 冲刷 IndexedDB 域（强刷场景可能来不及，属尽力而为）。背景事故链：localStorage 写盘是 800ms 防抖 + 5s 兜底，快速连刷时定时器未触发 → localStorage 仍为旧值（口袋只剩默认 id=1 空袋）→ 重载时按 pocketId 清理孤儿共引卡 → 共引图连带消失。修复后快速连刷不丢口袋/最近状态。
35. **共引图恢复顺序与孤儿收敛**：恢复流程中 `data.uiState.cocitationPockets` 必须在卡片筛选重算**之前**恢复——`cocitationRuleFilter` 开头懒同步 `card.sources = [...pocket.nodes]`，若口袋仍是初始占位（id=1 空袋）会把 pocketId=1 的共引卡同步成空源、其余共引卡在孤儿清理中被剔除，导致刷新后无图/空图；加载末尾按口袋 id 集合收敛孤儿共引卡（`pocketId` 不在集合中的共引卡直接剔除并收敛 `currentGroupId`）。删除口袋时同步删除绑定共引卡（`findCocitationCardIndexForPocket` + `deleteCardAt`），杜绝孤儿卡。
36. **主图双向居中与重新居中**：`recenterMainGraph(cardId)` 非时间排列以图几何中心 `(w/2, h/2)` 调 `resetToCenter` 复位并保持当前缩放；时间排列直接返回（由 updateGraph 内部 `centerTimeArrange` 双向居中，避免双动画叠加）。旋转 / 显示模式切换路径（`refreshResponsive`、`applyDisplayMode`、`settleAndRecenter`）均**等待** `updateGraph(...).then(...)` 布局重建完成后才调用居中，避免基于重排前旧布局执行（`updateGraph` 为 async——开头 `await ensureD3Loaded()`，此前缺陷为同步调用导致旋转/切模式后视图漂移，只能等力导向心缓慢收拢）。`centerTimeArrange` 居中调用位于 updateGraph 时间排列分支公共区（手机 / 电脑两分支之外），修复"时间排列 + 手机模式"路径无居中者的漏洞——横屏电脑时间排列旋转为竖屏手机后视图停在旧平移量。
37. **上面板 DOI 输入框（普通文本输入 + 触屏长按适配）**：index.html `#doiInput` 为原生 `<input type="text" class="text-input">`，显式 `spellcheck=false` + `autocomplete/autocorrect/autocapitalize="off"`（输入定位为 DOI，屏蔽原生联想 / 首字母大写干扰）。styles.css `.text-input` 需主动放行全局手势策略 `body{touch-action:manipulation}`：`touch-action:auto` 恢复原生长按语义；`-webkit-touch-callout:default` 放行系统"选择 / 粘贴"菜单；`-webkit-user-select:auto;user-select:auto` 维持编辑控件语义（**勿用 `text`**——部分内核把可编辑 input 按静态文本处理，长按进入"朗读所选内容"而非编辑菜单）；`-webkit-text-security:none;text-security:none` 显式排除密码掩码，防安卓 / iOS 启发式把空字段误判为密码框（密码框长按禁止复制，只余"朗读"）。桌面端行为不变。
38. **内嵌 SVG favicon（消除 /favicon.ico 404）**：index.html `<head>` 声明 `<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,...">`——内嵌品牌蓝圆角底 + 三节点连线（复用顶部 logo），data-URI 方式零额外文件、构建产物零依赖；声明后浏览器不再请求默认路径 `/favicon.ico`（线上控制台 404 噪音消除）。`obfuscate.js` 改写 index.html 时原样保留该 link（dist/index.html 同步）。
39. **节点大小「热度-经典性」文献重要性评分**（graph.js `significanceScore` / `gammaToValue` / `suppressionToValue`）：`S = H^γ·P^(1−γ) / (1 + A·s(t))`。其中热度 `H = C·β·e^(−βT)/(1−e^(−βT))`（β=0.10 累积饱和速率，T=年龄最小 0.1 年、无出版年按 50 年（T=50），2026-09-09 起原 0.5/0.5 调整），经典性 `P = C / T^α`（α=0.7 年龄-被引幂律指数）；`C` = 被引数（OpenAlex 权威 `cited-by-count-from-openalex` 口径、**下限 1**：缺失/为 0 均按 1 进入评分，2026-09-09 起移除 C=0 的提前返回 0），`R` = 参考文献条数（**引用数组长度 `reference` + `hidden-reference` 合计**，不再依赖 `refCount` 计数字段），γ = `gammaToValue(settings.significanceGamma)`（0=0.25 经典优先 / 50=0.55 均衡 / 100=0.85 热点优先）。**综述抑制（v8，2026-09-08 从 log1p 幂惩罚改为 Hermite 平滑阶跃）**：`A = suppressionToValue(settings.suppressStrength)`（最大惩罚增量：0=温和 0.5 / 50=标准 1.0 / 100=强力 3.0）；惩罚 `1 + A·s(t)`，其中 `t = clamp((effR − 90)/20, 0, 1)`、`s(t) = t²(3−2t)`、`effR = R>0 ? R : 100`（R=0 多为数据缺失，按 100 落在过渡带拐点惩罚=1+A/2，避免缺数据节点被当作"无综述特征"意外豁免）。过渡带 [90,110]（拐点恰在 R=100），带外精确平台——R≤90 完全不受影响、R≥110 满额抑制并保持到 >200；全程仅 clamp + 4 次乘法无对数/指数。惩罚**全额作用于最终 S**（不被 γ 稀释）：旧 log1p 幂惩罚（R=30 也被÷8、档位差异肉眼不可见）废除；满额缩小幅度温和 1.5× / 标准 2× / 强力 4×。最终节点分值 = `settings.logScore ? Math.log1p(S)（平衡，默认） : S（突出）`。
40. **计数「不依赖计数字段、即时取自数组」+ 被引列表查全**（2026-09-07，2026-09-08 口径收口）：全库带 `refCount` 的为 0 的根因=续查被引路径 OpenAlex `CITED_SELECT` 白名单缺 `referenced_works_count`。修复决策=**不新增/不依赖计数字段**（`refCount`/`citedCount` 写入已移除），计数值即时取自节点本地数组：**引用数** = `reference.length + hidden-reference.length`（图评分 `R`），**被引数** 2026-09-08 起不再取数组长度——展示/节点尺寸唯一口径 = OpenAlex 权威字段 `cited-by-count-from-openalex`（缺失返回 0，`getNodeSizeValue` **无兜底**、不回退数组长度/图内计数 `withinLibCount`，见第 3 条）。同时**被引查全**：删除 `MAX_CITED_TO_QUERY=200` 截断常量——OpenAlex cites 于 2026-09-07 起的 `fetchOpenalexCitedDois`（原 `fetchOpenalexCitedByPages`）改为 `while(true)` 游标分页直至 `next_cursor` 耗尽（**每页 100**）；被引续查按量分次（≤`maxQueryRefs` 默认 100），未查完保留在未查询名单逐轮再续。代价：高被引热点文献（万级）续查页数多、建空白节点量上升，属"查全"语义预期。
41. **评分设置默认值（标准/均衡/平衡）+ 旧数据一次性强制迁移**（2026-09-07）：`DEFAULT_SETTINGS` 三档评分默认 `significanceGamma=50`（均衡）、`suppressStrength=50`（标准）、`logScore=true`（平衡）。`loadSettings` 检测到存储无 `settingsVersion` 标记（v1 旧版）或版本 `<3`（v2 曾迁移为强力/热点优先）时**强制覆盖**三字段为新默认（50/50/true）、写 `settingsVersion=3` 并立即 `localStorage.setItem` 落盘（防刷新丢失）；此后标记存在不再触发，用户后续手动选择获尊重。key 与 persistence.js `PERSISTENCE_SETTINGS_KEY` 同为 `citation-graph-settings`，迁移后 loadAll 读已迁移值不回滚；面板控件初始化（main.js applySettingsToForm）从 settings 回填自动显示新默认。
42. **OpenCitations 分块刷新（每 10 篇刷新主图）**（2026-09-08 引入，**v7 随 OpenCitations 移除作废**）：query.js 模块级 `ocChunkSinceRefresh` 计数器 + `bumpOpenCitationsRefresh()` 已删除——主查/续查/自动更新统一改走任务队列与**兜底置 `_openalex-queried=true` 的同批收尾**（cites 全量同步覆盖元数据），不再按固定篇数分块刷新主图。
43. **节点显示评分数值（R/C/S 行）**（2026-09-08）：`DEFAULT_SETTINGS.nodeMetric = false` 默认关闭。主图 `updateLabels(svg, nodes, sizeScale, showMetric)` 在标题下方追加 `.node-metric` 行 `R{引用数} C{被引数} S{分数}`——来自 `buildGraphData` 为节点设置的 `refCount`（`reference`+`hidden-reference` 数组长度）、`citCount`（OpenAlex 权威 `cited-by-count-from-openalex`，缺失 null 渲染 `-`）、`score`（`significanceScore` 原始分值，S≥100 取整、否则 1 位小数）；`showMetric = !!(settings && settings.nodeMetric)`（graph.js 主图调用处），探索图不显示。设置面板「节点显示评分数值」开关（main.js `nodeMetricCheckbox`）change 事件写入 settings → `saveSettings` → 即时 `updateGraph` 重绘。
44. **节点颜色按时间范围取值（主图=筛选条区间·存在年份下标域 / 探索图=节点最大最小年份）**（2026-09-07）：配色沿用 `d3.interpolateBlues` 蓝渐变。主图 `updateGraph`：颜色域统一取年份筛选条（`#yearFrom/#yearTo` 滑块）吸附后的真实年份区间 `normalizeYearRange(card.timeBarPosition)` 的 `[lo,hi]`（与 `dateFilter` 过滤区间一致）；**取色按「区间内实际存在年份」的下标域**——收集区间内去重升序年份 `rangeYears`，节点取色 `t = nearestYearIndex(rangeYears, d.year)/max(1,len-1)`，经 **浅色端加深** `tColor = 0.25 + 0.75*t`（色带自蓝渐变 1/4 处起步、最浅 1/4 作废；`spanY = hi-lo || 1` 防单年除零）折算回区间真实年份 `colorScale(lo + spanY·tColor)` 喂色带——颜色在存在的年份间均分、同年份同色、稀疏年份拉开色差，时间排列与普通模式共用同一色域；区间内无有效年份时兜底退化为真实年份线性取色。滑块收缩/扩展时端点色随之移动。聚焦历史图 `buildExploreGraph`：颜色域取图内节点实际 `[minYear, maxYear]`（`d3.extent` 过滤无年份节点；全部同年时 `cHi=cLo+1` 防色域退化），节点按真实年份线性取色（未做浅端加深），不受主图筛选条影响。`buildScales` 的 `colorScale` 追加 `.clamp(true)` 防节点年份略超色域时插值越界；两图的焦点/共引高亮（`#165DFF`）与无年份灰色分支保留不变。`nearestYearIndex` 函数服务取色吸附与滑块/时间轴吸附。
45. **节点大小映射收紧 + 碰撞半径固定 + 时间排列间距 ×0.75**（2026-09-08，三图共用 `buildScales`）：`sizeScale` 的 domain 由 `[0, 图内最大citations]` 改为 **[图内最小citations, 图内最大citations]**、range 由 [15,60] 改为 **[15,40]**（映射输入仍为分值的 0.5 次方，`citations` 见第 39 条）；退化兜底（`maxScore <= minScore`：全图等值/空图，domain 宽度为 0 → d3 线性映射输出 NaN）→ domain 退回 `[0, Math.max(minScore + 1, 1)]` 保证宽度 ≥1（用户指定：按 0 起算、等值节点统一最小半径）。效果：节点大小在图内实际分值区间铺满 [15,40]、中段对比更明显（不再被"0 ~ 最大值"拉宽导致小节点挤成一片）。**`forceCollide` 碰撞半径固定 60**（= 最大渲染半径，不重叠）：创建处 `radius(30)`→`radius(60)`，`updateGraph`/`buildExploreGraph` 末尾按 `sizeScale(d.citations)` 动态覆盖的块（含 `collisionForce` 局部变量）已整体删除。**时间排列行/列间距缩小 0.75**：`TIME_ARRANGE_YEAR_GAP`（列距）165→**124**、`TIME_ARRANGE_ROW_GAP`（行距）135→**101**（此前两值是为适配半径上限 60 等比放大的，半径上限回落 40 后收紧；列距/行距仍 > 40+40 保证不重叠）、`TIME_ARRANGE_MARGIN`=90 保持不变（仅缩减行/列间距）、`TIME_ARRANGE_ROW_OFFSET` 仍按 `round(YEAR_GAP/8)` 派生（21→16），见第 16/26 条。
46. **导入按数据版本判断 + 完成后重载**（2026-09-08）：导出 `saveData` 顶层新增 `dataUpgradeVersion`（读 `localStorage[_dataUpgradeVersion]` | 0，与导出格式 `version:'2.0'` 区分）；导入 `importData` 读 JSON 的 `dataUpgradeVersion`，**number 且 ≥ `DATA_UPGRADE_LATEST` 时跳过升级**（数据即最新版导出的完整数据，无需在线回补/重查，Logger 提示），旧 JSON 无该字段/版本更旧仍 `runDataUpgradeIfNeeded(true)` 完整升级（兼容历史导出文件）；随后 `Persistence.flush` 冲刷落盘（persistence 有 800ms 防抖，直接刷新可能丢数据）再 **500ms `location.reload`**——升级成功路径内部自带 500ms reload，先触发的刷新会打断后一个（无副作用），升级失败路径此前不重载、本逻辑使其重载后按幂等自动重试。相关见 §5.8 `saveData`/`importData`/`runDataUpgradeIfNeeded` 行。
47. **cites select 补 cited_by_count + 数据升级版本 9 + AUTHORITY_KEYS 修正 + md 填充 0 值误判修复**（2026-09-08，四项联动）：① `fetchOpenalexCitedByPages` 的 `CITED_SELECT` 末尾追加 `,cited_by_count`——cites 响应此前不携带被引节点的被引数，`normalizeOpenAlexWork` 映射出 `null` → md 填充写入被引节点的 `cited-by-count-from-openalex` 恒为 `null`；补入后 cites 响应直接携带，md 填充写入有效数字。② `DATA_UPGRADE_LATEST` 8→**9**——修复前已升级到 8 的用户，其续查被引发现的节点仍带 `null`（版本号定格 8 不重跑）；Phase 0 判定 `typeof !== 'number'` 同时捕获 `undefined`（更早旧数据）和 `null`（`typeof null === 'object'` ≠ `'number'`），提升版本号后重跑一次批量回补，幂等安全。③ `AUTHORITY_KEYS`（task-queue.js `mergeWorkIntoNode`）移除 `cited-by-count-from-openalex`——works 的 `cited_by_count` 是静态快照（滞后），不应覆写 cites 实时回写的更准确值；改为仅补缺（与 `mergeSchema` 语义一致），cites 有独立回写路径不需 works 覆盖。④ md 填充判空 `!cur` 改为 `cur == null || cur === ''`（task-queue.js + query.js 两处）——`!0` 为 `true` 导致被引数 `0`（有效值，零被引文献）被误判为空值被 md 的 `null` 覆盖；修正后 `0` 不再被误覆盖。
48. **评分年龄与被引数下限调整**（2026-09-09，graph.js `significanceScore` 两处，见第 39 条）：① 年龄 `T = Math.max(0.1, (year > 0 ? currentYear - year : 50))`——最小年龄 0.5→0.1（当年/近未来年份文献 T 更小 → e^(−βT) 更接近 1 → 热度 H 极值提升；β=0.1 时 T=0.1 → e^(−0.01)≈0.99，H 接近饱和），**无年份文献由 T=0.5 改为 T=50**——此前无年份节点被当"刚发表"（H 巨大、评分虚高），现按 50 年前成熟文献计（e^(−βT)≈e^(−5)≈0.0067，P=C/50^0.7 同步回落，评分趋于保守）。② `C = Math.max(1, citRaw || 0)` 并**删除 `if (!(C > 0)) return 0;` 提前返回**——被引数缺失(null)/为 0 的节点由「S=0、节点极小不可见」改为按 C=1 进入完整评分（H 取基础热度），零被引文献获得有意义的显示大小。T 是 `significanceScore` 唯一时间输入（同时作用于 H 与 P），全局无其它年龄计算点。

***

## 10. 项目运行方式

### 10.1 方式一：本地静态服务器（推荐）

* **Windows**：双击 `start_server.bat`（自动释放 7852 端口、查找 Python、启动并打开浏览器）。

* **手动**（项目根目录，任选其一）：

```bash
python proxy-server.py 7852        # 项目自带服务器
python -m http.server 7852         # 或 Python 自带服务器
npx http-server -p 7852            # 或 Node 临时 http-server
```

* 浏览器访问 \*\*<http://localhost:7852**。>

### 10.2 方式二：直接打开 `index.html`

可双击打开，但 `file://` 下 IndexedDB 持久化、剪贴板复制等功能可能异常（页面顶部显示黄色横幅提示）。

### 10.3 运行前置条件

* 现代浏览器（Chrome/Edge/Firefox/Safari 新版），需支持 `fetch`、`Map`、`IndexedDB`、`Clipboard API`、`Blob`、`URL.createObjectURL`。

* 可访问外网（Tailwind/D3 等 CDN 及 CrossRef/OpenAlex 两个文献 API）。

* 无需 npm install、无构建步骤。

### 10.4 数据导出 / 导入 / 清空

* 顶部"设置"弹窗 → "数据管理"区：保存数据（导出 JSON，顶层含 `dataUpgradeVersion` 数据版本字段）、导入数据（恢复；**已为当前数据版本则跳过在线升级**，完成**自动重载页面**）、清空数据（删除 IndexedDB + localStorage 全部数据，不可恢复）。

***

## 11. 限制与注意事项

* **CDN 依赖**：Tailwind（首屏）、D3（首次渲染图时按需加载）均来自 CDN，离线或内网环境无法加载；`npx http-server` 会临时下载依赖（非项目依赖）。

* **被引查全分次**：被引列表**全量查询**（OpenAlex cites 游标直至耗尽，无 200 条上限）；「续查被引」单次最多查 `maxQueryRefs`（默认 100，设置 1–1000），未查完保留在未查询名单、再点继续下一批。

* **API 配额**：OpenAlex mailto 可提升调用额度；内置限速器避免触发速率限制。

* **数据隐私**：所有数据仅存本地浏览器；对外仅访问 CrossRef/OpenAlex 两个文献 API，不含任何大模型接口。

* **文档一致性**：本 Wiki 依据当前仓库源码（全屏引用关系图 + 悬浮面板布局）编写；若未来进行 UI 布局调整，需同步更新 §3、§5.7、§5.8、§5.9 等章节。

## 12. 构建工具：obfuscate.js（开发期，可选）

**用途**：为对外分发而生成「合并 + 混淆」产物 `dist/`；开发源码 `src/` 始终不受影响，日常运行无需构建。

**运行**：项目根执行 `npm.cmd install`（首次，本机 PowerShell 执行策略禁用 `.ps1`，须用 npm.cmd 而非 npm）→ `node obfuscate.js`。可重复运行重新构建。

**流程**：按 index.html 加载顺序合并 **10 个**源文件（utils → persistence → state → data-sources → task-queue → query → graph → cards → main → trace，以 `;\n` 分隔防尾注释穿透吞代码）→ `javascript-obfuscator` 混淆 → 产出 `dist/`（index.html 改写：10 个 `<script src="src/js/*.js">` 收敛为单个 `app.js`、`src/css/styles.css` 引用改为 `css/styles.css` 并拷贝；CDN 引用与脚本位置 `</body>` 前保持）→ `node --check` 对产物语法自检，并校验 dist/index.html 无 `src/js` 残留。

**保守混淆配置（可用性优先）**：`renameGlobals:false`（window 全局函数跨文件互调与 trace.js 按函数名白名单扫描依赖）、`renameProperties:false` + `transformObjectKeys:false`（业务数据键如 `is-referenced-by` / `_hidden` 不可动）、`disableConsoleOutput:false`（Logger/console 调试依赖）、`stringArrayThreshold:0.5`、关闭 controlFlowFlattening / deadCodeInjection / selfDefending。

**依赖**：devDependency `javascript-obfuscator@^4.1.1`（package.json，`private:true`；仅构建期安装，不随 dist 分发）。

**实测**：合并 ~458KB → 混淆 ~379KB（约 1.8s），`node --check` 通过。

**边界**（向使用者说明的前端保护本质）：浏览器必须下载并执行 JS，混淆只能提高阅读难度、不能真正加密；高级逆向（renameProperties 等更强选项）已被默认关闭以保护运行时可用性。真正需要防篡改/防盗用时需后端化。

## 13. 用户交互架构（跨端统一）

### 13.1 设计原则

* **跨端统一**：鼠标走浏览器原生事件（dblclick / contextmenu / click），触摸与笔由合成检测器接管（PointerEvent / TouchEvent + 捕获层）。桌面、触屏真机、仿真器、鸿蒙/WebView 容器行为一致。
* **两级事件防线**：所有容易互相打架的手势都经 **document/window 捕获阶段**（`capture:true`）拦截或引导，避免冒泡到全局自动折叠 / d3.zoom / d3-drag 造成面板误收起、画布被拖走。
* **touchstart 绝不 preventDefault**：触摸流下一旦 preventDefault touchstart 会抑制 click 合成，导致面板自动折叠、节点选中、双击合成等 click 系交互全部失效；只允许对 `touchmove` 做 `preventDefault`（阻断滚动判定）。
* **图内 touchmove 由常驻保护层兜底**（graph.js 顶部 IIFE `guardTap`）：`document capture:true, passive:false` 对命中 `#graphSvg` 的 `touchmove` 直接 `preventDefault`，从第一帧阻断浏览器把手势判为滚动。
* 全部手势阈值集中在 `GESTURE` 常量（graph.js L24-34），禁止在回调中散落魔数。

### 13.2 全局手势常量 GESTURE

| 常量 | 值 | 语义 |
|---|---|---|
| LONG_PRESS_MS | 500 | 长按确认阈值（按住达阈值即弹菜单 / 武装捕获层） |
| MOVE_TOLERANCE | 10 | 微动判定 px：轻点/长按的位移容差，超出视为拖拽进入 ghost |
| DOUBLE_TAP_GAP_MS | 320 | 双击合成：两次轻点最大间隔 |
| SUPPRESS_DBL_MS | 600 | 合成双击后屏蔽原生 dblclick 的窗口（鸿蒙/WebView 合成 dblclick 迟达，须加宽） |
| SUPPRESS_CLICK_MS | 350 | 合成双击后屏蔽 click2 冒泡到全局折叠的窗口（main.js 捕获层读取） |
| GHOST_SESSION_EXPIRE_MS | 1500 | 长按会话兜底清理：touchcancel 后无移动也无收尾的最长存活 |
| CTX_SUPPRESS_MS | 8000 | 合成长按菜单后抑制浏览器派生原生 contextmenu 的时间窗 |
| CTX_DEBOUNCE_MS | 600 | 合成长按菜单后 600ms 内忽略原生 contextmenu（Android 双触发） |
| BTN_DBLTAP_MS | 280 | 触屏面板开关按钮：两次快速点击视为双击取消的窗口 |

### 13.3 双击合成体系（createDoubleTapDetector，graph.js L44）

* **背景**：触屏/仿真下原生 dblclick 不可靠（iOS Safari 不派发；Chromium 触摸仿真合成依赖双击缩放判定），用 `pointerdown/up` 统计两次轻点合成双击；鼠标流一律跳过、交回原生 dblclick。
* **触发条件**：两次轻点间隔 < `DOUBLE_TAP_GAP_MS`(320) 且两次均未位移超 `MOVE_TOLERANCE`(10)；pointercancel 或命中失败重置计数；消费后清空防三重连击配对。
* **抑制窗双写**：合成双击生效时写
  * `suppressDblUntil = now + SUPPRESS_DBL_MS(600)`：`consumeSuppressedDblclick()` 吞掉随后迟到的仿真原生 dblclick，防双触发；**坐标校验**——窗口加宽后为防误吞"窗口边的另一次真实双击"，只吞落在合成点 ±`2×MOVE_TOLERANCE` 内的 dblclick（坐标缺失时退化为纯时间窗）。
  * `window.__suppressClickUntil = now + SUPPRESS_CLICK_MS(350)`：main.js 的 window 捕获层在窗口期内对命中 `#graphSvg` 的 click `stopPropagation + preventDefault`，防 click2 冒泡把刚展开的右面板又折叠掉。
* **复用点**：节点双击（updateNodes，写抑制窗）、SVG 空白双击取消选中（createCardSvg，`writeProtection:false` 不写抑制窗，幂等）、卡片组管理条目连点（bindCardEditDblTap，切换聚焦卡片组）。
* **实例挂载**：节点场景的检测器实例挂在 svg 节点上（`svgEl.__dblTapCtrl`）——circle 级回调仅在 enter 绑定一次，实例地址必须稳定，重绘不重建。

### 13.4 长按体系（createLongPressController，graph.js L139）

* **职责**：收敛触屏/笔「长按 → 弹右键菜单 →（探索图）长按后拖动 = 浮动副本入袋」的全部逻辑：会话状态机（起点 pointerdown / 确认 / 微动判定 / 过期兜底）、滚动守卫、document 捕获层、幽灵副本触发、contextmenu 去重与抑制、多路径收尾。
* **差异化配置**：仅 `opts.enabled`（是否启用）与 `opts.pocketDrag`（确认后是否武装捕获层并生成浮动副本）两头开关——
  * 主图：`enabled:true, pocketDrag:false` → 长按仅弹菜单，松手无附加逻辑，拖动回落到 d3 正常行为；
  * 探索图（聚焦历史图）：`enabled:true, pocketDrag:true` → 确认后注册捕获层 + 长按后拖动生成浮动副本入袋。
* **滚动守卫（scroll-guard）**：`touchstart` 绝不 preventDefault；仅对 touchmove 在 `#exploreSvg` 区域 `preventDefault`（`passive:false`）加重保险。
* **document 捕获层（长按确认后武装，`long-ghost-armed` class 令 svg 树 `touch-action:none`）**：capture 阶段监听 touchstart/touchmove/touchend/touchcancel/pointermove/pointerup/pointercancel/mousedown/mousemove/mouseup（按指针类型只启用对应分支），整个接触周期内拦截该手势的全部事件流，使长按后拖动完整由浮动副本接管，画布/节点不再跟随。
* **会话兜底**：1.5s（`GHOST_SESSION_EXPIRE_MS`）无移动也无收尾则清理；touchcancel/pointercancel 不中断会话，保留状态继续拖动。
* **原生 contextmenu 治理**：合成长按菜单后 8s 内抑制浏览器长按派生的原生 contextmenu（`suppressNativeCtx` 一次性吞掉），600ms 去重窗挡 Android 双触发（`lastSyntheticCtx`），超窗自动过期避免吞掉后续真实右键。
* **实例挂载与重绘**：控制器实例挂 svg（`svgEl.__lastLongPressCtrl`），circle 级回调经 `currentLongPress()` 动态获取当前实例（enter 只绑定一次，防闭包地址陈旧）；重绘前 `reset()` 上一实例，清理残留捕获层 / 滚动守卫 / 武装 class。

### 13.5 幽灵副本（ctrl+拖动 与 长按+拖动 汇流）

* **resolveGhostProto（graph.js L111）**：从命中元素（circle，或 ctrl+拖动的 label text）解析源节点样式原型（r/fill），结合当前 `d3.zoomTransform().k` 与 `stroke-width` 计算副本参数；桌面 ctrl+拖动（bindPocketDragToSvg）与触屏长按后拖动共用，消除两套内联原型解析。
* **startPocketGhost（graph.js L2889）**：副本直径 `(protoR·zoomK + strokeW/2)·2`，保证浮动副本与缩放后的源节点视觉一致（含描边外扩）。
* 主图默认不启用长按拖动；如需复用探索图逻辑，将主图 `touchOpts.pocketDrag` 置 true 即可（兼容性已具备，属刻意不启用）。

### 13.6 全局点击自动折叠治理（main.js L1328-1362，两级防线）

* **window 捕获层**：`__suppressClickUntil` 窗口期内命中 `#graphSvg` 的 click → `stopPropagation + preventDefault`（防双击合成的 click2 收起刚展开面板）。
* **document 冒泡层**（常规折叠决策）：
  1. 弹层内一律不折叠：`#pocketModal, #cardEditModal, #recentUpdateModal` 内部点击 return；
  2. 弹层外点击：仅关闭对应弹层（口袋弹层点击口袋条 `#pocketStrip` 由卡片自身切换不关闭）、不折叠面板；
  3. 白名单不折叠：`#topPanel #leftPanel #rightPanel #bottomPanel #settingsModal #leftBar #rightBar .tab #graphToolbar .zoom-ctrl .pdf-menu .node-context-menu`；
  4. 未钉住（body 无 `pinned-*` class）才依次关闭左/右/下面板。
* **右键菜单层级**：`.node-context-menu` z-index 200（高于所有面板/弹层），列于折叠白名单，避免弹菜单即收面板。

### 13.7 面板开合交互

* **左右互斥 + 固定记忆**（手机模式）：`setPanelPref / applyPanelExclusiveOpen / applyPanelPref`——打开一侧关闭另一侧；打开非固定面板时关闭固定面板并记忆，关闭后恢复记忆的固定面板；设为固定清除另一侧固定状态与记忆（`togglePin`）。
* **触屏开关按钮双击抑制**：`bindToggleBtnDblTap(btn, fn)`（main.js L379）——两次快速点击间隔 < `GESTURE.BTN_DBLTAP_MS`(280) 时取消 toggle（防双指/连点误关面板）；仅粗指针（coarse）设备启用，鼠标走原生 click。
* 折叠/展开/固定状态统一由 `applyPanelPref(cardId)` 按卡片应用；`syncPanelTops` 保证左右面板 top 随上面板尺寸同步。

### 13.8 卡片组管理弹层交互（cards.js）

* **拖动排序（handle 限定，跨端）**：`onCardEditPointerDown → bindCardEditDrag`——pointer 事件流（pointerdown/pointermove/pointerup/pointercancel，鼠标与触屏统一）；仅点中行内 ☰ handle（`.card-edit-handle`，`touch-action:none`）发起拖拽，点行其它区域走双击跳转 / 复选框删除；触屏指针偏移逐项换位。
* **双击 / 触屏连点跳转**：`bindCardEditDblTap(body)` 复用 `createDoubleTapDetector`——触屏快速连点条目行触发 `jumpToCardGroup(row)`（切换到该卡片组并关闭弹层）；鼠标仍走原生 dblclick；合成双击后的迟到原生 dblclick / click2 分别由 `consumeSuppressedDblclick` / window 捕获层吞掉，不重复跳转、不误折叠。

### 13.9 设置弹层与支持我（index.html / main.js）

* `openSettingsModal / closeSettingsModal` 控制 `.modal-mask`（z-index 60）显隐；邮箱输入框 `type=text + inputmode=email`、无 pattern/title，输入全程零打扰——`bindMailtoSave`：`input/change` 静默保存（非法/中间态直接放弃不提示不落盘），`blur` 失焦才校验，非法或命中 `BLOCKED_MAILTOS` 禁用名单弹一次 toast。
* **支持我栏**常驻显示（无折叠），内含「赞赏码」条目（`.field` 行样式，与设置面板其它行一致）；单击 `openSupportLightbox` 打开 `.lightbox-mask`（z-index 90 > 模态框 60）全屏放大显示 `QR.jpg`，点击遮罩 `closeSupportLightbox` 收起（`.open` class 切换）。

### 13.10 响应式布局与居中交互（联动）

* `refreshResponsive`（main.js L1405）：先 `syncMobileMode()` 确立显示模式 → `updateCompactLayout` + `syncPanelTops` → 尺寸/模式变化后 `updateGraph(currentGroupId)` 并 `settleAndRecenter` 轮询布局稳定后再精确居中。
* `settleAndRecenter`：rAF 轮询 `#graphSvg` 尺寸，连续 2 帧一致（或 40 帧 ≈670ms 兜底）视为转场稳定，`updateGraph().then(() => recenterMainGraph())` 做最终校正，避免 async 竞态下基于旧布局居中。
* 居中：时间排列 `centerTimeArrange`（graph.js L2267）双向居中——电脑列布局水平取列槽中心 `getTimeArrangeCenterX`、手机转置行布局取 `w/2`，垂直统一 `h/2`；非时间排列 `recenterMainGraph`（L2289）以图几何中心 `resetToCenter` 复位；时间排列分支由 updateGraph 内部自动居中，recenterMainGraph 内部跳过防双动画。


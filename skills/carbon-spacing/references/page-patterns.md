# IBM Carbon v11 · 典型页面架构与混搭配方手册

> **依据标注**：`[官方明文]`（IBM Carbon 2x Grid Guidelines / Style Models / Patterns 规定）、`[示例归纳]`（将 Carbon v11 规则综合落地到 5 类真实企业级页面的完整配方）、`[Web 适配建议]`（宽窄屏响应式降级与前端实现要点）。
> **通用前提**：所有页面统一引用 [resources/tokens.css](../resources/tokens.css) 中的 `--cds-*` 变量，严守 `0px` 直角、无阴影分层、文字永不入槽原则。

---

## 模式一：云资源监控与运维控制台（Console & Observability）

> **核心选型**：`Product & Docs Style Model`（或超宽监控屏切 `High-density`）+ `White` / `Gray 100` 双主题支持 + **黑壳 Header + Left-Nav Grid Influencer + 三类 Gutter 全混搭（Condensed + Wide + Narrow）** `[官方明文 + 示例归纳]`。

### 宽屏线框（`xlg 1312px`，16 列 2x Grid，Left-Nav 256px 展开）
```text
+======================================================================================+
| [48px #161616 UI Shell Header]  IBM Cloud  /  Kubernetes Service        [?][Bell][U] |
+---------------+----------------------------------------------------------------------+
| [256px Left   |  [Leadspace: #FFFFFF / g100 #161616, Padding-bottom: $spacing-07]   |
|  SideNav      |  Breadcrumb (12px)                                                   |
|  Grid         |  prod-eu-central-01 (IBM Plex Sans Light 300, 32px)   [+ Create CTA] |
|  Influencer]  +----------------------------------------------------------------------+
|               |  [Subgrid A: Condensed 1px Gutter + 1px $border-subtle, 4x4 cols]    |
| | Overview    |  +--------------+ +--------------+ +--------------+ +--------------+ |
| > Clusters  < |  | CPU Usage    | | Memory Alloc | | Active Pods  | | Alerts (24h) | |
|   Nodes       |  | 68.4%  Mono  | | 412 / 512 GB | | 1,248 / 1300 | | 02  Red 60   | |
|   Workloads   |  +--------------+ +--------------+ +--------------+ +--------------+ |
|   Storage     |                                                                      |
|   IAM Access  |  [Subgrid B: Wide 32px Gutter (强制) — 筛选与时段表单, 16 cols]       |
|               |  Region [Dropdown 40px]     Namespace [Dropdown]     Range [Select]  |
|               |  ______________________     ____________________     ______________  |
|               |                                                                      |
|               |  [Subgrid C: Narrow 16px Gutter — 仅外壳外挂 16px, 文字严格齐列]       |
|               |  +------------------------------------------+ +--------------------+ |
|               |  | Node Health Data Table (10 cols, md 40px)| | Live Events (6col) | |
|               |  | [Toolbar: Search | Filter | Refresh]     | | 16:04 pod-a Ready  | |
|               |  | [] Node ID     Status   CPU    Latency   | | 16:02 node-3 Warn  | |
|               |  | [] wk-eu-01    Active   42%    11ms      | | (IBM Plex Mono)    | |
|               |  +------------------------------------------+ +--------------------+ |
+---------------+----------------------------------------------------------------------+
```

### 窄屏降级线框（`sm 320px`，4 列，Margin `0px`）
```text
+----------------------------------+
| [=] Kubernetes Service   [Bell]  |  <- 48px #161616; Left-Nav 收为 Floating 抽屉
+----------------------------------+
| prod-eu-central-01 (28px)        |  <- 断点显式跳档: 区段间距 $spacing-07 -> $spacing-05
| [+ Create cluster (全宽 48px)]   |
+----------------------------------+
| +--------------+ +-------------+ |  <- Condensed 1px 磁贴重排为 2x2 (每块 2 列)
| | CPU 68.4%    | | Mem 412 GB  | |
| +--------------+ +-------------+ |
| +--------------+ +-------------+ |
| | Pods 1,248   | | Alerts 02   | |
| +--------------+ +-------------+ |
+----------------------------------+
| Region [Dropdown 全宽 4 cols]    |  <- Wide 表单转为单列堆叠 (Stack gap $spacing-05)
| Namespace [Dropdown 全宽]        |
+----------------------------------+
| [Node Data Table 横向可滚 4 cols] |
| [Live Events Log 堆叠下方 4 cols] |
+----------------------------------+
```

### 视觉、层色与架构取舍 `[示例归纳]`
- **层色分配**：White 主题下主背景 `#FFFFFF`，KPI 磁贴/筛选输入框/表格采用 `--cds-layer-01` (`#F4F4F4`)，表内展开子面板再交替回 `--cds-layer-02` (`#FFFFFF`)；切至 Gray 100 暗黑模式时，背景 `#161616` → 磁贴/表格 `#262626` → 嵌套面板 `#393939` 逐层提亮。
- **Gutter 混搭理由**：KPI 四连磁贴属同一全景指标故用 `Condensed (1px)` + `$border-subtle-01` 强化整体感；中部带标签筛选表单按官方铁律**强制 `Wide (32px)`**；下方表格与日志面板用 `Narrow (16px)` 让外壳左挂 `16px`，使表格标题与上方 Leadspace 标题共享同一条垂直 Key Line。
- **数字与指标排印**：所有百分比、内存、节点 ID 与时间戳采用 `IBM Plex Mono` + `tabular-nums`，状态配红/黄/绿 Support 色点与文字双重表达。

---

## 模式二：高密度服务目录与筛选页（High-Density Service Catalog）

> **核心选型**：**`High-density Interface Model`**（超过 `1584px` 全宽铺开并按 `+2` 列递增）+ `Gray 10 (#F4F4F4)` 画布衬托 `#FFFFFF` 白色服务磁贴 + 6 种官方长宽比 `[官方明文 + 示例归纳]`。

### 宽屏线框（`max 1584px+`，16+ 列全宽扩展，Left-Filter 固定宽度）
```text
+==========================================================================================+
| [48px #161616 UI Shell Header]  Cloud Catalog                                  [Search]  |
+------------------+-----------------------------------------------------------------------+
| [Fixed 256px     |  Catalog (32px Regular)             [Sort: Popular v]  248 services   |
|  Filter Rail     |  [Search input 40px, #FFFFFF 底 + 1px $border-strong]                 |
|  #FFFFFF Layer]  |  [Tag: Compute x] [Tag: GPU x] [Clear all (Ghost Button)]           |
|                  +-----------------------------------------------------------------------+
|  Category        |  [Clickable Tile Grid: Narrow 16px / Fixed-base 3:2 or 4:3 Ratio]     |
|  [x] Compute     |  +--------------+  +--------------+  +--------------+  +------------+ |
|  [x] AI / GPU    |  | [Icon 32px]  |  | [Icon 32px]  |  | [Icon 32px]  |  | [Icon]     | |
|  [ ] Databases   |  | Bare Metal   |  | watsonx.ai   |  | OpenShift    |  | Object     | |
|  [ ] Networking  |  | High-perf... |  | Foundation.. |  | Managed K8s  |  | Storage    | |
|                  |  | [Tag] [Tag]  |  | [Tag]        |  | [Tag] [Tag]  |  | [Tag]      | |
|  Pricing         |  |          [->]|  |          [->]|  |          [->]|  |        [->]| |
|  [ ] Free tier   |  +--------------+  +--------------+  +--------------+  +------------+ |
|  [x] Enterprise  |  (屏幕 > 1584px 时网格按 +2 列扩展，自动从 4 列增至 5~6 张固定比例磁贴)   |
+------------------+-----------------------------------------------------------------------+
```

### 窄屏降级线框（`md 672px` 8 列 / `sm 320px` 4 列）
```text
+----------------------------------+
| [=] Cloud Catalog       [Filter] |  <- 左侧筛选栏折叠为可唤出的 Floating Panel
+----------------------------------+
| [Search input 40px 全宽]         |
| [Tag: Compute x] [Tag: GPU x]    |
+----------------------------------+
| +------------------------------+ |  <- sm 下切为单列 2:1 横向磁贴 (Adaptive Aspect Ratio)
| | [Icon] Bare Metal       [->] | |
| | High-performance compute...  | |
| +------------------------------+ |
| +------------------------------+ |
| | [Icon] watsonx.ai       [->] | |
| +------------------------------+ |
+----------------------------------+
```

### 视觉、层色与架构取舍 `[示例归纳]`
- **为何选 Gray 10 (`g10`) 主题**：页面核心主体是成排独立可点服务卡片，用 `#F4F4F4` 做全局 `$background` 后，每张 `#FFFFFF`（`--cds-layer-01`）Clickable Tile 无需任何阴影即可自然凸显边界；Hover 时统一切为 `#E8E8E8` 半步色，右下角 `16px` 箭头明确可点性。
- **Fixed Box vs Fluid Box 取舍 `[官方明文]`**：用户在目录页缩放超宽屏的诉求是“一屏浏览更多服务条目”，因此应结合 `High-density` 模型与固定基准磁贴策略增加列数，而非把卡片无限制拉宽；同时在 `sm` 断点启用 **Adaptive Aspect Ratio**，将 `4:3` 卡片转为更省纵向空间的 `2:1` 宽条。

---

## 模式三：复杂多步骤配置表单页（Multi-Step Provisioning Form）

> **核心选型**：`Product & Docs Style Model`（左对齐限宽 `1584px`）+ **全表单强制 `Wide (32px)` Gutter** + `Progress Indicator` + 右侧 Sticky 费用与配置摘要栏 `[官方明文 + 示例归纳]`。

### 宽屏线框（`xlg 1312px`，主工作区 16 列拆分：表单 10 列 + 摘要 4 列 + 2 列缓冲或 12+4）
```text
+======================================================================================+
| [48px #161616 UI Shell Header]  Create Database Instance                       [x]   |
+--------------------------------------------------------------------------------------+
| [Progress Indicator 4 Steps: (1. Basics)---(2. Topology)---(3. Security)---(4. Plan)]|
+------------------------------------------------------------+-------------------------+
| [Wide 32px Gutter (强制) — 10 cols, White Theme #FFFFFF]   | [Order Summary — 4 cols |
|                                                            |  #F4F4F4 --cds-layer-01 |
|  [Inline Notification: 左侧 3px #0043CE 信息条]            |  零阴影, 0px 直角]       |
|  | i | High-availability deploys 3 nodes across AZs.       |                         |
|                                                            |  Summary (16px Semi)    |
|  1. Instance Basics (heading-03, 20px Regular)             |  -------------------    |
|  +-------------------------+   +-------------------------+ |  Engine    PostgreSQL   |
|  | Instance name * (12px)  |   | Region * (12px)         | |  Region    eu-de        |
|  | [pg-prod-core-01      ] |   | [Frankfurt (eu-de)   v] | |  Nodes     3 x 4 vCPU   |
|  | _______________________ |   | _______________________ | |  -------------------    |
|  | Lowercase & hyphens     |   | Closest to user base    | |  Est. Monthly           |
|  +-------------------------+   +-------------------------+ |  $428.00 / mo (Mono)    |
|                                                            |                         |
|  2. Deployment Tier (Selectable Tiles, 2x2)                |  +--------------------+ |
|  +-------------------------+   +-------------------------+ |  | Create instance -> | |
|  | [v] Standard HA         |   | [ ] Dedicated Bare      | |  | (48px Primary Blue) | |
|  | 99.99% SLA · 3 Nodes    |   | Isolated hardware       | |  +--------------------+ |
|  +-------------------------+   +-------------------------+ |  +--------------------+ |
|                                                            |  | Cancel (Secondary)  | |
+------------------------------------------------------------+-------------------------+
```

### 窄屏降级线框（`sm 320px`，4 列，Margin `0px`）
```text
+----------------------------------+
| Create Database Instance     [x] |
+----------------------------------+
| Step 1 of 4: Instance Basics     |  <- 水平步骤条折叠为紧凑当前步指示
+----------------------------------+
| [Inline Notification 3px 竖条]   |
+----------------------------------+
| Instance name *                  |  <- 所有双列 Wide 输入框折为单列全宽
| [pg-prod-core-01               ] |
| ________________________________ |
| Region *                         |
| [Frankfurt (eu-de)            v] |
| ________________________________ |
+----------------------------------+
| [Sticky Bottom Bar: $428/mo]     |  <- 右侧摘要折为底部贴边 50/50 按钮栏
| [Cancel 50%  ][Create 50% #0F62F]|
+----------------------------------+
```

### 视觉、层色与架构取舍 `[示例归纳]`
- **严守 `Wide (32px)` 列槽铁律 `[官方明文]`**：多列并排的输入框（如 `Instance name` 与 `Region`）之间必须保持 `32px` 间距，标签（`12px` `--cds-text-secondary`）与字段左缘对齐，严禁外挂入列槽。
- **输入框视觉克制**：字段采用 `--cds-field-01` (`#F4F4F4`) 浅灰底 + 底边 `1px solid #8D8D8D`，仅在 Focus 时亮起 `2px solid #0F62FE` 全框、校验失败时亮起 `2px solid #DA1E28` 全框 + 错误图标，避免表单填满粗重边框造成视觉疲劳。
- **摘要区层级对比**：右侧摘要区通过 `--cds-layer-01` (`#F4F4F4`) 与主表单 `#FFFFFF` 自然切割，底部直接衔接全宽 `48px` Primary 按钮与 Secondary 按钮，按钮间距由父级 `Stack` 统一给 `$spacing-03 (8px)` 或贴边 0 间隙。

---

## 模式四：企业数据明细与侧滑详情抽屉页（Data Table + Slide-in Side Panel）

> **核心选型**：`Product & Docs Style Model` + `Data Table (md 40px / sm 32px)` + **Batch Action 蓝色覆盖条** + **Slide-in Side Panel（Grid Influencer，压减网格列数，收起用 Standard 曲线）** `[官方明文 + 示例归纳]`。

### 宽屏线框（`xlg 1312px`，右侧 Slide-in Side Panel 滑入状态）
```text
+======================================================================================+
| [48px #161616 UI Shell Header]  Security Findings & Audit Logs                 [U]   |
+-------------------------------------------------------+------------------------------+
| [主表格区被 Grid Influencer 压缩：16 列 -> 11 列]        | [Slide-in Side Panel: 480px  |
|  Audit Events (heading-04, 28px)                      |  --cds-layer-01, 左边 1px    |
|  +--------------------------------------------------+ |  $border-subtle, 零阴影]     |
|  | [Batch Action Bar: #0F62FE 蓝底白字, 48px]        | |                              |
|  |  3 items selected    [Export] [Archive] | Cancel | |  Finding #SEC-9042      [x]  |
|  +--------------------------------------------------+ |  [Tag: High (Red)]           |
|  | [] | ID (Mono) | Resource   | Severity | Time    | |  [Contained Tabs:            |
|  |----+-----------+------------+----------+---------| |   Overview | JSON | History] |
|  | [x]| SEC-9042  | iam-role-1 | High     | 14:22   | |  --------------------------  |
|  | [x]| SEC-9041  | s3-vault   | Medium   | 14:18   | |  [Structured List 键值对]    |
|  | [x]| SEC-9039  | api-gw-02  | Low      | 14:05   | |  Principal   svc-deploy-bot  |
|  | [ ]| SEC-9038  | vpc-prod   | Info     | 13:59   | |  Source IP   10.42.18.9      |
|  +--------------------------------------------------+ |  Policy      DenyPublicRead  |
|  | Items per page: 20 v  | 1-20 of 412 | < 1 / 21 > | |                              |
|  +--------------------------------------------------+ |  [底部贴边 50/50 xl 64px 按钮] |
|                                                       |  [Dismiss     ][Remediate ->]|
+-------------------------------------------------------+------------------------------+
```

### 窄屏降级线框（`sm 320px`，4 列）
```text
+----------------------------------+
| [=] Security Findings            |
+----------------------------------+
| [Batch Bar: 3 sel | Del | X]     |  <- 次要批量操作收入 Overflow Menu
+----------------------------------+
| [] SEC-9042 · iam-role-1 [High]  |  <- 点击单行后 Side Panel 转为全屏 Floating 覆盖层
| [] SEC-9041 · s3-vault   [Med]   |
+----------------------------------+
```

### 视觉、层色与架构取舍 `[官方明文 + 示例归纳]`
- **为何选 Slide-in Side Panel 而非 Modal**：安全审阅员需要一边对照左侧列表中的相邻告警时间线、一边在右侧检查单条详情并操作处置，不能用 Modal 遮罩锁死背景；面板采用 Grid Influencer 推挤网格列数（`16 → 11` 列），且收起时严格采用 **Productive Standard (`cubic-bezier(0.2, 0, 0.38, 0.9)`, `400ms`)** 而非 Exit 曲线。
- **Structured List 嵌入详情**：侧栏内无需排序/搜索，改用轻量的 `Structured List` 承载元信息，与顶部 `Contained Tabs` 无缝衔接。
- **底部 50/50 贴边大按钮**：抽屉底部沿用 Carbon `xl (64px)` 贴边双按钮（Secondary 50% + Primary 50%），零圆角零外边距缝隙。

---

## 模式五：技术文档与架构指南页（Technical Docs & Guides）

> **核心选型**：**`Product & Docs Style Model`**（超 `1584px` 左对齐限宽）+ `White (#FFFFFF)` 主画布 + **`Expressive (-02)` 响应式排印字集** + `IBM Plex Mono` 代码块 `[官方明文 + 示例归纳]`。

### 宽屏线框（`max 1584px`，左对齐限宽，Left-Nav 256px + 正文 8~10 列 + 右侧 TOC 3 列）
```text
+======================================================================================+
| [48px #161616 UI Shell Header]  Carbon Docs   Foundations  Components  Patterns [Q]  |
+---------------+--------------------------------------------------+-------------------+
| [256px Left   |  [Expressive Leadspace: White #FFFFFF]           | [On this page     |
|  Docs Tree    |  Foundations / Layout                            |  12px Sticky TOC] |
|  #FFFFFF]     |  2x Grid Guidelines (fluid-heading-05: 42px)     |                   |
|               |  The geometric foundation for typography...      |  | Overview       |
|  Foundations  |  (body-02: 16px / 24px, Max line ~65-75 chars)   |    Gutter modes   |
|  > 2x Grid  < |                                                  |    Subgrid        |
|    Color      |  ## Gutter modes (fluid-heading-04: 28px->32px)  |    Style models   |
|    Motion     |  [Inline Notification: 3px Blue 70 提示框]        |                   |
|    Spacing    |                                                  |                   |
|    Typography |  [Code Snippet: #F4F4F4 --cds-layer-01, 0px]     |                   |
|               |  .cds-subgrid { grid-template-columns: subgrid; }|                   |
|  Components   |  (IBM Plex Mono 14px code-02, 右上角 Copy 按钮)   |                   |
|    Button     |                                                  |                   |
|    Data table |  [对比规格表: Structured List / 简洁 1px 横线]     |                   |
+---------------+--------------------------------------------------+-------------------+
```

### 窄屏降级线框（`sm 320px`，4 列）
```text
+----------------------------------+
| [=] Carbon Docs              [Q] |
+----------------------------------+
| [On this page v] (折叠 Dropdown) |  <- 右侧 TOC 折叠至顶部
+----------------------------------+
| 2x Grid Guidelines (32px)        |  <- fluid-heading-05 随断点自动回落至 32px
| The geometric foundation...      |  <- body-02 保持 16px/24px 舒适阅读行距
| [Code Snippet 横向滚动, #F4F4F4] |
+----------------------------------+
```

### 视觉、层色与架构取舍 `[官方明文 + 示例归纳]`
- **为何切至 Expressive (`-02`) 字集**：长文技术文档的核心任务是“连续阅读与章节扫读”而非“高密度微操作”，启用 `body-02 (16px/24px)`、`code-02 (14px/20px)` 与响应式 `fluid-heading-*` 标题可显著提升可读性与章节层级辨识度。
- **左对齐限宽的阅读秩序**：`Product & Docs Model` 在超过 `1584px` 的超宽屏上将文档主列限制在舒适阅读宽度内并紧贴左侧导航左对齐（避免居中漂浮导致左导与正文间裂出巨大鸿沟）。
- **代码块零阴影零圆角**：`Code Snippet` 直接使用 `--cds-layer-01 (#F4F4F4)` 纯色块承载 `IBM Plex Mono`，右上角放置 `40×40px` 方形复制图标按钮，与 Carbon 整体几何语言浑然一体。

---

## 跨页面连续性（Continuity）检查要点 `[官方明文]`
1. **Leadspace 基线对齐**：从总览页跳入二级资源详情页时，即便 Leadspace 高度不同，主标题左缘必须落在同一条 2x Grid 垂直 Key Line 上，帮助用户零成本保持方向感。
2. **克制重复与对比度**：同构模块需重复以降低认知负担，但不能整页同尺度堆砌——需借助字阶跨度（如 `32px Light` vs `14px Semibold`）、留白梯度（`$spacing-07` vs `$spacing-03`）与非对称栏宽（如 `10:6`）制造呼吸感与清晰主次。

# Atlassian Design System · 5 类典型页面模式与宽窄屏配方

> **依据标注约定**：`[官方明文]`（网格模式、高度层级、排印字阶、Z-index 与断点边界均严格遵循 ADS 官方规范）、`[示例归纳]`（页面信息架构、组件组合与常见 Jira / Confluence 交互模式）、`[Web 适配建议]`（宽窄屏降级策略与响应式工程取舍）。

---

## 页面模式 1：敏捷看板工作台（Kanban / Sprint Board）

- **Grid 模式**：**`Fluid`**（无最大宽度上限，列随横向空间自然延展；严禁用 Fixed-narrow/Fixed-wide 锁死横向列）`[官方明文]`
- **核心高度配方**：`Default` 画布 → **`Sunken`（`#F7F8F9` / `#161A1D`，`12px` 圆角）看板列凹槽** → **`Raised`（`8px` 圆角 + `shadow.raised`）可拖动任务卡** → 拖动态瞬切 **`Overlay`** `[官方明文]`

### 桌面宽屏（`m/l/xl ≥ 1024px`）线框 `[示例归纳]`
```text
+----------------------------------------------------------------------------------+
| Top Nav (z:200, Default, 1px --ds-border bottom)   [Search Input 6px] [+ Create] |
+------------+---------------------------------------------------------------------+
| Side Nav   | Main Content Area (Fluid Grid, Margin 32px, Gutter 16px)            |
| (z:200)    | Breadcrumbs: Projects / Core Platform / Active Sprint               |
| > Board *  | H1 (24px Bold): Sprint 24 Board              [Complete Sprint (Def)]|
|   Backlog  | [Filter Input 32px] [AvatarGroup (999px)] [Type Select] [Quick Btn] |
|   List     | +-----------------+ +-----------------+ +-----------------+ +-----+ |
|   Reports  | | TO DO  [4]      | | IN PROGRESS [3] | | IN REVIEW  [2]  | |DONE | |
|   Settings | | (Sunken, 12px)  | | (Sunken, 12px)  | | (Sunken, 12px)  | |     | |
|            | | +-------------+ | | +-------------+ | | +-------------+ | | ... | |
|            | | | Raised 8px  | | | | Raised 8px  | | | | [DRAGGING]  | | |     | |
|            | | | Title 14px  | | | | Title 14px  | | | | Overlay +   | | |     | |
|            | | | [TAG] 4px   | | | | [IN PROG]   | | | | Shadow      | | |     | |
|            | | | PROJ-102 () | | | | PROJ-108 () | | | +-------------+ | |     | |
|            | | +-------------+ | | +-------------+ | +-----------------+ +-----+ |
|            | | +-------------+ | | +-------------+ |                             |
|            | | | Raised 8px  | | | | Raised 8px  | |                             |
|            | | +-------------+ | | +-------------+ |                             |
|            | +-----------------+ +-----------------+                             |
+------------+---------------------------------------------------------------------+
```

### 移动窄屏（`xxs 320–479px`）线框与取舍 `[Web 适配建议]`
```text
+-----------------------------------+
| [=] Sprint 24 Board        [+][Q] |
+-----------------------------------+
| [TO DO (4)] [IN PROG (3)] [REV>]  |  <- 列切换 Tabs 或横向 Snap 滚动
+-----------------------------------+
| Sunken 列容器 (12px 圆角, 满宽)    |
| +-------------------------------+ |
| | Raised 任务卡 (8px, pad 12px) | |
| | 标题 (font.body 14px)          | |
| | [IN PROGRESS]   PROJ-108  (A) | |
| +-------------------------------+ |
| +-------------------------------+ |
| | Raised 任务卡 (8px, pad 12px) | |
| +-------------------------------+ |
+-----------------------------------+
```
- **关键视觉与间距取舍**：看板列之间间距 `space.150 (12px)`–`space.200 (16px)`；列内上下卡片间距 `space.100 (8px)`；任务卡内部元素用 `Stack space.100` 排布，Issue Key 用 `font.code` 等宽字，右下角配 `24px` 全圆 `Avatar`。移动端若保留多列横滑，必须在右侧截断处显示 **`Overflow Shadow`** 提示横滑。

---

## 页面模式 2：项目概览与 Issue 列表页（Dashboard & Directory）

- **Grid 模式**：**`Fixed-wide`（`1296px` 居中，含 Margins）**——结构化看板统计与数据目录的官方默认选择；**严禁改用 `Fluid`** `[官方明文]`
- **核心高度配方**：全部统计 KPI 卡用 **`Default + 1px solid color.border`（`8px` 圆角，无阴影）**；KPI 核心数字独占 **`font.metric.large (28px Bold)`**；下方表格容器 `12px` 圆角，水平滚动边缘挂 **`Overflow Shadow`** `[官方明文]`

### 桌面宽屏（`m/l/xl ≥ 1024px`，12 列）线框 `[示例归纳]`
```text
+----------------------------------------------------------------------------------+
| Top Nav (z:200)                                        [Search] [Bell] [Avatar]  |
+------------+---------------------------------------------------------------------+
| Side Nav   |           Main Content Area (Fixed-wide 1296px, 12 cols)            |
|            | Breadcrumbs: Projects / Billing Engine                              |
|   Overview*| H1 (24px Bold): Project Overview      [Export (Sub)] [Create (Pri)] |
|   Board    |                                                                     |
|   Issues   | +-- 3 cols ---+ +-- 3 cols ---+ +-- 3 cols ---+ +-- 3 cols ---+     |
|   Releases | | Default+1px | | Default+1px | | Default+1px | | Default+1px |     |
|            | | Open Issues | | Completed   | | Blocked     | | SLA Met     |     |
|            | | 42 (Metric) | | 128 (Metric)| | 3  (Metric) | | 98.4%       |     |
|            | +-------------+ +-------------+ +-------------+ +-------------+     |
|            |                                                                     |
|            | +-- 12 cols: DynamicTable Container (radius.xlarge 12px) ---------+ |
|            | | [Search Issues] [Status Select] [Assignee]       [Columns Btn]  | |
|            | |-----------------------------------------------------------------| |
|            | | KEY      | SUMMARY                 | STATUS      | ASSIGNEE | > | |
|            | | BILL-901 | Webhook retry timeout   | [IN PROG]   | (A) Lin  | | | |
|            | | BILL-898 | Invoice PDF rounding    | [DONE]      | (B) Chen | | | |
|            | | BILL-894 | Refund idempotency key  | [BLOCKED]   | (C) Wu   | | | |
|            | +-----------------------------------------------------------[shad]+ |
+------------+---------------------------------------------------------------------+
```

### 移动窄屏（`xxs 320–479px`，2 列）线框 `[Web 适配建议]`
```text
+-----------------------------------+
| [=] Project Overview         [+]  |
+-----------------------------------+
| +-- 1 col ---+   +-- 1 col ---+   |  <- 2 列 Grid (Gutter 12, Margin 16)
| | Open       |   | Completed  |   |
| | 42         |   | 128        |   |
| +------------+   +------------+   |
| +-- 1 col ---+   +-- 1 col ---+   |
| | Blocked    |   | SLA Met    |   |
| | 3          |   | 98.4%      |   |
| +------------+   +------------+   |
| +-------------------------------+ |
| | DynamicTable (横向滚动)       | |
| | BILL-901 | Webhook...   [shad]| |  <- 边缘 Overflow Shadow 提示可滚
| | BILL-898 | Invoice...   [shad]| |
| +-------------------------------+ |
+-----------------------------------+
```
- **关键取舍**：此处 4 张 KPI 卡为静态统计数据，**绝不加 `Raised` 阴影**；表格内操作按钮切换为 `Compact (24px, 4px 圆角)`；表头用 `Medium (500)` 与排序图标对齐视觉重量。

---

## 页面模式 3：团队知识库长文档页（Confluence Documentation）

- **Grid 模式**：**`Fixed-narrow`（`864px` 居中，含 Margins）**——强制收敛正文行长保障舒适阅读；宽表格或全宽架构图可局部破出窄栏 `[官方明文]`
- **排印配方**：主标题 `font.heading.xlarge (28px/32px Bold)`，二级标题 `font.heading.large (24px/28px)`，正文强制 **`font.body.large (16px/24px)`**，段距交 `Stack space.200 (16px)` `[官方明文]`

### 桌面宽屏（`m/l/xl ≥ 1024px`）线框 `[示例归纳]`
```text
+----------------------------------------------------------------------------------+
| Top Nav (z:200)   Spaces / Engineering / Architecture     [Share (Pri)] [•••]    |
+---------------+-------------------------------------------------+----------------+
| Side Nav      |      Main Content Area (Fixed-narrow 864px)     | Right Panel    |
| (Page Tree)   |                                                 | (Comments,     |
| v RFCs        |  Breadcrumbs: Engineering / RFCs                |  outside Grid) |
|   * RFC-019 * |  H1 (28px Bold): Async Webhook Delivery Spec    |                |
|     RFC-018   |  (A) Updated 2h ago · 6 min read · [APPROVED]   | [Avatar] Lin   |
| > Runbooks    |                                                 | "Retry backoff |
| > Onboarding  |  +-------------------------------------------+  |  looks solid." |
|               |  | SectionMessage (info bg, 8px, pad 16px)   |  | [Reply]        |
|               |  | (i) 本规范自 Q3 起覆盖所有对外 Webhook。  |  |                |
|               |  +-------------------------------------------+  | [Add comment]  |
|               |                                                 |                |
|               |  H2 (24px Bold): 1. Background                  |                |
|               |  正文采用 font.body.large (16px/24px)，段落间   |                |
|               |  由 Stack space.200 (16px) 控制呼吸感...        |                |
|               |                                                 |                |
|               |  ```ts  (font.code 12px/20px, Sunken 8px block) |                |
|               |  export const MAX_RETRY = 5;                    |                |
|               |  ```                                            |                |
+---------------+-------------------------------------------------+----------------+
```

### 移动窄屏（`xxs 320–479px`）线框 `[Web 适配建议]`
```text
+-----------------------------------+
| [=] RFC-019            [Share][C] |  <- Side Nav 与 Right Panel 均收为抽屉
+-----------------------------------+
| H1 (28px Bold): Async Webhook...  |
| (A) Updated 2h ago · [APPROVED]   |
| +-------------------------------+ |
| | (i) SectionMessage            | |
| +-------------------------------+ |
| H2 (24px Bold): 1. Background     |
| 正文 16px/24px，Margin 16px 满宽  |
+-----------------------------------+
```
- **关键取舍**：Side Nav 目录树与 Right Panel 评论抽屉**严格位于 12 列网格之外**，收起右侧评论面板时主文档依旧保持 `Fixed-narrow 864px` 居中且视口断点不变；标题严守 `<h1> → <h2> → <h3>` 零跳级。

---

## 页面模式 4：项目配置与权限表单页（Settings & Permissions Form）

- **Grid 模式**：**`Fixed-wide`（`1296px`）内居中跨越 8 列**（或左对齐 8 列）承载表单，防止单行输入框拉宽到 1200px 导致视线失焦 `[官方明文]` + `[示例归纳]`
- **核心交互配方**：表单字段使用 `Stack space.250 (20px)` 纵向推进，单字段内部（Label → Input → Helper/Error）使用 `Stack space.050 (4px)` 体现亲密性原则；输入框与按钮圆角 `6px`，严格呈现外偏 `2px`、圆角 `8px` 的蓝焦点环 `[官方明文]`

### 桌面宽屏（`m/l/xl ≥ 1024px`，12 列中占 8 列）线框 `[示例归纳]`
```text
+----------------------------------------------------------------------------------+
| Top Nav (z:200)                                                                  |
+------------+---------------------------------------------------------------------+
| Side Nav   |         Main Content Area (Fixed-wide 1296px, 12 cols)              |
| Settings   |       +------------------ Centered 8 cols ------------------+       |
|   Details  |       | Breadcrumbs: Project Settings / Access              |       |
| * Access * |       | H1 (24px Bold): Project Access & Permissions        |       |
|   Workflow |       |                                                     |       |
|   Webhooks |       | +-------------------------------------------------+ |       |
|            |       | | SectionMessage (warning bg, 8px)                | |       |
|            |       | | /!\ 修改默认可见性将立即影响外部协作成员访问。  | |       |
|            |       | +-------------------------------------------------+ |       |
|            |       |                                                     |       |
|            |       | Project Name * (12px Medium, subtle)                |       |
|            |       | [ Billing Engine Core                ] (40px, 6px)  |       |
|            |       |   (Focus Ring: 2px #388BFF, offset 2px, radius 8px) |       |
|            |       |                                                     |       |
|            |       | Default Role (Select, 40px, 6px)                    |       |
|            |       | [ Member — Can view and edit issues             v ] |       |
|            |       |                                                     |       |
|            |       | [Save changes (Primary)]  [Discard (Subtle)]        |       |
|            |       |                                                     |       |
|            |       | --------------------------------------------------- |       |
|            |       | Danger Zone (Default + 1px --ds-border-danger, 8px) |       |
|            |       | Archive project permanently  [Archive (Danger)]     |       |
|            |       +-----------------------------------------------------+       |
+------------+---------------------------------------------------------------------+
```

### 移动窄屏（`xxs 320–479px`，占满 2 列）线框 `[Web 适配建议]`
```text
+-----------------------------------+
| [=] Project Access                |
+-----------------------------------+
| +-------------------------------+ |
| | /!\ SectionMessage (warning)  | |
| +-------------------------------+ |
| Project Name *                    |
| [ Billing Engine Core          ]  |
| Default Role                      |
| [ Member — Can view...       v ]  |
| [   Save changes (Primary)     ]  |  <- 窄屏操作按钮组垂直堆叠或占满宽
| [      Discard (Subtle)        ]  |
+-----------------------------------+
```
- **关键取舍**：点击底部 `Archive (Danger)` 触发 `small (400px)` `Modal Dialog`（`z-index: 510` + Blanket `500`），弹窗内确认按钮为 `Danger`、取消为 `Subtle`；保存成功后左下角滑入 `Flag`（`z-index: 600`，`ease-out-bold`）确认结果。

---

## 页面模式 5：搜索结果与目录索引页（Global Search & Catalog）

- **Grid 模式**：**`Fixed-wide`（`1296px` 居中）** `[官方明文]`
- **核心视觉配方**：顶部搜索输入 + `Tabs` 结果分类（Selected 蓝字+下划线）+ 左侧筛选条件（3 列）与右侧结果列表（9 列）；结果项通过 **`Lozenge`（`4px` 圆角全大写状态胶囊）** 实现毫秒级状态扫视；底部关联矩阵表启用 **`Overflow Shadow`** `[官方明文]` + `[示例归纳]`

### 桌面宽屏（`m/l/xl ≥ 1024px`，12 列 = 3 + 9）线框 `[示例归纳]`
```text
+----------------------------------------------------------------------------------+
| Top Nav (z:200)                                                                  |
+----------------------------------------------------------------------------------+
|                 Main Content Area (Fixed-wide 1296px, 12 cols)                   |
| H1 (24px Bold): Search                                                           |
| [ Q  webhook retry timeout                                      ] [Search (Pri)] |
|                                                                                  |
| [ All (128) ]  [ Issues (64) ]  [ Pages (42) ]  [ Projects (22) ]                |
| =============  (Selected: --ds-text-selected + 2px --ds-border-selected)         |
|                                                                                  |
| +-- 3 cols: Filter Panel --+  +-- 9 cols: Results Stack (space.150) -----------+ |
| | Project                  |  | Showing 1–20 of 128 results   [Sort: Rel v]    | |
| | [ All Projects       v ] |  | +--------------------------------------------+ | |
| |                          |  | | Default + 1px border (8px, pad 16px)       | | |
| | Status                   |  | | PROJ-901  Webhook retry timeout   [IN PROG]| | |
| | [x] In Progress          |  | | ...when exponential backoff reaches 5th... | | |
| | [ ] Done                 |  | | (A) Lin · Billing Engine · Updated 1h ago  | | |
| | [ ] Blocked              |  | +--------------------------------------------+ | |
| |                          |  | +--------------------------------------------+ | |
| | Updated                  |  | | Default + 1px border (8px, pad 16px)       | | |
| | (o) Past 7 days          |  | | RFC-019   Async Webhook Spec     [APPROVED]| | |
| | ( ) Past 30 days         |  | | ...retry policy applies across tenants...  | | |
| |                          |  | | (B) Chen · Engineering Wiki · 2h ago       | | |
| | [Reset filters (Subtle)] |  | +--------------------------------------------+ | |
| +--------------------------+  | [Related Audit Table -> Overflow Shadow Edge]  | |
|                               +------------------------------------------------+ |
+----------------------------------------------------------------------------------+
```

### 移动窄屏（`xxs 320–479px`，2 列）线框 `[Web 适配建议]`
```text
+-----------------------------------+
| [=] Search                        |
+-----------------------------------+
| [ Q webhook retry timeout      ]  |
| [All (128)] [Issues] [Pages]  [>] |  <- 横向可滚 Tabs（配 Overflow Shadow）
| [Filters (2) v]   [Sort: Rel v]   |  <- 左侧 3 列筛选器折叠为 Popup/Modal
+-----------------------------------+
| +-------------------------------+ |
| | PROJ-901            [IN PROG] | |
| | Webhook retry timeout         | |
| | (A) Lin · Updated 1h ago      | |
| +-------------------------------+ |
| +-------------------------------+ |
| | RFC-019            [APPROVED] | |
| | Async Webhook Spec            | |
| | (B) Chen · 2h ago             | |
| +-------------------------------+ |
+-----------------------------------+
```
- **关键取舍**：筛选复选框圆角 `radius.xsmall (2px)`，焦点环 `4px`；结果卡片为静态浏览条目，采用 `Default + 1px --ds-border`（悬停仅切换 `--ds-surface-hovered` 50ms 响应，绝不整卡弹跳或加阴影）；所有状态识别交给 `Lozenge`，数字统计交给 `Badge`，对象分类交给 `Tag`。

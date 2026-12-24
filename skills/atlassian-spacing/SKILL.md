---
name: atlassian-spacing
description: Atlassian Design System (ADS) 完整独立设计包，用于指导 AI 生成与审查具有纯正 Jira / Confluence / Trello 团队协作质感的前端界面。覆盖 10 类语义色彩与 Selected/Focused 解耦、Atlassian Sans/Mono + Metric 排印、8 级圆角与 +2px 同心焦点环、4 级 Elevation 与 Z-index 阶梯、主内容区 12 列网格与三宽模式、高频 <150ms 动效及 5 类页面配方。仅在明确指定 Atlassian / ADS / Jira / Confluence 风格，或项目已采用 Atlaskit 与 ADS 令牌时启用。
---

# Atlassian Design System (ADS) · 完整设计系统技能

> **信息依据标注约定**：`[官方明文]`（源自 Atlassian Design System 官方文档明确规范）、`[示例归纳]`（提炼自 ADS 官方图示、`@atlaskit/tokens` 与 `@atlaskit/primitives`）、`[Web 适配建议]`（在标准 Web CSS 与中文产品环境中落地的工程建议）。所有数值均注明单位、适用范围与依据。

---

## 1. 触发条件、美学灵魂与单体系约束

- **适用场景**：用户要求按 **Atlassian Design System (ADS) / Jira / Confluence / Trello** 风格设计、实现或审查 Web 前端界面；或构建强调高信息可读性、清晰语义反馈、兼具结构化表格、敏捷看板拖拽与长文档阅读体验的团队协作产品。
- **原规范适用平台**：Web 应用（`@atlaskit/tokens`、`@atlaskit/primitives` 与 ADS React 组件体系）`[官方明文]`。
- **美学灵魂（一句话）**：**清澈克制的纯白基底与深海蓝墨（`#172B4D`）文字 + 极度审慎的表面高度（静态平卡用 1px Alpha 细边，仅可移动卡抬升）+ 温和圆角（6px/8px/12px）与精确 `+2px` 同心焦点环**——让视觉退居任务与知识之后，靠清晰的语义与空间节奏赢得信任。
- **单体系独占约束（防设计冲撞）**：启用本技能后，全页的色彩角色、排印字阶、圆角阶梯、表面高度、主内容区网格、间距原语与动效曲线必须 **100% 唯一**遵循 Atlassian Design System；严禁混入其他设计系统的视觉规则，严禁出现零圆角硬边语言、大面积毛玻璃浮层或泛滥的高饱和卡片投影。

---

## 2. 核心设计思想 `[官方明文]`

1. **10 类意图驱动的语义色 + `Selected` 与 `Focused` 严格解耦**：所有颜色按意图选型（`neutral / brand / information / success / warning / danger / discovery / accent / inverse / input`）；`Selected` 表示持久选择、`Focused` 仅表示当前键盘/输入焦点，禁止用 `brand`/`link`/`focused` 冒充选中态，且选中态必须搭配勾号、下划线或边框等非色彩提示；图标悬停不改色，改用浅中性背景反馈。
2. **Atlassian Sans / Mono + 独立 Metric 指标字阶 + `rem` 相对排印**：全部排印令牌采用 `rem`（基准 `1rem = 16px`）以支持浏览器无障碍缩放；每页仅 1 个 `<h1>` 且 `<h1>–<h6>` 严禁跳级；正文与线性图标并排时主动使用 **`Medium (500)`** 匹配图标笔画重量；仪表盘强调型数字独占 `font.metric.*` 粗体字阶；代码侧用独立段落交 `Stack` 控段距。
3. **8 级圆角阶梯 + 数学级 `+2px` 同心焦点环**：按组件层级从 `2px` 到 `16px` 精准分配圆角（头像 `999px`、Tile 专用 `25%`）；所有交互焦点环恒定外偏组件边界 **`2px`**，且焦点环圆角恒等于 **组件圆角 `+ 2px`**（如 `6px` 按钮配 `8px` 焦点环）。
4. **严格高度纪律 + 12 列网格仅管主内容区顶层容器**：静态卡片用 `Default + 1px` Alpha 描边，`Raised` 仅保留给可移动任务卡或全页唯一强调点，`Sunken` 仅落于 `Default` 之上；12 列网格只包裹 Main Content Area（排除顶栏、侧栏与右面板），断点绑定完整视口宽度，允许在 `space.*` 刻度内做 **Optical Adjustment（光学微调）**。
5. **按触发频率分层的极速动效（高频必 `<150ms`）**：每天触发数十次的悬停、按压、列表交互必须 `<150ms` 近乎瞬时；退场永远快于入场；每次联动变化只设单一视觉焦点领衔；开启 `prefers-reduced-motion` 时直接降级为 `0ms` 瞬时切换。

---

## 3. 关键速查决策表

### 3.1 10 类官方语义色彩角色速查 `[官方明文]`
| Color Role | 核心语义职责 | Light / Dark 代表值 `[示例归纳]` | 关键红线 |
|---|---|---|---|
| `neutral` | 默认正文、次要按钮、导航与常规容器 | 文本 `#172B4D` / `#B6C2CF` | 作为页面主体基底，避免色彩噪音 |
| `brand` | 核心主操作（Primary CTA）、品牌锚点 | Bold `#0C66E4` / `#579DFF` | 同容器限 1 个 Primary，严禁当装饰蓝 |
| `information` | 信息提示、进行中状态（In Progress） | Bold `#0C66E4` / `#579DFF` | 仅表达信息与进度，不用于非语义点缀 |
| `success` | 成功结果、已完成状态 | Bold `#1F845A` / `#4BCE97` | 必须搭配图标/文案，满足 WCAG AA |
| `warning` | 风险预警、防误操作 | Bold `#F5CD47` / `#F5CD47` | Bold 黄底强制配深墨 `warning.inverse` 字 |
| `danger` | 危险/错误/不可逆破坏性操作 | Bold `#C9372C` / `#F87168` | 严禁用于普通提示或次要取消动作 |
| `discovery` | 新特性引导、Onboarding 亮点 | Bold `#6E5DC6` / `#9F8FEF` | 紫色专供发现与引导，不与 Brand 混用 |
| `accent` | 无语义分类标签/头像（10 色可互换） | `gray / red / orange / yellow / lime / green / teal / blue / purple / magenta` | **禁止**承载成功、警告或错误业务语义 |
| `inverse` | 落于 Bold 深色背景上的反色文字/图标/边 | `#FFFFFF` / `#1D2125` | 始终与 Bold 背景成对出现 |
| `input` | 表单输入框表面与边框 | 表面 `#FFFFFF` / `#22272B` | 与普通按钮底色及边框清晰区分 |

#### 核心表面与状态速查（Light / Dark）`[示例归纳]`
| 语义 Token（`tokens.css` 变量） | Light Mode | Dark Mode | 典型位置 |
|---|---|---|---|
| `--ds-surface-sunken`（Sunken） | `#F7F8F9` | `#161A1D` | 看板列凹槽底（仅放 Default 上） |
| `--ds-surface`（Default） | `#FFFFFF` | `#1D2125` | 页面与静态平卡默认表面 |
| `--ds-surface-raised`（Raised） | `#FFFFFF` + Shadow | `#22272B` + Shadow | 可拖动任务卡（深色更亮以显层次） |
| `--ds-surface-overlay`（Overlay） | `#FFFFFF` + Shadow | `#282E33` + Shadow | Modal、Dropdown、浮动工具栏、拖动态卡片 |
| `--ds-border`（Alpha Border） | `rgba(9,30,66,0.14)` | `rgba(166,197,226,0.16)` | 静态卡片、表格、粘性顶底 1px 描边 |
| `--ds-background-selected` / `--ds-text-selected` | `#E9F2FF` / `#0C66E4` | `#1C2B41` / `#579DFF` | 持久选中项（须叠加竖条/下划线/勾号） |
| `--ds-border-focused` | `#388BFF` | `#85B8FF` | 键盘焦点环专用色（外偏 2px，圆角 +2px） |

### 3.2 Atlassian Sans / Mono 与 `rem` 字阶速查 `[官方明文]`（基准 `1rem = 16px`）
| 分类 | 核心 Token | 字重 | 字号 / 行高 | 适用场景 |
|---|---|---|---|---|
| **Heading** | `font.heading.xxlarge` / `xlarge` / `large` | Bold (700) | `32/36` · `28/32` · `24/28px` | 营销大标题、页面主标题、表单主标题 |
| | `font.heading.medium` / `small` | Bold (700) | `20/24` · `16/20px` | Modal 标题、卡片与分组面板标题 |
| | `font.heading.xsmall` / `xxsmall` | Bold (700) | `14/20` · `12/16px` | Flag 与紧凑侧栏小标题、极细微分组头 |
| **Body** | `font.body.large` | Regular (400) | `16px / 24px`（段距 `16px`） | 长文档 / Wiki / 规范阅读正文 |
| | **`font.body`（默认）** | Regular / **Medium** | **`14px / 20px`**（段距 `12px`） | 常规应用 UI 正文；**线图标旁文字改 `Medium 500`** |
| | `font.body.small` | Regular (400) | `12px / 16px`（段距 `8px`） | 辅助说明、时间戳、校验提示（克制使用） |
| **Metric** | `font.metric.large` / `medium` / `small` | Bold (700) | `28/32` · `24/28` · `16/20px` | 仪表盘强调型关键指标数值（建议配等宽数字） |
| **Code** | `font.code` | Regular (400) | 块 `12/20px`；行内 `87.5% / 1em` | 代码块、行内代码、Issue Key |

### 3.3 8 级圆角与 `+2px` 焦点环速查 `[官方明文]`
| Radius Token | 组件圆角 | 配套焦点环圆角（外偏 2px） | 适用元素 |
|---|---:|---:|---|
| `radius.xsmall` | `2px` | `4px` | Badge、Checkbox、头像标签、快捷键徽标 |
| `radius.small` | `4px` | `6px` | Lozenge、Tag、Tooltip、Compact 按钮（`24px` 高）、表内图片 |
| **`radius.medium`** | **`6px`** | **`8px`** | **Default 按钮（`32px` 高）、输入框、Select、导航项、Smart Links** |
| **`radius.large`** | **`8px`** | **`10px`** | **卡片、页内容器、下拉菜单、InlineDialog 与浮层 UI** |
| **`radius.xlarge`** | **`12px`** | **`14px`** | **Modal Dialog、看板列凹槽、DynamicTable 容器、大容器** |
| `radius.xxlarge` | `16px` | `18px` | 视频播放器容器 |
| `radius.full` / `tile` | `999px` / `25%` | — | Avatar、表情回应、胶囊元素 / 仅限 Tile 图标砖专用 |

### 3.4 4 级 Elevation、Z-index 与主内容区 12 列网格速查 `[官方明文]`
| 维度 | 核心档位与数值 | 严苛适用与禁用规则 |
|---|---|---|
| **Elevation** | `Sunken`（凹槽）→ `Default`（基线）→ `Raised`（表面+阴影）→ `Overlay`（表面+阴影）+ `Overflow` | `Sunken` 仅放 `Default` 上；静态卡用 `Default + 1px` 边；`Raised` 仅限可拖卡或单强调点；多浮动按钮必须合入单工具栏 |
| **暗色打光** | 越抬升表面越亮：`#161A1D` → `#1D2125` → `#22272B` → `#282E33` `[示例归纳]` | `Raised` 与 `Overlay` 仍配阴影，且必须独立复核暗色对比度 |
| **Z-index** | `100` 基础 · `200` 导航 · `300` InlineDialog · `400` Popup · `500` Blanket · `510` Modal · `600` Flag · `700` Spotlight · `800` Tooltip | 同为 `Overlay` 高度的组件依赖不同 Z-index 维护正确堆叠 |
| **间距三段** | 基准 `space.100 = 8px`；Small `0–8px` · Medium `12–24px` · Large `32–80px` | 破出父容器 padding 优先用 `Bleed` 原语而非直接写 `space.negative.*` |
| **6 档断点** | `xxs(320–479, 2列, 12/16)` · `xs/s(480–1023, 6列, 12/16)` · `m/l/xl(1024+, 12列, 16/32)` | **绑定完整视口宽**（开合侧栏不切换断点）；仅顶层容器齐列，小元素交 `Stack/Inline` |
| **三宽模式** | **`Fixed-wide 1296px`**（默认）· **`Fixed-narrow 864px`**（长文档）· **`Fluid`**（看板/白板） | 仪表盘/列表禁用 `Fluid`；长文档禁用 `Fixed-wide`；看板禁用 `Fixed-narrow` |

### 3.5 高频 `<150ms` 动效与 4 条官方曲线速查 `[官方明文]`
| 动效层级 / 曲线 | 参数与时长 | 适用场景 |
|---|---|---|
| **高频交互** | **`50–150ms`**（如列表 Hover `50ms`、按下 `100ms`） | 日常高频悬停、点击、勾选；绝不阻挡下一步操作 |
| **空间转场** | **`150–400ms`**（Dropdown 入 `150ms` / Modal 入 `250ms`） | 浮层展开、弹窗缩放、侧栏滑出；**退场永远快于入场** |
| `Ease-out bold` | `cubic-bezier(0, 0.4, 0, 1)` | Panel 面板、Flag 通知疾速抵达并干脆刹停 |
| `Ease-in-out bold` | `cubic-bezier(0.4, 0, 0, 1)` | Modal 缩放呈现、看板卡片与元素重定位 |
| `Ease-in practical` | `cubic-bezier(0.6, 0, 0.8, 0.6)` | 各类浮层与组件退场（慢起快走不挡路） |
| `Ease-out practical` | `cubic-bezier(0.4, 1, 0.6, 1)` | Popup 淡入、按钮与列表日常悬停底色过渡 |

### 3.6 高频组件职责与尺寸速查 `[官方明文]` + `[示例归纳]`
| 组件 | 关键视觉参数 | 核心边界 |
|---|---|---|
| **Button** | Default 高 `32px`（`6px` 圆角）/ Compact 高 `24px`（`4px` 圆角）；文案 `Medium 500` | 6 种 Appearance；单容器限 1 个 Primary (`#0C66E4`) |
| **Lozenge / Badge / Tag** | Lozenge `4px` 圆角全大写 `11px Bold`；Badge `2px` 纯数字；Tag `4px` 正常大小写 | 状态仅用 Lozenge、数字仅用 Badge、分类元数据用 Tag |
| **TextField / Select** | 标准高 `40px` / 紧凑高 `32px`；`6px` 圆角 + `2px` 蓝色焦点环 | 底色用 `color.background.input`，错误态切 `border.danger` |
| **Modal Dialog** | `12px` 圆角、`z-index: 510` + Blanket `500`；宽 `small/medium/large/x-large` | 标题 `font.heading.medium (20px)`；粘性头底用 1px 边分隔 |
| **Banner / Flag / SectionMessage** | Banner 顶栏全局；Flag 角落 `z-index: 600`；SectionMessage 嵌入区块内 | 按系统级 → 异步回执 → 区块上下文严格分层 |
| **DynamicTable & Avatar** | 表格容器 `12px` 圆角配 `Overflow Shadow`；Avatar `999px` 全圆 | 表格滚动溢出用阴影提示；重叠头像组配同色描边 |

---

## 4. 条件 → 做法快速决策流 `[官方明文]`

- **当需要区分卡片层级时** → 静态统计/目录/设置卡一律 `Default + 1px --ds-border`（`8px` 圆角）；仅可拖拽任务卡或全页唯一强调点启用 `Raised`（表面与阴影必成对），拖拽中瞬升 `Overlay`。
- **当同时存在选中态与键盘焦点时** → 保留 `--ds-background-selected` + 勾号/下划线/左侧竖条，并在外侧 `2px` 偏移叠加 `--ds-border-focused` 焦点环；严禁用蓝焦点框替代选中态。
- **当需要决定主内容区最大宽度时** → 仪表盘/列表/搜索/配置表单用 `Fixed-wide (1296px)`；Wiki/文章/长规范用 `Fixed-narrow (864px)` + `font.body.large (16px/24px)`；仅看板/白板开放 `Fluid`。
- **当标准间距在视觉上显偏时** → 优先保持 `space.*` 刻度，并在刻度内主动做 **Optical Adjustment（光学微调）**，以肉眼视觉平衡优先于机械数值对齐；破出父级 padding 优先使用 `Bleed` 原语。
- **当需要为页面添加交互动效时** → 先确认“去掉它是否丢失上下文”；高频操作锁死 `<150ms`，退场比入场快，单视觉焦点领衔，并依托 `tokens.css` 自动支持 `prefers-reduced-motion` 归零瞬切。

---

## 5. 按需阅读路由表（资源与深度分册）

实施样式、构建组件或审查复杂页面前，按当前任务直接读取对应分册，切勿凭印象杜撰 Token 名称或数值：

| 当前任务 | 必读目标文件 | 文件核心内容 |
|---|---|---|
| **引入全量 CSS Variables 与明暗主题切换** | [`resources/tokens.css`](resources/tokens.css) | 生产级 `--ds-*` 全量变量（10 类语义色明暗双态、4 级表面与阴影、Z-index `100–800`、`rem` 字阶、14 级正负间距、8 级圆角与 `+2px` 焦点环、4 条曲线与 Reduced Motion 归零） |
| **核对语义色边界、暗色打光与中文排印细节** | [`references/color-typography.md`](references/color-typography.md) | Saturated/Neutral/Alpha 三色块、Emphasis 阶梯、`warning.inverse` 特例、Selected/Focused 解耦、Icon 悬停中性底方案、Dark Mode 打光与 `sunken` vs `neutral`、WCAG AA、完整 `rem` 字阶与中文适配 |
| **开发或审查 ADS 组件与 Layout Primitives** | [`references/components.md`](references/components.md) | Buttons、Lozenge/Badge/Tag、TextField/Select、静态卡 vs 可拖卡、Modal、Flag/SectionMessage/Banner、Avatar/AvatarGroup、DynamicTable 溢出阴影、Tabs/InlineDialog/Tooltip、`Box/Stack/Inline/Bleed/Grid` 代码与 CSS 配方 |
| **设计页面栅格、断点、间距、高度与动效** | [`references/layout-motion.md`](references/layout-motion.md) | `space.0–1000` 与负值、5 条布局原则含 **Optical Adjustment 光学微调**、主内容区 12 列网格与 6 档视口断点、三宽模式边界、Elevation 交互态二选一、4 条曲线与 Reduced Motion 降级 |
| **搭建端到端页面或评审宽窄屏信息架构** | [`references/page-patterns.md`](references/page-patterns.md) | 5 类典型页面完整桌面/移动线框与配方：敏捷看板、项目概览与 Issue 列表、知识库长文档、项目配置与权限表单、搜索结果与目录索引 |

### 5.1 五类典型页面模式索引 `[示例归纳]`
| 页面类型 | 主内容区 Grid | 标志性 ADS 组合 | 详阅分册 |
|---|---|---|---|
| **敏捷看板工作台** | `Fluid` | `Sunken` 12px 列凹槽 + `Raised` 8px 可拖卡 + 拖动态 `Overlay` | `references/page-patterns.md` §1 |
| **项目概览与 Issue 列表** | `Fixed-wide (1296px)` | `Default + 1px` 平卡 + `font.metric.*` + `DynamicTable` 溢出阴影 | `references/page-patterns.md` §2 |
| **团队知识库长文档** | `Fixed-narrow (864px)` | `font.body.large (16px/24px)` + 外置目录树 Side Nav + 右评论面板 | `references/page-patterns.md` §3 |
| **项目配置与权限表单** | `Fixed-wide` 居中 8 列 | `Stack/Inline` 亲密控距 + `6px` 控件与 `+2px` 焦点环 + Danger Zone | `references/page-patterns.md` §4 |
| **搜索结果与目录索引** | `Fixed-wide (1296px)` | 3+9 分栏筛选 + `Tabs` 选中态 + `Lozenge` 状态胶囊 + 溢出阴影 | `references/page-patterns.md` §5 |

---

## 6. 执行流程与最小接入方式 `[Web 适配建议]`

1. **定骨架**：先按页面类型锁定 `Fixed-wide (1296px)` / `Fixed-narrow (864px)` / `Fluid`，并将 12 列网格严格限定于 Main Content Area；
2. **引令牌**：引入 `resources/tokens.css`，全项目样式统一消费 `--ds-*` 变量，不手写散落色值与像素；
3. **落组件**：按 `references/components.md` 装配静态平卡、可拖卡、Lozenge/Badge/Tag、反馈层级与 `+2px` 同心焦点环；
4. **过门禁**：逐项核对第 7 节去 AI 感审查清单，确认明暗双态 WCAG AA 对比度与 `prefers-reduced-motion` 归零可用。

```html
<!-- 1. 引入独立令牌文件，全部自定义属性严格限定 --ds-* 前缀 -->
<link rel="stylesheet" href="./resources/tokens.css" />
<!-- 2. 通过根元素属性无缝切换浅色 / 暗色前向打光主题 -->
<html lang="zh-CN" data-color-mode="light"></html>
```

---

## 7. 去 AI 感核心审查清单

| 审查维度 | 必须满足的 ADS 标准 | 典型违规（AI 常见通病） | 修正动作 |
|---|---|---|---|
| **语义色彩** | 10 类 Role 各司其职；Selected 与 Focused 视觉独立且含非色彩线索 | 用焦点蓝框代替选中态；用 Accent 绿/红表达成功或报错；黄底配白字 | 选中改用 `--ds-background-selected` + 左侧竖条/勾号；黄底改 `--ds-text-warning-inverse`；状态严守语义 Role |
| **排印层次** | `rem` 字阶完整；图标旁文案 `Medium 500`；Metric 与 Body 分离；标题不跳级 | KPI 大字用普通加粗 `16px`；出现 `<h1>` 直接跳 `<h4>`；硬编码段落 `margin-bottom` | 仪表盘核心数字改用 `font.metric.*`；修正标题降序；段落交 `Stack` 统一控距 |
| **圆角与焦点** | 控件 `6px`、卡片 `8px`、弹窗/表/看板列 `12px`；焦点环外偏 `2px` 且圆角 `+2px` | 按钮 `12px` 卡片 `4px` 圆角倒挂；焦点框贴边无偏移或直角穿帮 | 严格套用 `--ds-radius-*` 与 `--ds-radius-focus-*` + `outline-offset: 2px` |
| **高度与浮层** | 静态卡用 `Default + 1px` Alpha 边；`Raised` 仅限可拖卡或单焦点；浮动动作合并 | 全页统计卡滥用厚重阴影；两个悬浮按钮并排飘在角落；`Sunken` 套在弹窗内 | 撤除静态卡阴影改 1px 描边；多浮动按钮收归单工具栏；`Sunken` 仅放 `Default` 上 |
| **网格与间距** | 仅主内容区用 12 列网格；长文 `864px`、结构化 `1296px`、仅看板 `Fluid` | 长文档拉满 1600px；仪表盘用 `Fluid` 散架；按钮图标强行占栅格列 | 切换对应容器宽度令牌；顶层容器齐列，内部与小元素全交 `Box/Stack/Inline/Bleed` |
| **动效节奏** | 高频 `<150ms`；退场快于入场；单焦点领衔；支持 `prefers-reduced-motion` | 列表行悬停 300ms 拖泥带水；多卡片同时弹跳飞入抢视线 | 高频压至 `50–150ms`；使用官方 4 条曲线；reduced-motion 归零为 `0ms` |

---

## 8. 官方来源 `[官方明文]`
- [Atlassian Design System · Foundations: Color](https://atlassian.design/foundations/color)（10 类语义色、Emphasis、Selected vs Focused、Dark Mode 与 WCAG AA）
- [Atlassian Design System · Foundations: Typography](https://atlassian.design/foundations/typography)（Atlassian Sans/Mono、Charlie Sans、`rem` Heading/Body/Metric/Code 字阶）
- [Atlassian Design System · Foundations: Radius](https://atlassian.design/foundations/radius)（8 级圆角、Focus Ring `2px` 偏移与 `+2px` 焦点圆角）
- [Atlassian Design System · Foundations: Elevation](https://atlassian.design/foundations/elevation)（Sunken/Default/Raised/Overlay/Overflow、暗色前向打光与 Z-index `100–800`）
- [Atlassian Design System · Foundations: Spacing](https://atlassian.design/foundations/spacing)（8px 基准、`space.0–1000` + 负值、三段带宽、`Bleed` 优先与光学微调）
- [Atlassian Design System · Foundations: Grid](https://atlassian.design/foundations/grid)（主内容区 12 列网格、6 档完整视口断点、`Fixed-wide 1296px` / `Fixed-narrow 864px` / `Fluid`）
- [Atlassian Design System · Foundations: Motion](https://atlassian.design/foundations/motion)（4 项原则、频率分级 `<150ms`、4 条官方 `cubic-bezier` 曲线与无障碍降级）
- [Atlassian Design System · Components & Primitives](https://atlassian.design/components)（核心组件规范与 `Box / Stack / Inline / Bleed / Grid` 原语）

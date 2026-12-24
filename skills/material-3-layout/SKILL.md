---
name: material-3-layout
description: 按 Google Material Design 3（M3 / M3 Expressive）设计、实现或审查全栈前端界面，涵盖动态色调色板（HCT Tonal Palette & 5 级 Surface Container）、Roboto 5×3 字体排印、10 级 Shape 圆角阶梯、Canonical Layouts 自适应多窗格架构与 Emphasized/Spring 动效体系。适用于明确要求 Material Design 3 风格或跨端自适应多窗格产品的前端页面生成与代码审查。
---

# Google Material Design 3 (M3 / M3 Expressive) · 设计系统总纲

> **依据标注**：`[官方明文]`（核验自 `m3.material.io/styles/*`、`m3.material.io/foundations/*`、`m3.material.io/components/*` 与 Android M3 官方文档）、`[示例归纳]`（从 M3 Canonical Layouts 与 Baseline Theme 归纳）、`[Web 适配建议]`（`dp/sp` 映射 `px` 及 Web/CJK 落地实践）。

---

## 1. 触发条件、美学灵魂与单体系独占约束

- **何时选用**：用户明确要求采用 **Google Material Design 3 (M3 / M3 Expressive)** 风格，或需要一套从单个品牌种子色推导完整明暗色调、并能在手机 / 折叠屏 / 平板 / 桌面间丝滑变形的现代 Web/PWA 前端界面（适合邮件工单、协作文档、内容发现流、数据概览仪表盘与现代 SaaS）。
- **美学灵魂**：**源于种子色的柔和色调分层 + 友好饱满的几何圆角 + 有序自适应多窗格与弹性动效**。以带极微弱品牌色温（1%–3%）的 5 级 `Surface Container` 托起饱满胶囊与圆角窗格，用低饱和 `Secondary Container` 承载导航选中与筛选态，彻底告别生硬纯白底与满屏浓黑投影。
- **单体系独占约束（防设计冲撞）**：启用本技能后，整页的色彩角色、字体字阶、圆角阶梯、表面层级、组件形态、多窗格骨架与动效必须 **100% 唯一遵循 Material Design 3**；严禁混入其他设计体系的组件规范、直棱 0px 卡片、重毛玻璃工具栏或高密度硬黑边表格。所有 CSS 自定义属性严格限定 `--md-*` 命名空间。

---

## 2. 核心设计思想

1. **单种子色派生和谐全色阶（HCT Tonal Palette）** `[官方明文]`：由 1 个 `Seed Color` 在感知均匀的 HCT 空间自动派生 `Primary / Secondary / Tertiary / Neutral / Neutral Variant / Error` 六组色板，凭固定 Tone 明度差在数学上保障 WCAG 对比度，使背景、文字、描边与操作天然统一。
2. **用 5 级 Surface Container 替代重阴影分层** `[官方明文]`：优先以 `surfaceContainerLowest → Highest` 五阶色调区分画布、窗格、卡片与浮层（浅色越靠上略深，深色越靠上越浅）；真实投影仅克制留给 `Elevated` 卡片、FAB、Dialog 与拖拽态。
3. **5 角色 × 3 尺度排印 + 统一 State Layer** `[官方明文]`：`Display / Headline / Title / Body / Label` 行高全部对齐 `4dp` 垂直节律（M3 Expressive 另增 15 套强调字重）；所有交互态不再随意硬编码悬停色，而是统一在底色上叠加对应前景色的半透明层（Hover `8%`、Focus `10%`、Pressed `10%`、Dragged `16%`）。
4. **10 级 Shape Scale + Canonical Multi-Pane 骨架** `[官方明文]`：用 `0 / 4 / 8 / 12 / 16 / 20 / 28 / 32 / 48dp / Full` 明确组件身份；页面结构先判内容关系，归入 `List-detail`、`Supporting pane` 或 `Feed` 范式，窗格间固定 **`24dp Spacer`** 留白分隔。
5. **Emphasized 非对称节奏与 Spring 物理动效** `[官方明文]`：入场缓停（`400ms`）、退场利落（`200ms`，比入场快一倍）、同屏变形顺滑（`500ms`）；M3 Expressive 将动效拆分为 Spatial（空间位移允许轻微弹性）与 Effects（色彩/透明度强制临界阻尼 `1.0` 无过冲）。

---

## 3. 关键速查决策表

### 3.1 色彩角色与 State Layer 速查（Baseline Seed `#6750A4`，换色守住 Tone 即可）`[官方明文]`

| 核心角色（`--md-*`） | Light Tone / Hex | Dark Tone / Hex | 精确职责与使用红线 |
|---|---|---|---|
| `primary` / `on-primary` | `P40` `#6750A4` / `#FFFFFF` | `P80` `#D0BCFF` / `#381E72` | 最高优先级 Filled 按钮、开启态开关（**每屏主实心 CTA 限 1 个**） |
| `primary-container` | `P90` `#EADDFF` (`#21005D`) | `P30` `#4F378B` (`#EADDFF`) | 默认 FAB、重点提示横幅、突出摘要块 |
| `secondary-container` | `S90` `#E8DEF8` (`#1D192B`) | `S30` `#4A4458` (`#E8DEF8`) | **导航选中胶囊**、Filled Tonal 按钮、选中态 Filter Chip |
| `tertiary-container` | `T90` `#FFD8E4` (`#31111D`) | `T30` `#633B48` (`#FFD8E4`) | 互补点缀徽章、精选高亮（克制使用） |
| `surface` | `N98` `#FEF7FF` | `N6` `#141218` | 应用默认画布、静止态 Top App Bar、Outlined 卡片底 |
| `surface-container-lowest` | `N100` `#FFFFFF` | `N4` `#0F0D13` | 桌面端独立详情窗格、高聚焦编辑画布 |
| `surface-container-low` | `N96` `#F7F2FA` | `N10` `#1D1B20` | Elevated Card、Bottom Sheet、Modal Side Sheet |
| `surface-container` | `N94` `#F3EDF7` | `N12` `#211F26` | Navigation Bar/Rail、滚动后 Top App Bar、常规列表窗格 |
| `surface-container-high` | `N92` `#ECE6F0` | `N17` `#2B2930` | Basic Dialog、Search Bar、弹出 Menu |
| `surface-container-highest` | `N90` `#E6E0E9` | `N22` `#36343B` | Filled Card、Filled Text Field 底面 |
| `on-surface` / `on-surface-variant` | `N10` `#1D1B20` / `NV30` `#49454F` | `N90` `#E6E0E9` / `NV80` `#CAC4D0` | 主文字与主图标 / 副标题、占位与非激活图标 |
| `outline` / `outline-variant` | `NV50` `#79747E` / `NV80` `#CAC4D0` | `NV60` `#938F99` / `NV30` `#49454F` | 输入框与 Outlined 按钮描边 / 卡片轻描边与 1px Divider |
| `inverse-surface` / `error` | `N20` `#322F35` / `E40` `#B3261E` | `N90` `#E6E0E9` / `E80` `#F2B8B5` | Snackbar 反色浮层 / 校验失败与破坏性警告 |

- **State Layer 交互叠加** `[官方明文]`：在组件当前底色之上覆盖内容色半透明层——Hover `8%`、Focus `10%`、Pressed `10%`、Dragged `16%`；禁用态容器 `12%`、内容 `38%`。
- **品牌换色三铁律** `[Web 适配建议]`：Light 主色压稳至 `Tone 40`、大面积选中容器拉淡至 `Tone 90`；Dark 主色提亮为粉彩 `Tone 80`、深画布选 `Tone 6–12` 深炭灰而非纯黑 `#000`。

### 3.2 5×3 字体排印与 M3 Expressive 强调速查（Web `1sp = 1px`）`[官方明文]`

- **推荐字体栈** `[Web 适配建议]`：正文 `--md-font-plain: "Roboto", "Noto Sans SC", "Source Han Sans SC", system-ui, sans-serif`；品牌标题 `--md-font-brand: "Google Sans", "Plus Jakarta Sans", "Roboto", "Noto Sans SC", sans-serif`；等宽数字启用 `tabular-nums`。

| 角色 | Large（Size/LH/W/Track） | Medium | Small | Emphasized 字重 | 核心归属 |
|---|---|---|---|---|---|
| **Display** | `57/64` · 400 · `-0.25px` | `45/52` · 400 · `0` | `36/44` · 400 · `0` | `500` | Hero 标题、核心 KPI 大数字 |
| **Headline** | `32/40` · 400 · `0` | `28/36` · 400 · `0` | `24/32` · 400 · `0` | `500` | 页面主标题、Dialog 大标题 |
| **Title** | `22/28` · 400 · `0` | `16/24` · 500 · `0.15px` | `14/20` · 500 · `0.1px` | Large `500` / M·S `700` | Top App Bar、卡片头、分组头 |
| **Body** | `16/24` · 400 · `0.5px` | `14/20` · 400 · `0.25px` | `12/16` · 400 · `0.4px` | `500` | 长文正文、列表副文、辅助说明 |
| **Label** | `14/20` · 500 · `0.1px` | `12/16` · 500 · `0.5px` | `11/16` · 500 · `0.5px` | `700` | 按钮、Chip、导航标签、徽章 |

### 3.3 Shape 10 级圆角、Elevation 与高频组件基准尺寸 `[官方明文]`

| Shape Token | 圆角值 | 对应核心组件与精确基准尺寸 |
|---|---|---|
| `none` / `extra-small` | `0px` / `4px` | 全宽直边栏 / Text Field（高 `56px`，Filled 仅顶角 `4px`）、Snackbar（单行 `48px`） |
| `small` / `medium` | `8px` / `12px` | Filter·Input Chip（高 `32px`） / **标准 Card**（Elevated·Filled·Outlined，内距 `16px`）、Small FAB（`40px`） |
| `large` / `large-increased` | `16px` / `20px` | **独立内容窗格 Pane**、Standard/Extended FAB（高 `56px`）、Side Sheet（`≤400px`） / Medium FAB（`80px`） |
| `extra-large` / `32` / `48` | `28px` / `32px` / `48px` | **Basic Dialog**（宽 `280–560px`，内距 `24px`）、**Bottom Sheet 顶角**、Large FAB（`96px`） / Expressive 容器 |
| `full` | `9999px` | **全部标准按钮**（高 `40px`）、搜索框（`56px`）、**导航选中胶囊**（Bar `64×32px` / Rail `56×32px`） |

| 高频组件 | 精确尺寸与默认色阶 | 关键选型红线 |
|---|---|---|
| **Buttons（5 变体）** | 高 `40px`、圆角 `Full`、水平内距 `24px`（带图标左 `16px`） | 每屏主实心 `Filled` 限 1 个，高频主力用 `Filled Tonal`（`secondaryContainer`） |
| **FAB / Extended FAB** | Small `40px`/`12px` · Standard `56px`/`16px` · Large `96px`/`28px` | 仅承载最具建设性的唯一主动作，**严禁用于删除或破坏操作** |
| **Cards（3 变体）** | 统一 `12px` 圆角、`16px` 内距（Filled / Outlined / Elevated） | **同一信息流或网格区块内禁止混排三类卡片** |
| **Top App Bars** | Small/Center `64px` · Medium `112px` · Large `152px` | 静止态 `--md-surface`，向上滚动后过渡至 `--md-surface-container`（无硬底边） |
| **Text Fields** | 高 `56px`、圆角 `4px`（Filled 仅顶角 + `surfaceContainerHighest`） | 桌面复杂表单首选 `Outlined`，移动端轻表单可选 `Filled`，同表单不混用 |
| **Lists / Snackbar** | 单行 `56px` / 双行 `72px` / 三行 `88px` · Snackbar 单行 `48px` | Snackbar 用 `--md-inverse-surface` 反色底与 `--md-inverse-primary` 动作色 |

- **Elevation 阴影克制使用** `[官方明文]`：Level 0（`0dp`，常规平面）· Level 1（`1dp`，Elevated Card/Bottom Sheet）· Level 2（`3dp`，Menu）· Level 3（`6dp`，FAB/Dialog/Snackbar）· Level 4–5（`8–12dp`，仅用于 Hover 升阶或 Dragged 拖拽态）。

### 3.4 5 档窗口断点与三大 Canonical Layouts 速查 `[官方明文]`

| 窗口断点（`1dp≈1px`） | 外边距 | 窗格数与固定宽 | 推荐导航组件 |
|---|---|---|---|
| **Compact** (`< 600px`) | `16px` | `1` 窗格（单栏钻取） | 底部 `Navigation Bar`（高 `80px`） |
| **Medium** (`600 – 839px`) | `24px` | `1` 或 `2` 窗格 | 左侧 `Navigation Rail`（宽 `80px`） |
| **Expanded** (`840 – 1199px`) | `24px` | `2` 窗格并排 + `24px Spacer` | 左侧 `Navigation Rail`（宽 `80px`） |
| **Large** (`1200 – 1599px`) | `24px` | `2–3` 窗格（固定栏默认 `412px`） | 展开 `Navigation Rail` 或 `360px` 常驻抽屉 |
| **Extra-large** (`≥ 1600px`) | `24px` | `2–3` 窗格（正文/表单限宽防拉伸） | 展开 `Navigation Rail` 或 `360px` 常驻抽屉 |

- **三大 Canonical 范式选型** `[官方明文]`：**List-detail**（列表项决定可独立阅读的详情，Expanded+ 并排配 `Drag Handle`）；**Supporting pane**（辅助区依附主任务，Expanded+ 约 `70/30`，Compact 转 `28px` 顶角 `Bottom Sheet`）；**Feed**（同级卡片发现流，1→2→4 列自适应）。
- **Web 净宽扣除法则** `[Web 适配建议]`：切换双窗格前先扣除导航宽与两侧外边距，确认剩余净宽 `≥ 窗格A最小宽 + 24px + 窗格B最小宽` 再展开并排。

### 3.5 Emphasized / Standard 动效与 Expressive Spring 速查 `[官方明文]`

| 动效类别 | 曲线 / Spring 参数 | 时长（Token） | 核心适用场景 |
|---|---|---|---|
| **入场（Enter）** | `cubic-bezier(0.05, 0.7, 0.1, 1)` | `400ms` (`medium4`) | Dialog、Bottom Sheet、Drawer、新页面进入 |
| **退场（Exit）** | `cubic-bezier(0.3, 0, 0.8, 0.15)` | `200ms` (`short4`) | 浮层关闭、抽屉收起（退场速度是入场两倍） |
| **同屏大变形** | `cubic-bezier(0.2, 0, 0, 1)` | `500ms` (`long2`) | Container Transform 容器展开、窗格显隐切换 |
| **常规与微交互** | `cubic-bezier(0.2, 0, 0, 1)` / `(0,0,0,1)` | `100–300ms` (`short2`–`medium2`) | State Layer、导航胶囊切换、开关与筛选 Chip |
| **Expressive Spring** | Spatial `k=800/380/200, ζ=0.6–0.8` · Effects `ζ=1.0` | 物理驱动（无固定时长） | 空间几何位移允许微回弹，色彩/透明度强制无过冲 |

---

## 4. 按需阅读路由表（设计包分册导航）

执行页面生成、品牌换肤、组件还原或代码审查前，按任务类型精准查阅对应分册：

| 任务场景 | 查阅路径 | 核心内容 |
|---|---|---|
| **直接引入 CSS 变量 / 明暗主题 / 自定义品牌换肤** | [resources/tokens.css](resources/tokens.css) | 完整 `--md-*` 生产令牌（Light/Dark 33 项 Color Roles、State Layers、15 级字阶、10 级 Shape、Elevation 0–5、8dp 间距、5 档断点、7 曲线 + 16 时长 + Spring 令牌与换肤指南） |
| **品牌种子色推演、Surface 分层、对比度与中文排印** | [references/color-typography.md](references/color-typography.md) | HCT 色板推演、Light/Dark Tone 对照表、5 级 Surface 规律、State Layer `color-mix` 配方、蓝/绿/暖橙换肤示范、WCAG 标准、30 套字阶与 CJK 排印微调 |
| **高保真还原具体组件与交互态** | [references/components.md](references/components.md) | Buttons、FAB/Extended FAB、3 类 Cards、Navigation Bar/Rail/Drawer、Top App Bars、Filled/Outlined Text Fields、Chips、Dialogs/Bottom·Side Sheets、Lists/Dividers/Badges/Snackbar/Progress 尺寸与 CSS 配方 |
| **规划自适应多窗格、Drag Handle 与过渡动效** | [references/layout-motion.md](references/layout-motion.md) | 7 大布局要素、5 档断点与高度分级、3 大 Canonical Layouts 逐断点矩阵与状态连续性、360/412dp 吸附调宽、16 档 Duration、Expressive/Standard Spring 表、四大过渡与 Reduce Motion 降级 |
| **快速构建典型页面或评审整页信息架构** | [references/page-patterns.md](references/page-patterns.md) | 5 类页面完整宽窄屏文字线框、色阶配方与取舍：工单收件箱、文档评论协作台、内容发现信息流、数据指标概览页、创建/设置表单页 |

---

## 5. 标准执行工作流与最小接入骨架

### 5.1 设计 / 实现 / 审查三步法
1. **定骨架与色阶**：先判定页面属于 `List-detail`、`Supporting pane`、`Feed` 还是限宽单列（表单/概览），引入 `resources/tokens.css` 并明确画布与各窗格对应的 `surfaceContainer*` 层级。
2. **选组件与状态**：对照 `references/components.md`，确保同区卡片不混排、输入框风格统一、核心 CTA 仅 1 个 `Filled` 主按钮、导航与筛选选中态采用 `--md-secondary-container` 胶囊。
3. **验断点与动效**：按 `599 / 840 / 1200 / 1600px` 实测切换，确认收窄/展开时选中项与草稿连续、拖拽吸附与弹窗关闭焦点回落、`prefers-reduced-motion` 下无晕眩位移。

### 5.2 最小开箱即用 CSS 骨架（依赖 `resources/tokens.css`）`[Web 适配建议]`
```css
@import "./resources/tokens.css";

body {
  margin: 0;
  background: var(--md-surface-container);
  color: var(--md-on-surface);
  font-family: var(--md-font-plain);
}
.md-shell {
  display: grid;
  grid-template-columns: var(--md-nav-rail-width) var(--md-pane-fixed-default) 1fr;
  gap: var(--md-pane-spacer);
  padding: var(--md-margin-expanded);
  min-height: 100vh;
  box-sizing: border-box;
}
.md-pane {
  background: var(--md-surface-container-lowest);
  border-radius: var(--md-shape-large);
  padding: var(--md-space-6);
}
@media (max-width: 839px) {
  .md-shell { grid-template-columns: 1fr; padding: var(--md-margin-compact); }
}
```

---

## 6. 去 AI 感核心审查清单（交付前逐项核对）

| 维度 | 常见 AI 感缺陷 | M3 修正标准 |
|---|---|---|
| **表面与阴影** | 纯白 `#FFF` 画布叠纯白卡片，靠重黑阴影硬撑纵深 | 底画布用 `--md-surface` / `--md-surface-container`，独立窗格用 `--md-surface-container-lowest`，同区卡片只用一类（Filled / Outlined / Elevated） |
| **强调色克制** | 导航激活、筛选芯片、多个按钮全铺满高饱和主色块 | 仅唯一主 CTA 用 `--md-primary`；导航选中胶囊、Tonal 按钮、选中 Chip 统一用低饱和 `--md-secondary-container` |
| **圆角语义** | 按钮、卡片、弹窗一律 `border-radius: 8px` 缺乏识别度 | 按钮/胶囊 `9999px`、Chip `8px`、标准卡片 `12px`、窗格/FAB `16px`、Dialog/Bottom Sheet `28px` |
| **排印与状态层** | 按钮用 16px Regular，Hover 随意硬编码不协调底色 | 按钮严格 `Label Large (14px/500)`；交互态统一叠加 `8% / 10% / 16%` 前景 State Layer |
| **多窗格与留白** | 多栏之间用 1px 黑线贴死，或超宽屏表单拉满 1600px | 窗格间隔固定 `24px Spacer`，Large+ 固定列表默认 `412px`，单栏表单/正文限宽居中（`600–720px`） |
| **动效与无障碍** | 全站千篇一律 `0.3s ease`，退场拖沓且无降级 | 入场 `400ms` 缓出 / 退场 `200ms` 加速 / 微交互 `100–150ms`，落实 `48×48px` 触控热区与 Reduce Motion 降级 |

---

## 7. 官方权威来源
- [Material Design 3 · Color System & Roles](https://m3.material.io/styles/color/roles) | [Typography Type Scale](https://m3.material.io/styles/typography/type-scale-tokens) | [Shape Scale](https://m3.material.io/styles/shape/shape-scale-tokens) | [Elevation Tokens](https://m3.material.io/styles/elevation/tokens)
- [Material Design 3 · Motion Physics & Overview](https://m3.material.io/styles/motion/overview) | [Easing & Duration Tokens](https://m3.material.io/styles/motion/easing-and-duration/tokens-specs)
- [Material Design 3 · Window Size Classes](https://m3.material.io/foundations/layout/applying-layout/window-size-classes) | [Canonical Layouts](https://m3.material.io/foundations/layout/canonical-examples/overview) | [Parts of Layout](https://m3.material.io/foundations/layout/understanding-layout/parts-of-layout) | [Components](https://m3.material.io/components)
- [Android Developers · Material 3 Adaptive Layouts](https://developer.android.com/develop/ui/compose/layouts/adaptive/canonical-layouts)

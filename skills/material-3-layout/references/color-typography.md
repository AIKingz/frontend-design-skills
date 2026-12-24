# Material Design 3 色彩与字体排印深度手册

> **依据标注**：`[官方明文]`（核验自 `m3.material.io/styles/color/*`、`m3.material.io/styles/typography/*` 与 Android M3 官方文档）、`[示例归纳]`（从 M3 Baseline Theme 与官方多端参考实现归纳）、`[Web 适配建议]`（Web/CJK 落地实践）。
> **配套令牌文件**：所有 CSS 变量均定义于 [tokens.css](../resources/tokens.css)，统一使用 `--md-*` 前缀。

---

## 第一部分：色彩体系（Color System）

### 1. HCT 色彩空间与 Tonal Palette 推演逻辑 `[官方明文]`

Material Design 3 抛弃了传统 RGB/HSL 手工调色，引入感知均匀的 **HCT（Hue 色相 / Chroma 彩度 / Tone 明度）** 色彩空间：
- **Hue（0°–360°）**：决定色相位置。
- **Chroma（0–120+）**：决定色彩饱和鲜艳度。
- **Tone（0–100）**：决定感知亮度（`0` 为纯黑，`100` 为纯白）。**关键性质：只要两个颜色的 Tone 差值固定，无论色相如何变化，二者的 WCAG 亮度对比度在数学上就具有高度可预测性。**

从一个品牌 **Seed Color（种子色）** 出发，M3 自动派生 5 组 **Tonal Palette**（每组含 `0, 4, 6, 10, 12, 17, 20, 22, 24, 30, 40, 50, 60, 70, 80, 87, 90, 92, 94, 95, 96, 98, 99, 100` 等明度台阶）：

| Key Color 色板 | 色相来源 | 彩度策略 | 承担角色 |
|---|---|---|---|
| **Primary** | 种子色主色相 | 高彩度（默认约 40–48） | 全页最高优先级动作、FAB、激活态 |
| **Secondary** | 同种子色色相 | 低彩度（约 16） | 导航选中胶囊、Tonal 按钮、Filter Chip |
| **Tertiary** | 种子色色相旋转约 +60° | 中彩度（约 24） | 平衡对比点缀、提醒徽章、辅助高亮 |
| **Neutral** | 同种子色色相 | 极低彩度（约 4–6） | 页面背景、5 级 Surface Container、主文字 |
| **Neutral Variant** | 同种子色色相 | 微低彩度（约 8） | 副文字/图标（`onSurfaceVariant`）、描边（`outline`） |
| **Error** | 固定语义红（约 25°） | 高彩度（约 84） | 表单错误、危险删除与告警 |

> **为什么 M3 页面看起来天然和谐？** `[示例归纳]` 因为连 `Neutral` 浅灰/深灰底面都携带 1%–3% 的品牌色温（微紫、微蓝或微绿），彻底消灭“生硬纯白 `#FFFFFF` + 冷死灰 `#E5E5E5` + 突兀高饱和按钮”的拼凑感。

---

### 2. 完整 33 项 Color Roles 精确职责与 Light / Dark Tone 映射 `[官方明文]`

下表以 M3 官方 Baseline Theme（种子色 `#6750A4`）为基准，同时列出 **HCT Tone 映射编号**（`P`=Primary、`S`=Secondary、`T`=Tertiary、`E`=Error、`N`=Neutral、`NV`=Neutral Variant），替换任何品牌色时严格沿用同一 Tone 编号即可保证无障碍对比度：

#### 2.1 强调色与语义色组（16 项）

| Color Role（CSS 变量） | Light Tone / Hex | Dark Tone / Hex | 精确职责与禁用边界 |
|---|---|---|---|
| `primary` (`--md-primary`) | `P40` `#6750A4` | `P80` `#D0BCFF` | 最高优先级 CTA（Filled Button）、开启态 Switch、聚焦输入下划线。**一屏主实心按钮克制在 1 个** |
| `onPrimary` (`--md-on-primary`) | `P100` `#FFFFFF` | `P20` `#381E72` | 置于 `primary` 填充上的文字与图标（深色模式下为深色文字，非纯白） |
| `primaryContainer` (`--md-primary-container`) | `P90` `#EADDFF` | `P30` `#4F378B` | 次一级柔和主色容器：默认 FAB、重点提示横幅、核心状态卡片底 |
| `onPrimaryContainer` (`--md-on-primary-container`) | `P10` `#21005D` | `P90` `#EADDFF` | 置于 `primaryContainer` 之上高对比文字与图标 |
| `secondary` (`--md-secondary`) | `S40` `#625B71` | `S80` `#CCC2DC` | 次要强调文本、图标或低调组件填充 |
| `onSecondary` (`--md-on-secondary`) | `S100` `#FFFFFF` | `S20` `#332D41` | 置于 `secondary` 之上的文字与图标 |
| `secondaryContainer` (`--md-secondary-container`) | `S90` `#E8DEF8` | `S30` `#4A4458` | **M3 灵魂角色**：Navigation Bar/Rail/Drawer 选中胶囊、Filled Tonal 按钮、选中态 Filter Chip |
| `onSecondaryContainer` (`--md-on-secondary-container`) | `S10` `#1D192B` | `S90` `#E8DEF8` | 置于 `secondaryContainer` 之上的激活图标与标签 |
| `tertiary` (`--md-tertiary`) | `T40` `#7D5260` | `T80` `#EFB8C8` | 互补平衡强调色，用于区分主次的信息亮点或次级操作 |
| `onTertiary` (`--md-on-tertiary`) | `T100` `#FFFFFF` | `T20` `#492532` | 置于 `tertiary` 之上的文字与图标 |
| `tertiaryContainer` (`--md-tertiary-container`) | `T90` `#FFD8E4` | `T30` `#633B48` | 柔和点缀容器（如精选推荐标签、特殊类别徽章、补充 FAB 变体） |
| `onTertiaryContainer` (`--md-on-tertiary-container`) | `T10` `#31111D` | `T90` `#FFD8E4` | 置于 `tertiaryContainer` 之上的文字与图标 |
| `error` (`--md-error`) | `E40` `#B3261E` | `E80` `#F2B8B5` | 错误文字、校验失败描边、危险删除主动作、小红点 Badge |
| `onError` (`--md-on-error`) | `E100` `#FFFFFF` | `E20` `#601410` | 置于 `error` 之上的文字与图标 |
| `errorContainer` (`--md-error-container`) | `E90` `#F9DEDC` | `E30` `#8C1D18` | 错误提示条、破坏性确认卡片的柔和警示底 |
| `onErrorContainer` (`--md-on-error-container`) | `E10` `#410E0B` | `E90` `#F9DEDC` | 置于 `errorContainer` 之上的警示文字与图标 |

#### 2.2 表面、容器、边界与反色组（17 项 + Fixed 角色）

| Color Role（CSS 变量） | Light Tone / Hex | Dark Tone / Hex | 精确职责 |
|---|---|---|---|
| `surface` (`--md-surface`) | `N98` `#FEF7FF` | `N6` `#141218` | 应用默认画布背景、静止态 Top App Bar、Outlined Card 底面 |
| `surfaceDim` (`--md-surface-dim`) | `N87` `#DED8E1` | `N6` `#141218` | 在明暗主题下始终偏暗的基底面（适合多窗格最底层大背景） |
| `surfaceBright` (`--md-surface-bright`) | `N98` `#FEF7FF` | `N24` `#3B383E` | 在明暗主题下始终偏亮的表面（如深色模式下高亮内容区） |
| `surfaceContainerLowest` (`--md-surface-container-lowest`) | `N100` `#FFFFFF` | `N4` `#0F0D13` | 最低对比/最纯净容器：桌面端独立详情窗格、高聚焦编辑画布 |
| `surfaceContainerLow` (`--md-surface-container-low`) | `N96` `#F7F2FA` | `N10` `#1D1B20` | 低抬升容器：Elevated Card、Modal Bottom Sheet、标准 Side Sheet |
| `surfaceContainer` (`--md-surface-container`) | `N94` `#F3EDF7` | `N12` `#211F26` | **默认推荐容器**：Navigation Bar/Rail、滚动后 Top App Bar、常规列表窗格 |
| `surfaceContainerHigh` (`--md-surface-container-high`) | `N92` `#ECE6F0` | `N17` `#2B2930` | 高强调容器：Basic Dialog、Search Bar、弹出 Menu、Date/Time Picker |
| `surfaceContainerHighest` (`--md-surface-container-highest`) | `N90` `#E6E0E9` | `N22` `#36343B` | 最高对比容器：Filled Card、Filled Text Field 底面、Switch 关闭轨道 |
| `onSurface` (`--md-on-surface`) | `N10` `#1D1B20` | `N90` `#E6E0E9` | 主标题、正文、主要图标（严禁直接写死 `#000000`） |
| `onSurfaceVariant` (`--md-on-surface-variant`) | `NV30` `#49454F` | `NV80` `#CAC4D0` | 副标题、辅助说明、非激活导航图标与标签、占位提示 |
| `outline` (`--md-outline`) | `NV50` `#79747E` | `NV60` `#938F99` | 需清晰辨识的边界：Outlined Button/Text Field 边框、Checkbox 边框 |
| `outlineVariant` (`--md-outline-variant`) | `NV80` `#CAC4D0` | `NV30` `#49454F` | 装饰性细分隔线（Divider）、Outlined Card 轻边框 |
| `inverseSurface` (`--md-inverse-surface`) | `N20` `#322F35` | `N90` `#E6E0E9` | 与当前主题反相的浮层底：Snackbar、Plain Tooltip |
| `inverseOnSurface` (`--md-inverse-on-surface`) | `N95` `#F5EFF7` | `N20` `#322F35` | `inverseSurface` 之上的文字与图标 |
| `inversePrimary` (`--md-inverse-primary`) | `P80` `#D0BCFF` | `P40` `#6750A4` | `inverseSurface` 上的可点击操作（如 Snackbar 的“撤销”按钮） |
| `scrim` (`--md-scrim`) | `N0` `#000000` | `N0` `#000000` | 模态弹窗/抽屉背板遮罩（叠加 `32%` 透明度 `--md-scrim-opacity`） |
| `shadow` (`--md-shadow`) | `N0` `#000000` | `N0` `#000000` | Elevation 投影基色 |

> **Fixed 角色补充** `[官方明文]`：`primaryFixed`（`P90`）、`primaryFixedDim`（`P80`）、`onPrimaryFixed`（`P10`）、`onPrimaryFixedVariant`（`P30`）以及对应的 `secondaryFixed*` / `tertiaryFixed*`，在 Light 与 Dark 模式下保持完全相同的色值，适用于需要固定视觉锚点的封面徽标或媒体浮层控件。

---

### 3. 5 级 Surface Container 替代重阴影分层规律 `[官方明文]`

Light 与 Dark 模式下 Surface Container 的明度演变方向相反，但**语义层级完全一致**：

```text
层级由低（背景）到高（前景浮层）：
  surfaceContainerLowest  →  surfaceContainerLow  →  surfaceContainer  →  surfaceContainerHigh  →  surfaceContainerHighest
  Light Tone:  100 (最白)         96                    94                     92                     90 (微加深)
  Dark  Tone:    4 (最深)         10                    12                     17                     22 (微提亮)
```

**分层黄金法则** `[示例归纳]`：
1. **桌面多窗格骨架**：最底层应用框架用 `surfaceContainer`（承载左侧 Navigation Rail 与顶部工具区），主内容窗格与详情窗格抬出为 `surfaceContainerLowest` + `16px` 圆角，零阴影即可呈现通透的窗格层次。
2. **单页仪表盘与卡片**：页面底用 `surface`，低交互分组用 `surfaceContainerLow`，高交互悬浮组件（如 Search Bar、Dialog）用 `surfaceContainerHigh`，需要明显填充的紧凑块（Filled Card / 输入框）用 `surfaceContainerHighest`。
3. **阴影克制**：仅 `Elevated Card`（Level 1）、`Menu / Top Bar 浮态`（Level 2）、`FAB / Dialog`（Level 3）叠真实阴影；深色模式下人眼对阴影不敏感，层次完全靠 `Tone 4 → 22` 的明度阶梯表达。

---

### 4. State Layers 交互叠加规则 `[官方明文]` + `[Web 适配建议]`

M3 不为每个按钮单独发明一套 `hover-bg` 颜色，而是在组件现有底色之上叠加一层**与内容同色（Content Color）的半透明遮罩**：

| 交互状态 | 官方透明度 | 叠加颜色来源 | 适用说明 |
|---|---|---|---|
| **Hover（悬停）** | `8%` (`0.08`) | 组件内容色（如 Filled 按钮叠 `onPrimary`，Outlined/Text 叠 `primary` 或 `onSurface`） | 桌面指针悬停反馈 |
| **Focus（聚焦）** | `10%` (`0.10`) | 同上（配 `2px–3px` 焦点环保障键盘可达性） | 键盘 `Tab` 聚焦态 |
| **Pressed（按下）** | `10%` (`0.10`) | 同上（移动端伴随 Ripple 扩散；注：早期规范曾用 `12%`，现行 M3 统一为 `10%`） | 点击/触控按压态 |
| **Dragged（拖拽）** | `16%` (`0.16`) | 同上（常配合 Elevation 升阶至 Level 4/5） | 列表重排、卡片拖拽 |
| **Disabled（禁用）** | 容器 `12%` / 内容 `38%` | 均基于 `onSurface` 计算 | 不可用按钮/输入框 |

**纯 CSS 落地配方（现代浏览器 `color-mix` / 伪元素双方案）** `[Web 适配建议]`：

```css
/* 方案 A：伪元素 State Layer（推荐，不改变原背景与圆角裁切） */
.md-interactive {
  position: relative;
  overflow: hidden;
}
.md-interactive::after {
  content: "";
  position: absolute;
  inset: 0;
  background-color: currentColor; /* 自动继承组件内容色 */
  opacity: 0;
  pointer-events: none;
  transition: opacity var(--md-motion-state-layer);
}
.md-interactive:hover::after { opacity: var(--md-state-hover-opacity); }
.md-interactive:focus-visible::after { opacity: var(--md-state-focus-opacity); }
.md-interactive:active::after { opacity: var(--md-state-pressed-opacity); }

/* 方案 B：CSS color-mix 直接混合背景（适合无溢出裁切限制场景） */
.md-tonal-btn {
  background-color: var(--md-secondary-container);
  color: var(--md-on-secondary-container);
}
.md-tonal-btn:hover {
  background-color: color-mix(
    in srgb,
    var(--md-secondary-container),
    var(--md-on-secondary-container) 8%
  );
}
```

---

### 5. 如何用任意品牌种子色配出不刺眼的专业配色 `[Web 适配建议]`

当产品不使用默认紫色 `#6750A4` 时，遵循以下 4 条自检准则即可 100% 保留 M3 高级感：
1. **严格守住 Tone，而非照抄品牌 Logo 霓虹色**：品牌 Logo 若是极亮荧光蓝或亮黄，不可直接铺满按钮或大背景——在 Light Mode 下把 `primary` 压稳到 `Tone 40`，把大面积选中底（`primaryContainer` / `secondaryContainer`）拉淡到 `Tone 90`。
2. **Dark Mode 严禁高饱和纯色压黑底**：深色模式下必须把 `primary` 提亮并降彩至 `Tone 80`（粉彩色），画布用 `Tone 6` 深炭灰而非纯黑 `#000000`，文字用 `Tone 90` 柔白而非刺眼 `#FFFFFF`。
3. **三套可直接套用的非紫色品牌示范** `[示例归纳]`：

| 品牌风格 | Light `primary` / `primaryContainer` / `secondaryContainer` / `surface` | Dark `primary` / `primaryContainer` / `secondaryContainer` / `surface` |
|---|---|---|
| **云端商务蓝** | `#1A73E8` / `#D3E3FD` / `#DCE2F9` / `#F8F9FF` | `#A8C7FA` / `#0842A0` / `#3F4759` / `#111318` |
| **自然医疗/协作绿** | `#1E6B52` / `#A8F2D3` / `#CFE9DC` / `#F5FBF7` | `#8CD6B7` / `#00513B` / `#354B41` / `#0F1512` |
| **温暖创意琥珀** | `#8D4E2A` / `#FFDBCA` / `#F4DDD2` / `#FFF8F6` | `#FFB68E` / `#703715` / `#5B4033` / `#19120E` |

---

### 6. WCAG 无障碍对比度标准 `[官方明文]`

M3 HCT Tone 映射天然对齐 WCAG 2.1 AA（以及可选 Medium/High Contrast 方案对齐 AAA）：
- **常规正文与标签（`< 18px` 或 `< 14px Bold`）**：对比度 `≥ 4.5:1`（HCT Tone 差 `≥ 40` 满足 3:1，`≥ 50` 稳定跨越 4.5:1；例如 `primary (40)` 与 `onPrimary (100)` 差值 `60`，`surface (98)` 与 `onSurface (10)` 差值 `88`）。
- **大号标题（`≥ 24px` 或 `≥ 19px Bold`）及交互边界（输入框边框、图标、状态指示器）**：对比度 `≥ 3.0:1`（例如 `outline (50)` 在 `surface (98)` 上 Tone 差 `48`，稳定大于 3:1）。
- **装饰性细线除外**：`outlineVariant (80)` 在 `surface (98)` 上仅作视觉分组辅助，**不得用来承载唯一的信息或交互边界**。

---

## 第二部分：字体排印手册（Typography）

### 1. 官方字体栈与 Web 加载策略 `[官方明文]` + `[Web 适配建议]`

- **Plain Font（正文与界面控件）**：官方基准为 **Roboto**；中英文混排 Web 端使用：
  `--md-font-plain: "Roboto", "Noto Sans SC", "Source Han Sans SC", system-ui, sans-serif;`
- **Brand / Expressive Font（大标题与品牌数字）**：Google 生态常配 **Google Sans / Roboto Flex**（支持 `opsz` 光学尺寸、`wght` 字重、`wdth` 字宽可变轴）；开源 Web 替代推荐 `"Plus Jakarta Sans"` 或 `"Noto Sans SC"` 配合较重字重。
- **Monospace Font（代码、工单号、对齐金额）**：`--md-font-mono: "Roboto Mono", ui-monospace, monospace;`；常规数字列启用 `font-variant-numeric: tabular-nums;`。

---

### 2. 完整 5×3 标准字阶 + M3 Expressive 强调变体数值表 `[官方明文]`

M3 Expressive 将字阶扩展为 **30 套样式**：15 套日常 Baseline 样式 + 15 套高强调 Emphasized 样式（Web 按 `1sp = 1px` 映射）：

| Role | Scale | Size | Line Height | Baseline Weight | Emphasized Weight (M3 Expressive) | Tracking (拉丁文) | 典型适用场景 |
|---|---|---|---|---|---|---|---|
| **Display** | Large | `57px` | `64px` | `400` | `500` | `-0.25px` | 首页 Hero 标语、全屏欢迎大数字 |
| **Display** | Medium | `45px` | `52px` | `400` | `500` | `0px` | 核心 KPI 仪表盘主数字、大屏标题 |
| **Display** | Small | `36px` | `44px` | `400` | `500` | `0px` | 卡片重点大数字、二级页面主标语 |
| **Headline** | Large | `32px` | `40px` | `400` | `500` | `0px` | Large Top App Bar 展开标题、文档主标题 |
| **Headline** | Medium | `28px` | `36px` | `400` | `500` | `0px` | Medium Top App Bar 展开标题、区块大标题 |
| **Headline** | Small | `24px` | `32px` | `400` | `500` | `0px` | Dialog 标题、空状态标题、详情页主标题 |
| **Title** | Large | `22px` | `28px` | `400` | `500` | `0px` | Small/Center-aligned Top App Bar 标题、面板头 |
| **Title** | Medium | `16px` | `24px` | `500` | `700` | `+0.15px` | 卡片主标题、列表核心项标题、弹窗子区块 |
| **Title** | Small | `14px` | `20px` | `500` | `700` | `+0.1px` | 分组小标题、导航分组标题、紧凑列表标题 |
| **Body** | Large | `16px` | `24px` | `400` | `500` | `+0.5px` | 长文正文、表单输入文本、详情页主要描述 |
| **Body** | Medium | `14px` | `20px` | `400` | `500` | `+0.25px` | 常规列表副文、卡片摘要、弹窗正文、评论内容 |
| **Body** | Small | `12px` | `16px` | `400` | `500` | `+0.4px` | 时间戳、输入框辅助/错误说明、图表坐标轴 |
| **Label** | Large | `14px` | `20px` | `500` | `700` | `+0.1px` | **所有标准按钮文字**、Filter/Input Chip、主 Tab |
| **Label** | Medium | `12px` | `16px` | `500` | `700` | `+0.5px` | Navigation Bar / Rail 标签、次级 Chip、状态标签 |
| **Label** | Small | `11px` | `16px` | `500` | `700` | `+0.5px` | 数字徽章（Badge）、微型元信息标注 |

---

### 3. 字重、行高与 Tracking 规律 `[官方明文]` + `[Web 适配建议]`

1. **4dp 垂直节律对齐** `[官方明文]`：全部 15 级字阶的 `line-height`（`16 / 20 / 24 / 28 / 32 / 36 / 40 / 44 / 52 / 64px`）均为 `4px` 整数倍，确保多行文本、图标和容器高度严丝合缝落在 4dp/8dp 网格上。
2. **字号越小 Tracking 越松，字号越大越紧** `[官方明文]`：`Display Large` 采用 `-0.25px` 紧凑字距避免大字松散，`Body/Label Small` 放宽至 `+0.4px ~ +0.5px` 提升小字易读性。
3. **字重分工**：Baseline 下大号标题靠字号取胜（`400` 显轻盈通透），小号标题与组件标签用 `500` 保证可扫描性；在 M3 Expressive 场景（选中导航项、核心 KPI、重点卡片标题）升级为对应 Emphasized 字重（`500` 或 `700`）。

---

### 4. 中英文 Web 排印适配要点 `[Web 适配建议]`

直接把拉丁文参数原封不动套在中文上会出现行距略紧或字距发散，建议在 Web 中文界面中做以下微调（不改变 M3 字阶角色结构）：
- **中文 Tracking 归零或减半**：汉字本身为等宽方块字，在纯中文段落或标签中将 `Body Large (+0.5px)` / `Label Medium (+0.5px)` 调整为 `0px ~ 0.15px`，保留英文/数字场景下的原 Tracking。
- **中文长文行高补偿**：纯中文长篇阅读（如文档编辑、工单详情长文）可将 `Body Large` 行高从 `24px (1.5)` 微增至 `26px–28px (1.625–1.75)`，`Body Medium` 从 `20px` 微增至 `22px`，仍维持 `2px/4px` 节律。
- **标题行宽控制**：桌面宽屏详情页的阅读区正文最大行宽控制在 `60ch–72ch`（约 `640px–760px`），避免超宽屏单行扫视疲劳。
- **抗锯齿与字重清晰度**：开启 `-webkit-font-smoothing: antialiased; text-rendering: optimizeLegibility;`，中文若缺失 `500` 字重文件，确保加载 `Noto Sans SC` 的 `400 / 500 / 700` 三个子集，避免浏览器假粗体（faux bold）发糊。

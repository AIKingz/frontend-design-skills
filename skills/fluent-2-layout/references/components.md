# Microsoft Fluent 2 · 核心组件视觉与交互解剖手册

> **依据标注说明**：`[官方明文]`（Fluent 2 造型/色彩/组件官方规范）、`[示例归纳]`（Fluent UI React v9 `@fluentui/react-components` 默认组件视觉与尺寸参数）、`[Web 适配建议]`（脱离 React 框架、直接使用 `--f2-*` CSS Tokens 复刻纯正 Fluent 2 质感的标准配方）。

---

## 1. Buttons（按钮家族与 SplitButton）

### 视觉规格与五种外观层级 `[官方明文]` + `[示例归纳]`
- **尺寸与圆角**：默认 `medium` 高度 `32px`、水平内边距 `12px`、字号 `Body 1 Strong (14px/20px 600)`、圆角 `4px`（`--f2-radius-md`）；`small` 高度 `24px`（圆角 `4px`）；`large` 高度 `40px`、圆角 **`8px`**（`--f2-radius-lg`，大按钮专属）。移动端或触控场景保持热区 `≥ 44×44px`。
- **五种官方 `appearance`**：
  1. **`primary`（主操作）**：品牌色填充 `--f2-color-brand-bg` + 纯白文字 `--f2-color-neutral-fg-on-brand`，无外描边；单容器内限用 1 个。
  2. **`secondary`（默认常规）**：白底 `--f2-color-neutral-bg-1` + `1px` 细描边 `--f2-color-neutral-stroke-1` + 主文字色 `--f2-color-neutral-fg-1`（悬停底色加深至 `#F5F5F5`、边框加深至 `#C7C7C7`）。
  3. **`outline`（描边轻量）**：透明底色 + `1px` 描边 `--f2-color-neutral-stroke-1`，适合有色或微灰背景。
  4. **`subtle`（弱化幽灵）**：静止透明无描边，悬停才浮现 `--f2-color-subtle-bg-hover`，广泛用于 Command Bar 与卡片次要操作。
  5. **`transparent`（纯文本/图标）**：全态无背景无描边，仅靠文字/图标色变反馈，用于内联轻量操作。
- **SplitButton 拼接去圆角法则** `[官方明文]`：左侧主动作按钮与右侧下拉触发按钮共享一个容器，**两者相接的内侧边角强制去圆角（`0px`）**，中间用 `1px` 细分割线衔接，彻底消除按钮中间的三角缺口。

```css
/* Fluent 2 Button 基础与 Primary / Secondary / SplitButton 配方 [示例归纳 + Web 适配建议] */
.f2-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--f2-space-h-s-nudge); /* 6px 图标文字校准间距 */
  min-height: 32px;
  padding: 5px var(--f2-space-h-m);
  border-radius: var(--f2-radius-md);
  border: var(--f2-stroke-thin) solid var(--f2-color-neutral-stroke-1);
  background: var(--f2-color-neutral-bg-1);
  color: var(--f2-color-neutral-fg-1);
  font-family: var(--f2-font-sans);
  font-size: var(--f2-font-size-body-1);
  line-height: var(--f2-line-height-body-1);
  font-weight: var(--f2-font-weight-body-1-strong);
  cursor: pointer;
  transition:
    background-color var(--f2-duration-faster) var(--f2-curve-easy-ease),
    border-color var(--f2-duration-faster) var(--f2-curve-easy-ease),
    color var(--f2-duration-faster) var(--f2-curve-easy-ease);
}
.f2-btn:hover {
  background: var(--f2-color-neutral-bg-1-hover);
  border-color: var(--f2-color-neutral-stroke-1-hover);
}
.f2-btn:active {
  background: var(--f2-color-neutral-bg-1-pressed);
  border-color: var(--f2-color-neutral-stroke-1-pressed);
}
.f2-btn:focus-visible {
  outline: var(--f2-stroke-thick) solid var(--f2-color-stroke-focus-2);
  outline-offset: 2px;
}

.f2-btn--primary {
  background: var(--f2-color-brand-bg);
  border-color: transparent;
  color: var(--f2-color-neutral-fg-on-brand);
}
.f2-btn--primary:hover {
  background: var(--f2-color-brand-bg-hover);
}
.f2-btn--primary:active {
  background: var(--f2-color-brand-bg-pressed);
}

.f2-btn--subtle {
  background: var(--f2-color-subtle-bg);
  border-color: transparent;
  color: var(--f2-color-neutral-fg-2);
}
.f2-btn--subtle:hover {
  background: var(--f2-color-subtle-bg-hover);
  color: var(--f2-color-neutral-fg-1);
}

/* SplitButton 拼接处强制 0px 去圆角 [官方明文] */
.f2-split-btn {
  display: inline-flex;
  align-items: stretch;
}
.f2-split-btn > .f2-btn:first-child {
  border-top-right-radius: var(--f2-radius-none);
  border-bottom-right-radius: var(--f2-radius-none);
  border-right-width: 0;
}
.f2-split-btn > .f2-btn:last-child {
  border-top-left-radius: var(--f2-radius-none);
  border-bottom-left-radius: var(--f2-radius-none);
  padding-inline: var(--f2-space-h-s);
  position: relative;
}
.f2-split-btn > .f2-btn:last-child::before {
  content: "";
  position: absolute;
  left: 0;
  top: 6px;
  bottom: 6px;
  width: var(--f2-stroke-thin);
  background: currentColor;
  opacity: 0.28;
}
```

---

## 2. Command Bar & Toolbar（命令栏与工具条溢出收纳）

### 视觉规格与交互机制 `[官方明文]` + `[示例归纳]`
- **定位与层次**：位于主工作区顶部（高度 `40px`–`44px`），承载新建、上传、共享、导出、筛选、视图切换等高频页面级命令。在 Light Mode 中常使用 `--f2-color-neutral-bg-1` 配底边 `1px --f2-color-neutral-stroke-2`，或以浮起条搭配 `$shadow4` / `$shadow8` 呈现。
- **主次组合**：最左侧放 1 个核心 `primary` 动作（如 `New` / `Create`），其余全部使用 `subtle` 图标+文字按钮，相关操作间用 `20px` 高的 `1px --f2-color-neutral-stroke-2` 竖分隔线分组；右侧放搜索、筛选、排序与视图切换。
- **溢出收纳（Overflow）**：窄屏或窗口缩小时，**严禁折成两行拥挤按钮**——将低优先级命令按权重自动收入末尾的 `···`（Overflow Menu Button），点击后弹出带 `--f2-shadow-16` 与 `Acrylic` 质感的菜单列表。

```css
.f2-command-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--f2-space-h-s);
  min-height: 44px;
  padding: var(--f2-space-v-xs) var(--f2-space-h-l);
  background: var(--f2-color-neutral-bg-1);
  border-bottom: var(--f2-stroke-thin) solid var(--f2-color-neutral-stroke-2);
}
.f2-command-bar__group {
  display: flex;
  align-items: center;
  gap: var(--f2-space-h-xs);
  min-width: 0;
}
.f2-command-bar__divider {
  width: var(--f2-stroke-thin);
  height: 20px;
  margin-inline: var(--f2-space-h-xs);
  background: var(--f2-color-neutral-stroke-2);
}
```

---

## 3. Input / Dropdown / Combobox / Field（标志性底部焦点条）

### 视觉规格与 Fluent 2 标志特征 `[官方明文]` + `[示例归纳]`
- **经典结构特征**：Fluent 2 输入框与选择器最具辨识度的设计在于**四边轻描边 + 底部高对比加强边 + 聚焦时展开的 2px 品牌色底部指示条**：
  - 静止态：四周 `1px solid var(--f2-color-neutral-stroke-1)`，**底边加深为 `1px solid var(--f2-color-neutral-stroke-accessible)`**（确保 ≥ 3:1 非文本对比度），圆角 `4px`（`--f2-radius-md`），默认高度 `32px`；
  - 聚焦态（Focus-within）：底部平滑展开 **`2px` 品牌色高亮条**（`--f2-color-compound-brand-stroke`），无需粗笨的四周荧光外阴影；
  - 错误态（Invalid）：底边与边框切换为 `--f2-color-status-danger-border-2`（`#C50F1F`），并在下方 `Field` 展示危险图标与 `Caption 1` 说明文案。
- **四种官方 `appearance`** `[官方明文]`：`outline`（默认首选）、`underline`（仅保留底边线，无圆角）、`filled-lighter`（用于 `#F5F5F5` 等灰底上）、`filled-darker`（用于 `#FFFFFF` 白底上）。
- **Field 包装规范**：Label 用 `Body 1 (14px/20px)` 置于上方（与输入框间距 `4px`），必填项紧跟 `--f2-color-status-danger-fg-3` 星号，校验/帮助信息用 `Caption 1 (12px/16px)` 置于下方 `4px`。

```css
.f2-field {
  display: flex;
  flex-direction: column;
  gap: var(--f2-space-v-xs);
}
.f2-field__label {
  font-size: var(--f2-font-size-body-1);
  line-height: var(--f2-line-height-body-1);
  font-weight: var(--f2-font-weight-body-1-strong);
  color: var(--f2-color-neutral-fg-1);
}
.f2-input-shell {
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: var(--f2-space-h-s-nudge);
  min-height: 32px;
  padding: 0 var(--f2-space-h-m-nudge);
  background: var(--f2-color-neutral-bg-1);
  border: var(--f2-stroke-thin) solid var(--f2-color-neutral-stroke-1);
  border-bottom-color: var(--f2-color-neutral-stroke-accessible);
  border-radius: var(--f2-radius-md);
  overflow: hidden;
}
/* 底部 2px 品牌焦点指示条从中心展开 [示例归纳] */
.f2-input-shell::after {
  content: "";
  position: absolute;
  left: -1px;
  right: -1px;
  bottom: -1px;
  height: var(--f2-stroke-thick);
  background: var(--f2-color-compound-brand-stroke);
  transform: scaleX(0);
  transition: transform var(--f2-duration-normal) var(--f2-curve-decelerate-mid);
}
.f2-input-shell:focus-within::after {
  transform: scaleX(1);
}
.f2-input-shell__control {
  width: 100%;
  border: 0;
  outline: none;
  background: transparent;
  color: var(--f2-color-neutral-fg-1);
  font: inherit;
  font-size: var(--f2-font-size-body-1);
  line-height: var(--f2-line-height-body-1);
}
.f2-input-shell__control::placeholder {
  color: var(--f2-color-neutral-fg-4);
}
.f2-input-shell--error {
  border-color: var(--f2-color-status-danger-border-2);
}
.f2-input-shell--error::after {
  background: var(--f2-color-status-danger-border-2);
}
```

---

## 4. Cards（卡片四种外观与微阴影规范）

### 视觉规格与变体 `[官方明文]` + `[示例归纳]`
- **圆角与内边距**：标准卡片圆角 `8px`（`--f2-radius-lg`）或紧凑型 `4px`（`--f2-radius-md`），默认内边距 `12px`–`16px`（`--f2-space-h-m` / `--f2-space-h-l`），内部 `CardHeader` / `CardPreview` / `CardFooter` 垂直间距 `12px`。
- **四种官方 `appearance`**：
  1. **`filled`（默认）**：`--f2-color-neutral-bg-1` + `--f2-shadow-4` + 极淡 `1px` 描边（或无描边纯 `$shadow4`）；
  2. **`filled-alternative`**：略深一级的中性底 `--f2-color-neutral-bg-2` + `--f2-shadow-4`，用于白底画布上的嵌套对比；
  3. **`outline`**：透明背景 + `1px solid var(--f2-color-neutral-stroke-1)`，**无阴影**，最契合桌面端锐利信息密度；
  4. **`subtle`**：无边框无阴影，依赖 `--f2-color-subtle-bg` 静止融合、悬停显底。
- **交互态与选中态**：可点击卡片悬停时底色微加深且投影从 `--f2-shadow-4` 平滑抬升至 `--f2-shadow-8`；多选卡片选中后外框切为 `1px`/`2px` 品牌色 `--f2-color-brand-stroke-1` 并配合右上角复选框。

```css
.f2-card {
  display: flex;
  flex-direction: column;
  gap: var(--f2-space-v-m);
  padding: var(--f2-space-v-l) var(--f2-space-h-l);
  background: var(--f2-color-neutral-bg-1);
  border: var(--f2-stroke-thin) solid var(--f2-color-neutral-stroke-2);
  border-radius: var(--f2-radius-lg);
  box-shadow: var(--f2-shadow-4);
  transition:
    background-color var(--f2-duration-fast) var(--f2-curve-easy-ease),
    box-shadow var(--f2-duration-normal) var(--f2-curve-easy-ease),
    border-color var(--f2-duration-fast) var(--f2-curve-easy-ease);
}
.f2-card--interactive {
  cursor: pointer;
}
.f2-card--interactive:hover {
  background: var(--f2-color-neutral-bg-1-hover);
  box-shadow: var(--f2-shadow-8);
}
.f2-card--outline {
  background: transparent;
  border-color: var(--f2-color-neutral-stroke-1);
  box-shadow: none;
}
.f2-card--selected {
  background: var(--f2-color-neutral-bg-1-selected);
  border-color: var(--f2-color-brand-stroke-1);
}
```

---

## 5. DataGrid / Table（企业级高可读数据表格）

### 视觉规格与交互机制 `[示例归纳]` + `[Web 适配建议]`
- **行高密度档位**：标准 `medium` 行高 `44px`（天然满足桌面与触控舒适扫描）、紧凑 `small` `34px`、超紧凑 `extra-small` `24px`–`28px`。
- **线条克制**：仅保留 `1px solid var(--f2-color-neutral-stroke-2)` 水平行分割线，**禁止绘制粗重的纵向单元格网格线**；表头与数据行同底色（`--f2-color-neutral-bg-1`）或极微弱浅灰，表头文字用 `Caption 1 Strong (12px/16px 600)` 或 `Body 1 Strong (14px 600)` + Sentence case。
- **排序、选中与对齐**：
  - 可排序列在表头文字右侧展示 `12px` 上下箭头，激活排序列文字加深至 `--f2-color-neutral-fg-1`；
  - 鼠标悬停行切至 `--f2-color-subtle-bg-hover`；复选框选中行切至 `--f2-color-neutral-bg-1-selected`（或极浅品牌底 `--f2-color-brand-bg-2` 提示批量操作上下文）；
  - 文本与状态左对齐，金额/数量/百分比列右对齐并强制 `font-variant-numeric: tabular-nums`。

```css
.f2-table {
  width: 100%;
  border-collapse: collapse;
  background: var(--f2-color-neutral-bg-1);
  font-size: var(--f2-font-size-body-1);
  line-height: var(--f2-line-height-body-1);
}
.f2-table th {
  height: 40px;
  padding: 0 var(--f2-space-h-m);
  text-align: left;
  font-weight: var(--f2-font-weight-body-1-strong);
  color: var(--f2-color-neutral-fg-2);
  border-bottom: var(--f2-stroke-thin) solid var(--f2-color-neutral-stroke-2);
  white-space: nowrap;
}
.f2-table td {
  height: 44px;
  padding: var(--f2-space-v-s) var(--f2-space-h-m);
  color: var(--f2-color-neutral-fg-1);
  border-bottom: var(--f2-stroke-thin) solid var(--f2-color-neutral-stroke-2);
  vertical-align: middle;
}
.f2-table tbody tr:hover {
  background: var(--f2-color-subtle-bg-hover);
}
.f2-table tbody tr[aria-selected="true"] {
  background: var(--f2-color-neutral-bg-1-selected);
}
.f2-table .is-numeric {
  text-align: right;
  font-variant-numeric: tabular-nums;
}
```

---

## 6. Navigation Drawer & TabList（3px 品牌指示条）

### 视觉规格与交互机制 `[官方明文]` + `[示例归纳]`
- **Navigation Drawer（侧边导航抽屉）**：
  - 桌面宽屏作 `inline` 固定侧栏（宽 `240px`–`260px`，底色 `--f2-color-neutral-bg-3` `#F5F5F5`，与纯白工作区形成柔和明度差），窄屏切换为 `overlay` 抽屉（搭配 `--f2-shadow-28` + `Smoke` 遮罩）；
  - 导航项高 `36px`–`40px`，圆角 `4px`；图标固定在 `20px` 居中槽内，文字严格左对齐（遵守“对象居中、文字齐左” `[官方明文]`）；
  - **标志性激活指示器**：激活导航项采用白底微抬升或 `--f2-color-subtle-bg-selected`，并在**最左侧贴边绘制 `3px` 宽、约 `16px`–`20px` 高的圆角胶囊品牌竖条**（`--f2-color-compound-brand-stroke`）。
- **TabList（标签页）**：
  - 水平 TabList：激活态文字加粗至 `600`（`--f2-color-neutral-fg-1`），底部居中绘制 `2px`–`3px` 高、圆角端点（rounded caps）的品牌色横条；
  - 垂直 TabList：与侧边导航一致，在左侧绘制 `3px` 品牌色圆角竖条；
  - 贴屏边缘的顶/底栏容器本身遵循 `None (0px)` 去圆角规则 `[官方明文]`。

```css
.f2-nav-item {
  position: relative;
  display: flex;
  align-items: center;
  gap: var(--f2-space-h-m);
  min-height: 36px;
  padding: var(--f2-space-v-s) var(--f2-space-h-m);
  border-radius: var(--f2-radius-md);
  color: var(--f2-color-neutral-fg-2);
  font-size: var(--f2-font-size-body-1);
  text-decoration: none;
  cursor: pointer;
}
.f2-nav-item:hover {
  background: var(--f2-color-neutral-bg-3-hover);
  color: var(--f2-color-neutral-fg-1);
}
.f2-nav-item[aria-current="page"] {
  background: var(--f2-color-neutral-bg-1);
  color: var(--f2-color-neutral-fg-1);
  font-weight: var(--f2-font-weight-body-1-strong);
  box-shadow: var(--f2-shadow-2);
}
/* 左侧 3px 品牌圆角竖条指示器 [示例归纳] */
.f2-nav-item[aria-current="page"]::before {
  content: "";
  position: absolute;
  left: 0;
  top: 8px;
  bottom: 8px;
  width: var(--f2-stroke-thicker); /* 3px */
  border-radius: var(--f2-radius-pill);
  background: var(--f2-color-compound-brand-stroke);
}

.f2-tab {
  position: relative;
  padding: var(--f2-space-v-m-nudge) var(--f2-space-h-m);
  border: 0;
  background: transparent;
  color: var(--f2-color-neutral-fg-2);
  font-size: var(--f2-font-size-body-1);
  cursor: pointer;
}
.f2-tab[aria-selected="true"] {
  color: var(--f2-color-neutral-fg-1);
  font-weight: var(--f2-font-weight-body-1-strong);
}
.f2-tab[aria-selected="true"]::after {
  content: "";
  position: absolute;
  left: var(--f2-space-h-m);
  right: var(--f2-space-h-m);
  bottom: 0;
  height: var(--f2-stroke-thicker);
  border-radius: var(--f2-radius-pill);
  background: var(--f2-color-compound-brand-stroke);
}
```

---

## 7. Persona & Avatar（圆形人物标识与活动状态环）

### 视觉规格与交互机制 `[官方明文]` + `[示例归纳]`
- **形状严格限定**：人物相关组件一律使用 `Circle (50%)`（`--f2-radius-circle`），非人物实体（如项目/工作区图标）则用圆角矩形，形成清晰语义区分 `[官方明文]`。
- **活动状态环粗细随尺寸缩放** `[官方明文]`：官方文档明确要求按元素尺寸等比调整描边粗细，保证视觉重量一致——小头像（`24px`–`36px`）使用 **`2px` (`--f2-stroke-thick`) 活动环**，大头像（`56px`–`96px`）使用 **`4px` (`--f2-stroke-thickest`) 活动环**，环与头像之间留 `2px` 浅色间隙。
- **无照片回落**：使用 Shared Palette 柔和背景配同色系深色首字母（如 `--f2-color-shared-purple-bg` + `--f2-color-shared-purple-fg`），右下方叠加带 `2px` 背景色描边的在线状态点（`available` 绿 / `busy` 红 / `away` 黄 / `offline` 灰）。
- **Persona 组合**：Avatar + 右侧文本栈（间距 `8px`–`12px`）：主名 `Body 1 (14px/20px)` + 职位/邮箱 `Caption 1 (12px/16px --f2-color-neutral-fg-3)`。

```css
.f2-avatar {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  border-radius: var(--f2-radius-circle);
  background: var(--f2-color-shared-blue-bg);
  color: var(--f2-color-shared-blue-fg);
  font-size: var(--f2-font-size-caption-1);
  font-weight: var(--f2-font-weight-caption-1-strong);
  flex-shrink: 0;
}
/* 活动环：小头像 2px，大头像 4px [官方明文] */
.f2-avatar--active {
  box-shadow:
    0 0 0 2px var(--f2-color-neutral-bg-1),
    0 0 0 4px var(--f2-color-brand-stroke-1);
}
.f2-avatar--lg {
  width: 64px;
  height: 64px;
  font-size: var(--f2-font-size-subtitle-1);
}
.f2-avatar--lg.f2-avatar--active {
  box-shadow:
    0 0 0 2px var(--f2-color-neutral-bg-1),
    0 0 0 6px var(--f2-color-brand-stroke-1); /* 4px ring */
}
.f2-avatar__presence {
  position: absolute;
  right: -1px;
  bottom: -1px;
  width: 10px;
  height: 10px;
  border-radius: var(--f2-radius-circle);
  background: var(--f2-color-status-success-bg-3);
  border: var(--f2-stroke-thick) solid var(--f2-color-neutral-bg-1);
}
```

---

## 8. Dialog / Popover / Callout（模态遮罩与 Beak 磨砂浮层）

### 视觉规格与层级区分 `[官方明文]` + `[示例归纳]`
- **Dialog（模态对话框）**：
  - 表面圆角 `12px`（`--f2-radius-xl`）或 `8px`，内边距 `24px`（`--f2-space-h-xxl`），最高层投影 `--f2-shadow-64` + `1px --f2-color-neutral-stroke-2`；
  - 背景遮罩使用 **`Smoke` 材质**（`--f2-material-smoke-bg: rgba(0, 0, 0, 0.40)`）——**不随明暗主题翻转**，恒定半透明黑以清晰阻断下层交互 `[官方明文]`；
  - 标题用 `Subtitle 1 (20px/26px 600)`，按钮区右对齐，主 CTA 在右、次要/取消按钮在左，间距 `8px`。
- **Popover / Callout（瞬态轻关闭浮层）**：
  - 圆角 `8px`–`12px`，投影 `--f2-shadow-16`，采用 **`Acrylic` 半透明磨砂材质**（`backdrop-filter: blur(24px) saturate(180%)` + 半透明底色与极细内描边），点击外部自动关闭（light-dismiss）；
  - 当浮层明确指向单个触发元素时，附带 **`Beak` 尖角**（`8px–12px` 菱形旋转锚点）建立空间归属感 `[官方明文]`。

```css
.f2-dialog-backdrop {
  position: fixed;
  inset: 0;
  z-index: var(--f2-z-dialog);
  display: grid;
  place-items: center;
  padding: var(--f2-space-h-l);
  background: var(--f2-material-smoke-bg); /* 恒定半透明黑 [官方明文] */
}
.f2-dialog {
  width: min(100%, 560px);
  padding: var(--f2-space-v-xxl) var(--f2-space-h-xxl);
  background: var(--f2-color-neutral-bg-1);
  border: var(--f2-stroke-thin) solid var(--f2-color-neutral-stroke-2);
  border-radius: var(--f2-radius-xl);
  box-shadow: var(--f2-shadow-64);
}
.f2-popover {
  position: relative;
  padding: var(--f2-space-v-l) var(--f2-space-h-l);
  background: var(--f2-material-acrylic-bg);
  backdrop-filter: blur(var(--f2-material-acrylic-blur)) saturate(var(--f2-material-acrylic-saturate));
  border: var(--f2-stroke-thin) solid var(--f2-material-acrylic-border);
  border-radius: var(--f2-radius-xl);
  box-shadow: var(--f2-shadow-16);
}
.f2-popover__beak {
  position: absolute;
  top: -6px;
  left: 20px;
  width: 12px;
  height: 12px;
  background: var(--f2-color-neutral-bg-1);
  border-left: var(--f2-stroke-thin) solid var(--f2-material-acrylic-border);
  border-top: var(--f2-stroke-thin) solid var(--f2-material-acrylic-border);
  transform: rotate(45deg);
}
```

---

## 9. MessageBar / Toast / Badge（状态反馈与轻量徽章）

### 视觉规格与使用边界 `[官方明文]` + `[示例归纳]`
- **MessageBar（页内持久化提示条）**：
  - 贴于页面或区块顶部，最小高度 `36px`，圆角 `4px`（跨全宽贴边时 `0px`），采用对应语义的浅底 + `1px` 语义边框 + 实心状态图标 + `Caption 1 (12px)`/`Body 1 (14px)` 文案 + 可选轻量动作链接与关闭按钮；
  - 四种核心意图：`info`（Neutral Bg 3 + Stroke 1）、`success`（`--f2-color-status-success-*`）、`warning`（`--f2-color-status-warning-*`）、`error`（`--f2-color-status-danger-*`）。
- **Toast（瞬态非阻断轻提示）**：
  - 浮于屏幕右上或右下角，表面 `--f2-color-neutral-bg-1` + `4px`/`8px` 圆角 + `--f2-shadow-16`，内含状态图标、`Body 1 Strong` 标题、`Caption 1` 摘要与可选 Undo 链接；必须声明 `role="status"` 或 `aria-live="polite"` 供屏幕阅读器播报 `[官方明文]`。
- **Badge / CounterBadge / Tag**：
  - 小型紧凑徽章（尺寸 `< 32px`）矩形形态使用 **`2px` (`--f2-radius-sm`) 微圆角** `[官方明文]`；计数徽章与筛选标签（Tag）使用 **`Pill` 形态（`--f2-radius-pill`）**；
  - 区分四种外观：`filled`（实心强提示）、`tint`（浅底深字，默认高频推荐，不喧宾夺主）、`outline`（描边）、`ghost`（无底纯文字）。

```css
.f2-message-bar {
  display: flex;
  align-items: center;
  gap: var(--f2-space-h-s);
  min-height: 36px;
  padding: var(--f2-space-v-s) var(--f2-space-h-m);
  border-radius: var(--f2-radius-md);
  border: var(--f2-stroke-thin) solid var(--f2-color-neutral-stroke-1);
  background: var(--f2-color-neutral-bg-3);
  color: var(--f2-color-neutral-fg-1);
  font-size: var(--f2-font-size-caption-1);
  line-height: var(--f2-line-height-caption-1);
}
.f2-message-bar--success {
  background: var(--f2-color-status-success-bg-1);
  border-color: var(--f2-color-status-success-border-1);
  color: var(--f2-color-status-success-fg-2);
}
.f2-message-bar--warning {
  background: var(--f2-color-status-warning-bg-1);
  border-color: var(--f2-color-status-warning-border-1);
  color: var(--f2-color-status-warning-fg-2);
}
.f2-message-bar--danger {
  background: var(--f2-color-status-danger-bg-1);
  border-color: var(--f2-color-status-danger-border-1);
  color: var(--f2-color-status-danger-fg-2);
}

.f2-badge {
  display: inline-flex;
  align-items: center;
  gap: var(--f2-space-h-xs);
  height: 20px;
  padding: 0 var(--f2-space-h-s-nudge);
  border-radius: var(--f2-radius-sm); /* <32px 矩形使用 2px 圆角 [官方明文] */
  font-size: var(--f2-font-size-caption-1);
  font-weight: var(--f2-font-weight-caption-1-strong);
  line-height: 1;
}
.f2-badge--pill {
  border-radius: var(--f2-radius-pill);
}
.f2-badge--tint-success {
  background: var(--f2-color-status-success-bg-1);
  color: var(--f2-color-status-success-fg-1);
  border: var(--f2-stroke-thin) solid var(--f2-color-status-success-border-1);
}
```

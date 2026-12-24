# Material Design 3 核心组件视觉解剖与 CSS 配方

> **依据标注**：`[官方明文]`（核验自 `m3.material.io/components/*` 与 Android M3 官方组件规格）、`[示例归纳]`（从 M3 官方组件范例提炼）、`[Web 适配建议]`（CSS 变量与无障碍落地实现）。
> **前提约定**：下方全部 CSS 配方依赖 [tokens.css](../resources/tokens.css)，所有自定义属性严格使用 `--md-*` 前缀。触控设备上所有可点击控件无论视觉高度如何，必须保证至少 `48px × 48px` 的最小热区 `[官方明文]`。

---

## 1. Buttons（按钮体系）`[官方明文]`

### 1.1 五类核心按钮层级与视觉解剖
- **标准高度**：`40px`（`40dp`）；**圆角**：`--md-shape-full`（全胶囊 `9999px`）；**文字**：`Label Large (14px / 20px / 500)`；**水平内距**：纯文字 `24px`，带前置 `18px` 图标时左侧 `16px`、右侧 `24px`、图标文字间距 `8px`。
- **M3 Expressive 尺寸扩展注记** `[官方明文]`：在强调操作场景可扩展为 XS（`32px`）/ S（`40px` 标准）/ M（`56px`）/ L（`96px`）/ XL（`136px`），按下时可配合圆角微收（Shape Morphing）增强手感。

| 按钮变体 | 优先级 | 底色 / 文字色 / 边框 / 阴影 | 适用场景 |
|---|---|---|---|
| **Filled** | 最高（每区 1 个） | `--md-primary` / `--md-on-primary` / 无 / Level 0（Hover Level 1） | 表单提交、新建确认、主流程推进 |
| **Filled Tonal** | 次高（推荐主力） | `--md-secondary-container` / `--md-on-secondary-container` / 无 / Level 0 | 工具栏高频操作、次级关键动作（清爽不喧宾夺主） |
| **Elevated** | 中高（防底面干扰） | `--md-surface-container-low` / `--md-primary` / 无 / **Level 1** | 需从图片或复杂底面清晰脱开的按钮 |
| **Outlined** | 中等 | `transparent` / `--md-primary` / `1px solid --md-outline` / 无 | 取消、重置、并列次要操作 |
| **Text** | 最低 | `transparent` / `--md-primary` / 无 / 无（水平内距缩至 `12px`） | Dialog 底部操作、卡片底部链接式动作 |

### 1.2 CSS 视觉配方 `[Web 适配建议]`
```css
.md-btn {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--md-space-2);
  height: var(--md-space-10);
  padding: 0 var(--md-space-6);
  border: none;
  border-radius: var(--md-shape-full);
  font-family: var(--md-font-plain);
  font-size: var(--md-typescale-label-large-size);
  line-height: var(--md-typescale-label-large-line-height);
  font-weight: var(--md-typescale-label-large-weight);
  letter-spacing: var(--md-typescale-label-large-tracking);
  cursor: pointer;
  overflow: hidden;
  transition: box-shadow var(--md-motion-state-layer),
              border-radius var(--md-duration-short-3) var(--md-ease-standard);
}
.md-btn::after {
  content: "";
  position: absolute;
  inset: 0;
  background: currentColor;
  opacity: 0;
  pointer-events: none;
  transition: opacity var(--md-motion-state-layer);
}
.md-btn:hover::after { opacity: var(--md-state-hover-opacity); }
.md-btn:focus-visible::after { opacity: var(--md-state-focus-opacity); }
.md-btn:active::after { opacity: var(--md-state-pressed-opacity); }

.md-btn--filled {
  background: var(--md-primary);
  color: var(--md-on-primary);
}
.md-btn--filled:hover { box-shadow: var(--md-elevation-1); }

.md-btn--tonal {
  background: var(--md-secondary-container);
  color: var(--md-on-secondary-container);
}
.md-btn--elevated {
  background: var(--md-surface-container-low);
  color: var(--md-primary);
  box-shadow: var(--md-elevation-1);
}
.md-btn--elevated:hover { box-shadow: var(--md-elevation-2); }

.md-btn--outlined {
  background: transparent;
  color: var(--md-primary);
  border: 1px solid var(--md-outline);
}
.md-btn--text {
  background: transparent;
  color: var(--md-primary);
  padding: 0 var(--md-space-3);
}
```

---

## 2. FAB & Extended FAB（悬浮操作按钮）`[官方明文]`

FAB 承载全屏最重要、最具建设性的单一核心动作（如“写邮件”、“新建文档”），每屏至多 1 个，**严禁用于删除或破坏性动作**：

| 规格 | 尺寸 | 圆角 Token | 图标尺寸 | 静止阴影 | 说明 |
|---|---|---|---|---|---|
| **Small FAB** | `40px × 40px` | `--md-shape-medium` (`12px`) | `24px` | Level 3 | 紧凑工具区（注：M3 Expressive 更推荐小按钮或常规 FAB 替代） |
| **Standard FAB** | `56px × 56px` | `--md-shape-large` (`16px`) | `24px` | Level 3 | 默认主力，可置于右下角或 Navigation Rail 顶部 |
| **Medium FAB** | `80px × 80px` | `--md-shape-large-increased` (`20px`) | `28px` | Level 3 | M3 Expressive 新增中大屏强调规格 |
| **Large FAB** | `96px × 96px` | `--md-shape-extra-large` (`28px`) | `36px` | Level 3 | 平板/桌面高存在感核心入口 |
| **Extended FAB** | 高 `56px` / 宽自适应（最小 `80px`） | `--md-shape-large` (`16px`) | `24px` | Level 3 | 含 `Label Large` 文案，左距 `16px`、图标文字间距 `12px`、右距 `20px` |

- **四大官方色组变体**：默认 **Primary Container**（`--md-primary-container` / `--md-on-primary-container`）、**Surface**（`--md-surface-container-high` / `--md-primary`）、**Secondary**（`--md-secondary-container`）、**Tertiary**（`--md-tertiary-container`）。置于 Navigation Rail 内部时阴影降为 `Level 0`（扁平嵌入）。

```css
.md-fab {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: var(--md-space-14);
  height: var(--md-space-14);
  border: none;
  border-radius: var(--md-shape-large);
  background: var(--md-primary-container);
  color: var(--md-on-primary-container);
  box-shadow: var(--md-elevation-3);
  cursor: pointer;
  overflow: hidden;
  transition: box-shadow var(--md-duration-short-3) var(--md-ease-standard);
}
.md-fab:hover { box-shadow: var(--md-elevation-4); }
.md-fab--extended {
  width: auto;
  min-width: 80px;
  padding: 0 var(--md-space-5) 0 var(--md-space-4);
  gap: var(--md-space-3);
  font: var(--md-typescale-label-large-weight) var(--md-typescale-label-large-size)/var(--md-typescale-label-large-line-height) var(--md-font-plain);
}
```

---

## 3. Cards（三类卡片职责边界）`[官方明文]`

所有标准卡片统一使用 **`--md-shape-medium` (`12px`)** 圆角与 **`16px` (`--md-space-4`)** 内边距。**红线：同一信息流或网格区块内禁止混排三类卡片。**

| 卡片类型 | 底色 | 描边 | 阴影 | 最佳适用场景 |
|---|---|---|---|---|
| **Elevated Card** | `--md-surface-container-low` | 无 | Level 1（Hover 升至 Level 2） | 需要与底面明显拉开纵深的可点击交互卡片 |
| **Filled Card** | `--md-surface-container-highest` | 无 | Level 0（Hover 升至 Level 1） | 高密度 Feed 流、无需边框噪音的柔和色块分组 |
| **Outlined Card** | `--md-surface` | `1px solid --md-outline-variant` | Level 0 | 表单分组、详情属性块、清爽结构化阅读卡片 |

```css
.md-card {
  border-radius: var(--md-shape-medium);
  padding: var(--md-space-4);
  color: var(--md-on-surface);
}
.md-card--elevated {
  background: var(--md-surface-container-low);
  box-shadow: var(--md-elevation-1);
}
.md-card--filled {
  background: var(--md-surface-container-highest);
}
.md-card--outlined {
  background: var(--md-surface);
  border: 1px solid var(--md-outline-variant);
}
```

---

## 4. Navigation Bar / Rail / Drawer（三态自适应导航）`[官方明文]`

M3 导航的最大视觉辨识度是 **Active Indicator（选中胶囊指示器）**：使用 `--md-secondary-container` 填充的 `Full` 胶囊包裹激活图标（或整行），彻底区别于纯文字变色或底部粗横线。

| 导航组件 | 适用断点 | 关键尺寸 | Active Indicator 尺寸与色阶 | 目的地数量 |
|---|---|---|---|---|
| **Navigation Bar** | Compact (`<600px`) | 高度 `80px`；底色 `--md-surface-container` | 宽 `64px` × 高 `32px` 胶囊；`--md-secondary-container` + `--md-on-secondary-container` 图标 | `3–5` 个 |
| **Navigation Rail** | Medium / Expanded (`600–1199px`)；M3 Expressive 支持展开态用于 Large+ | 折叠宽 `80px`（展开态约 `220–360px`）；底色 `--md-surface` 或 `--md-surface-container`；顶部可嵌 FAB | 折叠态 `56px × 32px` 胶囊；展开态整行高度 `56px` 全胶囊 | `3–7` 个 |
| **Navigation Drawer** | Large / Extra-large (`≥1200px`) 或紧凑屏 Modal 抽屉 | 宽 `360px`；Modal 态右侧圆角 `--md-shape-large` (`16px`)；底色 `--md-surface-container-low` | 整行高度 `56px`、左右缩进 `12px`、圆角 `--md-shape-full`、`--md-secondary-container` | `5+` 个或含二级分组 |

```css
/* Navigation Rail 折叠项示例 */
.md-nav-rail {
  width: var(--md-nav-rail-width);
  background: var(--md-surface-container);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--md-space-3);
  padding: var(--md-space-4) 0;
}
.md-nav-rail__item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--md-space-1);
  color: var(--md-on-surface-variant);
  text-decoration: none;
  font: var(--md-typescale-label-medium-weight) var(--md-typescale-label-medium-size)/var(--md-typescale-label-medium-line-height) var(--md-font-plain);
}
.md-nav-rail__pill {
  width: 56px;
  height: 32px;
  border-radius: var(--md-shape-full);
  display: grid;
  place-items: center;
  transition: background-color var(--md-duration-medium-1) var(--md-ease-standard);
}
.md-nav-rail__item[aria-current="page"] {
  color: var(--md-on-surface);
  font-weight: var(--md-typescale-label-medium-weight-emphasized);
}
.md-nav-rail__item[aria-current="page"] .md-nav-rail__pill {
  background: var(--md-secondary-container);
  color: var(--md-on-secondary-container);
}
```

---

## 5. Top App Bars（顶部应用栏）`[官方明文]`

M3 顶栏静止时与页面融为一体（`--md-surface`，无分割线无阴影），**内容向上滚动后才平滑切换底色至 `--md-surface-container`**（替代传统生硬底边框）：

| 变体 | 静止高度 | 标题字阶 | 典型场景 |
|---|---|---|---|
| **Center-aligned** | `64px` | `Title Large (22px)` 居中 | 单层级首页、右侧带头像的轻量页面 |
| **Small** | `64px` | `Title Large (22px)` 左对齐 | 常规列表/详情页、高密度桌面工作台 |
| **Medium** | `112px`（滚动折叠为 `64px`） | 展开 `Headline Small (24px)` → 折叠 `Title Large` | 需要稍大呼吸感的二级页面 |
| **Large** | `152px`（滚动折叠为 `64px`） | 展开 `Headline Medium (28px)` → 折叠 `Title Large` | 消费内容页、个人主页、大标题展示页 |

```css
.md-top-app-bar {
  position: sticky;
  top: 0;
  z-index: 10;
  height: var(--md-top-app-bar-small);
  padding: 0 var(--md-space-4);
  display: flex;
  align-items: center;
  gap: var(--md-space-4);
  background: var(--md-surface);
  color: var(--md-on-surface);
  transition: background-color var(--md-duration-short-4) var(--md-ease-standard);
}
.md-top-app-bar.is-scrolled {
  background: var(--md-surface-container);
}
```

---

## 6. Text Fields（输入框：Filled vs Outlined）`[官方明文]`

- **统一基准高度**：单行 `56px`（`56dp`）；输入文字 `Body Large (16px)`；浮动标签收缩态 `Body Small (12px)`；底部辅助/校验提示 `Body Small (12px)` 距输入框 `4px`。
- **Filled Text Field**：底色 `--md-surface-container-highest`，仅顶部左右两角 `--md-shape-extra-small` (`4px 4px 0 0`)，底部 `1px` `--md-on-surface-variant` 激活线（聚焦变 `2px` `--md-primary`，报错变 `--md-error`）。视觉最柔和，适合对话式/移动端表单。
- **Outlined Text Field**：透明或 `--md-surface` 底，四角均为 `--md-shape-extra-small` (`4px`)，描边 `1px solid --md-outline`（聚焦 `2px solid --md-primary`），浮动标签居中骑跨顶边线。边界清晰，适合高密度桌面管理表单。
- **同页统一**：同一张表单内只选 Filled 或 Outlined 之一，不要混用。

```css
.md-field-outlined {
  position: relative;
  display: flex;
  align-items: center;
  min-height: var(--md-space-14);
  padding: 0 var(--md-space-4);
  border: 1px solid var(--md-outline);
  border-radius: var(--md-shape-extra-small);
  background: transparent;
  transition: border-color var(--md-duration-short-3) var(--md-ease-standard);
}
.md-field-outlined:focus-within {
  border-color: var(--md-primary);
  box-shadow: inset 0 0 0 1px var(--md-primary); /* 2px 等效线宽不抖动布局 */
}
.md-field-filled {
  position: relative;
  display: flex;
  align-items: center;
  min-height: var(--md-space-14);
  padding: var(--md-space-2) var(--md-space-4) 0;
  border-radius: var(--md-shape-extra-small) var(--md-shape-extra-small) 0 0;
  background: var(--md-surface-container-highest);
  border-bottom: 1px solid var(--md-on-surface-variant);
}
.md-field-filled:focus-within {
  border-bottom: 2px solid var(--md-primary);
}
```

---

## 7. Chips（四类标签芯片）`[官方明文]`

- **视觉高度**：`32px`（触控区外扩至 `48px`）；**圆角**：`--md-shape-small` (`8px`)；**文字**：`Label Large (14px / 500)`；**图标**：`18px`；水平间距 `8px`。
- **四类分工**：
  - **Filter Chip**：筛选条件切换；未选为 `1px solid --md-outline` 透明底，**选中态去边框并填充 `--md-secondary-container` + 前置勾选图标**。
  - **Input Chip**：用户输入的实体标签（如收件人头像 + 姓名 + 右侧关闭 `×`）。
  - **Assist Chip** / **Suggestion Chip**：智能快捷动作或动态建议（注：M3 Expressive 中部分场景可用 XS 按钮替代）。

```css
.md-chip {
  display: inline-flex;
  align-items: center;
  gap: var(--md-space-2);
  height: var(--md-space-8);
  padding: 0 var(--md-space-4);
  border-radius: var(--md-shape-small);
  border: 1px solid var(--md-outline);
  background: transparent;
  color: var(--md-on-surface-variant);
  font: var(--md-typescale-label-large-weight) var(--md-typescale-label-large-size)/var(--md-typescale-label-large-line-height) var(--md-font-plain);
  cursor: pointer;
}
.md-chip[aria-pressed="true"] {
  border-color: transparent;
  background: var(--md-secondary-container);
  color: var(--md-on-secondary-container);
  padding-left: var(--md-space-2);
}
```

---

## 8. Dialogs / Bottom Sheets / Side Sheets（浮层容器）`[官方明文]`

| 组件 | 宽度约束 | 圆角 Token | 底色与阴影 | 关键结构细节 |
|---|---|---|---|---|
| **Basic Dialog** | 最小 `280px`，最大 `560px` | 四角 `--md-shape-extra-large` (`28px`) | `--md-surface-container-high` + Level 3 | 四周内距 `24px`；标题 `Headline Small`、正文 `Body Medium`、按钮右对齐（Text Button 为主）；背板 `--md-scrim` 32% |
| **Bottom Sheet** | 手机全宽，宽屏最大 `640px` 居中 | 仅顶角 `--md-shape-extra-large` (`28px 28px 0 0`) | `--md-surface-container-low` + Level 1（Modal） | 顶部居中 `32px × 4px` 胶囊 Drag Handle（`--md-on-surface-variant` 40% 透明，上下各留 `22px` 触控区） |
| **Side Sheet** | 最大 `400px`（常见 `320–400px`） | Modal 态左侧 `16px 0 0 16px`；Standard 态 `0px` | Standard 用 `--md-surface`；Modal 用 `--md-surface-container-low` | 用于宽屏补充详情、属性检查或筛选抽屉 |

```css
.md-dialog {
  min-width: 280px;
  max-width: 560px;
  padding: var(--md-space-6);
  border-radius: var(--md-shape-extra-large);
  background: var(--md-surface-container-high);
  color: var(--md-on-surface);
  box-shadow: var(--md-elevation-3);
}
.md-bottom-sheet {
  width: 100%;
  max-width: 640px;
  border-radius: var(--md-shape-extra-large) var(--md-shape-extra-large) 0 0;
  background: var(--md-surface-container-low);
  box-shadow: var(--md-elevation-1);
}
.md-bottom-sheet__handle {
  width: 32px;
  height: 4px;
  margin: 22px auto;
  border-radius: var(--md-shape-full);
  background: color-mix(in srgb, var(--md-on-surface-variant) 40%, transparent);
}
```

---

## 9. Lists / Dividers / Badges / Snackbar / Progress Indicators `[官方明文]`

| 组件 | 精确规格与视觉要点 |
|---|---|
| **Lists** | 单行高 `56px`、双行 `72px`、三行 `88px`；左右内距 `16px`（前置头像/图标距文字 `16px`）；主文 `Body Large` (`--md-on-surface`)、副文 `Body Medium` (`--md-on-surface-variant`)；选中行推荐用圆角 `12px–16px` 的 `--md-secondary-container` 包裹 |
| **Dividers** | 固定 `1px` 粗，颜色 `--md-outline-variant`；优先留白与 Surface 区分层级，仅在长列表强需分割时使用 **Inset Divider**（左缩进 `16px` 或对齐文本起始位） |
| **Badges** | 小红点 `6px × 6px` 纯圆；带数字徽章高 `16px`、左右内距 `4px`、圆角 `--md-shape-full`、文字 `Label Small (11px)`；配色 `--md-error` / `--md-on-error`（最多显示 `999+`） |
| **Snackbar** | 单行最小高 `48px`、双行 `68px`；圆角 `--md-shape-extra-small` (`4px`)；底色 `--md-inverse-surface`、正文 `--md-inverse-on-surface` (`Body Medium`)、动作按钮 `--md-inverse-primary` (`Label Large`)；阴影 Level 3 |
| **Progress Indicators** | **Linear**：轨道高 `4px`，激活段 `--md-primary`、轨道 `--md-secondary-container`，段间距 `4px` 留白并配圆端头（M3 2024+ 新规格含末端 Stop Dot）；**Circular**：直径 `48px`、描边 `4px`；M3 Expressive 支持加载态波浪形（Wavy）进度条增强活力 |

```css
.md-snackbar {
  display: inline-flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--md-space-4);
  min-height: var(--md-space-12);
  padding: 0 var(--md-space-4);
  border-radius: var(--md-shape-extra-small);
  background: var(--md-inverse-surface);
  color: var(--md-inverse-on-surface);
  box-shadow: var(--md-elevation-3);
  font: var(--md-typescale-body-medium-weight) var(--md-typescale-body-medium-size)/var(--md-typescale-body-medium-line-height) var(--md-font-plain);
}
.md-snackbar__action {
  color: var(--md-inverse-primary);
  font-weight: var(--md-typescale-label-large-weight);
  background: transparent;
  border: none;
  cursor: pointer;
}
```

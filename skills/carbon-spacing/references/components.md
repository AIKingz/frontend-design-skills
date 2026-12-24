# IBM Carbon v11 · 核心组件视觉与交互解剖手册

> **依据标注**：`[官方明文]`（IBM Carbon v11 组件文档直接规定）、`[示例归纳]`（从 Carbon v11 组件规范与 `@carbon/styles` 提炼）、`[Web 适配建议]`（通用 Web 前端独立实现时的 CSS/HTML 落地建议）。
> **通用前提**：所有静态容器默认 **`border-radius: 0px`**、**零投影**、聚焦统一 **`2px solid var(--cds-focus)`**，所有变量统一引用 [resources/tokens.css](../resources/tokens.css) 中的 `--cds-*` 命名空间。

---

## 1. Buttons（按钮体系）

### 1.1 五大类型与语义分工 `[官方明文]`
| 类型（Kind） | 语义定位 | 浅色主题视觉（White / g10） | 深色主题视觉（g90 / g100） |
|---|---|---|---|
| **Primary** | 页面或弹窗内唯一最高优先级主动作（CTA） | 底 `#0F62FE` (`--cds-button-primary`) / 白字；Hover `#0353E9`；Active `#002D9C` | 同浅色（全主题统一 Blue 60） |
| **Secondary** | 紧随 Primary 的次级动作（如 Cancel / Back） | 底 `#393939` (Gray 80) / 白字；Hover `#474747`；Active `#6F6F6F` | 底 `#6F6F6F` (Gray 60) / 白字；Hover `#606060`；Active `#393939` |
| **Tertiary** | 独立辅动作或无需实色重压的次要入口 | 透明底 + `1px solid #0F62FE` 框 / 蓝字；Hover 转为实色蓝底白字 | 透明底 + `1px solid #FFFFFF` 框 / 白字；Hover 转为白底黑字 |
| **Ghost** | 最低视觉权重，用于表格行内、工具栏、轻量取消 | 透明底无边框 + 蓝字（`--cds-link-primary`）；Hover 出现 `--cds-background-hover` | 透明底无边框 + 浅蓝字（`#78A9FF`）；Hover 出现深色微灰底 |
| **Danger** | 不可逆破坏性动作（Delete / Terminate），含 `Primary` / `Tertiary` / `Ghost` 三档 | Primary 为 `#DA1E28` 实红底白字（Hover `#BA1B23` / Active `#750E13`）；Tertiary/Ghost 为红框/红字 | Primary 同浅色；Tertiary/Ghost 文字与边框提亮为 `#FA4D56` |

### 1.2 六档尺寸与 Carbon 标志性“左对齐 + 右留白”建筑比例 `[官方明文]` + `[示例归纳]`
| 尺寸 | 高度 (`px / rem`) | 搭配场景 | 内部排布特征 |
|---|---|---|---|
| **`xs`** | `24px / 1.5rem` | 极紧凑表格行内、空间受限的工具条 | 垂直居中，左右 `12px–16px` |
| **`sm`** | `32px / 2rem` | 配 `32px` 小号输入框与紧凑工具栏 | 左内边距 `16px` (`$spacing-05`)，图标 `16×16px` |
| **`md`** | `40px / 2.5rem` | 配 `40px` 默认输入框与筛选表单行 | 左内边距 `16px`，标签与右侧图标间距 `≥ 16px` |
| **`lg`（默认）** | `48px / 3rem` | 页面常规主动作、工具栏、独立 CTA | 默认采用“左紧贴 `16px` + 右侧预留追踪留白（如 `64px` 无图标或图标贴右 `16px`）”的经典工业按键比例 |
| **`xl`** | `64px / 4rem` | **Modal / Side Panel 底部贴边操作栏**、大型流式操作 | **文字左下对齐**（上留白大、底部紧贴 `16px`），营造极强建筑块感 |
| **`2xl`** | `80px / 5rem` | 引导门户、大型全幅落地页 CTA | 文字左下对齐，图标居右上或右下角 |

```css
/* Carbon Button 基础与 Primary / Secondary / xl 贴边按钮配方 [示例归纳] */
.cds-btn {
  display: inline-flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--cds-spacing-05);
  min-height: var(--cds-control-height-lg); /* 默认 lg = 48px */
  padding: 0 var(--cds-spacing-05);
  padding-right: var(--cds-spacing-10);     /* 经典右侧追踪留白 64px（无图标时） */
  border: 1px solid transparent;
  border-radius: var(--cds-radius);         /* 严格 0px 直角 */
  font-family: var(--cds-font-sans);
  font-size: var(--cds-body-compact-01-size);
  line-height: var(--cds-body-compact-01-line-height);
  letter-spacing: var(--cds-body-compact-01-tracking);
  cursor: pointer;
  transition:
    background-color var(--cds-duration-fast-01) var(--cds-ease-productive-standard),
    border-color var(--cds-duration-fast-01) var(--cds-ease-productive-standard),
    color var(--cds-duration-fast-01) var(--cds-ease-productive-standard);
}
.cds-btn--primary {
  background: var(--cds-button-primary);
  color: var(--cds-text-on-color);
}
.cds-btn--primary:hover { background: var(--cds-button-primary-hover); }
.cds-btn--primary:active { background: var(--cds-button-primary-active); }
.cds-btn--primary:focus-visible {
  outline: none;
  border-color: var(--cds-focus);
  box-shadow: inset 0 0 0 1px var(--cds-focus), inset 0 0 0 2px var(--cds-focus-inset);
}
.cds-btn--xl {
  min-height: var(--cds-control-height-xl); /* 64px */
  align-items: flex-end;
  padding-top: var(--cds-spacing-05);
  padding-bottom: var(--cds-spacing-05);
}
.cds-btn:disabled {
  background: var(--cds-button-disabled);
  color: var(--cds-text-on-color-disabled);
  border-color: transparent;
  cursor: not-allowed;
}
```

---

## 2. UI Shell（Header + Left Panel + Right Panel）

### 2.1 结构尺寸与高对比黑壳铁律 `[官方明文]`（来源：Carbon · UI Shell & 2x Grid）
- **UI Shell Header（全局顶栏）**：
  - 固定高度 **`48px`（`$spacing-09`）**，跨全视口宽（Hybrid Box：宽 Fluid / 高 Fixed）；
  - 即使主页面使用 White 或 Gray 10 浅色主题，顶栏默认采用 **Gray 100 (`#161616`)** 高对比深黑条 + 底边 `1px solid #393939`；
  - 左侧放产品名（前缀可加轻字重组织名 + Semibold 产品名），右侧放全局动作图标按钮（搜索、通知、帮助、切换器，每个 `48×48px` 方形点击区，无圆角）。
- **UI Shell Left Panel（左侧导航，Grid Influencer）**：
  - 展开固定宽度 **`256px`（`16rem`）**，从顶栏下缘贯穿至浏览器底端（`height: calc(100vh - 48px)`）；
  - 作为产品界面的默认 **Grid Influencer**：展开/收起时主内容区 2x Grid 保持列数不变而平滑压缩/舒展列宽；移动端（`< 1056px`）降级为 Floating Overlay 抽屉；
  - **激活项视觉特征 `[示例归纳]`**：左侧 **`3px solid var(--cds-interactive)`** 蓝色竖条 + `--cds-layer-selected-01` 背景 + `Semibold 600` 主字色；非激活项用 `--cds-text-secondary`，Hover 时同步升为 `--cds-text-primary`。
- **UI Shell Right Panel（右侧切换抽屉）**：
  - 固定宽度 **`256px`（`16rem`）**，锚定右侧边沿、顶栏下方，由顶栏右侧图标唤出，通常以 Floating 浮层呈现产品切换器或全局通知列表。

```css
/* UI Shell Header & Left SideNav 激活项配方 [示例归纳] */
.cds-header {
  position: fixed;
  inset: 0 0 auto 0;
  height: var(--cds-shell-header-height); /* 48px */
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: var(--cds-shell-background);
  border-bottom: 1px solid var(--cds-shell-border);
  color: var(--cds-shell-text-primary);
  z-index: 8000;
}
.cds-sidenav {
  width: var(--cds-shell-sidenav-width); /* 256px */
  background: var(--cds-background);
  border-right: 1px solid var(--cds-border-subtle-00);
}
.cds-sidenav__link {
  display: flex;
  align-items: center;
  height: var(--cds-control-height-sm); /* 32px */
  padding: 0 var(--cds-spacing-05);
  color: var(--cds-text-secondary);
  border-left: var(--cds-border-width-accent) solid transparent;
  font-size: var(--cds-body-compact-01-size);
  transition: background-color var(--cds-duration-fast-02) var(--cds-ease-productive-standard);
}
.cds-sidenav__link:hover {
  background: var(--cds-background-hover);
  color: var(--cds-text-primary);
}
.cds-sidenav__link[aria-current="page"] {
  background: var(--cds-layer-selected-01);
  color: var(--cds-text-primary);
  font-weight: var(--cds-font-weight-semibold);
  border-left-color: var(--cds-interactive);
}
```

---

## 3. Text Input / Dropdown / Select（表单输入家族）

### 3.1 核心视觉签名 `[官方明文]` + `[示例归纳]`
- **无四周粗框，采用“浅灰填充 + 底部强边界”**：输入框背景绑定当前层的 `--cds-field-01`（或嵌套层 `--cds-field-02`），仅底部绘制 **`1px solid var(--cds-border-strong-01)`**；
- **标签与辅助文字位于框外（Default 变体）**：Label 使用 `12px/16px`（`label-01`、`--cds-text-secondary`），位于输入框上方 `8px` (`$spacing-03`)；Helper Text 位于下方 `4px` (`$spacing-02`)，使用 `--cds-text-helper`；
- **Fluid 变体 `[官方明文]`**：用于高密度工具栏或特殊流式表单，标签内嵌进增高的字段内部并紧邻拼接；
- **三档常规高度**：`sm (32px)`、`md (40px，默认)`、`lg (48px)`；严格 `0px` 直角；
- **状态变化**：
  - Focus：呈现四周完整 **`2px solid var(--cds-focus)`** 直角外框（内嵌 `outline` 不撑大盒模型）；
  - Invalid（校验失败）：四周呈现 **`2px solid var(--cds-support-error)`**，右侧嵌入 `16px` 错误图标，下方呈现 `--cds-text-error` 说明；
  - Warning：右侧嵌入实心警告三角图标（`--cds-support-warning`），底部保留 `1px` 强边；
  - **2x Grid 强制红线 `[官方明文]`**：所有带标签的 Text Input / Dropdown / Select **必须放在 `Wide (32px)` Gutter Mode 中**，严禁外挂进列槽。
- **Dropdown vs Select 选型 `[官方明文]`**：需要自定义富选项、筛选排序或 ComboBox/MultiSelect 时用 `Dropdown`；面向移动端优先或依赖原生表单提交时用 `Select`。

```css
/* Carbon Text Input 配方 [示例归纳] */
.cds-field-group { display: flex; flex-direction: column; gap: var(--cds-spacing-03); }
.cds-label {
  font-size: var(--cds-label-01-size);
  line-height: var(--cds-label-01-line-height);
  letter-spacing: var(--cds-label-01-tracking);
  color: var(--cds-text-secondary);
}
.cds-input {
  width: 100%;
  height: var(--cds-control-height-md); /* 默认 40px */
  padding: 0 var(--cds-spacing-05);
  background: var(--cds-field-01);
  color: var(--cds-text-primary);
  border: none;
  border-bottom: 1px solid var(--cds-border-strong-01);
  border-radius: var(--cds-radius);
  font-family: var(--cds-font-sans);
  font-size: var(--cds-body-compact-01-size);
  transition: outline var(--cds-duration-fast-01) var(--cds-ease-productive-standard);
}
.cds-input:focus {
  outline: var(--cds-border-width-focus) solid var(--cds-focus);
  outline-offset: -2px;
}
.cds-input[aria-invalid="true"] {
  outline: var(--cds-border-width-focus) solid var(--cds-support-error);
  outline-offset: -2px;
}
```

---

## 4. Data Table（企业数据表）与 Structured List

### 4.1 五档行高与表头/分页高度严格联动 `[官方明文]`（来源：Carbon · Data Table）
| 尺寸 | 行高 (`px / rem`) | 适用场景 | 联动铁律 |
|---|---|---|---|
| **`xs` (Compact)** | `24px / 1.5rem` | 极高密度监控、日志、金融行情 | `<thead>` 表头行高必须与 `<tbody>` 数据行高严格相等 |
| **`sm` (Short)** | `32px / 2rem` | 紧凑资源管理后台，兼顾密度与舒适 | 工具栏搜索与按钮同步降档至 `32px` |
| **`md` (Medium，默认)** | `40px / 2.5rem` | 绝大多数企业管理表格默认首选 | 分页条（Pagination）高度与行高对齐 |
| **`lg` (Tall)** | `48px / 3rem` | 强调扫读宽松度或触屏交互场景 | 同高联动 |
| **`xl` (Extra Large)** | `64px / 4rem` | **仅当单元格预期容纳 2 行文本时使用** | 同高联动 |

### 4.2 Toolbar 与 Batch Action 蓝色覆盖条 `[官方明文]` + `[示例归纳]`
- **Table Header 区**：上方为独立标题与简短描述区（`--cds-layer-01`），与下方控件无缝衔接，零阴影。
- **Toolbar（默认工具栏）**：高度 `48px`（紧凑表配 `32px`），左/右侧放置可展开搜索框（Search）、筛选图标按钮（Settings / Filter）、及最右侧贴边的 Primary 按钮（如 `+ Create cluster`）。
- **Batch Action Bar（批量操作蓝色顶条）**：用户勾选 ≥ 1 行复选框时，一条 **`--cds-background-brand` (`#0F62FE`)** 实蓝横条以 `110ms` 从上方覆盖 Toolbar：左侧显示白字 `N items selected`，右侧并排高对比白字操作按钮（Delete / Export / Restart）与右侧 `1px` 分隔线后的 `Cancel` 按钮。
- **表头与行线细节**：表头背景采用 `--cds-layer-accent-01`（浅色 `#E0E0E0`，深色 `#393939`），文字 `Semibold 600`；数据行背景 `--cds-layer-01`，仅用底边 `1px solid var(--cds-border-subtle-01)` 区隔，无垂直竖线；选中行切为 `--cds-layer-selected-01`；数值/ID/时间戳列使用 `IBM Plex Mono` 且右对齐。
- **Structured List 对比选型 `[官方明文]`**：当只需展示简洁、高扫读性的键值对或少量关联行，**不需要排序、分页、搜索或批量操作**时，改用更轻量的 `Structured List`（无厚重 Toolbar 与表头灰条）。

```css
/* Data Table 核心与 Batch Action 蓝色覆盖条配方 [示例归纳] */
.cds-table-toolbar {
  position: relative;
  display: flex;
  align-items: stretch;
  justify-content: flex-end;
  height: var(--cds-control-height-lg); /* 48px */
  background: var(--cds-layer-01);
}
.cds-batch-actions {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-left: var(--cds-spacing-05);
  background: var(--cds-background-brand); /* #0f62fe */
  color: var(--cds-text-on-color);
  transition: transform var(--cds-duration-fast-02) var(--cds-ease-productive-entrance);
}
.cds-table { width: 100%; border-collapse: collapse; font-size: var(--cds-body-compact-01-size); }
.cds-table th {
  height: var(--cds-control-height-md); /* 与数据行同步 */
  padding: 0 var(--cds-spacing-05);
  background: var(--cds-layer-accent-01);
  color: var(--cds-text-primary);
  font-weight: var(--cds-font-weight-semibold);
  text-align: left;
}
.cds-table td {
  height: var(--cds-control-height-md);
  padding: 0 var(--cds-spacing-05);
  background: var(--cds-layer-01);
  color: var(--cds-text-secondary);
  border-bottom: 1px solid var(--cds-border-subtle-01);
}
.cds-table tbody tr:hover td {
  background: var(--cds-layer-hover-01);
  color: var(--cds-text-primary);
}
.cds-table tbody tr[aria-selected="true"] td {
  background: var(--cds-layer-selected-01);
  color: var(--cds-text-primary);
}
```

---

## 5. Tile（磁贴容器）

### 5.1 四种变体与零阴影纪律 `[官方明文]`
| 变体 | 交互特征 | 视觉标识与状态 |
|---|---|---|
| **Base (Read-only) Tile** | 静态信息分组（KPI 面板、资源摘要） | 零阴影、`0px` 直角、`--cds-layer-01` 底色、`16px` (`$spacing-05`) 标准内边距 |
| **Clickable Tile** | 整块可点跳转详情或外部链接 | Hover 切 `--cds-layer-hover-01`；右下角固定 `16px` 箭头图标；支持 `2px` Focus 框 |
| **Selectable Tile** | 多选/单选卡片（如选择云集群规格） | 右上角内置复选框/勾选标识；选中后呈 `--cds-layer-selected-01` + 边框强化 |
| **Expandable Tile** | 默认显示摘要，点击展开下方隐藏内容 | 底部/右下角配向下折角图标；展开动效用 `150ms–240ms` Productive Standard 曲线 |

> **Condensed 1px 必填边 `[官方明文]`**：当多个 Tile 以 `Condensed (1px)` 紧凑模式拼接成仪表盘矩阵时，**必须为每个 Tile 加上 `1px solid var(--cds-border-subtle-01)` 描边**，并优先遵守官方 6 种长宽比（`1:1 / 2:1 / 2:3 / 3:2 / 4:3 / 16:9`）。

---

## 6. Tabs（标签页）

### 6.1 Line Tabs vs Contained Tabs `[官方明文]`
| 变体 | 高度规范 | 激活态视觉特征 | 适用场景 |
|---|---|---|---|
| **Line Tabs（默认线条型）** | 默认 `40px`（`2.5rem`），宽松/触控型可达 `48px` | 底部 `2px solid var(--cds-border-interactive)` 蓝线 + `Semibold 600` 主字色；非激活项底边 `2px solid var(--cds-border-subtle-01)` | 页面级或宽阔内容区的轻盈分栏 |
| **Contained Tabs（容器块型）** | `sm 32px` / `md 40px（默认）` / `lg 48px` | 激活项背景与下方内容面板融合为 `--cds-layer-01`，**顶部**呈现 `2px solid var(--cds-border-interactive)` 蓝条；非激活项用 `--cds-layer-accent-01` 灰块并用 `1px` 竖线分隔 | 仪表盘内部模块、需要强容器包裹感的多视图切换 |

- **排布与响应 `[官方明文]`**：严禁把 Tab 文字外挂进 2x Grid 列槽；窄屏溢出时提供左右微调滚动按钮或折叠为 Dropdown。

---

## 7. Modal（模态框）与 Slide-in Side Panel（侧滑面板）

### 7.1 Modal 解剖 `[官方明文]` + `[示例归纳]`
- **四档宽度**：`xs`、`sm`、`md`（默认）、`lg`；容器严格 `0px` 直角，背景使用 `--cds-layer-01`，外部遮罩 `--cds-overlay`（背景压暗可配 `duration-slow-02` 或中等渐变）。
- **标志性 50/50 贴边底部双按钮 `[示例归纳]`**：
  - Carbon Modal 底部**不留空白边距、不缩成两颗小药丸按钮**，而是将 Secondary (`Cancel`) 与 Primary (`Confirm`) 两颗 **`64px (xl)`** 高的直角按钮 **50% / 50% 严丝合缝铺满弹窗底边**（三按钮时 25%/25%/50% 或等分），文字左下对齐；
  - 右上角固定 `48×48px` 方形关闭按钮 `×`。

### 7.2 Slide-in Side Panel（侧滑面板） `[官方明文]`
- 属于 **Grid Influencer**：当用户需要**边看主页面数据边在侧栏填写/审阅**时使用（替代阻断视线的 Modal）；
- 滑出后压缩主内容区宽度并**减少 2x Grid 列数**；
- **关键动效特例 `[官方明文]`**：收起退场时**禁止用 Exit 曲线**，必须改用 **Standard 曲线**（`cubic-bezier(0.2, 0, 0.38, 0.9)`），暗示面板在屏幕边缘外待命、随时可被召回。

```css
/* Modal 底部 50/50 贴边 xl 双按钮配方 [示例归纳] */
.cds-modal {
  background: var(--cds-layer-01);
  border-radius: var(--cds-radius);
  display: flex;
  flex-direction: column;
}
.cds-modal__footer {
  display: grid;
  grid-template-columns: 1fr 1fr; /* 严格 50/50 贴边铺满，零间隙 */
  margin-top: var(--cds-spacing-07);
}
.cds-modal__footer .cds-btn {
  width: 100%;
  min-height: var(--cds-control-height-xl); /* 64px */
}
```

---

## 8. Notifications（Inline / Toast 通知）

### 8.1 标志性左侧 3px 语义竖条 `[官方明文]` + `[示例归纳]`
| 类型 | 出现位置与生命周期 | 视觉解剖 | 动效建议 |
|---|---|---|---|
| **Inline Notification** | 嵌入表单顶部、任务流或容器内部，静态常驻直到解决或手动关闭 | `0px` 直角 + **左侧 `3px` 实色状态竖条**（`--cds-support-error/warning/success/info`）+ 浅色主题配极淡语义底色（如 `--cds-notification-background-error` `#FFF1F1`）+ 其余三边 `1px` 低对比同色系细边；深色主题用 `--cds-layer-01` 配亮态状态色图标与左竖条 | Productive Entrance `150ms` |
| **Toast Notification** | 视口右上角悬浮切入，非阻塞，支持定时自动消失 | 宽约 `288px`（`18rem`），同样保留**左侧 `3px` 状态竖条** + 右上角关闭按钮 + 下方可选时间戳（`12px`）；多条垂直堆叠间隔 `$spacing-03 (8px)` | **Expressive Entrance `240ms`** 入场，**Expressive Exit `240ms`** 永久退出 |

```css
/* Inline Notification（Error 态）配方 [示例归纳] */
.cds-inline-notification {
  display: flex;
  align-items: flex-start;
  gap: var(--cds-spacing-04);
  min-height: var(--cds-control-height-lg); /* 48px */
  padding: var(--cds-spacing-04) var(--cds-spacing-05);
  border-radius: var(--cds-radius);
  border: 1px solid rgba(218, 30, 40, 0.35);
  border-left: var(--cds-border-width-accent) solid var(--cds-support-error); /* 3px */
  background: var(--cds-notification-background-error);
  color: var(--cds-text-primary);
}
```

---

## 9. Tag、Loading 与 Skeleton

### 9.1 Tag（标签） `[官方明文]`
- Carbon 极少数允许圆弧（胶囊形 `--cds-radius-pill`）的组件，专用于元数据分类与筛选标记；
- 三档固定高度：**`sm (18px)`**、**`md (24px，默认)`**、**`lg (32px)`**；
- 色彩采用低饱和浅底配高对比深字（浅色主题如 Blue 20 `#D0E2FF` 底 + Blue 70 `#0043CE` 字；深色主题反转为 Blue 70 底 + Blue 20 字），确保文字清晰满足 `≥ 4.5:1`；支持 Dismissible（带 `×` 关闭按钮）与 Operational（可点触发筛选）。

### 9.2 Loading 与 Skeleton（加载态） `[官方明文]` + `[示例归纳]`
- **Skeleton States（页面/区块首屏加载首选）**：
  - 使用与真实布局严丝合缝的 **`0px` 直角灰色块**（`--cds-skeleton-background` 与 `--cds-skeleton-element`），配合平缓低对比度脉冲动画；
  - 表格骨架保留完整表头高度与行高比例，避免数据到达时布局跳动（CLS）。
- **Loading / Inline Loading**：
  - 全区加载用细线圆环旋转指示器（`--cds-interactive` 弧段 + `--cds-layer-accent-01` 轨道）；
  - 按钮提交或局部保存改用 **Inline Loading**（`16px` 微型圆环 + `Saving...` → 切换绿色对勾 `Saved`），避免锁死整页。

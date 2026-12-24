# 高频组件视觉与交互解剖手册（Components）

> 本分册逐项解剖 Apple HIG 高频核心组件的官方交互规则与视觉落地，全部 CSS 配方严格依赖 [`../resources/tokens.css`](../resources/tokens.css) 中的 `--apple-*` 变量。
> **依据标注**：`[官方明文]`（Apple HIG DocC 2025–2026）、`[示例归纳]`、`[Web 适配建议]`、`[官方未覆盖]`。

---

## 1. Buttons（按钮）

### 官方规范要点 `[官方明文]`
来源：HIG · Buttons（2025 年 12 月 Liquid Glass 更新）
- **三要素**：Style（尺寸、色彩、形态）、Content（SF Symbols / 文案 / 组合）、Role（`Normal` / `Primary` / `Cancel` / `Destructive`）。
- **最小可点热区**：iOS / iPadOS / 常规交互至少 **`44×44 pt`**（Web `44×44px`），视觉尺寸较小时通过外扩透明点击区域满足；自定义按钮**必须提供按压态（Press State）**。
- **每视图仅 1 个 Prominent 主按钮（最多 2 个）**：Prominent 样式将 App Accent 涂在**按钮背景**上以建立唯一焦点；并列多个选项时**用样式（Style）而非尺寸（Size）区分首选**，保持按钮等高整齐。
- **危险操作禁止设为 Primary**：即使删除是用户最可能点的按钮，也绝不能把 `Destructive` 标为默认响应 Return 键的 `Primary` 角色，防止误按丢数据；`Destructive` 使用系统红（`--apple-destructive`）。
- **文案与异步反馈**：英文标题采用动词开头、Title-style capitalization；点击后会打开新窗口/二级视图的 macOS Push Button 文案末尾加省略号 `…`；耗时操作在按钮内部直接显示 Activity Indicator 并切换进行中文案（如 “Checkout” → “Checking out…”）以节省空间。
- **macOS 特殊按钮**：`Square Button`（关联视图增删行，仅用图标无文本、不放窗口顶栏）、`Help Button`（圆形问号，每窗最多 1 个，置于弹窗底部与确认按钮对角，不放顶栏）。

### CSS 视觉配方 `[Web 适配建议]`
```css
.apple-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  min-height: 36px; /* 触控端扩展至 var(--apple-hit-target-min) */
  padding: 0 16px;
  border: none;
  border-radius: var(--apple-radius-pill); /* macOS 紧凑风可改 --apple-radius-sm */
  font-family: var(--apple-font-sans);
  font-size: var(--apple-web-body-size);
  font-weight: var(--apple-weight-semibold);
  cursor: pointer;
  transition: transform var(--apple-duration-fast) var(--apple-ease-standard),
              background-color var(--apple-duration-fast) var(--apple-ease-standard),
              opacity var(--apple-duration-fast) var(--apple-ease-standard);
}
.apple-btn:active { transform: scale(0.97); }
.apple-btn:focus-visible { outline: none; box-shadow: var(--apple-focus-ring); }

/* Prominent：全视图仅 1 处核心主操作 */
.apple-btn--prominent {
  background: var(--apple-accent);
  color: var(--apple-accent-contrast);
}
/* Bordered / Secondary：次级常规操作 */
.apple-btn--bordered {
  background: var(--apple-fill-tertiary);
  color: var(--apple-label-primary);
}
/* Borderless：轻操作与行内动作 */
.apple-btn--borderless {
  background: transparent;
  color: var(--apple-accent);
  padding-inline: 8px;
}
/* Destructive：破坏性操作（不设为 Primary） */
.apple-btn--destructive {
  background: color-mix(in srgb, var(--apple-destructive) 12%, transparent);
  color: var(--apple-destructive);
}
```

---

## 2. Sidebars & Tab Bars（侧栏与标签栏）

### 官方规范要点 `[官方明文]`
来源：HIG · Sidebars & Tab bars（2026 年 6 月更新）
- **优先权与 `sidebarAdaptable`**：顶层区域较少（建议默认 `≤ 5` 项）时优先用 `Tab Bar` 把最大画幅留给内容；信息架构复杂时采用 `sidebarAdaptable`（宽屏可展开为 `Sidebar` 或顶部 `Tab Bar`，窄屏自动退回底部 `Tab Bar`）。
- **Sidebar 纪律**：
  - 层级**不超过 2 级**；更深层级改用三栏 `Split View`（侧栏 + 内容列表 + 详情）。
  - 支持用 `Disclosure` 折叠分组、允许用户隐藏侧栏（但**不要默认隐藏**）并自定义常用项顺序。
  - **背景延伸**：富媒体内容须延伸至悬浮 `Liquid Glass` 侧栏下方（水平滚动或 `backgroundExtensionEffect` 镜像模糊），绝不在侧栏边缘生硬截断。
  - 侧栏图标默认跟随系统/应用 Accent 色，仅在需特殊语义区分时极克制使用固定色（如 Mail 的黄色 VIP 图标）；**macOS 侧栏底端严禁放关键信息或操作**。
- **Tab Bar 纪律**：
  - **仅用于跨区域导航，严禁放当前页操作命令**（动作命令属于 `Toolbar`）。
  - 始终保持可见（仅全屏模态可覆盖）；**不要禁用或隐藏内容为空的 Tab**，应在空页内说明原因；避免出现 `More` 溢出 Tab。
  - 必须配简短单词标签 + 填充风格图标（`Compact` 宽窄下图标在文字上方，`Regular` 横向态图标与文字并排）；红点 Badge 仅留给关键未读/紧急信息。
  - iOS 支持带附属条（如 MiniPlayer）时向下滚动自动最小化 Tab Bar（`TabBarMinimizeBehavior`），并可在末端提供独立 Search Tab。

### CSS 视觉配方 `[Web 适配建议]`
```css
/* Liquid Glass 悬浮侧栏 */
.apple-sidebar {
  width: var(--apple-sidebar-width);
  padding: 12px 10px;
  background: var(--apple-glass-regular-bg);
  backdrop-filter: var(--apple-glass-regular-blur);
  -webkit-backdrop-filter: var(--apple-glass-regular-blur);
  border-inline-end: var(--apple-split-divider-width) solid var(--apple-separator);
}
.apple-sidebar-item {
  display: flex;
  align-items: center;
  gap: 10px;
  min-height: 36px;
  padding: 6px 10px;
  border-radius: var(--apple-radius-sm);
  color: var(--apple-label-primary);
  font-size: 14px;
  font-weight: var(--apple-weight-medium);
}
.apple-sidebar-item[aria-current="page"] {
  background: var(--apple-selection-bg);
  color: var(--apple-accent);
  font-weight: var(--apple-weight-semibold);
}

/* 移动端悬浮 Tab Bar */
.apple-tabbar {
  position: fixed;
  inset-inline: 16px;
  inset-block-end: calc(12px + var(--apple-safe-bottom));
  display: flex;
  justify-content: space-around;
  padding: 6px 8px;
  border-radius: var(--apple-radius-pill);
  background: var(--apple-glass-regular-bg);
  backdrop-filter: var(--apple-glass-regular-blur);
  -webkit-backdrop-filter: var(--apple-glass-regular-blur);
  border: 0.5px solid var(--apple-glass-regular-border);
  box-shadow: var(--apple-shadow-float);
}
```

---

## 3. Toolbars & Scroll Edge Effect（工具栏与滚动边缘柔化）

### 官方规范要点 `[官方明文]`
来源：HIG · Toolbars & Scroll views（2026 年 6 月更新）
- **三区逻辑编组（最多约 3 组）**：
  - **Leading（起始侧）**：返回按钮、侧栏显隐开关、页面标题与文档级菜单（不可自定义）。
  - **Center（居中区）**：高频常规操作（窗窄时自动折叠进系统溢出菜单）。
  - **Trailing（结束侧）**：常驻核心动作、Inspector 开关、搜索框、`More` 菜单，以及唯一的 `.prominent` 主操作（如 `Done`/`Submit`）。
- **标题纪律**：简洁明确（建议 `< 15` 字符）；**严禁用 App 名称作为窗口标题**；单窗上下文明确时（如单篇笔记）可留空；iOS 顶层页用 Large Title 并在滚动时自动收缩为紧凑标题。
- **图标与间距纪律**：优先使用**无外框**的 `SF Symbols`；标准 Back / Close 按钮只用图标不额外拼 “Back” / “Close” 文字；**文字按钮与图标按钮之间、多个文字按钮之间必须插入固定间隔分组**，避免视觉粘连成单个控件；内部控件圆角须与工具栏外圆角同心。
- **Scroll Edge Effect（滚动边缘柔化）**：仅当滚动内容从悬浮工具栏下方经过时使用（非装饰品），默认优先 `automatic`（多控件/固定表头自动偏不透明清晰分离），另有 `hard`（清晰边缘模糊）与 `soft`（渐变羽化模糊）；**每个视图只施用一处**，多栏 Split View 中各栏的 Scroll Edge Effect 高度必须对齐。

### CSS 视觉配方 `[Web 适配建议]`
```css
.apple-toolbar-wrap {
  position: sticky;
  top: 0;
  z-index: 20;
  padding: calc(10px + var(--apple-safe-top)) 16px 14px;
  background: var(--apple-scroll-edge-soft-bg); /* Soft Scroll Edge Effect 近似 */
}
.apple-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}
.apple-toolbar-group {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 4px;
  border-radius: var(--apple-radius-pill);
  background: var(--apple-glass-regular-bg);
  backdrop-filter: var(--apple-glass-regular-blur);
  -webkit-backdrop-filter: var(--apple-glass-regular-blur);
  border: 0.5px solid var(--apple-glass-regular-border);
  box-shadow: var(--apple-shadow-subtle);
}
```

---

## 4. Lists & Tables（列表与表格）

### 官方规范要点 `[官方明文]`
来源：HIG · Lists and tables
- **风格匹配数据与平台**：
  - `Inset Grouped`（iOS/iPadOS 设置与配置首选）：在 `--apple-bg-grouped-primary` 底布上浮起 `--apple-bg-grouped-secondary` 圆角分组块，配顶部组标题与底部脚注说明。
  - `Plain`：纯列表，适合长内容流。
  - `Sidebar`：导航目录专用，配胶囊/圆角选中态。
  - `macOS Bordered / Multicolumn Table`：多列数据支持点击表头双向排序、拖拽调列宽、**交替行底色**辅助横向追踪；层级树形数据改用 `Outline View`（带展开三角）。
- **选中反馈分化**：用于层级导航的列表须**持久高亮选中行**；用于选择选项的列表仅瞬时闪烁高亮，并以**勾选符号（Checkmark）**标示选中态。
- **行高弹性与省略策略**：Dynamic Type 大字号下允许单行自动增高为多行；窄列中对文件名等首尾关键内容优先采用**中间省略（Middle Truncation）**。
- **尾部附件语义严守**：向右钻取下一级视图用 **Disclosure Indicator（`>` 尖括号）**；原地展开当前项附加详情用 **Detail Disclosure（`i` 信息按钮）**，两者不可混用；若行尾已有附件控件，**严禁在右侧叠加 A–Z 字母索引条**防误触。

### CSS 视觉配方 `[Web 适配建议]`
```css
.apple-list-grouped {
  background: var(--apple-bg-grouped-secondary);
  border-radius: var(--apple-radius-lg);
  overflow: hidden;
}
.apple-list-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  min-height: var(--apple-hit-target-min);
  padding: 11px 16px;
  color: var(--apple-label-primary);
  position: relative;
}
/* 缩进式内部分割线（左端对齐文案起点，最后一行隐藏） */
.apple-list-row:not(:last-child)::after {
  content: "";
  position: absolute;
  inset-inline: 16px 0;
  inset-block-end: 0;
  height: 0.5px;
  background: var(--apple-separator);
}
```

---

## 5. Boxes（`GroupBox` 分组容器）

### 官方规范要点 `[官方明文]`
来源：HIG · Boxes
- **体量远小于视口**：Box 逼近整个窗口大小时即丧失“分组”意义，还会挤压留白。
- **严禁 `Box` 嵌套 `Box`**：Box 的边界已是强视觉信号，套娃会让画面拥挤局促；容器内部的子分组必须改用**内边距与缩进对齐**表达。
- **标题规范**：简短陈述词组，采用句首大写（Sentence-style capitalization），**不加句末标点**（仅设置面板内可在标题后加冒号 `:`）；macOS 默认将标题显示在 Box 外部上方，iOS/iPadOS 默认使用 Secondary / Tertiary 背景色区分。

### CSS 视觉配方 `[Web 适配建议]`
```css
.apple-groupbox {
  background: var(--apple-bg-secondary);
  border: 0.5px solid var(--apple-separator);
  border-radius: var(--apple-radius-md);
  padding: 16px;
}
.apple-groupbox__title {
  margin: 0 0 8px 4px;
  font-size: var(--apple-mac-headline-size);
  font-weight: var(--apple-weight-semibold);
  color: var(--apple-label-secondary);
}
```

---

## 6. Forms & Input Controls（文本输入、开关、滑块、分段控件）

### 官方规范要点 `[官方明文]`
来源：HIG · Text fields / Toggles / Sliders / Segmented controls
- **Text Fields**：仅用于短文本（大段文本改用 `Text View`）；Placeholder 会在输入后消失，重要字段须保留**独立外部标签**；敏感信息用安全输入掩码；输入框宽度与预期内容长度匹配，多字段纵向堆叠并对齐宽度；iOS 行尾提供 Clear 清除按钮；数值项用本地化数字格式器，邮箱在失焦时校验、用户名/密码在失焦前实时校验。
- **Toggles（Switch / Checkbox / Radio）**：
  - iOS/iPadOS：**`Switch` 样式仅用于列表行内**（列表外改用具备高亮切换态的 Toggle Button）；默认开启色为系统绿 `--apple-green`，必要时可换 App Accent。
  - macOS：三者均**只能放在窗口正文区，严禁放入 Toolbar 或状态栏**。强调整组开关用 `Switch`（分组表单内子项用 Mini Switch）；多级依赖与多选用 `Checkbox`（支持 `mixed` 横杠态，靠缩进表达父子关系）；`2–5` 个互斥选项用 `Radio Button`（超过 5 项改用 `Pop-up Button`）。
- **Sliders**：水平滑块**始终 Leading 为最小、Trailing 为最大**，垂直滑块底小顶大；大范围精确调节建议在右侧配**数值输入框 + Stepper**；支持实时预览反馈；macOS 离散档位可加刻度线（Tick Marks）并仅标首尾或关键非线性刻度；激活拖动瞬间滑块拇指可呈现 `Liquid Glass` 质感。
- **Segmented Controls**：`2–5` 项（宽屏最多 `5–7` 项）等宽线性排列；**同一控件内只能全文字或全图标，禁止图文混排**；**只能全为状态单选/多选或全为瞬时动作，禁止混用**；iOS 用于切换紧密相关子视图（跨主板块用 Tab Bar），macOS 主内容区切换优先 `Tab View`，Toolbar/Inspector 内用 Segmented Control。

### CSS 视觉配方 `[Web 适配建议]`
```css
/* Text Field */
.apple-input {
  width: 100%;
  min-height: 36px;
  padding: 8px 12px;
  border-radius: var(--apple-radius-sm);
  border: 0.5px solid var(--apple-separator);
  background: var(--apple-bg-primary);
  color: var(--apple-label-primary);
  font: var(--apple-weight-regular) var(--apple-web-body-size)/1.4 var(--apple-font-sans);
}
.apple-input::placeholder { color: var(--apple-placeholder); }
.apple-input:focus {
  outline: none;
  border-color: var(--apple-accent);
  box-shadow: var(--apple-focus-ring);
}

/* Segmented Control */
.apple-segmented {
  display: inline-grid;
  grid-auto-flow: column;
  grid-auto-columns: 1fr;
  padding: 2px;
  border-radius: calc(var(--apple-radius-sm) + 2px);
  background: var(--apple-fill-tertiary);
}
.apple-segmented__item {
  padding: 5px 14px;
  border: none;
  border-radius: var(--apple-radius-sm);
  background: transparent;
  color: var(--apple-label-primary);
  font-size: 13px;
  font-weight: var(--apple-weight-medium);
  transition: background-color var(--apple-duration-fast) var(--apple-ease-standard);
}
.apple-segmented__item[aria-pressed="true"] {
  background: var(--apple-bg-elevated-primary);
  font-weight: var(--apple-weight-semibold);
  box-shadow: var(--apple-shadow-subtle);
}

/* Switch */
.apple-switch {
  appearance: none;
  width: 51px;
  height: 31px;
  border-radius: var(--apple-radius-pill);
  background: var(--apple-fill-primary);
  position: relative;
  cursor: pointer;
  transition: background-color var(--apple-duration-fast) var(--apple-ease-standard);
}
.apple-switch::after {
  content: "";
  position: absolute;
  top: 2px;
  inset-inline-start: 2px;
  width: 27px;
  height: 27px;
  border-radius: 50%;
  background: #ffffff;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.18);
  transition: transform var(--apple-duration-fast) var(--apple-ease-spring);
}
.apple-switch:checked { background: var(--apple-success); }
.apple-switch:checked::after { transform: translateX(20px); }
```

---

## 7. Modality & Overlays（Sheets / Popovers / Alerts / Action Menus）

### 官方规范要点 `[官方明文]`
来源：HIG · Sheets / Popovers / Alerts / Menus
- **Sheets**：
  - 处理与当前上下文强相关的有界短任务；**主界面每次最多只开一个 Sheet**（绝不 Sheet 叠 Sheet）。
  - **按钮成对红线**：出现 `Done` 时必须配 `Cancel`（Leading）或 `Back`（多步骤后续页），绝不可孤零零只放 `Done`；也**绝不同时展示 `Back`、`Cancel`、`Done` 三个按钮**。
  - iOS 支持 `medium`（半屏渐进披露）与 `large`（全高）两种 `Detent`，可调高 Sheet 顶部显示 **Grabber** 横条并支持下拉手势关闭（有未保存草稿时先弹 Action Sheet 确认）；iPadOS 优先 Form/Page Sheet 居中呈现；macOS 允许在 Sheet 打开时继续操作应用的其他窗口。
- **Popovers**：
  - 仅用于少量临时检查或快捷设置；箭头直指触发源且尽量不遮挡触发源；**每次只开 1 个，绝不级联嵌套 Popover**；其上除 Alert 外不叠其他浮层。
  - **仅用于宽屏（Regular）**，在窄屏（Compact）自动转为全屏/半屏 Sheet；点击外部自动关闭的非模态 Popover **必须自动保存更改**（仅显式点 Cancel 才丢弃）；**严禁用 Popover 展示警告**。
- **Alerts**：
  - 极度克制使用，仅在需立即阻断决策时出现；**纯通知、应用启动时、或常见可撤销破坏操作（如删邮件/文件）一律不弹 Alert**。
  - 最多 3 个按钮；标题直接中性具体（禁写 “Error 329347”），不超过 2 行；**避免用含糊的 “OK” / “Yes” / “No”**，改用具体动词（如 “Delete” / “Erase” / “Reply”）。
  - 布局位置：横排时首选/默认按钮放 **Trailing**、`Cancel` 放 **Leading**；竖排时首选放顶部、`Cancel` 放底部；破坏性确认必配 `Cancel` 且不把破坏项或 `Cancel` 设为默认自动确认项；支持 `Esc` / `Cmd+.` 取消。
- **Action Menus**：
  - 动词短标签、去掉英语冠词（a/an/the）、需后续输入的命令加 `…`；常用高频命令置顶，相关命令编组并用分割线隔开；即使全组不可用也保持菜单可打开以便用户发现功能。
  - **图标一致性**：同组菜单项**要么全配清晰图标，要么全不配**，绝不拼凑无意义装饰图标。
  - 子菜单限 **1 级深度**、约 `≤ 5` 项（用于合并 3 个以上共享前缀的项，如 `Sort by ▸`）；iOS 支持 Small（顶排 4 个纯图标快捷动作）、Medium（顶排 3 个图文快捷动作）、Large（纯列表）三种布局。

### CSS 视觉配方 `[Web 适配建议]`
```css
.apple-overlay-surface {
  background: var(--apple-glass-regular-bg);
  backdrop-filter: var(--apple-glass-regular-blur);
  -webkit-backdrop-filter: var(--apple-glass-regular-blur);
  border: 0.5px solid var(--apple-glass-regular-border);
  border-radius: var(--apple-radius-xl);
  box-shadow: var(--apple-shadow-modal);
}
.apple-menu {
  min-width: 210px;
  padding: 6px;
  border-radius: var(--apple-radius-lg);
  background: var(--apple-glass-regular-bg);
  backdrop-filter: var(--apple-glass-regular-blur);
  -webkit-backdrop-filter: var(--apple-glass-regular-blur);
  border: 0.5px solid var(--apple-glass-regular-border);
  box-shadow: var(--apple-shadow-float);
}
.apple-menu__item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 8px 10px;
  border-radius: var(--apple-radius-inner-of-lg); /* 同心圆角 16 - 6 = 10px */
  font-size: 14px;
  color: var(--apple-label-primary);
}
.apple-menu__item:hover {
  background: var(--apple-accent);
  color: var(--apple-accent-contrast);
}
```

---

## 8. Search & Empty States（搜索与空态）

### 官方规范要点 `[官方明文]` + `[示例归纳]`
来源：HIG · Search fields（2026 年 6 月更新）& HIG · Tab bars / Alerts
- **Search 放置策略**：
  - **iPadOS / macOS**：常规全应用/多栏搜索放 **Toolbar Trailing 侧**（不遮挡列表与详情）；过滤侧栏目录放 **Sidebar 顶部**；偏重探索发现的媒体应用（如 Music/TV）放进独立 **Search Tab / Sidebar 项**。
  - **iOS**：可作为 Tab Bar 末端的独立 Search Tab（Standard 落地页探索 vs Button 形态即点即输）、底部/顶部 Toolbar 搜索项，或紧邻单一局部列表的 Inline 搜索框（滚动时可吸附顶栏）。
- **搜索体验增强**：输入即刻过滤（Instant Search）、Placeholder 说明搜索范围、提供最近搜索与预测建议；用 **Scope Bar** 过滤明确大类（**默认落在更宽范围**，再由用户收窄），用 **Tokens（胶囊化筛选词）** 封装常用条件（如特定联系人或媒体类型）并与搜索建议配对。
- **Empty States（空态与无内容反馈）** `[示例归纳]` + `[官方明文]`：
  - 绝不隐藏对应导航 Tab，也绝不在应用启动无网时粗暴弹 Alert；优先展示缓存数据 + 非侵入式状态提示，或使用类似 SwiftUI `ContentUnavailableView` 的居中空态：一枚中性单色 `SF Symbol`（`--apple-label-tertiary`）+ 简洁加粗标题（`Title 3` / `Headline`）+ 1–2 行解释文案（`--apple-label-secondary`）+ 至多 1 个明确恢复/创建按钮（如“新建笔记”或“清除筛选”）。

### CSS 视觉配方 `[Web 适配建议]`
```css
.apple-search {
  display: flex;
  align-items: center;
  gap: 8px;
  height: 36px;
  padding: 0 12px;
  border-radius: var(--apple-radius-pill);
  background: var(--apple-fill-tertiary);
  color: var(--apple-label-primary);
}
.apple-search input {
  flex: 1;
  border: none;
  background: transparent;
  color: inherit;
  font: inherit;
  outline: none;
}
.apple-search-token {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 8px;
  border-radius: var(--apple-radius-pill);
  background: var(--apple-accent-soft);
  color: var(--apple-accent);
  font-size: 13px;
  font-weight: var(--apple-weight-medium);
}
.apple-empty-state {
  display: grid;
  place-items: center;
  text-align: center;
  gap: 8px;
  max-width: 340px;
  margin: 64px auto;
  color: var(--apple-label-secondary);
}
```

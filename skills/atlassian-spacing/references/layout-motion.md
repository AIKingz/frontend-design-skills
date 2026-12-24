# Atlassian Design System · 间距、网格、高度与动效深度手册

> **依据标注约定**：`[官方明文]`（源自 Atlassian Design System · Foundations: Spacing, Grid, Elevation & Motion）、`[示例归纳]`（提炼自 ADS 官方图示与令牌结构）、`[Web 适配建议]`（标准 CSS 响应式落地代码）。所有 CSS 变量均定义于 [`../resources/tokens.css`](../resources/tokens.css)。

---

## 第一部分：Spacing 间距系统 `[官方明文]`

### 1.1 8px 基准单位与 14 级完整刻度表
ADS 间距系统以 **`8px`（`space.100`）** 为唯一基准单位；所有令牌后缀数字代表基准单位的**百分比**（例如 `space.200` = `200% × 8px = 16px`），范围从 `0px` 到 `80px`。代码中应始终使用间距令牌替代裸 `px` / `rem` 数值。

| Token | 基准倍率 | REM 值 | Pixel 值 | 带宽分段 | 典型用途 |
|---|---:|---:|---:|---|---|
| `space.0` | `0×` | `0rem` | `0px` | Small | 零间距贴合 |
| `space.025` | `0.25×` | `0.125rem` | `2px` | Small | 极细微光学微调、徽章微距 |
| `space.050` | `0.5×` | `0.25rem` | `4px` | Small | 小图标与文字、表单标签与输入框、Lozenge 内距 |
| `space.075` | `0.75×` | `0.375rem` | `6px` | Small | 图标按钮间隙、紧凑微控件内距 |
| **`space.100`** | **`1×`** | **`0.5rem`** | **`8px`** | **Small (基准)** | 按钮组间隙、表格单元格内距、触发器与下拉菜单间距、卡片内紧元素垂直距 |
| `space.150` | `1.5×` | `0.75rem` | `12px` | Medium | 按钮水平内距、常规正文段距、移动端 Grid Gutter |
| `space.200` | `2×` | `1rem` | `16px` | Medium | 头像/大图标与文案（SectionMessage）、桌面端 Grid Gutter、长文段距、常规卡片内距 |
| `space.250` | `2.5×` | `1.25rem` | `20px` | Medium | 宽松卡片内距、中等分组间距 |
| `space.300` | `3×` | `1.5rem` | `24px` | Medium | Modal 内边距、表单大节间距、卡片内宽松垂直区隔 |
| `space.400` | `4×` | `2rem` | `32px` | Large | 桌面端 Grid Margin、页面区块间大分隔、Flag 内容对齐 |
| `space.500` | `5×` | `2.5rem` | `40px` | Large | 顶栏到页首主标题顶部留白、主要视觉分区 |
| `space.600` | `6×` | `3rem` | `48px` | Large | 大型着陆/概览区块垂直留白 |
| `space.800` | `8×` | `4rem` | `64px` | Large | 宽敞页面头部或空状态上下呼吸感 |
| `space.1000` | `10×` | `5rem` | `80px` | Large | 全页级超大留白上限 |

### 1.2 三段带宽分工与负值令牌（`Bleed` 优先原则）`[官方明文]`
- **Small（`space.0`–`space.100`，`0–8px`）**：高密度与小组件区域——小图标与文字、徽章/图标按钮/表格单元格内距、重复按钮组间隙、输入框内部 padding、卡片内标题与描述垂直间距、触发器与下拉浮层间隙。
- **Medium（`space.150`–`space.300`，`12–24px`）**：标准与较宽松组件区域——常规按钮内距、头像/大图标与内容间距（如 SectionMessage）、卡片内宽松元素垂直距、低密度列表项间距。
- **Large（`space.400`–`space.1000`，`32–80px`）**：宏观页面布局——页面顶距与头部留白、主内容大区块分隔、大型反馈组件（Flag）内部对齐。
- **负值令牌（`space.negative.025` 至 `space.negative.400`，`-2px` 到 `-32px`）**：用于突破父容器 padding 或元素重叠（如重叠头像组、卡片内全宽横幅）。**官方硬要求：在直接调用 `space.negative.*` 之前，必须先检查能否用 `Bleed` 原语实现**——`Bleed` 专为受控负空白设计，能避免散落的负 margin 破坏父子契约。

### 1.3 五条官方布局指南（含 Optical Adjustment 光学微调）`[官方明文]`
1. **Group by similarity（按相似性分组）**：语义相同的集合（如列表项、表格行、同类卡片）使用一致间距，形成稳定整体感；严禁同类项采用忽大忽小的随机间距。
2. **Group by proximity（按亲密性分组）**：距离即语义——越相关的元素（如同一表单字段的标签、输入框与错误提示）间距越小，无关区块间距显著拉大，加速扫描理解。
3. **Create order and hierarchy（建立秩序与层级）**：利用尺寸比例与周边留白量对信息排序——重要内容周围赋予更充裕的留白吸引聚焦，绝不让页面所有元素拥有同等视觉权重。
4. **Introduce visual rhythm（引入视觉节奏）**：在列表与表格内保持重复等距建立可预期扫描韵律；在跨区块层面通过间距与体量的有意识变化，制造焦点对比与自然阅读流。
5. **Use optical adjustment（光学微调）**：**不可机械迷信数值绝对相等**。不同图形（圆图标、三角箭头、斜体字、不规则头像）拥有不同视觉重量，在标准刻度下可能肉眼显偏。ADS 明确允许设计师与工程师**在 `space.*` 刻度内借助视觉直觉做微小增减**（如 `+2px` / `-2px`），以肉眼视觉平衡优先于死板像素一致。

---

## 第二部分：主内容区 12 列网格与断点体系（Grid）`[官方明文]`

### 2.1 作用域硬边界与三要素
- **唯一作用域**：12 列网格**仅包裹应用的 Main Content Area（主内容区）**；Top Nav（顶栏）、Side Nav（侧栏）与 Right Panel（右侧抽屉/评论面板）由外层 Layout 结构独立管理，**严禁把 12 列网格拉通覆盖侧栏或右面板**。
- **三要素**：
  - **Columns**：主内容区水平等分为 12 列（中小屏降为 6 列 / 2 列），顶层容器可跨 `12`、`6`、`4` 列，或居中跨 `8`、`10`、`12` 列；
  - **Gutters**：列与列之间的间隔；
  - **Margins**：外侧列与主内容区边界之间的留白；**严禁内容溢出侵入 Gutter 或 Margin**。

### 2.2 顶层容器 vs 小元素分工与 Nested Grids `[官方明文]`
- **对齐 Grid 的对象**：仅限主内容区的**顶层内容容器**（卡片组、图像区块、文本块、数据表格容器、表单容器、看板列框架）。
- **不对齐 Grid 的对象**：
  1. **小元素（按钮、输入框、图标、标签）**：严禁强行按栅格列宽摆放，一律使用 `Stack` / `Inline` + `space.*` 管理；
  2. **顶层容器内部元素**（如卡片里的标题/按钮、表格里的各列、看板列里的卡片）：优先用 `space.*` 排布；若容器内部确需嵌套二维栅格（Nested Grid），也应使用 `space.*` 作为沟槽，切勿复用主内容区 Grid 组件；
  3. **浮层（Modal / Tooltip / Dropdown）**：悬浮于页面之上，完全独立于主网格。

### 2.3 完整 6 档视口断点表 `[官方明文]`
> **关键规则**：断点永远基于**浏览器完整视口宽度（Viewport Width）**判定，而非主内容区剩余宽度。**展开或收起 Side Nav / Right Panel 不会切换当前 Grid 断点**。每个页面至少须适配两个以上断点，且**必须包含移动端 `xxs`**。

| 设备分类 | Breakpoint | 完整视口宽度（Viewport） | Columns | Gutters | Margins |
|---|---|---|---:|---|---|
| **Mobile** | `xxs` | `320 – 479px` | `2` | `space.150` (`12px`) | `space.200` (`16px`) |
| **Tablet** | `xs` | `480 – 767px` | `6` | `space.150` (`12px`) | `space.200` (`16px`) |
| **Tablet** | `s` | `768 – 1023px` | `6` | `space.150` (`12px`) | `space.200` (`16px`) |
| **Desktop** | `m` | `1024 – 1439px` | `12` | `space.200` (`16px`) | `space.400` (`32px`) |
| **Desktop** | `l` | `1440 – 1767px` | `12` | `space.200` (`16px`) | `space.400` (`32px`) |
| **Desktop** | `xl` | `1768+px` | `12` | `space.200` (`16px`) | `space.400` (`32px`) |

### 2.4 三宽模式严苛适用场景与反模式 `[官方明文]`

| Grid 模式 | 最大宽度（含 Margins） | 适用场景（Do） | 严禁场景（Don't） |
|---|---|---|---|
| **`Fixed-wide`（默认）** | **`1296px`**（居中） | 仪表盘、项目目录、搜索结果、Issue 列表、配置表单等受益于结构约束的常规页面 | **严禁用于长文档/博客**（行长过长损害阅读效率） |
| **`Fixed-narrow`** | **`864px`**（居中） | 长篇文档、Wiki 知识库、博客文章、规范说明（个别页头或超宽表格可按需破出窄栏） | **严禁用于看板或宽数据表**（水平空间严重不足） |
| **`Fluid`** | **无上限**（填满主区） | 仅限**天然横向扩展、无自然宽度上限**的画布——敏捷看板（Kanban Board）、白板（Whiteboard） | **严禁用于仪表盘、表格目录或长文**（超大屏下元素视觉关系彻底散架） |

> 当主内容区实际可用宽度小于 Fixed 最大宽度时（如移动端或平板），Fixed 自动表现为 Fluid 撑满可用区 `[官方明文]`。

```css
/* [Web 适配建议] ADS 主内容区 12 列网格 CSS 配方 */
.ds-main-grid {
  width: 100%;
  margin-inline: auto;
  box-sizing: border-box;
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  column-gap: var(--ds-grid-gutter-compact); /* 12px */
  padding-inline: var(--ds-grid-margin-compact); /* 16px */
}
.ds-main-grid--wide { max-width: var(--ds-grid-max-width-wide); }     /* 1296px */
.ds-main-grid--narrow { max-width: var(--ds-grid-max-width-narrow); } /* 864px */
.ds-main-grid--fluid { max-width: none; }

@media (min-width: 480px) {
  .ds-main-grid { grid-template-columns: repeat(6, minmax(0, 1fr)); }
}
@media (min-width: 1024px) {
  .ds-main-grid {
    grid-template-columns: repeat(12, minmax(0, 1fr));
    column-gap: var(--ds-grid-gutter-desktop);   /* 16px */
    padding-inline: var(--ds-grid-margin-desktop); /* 32px */
  }
}
```

---

## 第三部分：Elevation 四级高度、Overflow 与 Z-index `[官方明文]`

### 3.1 四级基础高度 + Overflow 特殊层
1. **`Sunken`**（`elevation.surface.sunken`）：最低凹槽层，为分组内容提供背景井（如看板列底槽）。**严禁放在 `Raised` 或 `Overlay` 上，只能直接坐落于 `Default` 表面之上**；在其他层级需要分区时改用留白或 `1px` 边框。
2. **`Default`**（`elevation.surface`）：所有页面和文档的零高度基准面；静态卡片通过 `Default + 1px solid color.border` 建立边界，不抬升。
3. **`Raised`**（**必须成对使用** `elevation.surface.raised` + `elevation.shadow.raised`）：专供**可移动/可拖拽卡片**（Jira、Trello 任务卡）；特殊情况下可作页面**唯一强调焦点**，但若边框或留白已够清晰则禁止使用。
4. **`Overlay`**（**必须成对使用** `elevation.surface.overlay` + `elevation.shadow.overlay`）：最高层级，覆盖于其他 UI 之上（Modal、Dropdown、Inline Dialog、浮动工具栏、浮动单动作按钮）；支持 Overlay 叠放于另一 Overlay 之上。
   - **浮动按钮合并红线**：若需在页面上方悬浮多个动作按钮，**必须合并进一个浮动工具栏，严禁两个独立浮动按钮并排摆放**。
5. **`Overflow`**（`elevation.shadow.overflow`）：专用于指示内容已滚出视口边界（尤其在表格或极紧凑容器内，普通边框易与单元格边线混淆时）；不支持 `box-shadow` 时改用 `elevation.shadow.overflow.perimeter` + `elevation.shadow.overflow.spread`。

### 3.2 Elevation 交互态规则（二选一，禁混用）`[官方明文]`
- **方式 A（推荐默认）：表面变色 Token**：使用 `*.hovered` 与 `*.pressed` 表面令牌（如 `--ds-surface-raised-hovered`），适合所有尺寸组件。
- **方式 B（克制使用）：高度跃迁**：仅允许对 `Default` 和 `Raised`（不含 `Overlay`）执行——Hover 时升至 `Overlay`（表面+阴影），Press 时回落至 `Raised`（表面+阴影）。**禁止用于小尺寸组件，且严禁同时混用方式 A 与方式 B**。
- **拖拽态（Dragged）**：任何被拖拽的元素在拖动期间立即切至 **`Overlay` 高度**，释放落位后立即恢复原高度。
- **表面与阴影严格配对**：绝不可把 `Raised` 表面配 `Overlay` 阴影，或混搭其他非配对组合。

### 3.3 官方 Z-index 堆叠阶梯（`100–800`）`[官方明文]`
| Z-index | CSS 变量 | 典型组件 | 对应 Elevation 层级 |
|---:|---|---|---|
| `100` | `--ds-z-base` | 基础层预留 | None |
| `200` | `--ds-z-nav` | Atlassian Navigation（顶栏/侧栏） | Default |
| `300` | `--ds-z-inline-dialog` | Inline Dialog | Overlay |
| `400` | `--ds-z-popup` | Popup / Dropdown Menu | Overlay |
| `500` | `--ds-z-blanket` | Blanket（半透明遮罩） | None |
| `510` | `--ds-z-modal` | Modal Dialog | Overlay |
| `600` | `--ds-z-flag` | Flag（通知条组） | Overlay |
| `700` | `--ds-z-spotlight` | Spotlight（新手聚焦引导） | Overlay |
| `800` | `--ds-z-tooltip` | Tooltip | None |

---

## 第四部分：Motion 动效体系 `[官方明文]`

### 4.1 四项核心原则
1. **Human（人性有机）**：自然、有节奏、温润而不机械。
2. **Clarity（服务清晰）**：动效是澄清“什么变了、为何变、下一步去哪”的语义层，而非视觉炫技；添加前反问：“去掉它，用户会丢失上下文吗？”
3. **Accessible（无障碍优先）**：严格尊重系统 `prefers-reduced-motion`；禁止闪烁、高频振荡或大面积扫屏动画；关闭全部动效后界面仍须 100% 可用。
4. **Performant（极速流畅）**：强化速度感与工作流顺畅度，绝不让用户为等动画播完而卡顿。

### 4.2 频率分层、退场节奏与单视觉焦点纪律
- **高频交互（`50–150ms`）**：每天触发数十次的列表行悬停（**`50ms`**）、按钮按下、复选框、标签切换，**硬性要求 `< 150ms`**，近乎瞬时响应。
- **空间转场（`150–400ms`）**：元素入场、退场或位移，尺寸越大时长越舒展——**Dropdown 入场 `150ms`**、**Modal 入场 `250ms`**、大抽屉面板 `300ms`。
- **低频品牌时刻**：仅首次使用、Onboarding 引导或团队里程碑时刻才允许更有温度的表达性动效。
- **退场永远快于入场**：关闭弹窗/收起菜单时加速撤离（如 Modal 入 `250ms` / 出 `150ms`），立刻把视野还给主任务。
- **单视觉焦点领衔（Single Focal Point）**：当多个元素需要联动变化时，只保留 **1 个主事件领衔**，其余做克制配合，严禁多处同时飞入弹跳争夺注意力。

### 4.3 四条官方 `cubic-bezier` 曲线与语义 Token 结构 `[官方明文]`
ADS 语义动效 Token（如 `motion.popup.enter`）将 **Duration（时长） + Easing Curve（曲线） + Motion Properties（属性：`Scale` / `Fade` / `Slide` / `Color`）** 打包成单一意图令牌：

| 官方曲线名 | Cubic-Bezier 数值 | CSS 变量 | 运动性格与适用场景 |
|---|---|---|---|
| **Ease-out bold** | `cubic-bezier(0, 0.4, 0, 1)` | `--ds-motion-ease-out-bold` | 疾速抵达并干脆刹停——**Panel 侧滑入场、Flag 通知滑入** |
| **Ease-in-out bold** | `cubic-bezier(0.4, 0, 0, 1)` | `--ds-motion-ease-in-out-bold` | 轻柔起步、平稳落位——**Modal 缩放呈现、列表/看板卡片重定位** |
| **Ease-in practical** | `cubic-bezier(0.6, 0, 0.8, 0.6)` | `--ds-motion-ease-in-practical` | 慢起快走、干净撤离——**所有组件退场（Dropdown / Modal / Flag 关闭）** |
| **Ease-out practical** | `cubic-bezier(0.4, 1, 0.6, 1)` | `--ds-motion-ease-out-practical` | 克制细腻、日常高频——**Popup 浮层出现、悬停背景色淡入** |

### 4.4 Reduced Motion 瞬切降级 `[官方明文]`
ADS 明确规定：当用户系统开启降低动态效果（`prefers-reduced-motion: reduce`）时，**动效直接关闭并变为瞬时状态切换（`0ms`）**。[`../resources/tokens.css`](../resources/tokens.css) 末尾已内置全局媒体查询，自动将全部 `--ds-motion-duration-*` 归零，所有引用时长令牌的组件即可零成本合规。

# Microsoft Fluent 2 · 布局、形态材质与动效深度规范

> **依据标注说明**：`[官方明文]`（直接出自 `fluent2.microsoft.design/layout`、`shapes`、`elevation`、`materials`、`motion`）、`[示例归纳]`（Fluent UI React v9 官方令牌与实现映射）、`[Web 适配建议]`（CSS Grid / Flex / Backdrop Filter / Motion 的生产级落地指导）。

---

## 第一部分：布局与空间体系（Layout & Spacing）

### 1.1 亲密性原则与留白层级 `[官方明文]`
- **空间定义关系**：彼此靠近的元素会被感知为语义相关；间距越大，关联感越弱；使用相同间距模式排列的元素会被视为权重均等的同级组。正确使用留白即可切分逻辑区块，**无需处处画分割线**。
- **留白塑造焦点**：四周留白更多的元素更容易吸引视线并被视为更重要；过于密集拥挤的排布会让用户迷失方向、只见整体不见个体。

### 1.2 Global 4px Spacing Ramp 完整阶梯 `[官方明文]`
Fluent 2 采用跨平台 **4px 基准阶梯**（Web React 用 `PX`、iOS 用 `PT`、Android 用 `DP`），**所有间距均从元素的外接矩形（`bounding box`）起算**。其中 **`2 / 6 / 10` 三个非 4 倍数值专门用于抵消 Fluent 图标内置留白，确保图标视觉边缘精准落回 4px 网格**：

| Official Token | CSS 变量 (`--f2-*`) | 数值 | Fluent UI v9 语义别名 `[示例归纳]` | 典型用途 |
|---|---|---|---|---|
| `sizeNone` | `--f2-size-none` | `0px` | `spacing*None` | 贴边或拼接无缝处 |
| `size20` | `--f2-size-20` | **`2px`** | `spacing*XXS` | **图标内边距校准**、极紧凑微距 |
| `size40` | `--f2-size-40` | `4px` | `spacing*XS` | Label 与输入框间距、相邻标签微距 |
| `size60` | `--f2-size-60` | **`6px`** | `spacing*SNudge` | **图标与按钮文案校准间距** |
| `size80` | `--f2-size-80` | `8px` | `spacing*S` | 按钮组间距、紧凑列表项内距 |
| `size100` | `--f2-size-100` | **`10px`** | `spacing*MNudge` | **带图标的输入/菜单项校准内距** |
| `size120` | `--f2-size-120` | `12px` | `spacing*M` | 标准控件水平内边距、卡片内部区块距 |
| `size160` | `--f2-size-160` | `16px` | `spacing*L` | 标准卡片内边距、移动端页边距、列间 Gutter |
| `size200` | `--f2-size-200` | `20px` | `spacing*XL` | 中等区块间距、表单行组距 |
| `size240` | `--f2-size-240` | `24px` | `spacing*XXL` | 对话框内边距、大板块垂直分组距 |
| `size280` | `--f2-size-280` | `28px` | — | 宽屏宽松区块间距 |
| `size320` | `--f2-size-320` | `32px` | `spacing*XXXL` | 桌面页面外边距、页面顶/底主区呼吸空间 |
| `size360–560` | `--f2-size-360` .. `-560` | `36 / 40 / 48 / 52 / 56px` | — | 宽屏大型留白、章节分隔、专题页呼吸区 |

### 1.3 四层间距粒度（Applying Fluent Spacing）`[官方明文]`
1. **Component spacing（组件内距）**：使用较小阶梯（`2/4/6/8/12px`），在保持强归属感的同时确保子元素清晰可辨。
2. **Pattern spacing（模式间距）**：在复用的复合模式（如卡片组、列表项、工具栏）中保持一致间距，建立跨产品的熟悉视觉韵律。
3. **Layout spacing（页面布局间距）**：使用较大留白（`16/24/32/48px`）引导视觉流向高优先级区域，提示“下一步该看哪里”。
4. **Responsive spacing（响应式间距）**：随视口断点动态缩放组件/模式/布局间距（例如桌面外边距 `24px–32px`，小屏收紧为 `16px`）。

### 1.4 对齐法则与最小触控热区 `[官方明文]`
- **灵活韵律胜过机械同值**：间距是营造一致视觉节奏的工具，**绝不能机械套用相同数值而破坏对齐模式**。
- **对象居中、文字齐左（Object alignment）**：当列表或导航栏中混排尺寸不一的图片、图形或图标时，为对象开辟固定槽位并**居中对齐对象**，而所有**文本严格左对齐**。
- **最小触控热区**：所有移动端或混合触控交互目标，须借由间距与内边距保证最低可点面积——**iOS & Web：`44 × 44px`**，**Android：`48 × 48dp`**。
- **居中对齐克制**：Central alignment 仅用于将用户注意力汇聚到单个焦点区域（如空态提示或引导页），避免分散页面结构。

### 1.5 网格解剖、三种缩放模型与四种网格类型 `[官方明文]`
- **网格四要素**：
  - **Columns（列）**：Web 应用标准为 **12 列**，易于灵活拆分为 2 / 3 / 4 / 6 等分；
  - **Gutters（槽宽）**：列间负空间，必须为 `4px` 基准单位倍数，可随断点调整；
  - **Margins（页边距）**：网格外侧空间，可为固定值或百分比，随断点变化；
  - **Regions（区域）**：由列、行或模块组合而成的视觉内容块，**最重要的内容永远占据最大的 Region**。
- **三种网格行为模型** `[官方明文]`：**Fixed（固定列宽）**、**Stretch（流式拉伸）**、**Hybrid（混合：如侧栏固定宽度 + 主工作区流式拉伸，或宽屏限定最大内容宽）**。
- **四种官方 Grid Types** `[官方明文]`：
  1. **Baseline Grid（基线网格）**：密集水平行轨，统一跨列排布文本的垂直韵律；
  2. **Column Grid（12 列柱状网格）**：Web 应用默认主力，支持响应式多等分组合；
  3. **Manuscript Grid（单列文稿网格）**：大片连续正文 + 两侧舒展留白，控制最佳阅读行长；
  4. **Modular Grid（模块化网格）**：列与行交叉形成单元格矩阵，适合看板、图库与多维卡片墙。

### 1.6 六档官方断点与 Responsive vs Adaptive `[官方明文]`
| Size Class | Breakpoint Range | 官方判断条件 | 典型设备与布局策略 `[示例归纳]` |
|---|---|---|---|
| **small** | `320 – 479px` | `< 479px` | 竖屏手机：单列、外边距 `16px`、`Show/hide` 裁剪次要元数据 |
| **medium** | `480 – 639px` | `< 639px` | 大屏手机 / 窄分屏：单列或紧凑双列、工具栏溢出收纳 |
| **large** | `640 – 1023px` | `< 1023px` | 平板 / 窄窗口：恢复头像与摘要元数据、导航转为可收起抽屉 |
| **x-large** | `1024 – 1365px` | `> 1024px` | 笔记本 / 常规桌面：12 列网格展开、侧边导航常驻或列表-详情双栏 |
| **xx-large** | `1366 – 1919px` | `> 1366px` | 标准宽屏办公显示器：主副区 8+4 布局、完整命令栏与辅助面板 |
| **xxx-large** | `1920px+` | `> 1920px` | 超宽屏显示器：启用最大内容宽约束（Hybrid）与平衡留白，防止单行过长 |

- **Responsive vs Adaptive** `[官方明文]`：
  - **Responsive（响应式）**：单套流式布局通过 CSS Media Queries 随视口连续适配；
  - **Adaptive（自适应）**：按视口或设备能力加载差异化结构或渐进增强（Progressive enhancement）；
  - 复杂办公应用推荐 **Responsive + Adaptive 混合策略**。

### 1.7 五种官方 Responsive Techniques `[官方明文]` + `[Web 适配建议]`
| 技法名称 | 官方定义 `[官方明文]` | 典型场景与落地方式 `[Web 适配建议]` |
|---|---|---|
| **1. Reposition（重排位置）** | 随视口增大改变元素相对位置，如纵向堆叠转为横向并排 | 窄屏上下堆叠的表单组/指标区/右侧活动流，宽屏按自然从左至右阅读序并排 |
| **2. Resize（调整尺寸与边距）** | 缩放元素宽/高与外边距以在首屏呈现更多内容并赋予呼吸感 | 宽屏 Hero 横幅拉伸铺满，下方正文区维持独立较宽页边距形成视觉节奏差 |
| **3. Reflow（流式重排）** | 依视口尺寸与朝向重组内容流（如单列变双列/多列） | 卡片网格 `grid-template-columns: repeat(auto-fill, minmax(280px, 1fr))` 提升首屏可见量 |
| **4. Show/hide（显隐裁剪）** | 依视口主动隐藏或展示次要内容，而非死塞压缩 | **`< 640px` 隐藏列表/卡片中的 Persona 头像、日期、两行摘要**，仅保留缩略图/标题/主链接；宽屏完整还原 |
| **5. Re-architect（结构重构）** | 分叉或折叠整体页面架构（视口级渐进披露） | **宽屏列表 + 详情左右并排联动，窄屏拆分为列表页 → 点击钻取单层详情页** |

---

## 第二部分：形态、阴影与材质体系（Shapes, Elevation & Materials）

### 2.1 四种形态、圆角阶梯与去圆角禁区 `[官方明文]`
- **四种基础形态**：`Rectangle`（按钮、输入框、菜单、卡片、图片）、`Circle`（人物头像与人物标识）、`Pill`（滑块轨道、开关通道、筛选标签、列表选中态）、`Beak`（指向单个触发源的 Callout / Popover 气泡尖角）。
- **圆角阶梯（Corner Radius Tokens）**：
  - `None (0px)`：贴屏边缘的导航栏、标签栏；
  - `Small (2px)`：小徽章及尺寸 `< 32px` 的紧凑矩形元素；
  - `Medium (4px)`：**矩形控件全局默认值**（按钮、输入框、下拉菜单）；
  - `Large (8px)`：大按钮、标准卡片；
  - `X-Large (12px)`：Bottom Sheet、Popover、大型弹窗容器；
  - `Circle (50%)`：人物头像（Persona）。
- **何时严禁使用圆角（When to avoid rounded corners）** `[官方明文]`：
  1. **消除拼接尴尬缝隙**：同一容器内紧邻的复合控件（如 SplitButton 接合处、分段控件内侧）必须去圆角；
  2. **紧贴屏幕边缘**：顶边栏、贴底栏、贴屏幕侧边的导航轨无需在贴边侧加圆角。

### 2.2 描边体系（Stroke）`[官方明文]`
- **四档粗细**：`Thin (1px)`、`Thick (2px)`、`Thicker (Web 3px / Mobile 4px)`、`Thickest (Web 4px / Mobile 6px)`。
- **随尺寸等比缩放**：例如头像活动状态环小号用 `2px`、大号用 `4px`，维持一致视觉重量。
- **虚线与线端**：虚线（dash array）按线宽 `n` 等比缩放；**所有描边线端统一采用圆角线帽（rounded caps），避免生硬方头（square caps）**。

### 2.3 Elevation 双层阴影方程与 Windows 描边差异 `[官方明文]`
- **物理隐喻**：通过一致的假想光源方向，将**锐利定向主影（Key Shadow，勾勒边缘）**与**柔和漫射环境影（Ambient Shadow，表达高度距离）**叠加；越贴近背景阴影越锐利紧致，越远离背景阴影越柔和宽大。
- **平台差异（Platform distinction）** `[官方明文]`：**Windows 原生使用 `1px` 描边（Stroke）替代 Key Shadow 来界定对象边缘**；在偏向桌面办公风格的 Web 页面中，也可为静态卡片搭配 `1px --f2-color-neutral-stroke-2` + 轻量 `$shadow4`。
- **官方低/高两段 Elevation Ramp 与数学方程** `[官方明文]`：
  - **Low Elevation Ramp（`$shadow2` / `$shadow4` / `$shadow8` / `$shadow16`，`n = blur`）**：
    - Light：`Shadow 1`（`Blur = 1*n`, `X = 0`, `Y = 0.5*n`, `Opacity = 14%`）+ `Shadow 2`（柔和环境层，Web v9 实现中常收敛为 `0 0 2px rgba(0,0,0,0.12)` + `0 (0.5n)px (n)px rgba(0,0,0,0.14)` `[示例归纳]`）；
    - Dark：`Shadow 1` Opacity 提升至 **`28%`**（`0.28`），环境层 `24%`（`0.24`）以在深色底显影。
  - **High Elevation Ramp（`$shadow28` / `$shadow64`）**：
    - Light：`Shadow 1`（`Blur = 1*n`, `X = 0`, `Y = 0.5*n`, `Opacity = 24%`）+ `Shadow 2`（`Blur = 8`, `X = 0`, `Y = 0`, `Opacity = 20%`）；Web v9 令牌为 `0 0 8px rgba(0,0,0,0.12), 0 14px 28px rgba(0,0,0,0.14)` 与 `0 0 8px rgba(0,0,0,0.12), 0 32px 64px rgba(0,0,0,0.14)` `[示例归纳]`；
    - Dark：`Shadow 1` `Opacity = 28%`，`Shadow 2`（`Blur = 2` / `8`, `Opacity = 20%`–`24%`）。

| Token | 典型场景（Light / Dark） `[官方明文]` |
|---|---|
| `$shadow2` | 无边静态卡片、按下态 FAB、Ribbon、图标、Hero 按钮 |
| `$shadow4` | **标准无边卡片、网格项、列表项** |
| `$shadow8` | FAB、抬升卡片、抬升应用栏、**Command Bar、下拉菜单、Tooltip** |
| `$shadow16` | **Callout、Hover 卡片**、重度强调无边卡片 |
| `$shadow28` | **Bottom Sheet、侧边导航抽屉、抬升标签栏** |
| `$shadow64` | **模态对话框（Pop-up Dialogs）、全高侧滑面板** |

### 2.4 彩色表面阴影亮度校正公式 `[官方明文]`
**绝对禁令**：严禁把默认中性阴影直接套在彩色（如品牌蓝）表面上，否则在有色背景下显得脏暗或深度失真。必须改用 Brand Shadow 令牌，其透明度由表面颜色亮度（Luminosity）公式推算：
```text
Luminosity       = 0.2126 * R + 0.7152 * G + 0.0722 * B
Shadow 1 opacity = Round( 42 - 0.116 * Luminosity )   (%)
Shadow 2 opacity = Round( 34 - 0.09  * Luminosity )   (%)
```
（其中 `R, G, B` 为 `0–255` 通道值；对应 Web CSS 令牌 `--f2-shadow-*-brand`。）

### 2.5 四种官方材质（Materials）`[官方明文]` + `[Web 适配建议]`
| 材质 | 分类 | 主题感知 | 官方定义与适用场景 `[官方明文]` | Web CSS 落地建议 `[Web 适配建议]` |
|---|---|---|---|---|
| **Solid** | 实色 | 支持明暗 | 主工作区、卡片、表单与高对比内容的主力表面 | 直接使用 `--f2-color-neutral-bg-1/2/3` |
| **Acrylic** | 遮蔽磨砂 | 支持明暗 | 模拟磨砂玻璃的半透明材质，**仅用于瞬态轻关闭浮层**（Popover、Flyout、右键菜单） | `background: var(--f2-material-acrylic-bg); backdrop-filter: blur(24px) saturate(180%);`（不可大面积铺在长滚动表格上以免拖慢帧率） |
| **Mica** | 遮蔽透色 | 支持明暗 | 不透明材质，活动窗口微透桌面壁纸色调；**窗口失焦时自动回落为中性灰**以提示焦点 | Web 应用外壳可用极低饱和的冷暖中性底色 `--f2-material-mica-bg` 模拟通透窗口底托 |
| **Smoke** | 透明遮罩 | **不感知明暗** | 恒定半透明黑遮罩，用于压暗模态对话框下方的界面并阻断下层交互 | `background: var(--f2-material-smoke-bg)`（明暗模式均保持 `rgba(0,0,0,0.40)`） |

---

## 第三部分：动效与编排体系（Motion & Choreography）

### 3.1 四大动效原则 `[官方明文]`
1. **Functional（功能导向）**：每个动画都有明确目的——指示下一步、告知 UI 变化、或庆祝任务完成，拒绝无意义炫技。
2. **Natural（自然物理）**：遵循惯性、重力、重量与速度规律，让运动可预测、有质感。
3. **Consistent（体验一致）**：强化全生态 “Unmistakably Microsoft” 的熟悉节奏。
4. **Appealing（克制愉悦）**：在关键交互节点提供令人安心的细节温度。

### 3.2 Duration 与 Easing 完整映射 `[官方明文]` + `[示例归纳]`
元素体积越大、移动距离越远，分配的时长越长；整体追求干脆利落，不让用户等待 `[官方明文]`：

| Duration Token (`--f2-*`) | 时长 | 适用场景 `[示例归纳]` |
|---|---|---|
| `durationUltraFast` | `50ms` | 瞬时微反馈、图标微切换 |
| `durationFaster` | `100ms` | 按钮悬停/按下、复选框勾选、极小元素退场 |
| `durationFast` | `150ms` | 轻量状态切换、**Top-level 页面快速淡入淡出**、小型 Tooltip |
| `durationNormal` | `200ms` | **全局默认标准过渡**（下拉菜单、Input 焦点条、Popover） |
| `durationGentle` | `250ms` | 卡片抬升、温和的局部折叠展开 |
| `durationSlow` | `300ms` | 对话框、侧边抽屉滑入、较大容器变化 |
| `durationSlower` | `400ms` | 复杂布局容器变形（Container transform） |
| `durationUltraSlow` | `500ms` | 罕见的大面积面板或沉浸式转场 |

| Easing 分类 `[官方明文]` | 官方曲线令牌 (`--f2-*`) `[示例归纳]` | `cubic-bezier` 数值 | 典型用途 |
|---|---|---|---|
| **Linear** | `--f2-curve-linear` | `(0, 0, 1, 1)` | **仅限匀速旋转加载器（Spinner）**，普通位移动画禁用 |
| **Ease-out（减速入场）** | `--f2-curve-decelerate-max` / `mid` / `min` | `(0.1, 0.9, 0.2, 1)` / `(0, 0, 0, 1)` / `(0.33, 0, 0.1, 1)` | **元素进入视口**：快起慢刹，干脆抵达静止态 |
| **Ease-in（加速退场）** | `--f2-curve-accelerate-max` / `mid` / `min` | `(0.9, 0.1, 1, 0.2)` / `(1, 0, 1, 1)` / `(0.8, 0, 0.78, 1)` | **元素离开视口**：迅速撤出，不拖泥带水 |
| **Ease-in-out（平滑变形）** | `--f2-curve-easy-ease` / `easy-ease-max` | `(0.33, 0, 0.67, 1)` / `(0.8, 0, 0.2, 1)` | 留在屏幕内的元素缩放、位移、颜色/阴影状态转换 |

### 3.3 四类核心过渡模式 `[官方明文]`
1. **Enter and Exit（进出过渡）**：用于菜单、弹窗、Toast 等从屏外或原位浮现/消失的控件（入场配 `Decelerate`，退场配 `Accelerate`）。
2. **Elevation（深度过渡）**：通过阴影与轻微层级变化传达悬停、拖拽或窗口激活关系。
3. **Top level（顶级页面切换）**：顶级导航切换占满大面积屏幕，**严禁全屏左右横滑**（易造成误导层级与空间晕眩），统一采用**快速淡入淡出（Quick Fade，`150ms`）**。
4. **Container transform（容器变形）**：响应式断点变化或卡片展开时的尺寸缩放与位置重排（Resize / Reposition），采用 `EasyEase` 保持空间连续性。

### 3.4 编排（Choreography）与无障碍铁律 `[官方明文]`
- **Staggering（渐短错峰）**：中等数量列表入场推荐使用错峰延迟柔化视觉冲击并引导视线；建议**起始延迟略大、后续递减缩短**（如 `30ms → 20ms → 15ms`），并协调父容器动画时序；**超大列表严禁逐项错峰**，否则总时长过长，应改为同步整体入场。
- **Hierarchy（动效权重分层）**：关键元素赋予更明显的动作与稍长时长以聚焦目光；次要附属元素保持同步齐动，避免四处乱飞造成注意力模糊。
- **无障碍底线（Accessible Motion）**：
  1. 必须支持 `prefers-reduced-motion: reduce`（`tokens.css` 已将所有 `--f2-duration-*` 收敛至 `0.01ms`）；
  2. 禁止高频闪烁或可能诱发光敏性癫痫的剧烈跳变；
  3. 动效严格限定在当前焦点元素内，勿在非焦点周边区域乱播动画；
  4. 所有通过动效传达的动态状态更新，必须同步提供 **ARIA live regions** 给屏幕阅读器。

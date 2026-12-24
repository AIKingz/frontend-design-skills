# 布局骨架、材质工艺与动效反馈深度手册（Layout, Materials & Motion）

> 本分册深入展开 Apple HIG 的**响应式布局骨架**、**Liquid Glass 与 Standard Materials 材质工艺**、**连续/同心圆角几何**以及**物理弹性动效规范**，配套 CSS 变量见 [`../resources/tokens.css`](../resources/tokens.css)。
> **依据标注**：`[官方明文]`、`[示例归纳]`、`[Web 适配建议]`、`[官方未覆盖]`。

---

## 一、完整布局骨架（Layout）

> `[官方未覆盖]` Apple HIG · Layout **不规定**全局固定的 4px/8px 像素间距表或 12/24 列 Web 栅格系统，而是以 **Visual Hierarchy、Size Classes、Layout Guides 与 Safe Areas** 驱动自适应布局。

### 1.1 视觉层次与分组法则 `[官方明文]`
来源：HIG · Layout · Visual hierarchy

1. **按阅读顺序排布重要性**：用户按从上到下、从起始侧（Leading）到结束侧（Trailing）扫视界面；最重要内容置顶且靠 Leading 边。Web 端应使用 CSS 逻辑属性（`margin-inline-start`、`padding-inline`、`inset-inline-end`），确保从右到左（RTL）语言自动镜像翻转。`[官方明文]` + `[Web 适配建议]`
2. **对齐表同类，缩进表从属**：对齐让用户滚动时轻松追踪视觉线并感知元素同级；缩进直观传达“下级从属”关系（例如设置项中的子复选框或侧栏二级目录）。`[官方明文]`
3. **分组由轻到重**：表达相关性优先用**负空间（Negative Space）**，其次用**细分割线（Separator）**，最后才用**容器形态（GroupBox / 分组背景）**；避免满屏套框。`[官方明文]`
4. **渐进披露（Progressive Disclosure）**：首屏不过度堆砌选项，善用展开三角（Disclosure Controls）、菜单、嵌套二级视图来收拢低频细节；在视频、音乐、书籍等媒体类应用中，优先使用**可横向滚动的分区（Scrollable Sections）**展示更多内容。`[官方明文]`
5. **控制层与内容层清晰分离**：前景控件浮于 `Liquid Glass` 层，背景内容**全出血延伸**至 Sidebar、Toolbar 与 Tab Bar 下方；不要在控件底下铺实心或半透明色块条，改用 **Scroll Edge Effect** 柔化滚动边缘以维持可读性。`[官方明文]`
6. **背景延伸效果（Background Extension Effect）**：当全出血头图/照片被左侧 Sidebar 或右侧 Inspector 遮挡关键主体时，通过边缘镜像翻转并模糊（`backgroundExtensionEffect()` / `UIBackgroundExtensionView`）将图像自然延展至侧栏下方；跨宽高比缩放背景图时**严禁拉伸变形或留黑边/白边（letterbox/pillarbox）**，Web 端使用 `object-fit: cover` 并确保素材留出出血冗余。`[官方明文]` + `[Web 适配建议]`

### 1.2 Size Classes 四象限适应矩阵 `[官方明文]` + `[Web 适配建议]`
来源：HIG · Layout · Size classes

HIG 强调**永远依据可用空间（Size Classes）而非设备型号（Idiom）或横竖屏方向做布局决策**，以无缝适应 iPad 自由调窗、分屏多任务与桌面任意窗口尺寸：

| Horizontal（水平） | Vertical（垂直） | 空间形态 | 典型布局响应 `[官方明文]` + `[Web 适配建议]` |
|---|---|---|---|
| **Compact**（窄） | **Regular**（高） | 窄高窗（竖屏手机 / Web `< 768px`） | 单栏推入导航；底部悬浮 `Tab Bar`；Popover 转为全屏/半高 `Sheet`；顶部 Large Title 随滚动收缩 |
| **Compact**（窄） | **Compact**（矮） | 窄矮窗（小窗 / 竖屏分屏极窄态） | 压缩顶部导航高度；Tab Bar 图标与文字改为**左右并排**；表单项紧凑排布且保证纵向可滚 |
| **Regular**（宽） | **Compact**（矮） | 宽矮窗（横屏大屏手机 / 扁宽桌面窗） | 避免纵向多层固定顶/底栏吃光内容区；减少固定高度头图占比，优先横向排布内容卡片 |
| **Regular**（宽） | **Regular**（高） | 宽敞窗（iPad 全屏 / 桌面 `≥ 1024px`） | 展开两栏或三栏 `Split View`；`sidebarAdaptable` 自动呈现顶部 Tab Bar 或左侧 `Sidebar`；释放溢出菜单中的高频操作到 Toolbar |

- **功能不缩水原则** `[官方明文]`：窗口从 Regular 缩至 Compact 时，**绝不能删减核心功能**，只能调整同屏可见密度（如 Sidebar 收纳为 Tab Bar、直出工具移入 More 菜单），并保持平台辨识度一致。

### 1.3 Safe Areas 与 Layout Guides `[官方明文]` + `[Web 适配建议]`
来源：HIG · Layout · Guides and safe areas

- **Safe Area（安全区）**：避开刘海、Dynamic Island、Home Indicator、系统状态栏以及应用自身的 Toolbar / Tab Bar。所有可交互控件与关键文本必须落在安全区内，而纯背景画布与全出血媒体应突破安全区铺满全屏。Web 端需在 `viewport` 开启 `viewport-fit=cover`，并用 `--apple-safe-*`（`env(safe-area-inset-*)`）为底部 Tab Bar 与顶部导航预留净空。`[官方明文]` + `[Web 适配建议]`
- **Readable Content Guide（可读内容参考线）**：在宽屏或大窗口中限制正文行宽，防止视线跨越整屏折行疲劳；Web 端建议设为 `max-width: var(--apple-readable-max)`（约 `62–72ch`，即 `640px–720px`），表格与多媒体画布可按需放宽。`[官方明文]` + `[Web 适配建议]`

### 1.4 Split Views 两栏 / 三栏与分隔线规范 `[官方明文]` + `[Web 适配建议]`
来源：HIG · Split views & Sidebars

- **何时选两栏 vs 三栏**：
  - 信息层级 `≤ 2` 级：两栏（`Sidebar` + `Detail`）。侧栏本身严禁超过 2 级层级。
  - 信息层级 `> 2` 级（如邮件箱 → 邮件列表 → 邮件正文，或文件夹 → 笔记列表 → 编辑器）：三栏（`Sidebar` + `Content List` + `Detail`），罕见复杂创作工具可外加右侧 `Inspector` 面板。`[官方明文]`
- **前导栏持久高亮**：在每一级指向详情视图的前导栏中，**必须持续高亮当前选中项**，让用户随时清楚当前所处的上下文路径。`[官方明文]`
- **1pt 细分隔线（Thin Divider）**：macOS 优先使用 `1pt`（Web `1px` `--apple-separator`）细分隔线最大化内容空间；仅在两侧均为强线条表格导致细线难以辨认时才考虑加粗。`[官方明文]`
- **最小/最大栏宽护栏**：支持拖拽调宽时必须设置合理最小/最大栏宽，防止某栏被拉没导致分隔线“消失”不可找回；允许用户隐藏辅助栏（如隐藏 Sidebar 专注编辑）并提供多路径恢复（工具栏按钮、菜单命令、快捷键），但**不要默认隐藏 Sidebar** 以保可发现性。`[官方明文]`
- **支持跨栏拖放（Drag & Drop）**：多栏天然暴露多层目录，鼓励允许用户将列表项直接拖入侧栏文件夹归档。`[官方明文]`

### 1.5 macOS 底边净空与跨平台边界声明 `[官方明文]`
- **macOS 桌面底边净空**：用户常将窗口向下拖动至超出屏幕底沿，因此桌面布局**严禁将关键按钮或核心状态信息放在窗口底端或侧栏底端**，应统一上收至顶部工具栏或起始侧（Leading Edge）；同时避开顶部摄像头刘海区域。`[官方明文]`
- **其他平台特殊规格（仅作 HIG 体系边界认知，Web 端不照搬）**：
  - `tvOS`：防过扫描安全区为上下 `60pt`、左右 `80pt`；Tab Bar 固定高 `68pt` 距顶 `46pt`；聚焦缩放需留足间距。
  - `visionOS`：窗口大尺寸下内容宜水平居中；控件中心距至少 `60pt` 防眼动悬停遮挡；辅助内容开相邻窗口而非塞进 Ornament。
  - `watchOS`：同行最多放 3 个图标按钮或 2 个短文案按钮，主操作优先通栏按钮。

---

## 二、材质体系与圆角几何（Materials & Shape）

### 2.1 Liquid Glass（控制层专用材质） `[官方明文]` + `[Web 适配建议]`
来源：HIG · Materials · Liquid Glass

- **绝对边界——禁用于内容层**：Liquid Glass 仅属于浮于内容之上的功能控制层（`Toolbar`、`Sidebar`、`Tab Bar`、弹窗/浮层），**严禁把 Liquid Glass 贴到正文卡片或数据容器上**，否则会造成视觉层次混乱。唯一例外是内容层内的**瞬态交互控件**（如 `Slider` 滑块、`Toggle` 开关）在被用户按压/拖动激活的瞬间短暂呈现 Liquid Glass 质感以强化触感反馈。`[官方明文]`
- **双变体决策矩阵**：

| 变体 | 视觉特性 | 适用场景 | 对比度保障规则 `[官方明文]` | Web CSS 令牌 |
|---|---|---|---|---|
| **Regular（默认）** | 较强模糊 + 自动亮度调节 | 含大量文字的 Sidebar、Alert、Popover、常规 Toolbar | 面积越大（如 Sidebar）系统自动越不透明，配合 Scroll Edge Effect 保可读性 | `--apple-glass-regular-bg` + `--apple-glass-regular-blur` |
| **Clear（高透）** | 高透明、低遮挡 | **仅**用于摄影、视频等富媒体背景之上的悬浮控制条 | 若底层富媒体偏亮，**叠加 `35%` 暗色压暗层（dimming layer）**；若底层已足够暗或由 `AVKit` 自带暗层则免叠 | `--apple-glass-clear-bg` + `--apple-glass-clear-dimming` |

- **克制自定义与无障碍退化**：标准系统控件自动获得 Liquid Glass，自定义控件应极度克制使用；当用户开启系统 `Reduce Transparency`（降低透明度）或 `Increase Contrast`（增强对比度）时，必须退化为高不透明度实底 + 清晰描边（已在 [`tokens.css`](../resources/tokens.css) 的 `@media (prefers-reduced-transparency: reduce)` 中内置）。`[官方明文]`

### 2.2 Standard Materials 与 Vibrancy（内容层专用） `[官方明文]`
来源：HIG · Materials · Standard materials

用于在**内容层内部**建立柔和层次，不可替代 Liquid Glass：
- **四档厚度阶梯**（从透到实）：`ultraThin` → `thin` → `regular`（默认）→ `thick`。厚度越高越不透明，对细小文字和精细图标的对比度保护越强；越薄越能让用户隐约感知底层上下文。
- **Vibrancy（活力透色）强绑定**：放置在任意 Standard Material 上的前景文字、填充与分割线，必须搭配系统 `vibrant` 色系（4 级 Label、3 级 Fill、1 级 Separator）；**严禁在 `thin` 和 `ultraThin` 上使用 `quaternaryLabel`**。
- **macOS 混合模式**：区分 `behindWindow`（透出桌面/背后窗口，常用于侧栏）与 `withinWindow`（透出当前窗口内部滚动内容，常用于内嵌标题/工具区）。
- **投影克制纪律** `[示例归纳]` + `[Web 适配建议]`：内容层静态卡片靠背景色阶与 `0.5px–1px` `--apple-separator` 区分，**零浓重阴影**；仅浮层与悬浮工具栏采用轻柔扩散阴影（`--apple-shadow-float` / `--apple-shadow-modal`）。

### 2.3 连续曲率圆角（Squircle）与同心圆角公式 `[官方明文]` + `[示例归纳]` + `[Web 适配建议]`

- **连续圆角（Continuous Corner）**：原生 Apple 界面使用 G2 连续曲率超椭圆（Squircle），直线到圆弧无曲率突变。现代浏览器可渐进增强 `corner-shape: squircle;`，并在常规浏览器平滑回退为标准 `border-radius`（稍饱满 10%–15% 观感更接近连续圆角）。`[示例归纳]` + `[Web 适配建议]`
- **同心圆角法则（Concentric Radii）** `[官方明文]`（HIG · Toolbars 明确要求工具栏内控件圆角须与外栏同心）+ `[示例归纳]`：
  $$\text{R}_{\text{inner}} = \max(\text{R}_{\text{outer}} - \text{Padding}, \text{R}_{\text{min}})$$
  其中 `R_min` 通常取 `4px–6px`（防止极端情况下退化为直角）。

| 嵌套组合示例 | 外层圆角 `R_outer` | 内边距 `Padding` | 内层控件圆角 `R_inner` | 对应令牌 |
|---|---|---|---|---|
| 悬浮 Toolbar 胶囊 + 内部选中胶囊 | `9999px` (高度 40px → 半径 20px) | `4px` | `9999px` (高度 32px → 半径 16px) | `--apple-radius-pill` |
| Sheet / Modal 弹窗 + 底部主按钮 | `22px` | `12px` | `10px`（或胶囊 `9999px`） | `--apple-radius-xl` |
| Popover / 卡片容器 + 内部菜单选中行 | `16px` | `6px` | `10px` | `--apple-radius-inner-of-lg` |
| GroupBox 容器 + 内部输入框/按钮 | `12px` | `6px` | `6px` | `--apple-radius-inner-of-md` |

#### 布局与材质 Web CSS 实用配方 `[Web 适配建议]`
```css
/* 三栏 Split View 骨架（宽屏自动展开，窄屏切单栏） */
.apple-split-view {
  display: grid;
  grid-template-columns: var(--apple-sidebar-width) var(--apple-list-pane-width) minmax(0, 1fr);
  min-height: 100dvh;
  background: var(--apple-bg-primary);
}
.apple-split-pane {
  min-width: 0;
  border-inline-end: var(--apple-split-divider-width) solid var(--apple-separator);
}
.apple-split-pane:last-child { border-inline-end: none; }

/* Clear Liquid Glass + 亮媒体 35% 压暗层保护 */
.apple-media-header {
  position: relative;
  overflow: hidden;
}
.apple-media-header--bright::after {
  content: "";
  position: absolute;
  inset: 0;
  background: var(--apple-glass-clear-dimming);
  pointer-events: none;
}
.apple-glass-clear-bar {
  background: var(--apple-glass-clear-bg);
  backdrop-filter: var(--apple-glass-clear-blur);
  -webkit-backdrop-filter: var(--apple-glass-clear-blur);
  border: 0.5px solid var(--apple-glass-clear-border);
  border-radius: var(--apple-radius-pill);
}

/* 可读内容区限宽（近似 readableContentGuide） */
.apple-readable-container {
  width: min(100% - 32px, var(--apple-readable-max));
  margin-inline: auto;
}
```

---

## 三、动效与交互反馈规范（Motion）

来源：HIG · Motion（2025 年 9 月 Liquid Glass 更新版）

### 3.1 五大官方核心原则 `[官方明文]`
1. **有目的、不抢戏**：绝不为动而动；过度或装饰性动画会分散注意力甚至诱发晕动症。
2. **物理方向与手势一致**：动作必须顺应用户手势与心智预期——从顶部下拉呼出的视图，关闭时必须向上收回，绝不能莫名向侧面飞出；当大面积对象跨区移动并无空间引导意义时，改用**淡出→移位→淡入**代替长距离横扫。
3. **简短精准、避开高频干扰**：反馈动效要短促利落（如照片点开平滑展开，不让用户傻等）；**对于高频常规 UI 点击（列表切换、表单勾选、常规按钮），尽量不加多余自定义动画**，依赖系统原生微态反馈即可。
4. **随时可打断、可取消**：**绝不阻塞用户输入**，用户随时可中途反向拖回、取消或触发下一个操作，尤其在重复触发的场景中不能强迫等前一段动画播完。
5. **输入方式自适应与可选冗余**：`Liquid Glass` 对直接触控（手指）响应更具弹性和触感张力，对触控板/指针交互则更收敛沉稳；动效永远是可选增强，关键状态必须辅以文字/图形（原生辅以触觉 Haptics 与音效）同步传达。

### 3.2 Web CSS 动效落地映射表 `[Web 适配建议]`

| 交互类型 | 推荐时长 | CSS 缓动曲线 / 令牌 | 行为要点 |
|---|---|---|---|
| **悬停 / 焦点 / 轻淡入** | `120ms` | `--apple-ease-standard` (`cubic-bezier(0.25, 0.1, 0.25, 1)`) | 仅变透明度、背景或微描边，禁止位移动跳 |
| **按钮按压 / Toggle / 分段滑块** | `160–180ms` | `--apple-ease-standard` | 按下轻缩 `scale(0.97)`，松手回弹，不延迟点击触发 |
| **Popover / Menu / Sidebar 展开** | `240–280ms` | `--apple-ease-spring` (`cubic-bezier(0.32, 0.72, 0, 1)`) | 从锚点方向生长（`transform-origin` 指向触发按钮），收起略快（`200ms`） |
| **Sheet / 单栏推入 / 全屏展开** | `340–380ms` | `--apple-ease-spring` (`cubic-bezier(0.32, 0.72, 0, 1)`) | 近似 iOS 无过冲阻尼弹簧，手势拖动时实时跟手、松手接管惯性 |
| **瞬态微反馈（徽章 / 玻璃激活）** | `320–380ms` | `--apple-ease-bounce` (`cubic-bezier(0.34, 1.56, 0.64, 1)`) | 极克制使用，禁止用于页面大块容器或高频操作 |

### 3.3 无障碍 Reduce Motion 强制降级 `[官方明文]` + `[Web 适配建议]`
- 在 `@media (prefers-reduced-motion: reduce)` 下，取消所有位移、缩放与弹性过冲动画，将转场降级为瞬间切换或 `120ms` 极短 `opacity` 淡入淡出（[`tokens.css`](../resources/tokens.css) 已默认接管所有动效变量）。
- 避免任何持续往复振荡（HIG 特别指出人眼对 `0.2 Hz` 左右的持续摆动极易不适），以及在视口外围边缘频繁闪烁移动元素。`[官方明文]`

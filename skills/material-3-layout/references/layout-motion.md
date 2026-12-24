# Material Design 3 自适应布局与动效交互深度手册

> **依据标注**：`[官方明文]`（核验自 `m3.material.io/foundations/layout/*`、`m3.material.io/styles/motion/*` 与 Android M3 Adaptive 官方文档）、`[示例归纳]`（从 M3 Canonical Layouts 与官方多端参考归纳）、`[Web 适配建议]`（CSS Grid/Flex、净宽计算与 Web 动效降级实践）。
> **配套令牌文件**：间距、断点、Easing、Duration 与 Spring 参数均见 [tokens.css](../resources/tokens.css)（全 `--md-*` 命名空间）。

---

## 第一部分：自适应布局体系（Adaptive Layout）

### 1. 7 大布局要素（Parts of Layout）`[官方明文]`

M3 将任何自适应界面的空间骨架拆解为 **7 个官方基础构件**，辅以 **Spacer** 维持窗格间距：

| 布局要素 | 官方定义与职责 | 典型尺寸 / 行为 |
|---|---|---|
| **1. Pane（窗格）** | 承载一组内聚内容的独立逻辑容器（如列表窗格、详情窗格、辅助窗格） | 单窗格 / 双窗格 / 三窗格；圆角常用 `16dp`（`--md-shape-large`）置于底画布上 |
| **2. Column（列）** | 窗格内部的垂直内容对齐网格，用于承载卡片流或表单字段 | Compact 4 列、Medium/Expanded 8–12 列；卡片流按可读宽度增减列 |
| **3. Margin（外边距）** | 窗口左右边缘与内容区之间的留白，防止内容贴边 | Compact `16dp`；Medium 及以上 `24dp` |
| **4. Bar（栏）** | 停靠在窗口顶部或底部的结构容器（Top App Bar、Navigation Bar、Bottom App Bar） | Top App Bar `64/112/152dp`；Navigation Bar `80dp` |
| **5. Rail（侧轨）** | 停靠在窗格边缘的窄条结构（Navigation Rail、悬浮工具轨） | 折叠宽 `80dp`，展开态 `220–360dp`；顶部可内嵌 FAB |
| **6. Drag Handle（拖拽手柄）** | 置于两个可调宽窗格之间的 `Spacer` 中，供用户拖拽/点击调整窗格比例 | 视觉竖胶囊 `4dp × 48dp`（触控热区 `24dp × 48dp`），居中置于 `24dp Spacer` 内 |
| **7. Fold（折叠区）** | 折叠屏或双屏设备的物理折痕/铰链区 | 避让关键按钮与弹窗；常作为左右双窗格的自然分界 |

> **Spacer（窗格间隔）** `[官方明文]`：窗格与窗格之间固定留出 **`24dp`** 空白间隔（`--md-pane-spacer`），**禁止用一条 1px 黑线把两栏硬贴在一起**。

---

### 2. 5 档 Window Size Classes / Breakpoints `[官方明文]`

M3 按**应用窗口实际可用宽度**（而非设备型号）划分 5 档断点，Web 按 `1dp = 1px` 作为初始参照：

| 窗口分级 | 宽度范围 | 典型形态 | 外边距 | 窗格数 | 推荐导航形态 |
|---|---|---|---|---|---|
| **Compact** | `< 600dp` | 竖屏手机、窄分屏窗口 | `16dp` | `1` 窗格 | 底部 `Navigation Bar`（`80dp`） |
| **Medium** | `600 – 839dp` | 竖屏平板、展开折叠屏、横屏大手机 | `24dp` | `1` 或 `2` 窗格 | 左侧 `Navigation Rail`（`80dp`） |
| **Expanded** | `840 – 1199dp` | 横屏平板、常见笔记本窗口 | `24dp` | `2` 窗格（并排） | 左侧 `Navigation Rail`（`80dp`） |
| **Large** | `1200 – 1599dp` | 桌面显示器、大笔记本 | `24dp` | `2` 或 `3` 窗格 | 展开 `Navigation Rail` 或常驻 `Navigation Drawer`（`360dp`） |
| **Extra-large** | `≥ 1600dp` | 超宽屏与外接大显示器 | `24dp` | `2` 或 `3` 窗格（限制主读区最大行宽） | 展开 `Navigation Rail` 或常驻 `Navigation Drawer` |

- **高度分级补充** `[官方明文]`：Compact 高 `< 480dp`、Medium 高 `480–899dp`、Expanded 高 `≥ 900dp`。当窗口极矮（`< 480dp`）时，优先折叠 Large Top App Bar 并把底部栏让位于侧轨，保证主内容垂直可读区。
- **Web 净内容宽度扣除法则** `[Web 适配建议]`：判断能否展示双窗格时，**必须先扣除左侧导航宽与左右外边距再比较**。例如浏览器宽 `900px`、左侧 Rail 占 `80px`、两侧外边距占 `48px`，剩余净宽仅 `772px`；若列表最小 `360px` + Spacer `24px` + 详情最小 `420px` = `804px`，此时应保持单窗格而不是强行挤出两个畸形窄栏。

---

### 3. 三大 Canonical Layouts 逐断点变形矩阵 `[官方明文]` + `[示例归纳]`

选择哪一种范式取决于**内容之间的任务关系**，而非表面是否有列表：

| Canonical Layout | 核心内容关系 | Compact (`<600`) | Medium (`600–839`) | Expanded (`840–1199`) | Large / Extra-large (`≥1200`) |
|---|---|---|---|---|---|
| **List-detail**（列表-详情） | 列表项决定详情内容，详情可独立阅读（邮件、工单、聊天、设置项） | 单窗格钻取（列表 → 点击进详情；返回恢复列表位置与筛选） | 单窗格或紧凑 2 窗格（取决于列表最小可读宽） | 固定并排 2 窗格（50/50 或固定 `360dp` 列表 + 弹性详情，中隔 `24dp`） | 固定 **`412dp`** 列表 + `24dp` Spacer（含 Drag Handle）+ 弹性详情；超宽屏可加第 3 辅助栏或限制正文行宽 |
| **Supporting pane**（主区-辅助窗格） | 辅助区紧贴主任务，脱离主区无法独立完成任务（文档+评论、画布+属性、视频+字幕） | 主区全宽；辅助区折叠为 **`28dp` 顶角 `Bottom Sheet`**（通过顶栏按钮唤起）或排在主区下方 | 主区与辅助区 50/50 并排，或折叠为可唤起 `Side Sheet` | 主区约 **70%** + `24dp` Spacer + 辅助区约 **30%**（或固定 `360dp` 辅助栏） | 主区弹性占主体 + 固定 **`360–412dp`** 辅助窗格（支持收起释放空间，关闭后焦点回到触发按钮） |
| **Feed**（发现信息流） | 条目彼此同级，目标是快速浏览与筛选发现（动态、图库、推荐商品、知识库） | 单列全宽卡片流，顶部水平可滚 Filter Chip 栏 | `2` 列自适应卡片网格（可含跨 2 列重点 Hero 卡） | `2–3` 列自适应网格（单卡可读宽控制在 `280–360px`） | `3–4+` 列自适应网格，超宽屏设最大容器宽（如 `1440px`）居中防止单卡过度拉宽 |

**跨断点状态连续性红线** `[示例归纳]` + `[Web 适配建议]`：
1. 窗口从双栏收窄到单栏时，若用户已选中某项，**直接停留在详情视图**，点击返回键后回到列表并恢复原先的筛选条件、滚动位置与选中行高亮。
2. 窗口从单栏（未选中态）拉宽到双栏时，右侧详情窗格显示清晰的“请选择左侧条目”占位空状态，绝不留白板。
3. 用户拖拽调整窗格宽度或旋转/缩放窗口时，**不破坏表单草稿、不新增多余浏览器历史记录**。

---

### 4. 360dp / 412dp 人体工学吸附宽与 Drag Handle 持久化调宽 `[官方明文]` + `[Web 适配建议]`

- **为什么是 `360dp` 与 `412dp`？** `[官方明文]`：`360dp` 是经典窄屏单手舒适可读基宽，`412dp` 是现代大屏手机的黄金默认内容宽。在 `List-detail` 或 `Supporting pane` 桌面布局中，把固定窗格默认设为 `360dp`（Expanded）或 `412dp`（Large+），能让同一套列表组件在手机与桌面拥有近乎一致的排版密度。
- **拖拽吸附与持久化规范** `[官方明文]` + `[Web 适配建议]`：
  - Drag Handle 置于 `24dp Spacer` 正中，默认态为 `4px × 48px` 圆角 `--md-outline` 胶囊，Hover/Pressed 展宽至 `6px–8px` 并叠加 State Layer。
  - 拖拽过程中自动吸附到预设锚点（如 `360px`、`412px`、50/50 均分点，并严守左右窗格最小宽度下限，如列表 `≥ 300px`、详情 `≥ 420px`）。
  - 支持**双击恢复默认宽**与**键盘左右方向键微调**（`role="separator"` + `aria-orientation="vertical"` + `aria-valuenow`）。
  - 将用户调整后的宽度持久化至 `localStorage`，下次打开时自动 `clamp(min, savedWidth, maxAvailable)` 防溢出。

---

### 5. 8dp / 4dp 空间网格与防拉伸原则 `[官方明文]`

- **8dp 主网格**：外边距（`16 / 24dp`）、卡片内距（`16dp`）、窗格内距（`16–24dp`）、区块垂直间距（`24 / 32dp`）、按钮高度（`40dp`）、FAB（`56dp`）、顶栏（`64dp`）、导航栏/轨（`80dp`）全为 `8dp` 倍数。
- **4dp 微调网格**：图标与标签间距（`4 / 8dp`）、行高步进（`16 / 20 / 24 / 28 / 32dp`）、紧凑圆角（`4 / 8 / 12dp`）。
- **桌面防拉伸红线** `[官方明文]`：严禁把单栏手机表单或单栏文章直接拉满 `1920px` 宽屏！单窗格页面在 Large / Extra-large 下必须**限宽居中**（如正文 `720–840px`、表单 `600–720px`），或升维为多窗格 Canonical Layout。

---

## 第二部分：动效与交互体系（Motion System）

### 1. Emphasized 与 Standard 两组精确 Easing 曲线 `[官方明文]`

M3 动效的核心韵律是**“起势果断、落位柔和、退场利落”**（退场速度通常是入场的两倍）：

| Easing 令牌 | 精确 CSS `cubic-bezier` | 运动特征 | 核心用途 |
|---|---|---|---|
| **Emphasized** (`--md-ease-emphasized`) | `cubic-bezier(0.2, 0, 0, 1)` | 极快起步 + 悠长柔和刹车 | 同屏容器变形、窗格展开折叠、大面积状态切换 |
| **Emphasized Decelerate** (`--md-ease-emphasized-decelerate`) | `cubic-bezier(0.05, 0.7, 0.1, 1)` | 满速入场 + 极平滑缓停 | 新页面、Dialog、Bottom Sheet、Drawer **入场** |
| **Emphasized Accelerate** (`--md-ease-emphasized-accelerate`) | `cubic-bezier(0.3, 0, 0.8, 0.15)` | 轻起速 + 干脆加速离场 | Dialog、Bottom Sheet、菜单、通知 **退场** |
| **Standard** (`--md-ease-standard`) | `cubic-bezier(0.2, 0, 0, 1)` | 均衡克制的常规缓动 | 导航胶囊切换、Switch 滑块、Filter Chip、小组件状态变更 |
| **Standard Decelerate** (`--md-ease-standard-decelerate`) | `cubic-bezier(0, 0, 0, 1)` | 线性起步 + 温和减速 | State Layer 显隐、轻提示微入场 |
| **Standard Accelerate** (`--md-ease-standard-accelerate`) | `cubic-bezier(0.3, 0, 1, 1)` | 温和加速离场 | 小气泡、轻提示微退场 |
| **Linear** (`--md-ease-linear`) | `cubic-bezier(0, 0, 1, 1)` | 匀速无加减 | 循环进度条旋转、连续拖拽跟随 |

---

### 2. 完整 16 档 Duration Tokens 与经典配对 `[官方明文]`

| 分组 | 令牌与毫秒值 | 典型适用场景 |
|---|---|---|
| **Short（微交互 / 退场）** | `short1` `50ms` · `short2` `100ms` · `short3` `150ms` · `short4` `200ms` | Hover/Press State Layer（`100ms`）、复选框/小图标切换（`150ms`）、弹窗/Sheet 退场（`200ms`） |
| **Medium（常规组件 / 入场）** | `medium1` `250ms` · `medium2` `300ms` · `medium3` `350ms` · `medium4` `400ms` | 导航指示器/展开卡片（`250–300ms`）、Bottom Sheet/Dialog/页面入场（`400ms`） |
| **Long（大型容器与同屏切换）** | `long1` `450ms` · `long2` `500ms` · `long3` `550ms` · `long4` `600ms` | Container Transform 容器变形（`500ms`）、大面积多窗格切换（`450–600ms`） |
| **Extra-long（环境与长跨度）** | `extra-long1` `700ms` · `extra-long2` `800ms` · `extra-long3` `900ms` · `extra-long4` `1000ms` | 全屏引导动画、自动轮播与柔和氛围过渡（高频工作流慎用） |

**黄金三配对（直接复用率 90%）** `[官方明文]`：
- **入场**：`Emphasized Decelerate` + `medium4 (400ms)`
- **退场**：`Emphasized Accelerate` + `short4 (200ms)`
- **同屏大变形**：`Emphasized` + `long2 (500ms)`

---

### 3. M3 Expressive Spring 弹簧物理模型（Spatial vs Effects）`[官方明文]`

M3 Expressive 将交互动效升级为真实**弹簧物理系统**（假设质量 `mass = 1`），严格区分两类属性，避免视觉发飘：
- **Spatial（空间几何属性：位移、缩放、宽高、圆角变形）**：允许克制的弹性回弹（`damping < 1.0`），赋予界面生命力与可打断手感。
- **Effects（非几何视觉属性：颜色、透明度、海拔阴影）**：**强制临界阻尼 `damping = 1.0`**，绝不出现颜色或透明度闪烁过冲。

| Spring 令牌 | Expressive 方案（`Stiffness k` / `Damping ζ`） | Standard 方案（`Stiffness k` / `Damping ζ`） | 典型适用场景 |
|---|---|---|---|
| **Fast Spatial** | `800` / `0.6`（清脆回弹） | `1400` / `0.9`（利落微弹） | Switch 滑块、按钮按压形变、Chip 选中 |
| **Default Spatial** | `380` / `0.8`（均衡弹性） | `700` / `0.9`（稳健克制） | Bottom Sheet、Menu、FAB 展开、局部窗格移动 |
| **Slow Spatial** | `200` / `0.8`（舒展大跨度） | `300` / `0.9`（沉稳大跨度） | 全屏页面切换、大容器变形 |
| **Fast Effects** | `3800` / `1.0`（无过冲） | `3800` / `1.0`（无过冲） | State Layer 淡入淡出、图标色彩切换 |
| **Default Effects** | `1600` / `1.0`（无过冲） | `1600` / `1.0`（无过冲） | 表面色阶切换、卡片高亮背景渐变 |
| **Slow Effects** | `800` / `1.0`（无过冲） | `800` / `1.0`（无过冲） | 整页主题色切换、背景遮罩淡入 |

> **Web 落地建议** `[Web 适配建议]`：使用支持物理弹簧的动画库时直接传入上表 `stiffness` 与 `damping` 阻尼比（转换公式：$c = 2 \cdot \zeta \cdot \sqrt{k \cdot m}$）；纯 CSS 场景下，空间动画可用 `linear()` 曲线近似或回退至 `--md-ease-emphasized` + 对应时长，颜色/透明度固定使用 `--md-ease-standard-decelerate`。

---

### 4. 四大标准过渡模式（Transition Patterns）`[官方明文]`

1. **Container Transform（容器变形）**：建立清晰的视觉因果——点击列表卡片或 FAB，该容器无缝拉伸变形为目标详情窗格或表单页（`long2 500ms` + `Emphasized`；Web 可用 View Transitions API 实现）。
2. **Shared Axis（共享轴 X / Y / Z）**：
   - **X 轴**：向导步骤条（上一步/下一步）、水平 Tab 切换（元素横向位移 `30px` + 交叉淡入淡出）。
   - **Y 轴**：垂直列表层叠切换或垂直步骤。
   - **Z 轴**：父子层级钻取（前页略缩放淡出 `scale 0.8 → 1.0` 营造纵深）。
3. **Fade Through（淡入穿越）**：用于**无强空间关联的顶级导航切换**（如点击 Navigation Bar/Rail 的不同目的地）：旧内容 `short2 (100ms)` 快速淡出 → 新内容从 `scale(0.92)` 伴随 `medium1 (250ms)` 淡入放大至 `1.0`。
4. **Fade（微淡入出）**：用于轻量浮层（Tooltip、Menu、Snackbar、Dialog）在原位轻柔显现（`scale 0.9 → 1.0` + `opacity 0 → 1`）。

---

### 5. Reduce Motion 无障碍降级规范 `[官方明文]` + `[Web 适配建议]`

当用户系统开启减少动态效果（`@media (prefers-reduced-motion: reduce)`）时：
- **消除大幅位移与缩放**（关闭 Shared Axis 位移、Container Transform 缩放与 Spring 弹性回弹）；
- **保留极短的透明度交叉淡变或瞬时状态切换**（如 `tokens.css` 内自动将各 Duration 压缩至 `1ms`，或对淡入出保留 `≤ 150ms` 纯 `opacity` 过渡），确保状态变化依然清晰可感知且绝不引起前庭眩晕。

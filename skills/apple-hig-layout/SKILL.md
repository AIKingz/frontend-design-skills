---
name: apple-hig-layout
description: Apple Human Interface Guidelines (HIG) 独立全栈前端设计系统技能，覆盖动态语义色与明暗/高对比度变体、SF Pro/New York 光学排印、Liquid Glass 与标准材质分层、连续同心圆角、Size Classes 分栏布局、高频组件解剖与物理弹簧动效。适用于生成纯正 Apple / macOS / iPadOS / iOS 风格前端页面，或按 HIG 逐项审查界面质量。
---

# Apple Human Interface Guidelines (HIG) · 独立设计系统总纲

> **依据标注约定**：本设计包全部 6 份文件严格区分以下四类依据，确保官方规范与 Web 落地边界透明：
> - `[官方明文]`：Apple HIG 官方 DocC 文档明文规则（含 2025–2026 Liquid Glass、系统色更新与组件指南）
> - `[示例归纳]`：从 Apple 官方界面范例与原生系统组件行为提炼的通用视觉与交互规律
> - `[Web 适配建议]`：将原生 SwiftUI / UIKit / AppKit 规则映射到现代 Web CSS 的工程推荐值
> - `[官方未覆盖]`：官方 HIG 刻意不作固定像素硬编码规定的领域（如 Web 固定列栅格）

---

## 1. 触发条件、美学灵魂与单体系独占约束

### 1.1 何时启用本技能
- **适用任务**：
  - 用户明确要求按 **Apple / macOS / iPadOS / iOS 风格** 设计、生成或重构 Web / 前端页面与组件；
  - 需要按 Apple HIG 标准对现有前端页面做视觉保真度、排印精度、材质层次、响应式分栏与无障碍审查；
  - 希望打造**内容沉浸、克制留白、通透分层、无廉价装饰感**的现代界面。
- **高契合产品**：知识库与笔记工作台、邮件与信息客户端、影音与创意资产库、系统设置中心、轻量数据概览以及旗舰级消费 SaaS。
- **不适用边界**：若用户仅泛称“简洁”或“加毛玻璃”且项目已锁定自有视觉体系，应优先沿用项目现有规范，勿强行混装。

### 1.2 美学灵魂（一句话）
**让界面退后、让内容发光**——以 `90%+` 中性低饱和语义画布托举内容，仅用单一克制的 App Accent 点亮关键交互；前景控制层浮于通透 `Liquid Glass` 层之上，依靠动态光学字距、连续同心圆角与物理可打断动效，建立“顺手、呼吸感强、毫无廉价装饰”的精密质感。

### 1.3 单体系独占约束（防设计冲撞）
启用本技能后，整页的色彩、排印、圆角、材质、布局与动效必须**全部且唯一**遵循 Apple HIG 体系：
- 严禁同时加载或混用其他设计系统的色彩令牌、字阶、栅格或组件造型；
- 严禁混入锐利直角（`0–2px`）、密集高饱和装饰色块、粗边框套娃卡片或厚重静态弥散黑影；
- 全站所有 CSS 自定义属性统一且仅使用 `--apple-*` 命名空间（完整定义见 [`resources/tokens.css`](resources/tokens.css)）。

---

## 2. 五大核心设计思想

1. **内容全出血，控件退入通透前景层** `[官方明文]`
   - **解决痛点**：厚重实心顶栏、侧栏把视口切得支离破碎。
   - **HIG 解法**：背景与富媒体延伸至 `Sidebar`、`Toolbar`、`Tab Bar` 下方，防遮挡主体时用边缘镜像模糊延展（`backgroundExtensionEffect`）；前景控件浮于 `Liquid Glass` 层，配合 `Scroll Edge Effect` 柔化滚动边缘以维持清晰可读性。
2. **动态语义色优先，单 Accent 严格克制** `[官方明文]`
   - **解决痛点**：满屏五颜六色互相抢戏、主次不分、深色模式生硬反色。
   - **HIG 解法**：按语义角色调用动态色，覆盖 Light / Dark / Increase Contrast；富媒体内容页工具栏保持**单色（monochromatic）**，中性内容页用唯一 App Accent 体现品牌，且主操作将 Accent 铺在**按钮背景**而非文字上，严禁同屏并列多个彩色背景主按钮。
3. **动态光学排印，拒绝纤细字重** `[官方明文]`
   - **解决痛点**：大标题松散无力、正文过细发虚、大字号下布局崩坏截断。
   - **HIG 解法**：采用 `SF Pro` / `New York` / `SF Mono`；优选 `Regular (400)`、`Medium (500)`、`Semibold (600)`、`Bold (700)`，**避开 `Ultralight` / `Thin` / `Light`**；遵循小字放宽、正文收紧（`17pt` 为 `-0.026em`）的光学字距规律，大字号下自动重排防截断。
4. **连续同心圆角与极简容器层次** `[官方明文]` + `[示例归纳]`
   - **解决痛点**：生硬折角、内外圆角厚薄不均、卡片套卡片显得局促。
   - **HIG 解法**：优先负空间、对齐缩进与 `0.5–1px` 细线分组，必要时才用小体量 `GroupBox` 且**严禁 `Box` 嵌套 `Box`**；所有嵌套圆角遵守同心公式 `R_inner = max(R_outer - padding, R_min)`。
5. **物理可打断的简短动效** `[官方明文]`
   - **解决痛点**：悬停乱弹、过场缓慢阻塞点击、动效方向违背物理直觉。
   - **HIG 解法**：高频常规交互不加多余动画；反馈动效简短精准、遵循手势物理方向（下滑呼出必上滑收回）、**随时可被打断取消**，且全面降级适配 `prefers-reduced-motion`。

---

## 3. 关键速查决策表

### 3.1 色彩与排印核心速查
| 维度 | 关键决策 / 指标 | 官方基线与 Web 落地参考 | 依据 |
|---|---|---|---|
| **核心色阶** | 12 系统色 + 6 级 Gray + 三阶背景 | 默认 Accent 为 `Blue`（Light `#0088FF` / Dark `#0091FF`，2025–2026 更新）；普通页用 System 背景，设置分组用 Grouped 背景 | `[官方明文]` |
| **深色分层** | Base vs Elevated 抬升面 | iOS 深色基底 `#000000`、抬升层 `#1C1C1E`→`#2C2C2E`→`#3A3A3C`（越靠前越浅）；macOS 窗口底偏深灰 `#1E1E1E` | `[官方明文]` + `[Web 适配建议]` |
| **对比度红线** | 文本与状态可读性 | 前背景对比度最低 `4.5:1`，小字/自定义色力争 `7:1`；`quaternaryLabel` 禁用于 `thin`/`ultraThin` 材质；绝不单靠颜色传状态 | `[官方明文]` |
| **平台字阶** | 默认正文与最小字号 | iOS 默认 `17pt`（最小 `11pt`），macOS 默认 `13pt`（最小 `10pt`）；Web 桌面正文折中 `15px / 22px` | `[官方明文]` + `[Web 适配建议]` |
| **字距与行距** | 光学 Tracking 与多行约束 | SF Pro `10pt: +0.012em`、`13pt: -0.006em`、`17pt: -0.026em`；中文正文 `0em`、大标题 `-0.02em`；`≥ 3` 行禁用紧行距 | `[官方明文]` + `[Web 适配建议]` |
| **圆角阶梯** | Continuous Corner & 同心圆角 | 紧凑控件 `6–8px`、标准控件/GroupBox `12px`、分组卡/Popover `16px`、Sheet/Alert `22px`、胶囊 `9999px`；同心 `R_inner = max(R_outer - padding, R_min)` | `[官方明文]` + `[Web 适配建议]` |

### 3.2 材质、布局、组件与动效条件速查
| 场景条件 | 唯一推荐做法 | 严禁红线 | 依据 |
|---|---|---|---|
| **前景导航/工具控制层** | 使用 `Liquid Glass Regular`（默认）或 `Clear`（**仅**富媒体背景，亮图叠 `35%` 暗色压暗层） | 严禁将 `Liquid Glass` 用于正文内容卡片 | `[官方明文]` |
| **内容层区块区分** | 使用背景色阶、`0.5–1px` 分割线或 `Standard Materials` + Vibrancy | 严禁静态卡片加厚重黑影，严禁 `Box` 套 `Box` | `[官方明文]` |
| **多层级导航架构** | 顶层 `≤ 5` 项优先 `Tab Bar` 或 `sidebarAdaptable`；侧栏限 `≤ 2` 级，更深升为三栏 `Split View` + `1pt` 细分隔线 | 严禁侧栏塞 3–4 层深树；严禁桌面窗口/侧栏底边放关键按钮 | `[官方明文]` |
| **按钮与弹窗语义** | 每视图仅 1 个 Prominent 按钮；用样式而非尺寸区分首选；Sheet 的 `Done` 必配 `Cancel`/`Back`；Alert 用具体动词 | 严禁把 `Destructive` 设为 `Primary`；严禁 Sheet 同现 `Back+Cancel+Done` | `[官方明文]` |
| **表单开关与分段控件** | iOS `Switch` 仅放列表行内，列表外用 Toggle Button；Segmented Control `2–5` 项等宽 | 严禁 Segmented 图文混排或混用状态与动作 | `[官方明文]` |
| **交互与转场动效** | 微交互 `120–180ms`；Popover `240–280ms`；Sheet `340–380ms` + `cubic-bezier(0.32, 0.72, 0, 1)` | 严禁动画阻塞点击；严禁忽略 `prefers-reduced-motion` | `[官方明文]` + `[Web 适配建议]` |

### 3.3 桌面 vs 移动关键差异与无障碍四维基线
| 维度 | 桌面端（类 macOS / Regular 宽窗） | 移动端（类 iOS / Compact 窄窗） | 依据 |
|---|---|---|---|
| **主导航形态** | 左侧 `Sidebar`（`≤ 2` 级）或顶部 `Tab Bar`，允许隐藏与快捷键恢复 | 底部悬浮 `Tab Bar`（预留 `--apple-safe-bottom`），窄屏 Popover 转 `Sheet` | `[官方明文]` |
| **操作区落位** | 顶部悬浮 `Toolbar` 与起始侧；**底边保持净空** | 顶部导航栏 + 底部 `Toolbar`/Search；主热区 `≥ 44×44px` | `[官方明文]` |
| **无障碍必检四项** | ① `prefers-color-scheme: dark` 自动切换；② `prefers-contrast: more` 高对比色阶；③ `prefers-reduced-transparency: reduce` 材质转不透明实底；④ `prefers-reduced-motion: reduce` 动效降为瞬间或 `120ms` 淡变 | 同左，并叠加 Dynamic Type 大字号纵向堆叠与列表行自动增高防截断 | `[官方明文]` + `[Web 适配建议]` |

> `[官方未覆盖]` Apple HIG 刻意不规定固定 12/24 列 Web 栅格或全局固定像素间距表，而是以 Size Classes、Layout Guides（`readableContentGuide`）与 Safe Areas 驱动；Web 落地可直接使用 `tokens.css` 中的 `--apple-space-group-inner: 12px`、`--apple-space-group-gap: 24px` 与 `--apple-readable-max: 68ch`。

---

## 4. 按需阅读路由表（设计包完整索引）

请根据当前任务按需加载对应文件，无需凭记忆猜测色值、字阶或组件细则：

| 文件路径 | 核心内容 | 何时必须读取 |
|---|---|---|
| [`resources/tokens.css`](resources/tokens.css) | 生产级 `--apple-*` CSS Variables（Light / Dark / Increase Contrast、12 系统色、6 级 Gray、Liquid Glass 与 Standard Materials、macOS/iOS 字阶与字距、同心圆角、Safe Areas、动效及无障碍降级） | **任何编码实现任务必读**，直接引入作为全局样式基线 |
| [`references/color-typography.md`](references/color-typography.md) | 完整色彩架构、12 色与 6 灰 4 态官方精确 RGB/Hex 表、Liquid Glass 着色禁忌、Display P3 管理、macOS/iOS 完整字阶、Tracking 光学曲线、Dynamic Type 重排与中英文混排 | 定义主题色、调优明暗与高对比度、精细排版或大字号适配时 |
| [`references/components.md`](references/components.md) | Buttons、Sidebars/Tab Bars、Toolbars/Scroll Edge Effect、Lists/Tables、GroupBox、Text Fields/Toggles/Sliders/Segmented Controls、Sheets/Popovers/Alerts/Menus、Search/Empty States + CSS 配方 | 编写或审查具体控件、导航栏、表单、浮层弹窗与搜索空态时 |
| [`references/layout-motion.md`](references/layout-motion.md) | Visual Hierarchy、Size Classes 四象限、Safe Areas、两/三栏 Split View 与跨平台边界、Liquid Glass / Standard Materials 厚度与 Vibrancy、Squircle 同心圆角公式、Spring 动效与 Reduce Motion | 搭建整页骨架、处理宽窄屏响应、毛玻璃分层、嵌套圆角与动效时 |
| [`references/page-patterns.md`](references/page-patterns.md) | 5 类高频页面（三栏知识工作台、富媒体浏览页、系统设置页、轻量数据概览页、聚焦登录引导页）的宽窄屏文字线框、落地配方与设计取舍 | 从零构建页面原型、选型信息架构或重构布局时 |

**典型任务加载路径**：
- **从零新建页面**：`resources/tokens.css` → `references/page-patterns.md`（定骨架）→ `references/components.md`（写控件）→ `references/color-typography.md`（校排印与对比）。
- **视觉/代码审查**：先走下方第 6 节审查清单，命中具体问题再查阅对应 `references/*.md` 核对官方明文。

### 4.1 典型页面模式与默认导航速选 `[示例归纳]`
| 页面类型 | 推荐主骨架 | 默认材质策略 | 色彩与强调策略 | 详细蓝图 |
|---|---|---|---|---|
| **知识库 / 笔记 / 邮件工作台** | 三栏 `Split View`（侧栏 ≤ 2 级 + 列表 + 详情） | 侧栏/顶栏 `Liquid Glass Regular` + 列表浅底 | 中性底 `90%+`，单一 Accent 仅点亮选中态与唯一主按钮 | `page-patterns.md` 模式一 |
| **影音 / 相册 / 创意资产库** | 顶部 `Tab Bar`（可 `sidebarAdaptable`）+ 横向可滚分区 | 控制层 `Liquid Glass Clear`（亮图叠 `35%` 暗层） | 工具栏严格**单色**，背景头图全出血镜像延展 | `page-patterns.md` 模式二 |
| **系统设置与偏好配置** | 宽屏两栏 / 窄屏单栏推入 + `Inset Grouped` 列表 | 组底 `--apple-bg-grouped-primary` + 组块次底 | 系统绿 `Switch` + 行尾 `>` 渐进披露 + 组底脚注 | `page-patterns.md` 模式三 |
| **数据概览与轻量分析** | 大标题 + `Segmented Control` + 小体量 `GroupBox` 网格 | 纯色背景分层 + `0.5px` 细线（禁毛玻璃贴数据卡） | 单 Accent 柱/折线 + 等宽数字 `tabular-nums` + 方向符号 | `page-patterns.md` 模式四 |
| **聚焦登录 / 首次引导** | 留白居中单列画布（限宽 `360–400px`） | 纯净 `--apple-bg-primary`，无需多层外框 | 唯一 Prominent Accent 胶囊按钮 + 按钮内联加载态 | `page-patterns.md` 模式五 |

---

## 5. 五步快速落地与 `--apple-*` 令牌速配 `[Web 适配建议]`

```html
<!-- 引入独立令牌表；默认跟随系统明暗，也支持手动 data-theme / data-contrast 切换 -->
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
<link rel="stylesheet" href="./resources/tokens.css" />
<!-- 可选覆写：<html lang="zh-CN" data-theme="dark" data-contrast="high"> -->
```

**从零构建页面 5 步检查顺序**：
1. **锁定画布与主题**：确认使用 `System` 还是 `Grouped` 背景阶梯，校验浅色、深色与高对比度三态皆可读；
2. **搭建响应式骨架**：按 Size Classes 决定单栏/两栏/三栏 `Split View` 与 `sidebarAdaptable`，预留 `--apple-safe-*` 安全区并保证桌面底边净空；
3. **落定材质分层**：仅在导航/工具浮层启用 `Liquid Glass`，内容区严守纯色分层或 `Standard Materials` + Vibrancy，静态卡片零重阴影；
4. **校准排印与同心圆角**：设定字阶、字重（`400–700`）、中英文 Tracking 与 `R_inner = max(R_outer - padding, R_min)`；
5. **走查去 AI 感清单**：逐项核验下方第 6 节的 9 条红线与 4 项无障碍媒体查询。

| 页面元素 | 推荐背景 / 材质令牌 | 推荐前景色 / 描边 / 圆角令牌 |
|---|---|---|
| **主画布 / 分组底布** | `--apple-bg-primary` / `--apple-bg-grouped-primary` | 文本 `--apple-label-primary` / 副文 `--apple-label-secondary` |
| **悬浮 Sidebar / Toolbar** | `--apple-glass-regular-bg` + `--apple-glass-regular-blur` | 描边 `--apple-glass-regular-border` / 分隔 `--apple-separator` |
| **富媒体悬浮控制条** | `--apple-glass-clear-bg` + 亮图叠 `--apple-glass-clear-dimming` | 单色高对比图标 + `--apple-radius-pill` |
| **唯一 Prominent 主按钮** | `--apple-accent` | `--apple-accent-contrast` + `--apple-radius-pill` |
| **Inset Grouped 分组卡** | `--apple-bg-grouped-secondary` | `--apple-radius-lg` + 行内 `0.5px` `--apple-separator` |
| **Sheet / Popover 浮层** | `--apple-glass-regular-bg` 或 `--apple-bg-elevated-primary` | `--apple-radius-xl` + `--apple-shadow-modal` |

### 5.1 跨平台边界提示 `[官方明文]`
- 本技能以与 Web 形态最贴近的 **macOS / iPadOS / iOS** 规范为落地主轴；
- 涉及 `tvOS`（60/80pt 电视过扫描安全区）、`visionOS`（60pt 眼动热区与空间窗口）与 `watchOS`（同行 ≤ 2–3 控件）的特殊规格仅在 `references/layout-motion.md` 中标注边界，**不在常规 Web 端机械照搬**。

---

## 6. 去 AI 感核心审查清单（生成与交付前必检）

| 序号 | 维度 | 常见 AI 感反模式 | 必须执行的 HIG 修正 |
|---|---|---|---|
| **1** | **色彩节制** | 顶栏、图标、徽标、多个按钮五颜六色同屏竞争 | 全页保留唯一 Accent；同屏最多 1 个实心 Prominent 按钮；富媒体背景上工具栏切单色 |
| **2** | **明暗与对比** | Dark Mode 简单反色、文字灰蒙发虚或暗底刺眼白图 | 采用四级 Label 与 Base/Elevated 抬升底色；对比度 `≥ 4.5:1`；兼容 Increase Contrast |
| **3** | **排印精度** | 用 `font-weight: 200/300` 装高级；纯中文套过负字距粘连 | 仅用 `400/500/600/700`；西文按官方 Tracking 表，中文正文 `0em`、大标题 `-0.02em` |
| **4** | **材质边界** | 把毛玻璃贴满内容卡片；静态内容卡加浓重黑阴影 | **Liquid Glass 只给控制层**；内容层靠色阶与 `0.5px` 细线分层，静态卡零重阴影 |
| **5** | **容器与圆角** | `Box` 套 `Box` 套三层；外框 `16px` 内按钮也 `16px` | 拆掉多余嵌套改用留白与缩进；严格按同心圆角 `R_inner = max(R_outer - padding, R_min)` |
| **6** | **桌面与分栏** | 桌面把关键主按钮钉在窗口底沿；侧栏塞 4 层折叠树 | 关键操作上移至顶栏或起始侧；侧栏限 `≤ 2` 级，更深改三栏 `Split View` + `1pt` 细线 |
| **7** | **组件语义** | Alert 写含糊 “OK/Yes/No”；Sheet 只放 `Done`；非列表放 Switch | Alert 改具体动词；`Done` 必配 `Cancel`/`Back`；列表外双态改高亮 Toggle Button |
| **8** | **滚动与搜索** | 全出血头图在侧栏边生硬截断；搜索结果无 Scope/Empty 引导 | 头图延伸至控件下方或用镜像模糊延展；保留空态引导绝不隐藏 Tab |
| **9** | **动效与无障碍** | 悬停弹跳半秒、过场锁死点击、忽略减弱动画与透明偏好 | 微交互 `≤ 180ms`、动效随时可打断；完整支持 `prefers-reduced-motion` 与 `prefers-reduced-transparency` |

### 6.1 使用本技能做 HIG 审查时的输出建议 `[Web 适配建议]`
当用户要求“按 Apple HIG 审查页面/代码”时，建议按以下顺序输出可执行结论：
1. **红线阻断项（必须修改）**：材质越界（Liquid Glass 误用于内容层）、`Box` 嵌套、桌面底边放关键按钮、`Destructive` 误设 `Primary`、对比度低于 `4.5:1`、混入外部体系视觉特征；
2. **体验与保真优化项（强烈建议）**：多于 1 个 Prominent 按钮、字重误用 `Light/Thin`、内外圆角不同心、大字号下发生截断、缺少 `prefers-reduced-motion` / `prefers-reduced-transparency` 退化；
3. **对应令牌与修复配方**：直接给出需替换的 `--apple-*` 变量名与最小 CSS/结构修改片段，并标注依据类型（`[官方明文]` / `[Web 适配建议]`）。

---

## 7. 官方来源索引（Apple Human Interface Guidelines）
- **布局与容器**：
  - [Layout](https://developer.apple.com/design/human-interface-guidelines/layout) · [Scroll views](https://developer.apple.com/design/human-interface-guidelines/scroll-views) · [Boxes](https://developer.apple.com/design/human-interface-guidelines/boxes) · [Lists and tables](https://developer.apple.com/design/human-interface-guidelines/lists-and-tables)
- **导航结构**：
  - [Sidebars](https://developer.apple.com/design/human-interface-guidelines/sidebars) · [Split views](https://developer.apple.com/design/human-interface-guidelines/split-views) · [Tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars) · [Toolbars](https://developer.apple.com/design/human-interface-guidelines/toolbars)
- **色彩、明暗与排印**：
  - [Color](https://developer.apple.com/design/human-interface-guidelines/color) · [Dark Mode](https://developer.apple.com/design/human-interface-guidelines/dark-mode) · [Typography](https://developer.apple.com/design/human-interface-guidelines/typography)
- **材质与动效**：
  - [Materials](https://developer.apple.com/design/human-interface-guidelines/materials) · [Motion](https://developer.apple.com/design/human-interface-guidelines/motion)
- **输入与操作控件**：
  - [Buttons](https://developer.apple.com/design/human-interface-guidelines/buttons) · [Text fields](https://developer.apple.com/design/human-interface-guidelines/text-fields) · [Toggles](https://developer.apple.com/design/human-interface-guidelines/toggles) · [Sliders](https://developer.apple.com/design/human-interface-guidelines/sliders) · [Segmented controls](https://developer.apple.com/design/human-interface-guidelines/segmented-controls)
- **模态、菜单与搜索**：
  - [Sheets](https://developer.apple.com/design/human-interface-guidelines/sheets) · [Popovers](https://developer.apple.com/design/human-interface-guidelines/popovers) · [Alerts](https://developer.apple.com/design/human-interface-guidelines/alerts) · [Menus](https://developer.apple.com/design/human-interface-guidelines/menus) · [Search fields](https://developer.apple.com/design/human-interface-guidelines/search-fields)

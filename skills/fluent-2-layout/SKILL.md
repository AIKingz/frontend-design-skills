---
name: fluent-2-layout
description: Microsoft Fluent 2 Design System（Fluent UI v9 / Microsoft 365 风格）独立前端设计系统技能包，涵盖三组调色板（Neutral/Shared/Brand）与明暗交互态、Segoe UI Variable 排印与 Sentence case、4 种形态与 0/2/4/8/12px 圆角描边、Elevation 双层阴影与 Acrylic/Mica/Smoke 材质、4px 间距阶梯与 5 种响应式技法、自然物理动效编排及 5 类企业办公页面蓝图。用于设计、实现或审查具备纯正 Microsoft 365 / Fluent 2 现代协作办公质感的前端界面。
---

# Microsoft Fluent 2 · 独立前端设计系统总纲

> **依据标注约定**：本设计包全量内容均标注来源层级——`[官方明文]`（直接出自 `fluent2.microsoft.design` 与 `@fluentui/tokens`）、`[示例归纳]`（提炼自 Fluent UI React v9 官方主题与默认组件参数）、`[Web 适配建议]`（面向通用 Web CSS 的工程落地建议）。全包 CSS 变量统一使用 `--f2-*` 命名空间。

---

## 1. 触发条件、美学灵魂与单体系独占约束

- **何时调用**：
  - 用户明确指定 **Microsoft Fluent 2 / Fluent UI React v9 / Microsoft 365 / Windows 11 风格**界面；
  - 需要构建**亲和精练、信息高效但不冷硬、具有细腻微圆角与通透光影质感**的团队协作、文档知识库、邮件收件箱、数据台账或企业设置类 Web SaaS。
- **原规范覆盖范围** `[官方明文]`：Web（React `@fluentui/react-components`）、Windows（WinUI 3）、macOS、iOS、Android；高度契合 Teams、Outlook、SharePoint、Loop、OneDrive 等现代办公产品体验。
- **美学灵魂（一句话）**：**浅暖中性画布 + 克制微圆角（4px/8px）+ 精致 1px 描边与光感微阴影 + 随视口主动“显隐裁剪元数据”的现代办公美学**——借由浅中性明度差聚焦主工作区，配以底部品牌焦点条、左侧 `3px` 激活竖条、局部 `Acrylic` 磨砂与清晰 `2px` 键盘焦点环建立干练的 Microsoft 365 质感。
- **单体系独占约束（防设计冲撞）**：
  - 启用本技能后，整页的色彩、排印、形态圆角、描边/阴影/材质、间距栅格与动效必须**全部且唯一**遵循 Microsoft Fluent 2 体系；
  - 严禁在同一页面混入其他设计系统的令牌、组件造型或动效哲学；禁止将常规按钮做成超大胶囊圆角，禁止滥用纯直角锐边，禁止将高饱和品牌色铺满整个顶栏或大面板。

---

## 2. 核心设计思想（五大支柱）

1. **用浅中性表面突显焦点，严禁把品牌色铺满大面** `[官方明文]`：
   - **Neutral** 撑起 90%+ 的画布与结构——越浅、越净的中性表面越吸引注意力（例如浅灰 `#F5F5F5` 侧栏衬托纯白 `#FFFFFF` 主工作卡片）；
   - **Brand** 严格锚定在唯一主 CTA、当前选中态与轻量链接；
   - **Shared / Semantic** 仅用于头像/日历/徽章与真实状态反馈，严禁纯装饰，且必须配合图标与文案，不可仅靠颜色传意。
2. **明确区分“鼠标变深”与“键盘 `2px` 焦点描边”** `[官方明文]`：
   - Web 端交互从 Rest → Hover → Selected → Pressed 逐级变深（Windows 原生相反，逐级变浅）；
   - 键盘 Focus **不改变控件背景填充色**，而是在容器外围添加 **`2px` 粗焦点描边**，清晰区分指针与键盘交互。
3. **Segoe 亲和排印 + Sentence case（严禁全大写）** `[官方明文]`：
   - Windows 使用可变字体 `Segoe UI Variable`，Web 默认 `Segoe UI` 并优雅回落各 OS 原生字体与清晰中文黑体；
   - 全局正文标准 `14px/20px` + 基线对齐；按钮、导航、表头与标题一律使用 **Sentence case（句首大写）**，禁用 `ALL CAPS`；标准文本对比度 `≥ 4.5:1`，大字 `≥ 3:1`。
4. **4px 基准圆角与“贴边 / 拼接去圆角”工艺** `[官方明文]`：
   - 常规按钮/输入框/下拉 `4px`、小型徽章（`<32px`）`2px`、大按钮/标准卡片 `8px`、Popover/对话框 `12px`、人物头像 `50%`；
   - 贴屏幕边缘的导航条与 SplitButton 拼接内侧坚决去圆角（`0px`），消除多余缺口与缝隙。
5. **5 种响应式技法 + 4 类克制物理过渡编排** `[官方明文]`：
   - 窄屏（`< 640px`）用 **Show/hide** 裁剪头像/日期/摘要等次要元数据，列表详情页用 **Re-architect** 拆为单层钻取；
   - 顶级页面导航采用**快速 Fade（`150ms`）**而非全屏左右滑移；中等列表用渐短错峰（Staggering），超大列表禁用错峰，并严格支持 `prefers-reduced-motion: reduce`。

---

## 3. 按需阅读路由表（独立设计包完整索引）

为控制上下文占用，按当前子任务精准读取对应文件，切勿凭记忆猜测色值、方程或组件细节：

| 文件路径 | 核心内容覆盖 | 何时必须读取 |
|---|---|---|
| `resources/tokens.css` | 生产级全量 `--f2-*` CSS Variables：Light & Dark 语义中性/品牌/状态/共享色、16 级 Web Type Ramp、4px 间距阶梯（`sizeNone`–`size560`）、圆角/描边、Light/Dark/Brand 阴影、Acrylic/Mica/Smoke 材质、8 档时长与 9 条曲线、`prefers-reduced-motion` | **编写任何样式、初始化主题、实现 Dark Mode 时必读并直接引入** |
| `references/color-typography.md` | 三大色板架构、M365 产品品牌色体系与红线、Web vs Windows 交互明暗差异、2px 键盘焦点实现、Dark Mode 降饱和原理、WCAG 对比度、Web/Windows/macOS/iOS/Android 五端完整 Type Ramp、中英文办公排印适配 | 定制产品品牌色、核对对比度、多端排印对齐或中英文混排微调时 |
| `references/components.md` | Buttons & SplitButton、Command Bar 溢出收纳、Input/Dropdown/Combobox/Field 底部焦点条、Card 四外观、DataGrid/Table、Navigation Drawer & TabList `3px` 指示条、Persona/Avatar 活动环、Dialog/Popover Beak、MessageBar/Toast/Badge 解剖与 CSS 配方 | 实现或审查具体表单、表格、命令栏、导航、浮层、卡片与反馈组件时 |
| `references/layout-motion.md` | Global 4px Spacing Ramp 与 4 层粒度、对象居中文字齐左、4 类网格与 6 档断点、5 种响应技法、4 形态与去圆角禁区、Low/High Elevation 双层方程、彩色面 Luminosity 校正公式、4 种材质、动效 4 类过渡与错峰/无障碍规则 | 设计响应式栅格、计算彩色表面阴影、实现 Acrylic/Smoke 或编排过渡动画时 |
| `references/page-patterns.md` | 5 类高频页面宽/窄屏 ASCII 线框、材质分层与响应取舍：团队协作枢纽工作台、列表-详情收件箱/任务台、企业数据表格与编辑抽屉、文档知识阅读页、设置与多分区表单页 | 从零搭建完整页面结构、规划宽窄屏交互降级与信息密度取舍时 |

---

## 4. 关键速查决策表

### 4.1 色彩与明暗高频语义令牌速览 `[官方明文]` + `[示例归纳]`
| 角色 | `--f2-*` 令牌 | Light Mode | Dark Mode | 使用边界 |
|---|---|---|---|---|
| **主品牌 CTA** | `--f2-color-brand-bg` | `#0F6CBD` | `#115EA3` | 单容器原则上 ≤ 1 个主实心按钮 |
| **品牌文字/激活** | `--f2-color-brand-fg-1` | `#0F6CBD` | `#479EF5` | 链接、激活图标、品牌描边锚点 |
| **核心内容表面** | `--f2-color-neutral-bg-1` | `#FFFFFF` | `#292929` | 卡片、主工作区、表格与表单底 |
| **页面画布底色** | `--f2-color-neutral-bg-2` | `#FAFAFA` | `#1F1F1F` | 全局页面底托、次级区块背景 |
| **退后侧栏表面** | `--f2-color-neutral-bg-3` | `#F5F5F5` | `#141414` | 侧边导航轨、弱化分组背景 |
| **主/次/辅文本** | `--f2-color-neutral-fg-1/2/3` | `#242424 / #424242 / #616161` | `#FFFFFF / #D6D6D6 / #ADADAD` | 均满足 `≥ 4.5:1` 标准对比度 |
| **常规/无障碍描边** | `--f2-color-neutral-stroke-1 / -accessible` | `#D1D1D1 / #616161` | `#666666 / #ADADAD` | 控件边界用 `stroke-1`，输入框底边/表单控件用 `accessible` |
| **语义状态主色** | `--f2-color-status-success / warning / severe / danger-bg-3` | `#107C10 / #F7630C / #DA3B01 / #C50F1F` | 搭配低亮底 + 降饱和前景色 | 仅传状态，必配图标与文案 |

### 4.2 字体排印核心决策 `[官方明文]` + `[Web 适配建议]`
| 角色 | 官方 Web 字阶 | 字重 / 字号 / 行高 | 排印铁律 |
|---|---|---|---|
| **主正文 / 控件** | `Body 1` / `Body 1 Strong` | `400` / `600` · `14px / 20px` | 全站默认基准；按钮与表单 Label 用 `600` |
| **元数据 / 辅助** | `Caption 1` / `Caption 1 Strong` | `400` / `600` · `12px / 16px` | 中文可读下限（`10px Caption 2` 仅英文/角标） |
| **卡片 / 区块标题** | `Subtitle 2` / `Subtitle 1` | `600` · `16px/22px` · `20px/26px` | Sentence case，禁止全大写 |
| **页级主标题** | `Title 3 / 2 / 1` | `600` · `24/32` · `28/36` · `32/40` | LTR 左对齐；数值列开 `tabular-nums` |

### 4.3 形态圆角、描边、Elevation 阴影与材质速查 `[官方明文]` + `[示例归纳]`
| 维度 | 档位与精确数值 | 适用组件与禁区 |
|---|---|---|
| **Corner Radius** | `None (0)` · `Small (2px)` · `Medium (4px)` · `Large (8px)` · `X-Large (12px)` · `Circle (50%)` | 按钮/输入 `4px`、小徽章 `2px`、卡片/大按钮 `8px`、弹窗/Popover `12px`、头像 `50%`；**贴屏边缘与 SplitButton 拼接缝 `0px`** |
| **Stroke** | `Thin (1px)` · `Thick (2px)` · `Thicker (3px)` · `Thickest (4px)` | 边框 `1px`、键盘 Focus / 小头像环 `2px`、导航/Tab 激活条 `3px`、大头像环 `4px`；统一圆角线帽 |
| **Elevation 阴影** | `--f2-shadow-2 / 4 / 8 / 16 / 28 / 64`（Key + Ambient 双层） | 静态卡片 `$shadow4`、Command Bar/Tooltip `$shadow8`、Callout `$shadow16`、抽屉 `$shadow28`、模态弹窗 `$shadow64`；**Windows 可用 `1px` 描边代 Key Shadow**；**彩色面改用 `--f2-shadow-*-brand`（Luminosity 公式校正）** |
| **Materials** | `Solid` · `Acrylic` · `Mica` · `Smoke` | 主体用 `Solid`；瞬态轻关闭菜单/Popover 用 `Acrylic`；窗口底托用 `Mica`；模态遮罩用 **`Smoke`（恒定半透明黑，不随明暗切换）** |

### 4.4 4px 间距、6 档断点与 5 种响应式技法速查 `[官方明文]`
| 决策项 | 规范要点 |
|---|---|
| **Global Spacing Ramp** | 以 `4px` 为基准自 `bounding box` 起算（`0` 至 `56px`）；**`2 / 6 / 10px` 专门抵消 Fluent 图标内置留白**；图标/对象定槽居中、文字严格左对齐；触控热区 Web/iOS `≥ 44×44px`、Android `≥ 48×48dp` |
| **网格与 6 档断点** | 默认 12 列 `Column Grid`（长文用 `Manuscript`、看板用 `Modular`、跨列文用 `Baseline`）；断点：`small (320–479)` / `medium (480–639)` / `large (640–1023)` / `x-large (1024–1365)` / `xx-large (1366–1919)` / `xxx-large (1920+)` |
| **5 种响应技法** | `Reposition`（纵转横）、`Resize`（调宽与留白）、`Reflow`（单列变多列）、`Show/hide`（`< 640px` 隐去头像/日期/摘要）、`Re-architect`（宽屏列表+详情并排 → 窄屏单层钻取） |

### 4.5 动效时长、曲线与编排速查 `[官方明文]` + `[示例归纳]`
| 类别 | 令牌与数值 | 使用纪律 |
|---|---|---|
| **Duration（8 档）** | `50 / 100 / 150 / 200 / 250 / 300 / 400 / 500ms` | 微交互 `100–150ms`、常规菜单/输入框 `200ms`、抽屉/弹窗 `300ms` |
| **Easing（4 族）** | `EasyEase (0.33,0,0.67,1)` · `DecelerateMax (0.1,0.9,0.2,1)` · `AccelerateMax (0.9,0.1,1,0.2)` · `Linear (0,0,1,1)` | 入场用 `Decelerate`、退场用 `Accelerate`、原位变形用 `EasyEase`、`Linear` 仅限旋转加载器 |
| **过渡与编排** | 顶级页面切换一律 `150ms Fade`（禁全屏滑移）；中等列表渐短错峰、大列表禁错峰 | 严禁高频闪烁；动效聚焦当前操作区；配合 ARIA live regions 与 `prefers-reduced-motion` |

---

## 5. 快速接入与标志性视觉配方 `[Web 适配建议]`

1. 在入口样式最顶部引入 `resources/tokens.css`，页面根节点默认生效 Light Mode；通过 `<html data-theme="dark">` 或 `.f2-theme-dark` 一键切换至完整 Dark Mode。
2. 所有组件样式**只消费 `--f2-*` 令牌**，严禁散落硬编码色值与脱离 4px 阶梯的随意像素值。
3. 下方片段浓缩了 Fluent 2 最具辨识度的四项视觉签名（浅中性聚焦卡片、底部 2px 品牌焦点输入框、左侧 3px 品牌导航条、`2px` 键盘焦点外描边）；完整组件配方见 `references/components.md`：

```css
/* Fluent 2 四项标志性视觉签名速览（依赖 resources/tokens.css） */
body {
  margin: 0;
  background: var(--f2-color-neutral-bg-2);      /* 浅暖画布 #FAFAFA / Dark #1F1F1F */
  color: var(--f2-color-neutral-fg-1);
  font-family: var(--f2-font-sans);
  font-size: var(--f2-font-size-body-1);         /* 14px */
  line-height: var(--f2-line-height-body-1);     /* 20px */
}

/* 1. 浅中性聚焦卡片：纯白面 + 8px 圆角 + 1px 描边 + $shadow4 */
.f2-card {
  padding: var(--f2-space-v-l) var(--f2-space-h-l);
  background: var(--f2-color-neutral-bg-1);
  border: var(--f2-stroke-thin) solid var(--f2-color-neutral-stroke-2);
  border-radius: var(--f2-radius-lg);
  box-shadow: var(--f2-shadow-4);
}

/* 2. 输入框底部加强边 + 聚焦展开 2px 品牌底条 */
.f2-input {
  min-height: 32px;
  padding: 0 var(--f2-space-h-m-nudge);
  background: var(--f2-color-neutral-bg-1);
  border: var(--f2-stroke-thin) solid var(--f2-color-neutral-stroke-1);
  border-bottom-color: var(--f2-color-neutral-stroke-accessible);
  border-radius: var(--f2-radius-md);
}
.f2-input:focus-within {
  border-bottom: var(--f2-stroke-thick) solid var(--f2-color-compound-brand-stroke);
}

/* 3. 侧栏导航激活态：白底微抬升 + 左侧 3px 圆角品牌竖条 */
.f2-nav-item[aria-current="page"] {
  position: relative;
  background: var(--f2-color-neutral-bg-1);
  font-weight: var(--f2-font-weight-body-1-strong);
  box-shadow: var(--f2-shadow-2);
}
.f2-nav-item[aria-current="page"]::before {
  content: "";
  position: absolute;
  left: 0;
  top: 8px;
  bottom: 8px;
  width: var(--f2-stroke-thicker);
  border-radius: var(--f2-radius-pill);
  background: var(--f2-color-compound-brand-stroke);
}

/* 4. 键盘焦点不改底色，仅叠加 2px 高对比外描边 */
:where(button, a, input, [tabindex]):focus-visible {
  outline: var(--f2-stroke-thick) solid var(--f2-color-stroke-focus-2);
  outline-offset: 2px;
}
```

### 页面架构选型速查（完整宽/窄屏线框见 `references/page-patterns.md`）

| 页面类型 | 推荐网格与分区 | 窄屏（`< 640px`）核心响应技法 | 关键组件与材质组合 |
|---|---|---|---|
| **团队协作枢纽工作台** | 12 列 `Column Grid`（主 8 + 副 4） | `Show/hide` 裁剪头像/日期/摘要 + 右栏 `Reposition` | Side Nav (`bg-3`) + Command Bar + `$shadow4` Cards |
| **列表-详情收件箱 / 任务台** | `Hybrid` 三段/双栏并排 | `Re-architect` 拆为列表 → 详情单层钻取 | 3px 未读竖条 + 固定槽 Persona + `150ms Fade` |
| **企业数据表格与批量管理** | 12 列流式表格 + 右侧抽屉 | 次要列 `Show/hide` + 全宽编辑 Drawer | 上下文 Command Bar + `44px` DataGrid + `$shadow28` Drawer |
| **文档与知识阅读页** | `Manuscript Grid`（`680–760px`） | 目录侧轨收拢为顶部 `Acrylic` 折叠条 | Sticky TOC + `MessageBar` + `Resize` 对称留白 |
| **设置与多分区表单页** | 垂直 `TabList` + 分组卡片表单 | 垂直 Tab 转水平可滚 TabList + 按钮 `≥ 44px` | `bg-2` 底托 + `bg-1` 卡片分组 + 非阻断 `Toast` |

---

## 6. 去 AI 感与风格保真核心审查清单

交付或代码评审前，必须逐项检查以下 8 条高频失真点：

| 维度 | 常见“AI 模板感”失真 | Fluent 2 精确修正方案 |
|---|---|---|
| **色彩克制** | 整条顶栏、侧栏或大卡片铺满高饱和蓝/紫，稀释层级 | 品牌色仅给唯一主 CTA 与激活指示条；用 `#FFFFFF / #FAFAFA / #F5F5F5` 浅中性明度差聚焦主工作区 |
| **交互与 Focus** | `outline: none` 抹掉键盘焦点，或把 Focus 做成变底色 | Hover/Pressed 逐级变深；`:focus-visible` 保留原色并叠加 `2px` 高对比外描边 |
| **排印规范** | 按钮、导航、表头滥用全大写 `ALL CAPS` | 全部改回 Sentence case；正文 `14px/20px`，小标题 `16px/22px 600`，数值列开启 `tabular-nums` |
| **圆角与去圆角** | 所有控件全写 `12px`/全胶囊大圆角；SplitButton 接缝留三角缺口 | 按钮/输入 `4px`、小徽章 `2px`、卡片 `8px`、弹窗 `12px`；贴屏边缘与拼接缝强制 `0px` |
| **标志组件细节** | 输入框平庸四边灰框配发光外阴影；导航选中靠整块重色块涂底 | 输入框用底部加强边 + 聚焦展开 `2px` 品牌底条；导航/Tab 选中用左侧/底部 `3px` 品牌圆角竖/横条 |
| **阴影与材质** | 静态卡片滥用 `32px` 重黑影；彩色面套灰黑影；`Smoke` 暗色发白 | 静态卡限 `--f2-shadow-4` + `1px` 描边；`--f2-shadow-64` 仅给弹窗；彩色面用 `--f2-shadow-*-brand`；`Smoke` 恒定半透明黑 |
| **布局与响应** | 列表图标不对齐；`< 640px` 把大屏所有元数据硬塞进高耸卡片 | 图标定槽居中、文字齐左；`< 640px` 启用 `Show/hide` 隐藏头像/日期/摘要，宽窄屏列表-详情启用 `Re-architect` |
| **动效与无障碍** | 顶层切换全屏横飞；百条列表慢速逐条错峰；缺无动效模式 | 顶层切换改 `150ms Fade`；大列表整体同步入场；确保 `prefers-reduced-motion: reduce` 与 `aria-live` 到位 |

---

## 7. 官方权威来源

- [Microsoft Fluent 2 · Color](https://fluent2.microsoft.design/color) — Neutral/Shared/Brand 三色板、交互状态明暗规则与无障碍对比度
- [Microsoft Fluent 2 · Typography](https://fluent2.microsoft.design/typography) — Segoe UI / Variable、五端官方 Type Ramp 与 Sentence case 规范
- [Microsoft Fluent 2 · Layout](https://fluent2.microsoft.design/layout) — Global 4px Spacing Ramp、4 类网格、6 档断点与 5 种响应式技法
- [Microsoft Fluent 2 · Shapes](https://fluent2.microsoft.design/shapes) & [Elevation](https://fluent2.microsoft.design/elevation) & [Materials](https://fluent2.microsoft.design/materials) — 4 种形态、`0–12px` 圆角、Stroke、双层阴影与亮度公式、Acrylic/Mica/Smoke
- [Microsoft Fluent 2 · Motion](https://fluent2.microsoft.design/motion) — 四大原则、四类过渡、Staggering 编排与无障碍动效
- [Fluent UI React v9 Documentation](https://react.fluentui.dev/) — `@fluentui/react-components` 与 `@fluentui/tokens` 官方 Web 主题与组件规范

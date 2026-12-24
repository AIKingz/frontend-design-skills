---
name: carbon-spacing
description: IBM Carbon Design System (v11) 全栈独立前端设计系统技能。完整覆盖四套官方明暗主题与无阴影 Layering Model、IBM Plex 数学方程字阶与 Productive/Expressive 双字集、0px 锐角工程几何、2x Grid 16 列与三类 Gutter 混搭、13 级 Spacing 令牌、核心组件视觉解剖、Productive/Expressive 动效体系及 5 类企业页面线框配方。用于按 IBM Carbon 规范设计、实现或审查冷峻精密、高信息密度的企业级 Web 页面。
---

# IBM Carbon Design System (v11) · 独立前端设计包

> **依据标注**：`[官方明文]`（IBM Carbon v11 官方文档与 `@carbon/*` 包直接规定）、`[示例归纳]`（从官方组件范例与主题色板提炼）、`[Web 适配建议]`（在通用 Web 前端及中文场景落地时的工程建议）。

---

## 1. 触发条件、美学灵魂与单体系独占约束

- **何时启用**：用户指定 **IBM Carbon / IBM Design Language** 风格，项目使用 `@carbon/react` 或 Carbon Web Components，或希望构建**冷峻精密、瑞士国际主义网格秩序、零装饰噪音、高信息密度与极高工程专业度**的企业级 Web 应用。
- **核心适配场景**：云资源与集群控制台、安全态势与运维监控系统、高密度企业服务目录（Catalog）、复杂多步骤配置表单、审计数据明细与技术文档站。
- **美学灵魂（一句话）**：**`0px` 锐角工程几何 + 无阴影中性灰阶分层 + 唯一理性蓝主动作 (`#0F62FE`) + 严丝合缝的 2x 瑞士网格**——摒弃柔光装饰与阴影堆叠，靠数学比例、贯穿全屏的垂直 Key Lines、黑白灰与 Core Blue 的高对比张力、以及干脆隐形的机械-人性双轨动效塑造极致工业高级感。
- **单体系独占约束（防设计冲撞）**：启用本技能后，整页的色彩、字阶、造型、分层、栅格、组件解剖与动效必须**100% 且唯一遵循 IBM Carbon v11 体系**；严禁混用其他设计系统的视觉规则，严禁出现大圆角卡片、柔和扩散阴影、霓虹渐变或无语义装饰色块。

---

## 2. 按需阅读路由表（设计包资产导航）

> 本 `SKILL.md` 提供总纲、核心原则与高频决策速查；执行主题实现、组件编码、栅格搭建或整页线框规划时，**按需直接读取下表对应文件**，切勿臆造色值、尺寸或曲线参数。

| 目标任务 / 查阅需求 | 必读文件 | 核心内容摘要 |
|---|---|---|
| **直接引入 CSS 变量 / 搭建四套主题** | [resources/tokens.css](resources/tokens.css) | 生产级 `--cds-*` 完整变量表：White / Gray 10 / Gray 90 / Gray 100 全量色板、17 级字阶、13 级 Spacing、2x Grid 断点、6 条贝塞尔曲线、6 档 Duration 与 DataViz 14 色 |
| **核对主题分层、交互色阶、对比度与排印** | [references/color-typography.md](references/color-typography.md) | 4 主题 Layering Model 细则、High Contrast Moments、5 交互态精确步进、IBM 12 级对比度步数表、Support/DataViz 色板、17 级方程字阶、`-01/-02` 双字集与中文适配 |
| **实现或审查具体 Carbon v11 组件** | [references/components.md](references/components.md) | Buttons、UI Shell（Header/SideNav/Right Panel）、Text Input/Dropdown/Select、Data Table（5 行高 + Batch Action 蓝条）、Tile、Tabs、Modal/Side Panel、Notifications、Tag、Structured List、Loading/Skeleton 解剖与 CSS 配方 |
| **搭建 2x Grid、混搭 Gutter、控距与动效** | [references/layout-motion.md](references/layout-motion.md) | 8px Mini-unit、Fluid/Fixed/Hybrid 盒行为、5 档断点、Wide/Narrow/Condensed + CSS `subgrid` 代码、Grid Influencers、3 Style Models、6 长宽比、13 级 Spacing 与断点跳档、6 条动效曲线与评估清单 |
| **规划整页架构、宽窄屏线框与混搭配方** | [references/page-patterns.md](references/page-patterns.md) | 5 类企业典型页面（云监控控制台 / 高密度服务目录 / 多步骤配置表单 / 数据明细+侧滑抽屉 / 技术文档页）的宽窄屏线框、层色分配与 Gutter 混搭配方 |

---

## 3. 五大核心设计思想

1. **中性灰主导、核心蓝聚焦、绝无多余色彩装饰** `[官方明文]`
   - 默认界面骨架完全靠中性灰微差区隔，**Core Blue（Blue 60 `#0F62FE`）专职主操作与链接**；
   - 其余色相严格收敛至 Support 告警色与 Data Visualization 14 色分类序列（且图表须按官方 1→14 序号取色）。
2. **零投影 Layering Model 替代阴影堆叠** `[官方明文]`
   - 静态卡片、面板、磁贴严禁加 `box-shadow`（仅下拉菜单/日期选择器等脱离层浮层允许克制微阴影）；
   - 浅色主题（White / Gray 10）严格在 **`#FFFFFF ↔ #F4F4F4` 间交替并禁用中间灰（Midtones）**；
   - 深色主题（Gray 90 / Gray 100）每叠加一层**提亮 1 档**，禁止出现比父背景更暗的静置组件。
3. **IBM Plex 数学方程字阶与 Productive / Expressive 双字集** `[官方明文]`
   - 全站 17 级字号由单一方程 $X_n = X_{n-1} + (\lfloor(n-2)/4\rfloor + 1)\times 2$（$y_0 = 12\text{px}$）生成；
   - 后台产品用固定字号的 `Productive (-01)`（正文 `14px`）保持紧凑专注，文档与门户用响应式 `Expressive (-02)`（正文 `16px`）拉开阅读张力。
4. **0px 锐角建筑感 + 2x Grid 16 列与三类 Gutter 混搭** `[官方明文]`
   - 容器、按钮、输入框、表格、弹窗统一 **`border-radius: 0px`**（仅 Tag / Toggle 保留圆弧）；
   - 以 `8px` Mini-unit 构筑 16 列网格，通过 CSS `subgrid` 混搭 `Wide (32px)` / `Narrow (16px 仅外壳外挂)` / `Condensed (1px 必配 $border-subtle)`，确保文字永不入槽并共享垂直 Key Line。
5. **Productive（高效隐形）与 Expressive（关键节拍）双轨动效** `[官方明文]`
   - 日常微交互追求“不被普通用户察觉”的极致干脆（`70–150ms`），仅在页面转场、重要系统通知等节拍点使用 `Expressive` 曲线；
   - 侧滑面板（Side Panel）收起停靠屏幕外缘待命，**特例改用 `Standard` 曲线而非 `Exit`**。

---

## 4. 关键速查决策表

### 4.1 四套官方主题与无阴影分层 `[官方明文]`（详册见 `references/color-typography.md`）
| 主题 | 属性选择器 | `$background` | `$layer-01` | `$layer-02` | `$layer-03` | `$field-01` | `$focus` | 适用基调 |
|---|---|---|---|---|---|---|---|---|
| **White（默认）** | `:root` / `white` | `#FFFFFF` | `#F4F4F4` | `#FFFFFF` | `#F4F4F4` | `#F4F4F4` | `#0F62FE` | 极简清透、文档与通用后台 |
| **Gray 10 (`g10`)** | `g10` | `#F4F4F4` | `#FFFFFF` | `#F4F4F4` | `#FFFFFF` | `#FFFFFF` | `#0F62FE` | 磁贴/目录分块清晰的控制台 |
| **Gray 90 (`g90`)** | `g90` | `#262626` | `#393939` | `#525252` | `#6F6F6F` | `#393939` | `#FFFFFF` | 长时间盯屏的开发/运维后台 |
| **Gray 100 (`g100`)** | `g100` / `dark` | `#161616` | `#262626` | `#393939` | `#525252` | `#262626` | `#FFFFFF` | 极致对比、安全态势与大屏 |

- **交互态精确步进 `[官方明文]`**：浅色区间（Gray 60–White）变暗、深色区间（Black–Gray 70）变亮——**Hover 专属半档**（如 `#F4F4F4 → #E8E8E8`、`#0F62FE → #0353E9`）且次要文字同步升至主色；**Selected 整 1 档**；**Active 整 2 档**（如 Blue 60 → Blue 80 `#002D9C`）；**Focus 为 2px 硬朗方框**（必要时加 1px `$focus-inset` 保障 ≥ `3:1`）；**Disabled 一律转入 Gray 家族**。
- **高对比瞬间 `[官方明文]`**：浅色页面顶部默认叠加 Gray 100 (`#161616`) 的 `48px` `UI Shell Header`；Tooltip 使用 `$background-inverse`。

#### Support 告警色与 Data Visualization 速查 `[官方明文 + 示例归纳]`
| 语义角色 | White / Gray 10（浅色主题） | Gray 90 / Gray 100（深色主题） | 典型使用边界 |
|---|---|---|---|
| **Error (`$support-error`)** | Red 60 (`#DA1E28`) | Red 50 (`#FA4D56`) | 表单校验失败、阻断告警、Danger 按钮 |
| **Warning (`$support-warning`)** | Yellow 30 (`#F1C21B`) | Yellow 30 (`#F1C21B`) | 常规预警与风险提示（数据严重预警用 Orange `#FF832B`） |
| **Success (`$support-success`)** | Green 50 (`#24A148`) | Green 40 (`#42BE65`) | 运行健康、部署就绪、提交成功 |
| **Info (`$support-info`)** | Blue 70 (`#0043CE`) | Blue 50 (`#4589FF`) | 信息通知竖条与提示图标 |
| **DataViz 14 色 Categorical** | 按 1→14 严格顺序取色：`#6929C4 → #1192E8 → #005D5D → #9F1853 → #FA4D56 ...` | 完整 14 色变量见 `resources/tokens.css` | 严禁打乱序号或用低对比灰块充当主序列 |

### 4.2 IBM Plex 方程字阶与排印速查 `[官方明文]`（详册见 `references/color-typography.md`）
| 维度 | 核心规则与关键数值 | 落地红线 |
|---|---|---|
| **17 级字阶** | `12 / 14 / 16 / 18 / 20 / 24 / 28 / 32 / 36 / 42 / 48 / 54 / 60 / 68 / 76 / 84 / 92px` | 仅用 `Light 300 / Regular 400 / Semibold 600`；`Semibold` 禁用于长段落；数据/代码用 `IBM Plex Mono` |
| **双字集分工** | 后台用 **`Productive (-01)`**（正文 `14px/20px` + 固定标题）；文档/门户用 **`Expressive (-02)`**（正文 `16px/24px` + 响应式 `fluid-heading`） | 禁止把 Expressive 超大标题塞入后台操作页；正文保持中性灰，蓝色仅给链接与主按钮 |
| **对比度红线** | `< 24px` 小字 ≥ `4.5:1`（12 级色板至少跨 4–6 步）；`≥ 24px` 大字与图表 ≥ `3:1` | White 配正文最浅到 Gray 60；Gray 100 配正文最暗到 Gray 50；中文 `14px` 正文行高建议放宽至 `22px` `[Web 适配建议]` |

### 4.3 高频组件尺寸与 0px 锐角造型速查 `[官方明文 + 示例归纳]`（详册见 `references/components.md`）
| 组件 | 关键尺寸与默认档 | Carbon 标志性视觉签名 |
|---|---|---|
| **Buttons** | `xs 24` / `sm 32` / `md 40` / **`lg 48`（默认）** / `xl 64` / `2xl 80px` | `0px` 直角；Primary `#0F62FE` / Secondary 浅 `#393939` 暗 `#6F6F6F`；大按钮文字**左下对齐** + 右侧预留留白 |
| **UI Shell** | 顶栏高 **`48px`**；Left Nav 宽 **`256px`**；Right Panel 宽 **`256px`** | 高对比 `#161616` 深黑顶栏；左侧导航激活项配左缘 `3px #0F62FE` 竖线 + `$layer-selected-01` |
| **Text Input / Select** | `sm 32` / **`md 40`（默认）** / `lg 48px` | `$field-01` 底色 + 底边 `1px $border-strong`（无四周粗框）；Focus 亮起四周 `2px $focus`；**强制放 `Wide 32px` 槽** |
| **Data Table** | `xs 24` / `sm 32` / **`md 40`（默认）** / `lg 48` / `xl 64px`（双行） | `<thead>` 与分页条高度与行高严格联动；勾选行时顶部覆盖 `#0F62FE` **Batch Action 蓝条** |
| **Modal / Side Panel** | Modal 宽 `xs/sm/md/lg`；Side Panel 作 Grid Influencer 压减列数 | `0px` 直角；底部采用 **50/50 贴边 `64px (xl)` 直角双按钮**（零外边距留缝） |
| **Notifications / Tabs / Tile** | Line Tabs `40px` / Contained `32/40/48px`；Tag `18/24/32px` | Inline/Toast 通知配**左侧 `3px` 语义竖条**；Tile 零阴影，Condensed 模式下强制 `1px $border-subtle` |

### 4.4 2x Grid 16 列、三类 Gutter 混搭与 13 级 Spacing `[官方明文]`（详册见 `references/layout-motion.md`）
| 断点 | 阈值 (`px / rem`) | 列数 | 单列占比 | 固定 Padding | 外侧 Margin | 超 `1584px` Style Models |
|---|---|---|---|---|---|---|
| **`sm`** | `320px / 20rem` | `4` | `25%` | `16px` | `0px` | **`Editorial`**：居中限宽 `1584px` |
| **`md`** | `672px / 42rem` | `8` | `12.5%` | `16px` | `16px` | **`Product & Docs`**：配 Left-Nav 左对齐限宽 `1584px` |
| **`lg`** | `1056px / 66rem` | `16` | `6.25%` | `16px` | `16px` | **`High-density`**：全宽铺开并按 `+2` 列递增 |
| **`xlg`** | `1312px / 82rem` | `16` | `6.25%` | `16px` | `16px` | **6 种官方长宽比**：`1:1` · `2:1` · `2:3` · `3:2` · `4:3` · `16:9` |
| **`max`** | `1584px / 99rem` | `16` | `6.25%` | `16px` | `24px` | **Fixed Sizing Scale**：`8 / 16 / 24 / 32 / 48 / 64 / 80px` |

- **13 级非响应式 Spacing Scale `[官方明文]`**：`$spacing-01 (2px)` · `-02 (4px)` · `-03 (8px, 1 mini-unit)` · `-04 (12px)` · `-05 (16px, 标准 Padding)` · `-06 (24px)` · `-07 (32px, Wide Gutter)` · `-08 (40px)` · `-09 (48px, Header 高)` · `-10 (64px)` · `-11 (80px)` · `-12 (96px)` · `-13 (160px)`。
- **三类 Gutter 混搭与控距铁律 `[官方明文]`**：
  - **`Wide (32px)`**：**所有带标签表单（Text Input / Dropdown / Select）强制使用**，容器不外挂；
  - **`Narrow (16px)`**：产品常规区块首选，允许**仅容器外壳**外挂 `16px` 使内外文字齐列，**严禁文字入槽**；
  - **`Condensed (1px)`**：仪表盘与资源磁贴矩阵专用，**必须配 `1px solid $border-subtle` 描边**；
  - **零子边距与断点跳档**：同级间距交父容器 `Stack`（`gap`）管理，子组件不写 `margin`；小屏在媒体查询中显式切换更小 `$spacing-*` token。

### 4.5 Productive & Expressive 动效速查 `[官方明文]`（详册见 `references/layout-motion.md`）
| 曲线用途 | Productive（常规高效任务，默认） | Expressive（关键节拍 / Toast / 转场） | 6 档 Duration 令牌 |
|---|---|---|---|
| **Standard（全程可见 / 侧栏收起）** | `cubic-bezier(0.2, 0, 0.38, 0.9)` | `cubic-bezier(0.4, 0.14, 0.3, 1)` | `fast-01`: `70ms`（按钮/开关）· `fast-02`: `110ms`（淡入淡出） |
| **Entrance（进入视口）** | `cubic-bezier(0, 0, 0.38, 0.9)` | `cubic-bezier(0, 0, 0.3, 1)` | `moderate-01`: `150ms`（小展开）· `moderate-02`: `240ms`（常规展开/Toast） |
| **Exit（永久离开视口）** | `cubic-bezier(0.2, 0, 1, 0.9)` | `cubic-bezier(0.4, 0.14, 1, 1)` | `slow-01`: `400ms`（大展开/侧栏）· `slow-02`: `700ms`（全屏背景压暗） |

---

## 5. 条件 → 做法快速决策指南与页面模式速选

### 5.1 高频条件决策（生成与审查速判） `[官方明文]`
- **条件**：浅色页面需要嵌套卡片或下拉面板 → **做法**：严禁加阴影或中间灰，White 主题按 `#FFFFFF → #F4F4F4 → #FFFFFF` 交替，Gray 10 主题按 `#F4F4F4 → #FFFFFF → #F4F4F4` 交替。
- **条件**：深色页面（Gray 90 / Gray 100）需要叠加容器 → **做法**：每叠加一层固定提亮 1 档（如 `#161616 → #262626 → #393939 → #525252`），严禁出现比父背景更暗的静置组件。
- **条件**：界面同时包含监控磁贴、筛选表单与数据表 → **做法**：使用 CSS `subgrid` 混搭三类 Gutter——KPI 磁贴用 `Condensed (1px)` + `1px $border-subtle`，**带标签表单强制 `Wide (32px)`**，数据表用 `Narrow (16px)`（仅容器外壳左挂 `16px`，文字严禁入槽）。
- **条件**：跨断点缩放页面边距与区块间距 → **做法**：Spacing Token 本身非响应式，须在断点媒体查询中显式跳档切换 token（如 `$spacing-07 → $spacing-05`），同级子元素零外边距交父 `Stack`（`gap`）统一控制。
- **条件**：视口超过 `max (1584px)` 断点 → **做法**：营销/低密度页用 `Editorial`（居中限宽），控制台与技术文档用 `Product & Docs`（配左导左对齐限宽），服务目录与监控大屏用 `High-density`（全宽铺开并按 `+2` 列扩展）。
- **条件**：编排按钮微交互与侧滑抽屉动效 → **做法**：按钮/开关用 `70–110ms` + Productive Standard；Toast 通知用 `240ms` + Expressive Entrance/Exit；**Slide-in Side Panel 收起特例用 Standard 曲线**而非 Exit。

### 5.2 五类典型页面模式速选表 `[示例归纳]`（完整线框见 `references/page-patterns.md`）
| 页面模式 | 推荐主题与 Style Model | Gutter 混搭配方 | 标志性 Carbon 组件组合 |
|---|---|---|---|
| **1. 云资源监控与运维控制台** | White / Gray 100 · `Product & Docs` | Condensed (KPI) + Wide (表单) + Narrow (表格) | 48px 黑壳 Header + 256px Left-Nav + 4 联 KPI 磁贴 + Data Table + Mono 实时日志 |
| **2. 高密度服务目录与筛选页** | Gray 10 (`g10`) · `High-density` | Narrow / Fixed 基准矩阵（超 1584px `+2` 列） | 256px 左侧筛选栏 + Search + Dismissible Tag + 3:2 / 4:3 Clickable Tile |
| **3. 复杂多步骤配置表单页** | White · `Product & Docs` | **全表单强制 `Wide (32px)`** | Progress Indicator + Inline Notification (3px 竖条) + `$field-01` 输入框 + Sticky 摘要 |
| **4. 企业数据明细与侧滑详情页** | White / Gray 90 · `Product & Docs` | Narrow 表格 + Slide-in 压缩网格列数 | Data Table (`md 40px`) + `#0F62FE` Batch Action 蓝条 + Slide-in Side Panel + 50/50 64px 按钮 |
| **5. 技术文档与架构指南页** | White · `Product & Docs`（左对齐限宽） | Wide (32px) 主文列 + 右侧 Sticky TOC | `Expressive (-02)` 响应式标题与 `16px/24px` 正文 + `#F4F4F4` Code Snippet + Structured List |

---

## 6. 快速接入与主题切换示例 `[Web 适配建议]`

```html
<!-- 1. 引入独立设计包的生产级 CSS 变量文件（全部严格使用 --cds-* 命名空间） -->
<link rel="stylesheet" href="./resources/tokens.css" />

<!-- 2. 在根节点或局部高对比区声明主题：white | g10 | g90 | g100 -->
<body data-carbon-theme="white">
  <!-- 内联高对比黑壳顶栏（48px, Gray 100） -->
  <header class="cds-header" data-carbon-theme="g100">...</header>
  <!-- 主画布自动跟随 body 主题的 --cds-background 与 --cds-layer-01/02/03 -->
  <main class="cds-grid">...</main>
</body>
```

- **命名空间与无障碍约定 `[Web 适配建议]`**：所有自定义变量严格沿用 `--cds-*` 前缀，禁止硬编码裸色值；[resources/tokens.css](resources/tokens.css) 已内置 `@media (prefers-reduced-motion: reduce)` 降级覆盖，将 6 档 Duration 统一归零以保障运动敏感用户无障碍访问。
- **局部内联主题切换 `[官方明文]`**：可在任意子容器（如黑壳 Header、深色预览区或反色 Tooltip）上挂载 `data-carbon-theme="g100"` 局部覆盖 `--cds-*` 令牌，无需重写组件样式。

---

## 7. 去 AI 感核心审查清单（交付前逐项核验）

| 维度 | 必须达成的 Carbon 标准 | 典型 AI 感违规症状 | 修正动作 |
|---|---|---|---|
| **色彩与分层** | 零静态阴影 + 浅色 `#FFFFFF ↔ #F4F4F4` 交替 / 深色逐层提亮 + 唯一蓝动作 `#0F62FE` | 给卡片加柔光阴影；浅色底用中间灰（Gray 30–50）；整页充斥多彩装饰块 | 清除静态 `box-shadow`；回归四套官方主题 `$layer-01/02/03`；动作色锁定 `#0F62FE` |
| **交互与焦点** | Hover 半档 / Selected 1 档 / Active 2 档 + 全控件 `2px solid --cds-focus` 直角框 | Hover 变色过于跳跃；缺少键盘焦点框或使用模糊光晕焦点环 | 使用 `--cds-layer-hover-*` 与 `--cds-button-*-hover/active`；实色按钮加 `1px --cds-focus-inset` |
| **排印与字重** | IBM Plex + 后台用 `Productive (-01)` + 仅用 `300/400/600` + 数据等宽 | 控制台塞入 `56px Bold` 大字；长段正文用 `Bold 700`；表格数字错位 | 后台正文锁 `14px`、`Semibold 600` 仅给区段头；指标/日志/ID 用 `IBM Plex Mono` + `tabular-nums` |
| **0px 锐角与组件** | 按钮/输入框/磁贴/表格/弹窗全部 `0px` 直角；输入框浅灰底 + 底边 `1px $border-strong` | 默认写了 `border-radius: 8px / 12px`；输入框四周画粗框；Modal 底部两颗小圆钮 | 圆角归零（仅 Tag/Toggle 例外）；输入框改底边强线；Modal 底部改 `50/50` 贴边 `64px` 直角双按钮 |
| **栅格与槽宽** | 16 列 2x Grid + 表单强制 `Wide 32px` + 文字永不落入 Padding/Gutter | 带标签输入框塞进 `16px/1px` 槽；Tab 或正文外挂列槽；Condensed 磁贴漏边框 | 表单切 `Wide 32px`；`Narrow` 仅外壳外挂 `16px`；`Condensed` 磁贴必加 `1px --cds-border-subtle-01` |
| **间距与动效** | 父级 `Stack` 控距（子零外边距）+ 断点显式跳档 + Productive `70–150ms` 隐形动效 | 子组件硬写 `margin-bottom`；按钮动画拖沓 `300ms+` 或带回弹；Side Panel 用 Exit | 清空子 `margin` 交 `gap` 管；微交互缩至 `70–150ms` + Productive 曲线；Side Panel 收起切 `Standard` |

---

## 8. 官方一手来源
- [IBM Carbon · Color](https://www.carbondesignsystem.com/building-blocks/foundations/color/overview) & [Themes](https://www.carbondesignsystem.com/building-blocks/foundations/themes/overview)（四套主题、Layering Model、5 交互状态步进法则、12 级对比度步数表）
- [IBM Carbon · Typography](https://www.carbondesignsystem.com/building-blocks/foundations/typography/overview)（IBM Plex 家族、数学方程 17 级字阶、Productive & Expressive 双字集）
- [IBM Carbon · 2x Grid Overview](https://www.carbondesignsystem.com/building-blocks/foundations/2x-grid/overview) & [Guidelines](https://www.carbondesignsystem.com/building-blocks/foundations/2x-grid/guidelines)（8px Mini-unit、5 档断点、Wide/Narrow/Condensed 混搭、Grid Influencers、3 Style Models、长宽比）
- [IBM Carbon · Spacing](https://www.carbondesignsystem.com/building-blocks/foundations/spacing/overview)（13 级非响应式 Spacing Scale、`Stack`、空间层级与留白）
- [IBM Carbon · Motion](https://www.carbondesignsystem.com/building-blocks/foundations/motion/overview)（Productive/Expressive 6 条贝塞尔曲线、6 档 Duration 令牌与无障碍降级）
- [IBM Carbon · Components](https://www.carbondesignsystem.com/components/overview/) & [Data Visualization](https://www.carbondesignsystem.com/data-visualization/color-palettes/)（Button、UI Shell、Text Input、Data Table、Tile、Tabs、Modal、Notification、Tag、Structured List 与 14 色分类色板）

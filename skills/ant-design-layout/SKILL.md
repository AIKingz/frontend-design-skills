---
name: ant-design-layout
description: 按 Ant Design (AntD v5/v6) 完整官方规范设计、实现或审查企业级中后台 Web 界面，覆盖“自然、确定性、意义感、生长性”价值观、HSB 120 色自然色板与透明度墨色、14px 五声音阶排印、6px 基准圆角与三阶投影、1440px 24 列固定水槽栅格（蓝红双 8 倍尺度 + 冒号/小数右对齐）、高频组件与自然高效动效。适用于明确指定 Ant Design 或构建蚂蚁中后台理性秩序风格的前端页面。
---

# Ant Design (AntD v5/v6) · 独立前端设计技能总纲

> **依据标注**：`[官方明文]`（Ant Design 官方规范 `ant.design/docs/spec/*` 及组件文档，含 v5/v6 Design Tokens）、`[示例归纳]`（从官方双数列组合图、默认/暗黑主题算法与组件规范提炼）、`[Web 适配建议]`（通用 Web / 非 `antd` 工程复刻时的 CSS 实施建议）。

---

## 1. 触发条件、美学灵魂与单体系独占约束

- **何时启用**：用户明确要求按 **Ant Design (AntD) / 蚂蚁中后台风格** 设计、实现或审查前端页面，或需要构建**理性秩序、低认知熵、高录单与数据对比效率**的桌面优先 Web 管理系统（金融 / 电商 / 政务 / ERP / CRM 后台、复杂表单流程、多维数据列表、审批详情与运营工作台）。
- **原规范适用范围**：桌面优先 Web 应用，统一以 **`1440px`** 为设计画板，覆盖 `1920 / 1440 / 1366 / 1280` 主流桌面屏，并沿 `xs–xxxl` 断点响应至 `< 576px` 移动端。
- **美学灵魂（一句话）**：**浅灰画布 `#F5F5F5` 衬纯白业务模块 `#FFFFFF` + 拂晓蓝 `#1677FF` 理性引导 + `6px/8px` 温和圆角 + `14px/22px` 五声音阶排印与冒号/数字精准对齐**——在“自然、确定性、意义感、生长性”价值观下，用可推演的数学模度与高度克制的色彩，把复杂企业业务整理得井然有序、高效耐看。
- **单体系独占约束（防设计冲撞）**：
  - 启用本技能后，整页的色彩、字阶、圆角、阴影、24 栅格、组件样式与动效必须**全部且唯一**遵循 Ant Design 体系；
  - 严禁在同一页面混入其他设计体系的风格特征（如全胶囊按钮、零圆角粗黑框、重拟物浮雕阴影、毛玻璃导航或高饱和装饰渐变）；
  - 全站自定义 CSS Variables 严格限定使用 `--ant-*` 命名空间（完整生产级定义见 [`resources/tokens.css`](resources/tokens.css)）。

---

## 2. 核心设计思想与四大价值观 `[官方明文]`

1. **自然（Natural）**：吸收自然界光影变化与物理运动规律（HSB 120 色自然色板、按钮落叶水波纹反馈），降低视觉与行为认知成本。
2. **确定性（Certain）**：追求高确定性与低协作熵——规则面向对象、模块可复用、视觉极度克制（“完美不是无以复加，而是无可删减”）。
3. **意义感（Meaningful）**：界面是完成用户工作使命的媒介而非炫技舞台；聚焦目标拆解，给予及时且成比例的反馈，不打断心流。
4. **生长性（Growing）**：以发展眼光规划信息架构与功能可发现性，支撑企业系统从简到繁演进，实现用户与系统共同成长。
5. **勒·柯布西耶理性秩序**：以 `8px` 原子模度、`24` 列固定水槽栅格、`y = 8 + 8n` 亲密性间距与蓝红双 8 倍常用数列，建立跨团队高确定性的空间美感。

---

## 3. 关键速查决策表

### 3.1 色彩与明暗主题（HSB 120 色 + 透明墨色）`[官方明文]` + `[示例归纳]`
- **品牌第 6 档推演法则**：12 色系 × 10 阶（120 色）中取**第 6 档**作主色；拂晓蓝完整 10 阶：
  `#E6F4FF (1) → #BAE0FF (2) → #91CAFF (3) → #69B1FF (4) → #4096FF (5, Hover) → #1677FF (6, Primary) → #0958D9 (7, Active) → #003EB3 (8) → #002C8C (9) → #001D66 (10)`。
- **企业后台用色克制**：80%+ 面积归属中性色；单操作视野最多 **1 个 Primary 主按钮**；正文与标题对比度瞄准 **WCAG AAA `7:1+`**；数据可视化遵循 **AntV**“有效、清晰、准确、美”原则。

| 语义角色（Design Token） | Light Mode 默认值 | Dark Mode 映射 `[示例归纳]` | 典型使用场景 |
|---|---|---|---|
| `colorPrimary` / `Hover` / `Active` | `#1677FF` / `#4096FF` / `#0958D9` | `#1668DC` / `#3C89E8` / `#1554AD` | 主按钮、激活态、高亮指示、聚焦边框 |
| `colorPrimaryBg` | `#E6F4FF` | `#111A2C` | 浅色选中底、浅色菜单激活底、信息提示底 |
| `colorSuccess`（浅底 / 描边） | `#52C41A`（`#F6FFED` / `#B7EB8F`） | `#49AA19`（`#162312` / `#274916`） | 成功、审核通过、服务正常在线 |
| `colorWarning`（浅底 / 描边） | `#FAAD14`（`#FFFBE6` / `#FFE58F`） | `#D89614`（`#2B2111` / `#594214`） | 警告、待处理、临期与风险提示 |
| `colorError`（浅底 / 描边） | `#FF4D4F`（`#FFF2F0` / `#FFCCC7`） | `#DC4446`（`#2C1618` / `#5B2526`） | 错误、校验失败、驳回与高危删除 |
| `colorBgLayout` | `#F5F5F5` | `#000000` | **中后台底层工作区画布**（衬托白卡边界） |
| `colorBgContainer` | `#FFFFFF` | `#141414` | 业务卡片、表格、表单、输入框容器底 |
| `colorBgElevated` | `#FFFFFF` | `#1F1F1F` | 下拉菜单、Popover、Modal（暗色靠更亮表达抬升） |
| `siderBg` / `triggerBg`（深导） | `#001529` / `#002140` | `#001529` / `#002140` | 经典深海蓝黑侧栏（选中 `#1677FF` 色块） |
| `colorTextHeading` / `colorText` | `rgba(0, 0, 0, 0.88)` | `rgba(255, 255, 255, 0.85)` | 标题与核心正文（杜绝纯黑/纯白眩光） |
| `colorTextSecondary` | `rgba(0, 0, 0, 0.65)` | `rgba(255, 255, 255, 0.65)` | 表单标签、次级说明、卡片指标名 |
| `colorTextTertiary` / `Disabled` | `rgba(0, 0, 0, 0.45)` / `0.25` | `rgba(255, 255, 255, 0.45)` / `0.25` | 辅助时间戳、占位符、禁用文案 |
| `colorBorder` / `BorderSecondary` | `#D9D9D9` / `#F0F0F0` | `#424242` / `#303030` | 控件外框 / 卡片与表格内部分割线 |

### 3.2 字体排印与格式塔三大对齐（14px 五声音阶）`[官方明文]`
- **系统原生字体栈**：`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, 'Noto Sans', sans-serif`（数字列强制 `font-variant-numeric: tabular-nums`）。
- **50cm 视距基准与五声音阶**：确立 **`14px / 22px`** 主基准，10 级字阶为 `12/20 · 14/22 · 16/24 · 20/28 · 24/32 · 30/38 · 38/46 · 46/54 · 56/64 · 68/76`（px）。

| 排印维度 | 官方核心规则 | 严禁反模式 |
|---|---|---|
| **字阶数量** | 常规企业系统全页严格收敛在 **3–5 档**（如 `12 / 14 / 16 / 20 / 24px`） | 随意发明 `13 / 15 / 18 / 22px` 游离字号 |
| **字重纪律** | 常规仅用 **`Regular (400)` 与 `Medium (500)`**（英文加粗最多 `Semibold 600`） | 混用 4–5 种字重或大面积 Bold `700/800` |
| **文本对齐** | 标题与正文共享唯一左对齐视觉起点 | 标题与正文错落排布破坏连续视线 |
| **表单对齐** | 桌面水平表单标签**冒号右对齐**（收拢视线至中轴线）；窄屏 `<576px` 切顶置左对齐 | 桌面水平表单左对齐留下巨大空白沟壑 |
| **数值对齐** | 所有比较型数字保持**等小数位 + 右对齐 + `tabular-nums`**（表头同步右对齐） | 金额/比率左对齐或小数位数不统一 |

### 3.3 造型、圆角、控件高度与三阶投影 `[官方明文]` + `[示例归纳]`

| 维度 | 档位与官方数值 | 典型组件映射 |
|---|---|---|
| **圆角阶梯** | `2px (XS)` · `4px (SM)` · **`6px (基准)`** · `8px (LG)` | Checkbox/微标 · Tag/小按钮 · **默认按钮/输入框/下拉** · **Card/Modal/Popover** |
| **控件高度** | `24px (SM)` · **`32px (Middle 默认)`** · `40px (LG)` | 表格紧凑工具栏 · **中后台 90% 表单与按钮** · 登录/结果页主 CTA |
| **Layer 0 地面层** | 无阴影（`none`） | 静态卡片/表格：靠 `#F5F5F5` 画布 + `#FFFFFF` 白卡 + `1px #F0F0F0` 边框分离 |
| **Layer 1 微抬升** | `boxShadowTertiary`（极轻三层阴影） | 可悬停卡片（`hoverable`）交互态反馈 |
| **Layer 2 常规浮层** | `boxShadow`（`0 6px 16px` 三层柔和投影） | Dropdown、Select 面板、Popover、Tooltip |
| **Layer 3 强阻断层** | `boxShadowSecondary` + `rgba(0,0,0,0.45)` 遮罩 | Modal 居中确认框、Drawer 侧边抽屉 |

### 3.4 1440px 24 栅格、双数列、亲密性间距与动效 `[官方明文]`

| 维度 | 官方公式与核心数值 | 落地硬纪律 |
|---|---|---|
| **主骨架与导航** | Left-Right 侧栏 **`200 + 8n`**（默认 `200px` / 红数列 `208px` / 收起 `80px` 或 `0px`）；Top-Bottom 顶栏 **`48 + 8n`**（应用 `64/48px`、落地页 `80/56px`） | Top Nav 一级 **`2–7` 项且 `< 15` 字**；`Breadcrumb` ≤ 3–5 级能省则省；`Tabs` 四变体；横向 `Steps` `2 < n < 5` 步（`<12` 字） |
| **24 列固定水槽** | `Total Width = 24 × Column + 23 × Gutter`（23 个水槽 + 24 列，外缘无半水槽）；**固定 Gutter `(16 + 8n)px`**（常用 `16/24px`），视口缩放仅列宽伸缩 | 单行水平 **1–4 个 box**；产研交付 4 原则（标动态区、用偶数、交 Gutter/Column、用起止列定义块） |
| **七档响应式断点** | `xs (<576, Sider 480)` · `sm (≥576)` · `md (≥768)` · `lg (≥992)` · `xl (≥1200)` · `xxl (≥1600)` · `xxxl (≥1920)` | 窄屏 `< 576px` 时 Sider 折为抽屉、4 卡降 2 列、水平表单降顶置 |
| **蓝红双 8 倍数列** | **蓝**：`4, 16, 24, 40, 64, 104, 168, 272, 440, 720, 1152, 1920`；**红**：`8, 12, 20, 32, 48, 80, 128, 208, 336, 552, 896, 1440` (px) | 1440px 官方组合：`208+48+1152`、`272+896+272`、`208+720+24+440`、居中主区 `1168px` |
| **亲密性间距** | **`y = 8 + 8n`** → **`8px`（小）/ `16px`（中）/ `24px`（大）** | 紧耦合元素 `8px`、块内子区与常规 Gutter `16px`、独立业务卡片间距与工作区外边距 `24px`；必要时加 `1px #F0F0F0` 引导线 |
| **高频组件铁律** | Table 表头 `#FAFAFA`、`Pagination > 5` 页必配快速跳转；Card 内距 `24px`；详情只读用 `Descriptions` | 轻反馈 `Message`、富通知 `Notification`、内嵌提示 `Alert`、行内确认 `Popconfirm`、上下文编辑 `Drawer`、阻断确认 `Modal` |
| **自然高效动效** | 时长 **`0.1s` (Fast) / `0.2s` (Mid) / `0.3s` (Slow)**；曲线 `easeOut / easeInOut / easeOutBack / easeInBack` | **Natural**（落叶水波纹）、**Performant**（退场比入场更快且**整组同步消失，不做逐项延迟**）、**Concise**（不炫技）；适配 `prefers-reduced-motion` |

### 3.5 高频组件与页面骨架快速选型 `[官方明文]` + `[示例归纳]`

| 业务需求 | 推荐 Ant Design 组件 / 骨架 | 关键红线参数 |
|---|---|---|
| 复杂多级中后台导航 | `Layout.Sider`（深 `#001529` / 浅 `#FFFFFF`） | 宽 `200+8n`（推荐 `208px`），收起 `80px` 时高亮上移父级 |
| 轻量工具 / 门户顶栏 | `Layout.Header` + Top `Menu` | 高 `64/48px`（落地页 `80/56px`），一级 `2–7` 项且 `< 15` 字 |
| 数据筛选与批量操作页 | 4 统计卡 + 冒号右对齐筛选卡 + `Table` + `Pagination` | 单行 ≤ 4 卡，金额右对齐 `tabular-nums`，`> 5` 页配快速跳转 |
| 长流程多字段录入 | 横向 `Steps`（3–4 步）+ 居中白卡（`≤ 896px`）+ 吸底提交栏 | 步骤 `> 5` 改纵向 `Steps`；必填 `*` 在左，错误提示明示修法 |
| 详情展示与审批复核 | `PageHeader` + `Descriptions` + `Tabs` + `Timeline` | 严禁用禁用态输入框充当详情页；高危驳回用 `Modal` 填理由 |
| 列表页就地新建 / 编辑 | 右侧 `Drawer`（默认 `378px` / 宽 `736px`） | 保留底层列表上下文，不触发整页跳转 |
| 即时状态反馈 | `Message` / `Notification` / `Alert` / `Popconfirm` / `Modal` | 轻结果用 `Message`（3s），行内删改用 `Popconfirm`，少打扰 |
| 空态、加载与终态页 | `Empty` / `Skeleton` / `Result`（`403/404/500/success/error`） | `> 300ms` 优先骨架屏；结果页给出唯一 Primary + 次级返回出口 |

### 3.6 常用 CSS Token 速查（完整版见 `resources/tokens.css`）

| 分类 | 核心 `--ant-*` 变量 | 默认 Light 值 | Dark 值 `[示例归纳]` |
|---|---|---|---|
| **品牌主色** | `--ant-color-primary` / `--ant-color-primary-hover` / `--ant-color-primary-active` | `#1677ff` / `#4096ff` / `#0958d9` | `#1668dc` / `#3c89e8` / `#1554ad` |
| **功能语义色** | `--ant-color-success` / `--ant-color-warning` / `--ant-color-error` | `#52c41a` / `#faad14` / `#ff4d4f` | `#49aa19` / `#d89614` / `#dc4446` |
| **画布与容器** | `--ant-color-bg-layout` / `--ant-color-bg-container` / `--ant-color-bg-elevated` | `#f5f5f5` / `#ffffff` / `#ffffff` | `#000000` / `#141414` / `#1f1f1f` |
| **墨色文字** | `--ant-color-text` / `--ant-color-text-secondary` / `--ant-color-text-tertiary` | `0.88` / `0.65` / `0.45` 黑 | `0.85` / `0.65` / `0.45` 白 |
| **边框与分割** | `--ant-color-border` / `--ant-color-border-secondary` | `#d9d9d9` / `#f0f0f0` | `#424242` / `#303030` |
| **排印与圆角** | `--ant-font-size` / `--ant-line-height` / `--ant-border-radius` / `--ant-border-radius-lg` | `14px` / `22px` / `6px` / `8px` | 同左 |
| **控件与间距** | `--ant-control-height` / `--ant-space-xs` / `--ant-space-md` / `--ant-space-lg` | `32px` / `8px` / `16px` / `24px` | 同左 |
| **骨架与水槽** | `--ant-header-height` / `--ant-sider-width` / `--ant-gutter-md` / `--ant-gutter-lg` | `64px` / `208px` / `16px` / `24px` | 同左 |
| **三阶阴影** | `--ant-box-shadow-tertiary` / `--ant-box-shadow` / `--ant-box-shadow-secondary` | 轻抬升 / 常规浮层 / 强阻断浮层 | 深透明暗色投影 |
| **动效时长** | `--ant-motion-duration-fast` / `--ant-motion-duration-mid` / `--ant-motion-duration-slow` | `0.1s` / `0.2s` / `0.3s` | 同左（减弱动效降为 `0.01s`） |
| **官方缓动** | `--ant-motion-ease-out` / `--ant-motion-ease-in-out` / `--ant-motion-ease-out-back` / `--ant-motion-ease-in-back` | 4 条官方 `cubic-bezier` 曲线 | 同左 |

---

## 4. 按需深度阅读路由表（Progressive Disclosure）

执行样式编写、主题定制、组件开发或页面审查前，按当前任务需要精准加载对应分册：

| 资源文件 | 核心覆盖内容 | 何时加载 |
|---|---|---|
| [`resources/tokens.css`](resources/tokens.css) | Light & Dark 完整生产级 `--ant-*` CSS Variables（拂晓蓝 1–10 阶、4 功能色全状态、透明墨色与画布、10 级字阶、圆角、控件高度、间距、三阶投影、时长与缓动曲线、Z-index 与无障碍降级） | **编写任意 CSS/样式前必读**，直接引入并复用 `--ant-*` 变量 |
| [`references/color-typography.md`](references/color-typography.md) | HSB 120 色完整主色表、第 6 档推演、企业用色克制、Light/Dark 算法映射、WCAG AAA `7:1`、AntV 可视化用色、50cm 14px 依据、五声音阶与格式塔三大对齐 | 定制品牌色、实现暗黑主题、规划图表配色或排印走查时 |
| [`references/components.md`](references/components.md) | Button / Form / Input / Select / DatePicker / Table / Pagination / Card / Descriptions / Navigation（Top/Side/Breadcrumb/Tabs/Steps） / Feedback（Message/Notification/Alert/Popconfirm/Modal/Drawer） / Tag / Badge / Empty / Result / Skeleton 解剖与 CSS 配方 | 实现或审查具体表单、表格、卡片、导航与反馈组件时 |
| [`references/layout-motion.md`](references/layout-motion.md) | 1440px 骨架公式、24 列固定水槽 CSS、7 档断点、交付 4 原则、蓝红双数列 1440px 组合、`y=8+8n` 间距、Natural/Performant/Concise 动效与无障碍降级 | 搭建页面骨架、配置响应式断点或编写交互过渡动效时 |
| [`references/page-patterns.md`](references/page-patterns.md) | 5 类高频中后台页面（企业订单列表页、运营数据工作台、复杂分步录入表单页、业务详情与审批页、结果页与异常页）的宽窄屏文字线框、栅格比例与落地取舍 | 从零生成完整企业业务页面或重构既有页面布局时 |

### 标准 4 步落地执行流 `[Web 适配建议]`
1. **引入令牌底座**：样式入口先加载 [`resources/tokens.css`](resources/tokens.css)，严禁在业务代码中散落硬编码色值、游离字号或非 `--ant-*` 变量。
2. **锁定骨架与栅格**：按业务形态选定 Left-Right（`208px` 侧栏）或 Top-Bottom（`1168px` 主区），在 `#F5F5F5` 画布上按 24 列固定水槽（`16/24px`）与 `8/16/24px` 间距布置纯白模块。
3. **装配组件与对齐**：控件统一 `32px` 高、`6px` 圆角，卡片 `8px` 圆角 + `24px` 内距；逐项核对**单区唯一主按钮、冒号右对齐表单、等小数位右对齐数字**。
4. **过审与响应式走查**：验证 `< 576px` 窄屏降级（抽屉导航、顶置表单、2 列指标卡）及 `data-theme="dark"` 暗色亮度层级后，按第 5 节审查清单逐条排雷。

```css
/* [Web 适配建议] 最小入口接入示例 */
@import './resources/tokens.css';

.ant-page-shell {
  background: var(--ant-color-bg-layout);
  color: var(--ant-color-text);
  font-family: var(--ant-font-family);
  font-size: var(--ant-font-size);
  line-height: var(--ant-line-height);
}
```

---

## 5. 去 AI 感核心审查清单（交付前逐项核验）

| 审查维度 | 常见 AI 生成失真问题 | Ant Design 正解修正 |
|---|---|---|
| **画布与色彩** | 全白背景硬叠浓黑投影；满屏彩色按钮或多个亮蓝 Primary；正文用刺眼纯黑 `#000` | `#F5F5F5` 灰画布衬 `#FFFFFF` 白卡；单区最多 1 个 `#1677FF` 主按钮；文字取 `rgba(0,0,0,0.88/0.65/0.45)` |
| **排印与对齐** | 全页冒出 7–8 种字号与大面积 Bold `700/800`；桌面表单标签左对齐留空白鸿沟；数字列左对齐 | 锁定 `14/22px` 基准、3–5 档字阶、`400/500` 字重；桌面水平表单**冒号右对齐**；数字列**等小数位 + 右对齐 + `tabular-nums`** |
| **造型与层级** | 按钮用 `20px` 全胶囊或 `0px` 尖角；静态卡片滥加阴影；用禁用输入框拼详情页 | 控件 `6px`、卡片/弹窗 `8px`；静态卡片无阴影（配 `1px #F0F0F0`）；详情只读数据用 `Descriptions` |
| **栅格与间距** | 单行塞 5–6 张 KPI 卡；水槽按百分比拉宽；出现 `15px / 235px` 奇数像素；通篇一刀切 `16px` | 单行 1–4 box；Gutter 固定 `16/24px`；区块宽取蓝红 8 倍数列（`208/272/720/896/1152px`）；严格区分 `8/16/24px` 三档 |
| **导航与反馈** | 超 5 页表格缺快速跳转；横向 Steps 放 7 步；轻量保存成功弹出重型 Modal 阻断工作流 | 超 5 页配 Quick Jumper；横向 Steps 限 3–4 步（多步改纵向）；轻提示用 `Message`，保留上下文编辑用 `Drawer` |
| **动效纪律** | 弹窗/下拉播 `500ms+` 浮夸弹跳；列表退场逐条错峰延迟拖慢操作节奏 | 严格 `0.1/0.2/0.3s`；退场更快且**整组同步消失**；尊重 `prefers-reduced-motion: reduce` |

---

## 6. 官方来源
- **设计价值观与全局视觉**：
  - [Ant Design · Design Values](https://ant.design/docs/spec/values)（自然、确定性、意义感、生长性）
  - [Ant Design · Colors](https://ant.design/docs/spec/colors)（HSB 120 色、第 6 档主色 `#1677FF`、功能色与透明度中性色）
  - [Ant Design · Dark Mode](https://ant.design/docs/spec/dark)（内容舒适度、信息一致性与暗色亮度层级）
  - [Ant Design · Shadow](https://ant.design/docs/spec/shadow)（四层高度与三阶投影物理规律）
  - [Ant Design · Font](https://ant.design/docs/spec/font)（系统字体栈、`tabular-nums`、50cm 14px/22px、五声音阶与 AAA 对比度）
- **布局、原则与动效**：
  - [Ant Design · Layout](https://ant.design/docs/spec/layout)（1440px 画板、Left-Right / Top-Bottom、24 栅格与蓝红双数列）
  - [Ant Design · Proximity](https://ant.design/docs/spec/proximity)（`y = 8 + 8n` 三档间距与引导元素）
  - [Ant Design · Alignment](https://ant.design/docs/spec/alignment)（格式塔三大对齐：文本左对齐、冒号右对齐、数字右对齐）
  - [Ant Design · Motion](https://ant.design/docs/spec/motion)（Natural / Performant / Concise 动效原则）
- **设计模式与组件文档**：
  - [Navigation](https://ant.design/docs/spec/navigation) | [Button](https://ant.design/docs/spec/buttons) | [Data Entry](https://ant.design/docs/spec/data-entry) | [Data Display](https://ant.design/docs/spec/data-display) | [Feedback](https://ant.design/docs/spec/feedback)
  - [Grid](https://ant.design/components/grid) | [Layout](https://ant.design/components/layout) | [Customize Theme (Design Tokens)](https://ant.design/docs/react/customize-theme)

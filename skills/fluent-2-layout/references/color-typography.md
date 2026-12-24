# Microsoft Fluent 2 · 色彩与排印深度规范

> **依据标注说明**：`[官方明文]`（直接出自 `fluent2.microsoft.design/color` 与 `fluent2.microsoft.design/typography`）、`[示例归纳]`（提炼自 Fluent UI React v9 `webLightTheme` / `webDarkTheme` 语义令牌）、`[Web 适配建议]`（面向中英文通用 Web 办公界面的实践落地建议）。所有 CSS 变量名均对应 `resources/tokens.css` 的 `--f2-*` 命名空间。

---

## 第一部分：色彩体系（Color System）

### 1.1 两层令牌架构与三大调色板分工 `[官方明文]`

Fluent 2 将所有颜色先存入与语境无关的 **Global Tokens**，再通过带语义语境的 **Alias Tokens** 映射到界面具体角色，开发者无需记忆或硬编码十六进制色值。系统明确划分三大调色板，各司其职：

| 调色板 | 核心职责 | 典型载体 | 绝对红线 |
|---|---|---|---|
| **Neutral Palette（中性色板）** | 由黑、白及细腻灰阶构成，为整套界面提供地基、层级与交互态变化 | 页面底色、导航轨、卡片表面、正文、分割线、边框 | 禁止用高饱和彩色替代中性画布 |
| **Brand Palette（品牌色板）** | 建立 Microsoft 365 单一产品的即时品牌辨识度与核心视觉锚点 | 主 CTA 按钮、当前选中态（Selected）、文本链接、焦点下划线 | **严禁大面积铺满页头、侧栏或大面板**，否则稀释层级并导致迷失 |
| **Shared & Semantic Palette（共享与语义色板）** | 跨 M365 套件统一的高复用组件色（Shared）及状态/紧急度反馈色（Semantic） | 人物头像（Avatar）、日历分组、状态徽章（Badge）、MessageBar、表单校验 | **Semantic 色只传递重要状态，严禁纯装饰**；严禁仅靠颜色传递信息 |

---

### 1.2 浅中性表面突显焦点的层级逻辑 `[官方明文]` + `[示例归纳]`

Fluent 2 的视觉层级并非依赖厚重黑线或刺眼色块，而是利用**更浅、更净的中性表面吸引主注意力**（Visual hierarchy using neutrals）：

- **Light Mode 层级阶梯（由远及近，由深到浅）**：
  - 次级退后区 / 侧边导航栏：`colorNeutralBackground3`（`--f2-color-neutral-bg-3: #F5F5F5`）或 `colorNeutralBackground4`（`#F0F0F0`）
  - 页面整体画布底色：`colorNeutralBackground2`（`--f2-color-neutral-bg-2: #FAFAFA`）
  - **主工作区 / 核心内容卡片**：`colorNeutralBackground1`（`--f2-color-neutral-bg-1: #FFFFFF`），纯白表面成为视觉聚焦中心
- **Dark Mode 层级阶梯（同向亮度聚焦逻辑）**：
  - 暗色模式下同样保持**“更浅的表面越靠近用户焦点”**——最底层的导航/退后区最深（`#141414` / `#1F1F1F`），核心工作卡片抬升至较浅的深灰（`#292929`），搭配 `colorNeutralStroke2`（`#525252`）勾勒边界，避免纯黑背景上无边界塌陷。

---

### 1.3 M365 产品品牌色体系与使用红线 `[官方明文]` + `[示例归纳]`

Fluent 2 官方列出的 Microsoft 365 套件产品拥有各自专属品牌色，用以在多产品生态中锚定产品归属：

| 产品归属 `[官方明文]` | 典型 Light Mode 主色参考 `[示例归纳]` | 适用场景 |
|---|---|---|
| **Communication Blue & Outlook**（Web 默认） | `#0F6CBD`（Hover `#115EA3` / Pressed `#0C3B5E`） | 通用企业 Web 应用、邮件、默认 Fluent UI v9 主题 |
| **Teams** | `#5B5FC7`（Hover `#4F52B2` / Pressed `#3D3E78`） | 实时协作、消息沟通、会议工作台 |
| **Word / OneDrive / Windows** | `#185ABD` / `#0078D4` | 文档编辑、云端文件中心 |
| **Excel / Planner & Project** | `#107C41` / `#31752F` | 表格计算、项目计划与看板 |
| **PowerPoint / Office** | `#C43E1C` / `#D83B01` | 演示文稿、套件聚合入口 |
| **Power BI / Power Apps / Stream / Visio / Publisher / Sway / Booking / GroupMe / Cortana** | 各产品专属品牌色阶 | 仅当明确构建对应垂类产品时替换 `--f2-color-brand-*` |

**品牌色克制红线** `[官方明文]`：
1. 每个页面视口或对话框内，主品牌实心填充按钮（`Primary`）原则上**不超过 1 个**；
2. 品牌色仅用于 **Buttons & CTAs**、**Selected states**（如导航激活竖条、选中的 Tab 下划线、复选框/开关激活态）与语义链接；
3. 禁止把整条 56px 顶部导航栏或整张仪表盘头图卡片涂满高饱和品牌色（如需轻量点缀，仅限产品 Logo 图标或 `colorBrandBackground2` `#EBF3FC` 极浅选中底色）。

---

### 1.4 交互状态明暗方向：Web vs Windows 差异 `[官方明文]`

Fluent 2 对不同平台的控件交互态明暗变化方向做出了明确区分，设计 Web 页面时切勿混淆：

| 状态阶段 | Web 端规则（Fluent UI v9） `[官方明文]` | Windows 原生规则 `[官方明文]` | Web Light 中性示例 (`bg-1`) `[示例归纳]` |
|---|---|---|---|
| **Rest（静止）** | 最浅基色 | 较深基色 | `#FFFFFF`（`--f2-color-neutral-bg-1`） |
| **Hover（悬停）** | **变深一级** | 变浅一级 | `#F5F5F5`（`--f2-color-neutral-bg-1-hover`） |
| **Selected（选中）** | **进一步加深** | 更浅 | `#EBEBEB`（`--f2-color-neutral-bg-1-selected`） |
| **Pressed（按下）** | **最深态** | 响应亮态 | `#E0E0E0`（`--f2-color-neutral-bg-1-pressed`） |

> **Dark Mode 补充** `[示例归纳]`：在 `webDarkTheme` 中，`bg-1`（`#292929`）悬停时向更亮灰阶 `#3D3D3D` 移动、按下回落至 `#1F1F1F`，而主品牌按钮 `colorBrandBackground`（`#115EA3`）悬停微提亮至 `#0F6CBD`、按下压深至 `#0C3B5E`，确保在深色底上清晰可辨。

---

### 1.5 键盘 Focus 2px 粗描边规则 `[官方明文]` + `[Web 适配建议]`

Fluent 2 明确将**鼠标指针反馈**与**键盘焦点反馈**彻底解耦：
- **核心原则** `[官方明文]`：进入键盘 Focus 状态时，**控件本身的填充背景色不发生变化**；取而代之的是在容器外围增加更粗的焦点描边（**`2px` `Thick` stroke**），让键盘用户一眼区分当前焦点与鼠标悬停。
- **Web 端双环高对比实现** `[Web 适配建议]`：使用 `:focus-visible`（避免鼠标点击出现多余黑框），在外环绘制 `2px solid var(--f2-color-stroke-focus-2)`（Light `#000000` / Dark `#FFFFFF`），内环用 `1px` 反色隔离（`var(--f2-color-stroke-focus-1)`），保证在浅色、深色乃至彩色主按钮上均满足高对比度：

```css
.f2-focusable:focus-visible {
  outline: var(--f2-stroke-thick) solid var(--f2-color-stroke-focus-2);
  outline-offset: 2px;
  box-shadow: 0 0 0 1px var(--f2-color-stroke-focus-1);
}
```

---

### 1.6 语义色、共享色与 Dark Mode 降饱和护眼调整 `[官方明文]` + `[示例归纳]`

- **Semantic 语义映射**：红色（Danger `#C50F1F`）表危险/阻断错误，深橙（Severe `#DA3B01`）表严重警告，橙黄（Warning `#F7630C`）表警示提醒，绿色（Success `#107C10`）表成功与正向完成。
- **多通道冗余表达** `[官方明文]`：严禁仅用颜色传递状态，必须同步搭配语义图标（勾选、感叹号、错误叉号）与清晰文字标签，照顾色盲与低视力用户。
- **Dark Mode 自动降饱和与调明度** `[官方明文]`：暗色模式下，Shared 与 Semantic 色板**自动降低饱和度并调整明度**（例如 Danger 前景色由 Light `#B10E1C` 调整为 Dark `#DC626D`，底色由 `#FDF3F4` 调整为低亮度暗红 `#3B0509`），防止高饱和荧光色在深底上产生“光晕效应（Halation）”引发眼疲劳。

---

### 1.7 WCAG 对比度强制标准 `[官方明文]`

| 内容类别 | 最低对比度要求 | 说明与对应令牌 |
|---|---|---|
| **标准正文文本**（`< 18.5px Bold` 且 `< 24px Regular`） | **≥ 4.5:1** | `colorNeutralForeground1/2/3`（`#242424` / `#424242` / `#616161` 在 `#FFFFFF` 上分别为 `15.3:1` / `10.1:1` / `6.2:1`） |
| **大号文本**（`≥ 18.5px Bold` 或 `≥ 24px Regular`） | **≥ 3:1** | 适用于 Title / Subtitle / Large Title / Display |
| **非文本交互边界与图标** | **≥ 3:1** | 表单边框、复选框、输入框底边统一采用 `colorNeutralStrokeAccessible`（Light `#616161` / Dark `#ADADAD`） |
| **纯禁用状态（Disabled）** | 豁免硬对比度，但须保持可识别 | 使用 `colorNeutralForegroundDisabled` + `colorNeutralBackgroundDisabled`，不可交互 |

---

## 第二部分：字体排印手册（Typography）

### 2.1 字体栈与跨平台原生回落 `[官方明文]` + `[Web 适配建议]`

- **签名品牌字体** `[官方明文]`：**Segoe** 是 Microsoft 的标志性字体家族——温润、易读且极具亲和力。Windows 11 / WinUI 3 使用可变字体 **Segoe UI Variable**（按字号自动区分 Small / Text / Display 光学尺寸），Web 默认以 **Segoe UI** 为主。
- **跨平台原生回落原则** `[官方明文]`：为确保各操作系统用户的熟悉感与无障碍阅读体验，Fluent 2 在非 Windows 平台优雅回落至对应系统原生字体（macOS / iOS 回落至 `San Francisco Pro`，Android 回落至 `Roboto`）。
- **推荐 Web 中英文融合字体栈** `[Web 适配建议]`：
  ```css
  font-family: var(--f2-font-sans);
  /* "Segoe UI Variable", "Segoe UI", -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei UI", "Microsoft YaHei", sans-serif */
  ```
  - 优先命中 Windows 11 的 `Segoe UI Variable` 与通用 `Segoe UI`；
  - macOS / iOS 顺延命中系统原生字体与 `PingFang SC`；
  - Windows 中文回落至 `Microsoft YaHei UI`（界面优化行高版微软雅黑）再至 `Microsoft YaHei`，保证中英混排基线平稳。

---

### 2.2 五端官方 Type Ramp 完整详表 `[官方明文]`

以下五张排印阶梯表 100% 源自 Fluent 2 官方 Typography 规范，设计跨端产品时须按目标平台精确取值：

#### (1) Web Type Ramp（默认字体：`Segoe UI`，单位 `px`）`[官方明文]`
| Style Name | Weight | Size / Line-height | 典型应用角色 `[示例归纳]` |
|---|---|---|---|
| **Caption 2** | Regular (400) | `10px / 14px` | 极小角标、微注（中文慎用 `< 12px`） |
| **Caption 2 Strong** | Semibold (600) | `10px / 14px` | 紧凑计数器徽章数字 |
| **Caption 1** | Regular (400) | `12px / 16px` | 时间戳、表格副文案、辅助说明、帮助文本 |
| **Caption 1 Strong** | Semibold (600) | `12px / 16px` | 状态徽章文案、表格表头、小型标签 |
| **Caption 1 Stronger** | Bold (700) | `12px / 16px` | 高强调小型元信息、未读计数 |
| **Body 1** | Regular (400) | `14px / 20px` | **Web 全局默认正文、输入框内容、常规按钮与菜单项** |
| **Body 1 Strong** | Semibold (600) | `14px / 20px` | 按钮主文案、导航激活项、表单 Label、列表项主标题 |
| **Body 1 Stronger** | Bold (700) | `14px / 20px` | 未读邮件主题、关键数据强调 |
| **Subtitle 2** | Semibold (600) | `16px / 22px` | 卡片标题、分组区块小标题 |
| **Subtitle 2 Stronger** | Bold (700) | `16px / 22px` | 强调型卡片标题、关键数值摘要 |
| **Subtitle 1** | Semibold (600) | `20px / 26px` | 对话框标题、二级面板主标题 |
| **Title 3** | Semibold (600) | `24px / 32px` | 独立模块主标题、侧滑抽屉标题 |
| **Title 2** | Semibold (600) | `28px / 36px` | 大型工作区页头标题 |
| **Title 1** | Semibold (600) | `32px / 40px` | 顶级欢迎页 / 枢纽首页主标题 |
| **Large Title** | Semibold (600) | `40px / 52px` | 数据大屏关键 KPI、专题页头 |
| **Display** | Semibold (600) | `68px / 92px` | 首页主视觉超大数字或 Hero 标语 |

#### (2) Windows Type Ramp（默认字体：`Segoe UI Variable`，单位 `px`）`[官方明文]`
| Style Name | Weight / Optical Variant | Size / Line-height |
|---|---|---|
| **Caption** | Regular small | `12px / 16px` |
| **Body** | Regular | `14px / 20px` |
| **Body Strong** | Semibold text | `14px / 20px` |
| **Body large** | Regular | `18px / 24px` |
| **Subtitle** | Semibold display | `20px / 28px` |
| **Title** | Semibold display | `28px / 36px` |
| **Large Title** | Semibold display | `40px / 52px` |
| **Display** | Semibold display | `68px / 92px` |

#### (3) macOS Type Ramp（系统原生字体：`San Francisco Pro`，单位 `pt`）`[官方明文]`
| Style Name | Weight | Size / Line-height |
|---|---|---|
| **Caption 1 / Strong** | Regular / Semibold | `10pt / 13pt` |
| **Body 1 / Strong** | Regular / Semibold | `13pt / 16pt` |
| **Subtitle 2** | Regular | `11pt / 14pt` |
| **Subtitle 1** | Bold | `13pt / 16pt` |
| **Title 3 / Strong** | Regular / Semibold | `15pt / 20pt` |
| **Title 2 / Strong** | Regular / Bold | `17pt / 22pt` |
| **Title 1 / Strong** | Regular / Bold | `22pt / 26pt` |
| **Large Title** | Regular | `26pt / 32pt` |
| **Display** | Bold | `30pt / 40pt` |

#### (4) iOS Type Ramp（系统原生字体：`San Francisco Pro`，单位 `pt`）`[官方明文]`
| Style Name | Weight | Size / Line-height |
|---|---|---|
| **Caption 2** | Regular | `12pt / 16pt` |
| **Caption 1 / Strong** | Regular / Semibold | `13pt / 18pt` |
| **Body 2 / Strong** | Regular / Semibold | `15pt / 20pt` |
| **Body 1 / Strong** | Regular / Semibold | `17pt / 22pt` |
| **Title 3** | Semibold | `20pt / 25pt` |
| **Title 2** | Semibold | `22pt / 28pt` |
| **Title 1** | Bold | `28pt / 34pt` |
| **Large Title** | Bold | `34pt / 41pt` |
| **Display** | Bold | `60pt / 70pt` |

#### (5) Android Type Ramp（系统原生字体：`Roboto`，单位 `sp`）`[官方明文]`
| Style Name | Weight | Size / Line-height |
|---|---|---|
| **Caption 2** | Regular | `12sp / 16sp` |
| **Caption 1 / Strong** | Regular / Medium | `13sp / 18sp` |
| **Body 2 / Strong** | Regular / Medium | `14sp / 20sp` |
| **Body 1 / Strong** | Regular / Semibold | `16sp / 24sp` |
| **Title 3** | Medium | `18sp / 24sp` |
| **Title 2** | Medium | `20sp / 24sp` |
| **Title 1** | Bold | `24sp / 32sp` |
| **Large Title** | Regular | `34sp / 44sp` |
| **Display** | Regular | `60sp / 72sp` |

---

### 2.3 书写规范与对齐纪律 `[官方明文]`

1. **严格使用 Sentence case（句首大写），严禁全大写（ALL CAPS）**：
   - 按钮（`Create project` 而非 `CREATE PROJECT`）、表格表头（`Last modified` 而非 `LAST MODIFIED`）、侧栏分组标题、导航项与弹窗标题一律使用句首大写；全大写显著降低词形识别速度并显得生硬刺眼。
2. **垂直基线对齐（Baseline alignment）**：
   - 使用基线对齐分配垂直节奏，跨列排布的卡片标题与相邻控件文本应落于统一视觉基线，便于人眼横向扫读。
3. **水平对齐规则**：
   - **LTR 语言（中文、英文等）**：正文与表单标签坚持左对齐；严禁对长段 LTR 文本使用右对齐（右对齐仅限 RTL 语言如阿拉伯语/希伯来语，或简短的辅助边注与数据表格数值列）。
   - **居中对齐克制原则**：居中仅用于聚焦极短文案（如空状态提示、登录卡片标语、图标下方的单行辅助说明），切勿居中排布多行段落。
4. **文本色彩层级**：
   - 主标题/正文用 `--f2-color-neutral-fg-1`；次级描述用 `--f2-color-neutral-fg-2`；时间/路径/占位符等低权重元信息用 `--f2-color-neutral-fg-3` 或 `fg-4`；仅在需要引导点击（链接）或强烈锚定时用 `--f2-color-brand-fg-1`。

---

### 2.4 中英文办公界面 Web 排印适配 `[Web 适配建议]`

- **中文可读最小字号底线**：Web Type Ramp 中 `Caption 2 (10px/14px)` 仅适用于纯英文微注或数字角标；中文界面中最低辅助文字建议停留在 `Caption 1 (12px/16px)`，避免汉字笔画粘连。
- **中文长文行高微调**：常规 UI 控件与表格保持官方 `Body 1 (14px/20px)`；进入知识库或文档阅读模式（`Manuscript Grid`）时，长段中文正文可将行高适度舒展至 `22px`–`24px`（约 `1.57`–`1.7` 倍），提升连续阅读舒适度。
- **等宽对齐数字**：数据表格金额、统计指标、时间戳与版本号统一开启 `font-variant-numeric: tabular-nums;`，确保纵向小数点与位数精准对齐。
- **标题字重克制**：中文 `Semibold (600)` 在部分 Windows 屏幕下会自动回落至 `Bold (700)`；因此一级以下的小标题避免过度叠加 `700` 与过大字号，优先通过 `14px/16px/20px` 字阶差 + 中性灰阶差塑造清晰层次。

# Atlassian Design System · 色彩与字体排印深度手册

> **依据标注约定**：`[官方明文]`（源自 Atlassian Design System · Foundations: Color & Typography）、`[示例归纳]`（提炼自 `@atlaskit/tokens` 调色板与亮暗主题映射）、`[Web 适配建议]`（在标准 Web CSS 与中文环境中的工程落地指南）。所有 CSS 变量均定义于 [`../resources/tokens.css`](../resources/tokens.css)。

---

## 第一部分：完整色彩体系（Color）

### 1.1 色彩解剖结构（Color Anatomy）`[官方明文]`
Atlassian Design System 的所有色彩并非扁平色板，而是由三大色块结构协同工作：
1. **Saturated colors（饱和色）**：为界面注入明确语义（如成功、警示、错误、品牌主操作），或高亮关键 UI、建立同类元素关联。
2. **Neutral colors（中性色）**：承载页面绝大部分背景、正文、次级容器与图形；默认不带情绪语义，仅在低对比度下表达禁用态（Disabled）。ADS 拥有**两条彼此独立的中性色阶**：浅色主题专属的 **Light Neutral Ramp** 与暗色主题专属的 **Dark Neutral Ramp**，并非简单反色。
3. **Alpha colors（半透明色）**：带有不同透明度的中性或色相叠加层（如 `--ds-background-neutral`、`--ds-border`）。其核心价值在于**自适应底层表面与高度变化**——当同一个次要按钮或描边分别落在 `Default`、`Raised`、`Overlay` 表面上时，Alpha 值能自然融合底色并保持视觉层次。

### 1.2 语义 Token 命名语法 `[官方明文]`
所有色彩 Token 均以 `color` 开头，其后依次拼接应用属性与修饰维度：

```text
color.<property>.<role>.<emphasis>.<state>
```

- **`property`**：应用部位，如 `text`、`background`、`border`、`icon`、`link`、`blanket`、`skeleton`。
- **`role`**：色彩角色（下述 10 类意图）。
- **`emphasis`**：对比度强调层级（`subtlest` / `subtler` / `subtle` / 默认 / `bold` / `bolder` / `boldest`）。
- **`state`**：交互状态（`hovered` / `pressed` / `selected` / `focused` / `disabled` / `visited`）。

> 工程上应始终通过语义令牌（如 `--ds-background-brand-bold`）而非原始十六进制色值写样式，这样切入暗色模式时无需手写任何映射逻辑 `[官方明文]`。

### 1.3 10 类官方 Color Roles 精确职责与红线 `[官方明文]`

| Color Role | 语义意图与官方适用场景 | 典型 CSS 变量（见 `tokens.css`） | 严禁越界行为 |
|---|---|---|---|
| **`neutral`** | 默认文本、次要按钮、导航条、分割线与中性底色 | `--ds-text`、`--ds-text-subtle`、`--ds-background-neutral`、`--ds-border` | 切勿用中性灰伪装重要主操作或错误态 |
| **`brand`** | 页面最核心主操作（Primary CTA）或直接表达 Atlassian 品牌身份的锚点 | `--ds-background-brand-bold`、`--ds-text-brand` | 严禁把品牌蓝拿去当装饰边框、标签底色或充当选中态 |
| **`information`** | 信息性提示图标/区块，或表达**进行中（In Progress）**状态 | `--ds-background-information`、`--ds-icon-information`、`--ds-background-information-bold` | 不用于非信息性的纯视觉点缀 |
| **`success`** | 正向、有利的操作结果（如保存成功、任务完成、构建通过） | `--ds-background-success`、`--ds-text-success`、`--ds-background-success-bold` | 不得仅靠绿色区分状态，须配图标或文案 |
| **`warning`** | 预防错误或风险的警示态（如未保存提醒、配额将满） | `--ds-background-warning`、`--ds-background-warning-bold`、`--ds-text-warning-inverse` | Bold 黄底**严禁**配白色文字，必须用 `warning.inverse` |
| **`danger`** | 严重错误、校验失败、破坏性或不可逆操作（如永久删除） | `--ds-background-danger`、`--ds-border-danger`、`--ds-background-danger-bold` | 严禁将 `danger` 用于普通取消或提示 |
| **`discovery`** | 表达“新特性 / 变更 / 新手引导（Onboarding）”的紫色系语义 | `--ds-background-discovery`、`--ds-background-discovery-bold` | 不可与 `brand` 混淆，不用于常规业务状态 |
| **`accent`** | **无任何固定业务语义**的分类着色（标签、头像、看板分类）——官方共 **10 色**：`gray`、`red`、`orange`、`yellow`、`lime`、`green`、`teal`、`blue`、`purple`、`magenta`；彼此互换后用户体验不应发生变化 | `--ds-background-accent-<hue>-subtlest/subtle/bolder`、`--ds-text-accent-<hue>` | **严禁**拿 `accent.green` 或 `accent.red` 代替 `success`/`danger` 语义 |
| **`inverse`** | 专门落在 **Bold 高对比深色背景**之上的反色文字、图标与描边 | `--ds-text-inverse`、`--ds-icon-inverse`、`--ds-border-inverse` | 不可直接放在默认浅底或暗色普通卡片上 |
| **`input`** | 表单输入控件（TextField、TextArea、Select）专属表面与边框 | `--ds-background-input`、`--ds-background-input-hovered`、`--ds-border-input` | 避免与 `neutral` 按钮底色混用导致输入框难辨认 |

### 1.4 强调层级（Emphasis）与 `warning.inverse` 对比度特例 `[官方明文]`
- **Emphasis 梯度**：Emphasis 决定该颜色相对默认表面（`elevation.surface`）的对比强度，跨度从 **`subtlest` → `subtler` → `subtle` → 默认 → `bold` → `bolder` → `boldest`**。越往 `boldest` 走，对比度越高、视觉号召力越强；高频大面积信息块（如 SectionMessage 背景）用柔和层级，关键 CTA 或强状态徽章才用 `bold`。
- **Inverse 成对原则**：凡文字、图标或边框落在 `*.bold` 背景上，必须配套使用 `color.text.inverse`、`color.icon.inverse`、`color.border.inverse`（浅色模式为 `#FFFFFF`，暗色模式因 Bold 背景变亮而自动切为深墨 `#1D2125`）`[示例归纳]`。
- **`warning.inverse` 专属特例** `[官方明文]`：因为 `color.background.warning.bold` 在浅色与暗色主题下均为高亮黄色（`#F5CD47`），纯白反色文字在黄底上无法通过 WCAG AA 对比度校验。因此 ADS 专门提供 **`color.text.warning.inverse`**（`#172B4D` / `#1D2125`）与 **`color.icon.warning.inverse`**，在亮暗两套主题下均呈现深色高对比墨色，确保 100% 达标。

### 1.5 交互状态：`Selected` vs `Focused` 严格解耦与 Icon 悬停规则 `[官方明文]`

#### A. Selected 与 Focused 绝不混用
| 维度 | `Selected`（选中态） | `Focused`（聚焦态） |
|---|---|---|
| **语义本质** | **持久存在**，在点击/切换后继续表明用户当前选中的项目（如当前导航项、选中标签、已勾选行） | **瞬时定位**，表明当前键盘 Tab 或输入光标停留在哪一个控件上 |
| **专用 Token** | `color.background.selected`、`color.text.selected`、`color.icon.selected`、`color.border.selected` | **仅限** `color.border.focused`（`#388BFF` / `#85B8FF`） |
| **禁止混用** | **严禁**使用 `link`、`brand` 或 `focused` Token 来表达选中态 | 焦点环不可拿来常驻标记当前选中的导航或卡片 |
| **双态共存规则** | 当一个元素**同时处于 Selected 且 Focused** 时：**完整保留选中态视觉处理，并在外侧叠加 2px 偏移的 Focus Ring**，不得互相覆盖 |

- **非色彩辅助提示（强制）** `[官方明文]`：选中态不能只靠蓝色底纹传递，必须同时配备至少一项非色彩视觉线索——例如**左侧竖条、勾号图标（Checkmark）、下划线（Tabs）、边框加粗或图形形态变化**，确保色觉障碍用户同样清晰识别。

#### B. Hovered / Pressed 叠加原则
- `hovered` 与 `pressed` 是短暂交互态，必须**叠加在元素当前所处状态之上**（如选中态按钮悬停时用 `--ds-background-selected-hovered`，普通默认面悬停用 `--ds-surface-hovered`），保证悬停期间依然一眼能辨认出该项是否处于选中态 `[官方明文]`。

#### C. 图标（Icon）的悬停与按下方案
- **官方明确规定**：ADS **没有**为图标单独设立 `color.icon.*.hovered` 或 `color.icon.*.pressed` 颜色令牌 `[官方明文]`。
- **正确做法**：不要在悬停时让图标变色，而是为图标外层的可点击容器叠加一层**柔和中性背景**（静止 `transparent` → 悬停 `--ds-background-neutral-subtle-hovered` → 按下 `--ds-background-neutral-subtle-pressed`），既保持图标语义色稳定，又给出清晰的点击热区边界 `[官方明文]`。

### 1.6 Dark Mode 前向打光模型与 `sunken` vs `neutral` 差异 `[官方明文]`
- **前向打光模型（Forward-Lit Surface Model）**：暗色主题下阴影对比度显著减弱，因此 ADS 将界面想象为“**被正前方远处柔和光线照亮的叠层平面**”——**高度越高，表面越亮**，同时 `Raised` 与 `Overlay` 仍配深色阴影加强轮廓：
  - `elevation.surface.sunken`：`#161A1D`（最暗，凹槽底） `[示例归纳]`
  - `elevation.surface` (Default)：`#1D2125`（页面基准） `[示例归纳]`
  - `elevation.surface.raised`：`#22272B`（微亮，可拖卡） `[示例归纳]`
  - `elevation.surface.overlay`：`#282E33`（最亮，弹窗/下拉/浮层） `[示例归纳]`
- **`elevation.surface.sunken` 与 `color.background.neutral` 的本质差异** `[官方明文]`：

| 对比维度 | `elevation.surface.sunken` | `color.background.neutral` |
|---|---|---|
| **透明属性** | **不透明实色（Opaque / Solid）** | **半透明（Alpha / Transparent）** |
| **浅色模式表现** | 相对 Default 变暗（`#F7F8F9`） | 相对底层变暗（`rgba(9, 30, 66, 0.06)`） |
| **暗色模式表现** | **继续变暗**（`#161A1D`，低于 Default `#1D2125`） | **反而变亮**（`rgba(161, 189, 217, 0.08)`） |
| **适用场景** | 仅放在 Default 表面上，作为分组凹槽底（如看板列底槽） | 按钮、标签、列表项等需随所处 `Default`/`Raised`/`Overlay` 层级自动适配的容器 |

### 1.7 无障碍对比度标准（WCAG AA）`[官方明文]`
- **正文及小于 `24px` 的文本**：与背景对比度必须 **`≥ 4.5:1`**（WCAG 1.4.3）。
- **`≥ 24px` 大字号文本及所有理解界面必需的 UI 图形/边界/状态图标**：对比度必须 **`≥ 3:1`**（WCAG 1.4.11）。
- **暗色模式独立验收红线**：切勿假设浅色模式达标就代表暗色模式达标，**必须单独校验暗色模式下 `Overlay`（`#282E33`）表面上的文字、次要文字（`#9FADBC`）与图标对比度** `[官方明文]`。

---

## 第二部分：完整字体排印手册（Typography）

### 2.1 官方字体家族职责划分与 Web 中文适配 `[官方明文]` + `[Web 适配建议]`
| 字体家族 | 官方定位与适用范围 | 推荐 Web CSS 回退栈 `[Web 适配建议]` |
|---|---|---|
| **Atlassian Sans** | 所有产品应用内 UI（标题、正文、按钮、表格、指标）的唯一首选字体，确保跨浏览器与跨产品一致体验 `[官方明文]` | `"Atlassian Sans", system-ui, "Segoe UI", "PingFang SC", "Hiragino Sans GB", "Noto Sans SC", sans-serif` |
| **Atlassian Mono** | 代码块、行内代码、Issue Key（如 `PROJ-1042`）、版本号与哈希值 `[官方明文]` | `"Atlassian Mono", ui-monospace, Menlo, Consolas, "Liberation Mono", monospace` |
| **Charlie Sans** | 仅用于对外品牌与市场营销页面，**不进入**常规产品应用内部 `[官方明文]` | `"Charlie Sans", "Atlassian Sans", system-ui, sans-serif` |

### 2.2 官方 `rem` 响应式全字阶表 `[官方明文]`
> 所有排印 Token 均基于 `rem`（浏览器默认 `1rem = 16px`），用户调整浏览器根字号时整套字阶与行高同步等比缩放，满足无障碍阅读需求。

#### Heading（标题字阶）
| Token | Font Weight | Font Size | Line Height | 典型使用场景 |
|---|---|---|---|---|
| `font.heading.xxlarge` | Bold (700) | `2rem` (`32px`) | `2.25rem` (`36px`) | 品牌营销与顶层展示大标题 |
| `font.heading.xlarge` | Bold (700) | `1.75rem` (`28px`) | `2rem` (`32px`) | 应用级页面主标题（如文档页 `h1`） |
| `font.heading.large` | Bold (700) | `1.5rem` (`24px`) | `1.75rem` (`28px`) | 应用页面标题、设置表单主标题 |
| `font.heading.medium` | Bold (700) | `1.25rem` (`20px`) | `1.5rem` (`24px`) | 空间宽松的大组件标题（如 **Modal Dialog**），与 Body M 完美配对 |
| `font.heading.small` | Bold (700) | `1rem` (`16px`) | `1.25rem` (`20px`) | 卡片标题、分组区块标题、面板标题 |
| `font.heading.xsmall` | Bold (700) | `0.875rem` (`14px`) | `1.25rem` (`20px`) | 紧凑组件标题（如 **Flag**、侧栏小节头） |
| `font.heading.xxsmall` | Bold (700) | `0.75rem` (`12px`) | `1rem` (`16px`) | 极细微分组头、小字注脚配对（克制使用） |

#### Body（正文字阶）
| Token | Font Weight | Font Size | Line Height | 段距（Figma 参照 / Stack 推荐） | 典型使用场景 |
|---|---|---|---|---|---|
| `font.body.large` | Regular (400) | `1rem` (`16px`) | `1.5rem` (`24px`) | `1rem` (`16px` / `space.200`) | **长文档阅读**（Wiki、博客、规范说明） |
| **`font.body`（默认）** | Regular (400) | **`0.875rem` (`14px`)** | **`1.25rem` (`20px`)** | `0.75rem` (`12px` / `space.150`) | **常规应用正文、组件描述、表格单元格、Flag 主说明** |
| `font.body.small` | Regular (400) | `0.75rem` (`12px`) | `1rem` (`16px`) | `0.5rem` (`8px` / `space.100`) | 次级辅助信息、时间戳、校验提示、细则（克制使用） |

#### Metric（核心指标数字字阶）
| Token | Font Weight | Font Size | Line Height | 典型使用场景 |
|---|---|---|---|---|
| `font.metric.large` | Bold (700) | `1.75rem` (`28px`) | `2rem` (`32px`) | 仪表盘顶部核心 KPI 主数值 |
| `font.metric.medium` | Bold (700) | `1.5rem` (`24px`) | `1.75rem` (`28px`) | 常规统计卡片数值、冲刺速率数字 |
| `font.metric.small` | Bold (700) | `1rem` (`16px`) | `1.25rem` (`20px`) | 紧凑摘要行内重点统计数字 |

> **Metric 使用原则** `[官方明文]` + `[Web 适配建议]`：仅在需要突出关键量化结果（如未解决缺陷数、迭代完成率、SLA 达标率）时使用 `font.metric.*`，建议在 Web CSS 中叠加 `font-variant-numeric: tabular-nums` 保证多卡与表格列中数字等宽对齐；普通列表编号或正文内数字继续使用 `font.body`。

#### Code（代码字阶）
| 形态 | Token | Font Weight | Font Size | Line Height | 说明 |
|---|---|---|---|---|---|
| **代码块** | `font.code` | Regular (400) | `12px` (`0.75rem`) | `20px` (`1.25rem`) | 专用于 Code Block 组件 |
| **行内代码** | `font.code` (inline) | Regular (400) | **父容器字号的 `87.5%`**（如父级 `14px` → `12.25px`） | **`1em`**（等于自身字号） | 跟随所在段落动态缩放，不撑裂正文行高 |

### 2.3 排印秩序、字重与段落间距工程纪律 `[官方明文]`
1. **严格的语义标题层级（`<h1>–<h6>`）**：
   - 每个页面**只允许存在 1 个 `<h1>`**（通常为页面主标题）。
   - 标题标签必须按降序连续递进（`h1 → h2 → h3`），**严禁跳级**（例如 `h2` 下面直接写 `h4`），保障屏幕阅读器与键盘用户的文档大纲导航。
   - 用真实的 Heading 组件与标题样式引入新内容区块，不要用“把普通段落加粗加大”来伪造标题。
2. **Body 三档字重与线性图标匹配法则**：
   - **`Regular (400)`**：用于常规大段正文，与粗体标题形成清晰层级反差。
   - **`Medium (500)`**：**核心细节规范**——绝大多数交互组件（按钮、导航项、选项卡、下拉菜单项、表头）以及**凡文字紧邻线性图标（Line Icon）出现时，统一使用 `Medium (500)`**，使文字笔画粗细与图标描边视觉重量完全匹配。
   - **`Bold (700)`**：仅在局部必须与周边正文区分强调时克制使用，切勿成段加粗。
3. **段落间距严禁硬编码 `margin-bottom`**：
   - 官方指出段距仅作为 Figma 文本样式辅助属性存在；在代码中，**每个段落应作为独立的文本元素渲染，并交由 `Stack` 布局原语通过 `space` 令牌统一管理段距**（Body L 用 `space.200 16px`，Body M 用 `space.150 12px`，Body S 用 `space.100 8px`）。

### 2.4 中文 Web 排印落地适配 `[Web 适配建议]`
- **行高与汉字密度**：ADS 的 `font.body`（`14px / 20px`，1.43 倍行高）与 `font.body.large`（`16px / 24px`，1.5 倍行高）天然适配中文高密度阅读，无需强行改大字号；中文长文档（Confluence 风格）坚持 `16px / 24px` 配 `Fixed-narrow (864px)` 约束，单行汉字约 38–46 字，扫描节奏最舒适。
- **字重映射**：部分中文系统字体缺少 `500` 字重回退时，确保字体栈包含 `"PingFang SC"` / `"Noto Sans SC"`；若目标平台在 `500` 上与 `400` 难以区分，仅在按钮/表头等需要配线图标的场景确认渲染权重，切勿全局上调为 `700`。
- **数字与英文编号**：Jira Issue Key（如 `ENG-2418`）、Git Commit SHA 与 API 字段统一用 `var(--ds-font-family-mono)` 渲染，避免比例字体导致视觉参差。

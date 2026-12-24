# IBM Carbon v11 · 色彩、主题与字体排印深度手册

> **依据标注**：`[官方明文]`（IBM Carbon v11 官方文档与 `@carbon/themes` / `@carbon/type` 直接规定）、`[示例归纳]`（从 Carbon 官方组件图例与产品范例提炼）、`[Web 适配建议]`（在通用 Web 前端及中文场景中复现 Carbon 规范时的工程落地建议）。
> **配合资源**：完整 CSS 变量实现见 [resources/tokens.css](../resources/tokens.css)。

---

## 一、色彩哲学与四套官方主题

### 1.1 色彩解剖与语义边界 `[官方明文]`（来源：Carbon · Color）
Carbon 的默认主题全部派生自 **IBM Design Language Color Palette**：
- **中性灰家族占绝对主导**：界面骨架、空间层次与内容分区全部依靠中性灰的明度微差构建，严禁无意义的多彩块面装饰。
- **Core Blue（Blue 60 `#0F62FE`）专职主动作与链接**：它是全 IBM 产品生态中唯一的主操作色，使视觉焦点自然汇聚于“下一步行动”。
- **额外色彩极度克制**：除主蓝外，其他色相仅用于告警状态（Support Tokens）、数据可视化（Data Visualization Palettes）与有限的分类 Tag。

### 1.2 Theme / Token / Role / Value 四元架构 `[官方明文]`（来源：Carbon · Themes）
| 术语 | 定义 | 工程约束 |
|---|---|---|
| **Theme** | 赋予各 Token 具体色值的视觉集合（如 White、Gray 100） | 按背景底色命名，共 4 套官方默认主题 |
| **Token** | 基于语义角色的标识符（如 `$layer-01`、`$border-subtle-01`） | 跨主题完全通用，代码中禁止硬编码十六进制色值 |
| **Role** | Token 在界面中的系统性用途 | 跨主题**不可更改**（如 `$text-secondary` 永远用于辅助/次级文本） |
| **Value** | 主题为 Token 绑定的实际色值（Hex / RGBA） | 随主题动态切换（如 `$text-secondary` 在浅色取 Gray 70，在深色取 Gray 30） |

### 1.3 四套官方主题与 Layering Model（无阴影分层模型） `[官方明文]`（来源：Carbon · Color & Themes）
Carbon 明确**摒弃静态投影堆叠**，改用中性灰的 **Layering Model** 界定容器嵌套深度。浅色主题与深色主题的叠加规律截然不同：

| 主题名称 | CSS 选择器 | `$background` | `$layer-01` | `$layer-02` | `$layer-03` | `$field-01` | 表面色区间（启用态） | 文字/图标区间 | 典型基调 |
|---|---|---|---|---|---|---|---|---|---|
| **White（默认浅色）** | `:root` / `white` | `#FFFFFF` (White) | `#F4F4F4` (Gray 10) | `#FFFFFF` (White) | `#F4F4F4` (Gray 10) | `#F4F4F4` | White ~ Gray 20 | Gray 100 ~ Gray 60 | 极简清透、文档与通用产品 |
| **Gray 10（浅灰底）** | `g10` | `#F4F4F4` (Gray 10) | `#FFFFFF` (White) | `#F4F4F4` (Gray 10) | `#FFFFFF` (White) | `#FFFFFF` | White ~ Gray 20 | Gray 100 ~ Gray 60 | 磁贴/仪表盘分块清晰的工作台 |
| **Gray 90（柔和深色）** | `g90` | `#262626` (Gray 90) | `#393939` (Gray 80) | `#525252` (Gray 70) | `#6F6F6F` (Gray 60) | `#393939` | Gray 100 ~ Gray 70 | White ~ Gray 50 | 长时间盯屏的开发与运维控制台 |
| **Gray 100（深黑底）** | `g100` / `dark` | `#161616` (Gray 100) | `#262626` (Gray 90) | `#393939` (Gray 80) | `#525252` (Gray 70) | `#262626` | Gray 100 ~ Gray 70 | White ~ Gray 50 | 极致对比、安全态势与监控大屏 |

#### 两条不可逾越的分层铁律 `[官方明文]`
1. **浅色主题（White / Gray 10）严格在 White 与 Gray 10 之间交替，严禁使用中间灰（Midtones）**：
   - White 主题顺序：`White → Gray 10 → White → Gray 10`；
   - Gray 10 主题顺序：`Gray 10 → White → Gray 10 → White`；
   - 不得把 Gray 30 / Gray 40 / Gray 50 作为浅色卡片或容器静置底色，否则界面瞬间发灰、发脏。
2. **深色主题（Gray 90 / Gray 100）每叠加一层提亮 1 档，严禁出现比底色更暗的组件**：
   - Gray 90 主题顺序：`Gray 90 → Gray 80 → Gray 70 → Gray 60`；
   - Gray 100 主题顺序：`Gray 100 → Gray 90 → Gray 80 → Gray 70`；
   - 除非明确处于高对比反色模式，否则禁止在深色表面上放置比父背景更暗的静置组件。

### 1.4 高对比瞬间（High Contrast Moments）与内联主题 `[官方明文]`
Carbon 允许有节制地在浅色页面中植入深色组件（或反之），用于强效聚焦或塑造 IBM 标志性的工业张力：
- **主题内置反色 Token**：例如 Tooltip 使用 `$background-inverse` + `$text-inverse`（浅色页中呈深灰底白字，深色页中呈浅灰底黑字）。
- **Inline Theming（内联主题）**：最经典实践是**浅色页面（White / Gray 10）顶部叠加 Gray 100（`#161616`）的 48px UI Shell Header**，在页面顶缘拉出一条刀锋般锐利的视觉锚定线。

---

## 二、Token 分组与 5 大交互状态精确步进法则

### 2.1 十组 Core Tokens 与 Component Tokens `[官方明文]`（来源：Carbon · Color）
| Token 分组 | 作用域 | 是否含 Layering 分级 | 典型令牌示例 |
|---|---|---|---|
| **Background** | 页面主画布与反向背景 | 否 | `$background`、`$background-hover`、`$background-inverse` |
| **Layer** | 嵌套容器背景 | 是（`-01/-02/-03`） | `$layer-01`、`$layer-hover-01`、`$layer-selected-01` |
| **Field** | 表单输入框、下拉框底色 | 是（`-01/-02/-03`） | `$field-01`、`$field-02`、`$field-hover-01` |
| **Border** | 分隔线、容器细边、输入底边 | 是（`-00/-01/-02/-03`） | `$border-subtle-01`、`$border-strong-01`、`$border-interactive` |
| **Text** | 各级排印文本色 | 否 | `$text-primary`、`$text-secondary`、`$text-helper`、`$text-disabled` |
| **Link** | 独立链接与行内链接 | 否 | `$link-primary`（浅 Blue 60 / 深 Blue 40）、`$link-inverse` |
| **Icon** | 图标与象形图（Pictograms） | 否 | `$icon-primary`、`$icon-secondary`、`$icon-on-color` |
| **Support** | 通知、校验与状态指示 | 否 | `$support-error`、`$support-warning`、`$support-success`、`$support-info` |
| **Focus** | 键盘/语音焦点轮廓 | 否 | `$focus`、`$focus-inset`、`$focus-inverse` |
| **Skeleton** | 骨架屏占位色 | 否 | `$skeleton-background`、`$skeleton-element` |

> **Component Tokens 边界 `[官方明文]`**：`Button`、`Tag`、`Notification` 拥有专属组件令牌（如 `$button-primary`、`$button-secondary`），**严禁跨组件挪用**（例如不可用 `$button-primary` 给普通文字或卡片边框上色）。另有独立全局令牌 `$overlay`、`$highlight`、`$interactive`。

### 2.2 交互态明暗方向总则与 5 大状态步进表 `[官方明文]`
所有交互色变化均遵守统一的明暗极性规则：
- **基准色位于 `Black ~ Gray 70`（深色区间）**：交互态**变亮**；
- **基准色位于 `Gray 60 ~ White`（浅色区间）**：交互态**变暗**。

| 交互状态 | 步进幅度 | 官方机制与精确示例 | 文本/图标联动与例外规则 |
|---|---|---|---|
| **Hover** | **专属半档（Half step）** | 使用独立于 10 级主色阶之外的半步色：如 Gray 10 (`#F4F4F4`) → `#E8E8E8`（色阶 15）；Blue 60 (`#0F62FE`) → `#0353E9`；Gray 80 (`#393939`) → `#474747` | **Hover 色值禁止用于非 Hover 场景**；次要文字/图标（`$text-secondary` / `$icon-secondary`）在 Hover 时同步升至 `$text-primary` / `$icon-primary` |
| **Selected** | **整 1 档（1 full step）** | Gray 10 → Gray 20 (`#E0E0E0`)；Gray 100 → Gray 90 (`#262626`)；Gray 90 → Gray 80 (`#393939`) | 例外：**White 与 Gray 10 共用同一 Selected 值**；**Black 与 Gray 100 共用同一 Selected 值**；次要文字/图标同步升至主色 |
| **Active** | **整 2 档（2 full steps）** | Blue 60 (`#0F62FE`) → Blue 80 (`#002D9C`)；Gray 10 → Gray 30 (`#C6C6C6`)；Gray 90 → Gray 70 (`#525252`) | 例外：**White 与 Gray 10 共用同一 Active 值**；**Black 与 Gray 100 共用同一 Active 值** |
| **Focus** | **2px 硬朗边框** | 浅色主题统一 **2px Blue 60 (`#0F62FE`)**；深色主题统一 **2px White (`#FFFFFF`)**；高对比区改用 `$focus-inverse` | 必须满足 **≥ 3:1** 对比度；在实色按钮（如蓝色 Primary Button）上须加 **1px `$focus-inset`** 内隔边（白色/深黑）防止与按钮底色融合 |
| **Disabled** | **一律转入 Gray 家族** | 无论原组件是什么色相，禁用态全部褪去色相进入灰色阶：浅色用 `White ~ Gray 50`，深色用 `Gray 90 ~ Gray 40` | 完全移除 Hover/Focus 响应；**不适用 WCAG 对比度强制门槛**，通过刻意褪色表明不可操作 |

---

## 三、对比度步进硬规则、告警色与数据可视化色板

### 3.1 IBM 12 级色阶对比度步数表 `[官方明文]`（来源：Carbon · Color Accessibility）
IBM 色板由 **Black + 10 级色阶（100 → 10）+ White** 共 12 档构成。WCAG 要求：`< 24px` 小字 **≥ 4.5:1**，`≥ 24px` 大字及图形元素 **≥ 3:1**。只需对照以下步数跨度即可在任意色相间快速保证无障碍合规：

| Color 1（起始色阶） | Color 2（满足 4.5:1 对比度范围与最小步数） | Color 2（满足 3:1 对比度范围与最小步数） |
|---|---|---|
| **Black** | `50` ~ `White`（跨 **6** 步） | `60` ~ `White`（跨 **5** 步） |
| **100** | `50` ~ `White`（跨 **5** 步） | `60` ~ `White`（跨 **4** 步） |
| **90** | `50` ~ `White`（跨 **4** 步） | `60` ~ `White`（跨 **3** 步） |
| **80** | `40` ~ `White`（跨 **4** 步） | `50` ~ `White`（跨 **3** 步） |
| **70** | `30` ~ `White`（跨 **4** 步） | `40` ~ `White`（跨 **3** 步） |
| **60** | `20` ~ `White`（跨 **4** 步） | `20` ~ `White`（跨 **4** 步） |
| **50** | `90` ~ `Black`（跨 **4** 步） | `80` ~ `Black`（跨 **3** 步） |
| **40** | `80` ~ `Black`（跨 **4** 步） | `70` ~ `Black`（跨 **3** 步） |
| **30** | `70` ~ `Black`（跨 **4** 步） | `70` ~ `Black`（跨 **4** 步） |
| **20** | `70` ~ `Black`（跨 **5** 步） | `60` ~ `Black`（跨 **4** 步） |
| **10** | `60` ~ `Black`（跨 **5** 步） | `50` ~ `Black`（跨 **4** 步） |
| **White** | `60` ~ `Black`（跨 **6** 步） | `50` ~ `Black`（跨 **5** 步） |

### 3.2 Support 告警色与 Data Visualization 色板 `[官方明文]` + `[示例归纳]`
- **Support 语义色（明暗主题自适应提亮）**：

| Token | 语义 | White / Gray 10（浅色主题） | Gray 90 / Gray 100（深色主题） |
|---|---|---|---|
| `$support-error` | 错误 / 危险 / 阻断 | Red 60 (`#DA1E28`) | Red 50 (`#FA4D56`) |
| `$support-warning` | 常规警告 | Yellow 30 (`#F1C21B`) | Yellow 30 (`#F1C21B`) |
| `$support-success` | 成功 / 正常 | Green 50 (`#24A148`) | Green 40 (`#42BE65`) |
| `$support-info` | 信息提示 | Blue 70 (`#0043CE`) | Blue 50 (`#4589FF`) |
| `$support-caution-major` | 严重警告（数据可视化） `[官方明文]` | Orange 40 (`#FF832B`) | Orange 40 (`#FF832B`) |

- **Data Visualization 14 色 Categorical 分类色板 `[官方明文]`**：用于彼此无关联的离散数据分类，**必须严格按官方序号 1 → 14 依次取色**，避免相近色相邻导致色盲/低辨识度：
  `1. Purple 70 (#6929C4)` → `2. Cyan 50 (#1192E8)` → `3. Teal 70 (#005D5D)` → `4. Magenta 70 (#9F1853)` → `5. Red 50 (#FA4D56)` → `6. Red 90 (#570408)` → `7. Green 60 (#198038)` → `8. Blue 80 (#002D9C)` → `9. Magenta 50 (#EE538B)` → `10. Yellow 50 (#B28600)` → `11. Teal 50 (#009D9A)` → `12. Cyan 90 (#012749)` → `13. Orange 70 (#8A3800)` → `14. Purple 50 (#A56EFF)`。
- **图表无障碍铁律 `[官方明文]`**：图表图形边界与底色至少达到 `3:1`；绝不单独依赖颜色传递状态，需同步配合形状、图标或数值标签。

---

## 四、字体排印深度手册（Typography）

### 4.1 IBM Plex 家族与中英文 Web 字体栈 `[官方明文]` + `[Web 适配建议]`
- **`IBM Plex Sans`**：全部数字产品 UI 正文、按钮、标签、表单与标题的首选无衬线字体。
- **`IBM Plex Mono`**：代码块、终端输出、日志流、IP/哈希、资源配额、表格统计数字与金融/监控指标（强化工程精确感与列对齐）。
- **`IBM Plex Serif`**：社论文章、白皮书、引用块或需要编辑出版物氛围的长文区块。
- **中文 Web 字体栈建议 `[Web 适配建议]`**：
  - 无衬线：`"IBM Plex Sans", "Noto Sans SC", "PingFang SC", "Hiragino Sans GB", "Helvetica Neue", Arial, sans-serif`（让拉丁字母与数字优先命中 IBM Plex Sans，汉字平滑回退至几何直黑体）。
  - 等宽：`"IBM Plex Mono", ui-monospace, "SFMono-Regular", Menlo, Consolas, monospace`（在表格数值列加 `font-variant-numeric: tabular-nums;` 确保小数点垂直齐列）。

### 4.2 IBM 数学方程字阶（17 级完整表） `[官方明文]`（来源：Carbon · Typography）
以基准 $y_0 = 12\text{px}$ 为起点，Carbon 全部字号由单一数学方程生成，每 4 级步长递增 `+2px`：
$$X_n = X_{n-1} + \left(\left\lfloor \frac{n - 2}{4} \right\rfloor + 1\right) \times 2$$

| 级数 $n$ | CSS Token | `rem` | `px` | 步进增量 | 典型角色定位 `[示例归纳]` |
|---|---|---|---|---|---|
| 1 | `--cds-type-scale-01` | `0.75rem` | `12px` | 基准 | Label、Helper text、Legal、Code-01、Compact 元数据 |
| 2 | `--cds-type-scale-02` | `0.875rem` | `14px` | `+2px` | **Productive 基准正文**（`body-01` / `body-compact-01` / `heading-01`） |
| 3 | `--cds-type-scale-03` | `1rem` | `16px` | `+2px` | **Expressive 基准正文**（`body-02` / `heading-02`） |
| 4 | `--cds-type-scale-04` | `1.125rem` | `18px` | `+2px` | 小号副标题 / 引导语 |
| 5 | `--cds-type-scale-05` | `1.25rem` | `20px` | `+2px` | `heading-03`（卡片/面板/弹窗主标题） |
| 6 | `--cds-type-scale-06` | `1.5rem` | `24px` | `+4px` | 过渡级展示 / 紧凑页头标题 |
| 7 | `--cds-type-scale-07` | `1.75rem` | `28px` | `+4px` | `heading-04`（Productive 页面主标题 / 大区块标题） |
| 8 | `--cds-type-scale-08` | `2rem` | `32px` | `+4px` | `heading-05`（产品 Leadspace 标题 / KPI 核心数字） |
| 9 | `--cds-type-scale-09` | `2.25rem` | `36px` | `+4px` | Expressive 中屏章节标题 |
| 10 | `--cds-type-scale-10` | `2.625rem` | `42px` | `+6px` | `heading-06`（Expressive 桌面主标题 / 大屏 KPI） |
| 11 | `--cds-type-scale-11` | `3rem` | `48px` | `+6px` | Expressive 宽屏标题 |
| 12 | `--cds-type-scale-12` | `3.375rem` | `54px` | `+6px` | `heading-07`（大型专题首屏标题） |
| 13 | `--cds-type-scale-13` | `3.75rem` | `60px` | `+6px` | 宽屏编辑主视觉标题 |
| 14 | `--cds-type-scale-14` | `4.25rem` | `68px` | `+8px` | 大屏展示字（Fluid Display） |
| 15 | `--cds-type-scale-15` | `4.75rem` | `76px` | `+8px` | 大屏展示字（Fluid Display） |
| 16 | `--cds-type-scale-16` | `5.25rem` | `84px` | `+8px` | 超大屏展示字（Fluid Display） |
| 17 | `--cds-type-scale-17` | `5.75rem` | `92px` | `+8px` | 极限展示字（Fluid Display Max） |

### 4.3 Productive (`-01`) vs Expressive (`-02`) 双字集对照表 `[官方明文]`
| 维度 | Productive 字集（后缀 `-01`） | Expressive 字集（后缀 `-02`） |
|---|---|---|
| **核心场景** | 企业软件控制台、表单、数据表、配置向导、密集工具区 | 技术文档站长文阅读、营销/专题落地页、引导门户 |
| **基准正文** | `14px`（`0.875rem`）紧凑高效 | `16px`（`1rem`）舒展易扫读 |
| **标题响应机制** | **Fixed Headings（固定字号）**：跨断点保持不变，稳定操作预期 | **Fluid Headings（响应式字号）**：随 `sm/md/lg/xlg/max` 断点自动跃升放大 |
| **Utility / Body 令牌** | `label-01 (12/16)`、`helper-text-01 (12/16)`、`code-01 (12/16)`、`body-compact-01 (14/18)`、`body-01 (14/20)` | `label-02 (14/18)`、`helper-text-02 (14/18)`、`code-02 (14/20)`、`body-compact-02 (16/22)`、`body-02 (16/24)` |
| **Heading 令牌** | `heading-compact-01 (14/18, 600)`、`heading-01 (14/20, 600)`、`heading-02 (16/24, 600)`、`heading-03 (20/28, 400)`、`heading-04 (28/36, 400)`、`heading-05 (32/40, 400)` | `fluid-heading-03 (20→24)`、`fluid-heading-04 (28→32)`、`fluid-heading-05 (32→42→54)`、`fluid-heading-06 (32→42→60)` |

> **关键混用禁区 `[官方明文]`**：不要在后台操作页里塞入 `Expressive` 的巨大响应式标题，否则会打断任务心流；但可在**同一产品的不同区域按需分域**（例如左侧配置区用 Productive，右侧长篇说明文档用 Expressive）。

### 4.4 字重、斜体、字色纪律与中文适配 `[官方明文]` + `[Web 适配建议]`
1. **三档字重纪律 `[官方明文]`**：数字产品仅推荐使用 **`Light (300)`**、**`Regular (400)`**、**`Semibold (600)`**（不推荐滥用 700/800 超粗黑体）：
   - `Semibold (600)` 专用于小号区段标题（`14px–16px`）、表头与关键状态强调，**严禁用于长段落正文**；
   - **大号细字层级反转原则**：当标题字号显著大于次级标题（如 `32px / 42px` Leadspace 标题配 `14px` Semibold 区块头）时，采用 `Regular (400)` 甚至 `Light (300)` 反而比粗体更具层级权威与冷峻精密的工业气质。
2. **斜体克制 `[官方明文]`**：三档字重均有斜体，但仅限句中强调专有名词、设备名、技术术语或图注，不用于大段正文。
3. **字色纪律 `[官方明文]`**：
   - 正文与标题一律保持中性灰（`$text-primary` / `$text-secondary`）；
   - 蓝色（`$link-primary`）仅授予可点击链接与主操作；
   - 次要操作文字使用 `$text-primary`（浅色 Gray 100）搭配图标；
   - 其他彩色文字仅限代码高亮、校验错误（`$text-error`）与状态指示。
4. **中文排印适配 `[Web 适配建议]`**：
   - 中文字符笔画密集，在 `12px–14px` 正文中 `line-height` 可在官方基准上宽裕 `+2px`（如 `14px/22px`、`16px/26px`），避免多行中文粘连；
   - 中文标题在 `1x` 非视网膜屏上慎用 `Light (300)`（易发虚），建议 ≥ `32px` 大标题用 `300/400`，`14px–24px` 中文标题统一用 `Regular (400)` 或 `Semibold (600)`；
   - 严禁给中文设置过大的负字距或全大写转换（`text-transform: uppercase` 仅限英文标签）。

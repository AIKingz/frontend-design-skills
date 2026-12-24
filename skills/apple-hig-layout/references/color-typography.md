# 色彩与字体排印深度手册（Color & Typography）

> 本分册深入展开 Apple Human Interface Guidelines (HIG) 的**色彩系统**与**字体排印系统**，配套令牌定义见 [`../resources/tokens.css`](../resources/tokens.css)。
> **依据标注**：`[官方明文]`（Apple HIG 官方 DocC 2025–2026）、`[示例归纳]`（系统界面实践归纳）、`[Web 适配建议]`（现代 Web CSS 工程映射）、`[官方未覆盖]`（官方未提供固定值）。

---

## 一、完整色彩架构（Color）

### 1.1 Dynamic System Colors 语义哲学 `[官方明文]`
来源：HIG · Color · Best practices & System colors

- **按语义而非色值调用**：Apple 强调系统色表仅供设计参考，原生开发严禁硬编码十六进制，而应调用 `Color`（SwiftUI）/ `UIColor`（UIKit）/ `NSColor`（AppKit）动态 API，使其自动响应 Light Mode、Dark Mode、Increase Contrast 与 Vibrancy。在 Web 中应通过 `--apple-*` 语义 CSS 变量模拟这套动态层。`[官方明文]` + `[Web 适配建议]`
- **绝不重定义语义角色**：不能把 `separator` 当文本色、也不能把 `secondaryLabel` 当背景色；同样，绝不用同一颜色表达两种不同语义（例如用品牌色表示无边框可点按钮的同时，又拿它装饰普通静态标题）。`[官方明文]`
- **包容性与非单色依赖**：绝不能仅靠颜色区分对象、表示可交互性或传达关键状态，必须叠加文字标签或图标形状（如 `SF Symbols`）以照顾色盲与低视力用户；并注意跨文化色彩含义差异（如红色在不同地区的警示/正向含义）。`[官方明文]`
- **强制提供全模式变体**：即使应用仅主打单一外观模式，自定义颜色也必须同时提供 Light、Dark 及各自对应的 Increase Contrast 变体，以支撑 `Liquid Glass` 的自适应明暗切换。`[官方明文]`

### 1.2 System vs Grouped 背景三阶与 Dark Mode 深度机制 `[官方明文]` + `[Web 适配建议]`
来源：HIG · Color · iOS/iPadOS & HIG · Dark Mode

Apple 在 iOS/iPadOS 中定义两套三阶动态背景色，通过“底色对比”而非“重阴影”建立视觉层次：

| 背景体系 | 一阶（Primary） | 二阶（Secondary） | 三阶（Tertiary） | 典型适用场景 |
|---|---|---|---|---|
| **System Background** | 整体画布底色（`systemBackground`） | 在整体视图内分组内容（`secondarySystemBackground`） | 在二阶容器内进一步细分小组（`tertiarySystemBackground`） | 文档编辑、详情阅读、非分组列表、工作台主画布 |
| **Grouped Background** | 整体分组列表底布（`systemGroupedBackground`） | 浮在底布上的分组卡片块（`secondarySystemGroupedBackground`） | 二阶分组块内的次级子块（`tertiarySystemGroupedBackground`） | 系统设置、表单分组、Inset Grouped 列表 |

- **Dark Mode 的 `Base` vs `Elevated` 法则** `[官方明文]`：
  - 深色模式不是简单的“反色”。iOS/iPadOS 在深色模式下区分 **Base（基底，偏纯黑 `#000000`）** 与 **Elevated（抬升，偏深灰 `#1C1C1E` → `#2C2C2E` → `#3A3A3C`）** 两套背景：层级越靠前（如 Sheet、Popover、多任务前景窗），底色越浅以产生“向前浮起”的深度感。
  - macOS 桌面窗口在深色模式下的窗口基底偏深灰（`--apple-bg-window: #1E1E1E`），且开启 Graphite 强调色时会触发 **Desktop Tinting（桌面微染）**，让中性状态窗口与控件轻微吸收桌面壁纸色相以保持和谐；仅在中性态控件使用微透明，有色状态控件禁透明以防色偏。`[官方明文]` + `[示例归纳]`
  - **尊重系统级外观设置**：HIG 明确反对在应用内强行提供与系统冲突的独立明暗开关，应默认跟随系统（Web 用 `@media (prefers-color-scheme: dark)`），仅在极少数沉浸媒体/行情类应用（如 Stocks）采用常驻深色模式；深色模式下若内嵌白底图片，应适度柔化压暗白底避免刺眼发光。`[官方明文]`

### 1.3 12 个系统色完整规格表 `[官方明文]`
来源：HIG · Color · Specifications · System colors（2025 年 6 月更新版；visionOS 默认采用 Default dark 色值）

| 颜色名 | SwiftUI API | Default (Light) | Default (Dark) | Increased Contrast (Light) | Increased Contrast (Dark) | 典型语义用途 `[示例归纳]` |
|---|---|---|---|---|---|---|
| **Red** | `red` | `#FF383C` (`255, 56, 60`) | `#FF4245` (`255, 66, 69`) | `#E9152D` (`233, 21, 45`) | `#FF6165` (`255, 97, 101`) | 破坏性操作、错误、通知角标 |
| **Orange** | `orange` | `#FF8D28` (`255, 141, 40`) | `#FF9230` (`255, 146, 48`) | `#C55300` (`197, 83, 0`) | `#FFA056` (`255, 160, 86`) | 警告、提醒、待处理标记 |
| **Yellow** | `yellow` | `#FFCC00` (`255, 204, 0`) | `#FFD600` (`255, 214, 0`) | `#A16A00` (`161, 106, 0`) | `#FEDF43` (`254, 223, 67`) | 收藏、星标、VIP 重点标记 |
| **Green** | `green` | `#34C759` (`52, 199, 89`) | `#30D158` (`48, 209, 88`) | `#008932` (`0, 137, 50`) | `#4AD968` (`74, 217, 104`) | 成功、已开启 Switch、健康正向 |
| **Mint** | `mint` | `#00C8B3` (`0, 200, 179`) | `#00DAC3` (`0, 218, 195`) | `#008575` (`0, 133, 117`) | `#54DFCB` (`84, 223, 203`) | 清新分类标签、次级数据系列 |
| **Teal** | `teal` | `#00C3D0` (`0, 195, 208`) | `#00D2E0` (`0, 210, 224`) | `#008198` (`0, 129, 152`) | `#3BDDEC` (`59, 221, 236`) | 信息分类、辅助图表维度 |
| **Cyan** | `cyan` | `#00C0E8` (`0, 192, 232`) | `#3CD3FE` (`60, 211, 254`) | `#007EAE` (`0, 126, 174`) | `#6DD9FF` (`109, 217, 255`) | 天气/媒体/轻提示语义 |
| **Blue** | `blue` | `#0088FF` (`0, 136, 255`) | `#0091FF` (`0, 145, 255`) | `#1E6EF4` (`30, 110, 244`) | `#5CB8FF` (`92, 184, 255`) | 默认 App Accent、主操作、链接、选中态 |
| **Indigo** | `indigo` | `#6155F5` (`97, 85, 245`) | `#6D7CFF` (`109, 124, 255`) | `#564ADE` (`86, 74, 222`) | `#A7AAFF` (`167, 170, 255`) | 深度专题、智能/系统分类 |
| **Purple** | `purple` | `#CB30E0` (`203, 48, 224`) | `#DB34F2` (`219, 52, 242`) | `#B02FC2` (`176, 47, 194`) | `#EA8DFF` (`234, 141, 255`) | 创意/音频/个人定制分类 |
| **Pink** | `pink` | `#FF2D55` (`255, 45, 85`) | `#FF375F` (`255, 55, 95`) | `#E7124D` (`231, 18, 77`) | `#FF8AC4` (`255, 138, 196`) | 喜欢、音乐/健康活力强调 |
| **Brown** | `brown` | `#AC7F5E` (`172, 127, 94`) | `#B78A66` (`183, 138, 102`) | `#956D51` (`149, 109, 81`) | `#DBA679` (`219, 166, 121`) | 温暖中性分类、档案/书架 |

> 说明：`Blue` 在 2025 年 6 月 HIG 更新中由经典 `#007AFF / #0A84FF` 调整为 `#0088FF / #0091FF`；本包 [`tokens.css`](../resources/tokens.css) 同步采用官方最新 2025–2026 色值。

### 1.4 6 级 System Gray 与前景层级 `[官方明文]`
来源：HIG · Color · Specifications · iOS, iPadOS system gray colors

| 灰阶名 | UIKit API | Default (Light) | Default (Dark) | Increased Contrast (Light) | Increased Contrast (Dark) |
|---|---|---|---|---|---|
| **Gray** | `systemGray` | `#8E8E93` (`142, 142, 147`) | `#8E8E93` (`142, 142, 147`) | `#6C6C70` (`108, 108, 112`) | `#AEAEB2` (`174, 174, 178`) |
| **Gray 2** | `systemGray2` | `#AEAEB2` (`174, 174, 178`) | `#636366` (`99, 99, 102`) | `#8E8E93` (`142, 142, 147`) | `#7C7C80` (`124, 124, 128`) |
| **Gray 3** | `systemGray3` | `#C7C7CC` (`199, 199, 204`) | `#48484A` (`72, 72, 74`) | `#AEAEB2` (`174, 174, 178`) | `#545456` (`84, 84, 86`) |
| **Gray 4** | `systemGray4` | `#D1D1D6` (`209, 209, 214`) | `#3A3A3C` (`58, 58, 60`) | `#BCBCC0` (`188, 188, 192`) | `#444446` (`68, 68, 70`) |
| **Gray 5** | `systemGray5` | `#E5E5EA` (`229, 229, 234`) | `#2C2C2E` (`44, 44, 46`) | `#D8D8DC` (`216, 216, 220`) | `#363638` (`54, 54, 56`) |
| **Gray 6** | `systemGray6` | `#F2F2F7` (`242, 242, 247`) | `#1C1C1E` (`28, 28, 30`) | `#EBEBF0` (`235, 235, 240`) | `#242426` (`36, 36, 38`) |

前景动态四阶（`label` / `secondaryLabel` / `tertiaryLabel` / `quaternaryLabel`）、`placeholderText`、`separator`（微透底层）与 `opaqueSeparator`（不透明）构成信息主次；其中 `quaternaryLabel` 仅用于水印等极弱提示，**禁止放在 `thin` 或 `ultraThin` 标准材质之上**以防对比度失效。`[官方明文]`

### 1.5 Liquid Glass 着色纪律与禁忌 `[官方明文]`
来源：HIG · Color · Liquid Glass color

1. **默认无固有色**：Liquid Glass 默认透明吸色，随底层内容明暗自动在浅色/深色外观间切换；工具栏与标签栏图标/文案默认采用**单色（monochromatic）**方案（亮底深字、暗底浅字）。
2. **仅为主操作着色，且涂在背景而非文字上**：需要突出主 CTA（如 `Done`）时，将 App Accent 铺在**按钮背景**（类似染色玻璃效果），而非只给文字/图标上色；**禁止同时给多个并列控件涂彩色背景**。
3. **富媒体页禁炫彩工具栏**：当内容层本身色彩丰富（摄影、封面、视频）时，工具栏与标签栏必须保持单色；仅当内容层整体偏中性单色（笔记、文档、邮件）时，用品牌 Accent 点亮全局可交互态与侧栏图标。
4. **控制层与静息态内容层防同色撞车**：滚动中偶发颜色重叠可接受，但在页面初始静息态（如滚动区顶部）必须确保内容层颜色与前景控件存在充足视觉分离。

### 1.6 Display P3 vs sRGB 与对比度红线 `[官方明文]`
- **广色域管理**：所有图片必须嵌入色彩配置文件；sRGB 保证跨屏准确，Display P3（16-bit/ch PNG）用于照片、视频与关键数据状态以呈现更饱满色阶；若两个相近 P3 色在 sRGB 屏上难以区分或渐变出现断层裁剪，应分别提供 P3 与 sRGB 双版本。`[官方明文]`
- **对比度下限与推荐目标**：所有前景色与背景色对比度**最低不得低于 `4.5:1`**；自定义前背景色及小字号场景**力争达到 `7:1`**；并须在 Dark Mode 单独或同时开启 `Increase Contrast` 与 `Reduce Transparency` 时实测可读性。`[官方明文]`
- **环境光与 True Tone 检验**：强光户外颜色显得偏暗偏淡，暗室环境颜色显得刺眼高饱和；阅读/相册/视频类应用可通过 `UIWhitePointAdaptivityStyle` 协调 True Tone 白点适配。`[官方明文]`

### 1.7 三类高频场景配色实战配方 `[示例归纳]` + `[Web 适配建议]`

| 场景类型 | 底色策略 | 强调色策略 | 控件层处理 |
|---|---|---|---|
| **中性内容/生产力工作台**（笔记、邮件、文档） | `90%+` 为 `--apple-bg-primary` 与 `--apple-bg-secondary` | 单一 `--apple-accent` 点亮选中行、链接、侧栏图标与唯一主按钮 | `Liquid Glass Regular` 悬浮侧栏与顶栏 |
| **富媒体浏览页**（相册、影音、创意资产） | 内容全出血铺满画布，弱化人工色块 | 工具栏/Tab 保持**单色**，避免与封面争色 | `Liquid Glass Clear`（亮画面叠 `--apple-glass-clear-dimming` 35% 暗层） |
| **沉浸暗色专业视图**（剪辑、监控、行情） | 常驻 `[data-theme="dark"]`（`#000000` + `#1C1C1E` 抬升面） | 仅用系统绿/红表达涨跌与关键状态，配图形符号防单色依赖 | 高透深色玻璃 + 柔化内嵌亮图防眩光 |

---

## 二、完整字体排印手册（Typography）

### 2.1 官方字体族矩阵与动态光学尺寸 `[官方明文]`
来源：HIG · Typography · Using system fonts

- **San Francisco (SF)** 无衬线家族：
  - `SF Pro`：iOS、iPadOS、macOS、tvOS、visionOS 系统默认字体；支持多字宽（含 Condensed / Expanded）。
  - `SF Compact`：watchOS 系统默认字体（小屏高辨识度平直侧壁）。
  - `SF Pro Rounded` / `SF Compact Rounded`：柔和圆润变体，用于与圆角 UI 呼应或赋予温和品牌语气（watchOS 表盘复杂功能默认使用）。
  - `SF Mono`：等宽变体，用于代码、终端、金额/指标对齐数字。
- **New York (NY)** 衬线家族：专为长文阅读、杂志编辑标题打造，可独立使用或与 SF 混排。
- **Dynamic Optical Sizes（动态光学尺寸）**：SF 与 NY 均以**可变字体（Variable Font）**提供，在运行时按每个字号连续插值字形结构与字距，替代了早年离散的 Text（`< 20pt`）/ Display（`≥ 20pt`）两套切分；但在静态设计稿或 Web 非可变回退字体中，仍需按官方 Tracking 表微调字距。`[官方明文]` + `[Web 适配建议]`
- **SF Symbols 字重同频**：SF Symbols 内置从 Ultralight 到 Black 的全套字重，自动与相邻 SF 文本基线和笔画粗细精确对齐，并随 Dynamic Type 同步缩放。`[官方明文]`

### 2.2 平台最小可读字号基线 `[官方明文]`
来源：HIG · Typography · Ensuring legibility

| 平台 | 默认正文字号（Default） | 最小允许字号（Minimum） | 说明 |
|---|---|---|---|
| **iOS / iPadOS** | `17 pt` | `11 pt` | Web 移动端优先贴近 `15px–17px` 正文 `[Web 适配建议]` |
| **macOS** | `13 pt` | `10 pt` | Web 桌面端因浏览器渲染习惯常用 `14px–15px` 正文 `[Web 适配建议]` |
| **visionOS** | `17 pt` | `12 pt` | 使用更粗字重并新增 Extra Large Title 1/2 |
| **watchOS** | `16 pt` | `12 pt` | 小屏极简优先 |
| **tvOS** | `29 pt` | `23 pt` | 远距客厅观看 |

### 2.3 macOS 与 iOS/iPadOS 完整内置字阶表 `[官方明文]`
来源：HIG · Typography · Specifications

#### macOS 内置 Text Styles（单位：`pt`）
| Text Style | 默认字重 | 字号 | 行高 | 强调字重（Emphasized） | Web 对应令牌 |
|---|---|---|---|---|---|
| **Large Title** | Regular (400) | `26 pt` | `32 pt` | Bold (700) | `--apple-mac-large-title-*` |
| **Title 1** | Regular (400) | `22 pt` | `26 pt` | Bold (700) | `--apple-mac-title1-*` |
| **Title 2** | Regular (400) | `17 pt` | `22 pt` | Bold (700) | `--apple-mac-title2-*` |
| **Title 3** | Regular (400) | `15 pt` | `20 pt` | Semibold (600) | `--apple-mac-title3-*` |
| **Headline** | Bold (700) | `13 pt` | `16 pt` | Heavy (800) | `--apple-mac-headline-*` |
| **Body** | Regular (400) | `13 pt` | `16 pt` | Semibold (600) | `--apple-mac-body-*` |
| **Callout** | Regular (400) | `12 pt` | `15 pt` | Semibold (600) | `--apple-mac-callout-*` |
| **Subheadline** | Regular (400) | `11 pt` | `14 pt` | Semibold (600) | `--apple-mac-subheadline-*` |
| **Footnote** | Regular (400) | `10 pt` | `13 pt` | Semibold (600) | `--apple-mac-footnote-*` |
| **Caption 1** | Regular (400) | `10 pt` | `13 pt` | Medium (500) | `--apple-mac-caption1-*` |
| **Caption 2** | Medium (500) | `10 pt` | `13 pt` | Semibold (600) | `--apple-mac-caption2-*` |

#### iOS / iPadOS Dynamic Type 字阶（默认 `Large` 与关键伸缩档位，单位：`pt`）
| Text Style | 默认字重 / 强调字重 | Medium | **Large (Default)** | xxxLarge | AX1 | AX5（最大无障碍） |
|---|---|---|---|---|---|---|
| **Large Title** | Regular / Bold | `33 / 40` | **`34 / 41`** | `40 / 48` | `44 / 52` | `60 / 70` |
| **Title 1** | Regular / Bold | `27 / 33` | **`28 / 34`** | `34 / 41` | `38 / 46` | `58 / 68` |
| **Title 2** | Regular / Bold | `21 / 26` | **`22 / 28`** | `28 / 34` | `34 / 41` | `56 / 66` |
| **Title 3** | Regular / Semibold | `19 / 24` | **`20 / 25`** | `26 / 32` | `31 / 38` | `55 / 65` |
| **Headline** | Semibold / Semibold | `16 / 21` | **`17 / 22`** | `23 / 29` | `28 / 34` | `53 / 62` |
| **Body** | Regular / Semibold | `16 / 21` | **`17 / 22`** | `23 / 29` | `28 / 34` | `53 / 62` |
| **Callout** | Regular / Semibold | `15 / 20` | **`16 / 21`** | `22 / 28` | `26 / 32` | `51 / 60` |
| **Subhead** | Regular / Semibold | `14 / 19` | **`15 / 20`** | `21 / 28` | `25 / 31` | `49 / 58` |
| **Footnote** | Regular / Semibold | `12 / 16` | **`13 / 18`** | `19 / 24` | `23 / 29` | `44 / 52` |
| **Caption 1** | Regular / Semibold | `11 / 13` | **`12 / 16`** | `18 / 23` | `22 / 28` | `43 / 51` |
| **Caption 2** | Regular / Semibold | `11 / 13` | **`11 / 13`** | `17 / 22` | `20 / 25` | `40 / 48` |

### 2.4 官方字距（Tracking）变化规律与对照表 `[官方明文]`
来源：HIG · Typography · Tracking values（iOS/iPadOS/macOS 通用 SF Pro 曲线）

观察官方字距曲线可见 Apple 排印极具辨识度的光学规律（单位：`1/1000 em`，换算 CSS `letter-spacing` 即除以 `1000`）：
1. **极小字号（`6–11 pt`）放宽字距**：防止小字笔画糊成一团（`10 pt` 为 `+0.012em`）。
2. **中段正文至小标题（`13–23 pt`）收紧字距**：`17 pt` 达到最紧谷值 `-0.026em`，赋予 SF Pro 紧致利落的界面质感。
3. **展示大字号（`24–76 pt`）由紧回正并微松**：因可变字体动态切换至 Display 光学结构（字形本身更窄紧凑），字距反向微增至 `+0.008em ~ +0.014em` 再平滑归 `0`，避免超大字粘连。

| 字号 (`pt`) | SF Pro (`1/1000 em` / `pt`) | SF Pro Rounded (`1/1000 em`) | New York (`1/1000 em`) | CSS `letter-spacing` (SF Pro) |
|---|---|---|---|---|
| `10` | `+12` (`+0.12`) | `+58` | `+16` | `0.012em` |
| `11` | `+6` (`+0.06`) | `+52` | `+11` | `0.006em` |
| `12` | `0` (`0.00`) | `+46` | `+6` | `0em` |
| `13` | `-6` (`-0.08`) | `+40` | `+4` | `-0.006em` |
| `15` | `-16` (`-0.23`) | `+30` | `0` | `-0.016em` |
| `17` | `-26` (`-0.43`) | `+22` | `-4` | `-0.026em` |
| `20` | `-23` (`-0.45`) | `+18` | `-10` | `-0.023em` |
| `22` | `-12` (`-0.26`) | `+16` | `-10` | `-0.012em` |
| `26` | `+8` (`+0.22`) | `+14` | `-12` | `0.008em` |
| `28` | `+14` (`+0.38`) | `+13` | `-12` | `0.014em` |
| `34` | `+12` (`+0.40`) | `+12` | `-14` | `0.012em` |
| `48` | `+8` (`+0.35`) | `+8` | `-14` | `0.008em` |
| `72` | `+2` (`+0.14`) | `+2` | `-16` | `0.002em` |

### 2.5 字重禁忌、行距约束与 Dynamic Type 大字号重排 `[官方明文]`
- **拒绝纤细字重**：优先使用 `Regular (400)`、`Medium (500)`、`Semibold (600)`、`Bold (700)`；**避免使用 `Ultralight`、`Thin`、`Light`**，尤其在小字号下会导致发虚与可读性暴跌。若确需极细自定义字体，必须显著放大字号补偿。`[官方明文]`
- **字族极简**：即使高度定制化产品也应尽量将字体族控制在 1 套（最多 SF + NY 搭配），混用多种字族会破坏信息层次。`[官方明文]`
- **行距（Leading）边界**：宽栏长文可用 `loose leading` 帮助换行追踪；高度受限的列表行可适度用 `tight leading`，但**一旦正文达到 3 行或以上，严禁使用 `tight leading`**。`[官方明文]`
- **Dynamic Type 大字号重排五大规则** `[官方明文]`：
  1. **只放大核心内容**：当用户调大字号时，重点放大正文与内容标题，不要把 Tab Bar 标签或辅助微控件等比例撑爆屏幕。
  2. **有意义图标同步放大**：承载语义的界面图标（如 SF Symbols）须随字号等比放大。
  3. **最小化截断**：可滚动区域内除非能点入独立详情页查看完整内容，否则禁止截断，应允许标签自由折行并让列表行/容器垂直增高。
  4. **横向转纵向堆叠 & 减少列数**：大字号（`isAccessibilityCategory`）下，原本同行并排的图标、时间戳与主文案应切换为纵向堆叠，多列网格应减少列数。
  5. **保持视觉层级不变**：无论字号多么庞大，核心主元素始终保持在视图顶部与前导区。

### 2.6 中英文混排 Web 适配策略 `[Web 适配建议]`
1. **字体栈顺序**：西文系统字体在前（`-apple-system, BlinkMacSystemFont, "SF Pro Text"`），中文高质量黑体紧随其后（`"PingFang SC", "Hiragino Sans GB"`），确保英文数字自动命中 SF Pro 而中文命中苹方。
2. **中文字距修正**：SF Pro 在 `17px` 时西文字距为 `-0.026em`，但纯中文段落不宜应用过负的 `letter-spacing`（会令汉字拥挤粘连）；建议中文正文保持 `letter-spacing: 0` 至 `0.01em`，中文大标题（`≥ 24px`）微收紧 `-0.015em ~ -0.02em`。
3. **中文行高补偿**：汉字为方块满字面，无西文上下伸部留白，Web 中文长文行高建议取字号的 `1.5 ~ 1.65` 倍（例如 `15px / 24px` 或 `16px / 26px`），高于纯英文 `1.3` 倍原生行高。
4. **数字与数据列对齐**：时间、金额、统计数字与表格列强制开启 `font-variant-numeric: tabular-nums;`，避免数字跳动或列错位；代码与键位快捷键使用 `--apple-font-mono`。
5. **字体平滑**：在 macOS 浏览器下对深底浅字可按需启用 `-webkit-font-smoothing: antialiased;`，浅底深字保持浏览器默认亚像素渲染以维持字重饱满。

# IBM Carbon v11 · 2x Grid、Spacing 与 Motion 体系深度手册

> **依据标注**：`[官方明文]`（IBM Carbon v11 官方文档直接规定）、`[示例归纳]`（从 Carbon 2x Grid / Spacing / Motion 范例与代码包提炼）、`[Web 适配建议]`（通用 Web 前端 CSS Grid / Subgrid 实现建议）。
> **配合资源**：断点、间距与动效 CSS 变量见 [resources/tokens.css](../resources/tokens.css)。

---

## 一、2x Grid 数学根基与盒子行为

### 1.1 8px Mini-unit 与倍增/二分哲学 `[官方明文]`（来源：Carbon · 2x Grid Overview）
IBM 2x Grid 的最小几何原子是 **`8px × 8px` 的方形 Mini-unit**：
- **Fluid Grid（流式网格）通过二分构建**：从 1 份可用宽度不断除以 2（1 → 2 → 4 → 8 → 16 列），形成贯穿全屏的视觉节奏；
- **Fixed Grid（固定网格）通过倍增构建**：从 Fixed Base Unit 选定基准盒宽并按 `2x` 倍增平铺换行；
- **边界汇合**：在每个标准断点边界上，Fixed Sizing Scale 与 Fluid 列宽精确重合；所有 Margin 与 Padding 永远是 Mini-unit 的固定整数倍。

#### Fixed Sizing Scale（固定基准尺寸标尺） `[官方明文]`
| Sizing Scale (`px`) | `8px` | `16px` | `24px` | `32px` | `48px` | `64px` | `80px` |
|---|---|---|---|---|---|---|---|
| **Mini-unit 倍数** | `1x` | `2x` | `3x` | `4x` | `6x` | `8x` | `10x` |

### 1.2 三类盒子行为（Fluid / Fixed / Hybrid） `[官方明文]`
用户缩放窗口时，**如果用户想“看到更多条目”→ 平铺 Fixed Boxes 增加列数；如果用户想“在每条里看到更详尽内容”→ 固定列数并拉伸 Fluid Boxes**。

| UI 组件类型 | 宽度行为（Width） | 高度行为（Height） | 是否适用长宽比 |
|---|---|---|---|
| **Header（顶栏）** | Fluid（跟随网格/视口） | Fixed（Mini-unit，如 `48px`） | 否（Hybrid） |
| **Toolbar（工具栏）** | Fluid（跟随网格） | Fixed（Mini-unit，如 `48px`） | 否（Hybrid） |
| **Side Panel（侧面板）** | Fixed（固定宽度，如 `256px`） | Fluid（占满视口高） | 否（Hybrid） |
| **Menu（下拉菜单）** | Fixed（固定宽度） | Fluid（随选项内容） | 否（Hybrid） |
| **Content（正文块）** | Fixed 或按列限宽 | Fluid（随内容高度） | 否（Hybrid） |
| **Data Table（数据表）** | Fluid（跟随网格） | Fluid（随数据行数） | 否 |
| **Dashboard / Catalog Tile** | Fluid 列跨度 或 Fixed 基准倍增 | 按 6 种官方长宽比计算 | **是** |

### 1.3 五档官方标准断点表 `[官方明文]`（来源：Carbon · 2x Grid Breakpoints）
| 断点 | 阈值 (`px / rem`) | 总列数 | 单列占比 (`%`) | 断点处单列宽 | Padding（固定） | 外侧 Margin |
|---|---|---|---|---|---|---|
| **Small (`sm`)** | `320px / 20rem` | **4 列** | `25%` | `80px` | **`16px`** | `0px` |
| **Medium (`md`)** | `672px / 42rem` | **8 列** | `12.5%` | `80px` | **`16px`** | `16px` |
| **Large (`lg`)** | `1056px / 66rem` | **16 列** | `6.25%` | `64px` | **`16px`** | `16px` |
| **X-Large (`xlg`)** | `1312px / 82rem` | **16 列** | `6.25%` | `80px` | **`16px`** | `16px` |
| **Max (`max`)** | `1584px / 99rem` | **16 列** | `6.25%` | `96px` | **`16px`** | `24px` |

> **关键排印红线与四列骨架 `[官方明文]`**：
> 1. **Padding 恒定 `16px`**：所有断点上列内 Padding 固定为 `16px`。**文字必须紧贴 Padding 内缘，严禁将文字放置在 Padding 上或外挂进入 Gutter 列槽！**
> 2. **四列骨架（Four-column backbone）**：IBM 产品页虽运行于 16 列网格，但进入页面时的 Leadspace 与核心内容通常以 4 等分（每组占 4 列）建立稳定的垂直 **Key Lines**，让用户在跨页面跳转时保持空间定向；即便旧系统需兼容 3 等分（12 列习惯），也可用 2x Grid 覆盖实现，但官方强烈建议重构为 2 的幂次划分。

---

## 二、三类 Gutter Modes 详解与 CSS Subgrid 混搭

### 2.1 Wide / Narrow / Condensed 三模式对比 `[官方明文]`（来源：Carbon · 2x Grid Guidelines）
Carbon 默认列槽为 `32px`，确保任何纯文本块之间永远不小于 `32px` 间距。对于容器与组件，提供三种 Gutter Mode：

| Gutter Mode | 列槽宽度 | 容器是否外挂 | 强制/推荐场景 | 禁令与必填项 |
|---|---|---|---|---|
| **Wide（默认）** | **`32px`** | **不外挂**（容器边缘严格落在列线上） | **所有带标签表单控件（Text Input / Dropdown / Select）强制使用**；纯文本密集区与独立信息块 | 禁止为让输入框文字对齐列线而把 Label 推入列槽 |
| **Narrow（产品最常用）** | **`16px`** | **仅容器外壳向列槽外挂 `16px`** | 绝大多数企业产品界面，需节省空间且让**容器外标题与容器内文字严格共享同一条垂直 Key Line**；天然支持阿拉伯语/希伯来语 RTL 镜像 | **严禁文字外挂入列槽**（常见错误：Tab 文字挂出列线）；带标签表单禁用 Narrow |
| **Condensed（紧凑总览）** | **`1px`** | 容器紧贴 `1px` 缝隙 | 仪表盘总览、资源监控磁贴、门户入口 Tile 矩阵（多个独立块共同拼出一张全景视图） | **必须给每个 Tile/Card 加上 `1px solid $border-subtle` 描边**，否则 `1px` 槽会视觉消失；表单禁用 |

### 2.2 混搭是常态：CSS Subgrid 实战配方 `[官方明文]` + `[Web 适配建议]`
由于带标签表单**强制 `Wide (32px)`**，同一页面上混合使用 `Condensed`（顶部 KPI 磁贴）+ `Wide`（中部筛选表单）+ `Narrow`（下部表格与内容区）是**常态而非例外**。Carbon v11 规定嵌套 Grid 必须包裹在一个 Column 内部，自动成为 `subgrid` 以继承父级断点列轨。

```css
/* Carbon v11 2x Grid + Subgrid 混搭 Gutter 配方 [Web 适配建议] */
.cds-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  column-gap: var(--cds-gutter-wide); /* 默认 Wide 32px */
  padding-inline: var(--cds-grid-margin-sm);
  margin-inline: auto;
}
@media (min-width: 42rem) { /* md: 672px */
  .cds-grid {
    grid-template-columns: repeat(8, minmax(0, 1fr));
    padding-inline: var(--cds-grid-margin-md);
  }
}
@media (min-width: 66rem) { /* lg: 1056px+ */
  .cds-grid {
    grid-template-columns: repeat(16, minmax(0, 1fr));
    padding-inline: var(--cds-grid-margin-md);
  }
}
@media (min-width: 99rem) { /* max: 1584px */
  .cds-grid { padding-inline: var(--cds-grid-margin-max); }
}

/* 嵌套 Subgrid 切换 Gutter Mode：必须置于列容器内 */
.cds-subgrid {
  display: grid;
  grid-template-columns: subgrid;
}
.cds-subgrid--wide { column-gap: var(--cds-gutter-wide); }       /* 32px: 表单强制 */
.cds-subgrid--narrow { column-gap: var(--cds-gutter-narrow); }   /* 16px: 仅外壳挂出 */
.cds-subgrid--condensed { column-gap: var(--cds-gutter-condensed); row-gap: 1px; } /* 1px: 磁贴配 $border-subtle */

/* Narrow 模式下仅容器外壳向左外挂 16px，内部仍留 16px padding，使容器内外文字严格齐列 */
.cds-narrow-hang {
  margin-inline-start: calc(var(--cds-grid-padding) * -1);
  padding-inline: var(--cds-grid-padding);
}
```

---

## 三、Grid Influencers、Style Models 与 6 种长宽比

### 3.1 屏幕 7 大区域与三类垂直面板行为 `[官方明文]`（来源：Carbon · 2x Grid Overview）
- **7 大固定 Screen Regions**：`1. Header` · `2. Global SideNav` · `3. Local SideNav` · `4. Dropdown Menu` · `5. Content` · `6. Footer` · `7. Dialog`。所有垂直面板高度均撑满浏览器视口。
- **三类面板行为**：
  1. **Flexible Panels（弹性面板）**：支持折叠与展开（展开后为不可拖拽的固定宽度）；折叠态可 Hover 展开；展开时要么压缩网格与内容，要么将内容推出视口边缘。
  2. **Fixed Panels（固定面板）**：静态宽度，不可折叠，完全处于响应式网格外部。
  3. **Floating Panels（浮动面板）**：悬浮覆盖主内容区，**不影响底层网格**，遮挡下方元素且必须可关闭（含下拉菜单、Tooltip、移动端抽屉）。

### 3.2 两类核心 Grid Influencers 的区别 `[官方明文]`
| Grid Influencer | 常见场景 | 对 2x Grid 列数与宽度的影响 |
|---|---|---|
| **Left-hand Navigation（左侧导航 `256px`）** | 绝大多数 IBM 软件产品默认壳层 | 展开/收起时**保持 16 列数量不变**，所有列在剩余宽度内流体缩放 |
| **Slide-in Side Panel（右侧滑入面板）** | 需一边参考主页面数据、一边填写/查看详情 | 滑入时**压缩主内容区并直接减少网格可用列数** |

### 3.3 超出 Max 断点（`> 1584px`）的三套 Style Models `[官方明文]`
| Style Model | `> 1584px` 网格行为 | 是否配 Left-Nav Grid Influencer | 适用产品与页面 |
|---|---|---|---|
| **Editorial Model** | **保持最大宽 `1584px` 并在浏览器中居中** | 否 | 营销落地页、产品介绍页、低密度结账流 |
| **Product and Docs Model** | **保持最大宽 `1584px` 并在浏览器中左对齐** | **是**（预期左侧存在导航栏） | 绝大多数企业软件控制台、技术文档站、设计规范站 |
| **High-density Interface Model** | **全宽铺满浏览器**，按 **`+2` 列增量**持续增加列数 | 可选（与全宽工作区联动） | 服务/资源目录（Catalog）、超宽监控大屏、复杂分析仪表盘 |

### 3.4 六种官方长宽比（Aspect Ratios） `[官方明文]`
磁贴（Tile）、图表容器与媒体卡片优先约束在以下 **6 种官方长宽比**（横竖皆可），并允许在断点切换时自适应变更比例：
- **`1:1`** · **`2:1`** · **`2:3`** · **`3:2`** · **`4:3`** · **`16:9`**
- **计算示例 `[官方明文]`**：构建一个 `2:1` 横向盒——Fluid 网格可跨 `4` 列宽 × `2` 倍单列宽的高；Fixed 网格若基准为 `80px`，则乘以 `4 × 2` 得 `320px × 160px`。

---

## 四、13 级 Spacing Scale 与空间设计法则

### 4.1 统一 13 级非响应式 Spacing Scale `[官方明文]`（来源：Carbon · Spacing）
| Token | `rem` | `px` | Mini-unit | 典型应用 `[官方明文 + 示例归纳]` |
|---|---|---|---|---|
| `$spacing-01` | `0.125rem` | `2px` | `0.25x` | 极细微元素贴合、徽标微偏 |
| `$spacing-02` | `0.25rem` | `4px` | `0.5x` | 输入框与 Helper Text 间距、紧凑图标-文本间隙 |
| `$spacing-03` | `0.5rem` | `8px` | `1x` | Label 与输入框间距、Toast 堆叠间距、紧密同组元素 |
| `$spacing-04` | `0.75rem` | `12px` | `1.5x` | 紧凑容器内边距、通知内图标间距 |
| `$spacing-05` | `1rem` | `16px` | `2x` | **标准 Grid Padding、卡片/磁贴内边距、按钮左内边距** |
| `$spacing-06` | `1.5rem` | `24px` | `3x` | 表单行间距、Modal 内区块间距、Max 断点外 Margin |
| `$spacing-07` | `2rem` | `32px` | `4x` | **标准 Wide Gutter、页面主区段间距、Leadspace 下留白** |
| `$spacing-08` | `2.5rem` | `40px` | `5x` | 大区块呼吸分隔 |
| `$spacing-09` | `3rem` | `48px` | `6x` | **UI Shell Header 高度、主页面级章节间隔** |
| `$spacing-10` | `4rem` | `64px` | `8x` | 大型模块隔离、无图标默认按钮右留白参考 |
| `$spacing-11` | `5rem` | `80px` | `10x` | 编辑型页首垂直留白 |
| `$spacing-12` | `6rem` | `96px` | `12x` | 超大展示区块留白 |
| `$spacing-13` | `10rem` | `160px` | `20x` | 专题/门户首屏巨幅留白 |

### 4.2 四项不可破坏的 Spacing 工程法则 `[官方明文]`
1. **Token 本身非响应式，必须按断点显式跳档**：`$spacing-05` 在任何屏幕上永远是 `16px`；响应缩小时需在媒体查询里主动切换档位（官方示例：`1440px` 用 `padding-right: $spacing-05`，在 `768px` 断点显式切换为 `padding-right: $spacing-03`）。
2. **父级 `Stack` 零子边距原则**：同级元素间距全部交由父容器 `Stack`（CSS Flex/Grid `gap`）控制，**子组件严禁自带外边距（`margin`）**，保证组件在任何上下文均可无缝复用。
3. **非 Token 辅助间距法**：`center`（两端流式居中）、`auto`（单侧弹性推开，用于非对称流式排布）、`gutter`（直接沿用网格列槽）；百分比（如 `50%`、`33%`）允许用于页面分栏与最大/最小宽度限制。
4. **局部高密度、整页不拥挤**：通过空间近邻关系表达归属（无需满屏画线），通过加大重要标题周边留白构建层级；允许局部表格/磁贴高密度，但全页必须留出视觉休整的 White Space。

---

## 五、Motion 动效与编排体系

### 5.1 Productive vs Expressive 双轨哲学 `[官方明文]`（来源：Carbon · Motion）
Carbon 动效曲线旨在映照“**人与机器的二重性**”（duality of man and machine），严禁使用僵硬线性（`linear`）或夸张弹跳曲线：
- **Productive Motion（默认主力，追求高效与隐形）**：干脆、迅捷、退居幕后，服务专注任务——适用于按钮、开关、下拉菜单、折叠展开、表格排序与数据渲染。
- **Expressive Motion（克制点缀，制造关键节拍）**：更具活力与可见性，仅保留给重要时刻——如切换新页面、触发核心主操作、系统告警与 Toast 通知弹出。

### 5.2 官方 6 条精确 Cubic-Bezier 曲线 `[官方明文]`
| 曲线类型 | 适用物理场景 | Productive 曲线（`@carbon/motion` / CSS / AE） | Expressive 曲线（`@carbon/motion` / CSS / AE） |
|---|---|---|---|
| **Standard** | 元素在动画全程始终位于视口内（展开 Tile、表格行排序、**侧栏收起**） | `motion(standard, productive)`<br>`cubic-bezier(0.2, 0, 0.38, 0.9)`<br>AE: outgoing 20%, incoming 62% | `motion(standard, expressive)`<br>`cubic-bezier(0.4, 0.14, 0.3, 1)`<br>AE: outgoing 40%, incoming 70% |
| **Entrance** | 元素从视口外进入视野（弹出、切入） | `motion(entrance, productive)`<br>`cubic-bezier(0, 0, 0.38, 0.9)` | `motion(entrance, expressive)`<br>`cubic-bezier(0, 0, 0.3, 1)` |
| **Exit** | 元素永久离开视口（关闭 Modal、销毁 Toast，加速离场） | `motion(exit, productive)`<br>`cubic-bezier(0.2, 0, 1, 0.9)`<br>AE: outgoing 20%, incoming 0% | `motion(exit, expressive)`<br>`cubic-bezier(0.4, 0.14, 1, 1)`<br>AE: outgoing 40%, incoming 0% |

> **官方必考特例 `[官方明文]`**：若元素离开视口但停靠在边缘外、随时准备被用户再次召回（典型如 **Side Panel** 侧滑面板），其**收起退场必须使用 `Standard` 曲线而非 `Exit` 曲线**——末段减速停稳，向用户传递“它就在边上随时待命”的物理心智。

### 5.3 官方 6 档 Duration 令牌 `[官方明文]`
时长随位移距离与形变幅度呈非线性增长；Productive 显著快于 Expressive：

| Token | 数值 | 官方指定用途 |
|---|---|---|
| `$duration-fast-01` | **`70ms`** | 极快微交互：Button 按压、Toggle 切换、Checkbox 勾选 |
| `$duration-fast-02` | **`110ms`** | 轻快微交互：元素淡入淡出（Fade）、Batch Action 蓝条切换 |
| `$duration-moderate-01` | **`150ms`** | 微交互、小幅展开（Dropdown / Accordion）、短距离位移 |
| `$duration-moderate-02` | **`240ms`** | 常规面板展开、系统通信、Toast 通知进出 |
| `$duration-slow-01` | **`400ms`** | 大面积展开、重要系统通知、Slide-in Side Panel 推拉 |
| `$duration-slow-02` | **`700ms`** | 全屏背景压暗（Modal Overlay Dimming） |

### 5.4 四维动效评估清单与无障碍自适应降级 `[官方明文]`
1. **Purposeful（有目的）**：动画解决了什么认知问题？是否帮用户理解了状态归属？
2. **Responsive（即时响应）**：用户输入后是否立刻有可视反馈？微交互是否采用 ease-out 并控制在 `90–120ms` 黄金手感区间？大转场中是否有连续锚点元素引导视线？
3. **Meticulous（精密考究）**：曲线选型是否严谨？关联运动是否同步协调？在移动端小屏上细微动画是否仍可感知？
4. **Unobtrusive（不打扰）**：**最好的界面动效几乎不被普通用户察觉**；如果普通用户频繁注意到动画本身，应优先删减或缩短时长。
5. **Adaptive Accessibility（自适应无障碍）**：必须响应 `@media (prefers-reduced-motion: reduce)` 将过渡归零或转为瞬时状态切换，且**任何依赖动画传达的系统信息必须同时存在静态视觉替代方案**（如文字状态、边框颜色、图标）。

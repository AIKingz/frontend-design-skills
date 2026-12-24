# Atlassian Design System · 高频组件与 Layout Primitives 深度解剖

> **依据标注约定**：`[官方明文]`（源自 Atlassian Design System · Components / Foundations）、`[示例归纳]`（提炼自 ADS 官方组件视觉规范与 `@atlaskit/*` 尺寸体系）、`[Web 适配建议]`（纯 CSS / 标准前端框架实现配方）。所有 CSS 变量均引用 [`../resources/tokens.css`](../resources/tokens.css)，严格限定 `--ds-*` 命名空间。

---

## 1. 通用交互底座：`+2px` 同心焦点环配方 `[官方明文]` + `[Web 适配建议]`

所有可交互组件（按钮、输入框、选项卡、可聚焦卡片）均须满足 ADS Focus Ring 数学规则：**距组件边界外偏 `2px`，焦点环圆角 = 组件圆角 `+ 2px`**。

```css
/* [Web 适配建议] 通用同心焦点环工具规则（基于组件自身圆角变量 --ds-comp-radius） */
.ds-focusable:focus-visible {
  outline: var(--ds-focus-ring-width) solid var(--ds-border-focused);
  outline-offset: var(--ds-focus-ring-offset);
}
/* 当组件需要严格渲染精确 +2px 焦点圆角（旧浏览器 outline 圆角不随 offset 外扩时） */
.ds-focusable-ring {
  position: relative;
}
.ds-focusable-ring:focus-visible {
  outline: none;
}
.ds-focusable-ring:focus-visible::after {
  content: "";
  position: absolute;
  inset: -4px; /* 2px offset + 2px ring width */
  border: var(--ds-focus-ring-width) solid var(--ds-border-focused);
  border-radius: calc(var(--ds-radius-medium) + var(--ds-focus-ring-offset));
  pointer-events: none;
}
```

---

## 2. Buttons（按钮体系）`[官方明文]` + `[示例归纳]`

### 2.1 六大 Appearance 视觉与语义分工
| Appearance | 背景 / 文字 Token（静止 → 悬停 → 按下） | 适用场景与红线 |
|---|---|---|
| **`default`** | `--ds-background-neutral` → `hovered` → `pressed` / `--ds-text` | 页面中常规次要操作、筛选触发器、工具栏标准操作 |
| **`primary`** | `--ds-background-brand-bold` (`#0C66E4`) → `hovered` (`#0055CC`) → `pressed` / `--ds-text-inverse` | 最高优先级主 CTA（如保存、创建 Issue）；**同一容器或视区最多 1 个** |
| **`subtle`** | `--ds-background-neutral-subtle` (透明) → `hovered` → `pressed` / `--ds-text` | 与 Primary 配对的“取消”按钮，或已具备明显可交互语境的工具栏/按钮组 |
| **`warning`** | `--ds-background-warning-bold` (`#F5CD47`) → `hovered` → `pressed` / **`--ds-text-warning-inverse`** | 触发需谨慎确认的状态变更操作（常见于警告确认弹窗）；严禁白字 |
| **`danger`** | `--ds-background-danger-bold` (`#C9372C`) → `hovered` → `pressed` / `--ds-text-inverse` | 不可逆或高风险破坏性操作（永久删除项目、撤销成员权限） |
| **`discovery`** | `--ds-background-discovery-bold` (`#6E5DC6`) → `hovered` → `pressed` / `--ds-text-inverse` | 引导体验新功能或 Onboarding 行动点 |

### 2.2 尺寸与细节规范 `[官方明文]` + `[示例归纳]`
- **Default 尺寸**：高度 `32px`，水平内边距 `var(--ds-space-150)`（`12px`），圆角 `var(--ds-radius-medium)`（**`6px`**），焦点环圆角 `var(--ds-radius-focus-medium)`（**`8px`**）。
- **Compact 尺寸**（高密度表行、紧凑工具栏、行内动作）：高度 `24px`，水平内边距 `var(--ds-space-100)`（`8px`），圆角 `var(--ds-radius-small)`（**`4px`**），焦点环圆角 `var(--ds-radius-focus-small)`（**`6px`**）。
- **字体与图标**：文案统一 `14px / 20px` 且字重 **`Medium (500)`**（与伴随线图标视觉重量对齐）；图标与文字间距 `var(--ds-space-050)`–`var(--ds-space-075)`（`4–6px`）；按钮组间距 `var(--ds-space-100)`（`8px`）。
- **动效**：背景色过渡 `var(--ds-motion-duration-hover)`（`50ms`）配 `var(--ds-motion-ease-out-practical)`。

```css
.ds-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--ds-space-075);
  height: 32px;
  padding: 0 var(--ds-space-150);
  border: none;
  border-radius: var(--ds-radius-medium);
  font-family: var(--ds-font-family-sans);
  font-size: var(--ds-font-body-size);
  font-weight: var(--ds-font-weight-medium);
  line-height: var(--ds-font-body-line);
  cursor: pointer;
  background: var(--ds-background-neutral);
  color: var(--ds-text);
  transition: background-color var(--ds-motion-duration-hover) var(--ds-motion-ease-out-practical);
}
.ds-btn:hover { background: var(--ds-background-neutral-hovered); }
.ds-btn:active { background: var(--ds-background-neutral-pressed); }
.ds-btn--compact {
  height: 24px;
  padding: 0 var(--ds-space-100);
  border-radius: var(--ds-radius-small);
}
.ds-btn--primary {
  background: var(--ds-background-brand-bold);
  color: var(--ds-text-inverse);
}
.ds-btn--primary:hover { background: var(--ds-background-brand-bold-hovered); }
.ds-btn--primary:active { background: var(--ds-background-brand-bold-pressed); }
.ds-btn--warning {
  background: var(--ds-background-warning-bold);
  color: var(--ds-text-warning-inverse);
}
.ds-btn--danger {
  background: var(--ds-background-danger-bold);
  color: var(--ds-text-inverse);
}
.ds-btn--discovery {
  background: var(--ds-background-discovery-bold);
  color: var(--ds-text-inverse);
}
.ds-btn--subtle { background: var(--ds-background-neutral-subtle); }
.ds-btn--subtle:hover { background: var(--ds-background-neutral-subtle-hovered); }
```

---

## 3. 状态与标记三剑客：Lozenge / Badge / Tag `[官方明文]` + `[示例归纳]`

三者严禁混用，职责清晰切割：
| 组件 | 唯一语义职责 | 圆角 | 形态与排版特征 |
|---|---|---|---|
| **Lozenge** | **工作流状态标识**（`TO DO` / `IN PROGRESS` / `DONE` / `BLOCKED` / `NEW`） | `var(--ds-radius-small)` (`4px`) | **全大写（`text-transform: uppercase`）**、`11px` Bold (`700`)、`line-height: 16px`、水平内距 `4px`；提供 **Subtle**（浅底深字，默认）与 **Bold**（深底反白字，高强调）两档 |
| **Badge** | **纯数字计数**（通知角标、未读数、列内任务总数） | `var(--ds-radius-xsmall)` (`2px`) 或胶囊 | 仅展示数字（如 `12`、`99+`），禁止塞入状态文字 |
| **Tag** | **可分类/可导航/可移除的对象元数据标签**（组件名、客户标签、版本标签） | `var(--ds-radius-small)` (`4px`) | 正常大小写 `font.body.small` (`12px`)，允许使用 `accent` 10 色，支持后缀移除按钮 |

```css
/* Lozenge 视觉配方 */
.ds-lozenge {
  display: inline-flex;
  align-items: center;
  max-width: 200px;
  padding: 0 var(--ds-space-050);
  border-radius: var(--ds-radius-small);
  font-size: 0.6875rem; /* 11px [示例归纳] */
  font-weight: var(--ds-font-weight-bold);
  line-height: 1rem;    /* 16px */
  letter-spacing: 0.02em;
  text-transform: uppercase;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  background: var(--ds-background-neutral);
  color: var(--ds-text-subtle);
}
.ds-lozenge--inprogress { background: var(--ds-background-information); color: var(--ds-text-information); }
.ds-lozenge--inprogress.ds-lozenge--bold { background: var(--ds-background-information-bold); color: var(--ds-text-inverse); }
.ds-lozenge--success { background: var(--ds-background-success); color: var(--ds-text-success); }
.ds-lozenge--success.ds-lozenge--bold { background: var(--ds-background-success-bold); color: var(--ds-text-inverse); }
.ds-lozenge--moved { background: var(--ds-background-warning); color: var(--ds-text-warning); }
.ds-lozenge--moved.ds-lozenge--bold { background: var(--ds-background-warning-bold); color: var(--ds-text-warning-inverse); }
.ds-lozenge--removed { background: var(--ds-background-danger); color: var(--ds-text-danger); }
.ds-lozenge--removed.ds-lozenge--bold { background: var(--ds-background-danger-bold); color: var(--ds-text-inverse); }
.ds-lozenge--new { background: var(--ds-background-discovery); color: var(--ds-text-discovery); }
.ds-lozenge--new.ds-lozenge--bold { background: var(--ds-background-discovery-bold); color: var(--ds-text-inverse); }
```

---

## 4. TextField / TextArea / Select（表单输入控件）`[官方明文]` + `[示例归纳]`

- **几何与圆角**：统一 `var(--ds-radius-medium)`（**`6px`**）；标准高度 `40px`（`padding: 8px 12px`），紧凑工具栏/行内筛选高度 `32px`（`padding: 4px 8px`）`[示例归纳]`。
- **表面与边框**：底色使用 `var(--ds-background-input)`（悬停 `var(--ds-background-input-hovered)`），静止边框 `1px solid var(--ds-border-input)`。
- **聚焦与校验**：
  - 聚焦时外显 `2px` 蓝色焦点环（`var(--ds-border-focused)`），或框体切换 `2px solid var(--ds-border-focused)` 且保证布局不发生 1px 抖动（`box-shadow: inset 0 0 0 1px var(--ds-border-focused)`）；
  - 错误态边框切为 `var(--ds-border-danger)`，下方紧跟 `space.050`（`4px`）间距的红色图标 + `font.body.small` 错误说明文案；
  - 字段标签（Label）使用 `font.body.small`（`12px`）`Medium (500)` + `var(--ds-text-subtle)`，标签与输入框间距 `var(--ds-space-050)`（`4px`）。

```css
.ds-input {
  width: 100%;
  min-height: 40px;
  padding: var(--ds-space-100) var(--ds-space-150);
  border: 1px solid var(--ds-border-input);
  border-radius: var(--ds-radius-medium);
  background: var(--ds-background-input);
  color: var(--ds-text);
  font: var(--ds-font-body);
  transition: background-color var(--ds-motion-duration-hover) var(--ds-motion-ease-out-practical),
              border-color var(--ds-motion-duration-hover) var(--ds-motion-ease-out-practical);
}
.ds-input:hover { background: var(--ds-background-input-hovered); }
.ds-input:focus {
  outline: none;
  background: var(--ds-background-input-pressed);
  border-color: var(--ds-border-focused);
  box-shadow: inset 0 0 0 1px var(--ds-border-focused);
}
.ds-input--compact { min-height: 32px; padding: var(--ds-space-050) var(--ds-space-100); }
.ds-input--invalid {
  border-color: var(--ds-border-danger);
  box-shadow: inset 0 0 0 1px var(--ds-border-danger);
}
```

---

## 5. Cards：静态平卡 vs 可拖拽 Raised 卡 `[官方明文]`

ADS 严厉区分两类卡片，这是防止界面陷入“廉价阴影堆砌”的核心防线：
1. **静态信息卡片（概览 KPI 卡、设置面板、文档摘要卡）**：
   - 高度：`Default`（`var(--ds-surface)`）+ **`1px solid var(--ds-border)`**；**严禁加阴影**。
   - 圆角：`var(--ds-radius-large)`（`8px`）；内边距：`var(--ds-space-200)`–`var(--ds-space-300)`（`16–24px`）。
2. **可拖拽任务卡片（敏捷看板 Jira / Trello 任务卡）**：
   - 高度：**成对使用** `var(--ds-surface-raised)` + `var(--ds-shadow-raised)`；通常坐落在 `var(--ds-surface-sunken)` 看板列凹槽中。
   - 交互态：悬停用 `var(--ds-surface-raised-hovered)`；**开始拖拽时立即跃迁至 `Overlay` 高度**（`var(--ds-surface-overlay)` + `var(--ds-shadow-overlay)`），放下后回归 `Raised`。
   - 内部间距：标题、描述、底部元数据之间用 Small 区间 `var(--ds-space-100)`（`8px`）或 Medium `var(--ds-space-150)`（`12px`）。

```css
.ds-card-static {
  background: var(--ds-surface);
  border: 1px solid var(--ds-border);
  border-radius: var(--ds-radius-large);
  padding: var(--ds-space-250);
}
.ds-card-draggable {
  background: var(--ds-surface-raised);
  box-shadow: var(--ds-shadow-raised);
  border-radius: var(--ds-radius-large);
  padding: var(--ds-space-150);
  transition: background-color var(--ds-motion-duration-hover) var(--ds-motion-ease-out-practical);
}
.ds-card-draggable:hover { background: var(--ds-surface-raised-hovered); }
.ds-card-draggable[data-dragging="true"] {
  background: var(--ds-surface-overlay);
  box-shadow: var(--ds-shadow-overlay);
}
```

---

## 6. Modal Dialog（模态对话框）`[官方明文]` + `[示例归纳]`

- **层级与遮罩**：背景 Blanket 使用 `var(--ds-blanket)`、**`z-index: 500`**（`var(--ds-z-blanket)`）；Modal 本体使用 `var(--ds-surface-overlay)` + `var(--ds-shadow-overlay)`、**`z-index: 510`**（`var(--ds-z-modal)`）。
- **造型与排印**：圆角 **`var(--ds-radius-xlarge)`（`12px`）**；标题采用 `font.heading.medium`（`20px / 24px` Bold），正文 `font.body`（`14px / 20px`），内边距 `var(--ds-space-300)`（`24px`）。
- **四档官方命名宽度** `[官方明文]` + `[示例归纳]`：`small`（`400px`）、`medium`（`600px`，默认）、`large`（`800px`）、`x-large`（`968px`），优先使用命名宽度而非任意像素值。
- **滚动分隔**：内容超出时，粘性（Sticky）Header 与 Footer 边缘以 `1px solid var(--ds-border)` 指示下方存在滚动内容（ADS 明确规定 Modal 粘性顶/底默认用 Border 而非强阴影）`[官方明文]`。
- **动效**：入场 `var(--ds-motion-duration-modal-enter)`（`250ms`）配 `var(--ds-motion-ease-in-out-bold)`；退场 `150ms` 配 `var(--ds-motion-ease-in-practical)`。

---

## 7. 反馈体系分工：Banner / Flag / SectionMessage / InlineMessage `[官方明文]`

| 组件 | 展示位置与层叠 | 信息作用域与中断程度 | 视觉配方要点 |
|---|---|---|---|
| **Banner** | 顶栏最上方全宽贴边 | **系统级紧急公告/停服维护/全局严重错误**；高可见度、持久存在 | Bold 语义底（如 `warning.bold` + `warning.inverse` 字或 `danger.bold` + `inverse` 字），单行精炼 |
| **Flag** | 视口左下或右下角浮层组，**`z-index: 600`**，`Overlay` 高度 | **异步操作回执/低干扰提醒**（如“Issue 已创建”、“链接已复制”）；可自动消失或手动关闭 | `radius.large (8px)`，`font.heading.xsmall (14px)` 标题 + `font.body (14px)` 描述，大内容对齐用 `space.400` 体系 |
| **SectionMessage** | 嵌入页面主内容流内部，位于目标区块顶部 | **当前页面或子区块的重要上下文提示/风险说明**（如权限变更影响） | 浅色语义底（`--ds-background-information/warning/danger/success/discovery`）、`radius.large (8px)`、左侧图标与内容间距 `space.200 (16px)`、下方可放操作链接 |
| **InlineMessage** | 紧邻单个表单字段或操作按钮 | **局部微型提示/字段校验说明** | 图标 + 简短文案，点击可展开轻量 InlineDialog |

---

## 8. Avatar / AvatarGroup & DynamicTable `[官方明文]` + `[示例归纳]`

### 8.1 Avatar & AvatarGroup
- 头像统一使用 **`var(--ds-radius-full)`（`999px`）** 全圆；组织/项目图标若采用圆角方砖（Tile）则专属使用 `var(--ds-radius-tile)`（`25%`）。
- 常用尺寸阶梯 `[示例归纳]`：`xsmall (16px)`、`small (24px)`、`medium (32px，默认)`、`large (40px)`、`xlarge (96px)`。
- **AvatarGroup**：重叠头像之间使用 `2px` 与所在表面同色的描边（如 `border: 2px solid var(--ds-surface)`）切分轮廓，并可借助 `Bleed` 负偏移实现紧致堆叠，溢出人数以圆形数字圆钮 `+N` 收口。

### 8.2 DynamicTable（动态数据表格）
- 外容器圆角 **`var(--ds-radius-xlarge)`（`12px`）**，表头文字 `font.body.small`（`12px`）`Medium (500)` + `var(--ds-text-subtle)`，单元格内距 `var(--ds-space-100)`（`8px`）至 `var(--ds-space-150)`（`12px`），行间用 `1px solid var(--ds-border)` 轻分隔。
- **溢出阴影指示（Overflow Shadow）** `[官方明文]`：因为表格本身已有单元格细边，水平或垂直滚动时普通细边极易被忽略，此时必须在被截断的边缘（或固定列边界）应用 **`var(--ds-shadow-overflow)`** 明确提示用户存在可滚动内容；若技术环境不支持 `box-shadow`，改用 `--ds-shadow-overflow-perimeter` 与 `--ds-shadow-overflow-spread` 组合模拟。

---

## 9. Tabs / Breadcrumbs / InlineDialog / Tooltip / Navigation `[官方明文]`

- **Navigation（顶栏与侧栏）**：处于主内容区 12 列网格之外，`z-index: 200`（`var(--ds-z-nav)`），高度 `Default`；选中导航项使用 `--ds-background-selected` + `--ds-text-selected` + 左侧 `2–3px` 实色竖条（非色彩形状线索），项圆角 `6px`（`radius.medium`）。
- **Tabs**：标签文案 `Medium (500)`；选中 Tab 使用 `--ds-text-selected` 叠加底部 `2px` 实线（`--ds-border-selected`），聚焦时外偏 `2px` 显示焦点环，与选中下划线互不遮挡。
- **Breadcrumbs**：位于页面标题上方，次级路径 `var(--ds-text-subtle)`，超长路径中间折叠为 `...` 触发按钮。
- **InlineDialog & Popup**：均属 `Overlay` 高度（`var(--ds-surface-overlay)` + `var(--ds-shadow-overlay)`、`radius.large 8px`）；**InlineDialog `z-index: 300`**，**Popup / Dropdown Menu `z-index: 400`**；触发器与浮层间距 `var(--ds-space-050)`–`var(--ds-space-100)`（`4–8px`），入场 `150ms` `ease-out-practical`。
- **Tooltip**：最高层级 **`z-index: 800`**（`var(--ds-z-tooltip)`），圆角 **`var(--ds-radius-small)`（`4px`）**，采用深中性反色底（`--ds-background-neutral-bold` + `--ds-text-inverse`），无额外浮层阴影（官方 Z-index 表标注 Elevation level: None）。

---

## 10. Layout Primitives 代码级范例（Box / Stack / Inline / Bleed / Grid）`[官方明文]` + `[Web 适配建议]`

ADS 规定：**只有主内容区顶层容器对齐 12 列 Grid；所有容器内部与小元素（按钮、图标、段落、卡片内容）全部用 Layout Primitives 配合 `space.*` 令牌编排。**

### 10.1 `@atlaskit/primitives` 语义写法 `[示例归纳]`
```tsx
import { Box, Stack, Inline, Bleed, Grid } from '@atlaskit/primitives';

export function IssueSummaryCard() {
  return (
    <Box
      backgroundColor="elevation.surface"
      padding="space.250"
      xcss={cardBorderAndRadiusStyle} // 1px color.border + radius.large (8px)
    >
      <Stack space="space.150">
        {/* Bleed 破出父容器左右 20px 内距，展示全宽顶条或分隔线 */}
        <Bleed inline="space.250">
          <Box paddingInline="space.250" paddingBlockEnd="space.150">
            <Inline space="space.100" alignBlock="center" spread="space-between">
              <span>PROJ-1042</span>
              <span>IN PROGRESS</span>
            </Inline>
          </Box>
        </Bleed>

        {/* 独立段落由 Stack 统一管段距，不写 margin-bottom */}
        <Stack space="space.150">
          <p>第一段：接口契约已在开发分支通过校验。</p>
          <p>第二段：待完成性能压测后进入预发验收。</p>
        </Stack>

        {/* 按钮组用 Inline + space.100 (8px) */}
        <Inline space="space.100" alignBlock="center" shouldWrap>
          <button className="ds-btn ds-btn--primary">提交评审</button>
          <button className="ds-btn ds-btn--subtle">取消</button>
        </Inline>
      </Stack>
    </Box>
  );
}
```

### 10.2 原生 CSS 等价原语配方 `[Web 适配建议]`
```css
/* Box: 基础令牌容器 */
.ds-box { box-sizing: border-box; }

/* Stack: 垂直等距排列（替代手写 margin-bottom） */
.ds-stack {
  display: flex;
  flex-direction: column;
  gap: var(--ds-space-150); /* 按场景切换 space.100 / 150 / 200 / 300 */
}

/* Inline: 水平流式排列并自动换行 */
.ds-inline {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--ds-space-100);
}

/* Bleed: 精确抵消父级 padding（优先于直接手写负 margin） */
.ds-bleed-inline-250 {
  margin-inline: var(--ds-space-negative-250);
}

/* Grid: 卡片内或局部二维结构（使用 space.* 管列沟） */
.ds-grid-2col {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: var(--ds-space-200);
}
```

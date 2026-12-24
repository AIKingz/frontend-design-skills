# ![Frontend Design Skills](./docs/images/cover.png)

<p align="center">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a> · <a href="./docs/gallery.md">图解</a> · <a href="https://github.com/AIKingz/frontend-design-skills/releases/latest/download/frontend-design-skills.zip"><strong>下载 ZIP</strong></a> · <a href="https://github.com/AIKingz/frontend-design-skills/releases">版本</a>
</p>

**单选一个 Skill，即可让 AI 输出纯正大厂前端设计系统质感与开箱即用 CSS Tokens。** 6 套独立的中文全栈前端设计 Skills，每套均覆盖该大厂的**设计价值观、明暗色彩语义、字体排印与中文适配、圆角与材质、表面层级、布局栅格、动效曲线、高频组件配方、多页面线框**及独立命名空间的 **`resources/tokens.css`**，六套体系之间**零交叉引用、零共享设计**。

```sh
npx skills add AIKingz/frontend-design-skills
```

在项目根目录运行，按提示选择技能和客户端（支持 Codex、Claude Code、Gemini CLI、Antigravity 等）。也可[单独下载](#按需下载)，手动安装无需 Node.js。

## 每套技能包含什么（6 文件独立设计包）

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 设计思想、核心决策速查表、按需阅读路由与去 AI 感审查清单 |
| `references/color-typography.md` | 明暗/高对比色彩系统、对比度红线、多色分类板、完整字阶与中文排印 |
| `references/components.md` | 按钮、表单、表格、卡片、导航、弹窗与反馈等高频组件视觉解剖与 CSS |
| `references/layout-motion.md` | 栅格断点、间距公式、表面高度/材质分层与官方贝塞尔/弹簧动效曲线 |
| `references/page-patterns.md` | 5 类高频业务页面的桌面/移动端文字线框与落地取舍 |
| `resources/tokens.css` | 独立前缀（`--apple-*` / `--md-*` / `--f2-*` / `--cds-*` / `--ds-*` / `--ant-*`）生产级 CSS 变量 |

## 同一张工单，六套体系演示

以客服工单 **#204 导出失败** 为例，下面展示六套体系在响应式信息取舍上的核心差异。**点图查看布局示例与验收方法**，点设计系统名称查看完整设计包总纲。

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#apple-hig"><img width="100%" src="./docs/images/apple-hig-layout.png" alt="Apple HIG · 收栏后保持位置"></a><br>
      <a href="./skills/apple-hig-layout/SKILL.md"><strong>Apple HIG</strong></a>（<code>--apple-*</code>）<br>动态语义色 · SF Pro/NY · Liquid Glass · 同心圆角 · 分栏保持位置
    </td>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#material-3"><img width="100%" src="./docs/images/material-3-layout.png" alt="Material 3 · 切换时保留草稿"></a><br>
      <a href="./skills/material-3-layout/SKILL.md"><strong>Material 3</strong></a>（<code>--md-*</code>）<br>HCT 色阶 · Surface Container · Shape Scale · 多窗格与 Spring 动效
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#fluent-2"><img width="100%" src="./docs/images/fluent-2-layout.png" alt="Fluent 2 · 收起次要命令"></a><br>
      <a href="./skills/fluent-2-layout/SKILL.md"><strong>Fluent 2</strong></a>（<code>--f2-*</code>）<br>浅中性聚焦 · Segoe 排印 · Acrylic/Mica · 命令栏与 Show/hide 裁剪
    </td>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#ibm-carbon"><img width="100%" src="./docs/images/carbon-spacing.png" alt="IBM Carbon · 区分指标与表单"></a><br>
      <a href="./skills/carbon-spacing/SKILL.md"><strong>IBM Carbon</strong></a>（<code>--cds-*</code>）<br>四套主题 · 0px 锐角 · 无阴影 Layering · 16 列 2x Grid 与双轨动效
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#atlassian"><img width="100%" src="./docs/images/atlassian-spacing.png" alt="Atlassian · 点击移动卡片"></a><br>
      <a href="./skills/atlassian-spacing/SKILL.md"><strong>Atlassian</strong></a>（<code>--ds-*</code>）<br>10 类语义色 · +2px 同心焦点环 · 4 级高度 · 12 列主区与高频 &lt;150ms 动效
    </td>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#ant-design"><img width="100%" src="./docs/images/ant-design-layout.png" alt="Ant Design · 从表格切到列表"></a><br>
      <a href="./skills/ant-design-layout/SKILL.md"><strong>Ant Design</strong></a>（<code>--ant-*</code>）<br>HSB 120 色 · 14px 五声音阶 · 6px 圆角 · 24 栅格与冒号/数字对齐
    </td>
  </tr>
</table>

图中展示同一工单的不同操作环节，均为原创布局示意。实际生成效果取决于项目、模型和输入材料。

## 试一次

**用 Codex 从零生成页面** · 已安装 `material-3-layout`

```text
$material-3-layout 按 Material Design 3 独立设计包设计并实现客服工单收件箱页面，
直接复用 resources/tokens.css 的 --md-* 变量，支持明暗主题切换与 390 / 1280px 响应。
```

**用 Claude Code 做全栈审查** · 已安装 `ant-design-layout`

```text
/ant-design-layout 对照 Ant Design 全栈技能审查我提供的工单列表截图和样式代码（antd 5）。
逐项检查画布与拂晓蓝克制度、14px 字阶与数字右对齐、6px/8px 圆角及 520px 侧栏折叠阈值，
先给出证据与最小改法，不要直接改代码。
```

**一条有用的审查意见会指出什么？** 例如，在 Ant Design 默认配置下，520 px 已进入 Grid 的 `xs` 范围，但 `Sider` 的 `xs` 折叠阈值为 480 px；同时还可以直接排查静态卡片是否误加浓重阴影、水平表单标签是否缺少冒号右对齐、金额列是否遗漏 `tabular-nums`。[查看 Ant Design 总纲与规范](./skills/ant-design-layout/SKILL.md)

## 安装到项目

[Vercel Skills CLI](https://github.com/vercel-labs/skills) 1.12.2 需要 Node.js 22.20.0 或更高版本，以下安装示例在 Node.js 24 上验证。第一条只列出技能，后几条按需选一，`--copy` 会复制完整设计包（含 `references/` 与 `resources/tokens.css`）。

```sh
npx skills add AIKingz/frontend-design-skills --list
```

**Codex · 安装全部六个**

```sh
npx skills add AIKingz/frontend-design-skills --skill "*" --agent codex --copy
```

**Claude Code · 只装 Ant Design**

```sh
npx skills add AIKingz/frontend-design-skills --skill ant-design-layout --agent claude-code --copy
```

**多智能体一次装齐（Codex + Claude Code + Gemini CLI）**

```sh
npx skills add AIKingz/frontend-design-skills --skill "*" --agent codex claude-code gemini-cli --copy
```

可替换 `--skill` 后的名称。若希望手动安装，解压后把含有 `SKILL.md` 的完整技能文件夹（连同 `references/` 和 `resources/`）放到下表任选一个位置。整包中的技能位于 `skills/` 下，每个分包直接包含同名文件夹。

| 客户端 | 当前项目 | 个人目录 | 显式调用 |
| --- | --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` | `~/.agents/skills/` | `$apple-hig-layout` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/apple-hig-layout` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.gemini/skills/` | `~/.gemini/skills/` | 按技能名启用 |

以 Codex 为例，检查路径是否为 `.agents/skills/apple-hig-layout/SKILL.md`（同级应包含 `references/` 与 `resources/tokens.css`）。如果列表还没有更新，重新打开客户端。技能包仅包含 Markdown 与纯 CSS Tokens，无需安装额外前端组件库。

## 按需下载

| 设计系统 | 技能总纲 | Tokens | 试用 | 独立下载 |
| --- | --- | --- | --- | --- |
| Apple HIG | [`apple-hig-layout`](./skills/apple-hig-layout/SKILL.md) | [`tokens.css`](./skills/apple-hig-layout/resources/tokens.css) | [图例与提示词](./docs/gallery.md#apple-hig) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/apple-hig-layout.zip) |
| Material 3 | [`material-3-layout`](./skills/material-3-layout/SKILL.md) | [`tokens.css`](./skills/material-3-layout/resources/tokens.css) | [图例与提示词](./docs/gallery.md#material-3) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/material-3-layout.zip) |
| Fluent 2 | [`fluent-2-layout`](./skills/fluent-2-layout/SKILL.md) | [`tokens.css`](./skills/fluent-2-layout/resources/tokens.css) | [图例与提示词](./docs/gallery.md#fluent-2) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/fluent-2-layout.zip) |
| IBM Carbon | [`carbon-spacing`](./skills/carbon-spacing/SKILL.md) | [`tokens.css`](./skills/carbon-spacing/resources/tokens.css) | [图例与提示词](./docs/gallery.md#ibm-carbon) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/carbon-spacing.zip) |
| Atlassian | [`atlassian-spacing`](./skills/atlassian-spacing/SKILL.md) | [`tokens.css`](./skills/atlassian-spacing/resources/tokens.css) | [图例与提示词](./docs/gallery.md#atlassian) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/atlassian-spacing.zip) |
| Ant Design | [`ant-design-layout`](./skills/ant-design-layout/SKILL.md) | [`tokens.css`](./skills/ant-design-layout/resources/tokens.css) | [图例与提示词](./docs/gallery.md#ant-design) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/ant-design-layout.zip) |

[全部技能 ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/frontend-design-skills.zip) · [SHA-256 校验清单](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/SHA256SUMS.txt) · [历史版本](https://github.com/AIKingz/frontend-design-skills/releases)

## 采用哪套规范

已有项目优先跟随现有组件库和主题。探索新页面时，**每次只选用其中 1 套 Skill**（严禁在同一页面混用多套体系），若需对比风格，可用同一份需求分别独立生成两版再定稿。六套文档均把 **官方明文**、**示例归纳** 和 **Web 适配建议** 分开标注，方便核对平台差异与组件版本。

这是独立整理的实践指南，与各设计系统厂商没有官方隶属或背书关系。发现规则与文档不符，欢迎[附上对应版本和官方链接反馈](https://github.com/AIKingz/frontend-design-skills/issues/new)。

# ![Frontend Design Skills](./docs/images/cover.png)

<p align="center">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a> · <a href="./docs/gallery.md">图解</a> · <a href="https://github.com/AIKingz/frontend-design-skills/releases/latest/download/frontend-design-skills.zip"><strong>下载 ZIP</strong></a> · <a href="https://github.com/AIKingz/frontend-design-skills/releases">版本</a>
</p>

**让 Codex 和 Claude Code 按设计规范生成和审查前端页面。** 6 个独立的中文 Skills，每份都附有官方出处、宽窄屏示例和审查清单。

```sh
npx skills add AIKingz/frontend-design-skills
```

在项目根目录运行，按提示选择技能和客户端。也可[单独下载](#按需下载)，手动安装无需 Node.js。

## 同一张工单，六种布局

客服正在处理 **#204 导出失败**。窗口从桌面宽度缩到手机宽度，哪些信息必须留下？下图用虚构数据演示六个具体取舍。**点图查看提示词和验收方法**，点设计系统名称查看技能原文。

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#apple-hig"><img width="100%" src="./docs/images/apple-hig-layout.png" alt="Apple HIG · 收栏后保持位置"></a><br>
      <a href="./skills/apple-hig-layout/SKILL.md"><strong>Apple HIG</strong></a><br>收栏后保持位置
    </td>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#material-3"><img width="100%" src="./docs/images/material-3-layout.png" alt="Material 3 · 切换时保留草稿"></a><br>
      <a href="./skills/material-3-layout/SKILL.md"><strong>Material 3</strong></a><br>切换时保留草稿
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#fluent-2"><img width="100%" src="./docs/images/fluent-2-layout.png" alt="Fluent 2 · 收起次要命令"></a><br>
      <a href="./skills/fluent-2-layout/SKILL.md"><strong>Fluent 2</strong></a><br>收起次要命令
    </td>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#ibm-carbon"><img width="100%" src="./docs/images/carbon-spacing.png" alt="IBM Carbon · 区分指标与表单"></a><br>
      <a href="./skills/carbon-spacing/SKILL.md"><strong>IBM Carbon</strong></a><br>区分指标与表单
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#atlassian"><img width="100%" src="./docs/images/atlassian-spacing.png" alt="Atlassian · 点击移动卡片"></a><br>
      <a href="./skills/atlassian-spacing/SKILL.md"><strong>Atlassian</strong></a><br>点击移动卡片
    </td>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#ant-design"><img width="100%" src="./docs/images/ant-design-layout.png" alt="Ant Design · 从表格切到列表"></a><br>
      <a href="./skills/ant-design-layout/SKILL.md"><strong>Ant Design</strong></a><br>从表格切到列表
    </td>
  </tr>
</table>

图中展示同一工单的不同操作环节，均为原创布局示意。实际生成效果取决于项目、模型和输入材料。

## 试一次

**用 Codex 做方案** · 已安装 `material-3-layout`

```text
$material-3-layout 设计客服工单收件箱。用户正在给 #204 写回复。
画出 390 和 1280 CSS px 两种布局，说明从宽屏切到窄屏再返回列表时，
如何保留当前工单、筛选条件和未发送的草稿。先只给方案。
```

**用 Claude Code 做审查** · 已安装 `ant-design-layout`

```text
/ant-design-layout 审查我提供的工单列表截图和布局代码。项目用 antd 5。
在 520 px 宽时，侧栏仍然展开，操作列被遮挡。请给出证据、最小改法和复测步骤。
把需要实际运行才能确认的行为单列出来，先不要改代码。
```

**一条有用的审查意见会指出什么？** 例如，在 Ant Design 默认配置下，520 px 已进入 Grid 的 `xs` 范围，但 `Sider` 的 `xs` 折叠阈值为 480 px。如果要求在 576 px 以下折叠，可先核实侧栏是否配置为 `sm`，再分别用 575 和 576 px 复测。[查看 Grid 与 Sider 的断点对照](./skills/ant-design-layout/SKILL.md)

## 安装到项目

[Vercel Skills CLI](https://github.com/vercel-labs/skills) 1.12.2 需要 Node.js 22.20.0 或更高版本，以下安装示例在 Node.js 24 上验证。第一条只列出技能。后两条按需选一，`--copy` 会复制文件，适合不便使用符号链接的环境。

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

可替换 `--skill` 后的名称。若希望手动安装，解压后把含有 `SKILL.md` 的文件夹放到下表任选一个位置。整包中的技能位于 `skills/` 下，每个分包直接包含同名文件夹。遇到同名目录先比较内容。

| 客户端 | 当前项目 | 个人目录 | 显式调用 |
| --- | --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` | `~/.agents/skills/` | `$apple-hig-layout` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/apple-hig-layout` |

以 Codex 为例，检查路径是否为 `.agents/skills/apple-hig-layout/SKILL.md`。如果列表还没有更新，重新打开客户端。技能本身仅包含 Markdown，无需安装前端组件库。

## 按需下载

| 设计系统 | 技能名与原文 | 试用 | 独立下载 |
| --- | --- | --- | --- |
| Apple HIG | [`apple-hig-layout`](./skills/apple-hig-layout/SKILL.md) | [图例与提示词](./docs/gallery.md#apple-hig) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/apple-hig-layout.zip) |
| Material 3 | [`material-3-layout`](./skills/material-3-layout/SKILL.md) | [图例与提示词](./docs/gallery.md#material-3) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/material-3-layout.zip) |
| Fluent 2 | [`fluent-2-layout`](./skills/fluent-2-layout/SKILL.md) | [图例与提示词](./docs/gallery.md#fluent-2) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/fluent-2-layout.zip) |
| IBM Carbon | [`carbon-spacing`](./skills/carbon-spacing/SKILL.md) | [图例与提示词](./docs/gallery.md#ibm-carbon) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/carbon-spacing.zip) |
| Atlassian | [`atlassian-spacing`](./skills/atlassian-spacing/SKILL.md) | [图例与提示词](./docs/gallery.md#atlassian) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/atlassian-spacing.zip) |
| Ant Design | [`ant-design-layout`](./skills/ant-design-layout/SKILL.md) | [图例与提示词](./docs/gallery.md#ant-design) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/ant-design-layout.zip) |

[全部技能 ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/frontend-design-skills.zip) · [SHA-256 校验清单](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/SHA256SUMS.txt) · [历史版本](https://github.com/AIKingz/frontend-design-skills/releases)

## 采用哪套规范

已有项目优先跟随现有组件库和主题。探索新页面时，可以拿同一份需求分别试两套规范，再确定主体系。六份文档都把 **官方明文**、**示例归纳** 和 **Web 适配建议** 分开标注，方便核对平台差异和组件版本。

这是独立整理的实践指南，与各设计系统厂商没有官方隶属或背书关系。发现规则与文档不符，欢迎[附上对应版本和官方链接反馈](https://github.com/AIKingz/frontend-design-skills/issues/new)。

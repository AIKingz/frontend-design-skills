# ![Frontend Design Skills](./docs/images/cover.png)

<p align="center">
  <a href="./README.md">中文</a> · <strong>English</strong> · <a href="./docs/gallery.md">Gallery</a> · <a href="https://github.com/AIKingz/frontend-design-skills/releases/latest/download/frontend-design-skills.zip"><strong>ZIP</strong></a> · <a href="https://github.com/AIKingz/frontend-design-skills/releases">Releases</a>
</p>

**Six layout skills for Codex and Claude Code.** Design a responsive screen, adapt an existing view, or review a layout against Apple HIG, Google Material 3, Microsoft Fluent 2, IBM Carbon, Atlassian, or Ant Design.

Each skill is a standalone **Chinese-language** `SKILL.md` with links to the official guidance, examples for wide and narrow screens, and a review checklist. You can ask your agent to respond in English.

```sh
npx skills add AIKingz/frontend-design-skills
```

Run in your project and select the skills and agent you use. Prefer a manual install? [Download one skill or the bundle](#downloads).

## One support ticket, six layout decisions

A support agent is working on **#204, a failed export**. What needs to stay visible when the window narrows? These original illustrations use fictional data and focus on different steps of the same workflow. Select an image for the Chinese walkthrough or the name for the full skill.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#apple-hig"><img width="100%" src="./docs/images/apple-hig-layout.png" alt="Apple HIG · Return to the selected ticket"></a><br>
      <a href="./skills/apple-hig-layout/SKILL.md"><strong>Apple HIG</strong></a><br>Return to the selected ticket
    </td>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#material-3"><img width="100%" src="./docs/images/material-3-layout.png" alt="Material 3 · Keep a draft as panes collapse"></a><br>
      <a href="./skills/material-3-layout/SKILL.md"><strong>Material 3</strong></a><br>Keep a draft as panes collapse
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#fluent-2"><img width="100%" src="./docs/images/fluent-2-layout.png" alt="Fluent 2 · Keep primary actions in reach"></a><br>
      <a href="./skills/fluent-2-layout/SKILL.md"><strong>Fluent 2</strong></a><br>Keep primary actions in reach
    </td>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#ibm-carbon"><img width="100%" src="./docs/images/carbon-spacing.png" alt="IBM Carbon · Space metrics and filters differently"></a><br>
      <a href="./skills/carbon-spacing/SKILL.md"><strong>IBM Carbon</strong></a><br>Space metrics and filters differently
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#atlassian"><img width="100%" src="./docs/images/atlassian-spacing.png" alt="Atlassian · Move tickets without dragging"></a><br>
      <a href="./skills/atlassian-spacing/SKILL.md"><strong>Atlassian</strong></a><br>Move tickets without dragging
    </td>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#ant-design"><img width="100%" src="./docs/images/ant-design-layout.png" alt="Ant Design · Turn a wide table into a list"></a><br>
      <a href="./skills/ant-design-layout/SKILL.md"><strong>Ant Design</strong></a><br>Turn a wide table into a list
    </td>
  </tr>
</table>

## Try it

**Design a view with Codex** after installing `material-3-layout`.

```text
$material-3-layout Sketch a support inbox at 390 and 1280 CSS pixels.
I am drafting a reply to ticket #204. Show what happens to the selection,
filters and draft when I resize and go back. Reply in English. No code yet.
```

**Review a screen with Claude Code** after installing `ant-design-layout`.

```text
/ant-design-layout Review the attached screenshot and layout code for an antd 5
ticket list. At 520 px the sidebar covers the action column. Give evidence,
a minimal fix and a retest plan in English. Flag anything requiring a live test.
Do not edit files.
```

For example, at 520 px the default Grid is in its `xs` range, while a Sider configured with `xs` collapses below 480 px. If the intended threshold is 576 px, check for `sm` on the Sider and test at 575 and 576 px. [See the breakpoint table](./skills/ant-design-layout/SKILL.md).

## Project installation

[Vercel Skills CLI](https://github.com/vercel-labs/skills) 1.12.2 requires Node.js 22.20.0 or newer. These examples were checked with Node.js 24. Preview the available names without installing anything.

```sh
npx skills add AIKingz/frontend-design-skills --list
```

**All six for Codex**

```sh
npx skills add AIKingz/frontend-design-skills --skill "*" --agent codex --copy
```

**Just Ant Design for Claude Code**

```sh
npx skills add AIKingz/frontend-design-skills --skill ant-design-layout --agent claude-code --copy
```

Change the value of `--skill` for a different system. The `--copy` option avoids symlinks.

To install manually, extract the archive and copy each desired folder containing `SKILL.md` into one of the following locations. Individual ZIPs contain a single named folder. The bundle keeps them under `skills/`. Check for an existing folder with the same name before copying.

| Agent | Current project | Personal | Invoke |
| --- | --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` | `~/.agents/skills/` | `$apple-hig-layout` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/apple-hig-layout` |

For instance, the Codex project path should be `.agents/skills/apple-hig-layout/SKILL.md`. Restart the agent if the new skill has not appeared. The skills contain Markdown only and require no UI framework.

## Downloads

| Design system | Skill and instructions | Example | Download |
| --- | --- | --- | --- |
| Apple HIG | [`apple-hig-layout`](./skills/apple-hig-layout/SKILL.md) | [Walkthrough](./docs/gallery.md#apple-hig) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/apple-hig-layout.zip) |
| Material 3 | [`material-3-layout`](./skills/material-3-layout/SKILL.md) | [Walkthrough](./docs/gallery.md#material-3) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/material-3-layout.zip) |
| Fluent 2 | [`fluent-2-layout`](./skills/fluent-2-layout/SKILL.md) | [Walkthrough](./docs/gallery.md#fluent-2) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/fluent-2-layout.zip) |
| IBM Carbon | [`carbon-spacing`](./skills/carbon-spacing/SKILL.md) | [Walkthrough](./docs/gallery.md#ibm-carbon) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/carbon-spacing.zip) |
| Atlassian | [`atlassian-spacing`](./skills/atlassian-spacing/SKILL.md) | [Walkthrough](./docs/gallery.md#atlassian) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/atlassian-spacing.zip) |
| Ant Design | [`ant-design-layout`](./skills/ant-design-layout/SKILL.md) | [Walkthrough](./docs/gallery.md#ant-design) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/ant-design-layout.zip) |

[All six skills](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/frontend-design-skills.zip) · [SHA-256 checksums](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/SHA256SUMS.txt) · [Past releases](https://github.com/AIKingz/frontend-design-skills/releases)

## Working with the guidance

Start with the library and theme already in your project. For a new interface, try the same brief with two skills separately before choosing a system. The labels `[官方明文]`, `[示例归纳]` and `[Web 适配建议]` distinguish published guidance, worked examples and web implementation advice.

This independent collection has no vendor affiliation or endorsement. [Report a discrepancy](https://github.com/AIKingz/frontend-design-skills/issues/new) with the relevant version and a link to the source.

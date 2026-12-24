# ![Frontend Design Skills](./docs/images/cover.png)

<p align="center">
  <a href="./README.md">中文</a> · <strong>English</strong> · <a href="./docs/gallery.md">Gallery</a> · <a href="https://github.com/AIKingz/frontend-design-skills/releases/latest/download/frontend-design-skills.zip"><strong>ZIP</strong></a> · <a href="https://github.com/AIKingz/frontend-design-skills/releases">Releases</a>
</p>

**Six standalone full-stack frontend design system skills for Codex, Claude Code, and Gemini.** Pick any single skill to design, build, or audit complete interfaces in the exact aesthetic of **Apple HIG**, **Google Material 3**, **Microsoft Fluent 2**, **IBM Carbon**, **Atlassian**, or **Ant Design**.

Each skill is a **self-contained Chinese-language** 6-file package covering design philosophy, light/dark semantic color roles, typography & CJK adaptation, corner radius & materials, surface elevation, layout grids, motion curves, component recipes, 5 page wireframes, and ready-to-use CSS custom properties (`resources/tokens.css`) with zero cross-references and isolated CSS namespaces. You can ask your agent to respond in English.

```sh
npx skills add AIKingz/frontend-design-skills
```

Run in your project and select the skills and agent you use. Prefer a manual install? [Download one skill or the bundle](#downloads).

## What each package includes (6 files per skill)

| File | Scope |
|---|---|
| `SKILL.md` | Core design principles, decision tables, progressive reading index, and anti-AI-slop checklist |
| `references/color-typography.md` | Light/Dark/High-Contrast color roles, WCAG thresholds, categorical palettes, type ramps, CJK rules |
| `references/components.md` | Component anatomy & CSS recipes (buttons, inputs, tables, cards, navigation, dialogs, feedback) |
| `references/layout-motion.md` | Grid breakpoints, spacing formulas, elevation/material layering, and easing/spring motion curves |
| `references/page-patterns.md` | 5 end-to-end desktop & mobile ASCII wireframes with design trade-offs |
| `resources/tokens.css` | Production CSS variables under an isolated prefix (`--apple-*`, `--md-*`, `--f2-*`, `--cds-*`, `--ds-*`, `--ant-*`) |

## One support ticket, six design system decisions

A support agent is working on **#204, a failed export**. These original illustrations use fictional data and highlight how each system handles responsive density and hierarchy. Select an image for the Chinese layout walkthrough or the system name for the full skill package.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#apple-hig"><img width="100%" src="./docs/images/apple-hig-layout.png" alt="Apple HIG · Return to the selected ticket"></a><br>
      <a href="./skills/apple-hig-layout/SKILL.md"><strong>Apple HIG</strong></a> (<code>--apple-*</code>)<br>Dynamic colors · SF Pro/NY · Liquid Glass · Concentric radii · Split navigation
    </td>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#material-3"><img width="100%" src="./docs/images/material-3-layout.png" alt="Material 3 · Keep a draft as panes collapse"></a><br>
      <a href="./skills/material-3-layout/SKILL.md"><strong>Material 3</strong></a> (<code>--md-*</code>)<br>HCT tonal palette · Surface Containers · Shape scale · Canonical panes &amp; Spring motion
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#fluent-2"><img width="100%" src="./docs/images/fluent-2-layout.png" alt="Fluent 2 · Keep primary actions in reach"></a><br>
      <a href="./skills/fluent-2-layout/SKILL.md"><strong>Fluent 2</strong></a> (<code>--f2-*</code>)<br>Neutral hierarchy · Segoe ramp · Acrylic/Mica · Command overflow &amp; Show/hide
    </td>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#ibm-carbon"><img width="100%" src="./docs/images/carbon-spacing.png" alt="IBM Carbon · Space metrics and filters differently"></a><br>
      <a href="./skills/carbon-spacing/SKILL.md"><strong>IBM Carbon</strong></a> (<code>--cds-*</code>)<br>4 themes · 0px sharp geometry · Shadowless Layering · 16-col 2x Grid &amp; dual motion
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#atlassian"><img width="100%" src="./docs/images/atlassian-spacing.png" alt="Atlassian · Move tickets without dragging"></a><br>
      <a href="./skills/atlassian-spacing/SKILL.md"><strong>Atlassian</strong></a> (<code>--ds-*</code>)<br>10 color roles · +2px focus ring · 4 elevation levels · 12-col main grid &amp; &lt;150ms motion
    </td>
    <td width="50%" valign="top">
      <a href="./docs/gallery.md#ant-design"><img width="100%" src="./docs/images/ant-design-layout.png" alt="Ant Design · Turn a wide table into a list"></a><br>
      <a href="./skills/ant-design-layout/SKILL.md"><strong>Ant Design</strong></a> (<code>--ant-*</code>)<br>HSB 120 colors · 14px pentatonic ramp · 6px radius · 24-col grid &amp; tabular alignment
    </td>
  </tr>
</table>

## Try it

**Generate a themed UI with Codex** after installing `material-3-layout`.

```text
$material-3-layout Build a support ticket inbox following Material Design 3.
Reuse the --md-* variables from resources/tokens.css, support light/dark mode,
and preserve selection, filters, and reply draft between 390 and 1280 CSS px. Reply in English.
```

**Audit a screen with Claude Code** after installing `ant-design-layout`.

```text
/ant-design-layout Review the attached screenshot and CSS for an antd 5 ticket list.
Check canvas contrast, 14px typography/right-aligned numbers, 6px/8px radii, and the 520 px sidebar fold threshold.
Give evidence, a minimal fix, and a retest plan in English. Do not edit files.
```

For example, at 520 px the default Grid is in its `xs` range while a Sider configured with `xs` collapses below 480 px, and the audit also checks static card shadows, colon-aligned form labels, and `tabular-nums`. [See the Ant Design overview](./skills/ant-design-layout/SKILL.md).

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

**All six across Codex, Claude Code, and Gemini CLI**

```sh
npx skills add AIKingz/frontend-design-skills --skill "*" --agent codex claude-code gemini-cli --copy
```

Change the value of `--skill` for a different system. The `--copy` option copies the full folder (`SKILL.md`, `references/`, and `resources/tokens.css`) instead of symlinking.

To install manually, extract the archive and copy each desired folder containing `SKILL.md` (along with its `references/` and `resources/` subdirectories) into one of the following locations. Individual ZIPs contain a single named folder. The bundle keeps them under `skills/`.

| Agent | Current project | Personal | Invoke |
| --- | --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` | `~/.agents/skills/` | `$apple-hig-layout` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/apple-hig-layout` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.gemini/skills/` | `~/.gemini/skills/` | Invoke by skill name |

For instance, the Codex project path should be `.agents/skills/apple-hig-layout/SKILL.md` with `references/` and `resources/tokens.css` beside it. Restart the agent if the new skill has not appeared. The packages contain Markdown and pure CSS Tokens only, requiring no UI framework.

## Downloads

| Design system | Skill overview | Tokens | Example | Download |
| --- | --- | --- | --- | --- |
| Apple HIG | [`apple-hig-layout`](./skills/apple-hig-layout/SKILL.md) | [`tokens.css`](./skills/apple-hig-layout/resources/tokens.css) | [Walkthrough](./docs/gallery.md#apple-hig) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/apple-hig-layout.zip) |
| Material 3 | [`material-3-layout`](./skills/material-3-layout/SKILL.md) | [`tokens.css`](./skills/material-3-layout/resources/tokens.css) | [Walkthrough](./docs/gallery.md#material-3) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/material-3-layout.zip) |
| Fluent 2 | [`fluent-2-layout`](./skills/fluent-2-layout/SKILL.md) | [`tokens.css`](./skills/fluent-2-layout/resources/tokens.css) | [Walkthrough](./docs/gallery.md#fluent-2) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/fluent-2-layout.zip) |
| IBM Carbon | [`carbon-spacing`](./skills/carbon-spacing/SKILL.md) | [`tokens.css`](./skills/carbon-spacing/resources/tokens.css) | [Walkthrough](./docs/gallery.md#ibm-carbon) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/carbon-spacing.zip) |
| Atlassian | [`atlassian-spacing`](./skills/atlassian-spacing/SKILL.md) | [`tokens.css`](./skills/atlassian-spacing/resources/tokens.css) | [Walkthrough](./docs/gallery.md#atlassian) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/atlassian-spacing.zip) |
| Ant Design | [`ant-design-layout`](./skills/ant-design-layout/SKILL.md) | [`tokens.css`](./skills/ant-design-layout/resources/tokens.css) | [Walkthrough](./docs/gallery.md#ant-design) | [ZIP](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/ant-design-layout.zip) |

[All six skills](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/frontend-design-skills.zip) · [SHA-256 checksums](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/SHA256SUMS.txt) · [Past releases](https://github.com/AIKingz/frontend-design-skills/releases)

## Working with the guidance

Start with the library and theme already in your project. For a new interface, **use only one skill per page** so design rules never collide—if you want to compare systems, generate two separate versions from the same brief. The labels `[官方明文]`, `[示例归纳]` and `[Web 适配建议]` distinguish published guidance, worked examples and web implementation advice.

This independent collection has no vendor affiliation or endorsement. [Report a discrepancy](https://github.com/AIKingz/frontend-design-skills/issues/new) with the relevant version and a link to the source.

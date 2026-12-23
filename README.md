# 前端设计规范 Skills

用六套设计系统指导 AI 生成页面、调整布局和审查现有界面。每套规范都是一份独立的中文 `SKILL.md`，可以只装项目需要的那一套。

**[下载全部 6 个 Skills（ZIP）](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/frontend-design-skills.zip)** · [查看版本记录](https://github.com/AIKingz/frontend-design-skills/releases) · [浏览全部 Skills](./skills/)

## 哪套适合你的页面

已有项目优先沿用正在使用的设计系统。新项目可以从下表选一个最接近的任务，点技能名查看全部规则和宽窄屏线框。

| 设计系统 | Skill | 它会帮你判断什么 |
| --- | --- | --- |
| Apple HIG | [apple-hig-layout](./skills/apple-hig-layout/SKILL.md) | 文档库从三栏收成一栏，怎样保留当前文档、上级路径和编辑状态？ |
| Google Material 3 | [material-3-layout](./skills/material-3-layout/SKILL.md) | 收件箱、编辑器和图库，分别适合列表详情、辅助窗格还是信息流？ |
| Microsoft Fluent 2 | [fluent-2-layout](./skills/fluent-2-layout/SKILL.md) | 办公界面缩窄后，哪些命令可收入菜单，哪些字段必须留下？ |
| IBM Carbon | [carbon-spacing](./skills/carbon-spacing/SKILL.md) | 指标、带标签的筛选框和表格同页时，如何选择列槽并对齐文字？ |
| Atlassian Design System | [atlassian-spacing](./skills/atlassian-spacing/SKILL.md) | 目录、长文和看板如何切换内容宽度，侧面板打开后卡片如何重排？ |
| Ant Design | [ant-design-layout](./skills/ant-design-layout/SKILL.md) | 24 栅格、侧栏折叠、横向表单和金额列怎样配合？ |

## 快速开始

1. [下载压缩包](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/frontend-design-skills.zip)并解压，打开其中的 `skills/` 目录。
2. 将所选的**技能文件夹**放到下表中任一目标目录。安装全部时复制 `skills/` 下的六个子目录。遇到同名文件夹先比较内容，避免覆盖本地修改。
3. 在目标项目中启动客户端，用技能名发出请求。如果列表没有更新，重新启动客户端再检查目录层级。

| 客户端 | 仅当前项目 | 当前用户的所有项目 | 显式调用示例 |
| --- | --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` | `~/.agents/skills/` | `$ant-design-layout` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/ant-design-layout` |

例如，项目内安装一个 Codex 技能后，文件路径应为 `.agents/skills/ant-design-layout/SKILL.md`。这 6 个技能只包含 Markdown，使用指南本身无需安装脚本或组件库。

## 试用

### 生成一个页面

```text
$material-3-layout 为客服设计一个工单收件箱。用户要连续处理多条工单，
每条都有未发送的回复草稿。画出 390 和 1280 CSS px 的布局，
说明打开详情、缩窄窗口和返回列表时如何保留状态。只给方案。
```

### 审查已有页面

```text
/ant-design-layout 审查我提供的订单页截图和布局代码。项目使用 antd 5。
在 520 px 宽时，侧栏仍占据内容区，金额列被截断。
请按影响排序，指出每个问题的证据、最小改法和复测步骤。先不修改文件。
```

只提供截图时，可先检查层次、对齐和可见遮挡。要判断组件版本、断点配置、键盘顺序或返回行为，请附上相关代码或操作步骤。

## 同一个问题，不同的判断方法

**右侧面板打开后，三张概览卡挤在一起。**

- 用 [Atlassian](./skills/atlassian-spacing/SKILL.md) 时，先区分视口和主内容区。在 1280 px 的视口中，扣除两侧面板后可能只剩 720 px。保持 12 列，把三张各跨 4 列的卡片调整为首行两张各跨 6 列，下一张跨 12 列。
- 用 [Fluent 2](./skills/fluent-2-layout/SKILL.md) 时，先判断侧栏是否需要同时可见。如果它只展示最近动态，可移到主内容下方，把横向空间留给文件名、版本和主操作。

这是同一需求在两套体系下的示例。需要比较时可以分别调用，实施时选定一个主体系，沿用项目已有的组件、主题和空间尺度。

## 如何阅读各份规范

| 标记 | 含义 |
| --- | --- |
| `[官方明文]` | 官方资料明确说明的原则、参数或平台行为，正文附来源链接 |
| `[示例归纳]` | 从典型任务提炼的布局选择与示例数值，可随内容调整 |
| `[Web 适配建议]` | 针对浏览器、交互和响应式实现的建议，需结合项目验证 |

这是一套独立整理的中文实践指南。各设计系统名称用于标明参考来源，与相关厂商没有官方隶属或背书关系。组件行为可能随版本变化，实施时请核对项目依赖与对应官方文档。

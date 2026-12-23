# 同一张工单，六种布局

[返回首页](../README.md) · [English overview](../README.en.md) · [下载六个技能](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/frontend-design-skills.zip)

这组图使用虚构工单 **#204 导出失败**。用户反馈月报导出卡在 90%，客服要找到工单、回复用户，并把它移交给技术支持。六张图分别展示这一流程中的一个布局选择。左边是宽屏，右边是窄屏。图为原创示意，尺寸按展示比例绘制。

下面的提示词可在 Codex 中使用。使用 Claude Code 时，把开头的 `$` 换成 `/`。没有安装客户端也可以打开各节的「技能原文」直接阅读规则。

[Apple HIG](#apple-hig) · [Material 3](#material-3) · [Fluent 2](#fluent-2) · [IBM Carbon](#ibm-carbon) · [Atlassian](#atlassian) · [Ant Design](#ant-design)

## Apple HIG

**在三栏之间保持位置**　客服需要在不同队列之间切换，同时阅读当前工单。

[![Apple HIG 宽窄屏示意图，在三栏之间保持位置](./images/apple-hig-layout.png)](./images/apple-hig-layout.png)

```text
$apple-hig-layout 为工单收件箱设计 Apple HIG 风格的三栏界面。用户已在“收件箱”选中 #204，
正在写回复。画出缩窄窗口和从详情返回时的状态。说明键盘焦点去哪里。
```

让队列、工单、正文分别占一栏，沿途保留选择。窄屏详情左上角保留「收件箱」，直接告诉用户会回到哪里。

**验收**　选中 #204，向下滚动，输入草稿。缩窄后返回，再次进入。检查选中行、列表位置和草稿，另测放大字号时工具栏是否遮住正文。

[技能原文](../skills/apple-hig-layout/SKILL.md) · [下载 Apple HIG 单包](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/apple-hig-layout.zip) · [回到目录](#同一张工单六种布局)

## Material 3

**窄屏一次处理一个对象**　用户正在处理工单，旁边的列表负责切换对象。

[![Material 3 宽窄屏示意图，窄屏一次处理一个对象](./images/material-3-layout.png)](./images/material-3-layout.png)

```text
$material-3-layout 按 Material 3 设计工单列表和回复区。浏览器宽 900 CSS px，导航占 80，
两侧边距各 24。列表至少宽 320，详情至少宽 480，窗格间隔 24。
判断能否并排，说明未发送的回复放在哪里。
```

这里列表决定详情，适用 List-detail。示例中的可用宽度为 900 − 80 − 48 = 772 px，双栏需要 320 + 480 + 24 = 824 px。因此优先保留当前详情。数字来自这份需求，Android 的 dp 分类单独判断。

**验收**　在净宽 823 和 824 px 附近试排。缩放后检查 #204、草稿和筛选条件。无选中项时，展开双栏应看到待选择的提示。

[技能原文](../skills/material-3-layout/SKILL.md) · [下载 Material 3 单包](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/material-3-layout.zip) · [回到目录](#同一张工单六种布局)

## Fluent 2

**把常用命令留给当前对象**　负责人刚确认问题已经解决，需要一键关闭当前工单。

[![Fluent 2 宽窄屏示意图，把常用命令留给当前对象](./images/fluent-2-layout.png)](./images/fluent-2-layout.png)

```text
$fluent-2-layout 为 Fluent 2 工单页安排解决、分派、稍后处理、标签和收藏五个命令。
窄屏只容得下两个按钮。请保留处理对象，给出“更多”菜单的键盘路径。
```

主命令「解决」留在可见区域，其他命令进「更多」。窄屏同时展示 #204 和标题。另一个团队如果更常分派工单，应按其工作流调整优先级。

**验收**　用键盘进入菜单，按 Esc 后检查焦点。再换一张工单，确认条件性禁用状态与命令作用的对象已一同更新。

[技能原文](../skills/fluent-2-layout/SKILL.md) · [下载 Fluent 2 单包](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/fluent-2-layout.zip) · [回到目录](#同一张工单六种布局)

## IBM Carbon

**为指标和表单分别留空间**　值班人员先查看队列压力，再筛选待处理工单。

[![IBM Carbon 宽窄屏示意图，为指标和表单分别留空间](./images/carbon-spacing.png)](./images/carbon-spacing.png)

```text
$carbon-spacing 用 IBM Carbon 排列四个指标、支持组和状态筛选框，以及工单表格。
给出 16、8、4 列的跨度方案，标出各区使用的列槽模式和理由。
```

四个指标共同表达队列状态，可用 Condensed。带标签的两项筛选使用 Wide，单独安排内距。窄屏时每个指标占 2/4 列，筛选项各占 4/4 列。

**验收**　对齐标题、筛选标签和表格首列。确认两边已有的列内距没有再叠加一道水平间隔。若工单表必须横向滚动，检查滚动是否局限在表格内。

[技能原文](../skills/carbon-spacing/SKILL.md) · [下载 IBM Carbon 单包](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/carbon-spacing.zip) · [回到目录](#同一张工单六种布局)

## Atlassian

**在看板上移动工单**　手机用户需要将 #204 从「待处理」移动到「调查中」。

[![Atlassian 宽窄屏示意图，在看板上移动工单](./images/atlassian-spacing.png)](./images/atlassian-spacing.png)

```text
$atlassian-spacing 按 Atlassian Design System 为工单看板设计桌面和手机视图。
说明列、静止卡片和移动中的卡片各用什么表面。再给出不拖动的转移路径。
```

主内容用可横向扩展的 Fluid 网格。列背景采用 Sunken，可移动卡片使用 Raised。拖动状态或选择菜单放在 Overlay 层。窄屏点卡片菜单中的「移动到」，再选「调查中」。

**验收**　点击和键盘都能完成移动。取消时工单留在原列，完成时原列少一张、目标列多一张，焦点落在可见且有意义的位置。

[技能原文](../skills/atlassian-spacing/SKILL.md) · [下载 Atlassian 单包](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/atlassian-spacing.zip) · [回到目录](#同一张工单六种布局)

## Ant Design

**让列表在窄屏下保留操作入口**　客服要按状态查找工单，并比较等待时间。

[![Ant Design 宽窄屏示意图，让列表在窄屏下保留操作入口](./images/ant-design-layout.png)](./images/ant-design-layout.png)

```text
$ant-design-layout 项目用 antd 5。为工单查询表单和结果表格安排 24 栅格。
从 1280 缩到 520 CSS px，侧栏和筛选项如何收起？
保留编号、状态、等待分钟和查看入口，说明要测试的两个临界宽度。
```

宽屏下筛选项、按钮组可各占 8/24，明细占 24/24。缩窄后把筛选收进有名称的入口，逐条展示关键信息。按默认配置若要在 576 px 以下折叠侧栏，选 Sider 的 sm。

**验收**　用 575 和 576 px 检查折叠行为。比较 3、17、29 分钟是否右对齐，确认窄屏仍能打开 #204 并返回原页。若首要任务是横向对比多列，优先保留可局部滚动的表格。

[技能原文](../skills/ant-design-layout/SKILL.md) · [下载 Ant Design 单包](https://github.com/AIKingz/frontend-design-skills/releases/latest/download/ant-design-layout.zip) · [回到目录](#同一张工单六种布局)

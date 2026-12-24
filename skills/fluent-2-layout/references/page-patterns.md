# Microsoft Fluent 2 · 典型页面架构与响应落地模式

> **依据标注说明**：本册将 Fluent 2 官方布局、色彩、组件与动效规则落地为 5 类高频企业办公页面蓝图。`[官方明文]` 对应规范依据，`[示例归纳]` 对应 Fluent UI v9 常见组件组合，`[Web 适配建议]` 对应宽/窄屏 CSS 工程实现与设计取舍。

---

## 模式一：团队协作枢纽工作台（Team Hub Workspace）

> 适用场景：项目主页、部门协作门户、文档与动态汇聚工作台。

### 宽屏线框（`xx-large: 1366px+`，12 列网格 8+4 Region 划分）
```text
+------------------------------------------------------------------------------+
| [Logo] Workspace Hub         [Search: Ctrl+K ............]   [?] [Bell] (AV) |  <- 48px 轻浅顶栏 (bg-1 + 1px stroke-2)
+------------------+-----------------------------------------------------------+
| Side Nav (240px) | Command Bar: [+ New v] | Upload | Share | ...   [Filter]  |  <- 44px Command Bar (SplitButton + Subtle)
| bg-3 (#F5F5F5)   +-------------------------------------+---------------------+
|                  | MAIN REGION (8 cols, bg-1 cards)    | SIDE REGION (4 cols)|
| | Home  (active) | +---------------------------------+ | +-----------------+ |
|   Projects       | | Recent files (Subtitle 2)       | | | Team activity   | |
|   Documents      | | [Doc] Q3 plan.docx   (AV) 2h    | | | (AV) Lin 10m    | |
|   Calendar       | |  "Updated timeline summary..."  | | |  Commented...   | |
|   Members        | +---------------------------------+ | | (AV) Mei 1h     | |
|                  | +---------------+ +---------------+ | +-----------------+ |
| ---------------- | | Metric Card A | | Metric Card B | | +-----------------+ |
|   Settings       | | 24 active     | | 96% on track  | | | Upcoming (3)    | |
|                  | +---------------+ +---------------+ | +-----------------+ |
+------------------+-------------------------------------+---------------------+
```

### 窄屏线框（`small/medium: < 640px`，`Show/hide` + `Reposition`）
```text
+------------------------------------+
| [=] Workspace Hub       [Q]  (AV)  |  <- Side Nav 折叠为 Overlay Drawer ($shadow28)
+------------------------------------+
| [+ New v]  [Upload]          [...] |  <- Command Bar 溢出收入 ... (Acrylic Popover)
+------------------------------------+
| Recent files                       |
| +--------------------------------+ |  <- Show/hide [官方明文]: <640px 隐藏 Persona
| | [Doc] Q3 plan.docx           > | |     头像、日期与两行摘要，首屏多展示条目
| | [Doc] Launch checklist.xlsx  > | |
| +--------------------------------+ |
| +--------------+ +---------------+ |  <- Reflow: 指标卡保持双列紧凑或单列
| | 24 active    | | 96% on track  | |
| +--------------+ +---------------+ |
| Team activity (Reposition 至下方)   |
| +--------------------------------+ |
| | Lin commented · 10m ago        | |
| +--------------------------------+ |
+------------------------------------+
```

### 视觉、材质与响应落地配方 `[官方明文]` + `[Web 适配建议]`
- **表面层次**：外框画布 `--f2-color-neutral-bg-2 (#FAFAFA)`，左侧常驻导航 `--f2-color-neutral-bg-3 (#F5F5F5)`，激活项白底 `--f2-color-neutral-bg-1` + 左侧 `3px` 品牌圆角竖条；右侧主/副卡片全为纯白 `--f2-color-neutral-bg-1` + `8px` 圆角 + `1px --f2-color-neutral-stroke-2` + `--f2-shadow-4`。
- **品牌色克制**：全页仅左上 `+ New` SplitButton 为 `--f2-color-brand-bg` 实心主色；其余命令按钮全用 `subtle`。
- **关键取舍**：`< 640px` 时坚决执行官方 **Show/hide** 技法裁剪文档卡片中的 Persona 头像、修改日期与摘要段落，避免单张卡片撑满半个手机屏幕；右侧活动面板通过 **Reposition** 顺延至主内容下方；顶级侧栏切换页面使用 `150ms Fade`。

---

## 模式二：列表-详情收件箱 / 任务台（Master-Detail Inbox）

> 适用场景：邮件客户端、审批收件箱、工单处理台、消息中心。

### 宽屏线框（`x-large: 1024px+`，`Re-architect` 双栏并排联动）
```text
+------------------------------------------------------------------------------+
| [=] Inbox   [+ New message] | Archive | Delete | Move v | ...    [Search...] |
+---------------+------------------------------+-------------------------------+
| Nav (200px)   | List Pane (340px, bg-1)      | Detail Reading Pane (flex: 1) |
| bg-3          | [Focused | Other]   [Filter] | bg-1 (主焦点纯白表面)          |
| | Inbox (12)  | +--------------------------+ |                               |
|   Sent        | |* (AV) Sarah Chen   10:24 | | Q4 Architecture review        |
|   Drafts      | |  Q4 Architecture review  | | (AV) Sarah Chen  -> Team      |
|   Flagged     | |  Here are the updated... | | Today, 10:24 AM   [Reply][...]|
|               | +--------------------------+ | ----------------------------- |
|               | |  (AV) Alex Wu      09:15 | | Body 1 (14px/20px) 正文内容... |
|               | |  Sprint 14 release notes | |                               |
|               | |  All checks passed on... | | [Attachment.pdf 1.2 MB]       |
|               | +--------------------------+ |                               |
+---------------+------------------------------+-------------------------------+
```

### 窄屏线框（`< 640px`，`Re-architect` 单层聚焦钻取）
```text
[视图 A：仅列表层]                         [视图 B：点击后钻取详情层]
+------------------------------------+    +------------------------------------+
| [=] Inbox              [Q]  [+New] |    | [<-] Inbox        [Archive]  [...] |
+------------------------------------+    +------------------------------------+
| Focused  |  Other         [Filter] |    | Q4 Architecture review             |
+------------------------------------+    | (AV) Sarah Chen · 10:24            |
| * Q4 Architecture review     10:24 | -> | ---------------------------------- |
|   Sarah Chen                       |    | Body 1 正文完整独占 100% 视口宽...  |
| ---------------------------------- |    |                                    |
|   Sprint 14 release notes    09:15 |    | [Attachment.pdf]                   |
|   Alex Wu                          |    |                                    |
+------------------------------------+    | [ Reply ]  [ Forward ]             |
                                          +------------------------------------+
```

### 视觉、材质与响应落地配方 `[官方明文]` + `[Web 适配建议]`
- **核心技法（Re-architect）** `[官方明文]`：宽屏将列表与阅读区并排联动，减少跳转成本；窄屏果断拆分双层路由，让当前焦点独占视口宽度，而非勉强并排挤成两根窄条。
- **选中与未读编码**：未读项在最左侧绘制 `3px` 品牌色圆角竖条 + 标题 `Body 1 Stronger (700)`；当前选中行背景切换为 `--f2-color-neutral-bg-1-selected`（或极浅 `--f2-color-brand-bg-2`），列表中固定 `40px` 槽位居中放 Avatar、文字严格左对齐。
- **键盘无障碍**：上下方向键切换列表项时，`2px` Focus 环只落在当前项外框且不混淆选中态；`< 640px` 退回列表时恢复先前聚焦行。

---

## 模式三：企业数据表格与批量管理页（Enterprise DataGrid & Drawer）

> 适用场景：订单列表、用户与权限管理、设备资产台账、财务对账表。

### 宽屏线框（`x-large / xx-large`，Command Bar + DataGrid + 右侧滑出 Drawer）
```text
+------------------------------------------------------------------------------+
| Page Title: Team licenses (Title 2, 28px/36px)                               |
| Command Bar: [+ Assign] | Export | Sync | (选中2行时显: Bulk edit | Remove)   |
+------------------------------------------------------------------------------+
| Filter Bar: [Search users...    ] [Status: All v] [Role: All v]  [x Reset]   |
+----------------------------------------------------+-------------------------+
| DataGrid (bg-1, 8px card, 1px stroke-2)            | Inline/Overlay Drawer   |
| [ ] | Name          | Role    | Status   | Cost    | (400px, $shadow28)      |
| --- | ------------- | ------- | -------- | ------- | Edit license        [x] |
| [x] | (AV) Lin Mei  | Admin   | [Active] |  $24.00 | ----------------------- |
| [x] | (AV) Chen Bo  | Editor  | [Active] |  $18.00 | Plan (Field + Dropdown) |
| [ ] | (AV) Zhao Yu  | Viewer  | [Paused] |   $0.00 | [ Enterprise E3     v ] |
|     |               |         |          |         | Quota limit             |
|     |               |         |          |         | [ 500 GB              ] |
| Pagination: 1–20 of 148              [< 1 2 3 >]  |             [Cancel][Save]|
+----------------------------------------------------+-------------------------+
```

### 窄屏线框（`< 640px`，次要列 `Show/hide` + 全宽 Drawer）
```text
+------------------------------------+
| Team licenses                      |
| [+ Assign]  [Filter (2)]     [...] |  <- 筛选条件收进 Popover/Drawer，工具溢入 ...
+------------------------------------+
| [x] Lin Mei         [Active]   >   |  <- 隐藏 Avatar、Role、Cost 列，点击行开全宽
| [x] Chen Bo         [Active]   >   |     编辑抽屉查看与修改全部字段
| [ ] Zhao Yu         [Paused]   >   |
+------------------------------------+
```

### 视觉、材质与响应落地配方 `[官方明文]` + `[示例归纳]`
- **上下文命令栏**：未勾选行时显示创建/导入/导出；勾选任意行后，Command Bar 平滑显现批量编辑、批量删除与已选计数 `Badge`，避免额外堆叠笨重工具条。
- **表格高可读设计**：行高 `44px`、仅 `1px --f2-color-neutral-stroke-2` 水平线、数值列（`Cost`）右对齐 + `tabular-nums`、状态列用 `tint` 样式 `Badge`（绿成功 / 橙警告 / 红停用）+ 图标，绝不靠纯色块区分状态。
- **侧滑编辑抽屉**：宽屏使用 `360px`–`440px` 右侧滑出 `Drawer`（`--f2-shadow-28`，贴屏右侧 `0px` 圆角），保持左侧表格上下文可见；入场 `300ms --f2-curve-decelerate-max`，退场 `200ms --f2-curve-accelerate-max`。

---

## 模式四：文档与知识阅读页（Knowledge & Document Reader）

> 适用场景：团队 Wiki、产品规范、帮助中心、长文协作文档。

### 宽屏线框（`x-large+`，`Manuscript Grid` + 目录侧轨）
```text
+------------------------------------------------------------------------------+
| Docs / Engineering / Release guide           [Share] [Edit (Primary)]  [...] |
+------------------+---------------------------------------+-------------------+
| Tree Nav (240px) | Manuscript Grid (max-width: 720px)    | On this page      |
| bg-3             | bg-1, 居中舒展页边距 (Resize 留白)     | (200px sticky)    |
|  v Getting start |                                       | | Overview        |
|    Architecture  | Release guide (Title 1, 32px/40px)    |   Prerequisites   |
|  | Release guide | Updated 2h ago · (AV) Lin Mei         |   Deployment      |
|    Runbooks      |                                       |   Rollback        |
|                  | Body 1 (14px/22px 中文优化行高)        |                   |
|                  | 保持 65–75ch 最佳阅读行长，长段文字    |                   |
|                  | 严格左对齐，绝不铺满 1920px 全屏...    |                   |
|                  |                                       |                   |
|                  | [i] Info MessageBar (bg-3 + stroke-1) |                   |
+------------------+---------------------------------------+-------------------+
```

### 窄屏线框（`< 640px`，目录收拢为顶部轻量折叠条）
```text
+------------------------------------+
| [=] Release guide    [Edit]  [...] |
+------------------------------------+
| [v] On this page: Overview         |  <- 点击展开 Acrylic 浮层或内联目录
+------------------------------------+
| Release guide                      |
| Updated 2h ago                     |  <- Show/hide 省略 Avatar 保持首屏进入正文
|                                    |
| 正文全宽呈现，左右固定 16px 页边距  |
+------------------------------------+
```

### 视觉、材质与响应落地配方 `[官方明文]` + `[Web 适配建议]`
- **Manuscript Grid 核心纪律** `[官方明文]`：正文主列严格限制在 `680px`–`760px`（英文约 `65–75ch` / 中文约 `35–42` 字每行），超宽屏（`1920px+`）时左右增加对称留白而非无限拉长文本行。
- **右侧目录侧轨**：激活锚点使用左侧 `2px`/`3px` `--f2-color-brand-stroke-1` 竖条 + `--f2-color-neutral-fg-1 Semibold`，非激活项用 `--f2-color-neutral-fg-3`，不加卡片边框以免与正文抢焦点。
- **页内提示块**：引用 `MessageBar` 规范表达提示/警告/危险，统一 `4px` 圆角 + `1px` 语义边框。

---

## 模式五：设置与多分区表单页（Settings & Multi-Section Form）

> 适用场景：账户偏好、组织安全策略、工作区配置、通知规则中心。

### 宽屏线框（`large / x-large+`，垂直 TabList + 卡片分组 + 非阻断保存）
```text
+------------------------------------------------------------------------------+
| Settings (Title 2, 28px/36px)                      [Search settings...     ] |
+---------------------+--------------------------------------------------------+
| Vertical TabList    | Form Container (max-width: 760px, left-aligned)        |
| (220px, bg-2)       |                                                        |
| | General           | +----------------------------------------------------+ |
|   Appearance        | | Profile details (Subtitle 2, 16px/22px)            | |
|   Notifications     | | Display name *                                     | |
|   Security & SSO    | | [ Lin Mei                                        ] | |
|   Billing           | | Default language                                   | |
|                     | | [ Chinese (Simplified)                         v ] | |
|                     | +----------------------------------------------------+ |
|                     | +----------------------------------------------------+ |
|                     | | Collaboration preferences                          | |
|                     | | [o==] Email digest notifications    (Pill Toggle)  | |
|                     | | [==o] Desktop sound alerts                         | |
|                     | +----------------------------------------------------+ |
|                     |                                                        |
|                     | (底部粘性操作栏仅在有未保存变更时浮现)                   |
|                     | [i] You have unsaved changes       [Discard] [Save]    |
+---------------------+--------------------------------------------------------+
                                                  [Toast: Settings saved ✓]
```

### 窄屏线框（`< 640px`，水平可滚动 TabList + 单列全宽表单）
```text
+------------------------------------+
| Settings                           |
| [General]  Appearance  Notif... -> |  <- 水平 TabList，底部 3px 品牌横条
+------------------------------------+
| +--------------------------------+ |
| | Profile details                | |
| | Display name *                 | |
| | [ Lin Mei                    ] | |
| | Default language               | |
| | [ Chinese (Simplified)     v ] | |
| +--------------------------------+ |
| [Discard]               [ Save ]   |  <- 触控按钮高度 >= 44px
+------------------------------------+
```

### 视觉、材质与响应落地配方 `[官方明文]` + `[Web 适配建议]`
- **卡片分组替代超长单一表单**：在 `--f2-color-neutral-bg-2 (#FAFAFA)` 页面底色上，将相关设置聚合成若干 `--f2-color-neutral-bg-1 (#FFFFFF)` 白底卡片（`8px` 圆角 + `1px --f2-color-neutral-stroke-2` + `--f2-shadow-4`），卡片间垂直间距 `16px`–`24px`，清晰切分心智模型。
- **表单控件规范**：输入框采用 Fluent 2 标志性底部 `1px --f2-color-neutral-stroke-accessible` + 聚焦 `2px` 品牌展开条；开关（Switch）采用 `Pill` 形态轨道；校验错误紧贴对应 `Field` 下方即时提示，而非仅在顶部弹窗报错。
- **非阻断反馈**：保存成功后右下角弹出 `Toast`（`--f2-shadow-16`，带 `role="status"` 与绿色勾选图标），`3–4s` 自动淡出，不弹出阻塞式模态 `Dialog` 打断连续配置工作流。

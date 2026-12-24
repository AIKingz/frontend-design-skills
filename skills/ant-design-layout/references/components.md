# Ant Design 高频组件解剖与 CSS 视觉配方

> **依据标注**：`[官方明文]` 源自 Ant Design 官方组件规范与 Design Patterns（`ant.design/docs/spec/buttons`、`navigation`、`data-entry`、`data-display`、`feedback` 及 `ant.design/components/*`）；`[示例归纳]` 源自 AntD v5/v6 默认组件令牌与典型中后台组合；`[Web 适配建议]` 面向纯 CSS / 非 `antd` 工程复刻时的实现配方。
> **变量约束**：下文全部样式变量均引用 `../resources/tokens.css` 中的 `--ant-*` 命名空间。

---

## 一、Buttons（按钮体系）

### 1.1 类型层级与“单区最多一个主按钮”纪律 `[官方明文]`
| 类型 | 视觉特征 | 语义与使用场景 |
|---|---|---|
| **Primary（主按钮）** | 实心 `#1677FF` 底 + 白字，无边框 | 页面/区块内最核心的“完成/提交/新建/查询”动作；**同一个操作区域或视野内最多只允许出现 1 个 Primary 按钮** `[官方明文]` |
| **Default（默认按钮）** | 纯白底 `#FFFFFF` + `1px #D9D9D9` 边框 + `rgba(0,0,0,0.88)` 字 | 次要操作（重置、导出、取消），或一组无明显主次之分的并列按钮 |
| **Dashed（虚线按钮）** | 白底 + `1px dashed #D9D9D9` 边框 | 常用于“新增项 / 添加行 / 上传区引导”动作 |
| **Text（文本按钮）** | 无底色无边框，悬停出现 `rgba(0,0,0,0.06)` 浅灰底 | 极低优先级辅助动作，避免界面边框泛滥 |
| **Link（链接按钮）** | 无底色无边框，文字取 `#1677FF` | 表格行内操作（查看 / 编辑）、页面跳转 |
| **Danger（危险态）** | 可与 Primary / Default / Text / Link 组合，主色切换为 `#FF4D4F` | 删除、作废、冻结等不可逆高危操作（高危删除建议加 Popconfirm 或 Modal.confirm） |

### 1.2 三档尺寸与圆角 `[官方明文]`
| 尺寸 | 高度（Token） | 字号 | 圆角 | 水平内距 `[示例归纳]` | 典型场景 |
|---|---|---|---|---|---|
| **Small (`sm`)** | `24px` (`--ant-control-height-sm`) | `14px` | `4px` (`--ant-border-radius-sm`) | `0 7px` | 表格工具条、卡片内紧凑操作 |
| **Middle (`default`)** | **`32px`** (`--ant-control-height`) | **`14px`** | **`6px`** (`--ant-border-radius`) | **`0 15px`** | **中后台 90% 表单、弹窗、页头默认尺寸** |
| **Large (`lg`)** | `40px` (`--ant-control-height-lg`) | `16px` | `8px` (`--ant-border-radius-lg`) | `0 15px` | 登录提交、结果页主引导、着陆区 CTA |

### 1.3 排列顺序与水波纹反馈 `[官方明文]`
- **排列逻辑**：遵循 F 型 / Z 型阅读流，按权重排序。表单与页面主区通常**主按钮在左、次按钮在右**（如 `[提交] [取消]`）；弹窗右下角常用次要按钮在左、主按钮靠右锚定终结视点（如 `[取消] [确定]`），全站须保持一致。
- **水波纹点击（Wave）**：按下微沉、松开瞬间向外扩散一圈低透明度 `#1677FF` 轮廓波纹（约 `0.3s` 淡出），模拟落叶轻触水面回弹的自然物理隐喻 `[官方明文]`。

```css
/* [Web 适配建议] Ant Design Button 视觉配方 */
.ant-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--ant-space-xs);
  height: var(--ant-control-height);
  padding: 0 15px;
  font-family: var(--ant-font-family);
  font-size: var(--ant-font-size);
  font-weight: var(--ant-font-weight-regular);
  line-height: 1;
  border-radius: var(--ant-border-radius);
  border: var(--ant-line-width) solid var(--ant-color-border);
  background: var(--ant-color-bg-container);
  color: var(--ant-color-text);
  cursor: pointer;
  transition: all var(--ant-motion-duration-fast) var(--ant-motion-ease-out);
}
.ant-btn:hover {
  color: var(--ant-color-primary-hover);
  border-color: var(--ant-color-primary-hover);
}
.ant-btn-primary {
  background: var(--ant-color-primary);
  border-color: var(--ant-color-primary);
  color: var(--ant-color-text-light-solid);
  box-shadow: 0 2px 0 rgba(5, 145, 255, 0.1);
}
.ant-btn-primary:hover {
  background: var(--ant-color-primary-hover);
  border-color: var(--ant-color-primary-hover);
  color: var(--ant-color-text-light-solid);
}
.ant-btn-primary:active {
  background: var(--ant-color-primary-active);
  border-color: var(--ant-color-primary-active);
}
.ant-btn-dashed { border-style: dashed; }
.ant-btn-text { border-color: transparent; background: transparent; }
.ant-btn-text:hover { background: var(--ant-color-bg-text-hover); color: var(--ant-color-text); border-color: transparent; }
.ant-btn-link { border-color: transparent; background: transparent; color: var(--ant-color-link); padding: 0 4px; }
.ant-btn-link:hover { color: var(--ant-color-link-hover); border-color: transparent; }
.ant-btn-danger.ant-btn-primary { background: var(--ant-color-error); border-color: var(--ant-color-error); }
.ant-btn-sm { height: var(--ant-control-height-sm); padding: 0 7px; border-radius: var(--ant-border-radius-sm); }
.ant-btn-lg { height: var(--ant-control-height-lg); font-size: var(--ant-font-size-lg); border-radius: var(--ant-border-radius-lg); }
```

---

## 二、Form & Data Entry（表单与数据录入）

### 2.1 两种核心表单布局 `[官方明文]` + `[示例归纳]`
1. **水平表单（Horizontal，桌面查询与标准录入首选）**：
   - 标签**冒号右对齐**，紧邻控件左侧（间距 `8px`），如 `订单编号：` / `客户姓名：`；
   - 表单项底部默认保留 `24px`（`margin-bottom: 24px`）空间以容纳错误校验文案而不引起页面剧烈抖动（查询筛选区可压缩至 `16px`）。
2. **顶置表单（Vertical，窄屏 / Drawer / 多列密集弹窗首选）**：
   - 标签置于控件上方、**左对齐**，无冒号，标签与控件间距 `8px`；
   - 当标签文字偏长、多语言长度差异大或容器宽度 `< 576px` 时，强制切换为顶置表单。

### 2.2 Input / Select / DatePicker 统一控件规范 `[官方明文]` + `[示例归纳]`
- **高度**：默认 **`32px`**（SM `24px` / LG `40px`），内距 `4px 11px`，圆角 `6px`。
- **交互态边框**：
  - 默认：`1px solid #D9D9D9`（`--ant-color-border`）；
  - Hover：`#4096FF`（`--ant-color-primary-hover`）；
  - Focus：`#1677FF` 边框 + 极轻外光晕 `0 0 0 2px rgba(5, 145, 255, 0.1)`（`--ant-control-outline`）；
  - Error 校验失败：`#FF4D4F` 边框 + `0 0 0 2px rgba(255, 38, 5, 0.06)` + 控件正下方 `14px` `#FF4D4F` 明确纠错提示（指出“错在哪 + 怎么改”）；
  - Warning 校验：`#FAAD14` 边框 + 下方警告提示，不阻断提交；
  - Disabled：底色 `rgba(0,0,0,0.04)` + 文字 `rgba(0,0,0,0.25)` + `cursor: not-allowed`。
- **必填标记**：红色星号 `*`（`#FF4D4F`）置于标签最左侧；若整张表单全部必填，则改为标注少量“（选填）”减少红点噪音 `[示例归纳]`。

```css
/* [Web 适配建议] Input / Select / DatePicker 统一控件基座 */
.ant-input {
  box-sizing: border-box;
  width: 100%;
  height: var(--ant-control-height);
  padding: 4px 11px;
  font-family: var(--ant-font-family);
  font-size: var(--ant-font-size);
  line-height: var(--ant-line-height);
  color: var(--ant-color-text);
  background: var(--ant-color-bg-container);
  border: var(--ant-line-width) solid var(--ant-color-border);
  border-radius: var(--ant-border-radius);
  outline: none;
  transition: border-color var(--ant-motion-duration-fast) var(--ant-motion-ease-out),
              box-shadow var(--ant-motion-duration-fast) var(--ant-motion-ease-out);
}
.ant-input::placeholder { color: var(--ant-color-text-placeholder); }
.ant-input:hover { border-color: var(--ant-color-primary-hover); }
.ant-input:focus {
  border-color: var(--ant-color-primary);
  box-shadow: 0 0 0 2px var(--ant-control-outline);
}
.ant-input-status-error { border-color: var(--ant-color-error); }
.ant-input-status-error:focus { box-shadow: 0 0 0 2px var(--ant-control-outline-error); }
.ant-form-item-explain-error {
  margin-top: var(--ant-space-xxs);
  font-size: var(--ant-font-size);
  line-height: var(--ant-line-height);
  color: var(--ant-color-error);
}
```

---

## 三、Table & Pagination（数据表格与分页）

### 3.1 Table 视觉与对齐解剖 `[官方明文]` + `[示例归纳]`
- **表头（`.ant-table-thead`）**：浅灰底 **`#FAFAFA`**（`--ant-table-header-bg`，暗色 `#1D1D1D`），文字 `14px Medium (500)` `rgba(0,0,0,0.88)`，底部 `1px solid #F0F0F0`，顶部左右圆角 `8px 8px 0 0`，相邻表头单元格间配短竖向微分割线（高 `1.6em`、`rgba(0,0,0,0.06)`）。
- **行高与内距**：
  - `large`（默认）：单元格 `16px 16px`（舒适扫描）；
  - `middle`：`12px 8px`（中密度业务台账）；
  - `small`：`8px 8px`（紧凑弹窗/嵌套子表）。
- **行交互与选中态**：行底默认纯白 `#FFFFFF`，悬停切换 `#FAFAFA`（`--ant-table-row-hover-bg`），勾选行高亮 `#E6F4FF`（`--ant-table-row-selected-bg`）；长宽表允许开启极淡斑马纹提升横向扫读，但切忌高对比深灰条纹。
- **列对齐铁律** `[官方明文]`：
  - 文本/状态/操作列：**左对齐**；
  - 金额/数量/比率列：**右对齐 + 等小数位 + `tabular-nums`**（表头同步右对齐）。
- **固定列阴影**：左右固定列（如固定首列订单号、末列操作栏）仅在存在横向滚动溢出时，在固定列内侧边缘渲染 `10px` 柔和内投影（`--ant-table-fixed-shadow-left/right`），清晰提示“下方有更多可滚列”。

### 3.2 Pagination 分页规范 `[官方明文]`
| 变体 | 适用场景与规则 |
|---|---|
| **Basic（标准分页）** | 置于表格右下角（距表底 `16px`），含总条数（`共 N 条`）、页码、每页条数切换；**总页数超过 5 页时必须配置快速跳转（Quick Jumper）** `[官方明文]`；数据量大时开放 `pageSize` 自定义（如 `10 / 20 / 50 / 100`） |
| **Mini（迷你分页）** | 控件高度降为 `24px`，常用于 **Card 内部** 或 **Modal/Popover 浮层** |
| **Simple（简洁分页）** | 仅展示 `当前页 / 总页数` 与上下翻页箭头，适用于 Card 或轻量数据表且**总页数不超过 10 页** `[官方明文]` |

```css
/* [Web 适配建议] Ant Design Table 视觉配方 */
.ant-table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  font-size: var(--ant-font-size);
  line-height: var(--ant-line-height);
  color: var(--ant-color-text);
  background: var(--ant-color-bg-container);
}
.ant-table thead th {
  background: var(--ant-table-header-bg);
  color: var(--ant-color-text-heading);
  font-weight: var(--ant-font-weight-medium);
  text-align: left;
  padding: var(--ant-space-md);
  border-bottom: var(--ant-line-width) solid var(--ant-color-border-secondary);
}
.ant-table thead th:first-child { border-top-left-radius: var(--ant-border-radius-lg); }
.ant-table thead th:last-child  { border-top-right-radius: var(--ant-border-radius-lg); }
.ant-table tbody td {
  padding: var(--ant-space-md);
  border-bottom: var(--ant-line-width) solid var(--ant-color-border-secondary);
  transition: background var(--ant-motion-duration-fast) var(--ant-motion-ease-out);
}
.ant-table tbody tr:hover td { background: var(--ant-table-row-hover-bg); }
.ant-table .is-numeric {
  text-align: right;
  font-variant-numeric: tabular-nums;
}
```

---

## 四、Card & Descriptions（卡片与描述列表）

### 4.1 Card（业务卡片）`[官方明文]` + `[示例归纳]`
- **容器气质**：纯白底 `#FFFFFF`（置入 `#F5F5F5` 画布中自然呈现边界）、**`8px` 圆角**（`--ant-border-radius-lg`），默认配 `1px solid #F0F0F0` 极细边框（在灰底画布上也可无框纯白，**不给静态卡片加浓重投影**；仅 `hoverable` 卡片悬停时浮起至 Layer 1 `--ant-box-shadow-tertiary`）。
- **内距与分区**：
  - 标题区（`.ant-card-head`）：最小高度 `56px`，左右内距 `24px`，标题 `16px Medium (500)`，右侧可放 `extra` 链接/开关，底边 `1px solid #F0F0F0`；
  - 内容区（`.ant-card-body`）：标准内距 **`24px`**（`small` 尺寸缩至 `12px`）。

### 4.2 Descriptions（描述列表）`[官方明文]` + `[示例归纳]`
- 专用于**详情页**展示成组只读“字段名—字段值”元数据，取代用禁用输入框拼凑的丑陋只读表单。
- **无框模式（默认）**：按 2–3 列栅格对齐排列，标签 `rgba(0,0,0,0.45)`/`0.65` + 冒号，值 `rgba(0,0,0,0.88)`，行距 `16px`，清爽轻量；
- **带框模式（`bordered`）**：表格状 `1px solid #F0F0F0` 边框，标签单元格铺 `#FAFAFA` 浅灰底，适合高密度审批单、发票明细与参数核对表。

```css
/* [Web 适配建议] Card 视觉配方 */
.ant-card {
  background: var(--ant-color-bg-container);
  border: var(--ant-line-width) solid var(--ant-color-border-secondary);
  border-radius: var(--ant-border-radius-lg);
}
.ant-card-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 56px;
  padding: 0 var(--ant-space-lg);
  border-bottom: var(--ant-line-width) solid var(--ant-color-border-secondary);
}
.ant-card-head-title {
  font-size: var(--ant-font-size-lg);
  font-weight: var(--ant-font-weight-medium);
  color: var(--ant-color-text-heading);
}
.ant-card-body { padding: var(--ant-space-lg); }
```

---

## 五、Navigation（导航体系）

### 5.1 Top Nav & Side Nav 规范 `[官方明文]`
- **Top Navigation（顶部水平导航）**：
  - 适用落地页、轻量工具与 C 端/简洁 Web 应用；
  - **一级菜单数量严格控制在 `2–7` 项，单项标题 `< 15` 字符**；
  - 高度公式 `48 + 8n`：应用系统一级 **`64px`** / 二级 **`48px`**；落地页一级 **`80px`** / 二级 **`56px`**；左侧靠 Logo 左对齐一级菜单，右侧右对齐搜索/通知/个人头像。
- **Side Navigation（侧边垂直导航）**：
  - 适用多层级、高频操作、仪表盘与复杂中后台；支持滚动条扩展无限菜单项；
  - 宽度公式 `200 + 8n`（组件默认 `200px`，1440px 画板常取红数列 `208px`，收起 `80px` 或 `0px`）；
  - **深浅两套主题与高亮规则** `[官方明文]`：
    - **深色侧栏（`#001529`，触发器 `#002140`）**：选中项用**色块强调（Emphasis by colorblock）**——`#1677FF` 实心圆角条 + 纯白字；父级未展开或收起时将高亮状态上移继承至父级；
    - **浅色侧栏（`#FFFFFF`，右边框 `1px #F0F0F0`）**：选中项用浅蓝底 `#E6F4FF` + `#1677FF` 文字 + 右侧 **`3px` 高亮竖条（Highlight match stick）**（推荐用于导航末级项）；
  - 字号标准为 `14px`（一级、二级导航）与 `12px`（分组副标题）；支持手风琴单开（Accordion）或自由展开模式。

### 5.2 Breadcrumb（面包屑）`[官方明文]`
- 明确告知用户当前所处层级及父子路径；
- **层级上限**：展示深度**最佳 `< 3` 级，严禁超过 `5` 级**（过深时中间路径省略折叠）；
- **克制原则**：当页面已有侧边栏/顶栏充分标明当前位置时，**能省则省**，不要为堆砌元素硬加面包屑。

### 5.3 Tabs（标签页四变体）`[官方明文]`
- 避免整页跳转，在同一视图内按业务逻辑或状态切换内容；单项标签文字 **`< 15` 字符**，激活态配 `2px` `#1677FF` 底部/侧边指示条与 `#1677FF` 文字：
  1. **Basic（线条基础型）**：控制整页主内容，用于核心业务板块切换（如“全部订单 / 待付款 / 待发货”）；
  2. **Card（卡片型）**：控制页面局部区块，带边框容器自然将其与外部内容隔离开；
  3. **Pill（胶囊/分段型）**：用于小区域内或配合 Basic/Card Tabs 做二级快捷切换；
  4. **Vertical（纵向型）**：用于分类项极多或可动态扩展的配置/设置页。

### 5.4 Steps（步骤条）`[官方明文]`
- 将复杂流程拆解为可预期的步骤，明确总耗时感知与当前进度（已完成蓝勾 / 进行中实心蓝圆 / 未开始灰圈）：
  - **Horizontal（横向步骤条）**：严格适用于 **`2 < 步骤数 < 5`（即 3–4 步，最多不超过 5 步）**，每步标题 **`< 12` 字符**；
  - **Vertical（纵向步骤条）**：常固定悬浮于页面左侧，支持多行详细说明，适用于步骤较多或数量动态变化的流程（如时间线审批流）。

---

## 六、Feedback & Status（反馈、状态与占位）

### 6.1 反馈组件分级选择矩阵 `[官方明文]` + `[示例归纳]`
遵循**及时性、成比例与少打扰**原则——肉眼已明显可见的操作结果不必再弹多余提示。

| 组件 | 侵入程度 | 典型位置与时长 | 适用场景 |
|---|---|---|---|
| **Message** | 极轻（不打断操作） | 顶部居中浮出，默认 `3s` 自动消失 | 保存成功、复制成功、轻度接口错误提示 |
| **Notification** | 中轻（支持富文本与按钮） | 右上角滑出，含标题 + 描述 + 操作按钮 | 后台导出完成、系统推送通知、复杂任务报错 |
| **Alert** | 静态内嵌（不阻塞） | 固定在页面/表单顶部，浅底 + `1px` 语义描边 | 业务规则声明、配额即将耗尽、表单顶部汇总报错 |
| **Popconfirm** | 局部微阻塞 | 紧贴触发按钮弹出气泡（含确认/取消） | 表格行内“删除 / 停用”等低成本二次确认 |
| **Modal** | 强阻塞（带 `0.45` 黑遮罩） | 屏幕居中，宽 `416px`（确认）/ `520px`（默认） | 不可逆高危确认、短聚焦表单、关键业务中断 |
| **Drawer** | 边侧工作区（保留底层上下文） | 右侧滑出，宽 `378px`（默认）/ `736px`（宽抽屉） | 列表页查看详情、不离开列表的复杂新建/编辑表单 |

### 6.2 Tag / Badge 与 Empty / Result / Skeleton `[官方明文]` + `[示例归纳]`
- **Tag & Badge**：
  - `Tag`：高 `22px`，`12px` 字，`4px` 圆角；语义状态采用浅底 + 细描边 + 同色深字（如成功 `#F6FFED` 底 + `#B7EB8F` 框 + `#389E0D` 字）；
  - `Badge`：状态点直径 `6px`（`status="success/processing/error/warning/default"`）配 `8px` 间距与常规正文文字，是表格状态列最清爽、低视觉噪音的方案；数字徽标用 `#FF4D4F` 药丸底 + 白字。
- **Empty（空状态）**：无数据或筛选结果为空时居中呈现极简灰调线条插画 + 一句客观说明（如“暂无符合条件的订单”）+ 可选引导按钮（如“清空筛选”或“新建订单”）。
- **Result（结果页）**：居中大图标（`72px`）+ `24px Medium` 主标题 + `14px rgba(0,0,0,0.45)` 副说明 + 主次操作按钮组（适用 `success` / `error` / `info` / `warning` / `403` / `404` / `500`）。
- **Skeleton（骨架屏）**：首屏加载耗时 `> 300ms` 的详情页、卡片与列表优先使用低对比浅灰脉冲骨架替代整屏旋转 Spin，减少布局跳动。

```css
/* [Web 适配建议] Alert / Tag / Modal 核心配方 */
.ant-alert-info {
  display: flex;
  align-items: flex-start;
  gap: var(--ant-space-xs);
  padding: var(--ant-space-xs) var(--ant-space-sm);
  background: var(--ant-color-info-bg);
  border: var(--ant-line-width) solid var(--ant-color-info-border);
  border-radius: var(--ant-border-radius-lg);
  color: var(--ant-color-text);
}
.ant-tag-success {
  display: inline-flex;
  align-items: center;
  height: 22px;
  padding: 0 7px;
  font-size: var(--ant-font-size-sm);
  border-radius: var(--ant-border-radius-sm);
  background: var(--ant-color-success-bg);
  border: var(--ant-line-width) solid var(--ant-color-success-border);
  color: var(--ant-color-success-active);
}
.ant-modal-mask {
  position: fixed;
  inset: 0;
  background: var(--ant-color-bg-mask);
  z-index: var(--ant-z-index-modal);
}
.ant-modal-content {
  background: var(--ant-color-bg-elevated);
  border-radius: var(--ant-border-radius-lg);
  box-shadow: var(--ant-box-shadow-secondary);
  padding: 20px var(--ant-space-lg);
}
```

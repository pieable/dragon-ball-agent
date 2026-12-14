# 可访问性交互

新增或重塑界面时，按实际平台和操作方式检查键盘、焦点、放大、指针替代及动态状态；对比度、控件目标尺寸、通用状态清单和成品检查沿用视觉质量专题（若本地依赖可用）及[界面设计交接](design-handoff.md)。

判断合规以适用标准的规范正文为准：[WCAG 2.2](https://www.w3.org/TR/WCAG22/) 成功准则规定符合性，[Understanding 文档](https://www.w3.org/WAI/WCAG22/Understanding/)解释意图和例外；[ARIA Authoring Practices Guide（APG）](https://www.w3.org/WAI/ARIA/apg/)给出模式实现建议而非 WCAG 条款，[COGA 补充指导](https://www.w3.org/WAI/WCAG2/supplemental/)帮助处理认知和学习需要但不定义符合性。记录采用的标准、版本、级别与应用范围，AA 和 AAA 分别核对。

## 键盘路径、焦点与对话框

用 Tab 和 Shift+Tab 沿有意义的顺序操作全部控件，检查动态插入内容是否位于合理继续位置；焦点顺序无需复刻像素布局，但不能使人误解页面关系或操作顺序。焦点进入固定栏、浮层或面板附近时按 WCAG 2.2 核查遮挡：[SC 2.4.11](https://www.w3.org/TR/WCAG22/#focus-not-obscured-minimum)（AA）要求不被完全遮挡，[SC 2.4.12](https://www.w3.org/TR/WCAG22/#focus-not-obscured-enhanced)（AAA）要求完全不遮挡。

只有背景确实不能操作且视觉上被遮蔽时才将对话框标为模态，不要把模态焦点循环强加给非模态面板。模态对话框开启后移入焦点并使 Tab 与 Shift+Tab 留在框内，支持 Escape 和可见关闭控件，关闭后焦点返回触发控件或合乎后续任务逻辑的位置；初始焦点由内容和任务决定，长内容或含标题、列表、表格等结构时先聚焦标题或开头静态元素（需要时用 `tabindex="-1"` 让其可程序化聚焦）避免正文开头被滚出视野，不可逆操作可将初始焦点放在较安全选择上（非规范交互指导见 [WAI-ARIA APG 模态对话框模式](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)）。

## 放大、回流与文字覆盖

检查文字放大到 200% 时内容和功能仍可用（WCAG 2.2 AA，[SC 1.4.4](https://www.w3.org/TR/WCAG22/#resize-text)）。回流按 视觉质量专题（若本地依赖可用） 适用条件检查，真正需要二维布局的地图、数据表、代码或图表可保留局部二维滚动，页面其他内容继续回流。

按 视觉质量专题（若本地依赖可用） 中的文字间距覆盖值实际覆盖标题、表单、按钮和长标签，核实裁切、重叠、滚动和操作结果，确保用户改变排版后仍能完成流程。

## 拖动、触控与键盘替代路径

拖动操作须提供无需拖动的单指针替代路径（例如选择对象后点击目标位置、点击滑块轨道或输入数值），用鼠标、触屏或等效指针实走替代操作并检查结果与拖动一致。键盘路径不能代替 WCAG 2.2 AA 的单指针拖动替代要求（[SC 2.5.7](https://www.w3.org/TR/WCAG22/#dragging-movements)），仅拖动本身为功能必要部分或由用户代理控制且作者未修改时适用例外。

平台目标尺寸沿视觉质量专题（若本地依赖可用）按标准级别与单位核对，网页 CSS px、Android dp、Windows epx 和 WCAG 条件不能互换；使用平台建议须注明平台、文档版本和所测控件范围，扩大图标命中区后检查相邻操作是否重叠或遮挡。

## 错误、重复输入与认证

输入错误须以文字指出字段和问题（可安全确定修法时一并给出），错误提示与字段建立程序化关联，必需的标签和说明对用户可见，不能只靠颜色或仅供读屏器读取的名称。错误摘要、焦点与字段输入共同形成可返回修正的路径；触发时机、答案保留与恢复按[表单流程](form-workflows.md)设计。

同一流程要求再次输入先前由用户输入或已提供给用户的信息时，自动带入或允许选择已有值，并保留其他已填字段。按 [SC 3.3.7](https://www.w3.org/TR/WCAG22/#redundant-entry) 核对例外，包括信息已失效、重新录入本身必需或为保障内容安全所必需。

认证流程允许粘贴、自动填充和密码管理器，验证码也提供粘贴或自动填写支持；涉及记忆、转录或解题步骤时核对辅助机制、替代路径与适用例外，注意 WCAG 2.2 AAA 的 [SC 3.3.9](https://www.w3.org/TR/WCAG22/#accessible-authentication-enhanced) 不含 AA 的 [SC 3.3.8](https://www.w3.org/TR/WCAG22/#accessible-authentication-minimum) 中对象识别与个人内容两类例外。

## 动态消息、帮助与上下文变化

保存、搜索或异步操作在原位更新且没有移动焦点时，用程序可识别的状态语义通报成功、错误、等待或进度（例如宣布简短的“18 条结果”，不把整份结果列表当作一条消息，普通状态不突然抢焦点；WCAG 2.2 AA，[SC 4.1.3](https://www.w3.org/TR/WCAG22/#status-messages)）。若页面刷新或焦点实际移动，按对应导航与焦点行为检查。

同一组页面重复提供客服、帮助中心或自助支持时，保持帮助入口相对其他内容的顺序稳定（A，[SC 3.2.6](https://www.w3.org/TR/WCAG22/#consistent-help)）。聚焦控件或修改输入值不应未经预告就跳页、开新窗口或提交，局部校验和普通视觉更新本身不一定是上下文变化（A，[SC 3.2.1](https://www.w3.org/TR/WCAG22/#on-focus)、[SC 3.2.2](https://www.w3.org/TR/WCAG22/#on-input)）。

确有准备成本的复杂长流程按 COGA 补充指导在开始前说明所需资料和步骤（[COGA 任务预期](https://www.w3.org/WAI/WCAG2/supplemental/patterns/o5p04-task-expectations/)），并减少会打断任务的自动内容（[减少打断](https://www.w3.org/WAI/WCAG2/supplemental/patterns/o5p01-minimal-interruptions/)），不为简单操作加步骤噪声。

## 检查

从正常入口分别用键盘、实际指针和浏览器缩放操作受影响流程，检查模态打开、内部移动与关闭后的焦点、错误修复、动态消息可感知性，以及放大和文字间距覆盖后的控件可用性。规范符合性与 APG/COGA 实践建议分开记录；只完成静态阅读时说明尚未操作验证的行为。

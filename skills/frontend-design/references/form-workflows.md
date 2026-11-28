# 表单流程

设计前先明确用户要完成的整体事务、答案使用方及数据从输入到核验、更新和保护的过程，沿[界面设计交接](design-handoff.md)记录本次流程和状态；需要逐项确定复杂表单题序、校验、返回与保存时使用本参考。采用政府设计系统指导时保留其机构、任务和版本条件，并在当前流程中验证效果。

## 先确认字段用途和进入条件

每个字段都须说明为何需要该答案、谁使用、怎样核验、答错或不答如何处理及如何更新保护；用途无法说明的字段先查清业务约束，服务已有可靠数据时先研究能否取回或让用户确认。敏感信息须解释用途和保护方式，并检查是否可接受真实的“不知道”或“不确定”（[GOV.UK 表单结构](https://www.gov.uk/service-manual/design/form-structure)；[NHS：确认每个问题确有必要](https://service-manual.nhs.uk/content/how-to-write-good-questions-for-forms/make-sure-you-need-each-question)）。

按用户任务设计事务边界，不要求用户理解组织或技术部门。复杂资格、费用、金额或版本可用少量路由问题尽早确定分支；普适简短的规则放在开始说明，能在开始页讲清的固定规则无需另造筛选流程。不符合资格是业务结果，须解释原因并给下一步，不能伪装成输入错误（[GOV.UK 服务适用性检查](https://design-system.service.gov.uk/patterns/check-a-service-is-suitable/)、[事务范围](https://www.gov.uk/service-manual/design/scoping-your-service)）。

## 按任务节奏安排页面和导航

陌生一次性事务从每页一件事（一项信息、决定或问题；例如日期拆为日、月、年仍可能算一个问题）起步，经真实用户研究再决定是否合并；高频内部工作、需要快速重复操作或快速切换的场景，经研究确认后可将相关字段合并在一页（[GOV.UK 表单结构](https://www.gov.uk/service-manual/design/form-structure)；[NHS 问题页](https://service-manual.nhs.uk/design-system/patterns/question-pages)）。

问题标题须预告任务，解释较长时与字段问题分开；急需判断的资格和路由题可优先，其后通常先放必需、常见、易答题，再放少见、敏感或需查资料的题（[问题排序](https://service-manual.nhs.uk/content/how-to-write-good-questions-for-forms/get-the-questions-into-order)）。

短且顺序固定的旅程不用任务列表或服务导航；跨多任务/会话或用户可选完成顺序的长流程再用任务列表呈现每项任务和真实状态（有依赖的任务须标明何时可开始，任务列表在起点和返回时均须可找到），反复使用且无固定顺序的服务才考虑服务级导航。仅系统能判断实际完整性时才自动标为完成；含可选信息、长文本或外部核对的任务可让用户说明是否完成或稍后继续（[GOV.UK 多任务服务](https://design-system.service.gov.uk/patterns/complete-multiple-tasks/)与[服务导航](https://design-system.service.gov.uk/patterns/navigate-a-service/)）。

复杂、较长或可能中断的事务在开始页说明服务作用、预备资料、费用、预期步骤、保存能力与替代渠道，并在各步附近提供完成该步所需的细节（[GOV.UK 开始服务](https://design-system.service.gov.uk/patterns/start-using-a-service/)）。

进度指示器先用真实流程测试，仅在用户难判当前位置且总数能随分支正确更新时显示，不当作装饰（[NHS 问题页进度说明](https://service-manual.nhs.uk/design-system/patterns/question-pages)）。

## 返回、保存与复核

服务内返回入口和浏览器返回都应回到预期页面并保留当时答案，校验失败后保留已输入值；从答案复核页修改某节时只回到相关问题、预填旧答案并允许直接回到复核页，勿迫使重复后续步骤，复杂路径可在返回链接写清目的地（[GOV.UK 返回链接](https://design-system.service.gov.uk/components/back-link/)、[答案复核](https://design-system.service.gov.uk/patterns/check-answers/)与[校验错误恢复](https://design-system.service.gov.uk/patterns/validation/)）。

跨会话保存适用于长、复杂、敏感或常被中断的流程，不是短表单默认功能；启用时在开始前说明如何暂停、回来及登出或未保存会丢失什么，入口须与真实账号和存储机制一致。[USWDS 复杂表单进度](https://designsystem.digital.gov/patterns/complete-a-complex-form/progress-easily/)；[GOV.UK One Login 保存进度](https://www.sign-in.service.gov.uk/documentation/design-recommendations/save-progress) 是具体账号系统的实例，其细节不等于平台通用要求。

提交前提供完整答案复核与局部修改。可用一页或逐节复核，按事务规模、协作方式与用户研究选择。仅问“是否已完成”不能代替提交授权；最终确认应说明用户将确认什么和接下来发生什么，将检查页、真实完整性状态和提交声明对应到不同决定以免重复提问（[GOV.UK 答案复核](https://design-system.service.gov.uk/patterns/check-answers/)与[多任务状态](https://design-system.service.gov.uk/patterns/complete-multiple-tasks/)）。

## 校验与修复路径

区分答案错误、不完整、资格不符与服务故障：只拒绝服务无法使用、必要但缺失或有歧义的输入，可无歧义接受的格式变体应接受；可修错误说明字段、问题和具体修法并留答案在原处，资格或权限不符与系统故障给解释和可行下一步，不显示成字段错误（[GOV.UK 校验错误恢复](https://design-system.service.gov.uk/patterns/validation/)；[NHS 错误消息](https://service-manual.nhs.uk/design-system/components/error-message)）。

问答式、陌生事务默认在用户继续或提交时做服务端校验，勿仅因失焦立即报错或在答案未输完整时打断；客户端实时校验只在用户研究发现净收益时加入，并确保不同浏览器与辅助技术都能理解。GOV.UK 还建议在其表单模式中关闭原生 HTML5 验证提示以维持一致错误修复路径（[GOV.UK 校验](https://design-system.service.gov.uk/patterns/validation/)）。

频繁批量编辑属另一任务节奏：[SAP Fiori Mass Edit v1.108](https://www.sap.com/design-system/fiori-design-web/v1-108/foundations/best-practices/global-patterns/object-handling/mass-editing) 要求 Input 字段在失去焦点或按 Enter 时验证；引用此做法须保留其 SAP 批量编辑场景，因目前没有问答事务与熟练批量编辑间的直接比较研究，各按自身输入节奏和错误恢复路径确定校验时机。

## 必填标记按机构语境决定

各官方指南对必填标记与 HTML 属性建议不同：NHS 建议标出可选字段（[NHS 字段问题](https://service-manual.nhs.uk/content/how-to-write-good-questions-for-forms/make-sure-you-need-each-question)）；USWDS 用星号或文字说明必填项，也建议标明可选项并列出单字段表单例外（[USWDS Form](https://designsystem.digital.gov/components/form/)）；GOV.UK 校验模式建议不要使用 HTML `required` 属性，以免原生浏览器提示取代其错误路径（[GOV.UK Validation](https://design-system.service.gov.uk/patterns/validation/)）。视觉标记、读屏可获得的信息和浏览器原生验证是不同决策，确定模式后全流程保持一致，并用真实输入和辅助技术检查辨别与修错路径。

## 验证流程

校验失败后即使只有一项错误也显示错误摘要、将焦点移到摘要并链接到字段，摘要与字段使用相同措辞且保留输入值（[GOV.UK 错误摘要](https://design-system.service.gov.uk/components/error-summary/)和[NHS 错误摘要](https://service-manual.nhs.uk/design-system/components/error-summary)）；状态消息和认证支持按[可访问性交互](accessibility-interaction.md)检查。

纸面题目测试通过后再测交互原型（因焦点、消息、输入保留和页面关系会改变真实操作），让目标用户实际完成表单并观察停顿、误解、错误、返回、分支、恢复和中断，同时向处理答案的工作人员核实数据是否足够可用，记录测试流程、用户与版本并结合实际操作结果判断效果。

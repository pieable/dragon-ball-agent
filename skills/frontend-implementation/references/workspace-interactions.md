# 工作台查找与集合操作

供用户查找记录、比较属性、调整结果集合或批量处理对象的界面，先明确当前集合形成方式、查询范围可读性与选择作用对象。本文行数、控件尺寸和等待数值不作跨系统常数，引用某组件建议时须保留系统、版本和适用对象。

## 让目标容易找到

按用户查找任务和理解方式组织类别而非照搬内部架构，类别标题须准确预告内容；可发现性须用真实查找任务检验而非只看静态布局：可按需用卡片分类了解归组与命名，另安排不用站内搜索的找寻任务（记录找到时间、误选、成功率与返回）验证建成后导航；若有真实查询日志，查看未命中与反复改写词发现缺失并复测，但日志只覆盖已发起搜索者，须与找寻任务同看（[Hollands 与 Merikle 的类别菜单研究](https://doi.org/10.1177/001872088702900507)、[MRSA-net 信息架构研究](https://doi.org/10.1016/j.ijmedinf.2015.12.003)）。

隐藏层级减少当前内容但增加进入下一层的成本，须检查下层提示是否准确描述实际内容，并覆盖新手和熟练用户分开观察简单查找与跨类别比较任务。菜单项数量由真实查找任务检验；[Miller 1956](https://cse.buffalo.edu/~rapaport/575/F01/miller56.html) 的讨论涉及不同任务和熟悉组块，没有给出现代菜单的数量阈值（参考[信息气味与渐进披露研究](https://doi.org/10.1037/0033-295X.106.4.643)、[导航分类与任务研究](https://doi.org/10.1016/j.chb.2010.09.009)）。

## 查询、结果和已保存视图

简单列表基本查找用搜索，反复查询或多条件流用专用筛选栏，避免在筛选栏和表格工具栏重复放同义搜索。无论实时更新还是 Apply/Go 提交，都须显示已应用条件、作用范围与当前结果状态；简单筛选可实时更新，仅在需组合多条件或未筛选数据量会造成问题时考虑显式提交（[SAP Filter Bar v1.148](https://www.sap.com/design-system/fiori-design-web/v1-148/ui-elements/filter-bar) 属组件指导，其“数据量过大”没有通用数值阈值）。

即使筛选栏已折叠或条件来自未显示字段，也要让用户看得出当前条件；区分清空当前条件、恢复当前视图保存条件与恢复产品默认值，分别说明受影响的条件、列与顺序，并检查取消、清空、重置和切换保存视图后的真实状态。例如 [SAP Filter Bar v1.148](https://www.sap.com/design-system/fiori-design-web/v1-148/ui-elements/filter-bar) 的 Adapt Filters 中 Reset 会立即恢复当前 view 的筛选值，即使对话框仍开随后按 Cancel 也不会撤销 Reset，且其保存 view 含筛选值、可见字段与顺序——这些只作为该组件的具体实例，不能假定其他产品相同。

查询条件改变后重新确认旧选择语义：若选择范围应随当前结果集变化，就清除或更新旧选择并说明；若业务要求跨查询保留，持续显示选择数量与真实范围。[SAP Filter Bar v1.148](https://www.sap.com/design-system/fiori-design-web/v1-148/ui-elements/filter-bar) 建议筛选条件更新时清空旧行选择以免残留，用于其他产品前须先确认选择语义与后端集合模型。

## 记录表、密度与选择范围

需按多属性逐列比较、排序或选择记录时使用数据表，只需从少量候选中选一个简单对象时用列表或选择控件更合适。明确当前排序列与方向，只对真正可排序列显示可操作提示；行选择、打开记录、展开详情与行级操作各有独立目标，整行 hover 可助横向追踪但不应暗示不可点击行可点击，表级与单行操作的位置和状态须能区分。

表格密度须与实际内容相配：按内容需要选择行类型，用真实长标签、换行和多属性实测行高以防裁切，响应式展示先保留记录身份与关键属性，隐藏或移入详情的字段须有明确找回路径。分页由数据量、加载或浏览需要决定，同时说明当前位置、所见记录范围和每页条数，空间不足时优先看清范围及翻页入口（[Carbon Pagination 指导，2026-09-30 更新](https://www.carbondesignsystem.com/building-blocks/core/components/pagination/guidelines)）；行高和列行为按当前组件及真实内容核对。

选择工具须说明选的是当前页、已加载记录还是整个查询结果，将“选当前可见项”和“选全部结果”作为不同范围；后端只加载部分时在提示中直接写出数量或范围，让用户知道批量动作将作用于哪些记录。[SAP Table Features v1.148（内容反映 SAPUI5 1.136）](https://www.sap.com/design-system/fiori-design-web/v1-148/discover/frameworks/sap-fiori-elements/tables-and-lists/table-features-sap-fiori-elements) URL 标为 v1.148 但页面注明已停维护且内容反映 SAPUI5 1.136，作历史实现案例引用须保留这些条件。

多选后显示批量操作和选中数量并提供退出批量模式入口，批量模式下避免继续显示会作用于单行的冲突操作。批量编辑把“保留现值”“设为某值”“清空”分开表达，未修改字段不能被误解成空值，混合值、相同值和空值均须显示真实状态；限制规则来自特定系统时注明组件与版本，如 [SAP Mass Edit v1.108](https://www.sap.com/design-system/fiori-design-web/v1-108/foundations/best-practices/global-patterns/object-handling/mass-editing)。

## 局部反馈、等待和恢复

操作后让受影响对象、结果范围与当前状态反映真实结果并在需要时提供可用后续控件；若只弹出成功提示而对象仍显示旧状态，继续核对数据与页面渲染是否冲突或未同步。消息放在受影响对象附近（字段问题贴近字段、表级错误靠近表格、整页服务状态用页面级说明），用于补足不易观察或隐藏的结果、失败原因或必要条件；普通成功可短暂提示，须采取行动或离开前要读的错误应持续显示，异步状态按[可访问性交互](accessibility-interaction.md)保证辅助技术可感知。

区分首次没有数据、查询无匹配、无权限与服务错误，各自说明原因及有用下一步（如搜索无结果时建议修改条件），没有可行后续操作时不制造空洞按钮（[Carbon 空状态指导](https://www.carbondesignsystem.com/building-blocks/core/patterns/empty-states)、[Carbon 通知指导](https://www.carbondesignsystem.com/building-blocks/core/patterns/notifications)）。

批量操作后报告总数、成功对象与失败对象范围；部分成功时保留已成功结果，给出失败记录筛选、查看与重试/修正路径，并按实际后端恢复机制说明可恢复结果。[SAP Table Features（v1.148 URL，内容反映 SAPUI5 1.136）](https://www.sap.com/design-system/fiori-design-web/v1-148/discover/frameworks/sap-fiori-elements/tables-and-lists/table-features-sap-fiori-elements) 的错误行过滤属表格行错误模式，[SAP Mass Edit v1.108](https://www.sap.com/design-system/fiori-design-web/v1-108/foundations/best-practices/global-patterns/object-handling/mass-editing) 页面亦说明完整端到端消息处理仍待完善。

等待样式按未知时间、已知进度与受阻范围选择，局部查询只覆盖局部结果区以允许其他工作继续。普通且真实可撤销的动作可执行后提供撤销并实际恢复受影响数据与选择状态；不可逆或损失重大的操作再要求确认并说明具体对象和后果，依赖外部系统、无法回滚的副作用须单独核实（[Carbon 加载指导](https://www.carbondesignsystem.com/building-blocks/core/patterns/loading)、[Apple 撤销与重做](https://developer.apple.com/design/human-interface-guidelines/undo-and-redo)）。

## 检查

从正常入口用代表性数据完成查找、筛选、选择、批量编辑与返回恢复，核对清空与重置后保留状态、筛选改变后选择范围真实性、空结果与部分成功能否继续处理，以及高密度和窄屏下记录内容能否找回。采用 SAP Filter Bar/Table Features、SAP Mass Edit、Carbon 或 Apple 具体行为时，记录对应系统、版本与适用对象。

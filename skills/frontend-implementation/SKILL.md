---
name: frontend-implementation
description: 创建或修改网页界面时，从真实内容和用户操作确定交互与实现约束，和美术确认视觉稿后实现各个状态。用不同屏宽下的实屏和独立试用检查任务能否完成。
license: Complete terms in LICENSE.txt
---

# 前端实现与交互验收

1. 先从日常入口走一遍，看用户来做什么、手里有哪些真实内容，以及项目已经定下的样式和交互。
2. 用布局表达主次和归属，用控件说明能做什么，用反馈说明做完发生了什么。只写界面本身说不清的条件和后果，付款等真实提交由用户明确触发。
3. 创建或修改任何界面，先与[美术](../art-direction-and-review/SKILL.md)交接。提供真实内容、关键状态和实现约束。修改时附上当前实屏。取得本次定稿后再编写或修改界面。
4. [按定稿还原整页](references/visual-reconstruction.md)，用真实组件实现文字、操作和反馈。缺少素材时，把定稿位置、使用尺寸和背景交给美术补件。适配若会改变主要构图，带实屏和具体限制回到美术环节确认。
5. 从正常入口走完实际任务，在目标屏宽将实屏与定稿并排核对。请独立试用者只凭使用情境操作，观察他怎样理解结果，再请独立评审对照实屏与定稿。修正实现偏差，重走受影响的路径。只有用户明确指定单人时才自审。收尾按[实屏检查清单](references/runtime-quality.md#交付前的实屏检查清单)核对。

按需查阅[表单流程](references/form-workflows.md)、[可访问交互](references/accessibility-interaction.md)、[运行验收](references/runtime-quality.md)、[工作区交互](references/workspace-interactions.md)、[设计资源库](references/design-resource-library.md)、[其他专题](references/)及[本地设计资料](LOCAL-DEPENDENCIES.md)。

## 方法提词表

按当前任务选用。

- **设计**　信息架构、任务流、线框图、交互原型、组件变体、设计令牌、响应式布局、渐进披露
- **实现与验收**　语义化标记、键盘导航、焦点管理、容器查询、视觉回归测试、跨浏览器测试、可用性测试

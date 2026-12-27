---
name: frontend-implementation
description: 创建或修改网页界面时，按真实内容和操作确定要改什么。纯错字或按定稿纠偏可直接修，其他界面改动先定整页稿。用实屏核对结果，操作或含义变化时独立试用。
license: Complete terms in LICENSE.txt
---

# 前端实现与交互验收

先看用户从哪里进来、想办什么。只有不同解释会改变结果时，才按[产品需求](../product-discovery-and-validation/references/refine/shared-understanding.md)核对分歧。已定部分继续做。

## 什么时候直接修

核实原文或打开有效定稿后，不改变含义的错字和偏离定稿的实现可以直接修，无需另出整页稿。

例如，把“预越”改为“预约”是勘误。把“预约成功”改为“申请已提交”改变了用户对结果的理解。即便是恢复定稿原文，也要核实真实状态并独立试用。

## 设计前按任务查阅

- 用户要填写并提交资料，先读[表单流程](references/form-workflows.md)，理清提交后数据怎样核对与修改。涉及筛选、多选或批量处理，先查[工作区交互](references/workspace-interactions.md)，明确操作影响哪些记录。
- 新增或改造控件时，按[可访问交互](references/accessibility-interaction.md)安排键盘操作、焦点和状态反馈。呈现数量、趋势或关系时，先按[信息可视化](references/information-visualization.md)选择表达方式。
- 找设计参照时，查[设计资源库](references/design-resource-library.md)和[本地设计资料](LOCAL-DEPENDENCIES.md)。决定用照片、插图还是可编辑图形前，读[视觉素材与实现交接](references/visual-production.md)。
- 改过渡效果或录制演示前，查[界面动效与录制](references/design-motion.md)。验收时按[动画过程检查](references/motion-verification.md)回看中间帧和原速效果。

## 什么时候先定稿

其余界面改动，包括沿用现有风格做新的局部调整，都先把真实内容、关键状态和实现约束交给[美术](../art-direction-and-review/SKILL.md)。修改已有页面时附当前实屏。取得本次整页定稿后再实现。用户明确指定按现成稿还原时，以指定稿为准。

按[定稿还原](references/visual-reconstruction.md)，用真实组件实现操作。缺素材或适配会改变主要构图时，带上实际尺寸和限制交给美术。详见[界面设计交接](references/design-handoff.md)。

用布局表达归属，用控件说明动作，让结果在受影响的位置看得见。保留会改变选择的条件和后果。付款等真实提交须由用户明确触发。

## 怎样验收

从正常入口打开最终版本，按[实屏清单](references/runtime-quality.md#交付前的实屏检查清单)核对受影响的屏宽和状态。直接修复且不影响操作、含义或关键结果时，看实屏核对改动和相邻内容即可。

其他改动以及任何影响操作、含义或关键结果的修复，均从入口走到结果生效。请独立试用者按使用情境自行找路，再由独立评审对照实屏与定稿。修正后重走受影响的路径。用户明确指定单人时自审，并说明验证范围。

维护设计指导或核对引用许可时，查[设计指导来源](references/claude-design-sources.md)。

## 方法提词表

按当前任务选用。

- **设计**　信息架构、任务流、线框图、交互原型、组件变体、设计令牌、响应式布局、渐进披露
- **实现与验收**　语义化标记、键盘导航、焦点管理、容器查询、视觉回归测试、跨浏览器测试、可用性测试

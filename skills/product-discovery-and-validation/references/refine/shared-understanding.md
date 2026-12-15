# 与用户核对产品理解

新产品、重要体验变化或会改变结果的歧义，才需要重新核对。已有决定能回答的问题直接沿用。即使只改一句提示，也要确认文字描述的状态与实际结果一致。

## 从实际使用建立共同对象

先查已有讨论、使用记录和成品。还缺关键背景时，问用户最近一次怎样办这件事。没有既往经历就用具体的未来场景。技术事实由团队调查。

用一次从开始到结果生效的经历讲清分工。让用户能看出哪里要自己决定，哪一步由软件完成。只标出会改变判断的差异。

## 用实例发现含义差异

例如，“预约成功”可能表示已经占到名额，也可能只是把申请交给了店长。看一条实际记录，查清名额何时扣减、顾客到店能否直接参加。规则已经确定就按它修正。若两种处理都说得通且会改变产品，让用户决定。

例如，用户要求“自动整理”资料。拿同一份脱敏材料说明文件怎样变化、能否纠正。已明确要求保留原件时直接遵守，不重新询问。候选方案里的假设不能当成验收标准。

## 让用户看得懂并能判断

用同一情境比较候选，说清选择对结果和投入的影响。顺序问题可以走查，操作反馈用能点击的小样，技术可行性由团队试验。标明哪些地方只是演示。遇到陌生机制可用 `teach-and-explain` 解释。

先看用户怎样操作，再听原因，避免提前给出答案。理解了方案、偏好某款和授权执行要分别判断。沉默不表示同意。团队承担检查与修复，不能让用户代测，也不能代替用户作偏好判断。

## 带着共同决定进入实现

主要体验和分工已清楚、剩余未知不影响方向且已有授权时，沿用核对过的实例进入实现。将已确认的边界与待定问题分开，重要决定连回原始依据。普通细节自行处理，不另建重复规格。

首条路径可用、重要体验变化和交付时，回到原场景检查实际成品。区分技术验证、代理试用和用户亲身体验各自能证明什么。

收到纠正先分清原先理解有误还是需求改变，只更新受影响的实例与验收依据。修改项目规格前给用户看拟改文字，获明确确认再写入。其他已明确的工作继续。

## 方法来源与使用边界

以下是成熟实践的来源。本文件将它们适配到个人用户与 AI 团队的合作，不把多人会议时长、固定角色人数或特定术语作为必需流程，也不声称这些来源直接验证了这种适配的效果。

- [NN/g：Contextual Inquiry](https://www.nngroup.com/articles/contextual-inquiry/)：从真实使用情境取得背景，并让用户纠正研究者的解释。
- [Jeff Patton：The New User Story Backlog Is a Map](https://jpattonassociates.com/the-new-backlog/)：按完整活动组织使用过程，再确定可以交付的切片。
- [Cucumber：Example Mapping Introduction](https://cucumber.io/blog/bdd/example-mapping-introduction/)：区分规则、具体实例与尚无答案的问题。
- [Gojko Adzic：Specifying with Examples](https://gojko.net/2008/11/04/specifying-with-examples/)：用实例承接需求讨论、规格与测试，减少多次翻译造成的偏差。
- [GOV.UK：Using Moderated Usability Testing](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing)：围绕现实任务观察使用，避免通过引导掩盖理解问题。
- [IBM：Enterprise Design Thinking Framework](https://www.ibm.com/training/enterprise-design-thinking/framework)：用 Playbacks 持续核对完整用户体验与团队理解。

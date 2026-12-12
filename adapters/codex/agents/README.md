# 角色定义

本目录包含 11 个预设 Codex 角色。角色身份、调用条件和职责以对应 TOML 为准。

| 角色 | 职责 | 模型 / 推理强度 |
| --- | --- | --- |
| [`astra-specialist`](astra-specialist.toml) | 当前理解已难以解释用户目标与实际结果、或不足以决定下一步时，及时用 GPT-6 Astra 重整现状；也处理明确困难判断。委派交清未决问题、有效决定、实际结果和原始材料入口，保留用户原话、反证、已否决路线与未知。 | `gpt-6.3-astra` / medium |
| [`code-executor`](code-executor.toml) | 在架构与公共行为已明确的代码阶段，负责实现、整合和自测。遇到会改变公共约定的取舍，先交主负责人判断。独立复验由未参与实现的人承担。 | `gpt-6-luna` / high |
| [`content-designer`](content-designer.toml) | 内容与呈现负责人：连续完成知识组织、写作、视觉编排、素材、页面和交互，统一核对内容含义与实际显示，按任务需要使用教学、写作、前端和实现能力。 | `gpt-6.2-sol` / medium |
| [`explorer`](explorer.toml) | 只读调查一个明确问题。追到原件，交回支持和反驳结论的证据及缺口。需要实际运行候选来复现行为时用 verifier。 | `gpt-6-luna` / medium |
| [`operator`](operator.toml) | 一般浏览器与 Windows 应用界面操作交给此角色，连续完成有界操作并维护当前页面或窗口状态。 | `gpt-6.1-terra` / low |
| [`research-lead`](research-lead.toml) | 网络研究阶段负责人，持续掌握关联调查与综合，按需要组织多条取证路线并验收结果。 | `gpt-6.2-sol` / high |
| [`reviewer`](reviewer.toml) | 独立只读评审代码、文档和指令改写。处理跨模块影响、验收依据与长期维护等需要综合判断的问题。单项运行复验可交给 verifier。 | `gpt-6.2-sol` / high |
| [`verifier`](verifier.toml) | 独立复验一项可观察的结果。用 fork_turns=none 交给未参与实现的新实例，给原始要求和候选入口，留给它自选反例。综合评审用 reviewer。 | `gpt-6-luna` / high |
| [`visual-usability-tester`](visual-usability-tester.toml) | 可见成品的客户视角体验测试者。给出产品范围、权限和相关背景后，由测试者从真实使用目的中自主形成情境并探索操作路线；用于发现固定路径容易漏掉的误解、改道和状态问题。只凭截图和坐标体验，报告实际路径、分岔、结果与未覆盖处。 | `gpt-6.1-terra` / medium |
| [`web-researcher`](web-researcher.toml) | 网络研究执行者，连续完成定向取证或开放探索，沿项目实现和新线索扩展搜索并交回证据与思路。 | `gpt-6-luna` / high |
| [`worker`](worker.toml) | 独立完成一项结果明确、可以直接复验的工作。按现有约定制作和自测，交回成品与复现入口。需要改变公共约定时交回上级。 | `gpt-6-luna` / medium |

直接能从成品核对的工作交给 `worker`，原件调查交给 `explorer`。公共约定明确后，`code-executor` 可连续实现和整合。架构或美术方向有分歧时，主负责人核对有代表性的小样，必要时请 `astra-specialist` 判断。

关键复验用未参与制作的实例。给 `verifier` 原始要求、可重放的基线和候选入口，独立派工时显式设 `fork_turns=none`。把新场景留给它自己选。稳定的检查可以交给程序，仅在依据或跨模块影响需要判断时补综合评审。主负责人回到同版成品作最后决定。

共同规则由 [共享源](../../../core/work-principles.md) 和 [Codex 适配](../local-file-inspection.md) 生成。Explorer 和 Worker 的按需参考随角色分发。构建和验证入口见 [安装步骤](../../../INSTALL.md)。

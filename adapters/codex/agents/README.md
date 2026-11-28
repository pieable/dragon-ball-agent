# 角色定义

本目录包含 11 个 Codex 角色。角色身份、调用条件和职责以对应 TOML 为准。

| 角色 | 职责 | 模型 / 推理强度 |
| --- | --- | --- |
| [`astra-specialist`](astra-specialist.toml) | 当前理解已难以解释用户目标与实际结果、或不足以决定下一步时，及时用 GPT-6 Astra 重整现状；也处理明确困难判断。委派交清未决问题、有效决定、实际结果和原始材料入口，保留用户原话、反证、已否决路线与未知。 | `gpt-6.2-astra` / medium |
| [`code-executor`](code-executor.toml) | 代码阶段负责人。适用于模块方案、共享接口或多项相互依赖的结果仍需持续判断与整合的阶段，负责关键实现、局部委派和阶段验收。 | `gpt-6-luna` / high |
| [`content-designer`](content-designer.toml) | 内容与呈现负责人：连续完成知识组织、写作、视觉编排、素材、页面和交互，统一核对内容含义与实际显示，按任务需要使用教学、写作、前端和实现能力。 | `gpt-6.2-sol` / medium |
| [`default`](default.toml) | 未指定 agent_type 时使用的兼容叶子角色。 | `gpt-6-luna` / medium |
| [`explorer`](explorer.toml) | 日常只读取证工具。把一个明确问题所需的多步搜索、原件读取和交叉核对集中交给它，返回结论、证据位置和缺口。 | `gpt-6-luna` / medium |
| [`operator`](operator.toml) | 一般浏览器与 Windows 应用界面操作交给此角色，连续完成有界操作并维护当前页面或窗口状态。 | `gpt-6.1-terra` / low |
| [`research-lead`](research-lead.toml) | 网络研究阶段负责人，持续掌握关联调查与综合，按需要组织多条取证路线并验收结果。 | `gpt-6.2-sol` / high |
| [`reviewer`](reviewer.toml) | 独立只读评审代码、文档和指令改写，核对架构、实现、验证证据和维护接续，判断是否适合交付并报告可操作问题。 | `gpt-6.2-sol` / max |
| [`visual-usability-tester`](visual-usability-tester.toml) | 可见成品的客户情境与视觉黑盒可用性测试者。需要按客户背景、目标和大致使用情景验证界面、功能及完整任务时使用；派发方应从真实需求设计代表性客户情境，提供背景、目标、起始状态、成功结果与权限，让测试者自主寻找路径。只用截图和坐标自主选择操作路径，覆盖正常使用变化，报告任务结果、可见缺陷、误解和阻塞。 | `gpt-6.1-terra` / medium |
| [`web-researcher`](web-researcher.toml) | 网络研究执行者，连续完成定向取证或开放探索，沿项目实现和新线索扩展搜索并交回证据与思路。 | `gpt-6-luna` / high |
| [`worker`](worker.toml) | 日常通用执行工具。一次交给它一项结果、边界和验收清楚的工作，在授权内连续完成调查、设计、执行、验证和修正，交回成果和证据。改变目标或共享约定时交回。 | `gpt-6-luna` / medium |

共同规则由 [共享源](../../../core/work-principles.md) 和 [Codex 适配](../local-file-inspection.md) 生成。Explorer 和 Worker 的按需参考随角色分发。构建和验证入口见 [安装步骤](../../../INSTALL.md)。

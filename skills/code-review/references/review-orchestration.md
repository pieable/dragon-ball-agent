# 审查组织与工具

用于大变更分工、工具辅助审查或评估审查方法。小改动直接处理，不另建任务系统或增加固定轮次。

## 范围与上下文

从准确基线和候选核对用户指定范围，包含新增、删除、改名和未跟踪内容。记录工具排除对象及原因，区分约定范围和工具选中子集。测试、配置、生成来源或删除项不能因默认过滤消失。遇到截断、大文件或执行失败时补读或更换取证方式，否则明确缺口。

按需共同判断的关系分工，例如接口与消费者、数据格式与迁移、实现与测试。交给执行者原始要求、候选、相关资料和未决问题，并允许沿证据查到组外。目录和扩展名只能作起点。负责人须确认跨组连接和集成。用现有任务或工具输出区分已审、排除、未完成及原因，最后对照原范围和新增影响对象。读过文件或完成任务只证明做过检查，不证明问题找全。用户正文只需保留影响交付判断的缺口。

## 规则与工具

按变更机制选择风险专题，再按语言、框架和版本补充专业检查。优先复用项目的测试、编译、类型检查、lint、安全扫描和成熟审查工具。引入外部规则前核对适用条件和现有承接，避免整库照搬。并发检查实际调用方式，性能检查规模与热路径，安全检查输入来源与权限边界。

若规则由程序选择，查看实际匹配来源、优先级及合并/替换结果，确认项目约束仍生效。程序负责整理范围、状态和定位，模型负责判断语义与影响。报告前核对当前候选的路径、原文和行号。能匹配代码不等于缺陷成立，位置未明时继续定位，不猜测。

需要工具协助预览范围或解析规则时，可评估 [Open Code Review 委托模式](https://github.com/alibaba/open-code-review/blob/375f64cd6f67a48a135da83cfcf59c52669a09cb/skills/open-code-review-delegate/SKILL.md)。`ocr delegate preview` 显示文件及排除原因，`ocr delegate rule` 显示匹配规则。使用前核实安装版本、过滤结果和适配。这是可选工具。其默认排除测试、删除或超限 diff 不构成本地审查范围。命令退出成功或委托清单完成，都不代替宿主核对结果。

## 发现复核

委托他人复核时给出对象、触发条件、预期与实际差异、依据和已知反证。复核者取得原始上下文后再判断，缺材料就补查，无法确认就保留未知。已证明的反例用于纠正判断，定位错误用于重新定位。不能用上下文更少的一次判断抹掉重要疑点。按实际风险选择独立复核，不要求每条评论都另派 agent。

## 评估方法是否有效

评估提示、模型、工具或分工时，复用真实变更/历史故障，或 [AACR-Bench](https://github.com/alibaba/aacr-bench) 的固定 base/head、原始仓库和标注。保持范围、输入与环境可比，分别检查确认问题、误报、已知漏检、定位和投入，并区分缺陷类别与所需上下文。标注不穷尽缺陷，新发现须回查原始证据，模型裁判也要复核。

重点判断方法是否找到真实使用错误和跨文件问题，以及减少噪声是否漏掉重要问题。公开成绩不证明本项目改善。提示词行为比较沿用[真实任务中的行为验证](../../write-instructions-zh/references/behavior-validation.md)。普通措辞修改不启动完整基准，已有适用证据可复用。

## 方法来源

以下固定版本用于研究时核对范围、上下文、证据和工具分工，不保证后续工具用法不变。保留本地交付的只读边界、真实验收和证据不足状态。

- [选择与排除](https://github.com/alibaba/open-code-review/blob/375f64cd6f67a48a135da83cfcf59c52669a09cb/internal/agent/selection.go)、[文件分组](https://github.com/alibaba/open-code-review/blob/375f64cd6f67a48a135da83cfcf59c52669a09cb/internal/agent/grouping.go)
- [规则匹配](https://github.com/alibaba/open-code-review/blob/375f64cd6f67a48a135da83cfcf59c52669a09cb/pages/src/content/docs/en/review-rules.md)、[原文定位](https://github.com/alibaba/open-code-review/blob/375f64cd6f67a48a135da83cfcf59c52669a09cb/internal/diff/resolver.go)
- [评论过滤的证据边界](https://github.com/alibaba/open-code-review/blob/375f64cd6f67a48a135da83cfcf59c52669a09cb/internal/config/template/prompts/review_filter_task_user.md)：限制复核者推断权限，不照搬无条件放行特定类别的规则。

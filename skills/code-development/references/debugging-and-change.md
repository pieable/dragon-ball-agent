# 调试与安全修改

核心结果失败、原因不明或需要改旧代码时，按风险定位、归因并保护回归。

## 定位首个偏差

对可重放故障先写可观察预期，记录输入、版本、配置、依赖和结果。沿真实调用路径从入口追到状态变化和输出，找到首次偏离处。比较成功与失败案例的最小差异，保留稳定触发故障的必要条件。环境或复现条件不符时先修正再重跑。并发、性能或概率问题按[实验与结果归因](experiments.md)取证，单次轨迹不足以定位结构性原因。

针对首个偏差提出少量可区分的原因假设，给出各自可观察的预测。先做成本低且能排除多种解释的实验，执行前定支持、排除或未能区分的判据。一次只改影响判断的条件。结果不支持假设就更新假设，不能把连续补丁当成根因证据。

例如导入少一行时，怀疑换行解析、去重或数据库冲突，可先构造只含一条末尾空行的最小文件，分别观察解析条数和写入条数，判断偏差发生在哪一层。

难复现且证据可能消失时，预先确定最小采集材料、位置、使用者和回放方法，并限制保留量或期限。确认原因后保留有价值的最小回归样本，其余按约定清理。

同一前提支撑的多次修正仍失败时，先检验该前提与竞争解释，再改路线。若变更依赖跨边界事实，从实际入口追到调用者、消费者、版本、协议和生命周期，以能推翻该事实的输入或时序验证。删除或改名时使用[依赖发现与安全退出](dependency-discovery-and-retirement.md)，涉及存量格式时使用[接口与数据演进](contracts-and-data-evolution.md)。

## 保护合同与重构

行为刻画检查只记录旧代码实际做什么，不能证明那就是用户要求。将观察结果对照当前要求、权威接口和不变量，区分已确认合同、实现细节、历史偶然与未知。已知错误按目标合同修复。合同不明时保留问题交负责人，不把旧行为固化成预期。

重构应保持已确认的外部行为并改善可维护性，例如让规则只需改一处或明确状态责任。先核实保护路径所需的最小行为检查，再拆成可独立检查的小步。每步说明是在保合同还是按合同改变行为。结构变化若影响公开接口、状态语义、权限或主要架构，按对应合同处理并交负责人判断。

## 参考

- [Google SRE：Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)：假设驱动的观察和排查。
- [Martin Fowler：Workflows of Refactoring](https://martinfowler.com/articles/workflowsOfRefactoring/fallback.html)：安全小步重构。
- [Characterization Tests](https://www.artima.com/weblogs/viewpost.jsp?thread=198296)：记录旧行为的用途与限制。
- [pstack Blast radius](https://github.com/cursor/plugins/blob/main/pstack/skills/blast-radius/SKILL.md)、[Attack the Premise](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-attack-the-premise/SKILL.md)：关键事实核验。

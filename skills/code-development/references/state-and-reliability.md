# 状态、失败与恢复

涉及持久状态、后台任务、重试、并发写入或恢复时，按实际风险选检查。先核实平台和项目组件的事务、取消、协调与恢复保证，优先复用。不因本指南引入新基础设施。

## 定义状态与责任

明确对象和操作身份及其作用域、权威状态的所有者和写入者，以及派生视图何时更新。列出相关状态转换、触发条件、副作用、成功与失败结果，并写出必须始终成立的不变量。简单变化直接在实现和检查中表达，复杂流程再用转换表或状态图。

操作交错难以覆盖或需解释状态路径时，按需使用[状态模型检查](statechart-verification.md)，并把模型反例回到真实实现核验。

## 检查中断与重试

沿实际执行顺序检查中断后已发生的副作用、未完成工作、重启后的判断依据，以及重放是否会重复操作。同一事务能覆盖的状态与完成标记一起提交。文件替换先核实平台的原子性和持久性，内容完整校验后才发布。路径存在不能证明内容完整。

事务外副作用须能查询结果或从分步进度恢复。结果未知时保留可诊断状态，先查询或由业务决定，不以本地超时推断远端未执行。补偿动作仅在业务语义和授权都成立时使用。恢复检查从实际残留状态开始，并核对最终状态和副作用次数。

重试前区分暂时故障、输入或权限拒绝、结果未知，并核实操作是否可重试。需要去重时使用调用方表达的操作身份，明确作用域、保留期、同键异参数行为，以及标识记录和副作用的一致性。设停止条件并核对 SDK、代理等已有重试，避免层层放大。

核对首次发送、自动重试和进程重启后实际发出的操作键。在去重记录过期前后分别重放迟到请求，查清系统还能凭什么防止重复生效。

## 并发与生命周期

确定任务所有者。所有者失效、请求被替代或用户取消时，取消可取消的工作，并在发布前再次确认任务身份和结果仍有效。检查读、决策、写入之间是否可能被其他写者改变，按竞争范围复用锁、事务或版本条件写入。单进程锁不保护多进程。

只在并发、超时、取消或先后关系影响合同结果时，核对代表性时序。多操作相互作用时，用操作序列检查不变量。

## 按故障窗口取证

| 风险窗口 | 反例与应核实的保证 |
|---|---|
| 提交后响应丢失 | 远端提交后暂停响应并触发超时，按同一操作身份查询或重放，确认一个业务效果及未知结果的恢复方式。 |
| 并发首请求或读后写 | 让两个请求同时越过“不存在”判断，或让两个写者读取同一版本再提交。确认只有合法副作用发生，冲突不被静默覆盖。 |
| 重复、乱序事件 | 重复同一事件并倒序发送不同事件。事件身份负责去重，版本或顺序条件负责保护新状态，合法后续事件仍可处理。 |
| 消费确认与外部发布 | 在业务提交、持久接收、发送和确认的边界中断。确认恢复后不丢事件，重复发布受现有事务或幂等机制控制。 |
| 断线后的历史游标过期 | 让 watch 使用过期游标重连，确认按平台合同重建当前视图，并分别验证重连成功和缺失状态补齐。 |
| 取消、替换或销毁 | 让底层调用在取消、输入更新或所有者销毁后返回。确认旧任务不能发布，退出会等待或收束工作并释放资源。 |
| 租约接管与重试放大 | 暂停旧持有者至租约过期后恢复，确认资源拒绝陈旧写。统计一次操作触发的总尝试及期限，检查重试层叠。 |

按实际平台合同区分普通错误、取消、进程终止和掉电。隔离资源并记录中断点、重启入口、可见结果和覆盖边界。

## 参考

- [AWS 幂等 API](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)：操作身份、参数冲突与安全重试。
- [Stripe Webhooks](https://docs.stripe.com/webhooks)：重复和乱序事件。
- [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)和 [Kafka 交付语义](https://kafka.apache.org/documentation/#semantics)：事务与外部副作用边界。
- [PostgreSQL 隔离](https://www.postgresql.org/docs/18/transaction-iso.html)、[RFC 9110 If-Match](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.1)：冲突与条件写入。
- [Kubernetes API concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/)：watch 历史过期与重建。
- [AWS 超时、重试和抖动](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)：重试放大。
- [gRPC deadlines](https://grpc.io/docs/guides/deadlines/)、[Go context](https://pkg.go.dev/context)、[errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup)：期限、协作取消与等待。
- [Hazelcast fencing tokens](https://docs.hazelcast.com/hazelcast/5.5/data-structures/fencedlock#fencing-tokens)：阻止租约过期持有者陈旧写入。

- [AWS：控制和限制重试](https://docs.aws.amazon.com/wellarchitected/2024-06-27/framework/rel_mitigate_interaction_failure_limit_retries.html)。可重试性、退避及重试限制。
- [Hypothesis：状态测试](https://hypothesis.readthedocs.io/en/latest/stateful.html)。用操作序列与不变量检查状态行为。

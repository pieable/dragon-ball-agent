# 实验与结果归因

实验开始前写清要回答的问题、真实路径或代表性数据、继续或调整的判据，以及实验与最终系统的差异。先消除会改变下一步的未知，再决定扩大、补证据或换路。

确定性行为用可重放隔离样本。随机、并发、统计噪声、不可逆状态或受限外部服务使用相称的受控负载、隔离环境、版本记录、观测计划和判据，并说明与真实条件的差异。解释结果前核实实际运行目录或提交、未提交改动、配置、构建产物、服务实例和外部依赖。结果无法归因于候选改动时先修环境。

按预先声明的观测单位、覆盖窗口、不变量或阈值判断，不把单次轨迹当成结构性证据。验收工具须区分成功、失败、无变化和跳过等合法终态。计划内必要观测应完成。核心结果仍未成立时，报告已成立证据、首个未成立项、关键未知和路线假设，再判断下一实验能否改变决定。

## 性能和资源数字

依据数字作决定前，确认测量完成了预期工作，记录输入规模、实际完成量、错误和跳过，排查缓存、配置差异、预热、工具开销及随机波动。保留命令、次数和结果分布，次数由噪声和所需判断精度决定。

用 profile 或系统计数器把瓶颈映射到代码路径。未定位限制因素时，将测量结果与原因未知分开。把局部收益放回完整用户路径。若宣称节省超过该部分原有耗时，或吞吐提高伴随完成量下降，先查明差异。

仅在用户要求持续优化时，固定真实负载、指标、必须保持的行为和停止条件。先确认测量入口能区分不同结果，记录基线和回归检查。每次只检验一个机制假设，在可比条件下测量。超过噪声且行为保持才保留，否则撤销本轮改动。停滞时检查测量、共同前提和未尝试机制，按目标与证据价值决定是否继续，不擅自放宽验收。

## 按资源机制取证

| 机制 | 关键观察与反例 |
|---|---|
| 扇出、循环与重复求值 | 记录每次操作的子调用、循环、重试和缓存命中，并用 profile 区分自身耗时与含子调用耗时。尾延迟和平均值分开看。 |
| 队列与连接池 | 对照到达/完成率、积压、等待、在途、拒绝和超时。改变实际并发观察饱和点，更多 worker 或连接可能加剧争用。 |
| 事件循环、流和资源泄漏 | 查阻塞操作、背压信号、缓冲增长及成功/错误/取消后的句柄。在同一长生命周期实例重复执行，确认资源回落且下一次调用可用。 |
| 消息超时与恢复 | 对照处理时长、心跳、分区接管和重复消息，区分原始负载与恢复放大。 |
| 数据规模与近似失败 | 改变规模、重复度和边界输入，比较实际完成量及最坏路径。核实数据库或缓存操作的复杂度与一致性条件。 |
| 容器、冷启动与成本 | 查容器事件、实际 RSS、限制、临时副本及冷态恢复阶段。分别记录 CPU、时间、内存、I/O、网络、存储和计费依据。 |

按当前疑点采集数据，优先复用 telemetry/profile，并考虑测量开销、采样和聚合盲区。

## 资源机制依据

- [E1 Google The Tail at Scale](https://research.google/pubs/the-tail-at-scale/)。
- [E2 Google SRE cascading failures](https://sre.google/sre-book/addressing-cascading-failures/)、[Java ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)。
- [E3 SQLAlchemy pooling](https://docs.sqlalchemy.org/en/20/core/pooling.html)、[Go HTTP Client.Do](https://pkg.go.dev/net/http#Client.Do)、[.NET HttpClient](https://learn.microsoft.com/en-us/dotnet/fundamentals/networking/http/httpclient-guidelines)。
- [E4 Linux getrlimit](https://man7.org/linux/man-pages/man2/getrlimit.2.html)：描述符上限。
- [E5 Node event loop](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop)、[stream buffering](https://nodejs.org/api/stream.html#buffering)、[Cloudflare 回溯正则事故](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/)。
- [E6 Kafka consumer configuration](https://kafka.apache.org/documentation/#consumerconfigs)。
- [E7 Redis KEYS](https://redis.io/docs/latest/commands/keys/)。
- [E8 Kubernetes container memory](https://kubernetes.io/docs/tasks/configure-pod-container/assign-memory-resource/)。

## 来源

- [pstack：Explain the Number](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-explain-the-number/SKILL.md) — 测量量、瓶颈和替代解释核对。
- [pstack：Hillclimb](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/hillclimb.md) — 固定比较工具、单个机制假设及按证据取舍。轮数与停止条件沿用本任务约定。

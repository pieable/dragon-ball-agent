# 测试、flaky 与 CI 证据

候选改动测试、fixture、skip/xfail、重试、CI 分配或缓存，或以测试证明交付时，核对实际收集、执行和观察的行为。具体复现见[测试方法](../../../code-development/references/testing-methods.md)和[构建与发布](../../../code-development/references/build-and-release.md)。

| 证据可能遗漏的内容 | 审查材料与动作 | 判断依据 |
|---|---|---|
| 预期随实现改变 | 对照合同或历史故障、前后断言及 expected 的生成路径 | 预期有独立来源，目标错误存在时因正确原因失败 |
| 测试未运行 | 查发现/收集、过滤、矩阵、分片、跳过/预期失败、命令退出和实际数量 | 零失败不能代替执行。对比原门槛与候选运行集合 |
| 只测新数据 | 查历史 fixture、旧 schema/客户端及升级入口，核对重启和存量数据 | 新状态成功不能关闭迁移、旧数据和回滚合同 |
| 替身吞掉边界错误 | 对照协议分页、编码、返回码、唯一约束、事务、取消和部署配置 | fake 不能证明真实数据库、HTTP 或消费者兼容。按风险补真实边界证据 |
| 异步结果未等待 | 查 await/join/teardown、后台异常和成功标记，运行故障或取消路径 | 合同要求的结果和失败须在 handler 返回或进程退出前被观察 |
| 重试或放宽掩盖 flaky | 查每次原始尝试、顺序/种子、worker、共享状态、时钟/浮点合同及修改理由 | 比较单跑、全套、串并行以定位隔离和时序。调整等待或断言须有原因且仍能发现目标错误 |
| CI 变快但覆盖或工作减少 | 对比收集/断言、平台/feature、缓存命中、重试、错误、setup/网络和关键路径 | 相同交付结果下的耗时才支持收益。删有效测试或以替身替换关键连接须另查覆盖 |
| artifact 或缓存不属于候选 | 查提交、依赖 key、restore fallback、matrix 名称及最终发布包 | 安装、加载和验证的是同一候选。区分缓存旧输出与本轮执行状态 |

缺陷报告要给出漏检输入或状态、现有断言为何通过、实际错误及相应生产合同。

与本次风险无关的测试形式偏好不阻塞交付。既定门槛、只读边界和候选新鲜度按 Skill 入口执行。

依据：[Google review Tests](https://google.github.io/eng-practices/review/reviewer/looking-for.html#tests)、[pytest flaky tests](https://docs.pytest.org/en/stable/explanation/flaky.html)、[Bazel remote cache](https://bazel.build/remote/caching)。

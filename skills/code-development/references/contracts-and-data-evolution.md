# 接口、数据与版本演进

改 API、消息、schema、持久数据、分页或跨语言表示时，从真实生产者和消费者取得定义、原始报文、存量样本及部署版本。按本次改变的边界选择下列核对，评审也用同一组材料找反例。平台保证必须对应项目实际版本和条件。

## 生产者、消费者与协议版本

先列出会共存的组合：旧写新读、新写旧读、历史数据回放及回滚后旧代码读写新数据。按需纳入代理、转换器、生成客户端、后台任务和消息保留期内的消费者。

- **字段存在与更新语义**：分别输入缺字段、null、显式 `0/false/空串`，核实 presence、解析库和业务分支。Proto3 隐式 presence 可能合并缺失与默认值。PATCH、Merge Patch、GraphQL 和 OpenAPI 的 null/省略/默认含义需按真实绑定规则检查 [P1][P2][P5]。
- **字段身份及未知值**：对照历史 descriptor、字段号/名称/类型、reserved 区间、枚举旧值和未知值。Protobuf 删除字段后保留字段号及必要名称。让含新字段的报文经过旧代理再由新消费者读取，检查字段、presence、oneof、map key 和字节是否保留 [P1][P3]。
- **读写 schema 与 API 版本**：用历史 writer 和当前 reader 解析真实编码，核对 alias、默认值、类型提升和 union 分支。默认版本、版本头、未知枚举及旧客户端需覆盖。同版本序列化成功不能证明兼容方向成立 [P4][P6]。
- **Registry 与事件**：核实实际 subject 的兼容级别、历史范围和所需方向。Confluent `BACKWARD` 默认只比上一版。事件 ID、对象版本、重复/乱序合同分别检查，不能拿时间戳顺序代替交付合同。恢复语义见[状态与可靠性](state-and-reliability.md) [P7][P8]。

## 存量数据与在线迁移

迁移前读取实际 schema、数据分布、运行中版本、长事务/锁、后台作业和复制状态。按现有发布方式设计扩展、兼容读写、回填、切换和退出顺序，并说明每步失败后使用哪份状态。

- **旧进程、默认值及 JSON 内部格式**：核对旧进程、ORM schema cache、应用/数据库默认值和所有 JSON 解析方。分别以新旧进程省略字段写入，检查旧写入是否覆盖数据库默认及新格式是否已有迁移 [M1]。
- **回填与并发写**：在回填读取后插入在线更新，再恢复回填，确认旧快照不会覆盖新值。核对条件更新、版本检查、游标进度和切换判据 [M2]。
- **数据库与外部副作用**：在数据库提交、消息发布、ack 和完成标记前后中断，检查丢失与重复副作用。数据库事务不能假装覆盖第三方服务。使用项目已有的事务/消息恢复机制 [M3]。
- **DDL 锁、残留与回滚**：按目标数据库版本和实际数据规模验证锁、重写、隐式提交、失败残留及约束状态。PostgreSQL 并发建索引失败可能留下 INVALID 索引。`NOT VALID` 不表示全表满足约束。MySQL 某些 DDL 隐式提交。用真实旧版打开新记录，完成必要修改并保存，再用新版读回，检查新增字段和业务含义能否恢复 [M4][M5][M6]。

## 分页与集合完整性

保留实际响应与分页器，分别检查：空结果是否仍带续页标记。排序是否唯一。分页间数据变化是否允许漏项/重复。cursor 是否不透明、方向是否正确、快照是否承诺。构造首个读取页被过滤为空而后页有匹配项、同排序值跨页、页间增删改及过期 token 等样本。DynamoDB 过滤后可返回空项但仍有 `LastEvaluatedKey`。普通 cursor 和唯一排序本身不能证明快照成立 [D1][D2][D3][D4][D5]。

聚合分别输入零行、全 null 和混合值，核对 count/sum/数组与 JSON 聚合及聚合内排序。右侧含 null 的 `NOT IN` 单独核对三值逻辑。Go map 遍历如影响签名、输出或调度，应验证遍历期间增删和稳定顺序需求 [D6][D7][D8]。

## 数值、文本与时间表示

沿原始字节、存储类型、SDK 和消费值检查：ID/金额跨 JSON 的大整数精度（比较 `2^53-1`、`2^53`、`2^53+1`）。重复 JSON 键在校验器和执行端是否得出不同值。截断单位是字节、UTF-16 单元还是码点。持续时间是否误用会跳变的墙钟。当地时间是否覆盖夏令时不存在/重复时刻。解析后的对象无法证明原报文无重复键。持久期限需另定义跨重启语义 [D9][D10][D11]。

为实际边界保留最小样本和消费路径。表示、排序、快照及业务合同分别取证，再决定类型、查询、恢复与兼容处理。

## 一手依据

- [P1 Protobuf 语言与更新规则](https://protobuf.dev/programming-guides/proto3/)、[presence](https://protobuf.dev/programming-guides/field_presence/)：字段身份、未知字段、oneof 和默认值。
- [P2 RFC 7396 Merge Patch](https://www.rfc-editor.org/rfc/rfc7396.html#section-2)、[GraphQL Input Objects](https://spec.graphql.org/October2021/#sec-Input-Objects)：省略与 null。
- [P3 Confluent 字段变换修复 PR #4492](https://github.com/confluentinc/schema-registry/pull/4492)：反射转换改变未设置 message 的 presence。
- [P4 Avro schema resolution](https://avro.apache.org/docs/1.12.0/specification/#schema-resolution)：writer/reader 对照。
- [P5 OpenAPI 3.0.3 Schema Object](https://spec.openapis.org/oas/v3.0.3.html#schema-object)：默认值、required 与 nullable。
- [P6 AIP-180](https://google.aip.dev/180)、[GitHub API 版本](https://docs.github.com/en/rest/about-the-rest-api/api-versions)：公开 API 兼容与版本合同。
- [P7 Confluent Schema Registry 演进](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html)：方向、历史范围和部署次序。
- [P8 Stripe webhooks](https://docs.stripe.com/webhooks)：事件版本、重复与顺序。
- [M1 GitLab 避免迁移停机](https://docs.gitlab.com/development/database/avoiding_downtime_in_migrations/)：旧进程、默认值、JSON 格式与分阶段迁移。
- [M2 Stripe 在线迁移实践](https://stripe.com/blog/online-migrations)：双写、回填与切换。
- [M3 Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)、[Debezium Outbox](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)：本地事务与外部发布。
- [M4 PostgreSQL 18 ALTER TABLE](https://www.postgresql.org/docs/18/sql-altertable.html)：锁、重写及分阶段验证。
- [M5 PostgreSQL 18 CREATE INDEX](https://www.postgresql.org/docs/18/sql-createindex.html#SQL-CREATEINDEX-CONCURRENTLY)：并发索引与失败残留。
- [M6 MySQL 8.4 隐式提交](https://dev.mysql.com/doc/refman/8.4/en/implicit-commit.html)：DDL 事务边界。
- [D1 DynamoDB Query](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html)：过滤、扫描量、空页和续页 key。
- [D2 PostgreSQL LIMIT/OFFSET](https://www.postgresql.org/docs/18/queries-limit.html)：唯一排序与跳过行的计算。
- [D3 Kubernetes API 分块列表](https://kubernetes.io/docs/reference/using-api/api-concepts/#retrieving-large-results-sets-in-chunks)：快照、continue 与过期。
- [D4 OData 8 服务端分页](https://learn.microsoft.com/en-us/odata/webapi-8/fundamentals/server-driven-paging)：不透明 nextLink/token。
- [D5 GitHub GraphQL 分页](https://docs.github.com/en/graphql/guides/using-pagination-in-the-graphql-api)：游标方向和 pageInfo。
- [D6 PostgreSQL 聚合](https://www.postgresql.org/docs/18/functions-aggregate.html)：空集、null 与聚合顺序。
- [D7 PostgreSQL 子查询表达式](https://www.postgresql.org/docs/18/functions-subquery.html#FUNCTIONS-SUBQUERY-NOTIN)：三值逻辑。
- [D8 Go 规范 range](https://go.dev/ref/spec#For_statements)：map 遍历顺序和遍历中的修改。
- [D9 RFC 8259 §§4、6、8.2](https://www.rfc-editor.org/rfc/rfc8259.html)：JSON 互操作的成员、数值和字符串边界。
- [D10 Python time.monotonic](https://docs.python.org/3.14/library/time.html#time.monotonic)：时钟差值与未定义参考点。
- [D11 Python datetime](https://docs.python.org/3.14/library/datetime.html#datetime.datetime.astimezone)：fold、替换时区标签与换算。

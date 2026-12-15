# 间接依赖发现与安全退出

删除、改名、内联常量、移除开关/配置/实验/层、裁剪公开接口或退出旧实现时，先说明具体删除动作、消费者及必须保持的行为。区分删除本地调用点、公开符号和远端对象。仅在用户要求全量审计时才扩成全量范围。

## 从声明追到运行时消费者

列出相关源码、配置、schema、注册清单、生成步骤及构建发布入口。记录“符号—实际值—运行时名称—注册/发布对象”的映射，用语言引用、结构化查询和文本搜索互补，并记录隐藏目录、生成物、子模块、解析失败和未扫描范围。

- **名称与值**：追枚举/常量的名称、值、遍历、反向映射、序列化及保存旧值的消费者。当前代码零引用不代表旧客户端或存量数据不再读它。
- **封装与别名**：从平台调用追 wrapper、decorator、代理、DI、参数改写、缓存及副作用。追导入别名、重导出、模块钩子和路径映射到实际运行时解析位置。
- **动态装配**：检查 `getattr`、反射、`import_module`、字符串拼接、映射索引、环境输入和条件注册。无法静态求值时，用生产配置、代表性输入和解析日志补证。核对实际 wheel/JAR 清单。运行动态代码或首次加载插件前，先查副作用和权限。只读调查不能触发写入，不能安全验证时注明缺口。
- **契约与外部消费者**：从 schema、生成器、发布客户端、路由、任务、消息订阅和服务目录追到消费端。弃用标记不阻止旧调用。仓库内空搜索只关闭已查的本地范围。协议及存量数据核对见[接口、数据与版本演进](contracts-and-data-evolution.md)。
- **控制面与基础设施**：检查开关间依赖、项目/区域/条件规则和基础设施资源图。工具图只显示显式或已求值关系，字符串名称及行为依赖可能隐藏。只读取授权范围内的配置/state/plan。
- **数据库与静态工具**：把目录依赖、函数/view/trigger 定义、schema dump 和应用 SQL 合并。字符串函数体可能不被目录记录。静态工具结论须连同输入、解析、排除项和白名单核对，先核实每个豁免对应的真实注册用途。仅在条目确已失效且有修改授权时移除该条，再查新暴露的不可达项。

按引用形式组合编译器/语言服务器、AST 查询、文本搜索、运行时枚举与 trace。记录各工具覆盖的对象。对动态名称、未扫描文件和外部消费者，不把静态“无引用”当作安全退出结论。

## 核对生产值与保留职责

对“已常量化、已弃用、已发布、没有流量”的主张，核实对象 ID、项目、环境、规则和读取时点。检查条件发布与 override、SDK 默认/缺失/缓存/错误回退、曝光/审计/初始化/刷新等副作用，以及 killswitch、回滚、容量保护、事故缓解和测试职责。历史和 PR 用来恢复设计理由，当前生产配置和消费者用来判断现状。

源码可确定的关系直接检查。生产规则、动态依赖或运行职责决定结论时取得对应只读配置、消费证据或可重放输入。Statsig 引用接口需分页并沿关系继续追，除非接口明确提供传递闭包。Config History、当前依赖图、Stale/Permanent 和曝光量分别解释，不能互相替代 [R16][R17]。不可访问的决定性材料明确列为缺证，不把空结果当作删除依据。

## 审计范围、成本与交接

全量审计需为每个对象记录“可移除、应保留、待补证据”及理由，并对账代码、清单、别名、分页和未求值动态名称。局部改动只展开实际影响范围。

成本主张须有调用量、profile 或资源测量及单位、窗口和服务范围。区分自身与包含子调用的耗时，避免重复归因。零 trace 需核对 SDK 采样、传播、collector 过滤/丢弃、保留期、查询条件及环境标签，并用同窗计数或哨兵请求解释零命中 [R18]。资源量未测得时只报告能证实的调用量，实验设计见[实验方法](experiments.md)。

将结果按所有者、共享文件和依赖整理，每项列对象及生产值、消费者、替代行为、证据、保留职责和验证方式。共享 wrapper、常量和控制面依赖先明确共同负责人。审计授权不包括修改在线配置或服务。

## 一手依据

- [R1 Python 包导入](https://docs.python.org/3/tutorial/modules.html#importing-from-a-package)、[模块属性钩子 PEP 562](https://peps.python.org/pep-0562/)。
- [R2 Node 包入口与子路径映射](https://nodejs.org/api/packages.html#package-entry-points)。
- [R3 TypeScript paths](https://www.typescriptlang.org/tsconfig/paths.html)。
- [R4 Python getattr](https://docs.python.org/3/library/functions.html#getattr)、[importlib.import_module](https://docs.python.org/3/library/importlib.html#importlib.import_module)。
- [R5 Java Class.forName](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Class.html#forName(java.lang.String))、[反射 Method.invoke](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/reflect/Method.html)。
- [R6 Spring 组件扫描](https://docs.spring.io/spring-framework/reference/core/beans/classpath-scanning.html)、[qualifier](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired-qualifiers.html)。
- [R7 PyPA entry points 规范](https://packaging.python.org/en/latest/specifications/entry-points/)。
- [R8 Java ServiceLoader](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ServiceLoader.html)。
- [R9 Protobuf 更新规则](https://protobuf.dev/programming-guides/proto3/#updating)、[Buf breaking](https://buf.build/docs/breaking/)。
- [R10 GraphQL 字段弃用](https://spec.graphql.org/October2021/#sec-Field-Deprecation)。
- [R11 Pygments 插件](https://pygments.org/docs/plugins/)。
- [R12 OpenAI 软件维护案例](https://developers.openai.com/blog/maintaining-software-with-the-gpt-6-family#tracking-down-stale-experiments)：代码/配置间接关系、生产取证、运维职责、CPU fan-out 与按所有权组织结果。
- [R13 PostgreSQL 18 依赖跟踪](https://www.postgresql.org/docs/18/ddl-depend.html)：字符串函数体与定义时解析的区别。
- [R14 Terraform depends_on](https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on)、[graph](https://developer.hashicorp.com/terraform/cli/commands/graph)：隐藏行为依赖与已知关系图。
- [R15 Vulture 官方方法与动态调用例子](https://github.com/jendrikseipp/vulture#how-does-it-work)：置信度、范围和动态引用。
- [R16 Statsig Gate References](https://docs.statsig.com/api-reference/gates/list-gate-references)：只读引用接口及分页。
- [R17 Statsig Config History](https://docs.statsig.com/guides/config-history#entity-change-history)、[Permanent/Stale](https://docs.statsig.com/feature-flags/permanent-and-stale-gates)、[生命周期](https://docs.statsig.com/feature-flags/feature-flags-lifecycle)、[工具 Check responses](https://docs.statsig.com/integrations/mcp/tool-reference#check-responses)。
- [R18 OpenTelemetry sampling](https://opentelemetry.io/docs/concepts/sampling/)：采样决策、范围和 tail 条件。

# 构建、依赖与实际发布产物

改构建脚本、依赖、生成代码、包导出、注册、平台条件、缓存或 CI 发布时，沿“输入 → 构建 → 包 → 安装/加载 → 下游操作”核对。复用项目工具，分别取证构建、链接、加载和可操作结果。按项目实际工具版本核实缓存及产物语义。局部改动只查相关平台和路径。

## 构建输入与缓存

- **遗漏输入**：将构建实际读取的模板、header、schema、生成器、外部编译器和脚本，与依赖声明及执行 trace 对照。隔离环境改变输入，确认正确重建。Make `.d`、构建系统 action/query 和 sandbox 可帮助找依赖边，但只覆盖工具跟踪的输入范围 [B1][B2]。
- **缓存 key 漏掉环境**：检查 action 参数、编译 flag、工具链、PATH、平台和环境声明。改变已声明的环境或工具版本，核对 key、命中与产物。key 完整性和命中率是两件事 [B2][B3]。
- **构建期间输入变化**：检查构建前后源码和生成文件，确认编辑器、生成器或并行任务没有写同一目录。用固定输入快照重建并核对产物版本，避免混合输出进入共享缓存 [B2]。
- **配置缓存与输出缓存**：分别改变配置阶段输入和任务输入，核对配置图重建及任务重跑。Gradle 配置缓存命中不证明产物重新生成 [B3]。
- **Docker 缓存**：逐层检查 `COPY/ADD` 输入、`RUN` 的网络内容和 build secret。secret 内容变化不会使 Docker 缓存 key 失效，按实际刷新要求处理，不能凭再次 `build` 推断依赖已更新 [B4]。
- **CI 跨分支缓存**：检查精确 key、restore 前缀、lockfile、OS/架构、访问范围及恢复后的依赖校验。恢复旧或部分匹配缓存后真实解析和构建。缓存不是发布 artifact，认证材料不得进入他人可读缓存 [B5]。

## 依赖与安装内容

- **解析结果偏离声明**：检查 lockfile、包管理器版本、解析选项、peer/optional 依赖和平台条件，并查看实际依赖树。使用锁定安装入口检查漂移。`npm ci` 会拒绝 package 与锁文件不一致，复现时保留影响解析的 flag [B6]。
- **下游 feature/version 组合**：检查 Cargo 消费者合并启用的 feature，或 Go MVS 得出的 build list。在真实下游组合编译。上游默认配置通过不能证明下游组合有效 [B7][B8]。
- **开发安装掩盖漏打包**：比较源码、manifest 和 wheel/tarball/JAR 文件表及资源/原生库。构建实际包，在隔离环境普通安装，并从包外工作目录运行。Python editable 安装直接使用开发目录，不能证明普通安装完整 [B9]。
- **导出、别名与条件入口**：检查 Node `exports/imports`、ESM/CJS、types、平台条件、TS paths 和 bundler alias。从包外用目标运行时实际 import/require 并操作。类型检查、链接、加载覆盖不同层。涉及别名或间接使用时查[依赖发现](dependency-discovery-and-retirement.md) [B10]。
- **插件与运行时资源**：核对 entry points、SPI、资源查找、动态库路径、工作目录和包结构。从真实宿主枚举并首次调用插件，确认加载来源。开发路径、旧安装文件或系统库可能掩盖遗漏 [B9][B10]。
- **可复现性与来源差异**：检查时间戳、路径、locale、归档顺序、嵌入版本和生成来源。在隔离环境用同一输入构建，按项目要求比较 manifest/hash 并定位预期差异。源码提交与发布 tarball 来源不同时，核对生成和打包差异 [B1][B11]。

## CI 与发布结果

- **关键路径与矩阵**：从 CI 历史拆出 job/step 的等待、准备、依赖安装、测试、重试和 artifact 传递时间。优化关键路径时保留各平台、版本和 feature 的独立覆盖，并比较相同成功结果。
- **分片与并行**：改 shard 或并行度，核对用例是否遗漏/重复、fixture/端口/临时目录是否隔离，以及慢 shard 是否支配总耗时。并行度同时受 CPU、内存和外部服务容量影响。
- **artifact 多写者**：更改名称或上传方式时，核对 matrix 多写者、覆盖语义及最终发布者拿到的准确包。不同平台不得写同一不可变 artifact [B12]。
- **并发取消**：更改 concurrency group 或 cancel-in-progress 时，核对组范围及 pending/run 的取消语义，确保不会连带中断发布、迁移或证据保存 [B13]。
- **重跑与候选对应**：用构建系统命中/执行统计确认本轮是否实际运行。缓存 stdout/stderr 不代表本轮执行。核对最终包身份、安装/启动结果与本轮候选一致 [B2]。

## 一手依据

- [B1 Bazel hermeticity](https://bazel.build/basics/hermeticity)、[Make 自动依赖](https://www.gnu.org/software/make/manual/html_node/Automatic-Prerequisites.html)
- [B2 Bazel remote cache](https://bazel.build/remote/caching)
- [B3 Gradle build cache](https://docs.gradle.org/current/userguide/build_cache.html)、[configuration cache](https://docs.gradle.org/current/userguide/configuration_cache.html)
- [B4 Docker cache invalidation](https://docs.docker.com/build/cache/invalidation/)
- [B5 GitHub Actions dependency caching](https://docs.github.com/en/actions/reference/dependency-caching-reference)
- [B6 npm ci](https://docs.npmjs.com/cli/v10/commands/npm-ci)
- [B7 Cargo feature unification](https://doc.rust-lang.org/cargo/reference/features.html#feature-unification)、[B8 Go module MVS](https://go.dev/ref/mod#minimal-version-selection)
- [B9 pip 普通与 editable 安装](https://pip.pypa.io/en/stable/topics/local-project-installs/)
- [B10 Node 包入口](https://nodejs.org/api/packages.html)、[PyPA entry points](https://packaging.python.org/en/latest/specifications/entry-points/)
- [B11 SOURCE_DATE_EPOCH](https://reproducible-builds.org/docs/source-date-epoch/)
- [B12 upload-artifact 维护者说明](https://github.com/actions/upload-artifact#not-uploading-to-the-same-artifact)
- [B13 GitHub Actions concurrency](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency)

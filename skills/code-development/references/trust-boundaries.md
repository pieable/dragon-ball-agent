# 权限与信任边界

变更身份、资源操作、跨租户共享、不受信输入或外部连接时，沿真实入口记录主体、资源、动作、验证方、路由与副作用位置。优先复用项目已有的授权、解析和连接机制，并核对其实际版本与调用顺序。

## 身份、资源与缓存

**对象与属性授权**：从 URL、body、GraphQL、队列等来源追资源 ID 到最终读写处，覆盖批量、后台、CLI 和父子资源。用同角色跨租户换 ID、改父 ID，以及请求中注入 owner/tenant/角色等内部属性，检查实际记录、副作用和响应。登录成功或对象可编辑都不能证明资源及每项属性获准 [S1][S2]。

**数据库策略**：使用实际应用角色，按受影响的命令分别核对跨租户查询、新增、修改和删除的权限。检查最终记录与副作用，再核对 owner/BYPASSRLS、`USING`/`WITH CHECK` 及多策略组合。PostgreSQL owner 通常绕过 RLS，permissive 策略默认 OR 合并 [S3]。

**令牌与委托**：追踪“代谁行动”的身份来源和实际验证方，核对算法、issuer、audience、type、时效及取钥。用签名有效但 issuer/audience/type 错误的令牌验证接收方拒绝。`kid`、`jku`、`x5u` 也可能引入查询或网络边界 [S4]。

**缓存隔离与撤权**：列出应用、代理和 CDN 的 key、Vary、TTL、失效路径及身份/资源版本维度。A 先写入哨兵响应，B 再用同 URL 读取。交换主体顺序并在撤权后重放，核对实际 key、缓存头和响应 [S5]。

## 文件、网络与解释器

**文件和归档**：追名称到最终打开、创建或删除的对象，核对规范化、根约束、符号链接及检查后重开。隔离测试 `..`、相似前缀、根外链接、归档重复项和链接成员顺序，并观察最终落点及失败后的残留。按运行时版本核实目录句柄和解压过滤能力 [S6][S7]。

**出站请求**：记录 URL 校验器、解析器、DNS、代理、重定向、重试和最终 socket 目标。用本地模拟服务覆盖 userinfo、反斜杠、编码、IPv4/IPv6、允许域跳转到禁用地址及 DNS 变化。确认 Host/SNI/证书校验和最终目标符合业务允许范围 [S8]。

**解析与执行**：追不受信字节到对象构造、类型标签和执行钩子，用未知标签验证是否产生导入或副作用。按合同使用有边界的解析器 [S9]。区分 SQL 值、标识符和 shell 参数，检查最终执行 API。值参数化不适用于标识符，JSON 转义也不能代替 shell 参数化 [S10]。

**诊断数据**：沿异常、trace、重试和落盘路径检查凭证与业务秘密。用标记凭证及换行输入验证日志/APM/临时文件只保留必要关联信息，不复制认证材料或接受日志注入 [S11]。

用获准的隔离对象、测试账号和本地模拟目标观察实际读写与连接。框架版本、连接身份、中间件顺序和部署代理会改变边界。专项范围仍由实际任务与风险决定。

## 一手依据

- [S1 OWASP API1 对象级授权](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)。
- [S2 OWASP API3 属性级授权](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/)。
- [S3 PostgreSQL 行安全策略](https://www.postgresql.org/docs/18/ddl-rowsecurity.html)。
- [S4 RFC 8725 JWT 最佳实践](https://www.rfc-editor.org/rfc/rfc8725.html)、[RFC 8707 resource indicators](https://www.rfc-editor.org/rfc/rfc8707.html)：验证上下文与受众。
- [S5 RFC 9111 §§3.5、4.1](https://www.rfc-editor.org/rfc/rfc9111.html)：认证请求、共享缓存和 Vary。应用自有缓存的 key/失效检查是按同一隔离职责形成的工程综合。
- [S6 Go filepath.IsLocal](https://pkg.go.dev/path/filepath#IsLocal)、[os.Root](https://pkg.go.dev/os#Root)、[CWE-367](https://cwe.mitre.org/data/definitions/367.html)：词法路径、实际解析和 TOCTOU。
- [S7 Python tarfile 过滤器](https://docs.python.org/3/library/tarfile.html#tarfile-extraction-filter)：成员顺序、链接、过滤器及版本边界。
- [S8 OWASP SSRF 防护](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)、[WHATWG URL](https://url.spec.whatwg.org/#concept-basic-url-parser)：解析、重定向与连接目标。
- [S9 Python pickle](https://docs.python.org/3/library/pickle.html)、[PyYAML safe_load](https://pyyaml.org/wiki/PyYAMLDocumentation)：解析与对象构造能力。
- [S10 OWASP SQL 注入防护](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)、[命令注入防护](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)。
- [S11 OWASP 日志指导](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)：收集内容、排除秘密与日志注入。

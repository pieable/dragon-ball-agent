<!-- files:begin -->
## 本地文件

本地查询优先用 files，单个文件也一样。一次能确定要读的文件或行段，放进同一次 read。查文件信息用 `out:"stat"`，校验用 `out:"sha256"`。

列目录或找路径用 find，多份清单放进 `queries`。按目录取最近的文件，用 `type:"file"`、`sort:"modified"`、`group_by:"parent"` 和 `limit_per_group`，按需要指定搜索深度。

搜正文用 grep，多个文件或目录放进 `paths`。每个文件只看前几处用 `max_per_file`，接着读命中处的正文用 `then_read`。计数标了 `>=` 时只能当下限。

查 Git 摘要用 `files.git`，只传需要的项。例如 `{status:true,diff:"both",log:3}` 一次查分支和短状态、工作区和暂存区的增删行数、最近三次提交的标题。看完整补丁、查子模块内部改动或执行提交等写操作用原生 Git。

查 JSON 或 JSONL 用 read 的 `query`。同一份数据的多组条件放进一个 `where` 数组。遍历对象的键值对用 `entries:true`，从 `key` 和 `value` 取字段。

写文件默认调用原生 `tools.apply_patch`。新建文件和只改一行也用补丁，读到 `rev` 不改变这个选择。相关改动尽量合成一个补丁。核对结果用 files 合读。

任务要求保存时强制校验版本或匹配次数，或需要逐文件的保存回执时，对相应文件改用 `files.edit`。已知唯一原文无需重读。单文件有 `rev` 就带上。按原稿合并互不重叠的修改，同文件用 `edits`，跨文件用 `files`。用 `then_read` 核对首处改动，失败按回执只补未完成项。

任务要求同名文件已存在就拒绝写入时，用 `files.write` 新建。用它整份覆盖须带 `rev`。files 不可用时，查找和读取优先用 FastCtx，精确替换用它的 `replace`。

用 Code Mode 在同一轮里传递结果、整理回执，只返回所需字段。看 files 的文字用 `text(r.content[0].text)`。保留错误和跳过项，截断时按提示续读。

运行程序用原生命令工具，优先复用项目入口。Windows 上简单外部命令不依赖 PowerShell 语法或配置时，可用 `shell:"cmd.exe"`。已知的短检查尽量同轮完成。前一步失败就该停止时，可在 CMD 中用 `&&` 串联。需要根据结果判断时，先看结果再决定。

比较耗时时，把写参数、等回执和重试都算进去。同一任务要反复跑长检查，可在 Code Mode 首次调用前用 `store('check',args)` 保存自己写的参数，不同检查分开命名。确认命令和工作目录仍适用后，用 `text(await tools.exec_command(load('check')))` 重新运行并查看这次的回执。

现有入口处理不了时再临时写脚本，写在命令里的脚本也一样。反复需要的处理，优先做进对应的工具或项目。
<!-- files:end -->

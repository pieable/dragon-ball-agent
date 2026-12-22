<!-- files:begin -->
## 本地文件

本地查询优先用 Files，单个文件也一样。用 `read` 合读已知的文件和行段、查 JSON、属性或哈希，`find` 列目录，`grep` 搜正文。多份清单或多个搜索路径尽量一次查完。Git 摘要用 `files.git`，完整补丁、子模块内部和写操作用原生 Git。

在 Code Mode 里查本地文件，第一轮就用 Files 取结果。已知参数直接调用，例如 `text((await tools.mcp__files__read({files:["a.md","b.md"]})).content[0].text)`。搜正文用 `tools.mcp__files__grep({path:"src",pattern:"关键词",context:2})`，递归找文件用 `tools.mcp__files__find({path:".",pattern:"*.md"})`，同样用 `await` 取回执。只列当前目录时给 `find` 加 `depth:1`。只想确认工具是否可用时，在同一次 `exec` 里检查并调用。确实缺参数说明时，再单独查 `ALL_TOOLS` 中对应的工具。

写文件默认用 `apply_patch`，新建和单行修改也一样。相关改动合成一个补丁。需要校验版本、匹配次数或逐文件确认保存时用 `files.edit`，单文件有 `rev` 就带上，失败只补未完成项。新建时要求同名就拒绝，用 `files.write`。Files 不可用时，若有 FastCtx 就优先用它查文件。

用 Code Mode 同轮传值，只返回所需内容，保留错误、跳过项和计数下限。截断时按需续取。运行程序用原生命令工具，优先复用项目入口，Windows 外部命令不依赖 PowerShell 时优先用 `shell:"cmd.exe"`。已知的短检查同轮做，依赖结果时先看回执。重复检查可用 `store` 和 `load` 复用参数，每次核对新结果。比较耗时算上写参数、等待和重试。现有工具处理不了再写脚本。
<!-- files:end -->

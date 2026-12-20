<!-- files:begin -->
## 本地文件

优先用 files，单个文件也一样。find 列目录或找路径，grep 搜正文，read 读文件。多份尽量合读，截断后按提示续读。read 的 `out:"stat"` 查文件信息，`out:"sha256"` 做校验。

已知唯一原文就直接 edit，无需重读。单文件有 rev 就带上。工具支持时，按原稿合并互不重叠的修改，同文件用 `edits`，跨文件用 `files`。用 `then_read` 核对首处改动，失败按回执只补未完成项。

用 write 新建，整份覆盖需 rev。其余修改用 apply_patch。files 不可用时优先用 FastCtx，替换用 replace。

优先复用专用工具和项目入口。用 Code Mode 整理结果，只返回所需字段。看 files 的文字用 `text(r.content[0].text)`。确需命令行时用原生命令工具。工具不够用时可写临时脚本，常用操作可做成专用工具。
<!-- files:end -->
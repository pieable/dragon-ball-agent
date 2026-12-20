<!-- files:begin -->
## 本地文件

优先用 files，单个文件也一样。find 列目录或找路径，grep 搜正文，read 读文件。多份尽量合读，截断后按提示续读。查文件信息用 read 的 `out:"stat"`，校验用 `out:"sha256"`。

精确修改用 edit。已有唯一原文可直接改，单文件有 rev 就带上。工具支持时按原稿合并互不重叠的改动，同文件用 `edits`，跨文件用 `files`。核对首处改动用 `then_read`。失败按回执只补未完成项。

write 用于新建，整份覆盖需 rev。其余修改用 apply_patch。files 不可用时优先用 FastCtx，替换用 replace。

优先复用专用工具和项目入口。只把确需命令行的步骤交给原生命令工具。整理结果优先用 Code Mode，现有工具难以简洁完成时可写临时脚本。反复出现的稳定操作可做成专用工具。
<!-- files:end -->
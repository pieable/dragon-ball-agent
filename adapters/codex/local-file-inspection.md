<!-- files:begin -->
## 本地文件

本地文件操作优先用 files，单个文件也一样。列目录或找路径用 find，搜内容用 grep，读文件用 read。查文件信息用 read 的 `out:"stat"`，校验文件用 `out:"sha256"`。多份文件尽量合读，截断后按提示续读。

新建文件用 write，精确替换用 edit 并传 rev，其余修改用 apply_patch。files 不可用时优先用 FastCtx，替换用 replace。

混合任务只把需要命令行的步骤交给原生命令工具。例如，查源码用 files 的 grep，查仓库状态用 git status。

优先复用专用工具和项目已有入口。只需整理工具返回的结果时，优先在 Code Mode 里直接处理。现有工具难以简洁完成任务时，可以写临时脚本。反复出现且用途稳定的操作，考虑做成专用工具。
<!-- files:end -->
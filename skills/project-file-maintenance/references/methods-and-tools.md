# 文件管理的专业方法与工具

选型前先查项目已采用的工具、实际版本及本机适配；安装、迁移、外部存储、自动删除和历史重写各自遵守授权。下列来源按需选用，不要求全部引入项目。

## 按对象管理源文件、导出与预览

- [剑桥的文件组织、命名和版本指导](https://www.data.cam.ac.uk/organising-storing/file-organisation-naming-version-control)与[纽卡斯尔的数据组织实践](https://www.ncl.ac.uk/library/academics-and-researchers/lrs/rdm/working/organise/)：用简洁、有意义、一致且可查找的名称配合明确目录关系，按对象和工作内容命名以利接续；用版本信息区分候选，不依赖叠加“最终”“修订”。语言、字段和层级服从项目与工具，不照搬某个领域的字符禁用表或目录数量。
- [Kitsu 的资产管理](https://dev.kitsu.cloud/guides/asset-management)：按项目、资产或镜头、任务安排文件树，区分并关联同一成果的工作文件（可编辑源）、输出（运行资源）和审核预览；小项目用已有入口和版本记录即可，无需部署制作管理系统。
- [Noble 的计算项目实践](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1000424)与[Good enough practices](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005510)：按项目组织、记录计算与版本控制。实验记录服务于比较和重现，不把论文示例的目录名当作强制模板。

## 让生成工具管理产物

- [CMake presets 的 binaryDir](https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html#configure-preset)（区分构建输出）与[Bazel 输出布局](https://bazel.build/remote/output-directories#current-layout)（输出树与缓存）：先用已有配置控制生成位置，不手工改造工具内部目录。
- [Snakemake 的规则](https://snakemake.readthedocs.io/en/stable/snakefiles/rules.html)（依赖、临时输出与 shadow 工作区）：目录输出可能在重跑前删除，只能指向任务独占输出范围，不能把共享资料目录声明为可清理输出；shadow 部分模式会链接回原工作目录，生成器可能修改输入时须查清链接与实际写入范围并采用可隔离模式，不能只因有独立工作区就判定共享源受保护。
- [DVC 流水线](https://doc.dvc.org/user-guide/pipelines/defining-pipelines)记录输入、命令和输出，用于确有重复计算与大数据版本需求的项目。
- [Nextflow 的缓存与恢复](https://docs.seqera.io/nextflow/cache-and-resume/)同时依赖任务缓存和工作目录中的有效输出，保留元数据却删光输出不能直接恢复；流水线工具可能限制同一缓存或状态库的并发访问，采用前须核实。

## 多人协作和版本切换

- [Git worktree](https://git-scm.com/docs/git-worktree)共享 Git 对象库，各工作树有独立工作文件和索引，适合文本代码分支协作；但不自动保护不受 Git 管理的大素材，也不隔离配置中的绝对输出路径。
- [Perforce 的锁与独占打开](https://help.perforce.com/helix-core/server-apps/cmdref/current/Content/P4Guide/resolve.lock.exclusive.html)区分防他人提交的锁与防并行打开的 `+l`。不可合并二进制须明确单写入者；普通文字说明或仓库锁不能当作对所有外部应用写入的系统级保护。
- [Git update-ref](https://git-scm.com/docs/git-update-ref)提供“仅在旧值仍符合预期时更新”的现成例子。共享当前入口可借用该检查或由单一整合者负责，不要为普通文件项目自建事务服务；目录、文件组及多入口切换须按实际工具能力验证，单文件原子写入不等于整组原子发布。

## 保留、清理与占用核验

- [DVC gc](https://doc.dvc.org/command-reference/gc)按引用回收缓存，共享缓存须把相关项目纳入考虑。内容寻址降低相同内容的重复存储，但不能假设不同版本的大二进制都只保存差量；先确认现有 Git/LFS/DVC 管理范围，再决定恢复方案。
- [restic 的 forget 与 prune](https://restic.readthedocs.io/en/stable/060_forget.html)区分移除快照保留记录与实际回收存储。按用途保留检查点、验证可恢复后再回收；归档与回收站本身仍占空间。
- Windows [DU](https://learn.microsoft.com/en-us/sysinternals/downloads/du)查目录占用，[Handle](https://learn.microsoft.com/en-us/sysinternals/downloads/handle)查当前打开句柄。结合链接、硬链接和卷占用解释结果；没有句柄不证明未来任务、恢复或审核不再需要它。
- [树测试](https://www.nngroup.com/articles/tree-testing/)配合[指标解释](https://www.nngroup.com/articles/interpreting-tree-test-results/)（区分直接成功与绕路）用真实查找任务识别目录命名和入口问题，但不能代替打开文件和运行成果的验证。

来源核对日期：2026-11-06。工具行为和可用平台变化时查当前官方文档。

## Git 占用与恢复

**准备保存时**，用 `git status --short -- <路径>` 和 `git add --dry-run -- <路径>` 预览。对照实际输入检查遗漏，可用 `git check-ignore -v -- <文件>` 定位忽略规则。按文件清单估算大文件和整组产物的体积。暂存后再用 `git diff --cached --stat` 检查范围。只取消暂存或改写忽略规则，已经写入的对象仍可能占用磁盘。

**解释仓库为什么大时**，分别看工作目录、当前版本和本机 Git 数据。`git ls-tree -r -l HEAD` 列的是这一版每条路径的内容大小。`git count-objects -vH` 统计对象库中的散文件和压缩包。同一份内容可以在很多路径和版本中共用，两个数字相减算不出可清理量。另查归档、工具缓存、其他工作树及大文件存储。

**要保留正式版本时**，先记下承诺保留的分支、标签、提交及其目录树，另查各工作树的暂存区、未提交文件、引用日志和恢复中的工作。用 `git clone --no-local` 在空位置独立取回，再按原清单比对版本，核对远端跟踪分支，在取回的仓库里运行 `git fsck --full` 并打开成果。克隆能用，仍可能漏掉本机独有的输入和从未提交的底稿。

**要放弃旧稿时**，把已证实的副本、仅能从对象库找回的内容和来历不明的材料分开说明。核对授权覆盖哪一批、会失去什么。执行前重查清单与正在写入的任务，变化的部分单独核实。保留恢复途径，核实正式版本、各工作树和实际使用入口后，再按授权清掉对应副本。不要按文件名、日期或体积直接删除对象包。

## 大批移走后怎样复验

例如，评分程序先读取配置，到最后一组才按旧目录名拼出输入路径。文件扫描没搜出今天的路径，刚启动的评分也能正常运行。先让原流程完整跑完，核对它实际读到的文件，再将待清理项移到程序找不到的位置，重跑同一流程。两次运行期间换了输入，就重新建立可比较的结果。

复验失败时，找出缺的是现用输入、代表性样本还是可重建的中间文件。前两类恢复到读取程序能找到的位置，后一类从保留材料重建并验证。同步更正清单和分卷索引，避免同一个文件既列为原位保留又列为已迁走。遇到长路径、同名文件、链接或独立仓库，分别确认工具确实遍历到了它们。

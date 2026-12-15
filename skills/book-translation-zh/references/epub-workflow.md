# EPUB 成书与验收

## 选择处理路径

可重排 EPUB 优先保留原章节、资源与链接关系。源为 PDF、DOCX 或扫描件时，先判断能否可靠恢复阅读顺序，再决定重建可重排 EPUB 或保留原版面，不得把“能提取文字”当成“能还原书籍结构”。

Calibre 用于元数据读取、格式转换和生成检查用 PDF。工作需要直接编辑 EPUB 包时（即使同时还有翻译工作），可在工作副本中按需展开编辑，保持源文件不变。

## Calibre 的隔离目录

受限环境中运行 Calibre 前，须把临时目录和配置目录同时指向当前任务的可写工作目录；只设置临时目录仍可能因写入用户全局配置目录而失败。Windows PowerShell 示例：

```powershell
$env:CALIBRE_TEMP_DIR = (Resolve-Path 'work\book').Path
$env:CALIBRE_CONFIG_DIRECTORY = (Resolve-Path 'work\book\calibre-config').Path
$env:TEMP = $env:CALIBRE_TEMP_DIR
$env:TMP = $env:CALIBRE_TEMP_DIR
```

## 组装要求

- 封面使用原书资源，除非用户要求设计新封面。
- 生成语言、书名、作者、出版社或译本说明等正确元数据。
- EPUB 导航只列读者需要进入的内容，避免把封面或重复书名页误列为章节。
- 正文脚注保留正文到注释、注释回正文的双向链接。
- 图片、图题和正文引用保持邻接与对应，不按全书统一抽到末尾。
- CSS 使用可重排尺寸，避免为单一屏幕写死正文宽度和字号。

## 命令行验收

先运行 `scripts/validate_epub.ps1 -EpubPath <file>` 检查结构，再将最终 EPUB 转成临时 PDF，按本书实际结构抽查代表页（通常覆盖封面、书名页、目录、普通正文、最长标题、脚注、表格、图片和末页；不存在的结构不制造样例）。

命令行渲染用于发现截断、重叠和分页问题。最终 EPUB 仍按[整书翻译主文](../SKILL.md)在阅读器里验收。

结构校验、Calibre 成功转换和代表页视觉检查分别证明不同部分，不可互相替代；最终报告须说明每项检查实际覆盖了什么。

## 华东理工大学学位论文 LaTeX 模板

本项目提供华东理工大学学位论文写作模板，包含封面信息、摘要、目录、图表索引、缩略词表、符号表、正文、参考文献、致谢和学术成果等基本结构。

本模板基于 [liuqipei/ecust-template-latex](https://github.com/liuqipei/ecust-template-latex) 修改整理，修改者：Lujian。

### 使用方法

1. 修改 `main.tex` 中的论文信息。
2. 在 `chapters/` 中填写摘要、正文、致谢和学术成果。
3. 在 `reference/references.bib` 中维护参考文献。
4. 使用 XeLaTeX + BibTeX 编译。

### 文件说明

- `main.tex`：论文主文件。
- `ecust_thesis.cls`：模板类文件。
- `GBT7714-2005NLang.bst`：参考文献样式文件。
- `chapters/`：章节与前后置内容。
- `reference/`：BibTeX 参考文献文件。

如果对 LaTeX 还不熟悉，建议先阅读《一份（不太）简短的 LaTeX2e 介绍》。

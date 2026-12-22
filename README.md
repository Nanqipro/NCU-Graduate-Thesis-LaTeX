# 南昌大学专业学位硕士论文 LaTeX 模板

[预览示例论文（PDF）](main.pdf) · [主文件](main.tex) · [论文信息](info.tex) · [图表与公式示例](chapters/method.tex)

本模板面向南昌大学专业学位硕士研究生，依据《南昌大学研究生学位论文写作规范》（2025）和专业学位研究生论文 Word 范例调整排版。示例论文以灰度图像的分块均值计算为例，展示从封面、中英文摘要到正文、参考文献、附录和研究成果的完整结构。

> 本模板未经学校或学院审定。提交前，请按所在学院当届通知核对格式、签字和打印要求。

## 快速开始

在 GitHub 点击 **Code → Download ZIP** 并解压，或使用 Git 克隆仓库：

```bash
git clone https://github.com/Nanqipro/NCU-Graduate-Thesis-LaTeX.git
cd NCU-Graduate-Thesis-LaTeX
```

建议先编译一次示例，确认能生成 `main.pdf`，再替换论文内容。以下方式任选一种。

| 环境 | 操作 |
| --- | --- |
| Tectonic | 在仓库根目录运行 `tectonic main.tex`。首次编译可能需要联网下载宏包。 |
| TeX Live（完整版） | 在仓库根目录运行 `latexmk -xelatex main.tex`。 |
| Overleaf | 上传项目 ZIP，选择 `main.tex` 为主文件，编译器设为 **XeLaTeX**。 |

如需手动编译，按以下顺序运行，以生成参考文献并更新交叉引用：

```bash
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```

## 开始写作

| 要修改的内容 | 文件 | 操作 |
| --- | --- | --- |
| 封面与声明页 | [info.tex](info.tex) | 填写中英文题目、姓名、学号、学院、导师和日期。学位种类与领域按研究生系统填写。 |
| 中英文摘要 | [abstract.tex](chapters/abstract.tex) | 替换摘要和关键词。每种语言填写 3 至 5 个关键词，用英文逗号分隔。 |
| 正文 | [chapters/](chapters/) | 从 [绪论](chapters/introduction.tex)、[方法](chapters/method.tex) 和 [结论](chapters/conclusion.tex) 开始替换。 |
| 章节顺序 | [main.tex](main.tex) | 调整各章的引入顺序，按需启用符号表或移除附录。 |
| 参考文献 | [references.bib](references.bib) | 添加 BibTeX 条目，在正文中用 `\cite{gonzalez2017}` 这样的命令引用，文献按引用顺序编号。 |
| 致谢与成果 | [thanks.tex](chapters/thanks.tex)、[results.tex](chapters/results.tex) | 填写致谢正文和落款，研究成果页只列本人实际取得的相关成果。 |

### 新增一章

例如，在 `chapters/experiments.tex` 中写入：

```tex
\chapter{实验与分析}
\section{实验设置}
在这里介绍实验数据、评价指标和对照方法。
```

然后在 [main.tex](main.tex) 的方法章与结论章之间插入新文件：

```tex
\input{chapters/method}
\input{chapters/experiments}
\input{chapters/conclusion}
```

符号表默认关闭，取消 `\input{chapters/symbols}` 前的注释即可启用。附录默认开启，如无附录，请同时注释掉 `\appendix` 和 `\input{chapters/appendix}`。

## 常用排版设置

- **导师与保密信息**　在 [info.tex](info.tex) 中依次填写校内、校外导师，姓名后附职称，两位导师用英文逗号分隔。公开论文保留 `secret-level* = {}`。涉密论文按批准年限改用 `secret-level`，例如 `secret-level = {2}` 表示两年。
- **声明页**　模板默认填写信息表。需要手填时，将 `filldecauttable` 设为 `false`。
- **字体**　英文优先使用 Times New Roman，缺失时回退到 XITS。非 Windows 环境默认使用 Fandol 中文字体。若需使用宋体、黑体、楷体和仿宋，请先安装相应字体，再在 [info.tex](info.tex) 中启用 `cjk-font = windows`。
- **公式与图表**　公式默认左缩进两个汉字，编号靠右。若学院要求居中，可将主文件的文档类声明改为 `\documentclass[professional,ncu,newenv,centered-equations]{ncuthesis}`。图题置于图下，表题置于表上，三线表和来源标注见 [方法章](chapters/method.tex)。
- **书脊**　电子稿默认不生成书脊。纸本需要时，在主文件中取消 `\makespine` 的注释。题目包含复杂命令时可用 `\makespine[纯文本题目]`。

## 提交前检查

- [ ] 替换示例题目、学院、专业、图表、来源和参考文献，检查封面及声明页是否还有占位文字。
- [ ] 核对中文摘要和致谢篇幅，建议分别控制在 500 字以内。
- [ ] 确认摘要从大写罗马数字开始编号，正文从第 1 页开始，目录、图表和文献引用均已更新。
- [ ] 检查最终 PDF 的字体、分页和空白页，按学院要求完成签字与单双面打印。

## 项目来源与许可

本仓库基于 [Jin-bao/NCU-thesis v1.1f](https://github.com/Jin-bao/NCU-thesis) 修改，感谢原作者及贡献者。专业学位版的封面与授权书见 [professional-front.def](resources/professional-front.def)，正文样式见 [professional.clo](resources/professional.clo)。

[专业学位示例](demo-professional.tex) 直接引用本仓库的 `main.tex`。仓库也保留了上游的 [学术型研究生示例](demo-academic.tex) 和 [本科生示例](demo-bachelor.tex)，其用法可参考 [上游使用指南](https://github.com/Jin-bao/NCU-thesis/releases/download/v1.1f/NCU-thesis-guide.pdf)。本页的配置说明针对专业学位硕士版。

本项目沿用 [LaTeX Project Public License 1.3c 或更高版本](LICENSE)。

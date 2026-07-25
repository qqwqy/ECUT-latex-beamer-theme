# ECUT LaTeX Beamer Theme

[![Version](https://img.shields.io/badge/version-v2.1-9E1B22)](beamerthemeecut.sty)

一套以东华理工大学（East China University of Technology，ECUT）视觉元素为基础制作的非官方 LaTeX Beamer 模板，适用于课程汇报、学术报告、组会分享、项目答辩和毕业答辩。

模板采用 16:9 宽屏比例，以东华理工大学红色为主色调，包含校园建筑封面、黑白建筑章节页、正文淡化校徽背景、顶部章节导航栏和统一页脚。

> 本项目为个人制作的非官方模板，不代表东华理工大学官方视觉规范。校名、校徽及相关视觉素材的使用请遵守学校有关规定。

## 版本更新

### v2.1（2026-07-24）

- 优化封面排版：扩大标题与副标题可用宽度，并为标题、作者、单位和日期增加阴影层；
- 优化章节过渡页：章节编号与标题改为上下排列，提升信息层级与长标题适配能力；
- 新增目录项样式，使章节与子章节在目录页中更清晰；
- 页脚学校名称改为读取 `\insertshortinstitute`，便于复用和自定义；
- 调整章节标题字号，并补充二级列表项目符号样式；
- 清理未使用的颜色定义与冗余代码；
- 示例文稿改为通用公开内容，不包含真实个人信息、科研课题或实验数据。

## 模板预览

仓库内提供已经编译好的示例文件：

- [查看完整示例 PDF](main.pdf)
- 示例源文件：[main.tex](main.tex)
- 主题文件：[beamerthemeecut.sty](beamerthemeecut.sty)

示例 PDF 包含以下页面：

1. 红色校园建筑封面；
2. 带淡化校徽背景的目录页；
3. 自动生成的章节过渡页；
4. 带顶部章节导航栏的正文页；
5. 图文、表格、公式和区块示例；
6. 红色结束页。

## 主要特性

- 16:9 宽屏 Beamer 页面；
- 以 ECUT 红色为核心的完整配色体系；
- 校园建筑照片与红色几何元素组合的封面；
- 黑白校园建筑线稿章节页；
- 纯白正文背景，校徽固定在中央偏右位置；
- 正文背景采用单页 PDF，减少重复绘制并提高编译稳定性；
- 小型顶部章节导航栏，当前章节使用红底白字突出显示；
- 自动生成章节过渡页；
- 统一的标题线、页脚、页码和页面进度条；
- 适配中文 XeLaTeX 编译；
- 主题代码集中在一个 `beamerthemeecut.sty` 文件中，便于复制和修改。

## 文件结构

```text
ECUT-latex-beamer-theme/
├── beamerthemeecut.sty          # ECUT Beamer 主题
├── main.tex                     # 示例文档与使用入口
├── main.pdf                     # 编译后的示例
├── README.md                    # 项目说明
└── resources/
    ├── ECUTtitle-red.png        # 封面红色校园背景
    ├── ECUTcontent-bg.pdf       # 纯白正文背景与淡化校徽
    ├── ECUTbuilding-sketch.png  # 黑白校园建筑线稿
    ├── ECUTlogo-red.png         # 红色校徽校名组合
    ├── ECUTlogo-white.png       # 白色校徽校名组合
    └── ECUTcampus-photo.jpg     # 示例页校园照片
```

## 环境要求

推荐使用 XeLaTeX 编译。模板依赖以下常见宏包：

- `beamer`
- `ctex`
- `fontspec`
- `tikz`
- `graphicx`
- `amsmath`
- `amssymb`

示例文档还使用：

- `booktabs`

推荐 LaTeX 环境：

- Windows：MiKTeX 或 TeX Live；
- macOS：MacTeX；
- Linux：TeX Live。

模板默认字体为：

```tex
\setsansfont{Arial}
\setCJKmainfont{Microsoft YaHei}
\setCJKsansfont{Microsoft YaHei}
```

Windows 通常自带 Arial 和 Microsoft YaHei。macOS 或 Linux 如果没有这些字体，请在 `beamerthemeecut.sty` 中替换为本机已安装的字体，例如 Noto Sans 和 Noto Sans CJK SC。

## 下载项目

使用 Git 克隆：

```bash
git clone https://github.com/qqwqy/ECUT-latex-beamer-theme.git
cd ECUT-latex-beamer-theme
```

也可以在 GitHub 页面选择 **Code → Download ZIP**。

## 编译方法

在项目根目录执行两次 XeLaTeX：

```bash
xelatex main.tex
xelatex main.tex
```

需要编译两次，是为了正确生成目录、章节导航、总页数和内部跳转信息。

如果安装了 `latexmk`，也可以使用：

```bash
latexmk -xelatex main.tex
```

编译时请保持以下相对路径不变：

```text
main.tex
beamerthemeecut.sty
resources/
```

## 快速使用

### 1. 设置文档类型

推荐在 `main.tex` 开头使用：

```tex
\documentclass[UTF8,aspectratio=169,11pt]{beamer}
\usetheme{ecut}
```

### 2. 设置封面信息

```tex
\title[短标题]{东华理工大学 Beamer 模板}
\subtitle{汇报副标题}
\author[姓名]{汇报人：姓名}
\institute[ECUT]{东华理工大学}
\date{\today}
```

方括号中的短标题会显示在正文页脚中。

### 3. 插入封面

在 `\begin{document}` 后调用：

```tex
\ecuttitleframe
```

完整示例：

```tex
\begin{document}

\ecuttitleframe

\begin{frame}[plain]{目录}
  \tableofcontents
\end{frame}
```

### 4. 创建章节与内容页

```tex
\section{研究背景}

\begin{frame}{研究背景}{可选副标题}
  \begin{itemize}
    \item 第一项内容
    \item 第二项内容
  \end{itemize}
\end{frame}
```

每次使用 `\section{...}` 时，模板会自动插入章节过渡页，并更新正文页顶部导航栏。

### 5. 插入结束页

```tex
\ecutthanks
```

也可以自定义结束语：

```tex
\ecutthanks[敬请批评指正！]
```

## 顶部章节导航栏

顶部导航栏的代码位于 `beamerthemeecut.sty` 中：

```tex
\newcommand{\ecutsectionnavigation}{...}
\setbeamertemplate{headline}{...}
```

当前章节使用红底白字显示，其他章节使用灰色文字。章节名称同时带有 PDF 内部跳转链接。

导航栏高度由以下参数控制：

```tex
ht=2.45ex,dp=.85ex
```

导航文字大小由以下命令控制：

```tex
\tiny
```

如果希望文字略大，可以改为：

```tex
\scriptsize
```

导航栏左右边距及可用宽度由以下代码控制：

```tex
\hspace*{.035\paperwidth}
\hbox to .93\paperwidth{\hfil\ecutsectionnavigation\hfil}
```

当前版本只显示章节名称，不显示“当前章节编号/总章节数”。

## 修改主题颜色

主题颜色集中定义在 `beamerthemeecut.sty` 中：

```tex
\definecolor{ecutred}{HTML}{9E1B22}
\definecolor{ecutdeepred}{HTML}{72151A}
\definecolor{ecutwarmred}{HTML}{C63A3F}
\definecolor{ecutmist}{HTML}{F1ECE8}
\definecolor{ecutgray}{HTML}{6F6865}
\definecolor{ecutcharcoal}{HTML}{292625}
```

修改十六进制颜色值即可调整标题、导航栏、区块和页脚配色。

## 修改正文背景

正文页和目录页使用：

```text
resources/ECUTcontent-bg.pdf
```

该文件是 16:9 单页 PDF，当前设计为纯白背景，并将低透明度校徽固定在中央偏右位置。

背景加载代码位于 `beamerthemeecut.sty`：

```tex
\setbeamertemplate{background canvas}{%
  \includegraphics[
    width=\paperwidth,
    height=\paperheight
  ]{ECUTcontent-bg.pdf}%
}
```

如果需要替换背景，请保持文件名和 16:9 比例不变，或者同步修改上述文件名。

## 修改封面与章节页

封面背景文件：

```text
resources/ECUTtitle-red.png
```

封面布局由以下命令控制：

```tex
\newcommand{\ecuttitleframe}{...}
```

章节页建筑线稿：

```text
resources/ECUTbuilding-sketch.png
```

章节页布局由以下命令控制：

```tex
\newcommand{\ecutsectionframe}{...}
```

模板使用 `(0,0)` 到 `(1,1)` 的整页归一化坐标，避免 Beamer 页边距造成图片和文字错位。

## 常用内容组件

### 普通区块

```tex
\begin{block}{标题}
  区块内容。
\end{block}
```

### 示例区块

```tex
\begin{exampleblock}{示例}
  示例内容。
\end{exampleblock}
```

### 强调区块

```tex
\begin{alertblock}{注意}
  重点内容。
\end{alertblock}
```

### 两栏布局

```tex
\begin{columns}[T,onlytextwidth]
  \begin{column}{0.48\textwidth}
    左侧内容
  \end{column}
  \begin{column}{0.48\textwidth}
    右侧内容
  \end{column}
\end{columns}
```

## 常见问题

### 找不到中文字体

如果出现 `fontspec` 或 `xeCJK` 字体错误，请修改：

```tex
\setCJKmainfont{Microsoft YaHei}
\setCJKsansfont{Microsoft YaHei}
```

将字体名称替换为操作系统中实际安装的中文字体。

### 找不到背景或校徽文件

请从项目根目录编译，并确认 `resources/` 文件夹与 `main.tex` 位于同一级目录。

### 目录或导航栏不完整

连续运行两次 XeLaTeX：

```bash
xelatex main.tex
xelatex main.tex
```

### `main.pdf` 无法覆盖

Windows 下如果 PDF 正在阅读器中打开，编译程序可能无法覆盖它。关闭 PDF 阅读器中的 `main.pdf` 后重新编译即可。

### 章节名称太长

顶部导航栏适合简短的章节名称。建议将章节标题控制在 2 至 6 个汉字，详细说明放在页面标题中。

## 使用建议

- 每页尽量只表达一个核心结论；
- 页面标题尽量控制在一行；
- 章节名称保持简短，避免顶部导航栏过于拥挤；
- 正文优先使用图表、公式和关键词，减少大段文字；
- 红色主要用于标题和强调，不建议大面积用于正文底色；
- 图片统一放入 `resources/` 或自建图片目录。

## 贡献

欢迎通过 Issue 或 Pull Request 提交：

- 排版问题；
- 跨平台字体兼容改进；
- 新的页面组件；
- 更高质量的校园素材；
- 使用文档和示例改进。

提交修改前建议确认：

```bash
xelatex main.tex
xelatex main.tex
```

并检查生成的 `main.pdf` 是否存在文字裁切、图片错位或导航栏溢出。

## 许可与素材说明

本仓库目前未附带独立的开源许可证。代码和素材在复制、修改、再发布或用于商业场景前，请先确认相关使用权限。

东华理工大学校名、校徽及相关标识的权利归其合法权利人所有。本项目中的学校视觉元素仅用于模板展示与学习交流。

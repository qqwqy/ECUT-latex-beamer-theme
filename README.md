# 东华理工大学 Beamer 主题

编译入口为 `main.tex`，主题文件为 `beamerthemeecut.sty`。

## 编译

推荐使用 XeLaTeX：

```powershell
xelatex main.tex
xelatex main.tex
```

## 主要文件

- `beamerthemeecut.sty`：东华理工大学红色主题、封面、章节页、正文页眉页脚。
- `resources/ECUTtitle-red.png`：新制作的红色校园封面背景。
- `resources/ECUTcontent-bg.pdf`：正文与目录页使用的高质量 16:9 固定背景，校徽已置于中央偏右。
- `resources/ECUTbuilding-sketch.png`：新制作的黑白校园建筑线稿。
- `resources/ECUTlogo-red.png`：透明底红色校徽校名组合。
- `resources/ECUTlogo-white.png`：透明底白色校徽校名组合。
- `resources/ECUTcampus-photo.jpg`：示例页使用的校园照片。

## 使用

在 Beamer 文档中加载：

```tex
\usetheme{ecut}
```

在 `\begin{document}` 后插入封面：

```tex
\ecuttitleframe
```

结束页可直接调用：

```tex
\ecutthanks[谢谢！]
```

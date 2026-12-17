---
layout: post
title: "南昌航空大学本科生毕业设计相关文件 LaTeX 模板"
description: "南昌航空大学本科毕业设计全套 LaTeX 模板（任务书、开题报告、毕业论文、进度登记表）的介绍、编译方式与下载链接。"
date: 2023-01-15
kind: tech
tags: [LaTeX, Thesis, NCHU]
giscus_comments: true
author: Arnold
toc:
  sidebar: right
---

此文是对南昌航空大学本科生毕业设计相关文件 LaTeX 模板的介绍、使用方法和链接。

## 介绍

众所周知，Word 文档的痛苦程度是随着页数的增加而指数上升的，在使用过程中很容易出现格式错误，而且难以排查。而 LaTeX 的优势在于，文档的格式是由代码控制的，因此在编写过程中可以很方便地检查和修改格式，也可以稳定导出用于打印的 PDF。

为了方便南昌航空大学本科生毕业设计相关文件的编写，减少重复劳动，我编写了四个 LaTeX 模板，包含任务书、开题报告、毕业论文（含原创性声明）和进度登记表四个部分。

各文档预览：
![任务书预览](/assets/img/post/2023/01/15/mission.png){: style="max-width: 100%; height: auto;" }
![开题报告预览](/assets/img/post/2023/01/15/Pr.png){: style="max-width: 100%; height: auto;" }
![毕业论文预览](/assets/img/post/2023/01/15/thesis.png){: style="max-width: 100%; height: auto;" }
![进度登记表预览](/assets/img/post/2023/01/15/records.png){: style="max-width: 100%; height: auto;" }

## 使用方法

有两种方式进行编辑和编译：

- Overleaf 在线编译（推荐）
- 本地编译

### Overleaf 在线编译

Overleaf 是一个方便的网页版在线 LaTeX 编辑器。

![Overleaf 编译器设置](/assets/img/post/2023/01/15/overleaf_menu.png){: style="max-width: 100%; height: auto;" }

1. 在项目 GitHub 界面，选择 Download ZIP
2. 在 Overleaf 页面点击 New Project → Upload Project，上传第 1 步下载的 zip 文件
3. 点击左上角的 Menu 按钮，设置 Compiler 类型为 XeLaTeX，然后点击 Recompile，即可查看编译好的页面

### 本地编译

本地编译需要安装 TeX 发行版软件，例如 TeX Live、MacTeX 或 MiKTeX。

**注意**：系统需要安装宋体（SimSun）、楷体（SimKai）、黑体（SimHei）以及 Times New Roman 英文字体，**请不要使用过时的 CTeX 套装**。

- **Windows**：TeX Live 或 MiKTeX
- **macOS**：MacTeX 或 MiKTeX
- **Linux**：TeX Live

#### 配置 VSCode + LaTeX Workshop

1. 在 VSCode 左侧插件栏搜索并安装 LaTeX Workshop
2. 下载或克隆本模板，用 VSCode 打开项目文件夹
3. 打开 `main.tex`，点击左下角 `TeX` 图标，选择 `Build LaTeX Project`
4. 选择 `Recipe: latexmk (xelatex)`，使用 xelatex 编译
5. 若使用 MiKTeX，首次编译会自动提示安装缺少的宏包；编译完成后选择 `View LaTeX PDF` 即可预览

## 各模板链接

- 任务书：[arnold117/NCHU_Bachelor_Mission_Statement_Template](https://github.com/arnold117/NCHU_Bachelor_Mission_Statement_Template)
- 开题报告：[arnold117/NCHU_Bachelor_Proposal_Report_Template](https://github.com/arnold117/NCHU_Bachelor_Proposal_Report_Template)
- 毕业论文（含原创性声明）：[arnold117/NCHU_Bachelor_Thesis_Template](https://github.com/arnold117/NCHU_Bachelor_Thesis_Template)
- 进度登记表：[arnold117/NCHU_Bachelor_Work_Records_Template](https://github.com/arnold117/NCHU_Bachelor_Work_Records_Template)

## 引用说明

上述模板均可免费使用，在使用时欢迎在参考文献中引用：

### 任务书

```bibtex
@article{zhou7538093,
  author = {Zhou, Yanuo},
  title = {NCHU Bachelor Mission Statement Template},
  year = {2023},
  publisher = {Zenodo},
  doi = {10.5281/zenodo.7538093},
  month = {Jan}
}
```

Zhou, Yanuo. (2023). NCHU Bachelor Mission Statement Template. Zenodo. https://doi.org/10.5281/zenodo.7538093

### 开题报告

```bibtex
@article{zhou7538095,
  author = {Zhou, Yanuo},
  title = {NCHU Bachelor Proposal Report Template},
  year = {2023},
  publisher = {Zenodo},
  doi = {10.5281/zenodo.7538095},
  month = {Jan}
}
```

Zhou, Yanuo. (2023). NCHU Bachelor Proposal Report Template. Zenodo. https://doi.org/10.5281/zenodo.7538095

### 毕业论文

```bibtex
@article{zhou7538087,
  author = {Zhou, Yanuo},
  title = {NCHU Bachelor Thesis Template},
  year = {2023},
  publisher = {Zenodo},
  doi = {10.5281/zenodo.7538087},
  month = {Jan}
}
```

Zhou, Yanuo. (2023). NCHU Bachelor Thesis Template. Zenodo. https://doi.org/10.5281/zenodo.7538087

### 进度登记表

```bibtex
@article{zhou7538089,
  author = {Zhou, Yanuo},
  title = {NCHU Bachelor Work Records Template},
  year = {2023},
  publisher = {Zenodo},
  doi = {10.5281/zenodo.7538089},
  month = {Jan}
}
```

Zhou, Yanuo. (2023). NCHU Bachelor Work Records Template. Zenodo. https://doi.org/10.5281/zenodo.7538089

也欢迎在致谢中注明模板作者：[arnold117](https://arnold117.github.io/)。

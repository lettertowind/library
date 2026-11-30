---
term: Jupyter Notebook
aliases: [Jupyter, Notebook, IPython Notebook]
kind: tool
domain: 计算机/工具/开发环境
tags: [概念/tool, 领域/计算机]
stage: "P8 · 2.6 Jupyter notebooks"
order: 8
created: 2026-11-30
updated: 2026-11-30
---

# Jupyter Notebook

> 别名：Jupyter、Notebook、IPython Notebook

**以单元格为单位混合编写代码、运行结果与说明文字的交互式编程环境。**

## 解释

每个代码单元可单独执行并立即看到输出，代码、图表和 Markdown 讲解能放在同一文档里。吴恩达在课程中用它演示机器学习实现，因为适合边写边看、边讲边试。

## 有什么用

- 机器学习实验与算法演示
- 数据探索、清洗与可视化
- 教学讲义与实验报告

## 关键要点

- 代码、输出、Markdown 文本混排在同一个文档中
- 单元格可单独重复执行，便于快速试错
- 内核保存变量状态，执行顺序会影响最终结果
- .ipynb 文件本质是记录单元格与输出的 JSON

## 边界与易混淆

不适合生产部署与大型工程：隐藏的状态依赖容易导致“重启内核后结果不可复现”。

## 关联

- [[机器学习]] — 组合使用

## 自测

为什么 Notebook 里“代码从上到下看是对的”却可能跑出错误结果？::因为单元格可乱序重复执行，内核中的变量状态未必与文档顺序一致，需要重启内核重跑验证。


### 补充 · 2026-11-30

Jupyter Notebook 把代码、说明文字和运行输出放在同一个页面里，可以一小块一小块地执行并立刻看到结果，因此特别适合试验和探索。机器学习与数据科学从业者常把它当作默认的编码与实验工具。

- 课程用的是真实工具，与公司开发者日常使用的一致，并非简化教学环境
- 页面由若干 cell 组成，分 Markdown cell 与 Code cell 两类
- Shift+Enter 可运行代码 cell，或把文本 cell 切回排版显示
为什么课程强调所用 Notebook 不是“简化教学环境”？::因为它就是业界真实在用的工具，学会的操作可以直接迁移到实际工作。
如果一个 Notebook 里有多个代码 cell，只运行最后一个，前面 cell 定义的变量还能用吗？::不能，除非前面 cell 已在本会话中运行过；cell 之间有共享的执行状态。
- 出处：[(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p08 2.6 Jupyter notebooks](https://www.bilibili.com/video/BV1Pa411X76s?p=8) · 2026-11-30

Jupyter Notebook 是机器学习与数据科学实践者最常用的实验环境之一。它把可执行代码、说明文本和运行结果放进同一份文档，按单元格（cell）逐块运行，适合边看边试、边改边验证。课程使用的就是开发者日常用的同一套环境，不是专门做的教学简化版。

- 直接在网页浏览器中使用，无需本地安装配置
- 课程环境与许多公司开发者日常使用的是同一个工具
- 代码、Markdown 文本与运行输出混排在同一文档
为什么说课程里的 Notebook 不是「教学简化版」？::它与许多公司开发者当前使用的是同一个工具、同一套 Jupyter Notebook 环境。
在 Notebook 里改了一个变量的值，想立刻看到结果变化，怎么做？::修改该 Code Cell 后重新按 Shift+Enter 运行，观察新的输出。
- 出处：[(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p08 2.6 Jupyter notebooks](https://www.bilibili.com/video/BV1Pa411X76s?p=8) · 2026-11-30

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p07 2.5 无监督学习-part-2](https://www.bilibili.com/video/BV1Pa411X76s?p=7) · 2026-11-30

---
term: Jupyter Notebook
aliases: [Jupyter, Notebook, IPython Notebook]
kind: tool
domain: 计算机/工具/开发环境
tags: [概念/tool, 领域/计算机]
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

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p07 2.5 无监督学习-part-2](https://www.bilibili.com/video/BV1Pa411X76s?p=7) · 2026-11-30

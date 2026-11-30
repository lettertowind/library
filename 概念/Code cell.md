---
term: Code cell
aliases: [代码单元格, 代码块 cell]
kind: concept
domain: 计算机/工具/开发环境
tags: [概念/concept, 领域/计算机]
stage: "P8 · 2.6 Jupyter notebooks"
order: 8
created: 2026-11-30
updated: 2026-11-30
---

# Code cell

> 别名：代码单元格、代码块 cell

**装可执行代码的单元格，运行后在下方显示输出。**

## 解释

Code cell 里写 Python 代码，按 Shift+Enter 执行，输出直接显示在该 cell 下方。课程实验通常已把代码写好，学习者可直接运行、修改、再运行，观察结果如何变化。

## 有什么用

- 运行课程提供的示例代码
- 修改参数后立刻看结果
- 逐步验证一段逻辑是否正确

## 关键要点

- 运行结果紧跟在 cell 下方，图文输出均可
- 课程实验一般已预填代码，无需从零编写
- 改完代码重跑同一 cell 即可对比前后结果
- 按从上到下顺序运行，才能保证依赖的变量已存在

## 边界与易混淆

单独运行某个 cell 时，如果它依赖前面 cell 的变量而未先运行前者，会直接报错。

## 关联

- [[Markdown cell]] — 对比项
- [[Shift+Enter（运行单元格）]] — 组合使用
- [[Cell（单元格）]] — 上位概念

## 自测

为什么课程建议“先运行、看输出，再改代码重跑”？::先建立对正常输出的直觉，改动后的差异才有参照，能反推出每个改动的作用。


### 补充 · 2026-11-30

Code Cell 是 Notebook 里真正执行的部分，外观上与 Markdown Cell 明显不同。选中它并按 Shift+Enter 即执行代码并显示结果。课程实验中要观察代码行为、修改代码验证想法，都是通过 Code Cell 完成。

- 存放可执行代码，运行后输出直接显示在单元格下方
- 选中后按 Shift+Enter 运行
- 外观与 Markdown Cell 明显不同，便于区分
如何运行一个 Code Cell 并看到结果？::选中该单元格后按 Shift+Enter，输出显示在单元格下方。
为什么建议运行前先读一遍代码？::先读并预测输出，再对照实际结果，才能发现自己理解上的偏差。
- 出处：[(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p08 2.6 Jupyter notebooks](https://www.bilibili.com/video/BV1Pa411X76s?p=8) · 2026-11-30

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p08 2.6 Jupyter notebooks](https://www.bilibili.com/video/BV1Pa411X76s?p=8) · 2026-11-30

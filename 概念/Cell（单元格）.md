---
term: Cell（单元格）
aliases: [cell, 单元格, Notebook 块]
kind: concept
domain: 计算机/工具/开发环境
tags: [概念/concept, 领域/计算机]
stage: "P8 · 2.6 Jupyter notebooks"
order: 8
created: 2026-11-30
updated: 2026-11-30
---

# Cell（单元格）

> 别名：cell、单元格、Notebook 块

**Notebook 里可单独编辑或运行的块，分为文本块与代码块两类。**

## 解释

Cell 是 Jupyter Notebook 的基本组织单位，每个 cell 独立编辑、独立执行，输出显示在它自己下方。按内容分为 Markdown cell（说明文字）和 Code cell（可执行代码），两者可以混排。

## 有什么用

- 把长代码拆成可分段验证的小块
- 在代码旁写解释文字
- 只重跑修改过的那一小段

## 关键要点

- 每个 cell 独立执行，输出紧跟在 cell 下方
- 类型决定它是文本还是代码，两类可交替排布
- 通常从上到下逐个运行，便于分段理解
- 修改后重跑同一 cell 即可看到结果变化

## 边界与易混淆

cell 之间共享同一运行时状态，跳着运行或顺序错乱会导致结果与预期不符。

## 关联

- [[Jupyter Notebook]] — 上位概念
- [[Markdown cell]] — 下位概念
- [[Code cell]] — 下位概念

## 自测

同一 Notebook 中，两个代码 cell 的执行顺序会影响结果吗？::会，它们共享变量状态，先跑哪个决定后续 cell 看到的是什么值。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p08 2.6 Jupyter notebooks](https://www.bilibili.com/video/BV1Pa411X76s?p=8) · 2026-11-30

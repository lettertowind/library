---
term: Shift+Enter（运行单元格）
aliases: [Shift+Enter, 运行快捷键, 执行单元格]
kind: method
domain: 计算机/工具/开发环境
tags: [概念/method, 领域/计算机]
stage: "P8 · 2.6 Jupyter notebooks"
order: 8
created: 2026-11-30
updated: 2026-11-30
---

# Shift+Enter（运行单元格）

> 别名：Shift+Enter、运行快捷键、执行单元格

**在 Notebook 中执行当前单元格的快捷键，代码执行，文本渲染。**

## 解释

Shift+Enter 是 Jupyter Notebook 最核心的操作：在 Code cell 上执行代码并显示输出，在 Markdown cell 上则结束编辑、渲染成排版文本。执行后焦点通常自动移到下一个 cell，方便连续逐个运行。

## 有什么用

- 逐个 cell 往下运行完整实验
- 快速验证某段改动
- 把编辑中的文本块切换为阅读视图

## 关键要点

- 只作用于当前选中的 cell，不会运行整篇笔记本
- 在 Code cell 上等于运行，在 Markdown cell 上等于渲染
- 运行完自动跳到下一个 cell，便于顺序推进
- 结果依赖前面的 cell 已按顺序执行过

## 边界与易混淆

不是“运行全部”；需要按序从头跑完时，要用整篇运行的方式而不是反复按它。

## 关联

- [[Code cell]] — 组合使用
- [[Markdown cell]] — 组合使用

## 自测

在 Code cell 上按 Shift+Enter 后页面报错，第一步应先怀疑什么？::先怀疑前面依赖的 cell 没有运行，导致变量未定义，而不是代码本身写错。


### 补充 · 2026-11-30

Shift+Enter 是 Notebook 里最高频的操作。对 Code Cell，它执行代码并显示输出；对处于编辑状态的 Markdown Cell，它结束编辑并恢复渲染后的文本显示。同一个键承担两种语义，取决于当前单元格的类型和状态。

- 对 Code Cell：执行代码并输出结果
- 对编辑中的 Markdown Cell：恢复渲染显示
- 学习建议：先读代码、预测输出，再按下去对照
光标停在 Markdown Cell 的编辑状态时按 Shift+Enter 会发生什么？::结束编辑，把原始格式标记转换回渲染后的文本显示。
为什么「先预测输出再按 Shift+Enter」比直接运行更有学习效果？::预测与实际结果的差异会暴露理解漏洞，直接运行只是看到结果而没有对照。
- 出处：[(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p08 2.6 Jupyter notebooks](https://www.bilibili.com/video/BV1Pa411X76s?p=8) · 2026-11-30

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p08 2.6 Jupyter notebooks](https://www.bilibili.com/video/BV1Pa411X76s?p=8) · 2026-11-30

---
term: Shift+Enter（运行单元格）
aliases: [Shift+Enter, 运行快捷键, 执行单元格]
kind: method
domain: 计算机/工具/开发环境
tags: [概念/method, 领域/计算机]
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

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p08 2.6 Jupyter notebooks](https://www.bilibili.com/video/BV1Pa411X76s?p=8) · 2026-11-30

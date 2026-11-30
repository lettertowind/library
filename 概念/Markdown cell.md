---
term: Markdown cell
aliases: [Markdown 单元格, 文本单元格]
kind: concept
domain: 计算机/工具/开发环境
tags: [概念/concept, 领域/计算机]
stage: "P8 · 2.6 Jupyter notebooks"
order: 8
created: 2026-11-30
updated: 2026-11-30
---

# Markdown cell

> 别名：Markdown 单元格、文本单元格

**存放说明文字的单元格，渲染成排版文本而不执行。**

## 解释

Markdown cell 用 Markdown 语法写标题、列表、说明，用来解释相邻代码在做什么。双击可进入编辑态改字，按 Shift+Enter 从编辑态切回正常排版显示，不会产生代码输出。

## 有什么用

- 给代码写注释性说明
- 整理实验步骤与结论
- 把笔记与代码放在同一页面

## 关键要点

- 内容是文本，不会有执行输出
- Shift+Enter 的作用是渲染显示，而非运行代码
- 文字可随时编辑，改完重新渲染即可
- 适合承载步骤说明、结论与观察记录

## 边界与易混淆

易与 Code cell 混淆：它不能执行任何逻辑，也不能定义变量。

## 关联

- [[Code cell]] — 对比项
- [[Cell（单元格）]] — 上位概念

## 自测

在 Markdown cell 上按 Shift+Enter 和按住 Enter 换行有什么区别？::Shift+Enter 是结束编辑并渲染成排版文本；单纯换行只是继续写文字。


### 补充 · 2026-11-30

Markdown Cell 基本就是一个文本块，写的是对代码的解释、步骤说明或结论。平时看到的是渲染后的排版效果，点击后才会显示原始的格式标记。它本身不能执行，只承担说明职责。

- 主要承载文本说明，不执行代码
- 默认显示渲染后的排版效果
- 点击后显示原始格式标记，可编辑文本
点击 Markdown Cell 后为什么文字「变形」了？::进入编辑态，显示的是原始 Markdown 格式标记；按 Shift+Enter 即可恢复渲染效果。
Markdown Cell 能运行代码吗？::不能，它只承载文本说明。
- 出处：[(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p08 2.6 Jupyter notebooks](https://www.bilibili.com/video/BV1Pa411X76s?p=8) · 2026-11-30

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p08 2.6 Jupyter notebooks](https://www.bilibili.com/video/BV1Pa411X76s?p=8) · 2026-11-30

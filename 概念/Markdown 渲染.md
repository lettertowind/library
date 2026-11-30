---
term: Markdown 渲染
aliases: [rendered view, 渲染显示, 格式标记与渲染切换]
kind: concept
domain: 计算机/工具/开发环境
tags: [概念/concept, 领域/计算机]
stage: "P8 · 2.6 Jupyter notebooks"
order: 8
created: 2026-11-30
updated: 2026-11-30
---

# Markdown 渲染

> 别名：rendered view、渲染显示、格式标记与渲染切换

**把 Markdown 原始格式标记转成排版后文本的显示过程。**

## 解释

Notebook 里的 Markdown 单元格有两种显示状态：编辑态展示原始格式标记，渲染态展示排版的最终效果。这一对状态的切换，是初学者最容易困惑的地方——以为文字「坏了」，其实只是处在编辑态。

## 有什么用

- 阅读实验说明
- 编写和检查自己的笔记排版

## 关键要点

- 编辑态：显示 Markdown 原始标记，可修改
- 渲染态：显示排版后的文本，不可直接编辑
- 点击单元格进入编辑态，Shift+Enter 回到渲染态
- 同一份内容两种视图，不是内容被改坏了

## 边界与易混淆

渲染态下无法编辑文字，需先点击进入编辑态再修改。

## 关联

- [[Markdown cell]] — 上位概念
- [[Shift+Enter]] — 组合使用

## 自测

看到一个 Markdown Cell 里全是井号和星号，是内容出错了吗？::不是，只是处于编辑态显示原始标记，按 Shift+Enter 即可恢复排版效果。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p08 2.6 Jupyter notebooks](https://www.bilibili.com/video/BV1Pa411X76s?p=8) · 2026-11-30

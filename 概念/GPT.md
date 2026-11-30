---
term: GPT
aliases: [Generative Pre-trained Transformer]
kind: model
domain: 计算机/AI/大模型
tags: [概念/model, 领域/计算机]
stage: "P105 · （选修）Andrew Ng 和 Chris Manning 谈自然语言处理"
order: 105
created: 2026-11-30
updated: 2026-11-30
---

# GPT

> 别名：Generative Pre-trained Transformer

**以“用前文预测下一个词”为核心自监督任务的大规模语言模型系列。**

## 解释

2018 年与 BERT 同期出现，随模型与数据规模扩大展现出很强的通用能力，并且可以通过自然语言提示直接使用而不更新参数。

## 有什么用

- 文本生成与续写
- 通过提示词直接执行任务

## 关键要点

- 预训练目标是用前文预测下一个词（自回归）
- 与 BERT 的差异在于只使用单侧上下文
- 可直接用 prompting 使用，不一定需要微调

## 边界与易混淆

规模与数据是能力前提，小规模同架构模型不具备同等通用性

## 关联

- [[BERT]] — 对比项
- [[提示词]] — 组合使用
- [[大语言模型]] — 上位概念
- [[自监督学习]] — 组合使用

## 自测

GPT 类模型为什么能直接用提示词使用而无需改参数？::预训练已把任务模式编码进参数，自然语言指令可作为上下文条件直接引导生成，无需再更新权重。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p105 （选修）Andrew Ng 和 Chris Manning 谈自然语言处理](https://www.bilibili.com/video/BV1Pa411X76s?p=105) · 2026-11-30

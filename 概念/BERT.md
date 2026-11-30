---
term: BERT
aliases: [Bidirectional Encoder Representations from Transformers]
kind: model
domain: 计算机/AI/大模型
tags: [概念/model, 领域/计算机]
stage: "P105 · （选修）Andrew Ng 和 Chris Manning 谈自然语言处理"
order: 105
created: 2026-11-30
updated: 2026-11-30
---

# BERT

> 别名：Bidirectional Encoder Representations from Transformers

**2018 年出现的大规模自监督预训练语言模型，用双侧上下文预测被掩码词。**

## 解释

它和 GPT 同属 2018 年后的大规模自监督模型浪潮，从海量文本的词预测任务中获得语言知识；视频转录中的 “Burton” 按语境即指 BERT。

## 有什么用

- 需要上下文语义表示的 NLP 任务，如分类、抽取、问答
- 作为下游任务的预训练底座

## 关键要点

- 预训练任务是掩码词预测，同时利用左右两侧上下文
- 2018 年出现，标志 NLP 进入大规模自监督预训练阶段
- 适配具体任务通常通过有监督微调

## 边界与易混淆

预训练目标不直接生成文本，与 GPT 的生成式单侧建模路线不同

## 关联

- [[自监督学习]] — 组合使用
- [[语言模型]] — 上位概念
- [[GPT]] — 对比项
- [[微调]] — 组合使用

## 自测

BERT 与 GPT 在预训练任务上的关键差异是什么？::BERT 遮住词并用左右两侧上下文恢复它；GPT 只用前文预测下一个词，是自回归式生成建模。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p105 （选修）Andrew Ng 和 Chris Manning 谈自然语言处理](https://www.bilibili.com/video/BV1Pa411X76s?p=105) · 2026-11-30

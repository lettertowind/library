---
term: Bagging（自助聚合）
aliases: [Bagging, bagged decision tree, bootstrap aggregating, 装袋法, 自助聚合]
kind: method
domain: 机器学习
tags: [概念/method, 领域/机器学习]
stage: "P103 · 3.4 XGBoost"
order: 103
created: 2026-11-30
updated: 2026-11-30
---

# Bagging（自助聚合）

> 别名：Bagging、bagged decision tree、bootstrap aggregating、装袋法、自助聚合

**每轮以等概率有放回采样得到新训练集，各自独立训练再集成的并行方法。**

## 解释

Bagging 对大小为 M 的训练集重复 B 次有放回抽样，每次抽 M 个样本训练一棵决策树，最后把多棵树组成集成。因为各轮互不参考彼此结果，这些树可以独立并行训练。

## 有什么用

- 作为随机森林等并行树集成的基础
- 与 boosting 对照，理解采样分布是否自适应

## 关键要点

- 每轮采样概率恒为 1/M，不随上一轮模型表现变化
- 各棵树相互独立，可并行训练
- 靠多棵树的多样性与投票/平均来稳定预测
- 与 boosting 的核心差别只在一点：是否根据已有模型调整采样分布

## 边界与易混淆

不刻意加权难样本，因此不会针对已有模型的系统性错误做纠正；需要这类纠错时应改用 boosting。

## 关联

- [[有放回抽样]] — 前置知识
- [[树集成]] — 上位概念
- [[Boosting（提升法）]] — 对比项

## 自测

Bagging 与 boosting 在采样环节最本质的差异是什么？::bagging 每轮都是等概率 1/M 抽样、彼此独立；boosting 后续轮次会提高此前集成错误样本的采样概率。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p103 3.4 XGBoost](https://www.bilibili.com/video/BV1Pa411X76s?p=103) · 2026-11-30

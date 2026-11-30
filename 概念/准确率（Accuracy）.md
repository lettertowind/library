---
term: 准确率（Accuracy）
aliases: [accuracy, 分类准确率, correct diagnosis rate]
kind: metric
domain: 机器学习
tags: [概念/metric, 领域/机器学习]
stage: "P90 · 4.1 倾斜数据集的误差指标"
order: 90
created: 2026-11-30
updated: 2026-11-30
---

# 准确率（Accuracy）

> 别名：accuracy、分类准确率、correct diagnosis rate

**预测正确的样本数占全部样本数的比例。**

## 解释

Accuracy=(TP+TN)/总数，是分类任务最直观的指标。它把两类错误同等看待，因此当某一类样本占绝大多数时，指标会被多数类支配。与之互补的是 precision 与 recall 这类只看正类的指标。

## 有什么用

- 类别大致均衡时快速评估分类器
- 作为基线对比的入门指标

## 关键要点

- 公式 (TP+TN)/(TP+FP+FN+TN)，等于 1 减错误率
- 不区分假阳性与假阴性的代价差异
- 偏斜数据下永远预测多数类即可获得高 accuracy
- 准确率高不等于模型有实用价值

## 边界与易混淆

类别严重不平衡、或两类错误代价不对称时，不能单独依赖 accuracy。

## 关联

- [[误分类率]] — 对比项
- [[偏斜数据集]] — 对比项
- [[精确率]] — 对比项
- [[召回率]] — 对比项

## 自测

在 P(Y=1)=0.005 的数据上，常数预测 Y=0 的 accuracy 是多少？这说明什么？::99.5%。说明 accuracy 在偏斜数据上无法区分「会学习」和「什么都不做」。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p90 4.1 倾斜数据集的误差指标](https://www.bilibili.com/video/BV1Pa411X76s?p=90) · 2026-11-30

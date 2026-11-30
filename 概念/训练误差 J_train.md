---
term: 训练误差 J_train
aliases: [J_train, training error, Jtrain]
kind: metric
domain: 机器学习
tags: [概念/metric, 领域/机器学习]
stage: "P79 · 2.2 正则化、偏差、方差"
order: 79
created: 2026-11-30
updated: 2026-11-30
---

# 训练误差 J_train

> 别名：J_train、training error、Jtrain

**模型在训练集上的平均损失，衡量对已见数据的拟合程度。**

## 解释

它是诊断偏差的主要信号：J_train 相对基线很高，说明模型连训练数据都没拟合好，属于高偏差/欠拟合。单独看它没有意义，必须与 J_cv 或基线比较。

## 有什么用

- 判断是否高偏差（欠拟合）
- 与 J_cv 对比判断是否高方差

## 关键要点

- 随正则化参数 λ 增大，J_train 倾向上升
- J_train 高 ≈ 高偏差；J_train 低而 J_cv 高 ≈ 高方差
- 不同任务、不同数据规模的 J_train 数值不可直接比较

## 边界与易混淆

不能单独用来评价模型好坏，也不宜跨数据集横向比较绝对数值。

## 关联

- [[交叉验证误差 J_cv]] — 对比项
- [[偏差（Bias）]] — 组合使用
- [[拟合]] — 上位概念

## 自测

J_train 很高但 J_cv 也很高且两者接近，说明什么问题？::高偏差、欠拟合——模型太简单或正则化过强，加数据没用，应增大模型复杂度或减小 λ。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p79 2.2 正则化、偏差、方差](https://www.bilibili.com/video/BV1Pa411X76s?p=79) · 2026-11-30

---
term: PCA 类（scikit-learn）
aliases: [PCA, sklearn.decomposition.PCA, PCA(n_components=k)]
kind: tool
domain: 机器学习
tags: [概念/tool, 领域/机器学习]
stage: "P133 · 4.3 PCA代码实现（选修）"
order: 133
created: 2026-11-30
updated: 2026-11-30
---

# PCA 类（scikit-learn）

> 别名：PCA、sklearn.decomposition.PCA、PCA(n_components=k)

**scikit-learn 中实现主成分分析的类，fit 求主成分轴、transform 做投影。**

## 解释

它把 PCA 的数学过程封装成两步：fit(X) 从数据中学出 k 个正交主成分方向，transform(X) 把样本投影到这些方向上。构造时用 n_components 指定保留的主成分个数 k，即可在实例化时定下降维目标。

## 有什么用

- 把高维数据降到 2 维或 3 维后画散点图做可视化
- 为存储或传输压缩特征维度
- 在旧式学习算法前先降维以加速训练

## 关键要点

- n_components=k 指定保留的主成分个数，即可视化时通常取 2 或 3
- fit 会自动按特征减去均值完成中心化，无需另做均值归一化
- fit 不会按方差缩放，特征量级差异大时须先做特征缩放
- explained_variance_ratio_ 查看各主成分解释的方差比例
- transform(X) 输出每个样本在 k 个主成分上的坐标数组

## 边界与易混淆

n_components 等于原始特征数时并未降维，重构无损失；PCA 只做线性投影，无法刻画非线性流形结构。

## 关联

- [[主成分分析]] — 上位概念
- [[主成分]] — 组合使用
- [[解释方差比例]] — 组合使用
- [[特征缩放]] — 前置知识

## 自测

同一份数据用 PCA(n_components=2).fit(X) 后，为什么有时说“其实没有降维”？::原始数据本来就只有 2 个特征，k=2 时只是换了坐标轴，维度没减少，重构无近似损失。
fit 已经做了中心化，为什么还可能需要先做特征缩放？::中心化只减均值，不做方差缩放；若某特征量级远大于其他特征（如 GDP 以万亿计），它仍会主导主成分方向。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p133 4.3 PCA代码实现（选修）](https://www.bilibili.com/video/BV1Pa411X76s?p=133) · 2026-11-30

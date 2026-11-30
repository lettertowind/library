---
term: scikit-learn
aliases: [sklearn, cycle-learning（转录误写）]
kind: tool
domain: 计算机/工具/机器学习库
tags: [概念/tool, 领域/计算机]
stage: "P30 · 2.6 多项式回归"
order: 30
created: 2026-11-30
updated: 2026-11-30
---

# scikit-learn

> 别名：sklearn、cycle-learning（转录误写）

**Python 机器学习库，用统一的 fit/transform API 提供 PCA 等算法实现**

## 解释

scikit-learn 把各类机器学习算法封装成一致的接口：fit 从数据中学参数，transform 用参数做转换，fit_transform 合并两步。做 PCA 时不必手写协方差矩阵和特征值分解，调用即可。

## 有什么用

- 快速实现 PCA 降维、分类、聚类等算法
- 作为算法原型验证与教学演示的工具

## 关键要点

- PCA 的典型用法：fit 求主成分，transform 得到低维 z
- fit_transform 一步完成训练加转换，常用于训练集
- 主成分矩阵、解释方差比等结果都保存在模型属性里
- 新数据要复用训练集的参数，只用 transform 不再 fit

## 边界与易混淆

对训练集和测试集必须用同一套拟合参数，对测试集重新 fit 会造成数据泄漏。

## 关联

- [[主成分分析]] — 组合使用

## 自测

用 scikit-learn 做 PCA 时，为什么测试集只能用 transform 而不能重新 fit？::重新 fit 会得到一套新的主成分方向，与训练集不一致，且用到了测试集信息，属于数据泄漏，结果无法比较。


### 补充 · 2026-11-30

scikit-learn 封装了线性回归等常用算法的训练与预测接口，被大量 AI 公司和互联网团队使用，是工业实践中的默认工具之一。课程用它演示如何用极少代码完成线性回归，但同时强调：会调用 fit 不等于懂算法，仍需能自己实现一遍。

- 接口统一：构造模型对象 → fit 训练 → predict 预测
- 常用于线性回归等经典算法的快速落地
- 调用库函数是黑箱，无法替代对算法内部机制的理解
既然 sklearn 三行代码就能训练线性回归，为什么还要手写实现？::因为调库是黑箱，遇到不收敛、特征缩放不当、模型表现异常时无法诊断；理解内部机制才能正确调参与排错。
- 出处：[(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p30 2.6 多项式回归](https://www.bilibili.com/video/BV1Pa411X76s?p=30) · 2026-11-30

它把特征预处理、模型训练、评估封装成一致的 API，几行代码就能训练逻辑回归等分类器。正因为工程上高频使用，课程设置了可选实验，快速演示如何用它训练逻辑回归。

- 统一 API：实例化 → fit 训练 → predict 预测
- LogisticRegression 类可直接训练逻辑回归分类器
- 工业界机器学习从业者日常高频使用
用 sklearn 训练一个逻辑回归分类器，核心是哪两个方法？::fit(X, y) 训练参数，predict / predict_proba 输出标签或概率。
- 出处：[(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p36 3.1 实现梯度下降](https://www.bilibili.com/video/BV1Pa411X76s?p=36) · 2026-11-30

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p132 4.2 PCA算法（选修）](https://www.bilibili.com/video/BV1Pa411X76s?p=132) · 2026-11-30

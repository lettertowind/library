---
term: XGBoost
aliases: [extreme gradient boosting, 极端梯度提升, xgb]
kind: tool
domain: 机器学习
tags: [概念/tool, 领域/机器学习]
stage: "P104 · 3.5 何时使用决策树"
order: 104
created: 2026-11-30
updated: 2026-11-30
---

# XGBoost

> 别名：extreme gradient boosting、极端梯度提升、xgb

**提升决策树的高效开源实现，全称 extreme gradient boosting。**

## 解释

XGBoost 把 boosting 的思想工程化：它并不真的反复做有放回采样，而是给不同训练样本分配不同权重来表达“该关注谁”，因此比教学版流程更省算力。它内置正则化和较合理的停止分裂默认设置，开箱即用即可达到竞赛级表现。

## 有什么用

- 表格型数据的分类与回归快速建模
- Kaggle 等竞赛与商业应用中的强基线

## 关键要点

- 用样本权重替代真实的有放回重采样，避免生成大量随机训练集，效率更高
- 内置 regularization 抑制 overfitting，并对何时停止分裂给出较好默认值
- 分类用 XGBClassifier、回归用 XGBRegressor，流程统一为导入库→初始化→fit→predict
- 数学细节复杂，实践中直接调用开源库即可，无需手写 boosting 推导
- 在竞赛中常与深度学习并列为两类强势算法

## 边界与易混淆

课程未给出其目标函数与正则项公式，也未给出迭代次数 B 的具体取值；其优势主要体现在表格数据，不等于通用最优。

## 关联

- [[Boosting（提升法）]] — 上位概念
- [[树集成]] — 上位概念
- [[正则化]] — 组合使用
- [[停止分裂条件]] — 组合使用
- [[深度学习]] — 对比项

## 自测

XGBoost 为什么比“真的做有放回采样”的实现更高效？::它用样本权重表达对各样本的关注程度，不必生成多份随机重采样的训练集再分别训练。
要做回归任务，XGBoost 的调用方式要怎么改？::把 XGBClassifier 换成 XGBRegressor，其余流程（fit、predict）基本不变。


### 补充 · 2026-11-30

它把多棵决策树按 boosting 方式串行组合，训练快、在表格数据上表现稳定，是实践中使用最广的树集成实现。

- 决定用树模型时，多数应用优先选 XGBoost
- 训练速度快，利于走完「训练—评估—改进」迭代循环
- 比单棵决策树计算更昂贵
一个结构化数据竞赛中，你该不该把 XGBoost 作为首个基线？为什么？::该。它在表格数据上强、训练快，能快速完成一轮迭代验证特征与问题定义。
- 出处：[(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p104 3.5 何时使用决策树](https://www.bilibili.com/video/BV1Pa411X76s?p=104) · 2026-11-30

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p103 3.4 XGBoost](https://www.bilibili.com/video/BV1Pa411X76s?p=103) · 2026-11-30

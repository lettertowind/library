---
term: model.compile
aliases: [compile, 模型编译]
kind: method
domain: 机器学习/深度学习框架
tags: [概念/method, 领域/机器学习]
stage: "P60 · 第二周 1.1 Tensorflow实现"
order: 60
created: 2026-11-30
updated: 2026-11-30
---

# model.compile

> 别名：compile、模型编译

**Keras 中登记损失函数、优化器等训练配置的步骤，本身不更新参数**

## 解释

compile 不训练模型，只告诉框架用什么损失、用什么优化器。指定单样本损失后，TensorFlow 自动把代价函数理解成该损失在 m 个训练样本上的平均值。二分类传 binary cross entropy，回归传 mean squared error 或 squared error。

## 有什么用

- 在 fit 之前配置损失函数与优化器
- 任务类型变化时替换损失函数

## 关键要点

- 只做配置，不产生任何参数更新
- 二分类使用 binary cross entropy
- 回归使用 mean squared error 或 squared error
- 损失与任务类型必须匹配，不能混用

## 边界与易混淆

compile 指定的 loss 是单样本损失，训练集代价由框架按样本平均自动得到

## 关联

- [[model.fit]] — 组合使用
- [[二元交叉熵损失]] — 组合使用
- [[Keras]] — 上位概念
- [[单样本损失]] — 组合使用

## 自测

compile 里指定的 loss 是单样本损失还是整个训练集的代价？::单样本损失；训练集代价由 TensorFlow 自动按 m 个样本取平均得到。


### 补充 · 2026-11-30

compile 不训练模型，只是把「用什么衡量误差、用什么方法改参数、训练时报告什么指标」这些配置挂到模型上，为后续 fit 做准备。本节的关键信息是指定损失函数为 sparse categorical cross entropy；优化器与学习率本段未展开，通常也在这一步设定。

- 核心参数是 loss；本例 loss 为 sparse categorical cross entropy
- 同时可指定 optimizer、metrics，本视频未展开细节
- compile 只做配置不计算，真正的参数更新发生在 fit
compile 阶段如果把 loss 换成不适合当前标签编码的函数，会在什么时候暴露问题？::fit 开始训练时（形状不匹配或损失值异常），compile 本身通常不报错。
compile 与 fit 的职责边界是什么？::compile 只登记损失/优化器/指标等配置，fit 才真正迭代数据、计算损失并更新参数。
- 出处：[(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p60 第二周 1.1 Tensorflow实现](https://www.bilibili.com/video/BV1Pa411X76s?p=60) · 2026-11-30

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p61 1.2 模型训练细节](https://www.bilibili.com/video/BV1Pa411X76s?p=61) · 2026-11-30

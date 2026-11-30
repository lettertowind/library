---
term: TensorFlow 训练三步流程
aliases: [compile-fit workflow, 指定模型-编译-训练, Keras 训练流程]
kind: method
domain: 机器学习/深度学习框架
tags: [概念/method, 领域/机器学习]
stage: "P60 · 第二周 1.1 Tensorflow实现"
order: 60
created: 2026-11-30
updated: 2026-11-30
---

# TensorFlow 训练三步流程

> 别名：compile-fit workflow、指定模型-编译-训练、Keras 训练流程

**用 Keras 训练网络的固定三步：搭建模型、compile 指定损失、fit 拟合参数。**

## 解释

第一步用 Sequential 把各层按顺序拼接，定义网络如何由输入算出推断结果；第二步调用 compile，告诉框架用哪个损失函数衡量误差；第三步调用 fit，在 (X, Y) 上反复迭代更新参数。三步职责分离：模型负责「怎么算」，损失负责「错多少」，优化器负责「怎么改」。

## 有什么用

- 用 TensorFlow/Keras 训练任意前馈网络的模板代码
- 把训练代码拆成职责清晰的几段来理解和调试

## 关键要点

- 第 1 步指定模型：Sequential 逐层拼接，定义 inference 的计算方式
- 第 2 步 compile：核心是指定损失函数，本例为 sparse categorical cross entropy
- 第 3 步 fit：在 (X, Y) 上训练并设置 epochs，由优化器更新参数
- 三步顺序固定：没 compile 无法 fit；没指定模型无从计算损失
- 只调用 API 而不懂机制，遇到训练异常时无法调试

## 边界与易混淆

这是 Keras 高层 API 的标准监督训练套路；需要自定义梯度、多输入多输出或复杂训练逻辑时，要改用 GradientTape 自定义训练循环。

## 关联

- [[Sequential 模型]] — 组合使用
- [[model.compile]] — 下位概念
- [[model.fit]] — 下位概念
- [[训练（Training）]] — 上位概念
- [[稀疏类别交叉熵]] — 组合使用

## 自测

同事给你一段训练代码只有 model.fit(...) 却跑不起来报错，最可能缺了哪一步？为什么？::缺了 model.compile：fit 执行时需要有已绑定的损失函数和优化器，未编译就没有优化目标。
三步中哪一步决定了「网络如何从输入算出输出」？哪一步决定「什么叫预测得对」？::第 1 步指定模型决定如何计算输出；第 2 步 compile 指定损失函数，决定好坏的标准。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p60 第二周 1.1 Tensorflow实现](https://www.bilibili.com/video/BV1Pa411X76s?p=60) · 2026-11-30

---
term: tf.GradientTape
aliases: [GradientTape, 梯度带, tf.GradientTape()]
kind: tool
domain: 机器学习/深度学习框架
tags: [概念/tool, 领域/机器学习]
stage: "P124 · 2.2 协同过滤TensorFlow实现"
order: 124
created: 2026-11-30
updated: 2026-11-30
---

# tf.GradientTape

> 别名：GradientTape、梯度带、tf.GradientTape()

**TensorFlow 中记录前向运算、用于自动求导的上下文管理器。**

## 解释

把需要求导的前向计算写在 with tf.GradientTape() as tape 块内，TensorFlow 会记录这些运算构成的计算图；之后调用 tape.gradient(目标, 变量) 即可得到导数。它让实现者只需写出代价函数 J，不必手推公式。

## 有什么用

- 自定义代价函数（非标准层模型）时自动求梯度
- 替代手工推导梯度公式，如协同过滤、双层优化

## 关键要点

- 代价函数 J 必须在 with 块内由可训练变量计算得到，否则梯度为 None
- tape.gradient(J, [x, w, b]) 的目标须是标量，返回与变量列表同序的梯度列表
- 求得的梯度常与 zip(grads, variables) 配对后交给 optimizer.apply_gradients
- 梯度带只记录一次前向，块外的运算不会进入求导路径

## 边界与易混淆

它只负责求导，不负责更新参数；更新规则由梯度下降、Adam 等优化器决定。

## 关联

- [[自动微分]] — 组合使用
- [[Adam]] — 组合使用
- [[tf.Variable]] — 前置知识
- [[代价函数]] — 前置知识

## 自测

如果把计算代价函数 J 的代码写在 with tf.GradientTape() 块之外，会发生什么？::梯度带没有记录这些运算，tape.gradient 拿不到求导路径，返回 None 或报错。
tape.gradient 求出的结果能否直接当作新参数值使用？::不能，它只是导数；必须再经优化器或手写的更新公式作用于变量。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p124 2.2 协同过滤TensorFlow实现](https://www.bilibili.com/video/BV1Pa411X76s?p=124) · 2026-11-30

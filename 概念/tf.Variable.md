---
term: tf.Variable
aliases: [TensorFlow 变量, Variable, tf.Variable(3.0)]
kind: tool
domain: 机器学习/深度学习框架
tags: [概念/tool, 领域/机器学习]
stage: "P124 · 2.2 协同过滤TensorFlow实现"
order: 124
created: 2026-11-30
updated: 2026-11-30
---

# tf.Variable

> 别名：TensorFlow 变量、Variable、tf.Variable(3.0)

**TensorFlow 中被追踪、可求导、可原地更新的可训练变量类型。**

## 解释

把参数声明为 tf.Variable 相当于告诉 TensorFlow「这是要优化的量」，梯度带才会对其求导。它是持久化的可变张量，跨迭代保留数值。

## 有什么用

- 声明模型或算法中需要学习的参数 W、b、x
- 在自定义训练循环中手动做参数更新

## 关键要点

- 普通 Python 赋值 W = W - α·dW 不会原地更新变量，需用 assign_sub / assign_add
- W.assign_sub(α * dJdW) 等价于 W := W − α·∂J/∂W
- 只有 tf.Variable 才会被 tape.gradient 追踪为求导对象
- 初始值在构造时给定，如 tf.Variable(3.0)

## 边界与易混淆

与普通 Tensor 张量不同：张量不可变、不会被优化，仅用于中间计算。

## 关联

- [[张量]] — 对比项
- [[tf.GradientTape]] — 组合使用
- [[参数初始化]] — 前置知识

## 自测

为什么在自定义训练循环里必须写 assign_sub 而不能直接写 W = W - α*dW？::直接赋值只是让 Python 名字指向新张量，原 tf.Variable 对象里的值没变，优化结果丢失。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p124 2.2 协同过滤TensorFlow实现](https://www.bilibili.com/video/BV1Pa411X76s?p=124) · 2026-11-30

---
term: Keras
aliases: [tf.keras, Keras API]
kind: tool
domain: 机器学习/深度学习框架
tags: [概念/tool, 领域/机器学习]
stage: "P61 · 1.2 模型训练细节"
order: 61
created: 2026-11-30
updated: 2026-11-30
---

# Keras

> 别名：tf.keras、Keras API

**TensorFlow 内置的高层神经网络 API，用少量代码完成建模与训练**

## 解释

Keras 最初是独立于 TensorFlow 开发的库，后来被合并进 TensorFlow，成为 tf.keras。它把网络层、损失函数、优化器与训练循环封装成高层接口，例如损失函数位于 tf.keras.losses 下，用户无需手写反向传播。

## 有什么用

- 快速搭建和训练神经网络
- 直接调用现成的损失函数与优化器

## 关键要点

- 由独立库并入 TensorFlow，即 tf.keras
- 损失函数在 tf.keras.losses 命名空间下
- 高层封装屏蔽了反向传播与梯度计算细节
- 不必记住准确名，可查 TensorFlow 文档确认

## 边界与易混淆

高层封装降低灵活性，需要自定义训练循环时应改用底层 API

## 关联

- [[TensorFlow]] — 上位概念
- [[model.compile]] — 组合使用
- [[model.fit]] — 组合使用

## 自测

在 Keras 中想找某个损失函数，应该去哪个命名空间下查？::tf.keras.losses。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p61 1.2 模型训练细节](https://www.bilibili.com/video/BV1Pa411X76s?p=61) · 2026-11-30

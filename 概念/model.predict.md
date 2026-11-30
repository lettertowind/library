---
term: model.predict
aliases: [predict, 模型预测方法, model.predict()]
kind: method
domain: 机器学习/深度学习框架
tags: [概念/method, 领域/机器学习]
stage: "P52 · 3.3 搭建一个神经网络"
order: 52
created: 2026-11-30
updated: 2026-11-30
---

# model.predict

> 别名：predict、模型预测方法、model.predict()

**Keras 模型方法，对新样本执行一次前向传播并返回网络输出。**

## 解释

训练完成后调用 model.predict(x_new)，TensorFlow 会按 Sequential 中已串联的层自动逐层计算激活值，直接给出最终输出，不需要手工写 a1=layer1(x)、a2=layer2(a1)。它做的计算与显式逐层前向传播完全一致，只是把循环交给框架。

## 有什么用

- 训练完成后对新样本做推理
- 批量预测并得到输出层激活值

## 关键要点

- 内部执行的就是前向传播，不涉及任何参数更新
- 返回值即输出层激活 a^[L]，二分类 sigmoid 输出层给出 0~1 的预测概率
- 与手动逐层计算数学等价，区别只在代码抽象层次
- 输出形状由输出层单元数决定（1 个单元 → 单个概率值）

## 边界与易混淆

只做前向计算，不能用来训练；参数未训练好时 predict 结果无意义。

## 关联

- [[推理（inference）]] — 上位概念
- [[前向传播]] — 上位概念
- [[Sequential 模型]] — 组合使用
- [[model.fit]] — 前置知识

## 自测

模型训练好后要对一条新样本得到预测值，调用哪个方法？它在内部做了什么计算？::调用 model.predict(x_new)，内部按层顺序做一次前向传播，输出输出层激活值。
为什么用 model.predict 时不需要你写逐层计算的代码？::因为 Sequential 已经把层按顺序串联成模型，框架知道层间连接关系，调用时自动完成前向传播。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p52 3.3 搭建一个神经网络](https://www.bilibili.com/video/BV1Pa411X76s?p=52) · 2026-11-30

---
term: Dense 层
aliases: [Dense layer, 全连接层, Fully connected layer, Dense]
kind: concept
domain: 机器学习/深度学习
tags: [概念/concept, 领域/机器学习]
stage: "P71 · 4.2 其他的网络层类型"
order: 71
created: 2026-11-30
updated: 2026-11-30
---

# Dense 层

> 别名：Dense layer、全连接层、Fully connected layer、Dense

**每个输出单元与上一层所有单元相连的全连接层，由 units 和 activation 定义。**

## 解释

Dense 层是 TensorFlow/Keras 中最基础的层类型，计算 z=W a+b 再经激活函数得到输出。课程当前所有隐藏层和输出层都用 Dense 层实现。

## 有什么用

- 搭建前馈神经网络
- 定义隐藏层和输出层
- 调整 units 与激活函数适配任务

## 关键要点

- Dense 是层类型，不是激活函数
- units 决定该层输出维度/神经元个数
- activation 指定该层使用的激活函数，如 sigmoid
- 第一层 3 个 units 则输出 a1 是 3 维向量
- 后续课程还会介绍其他层类型

## 边界与易混淆

本节只使用 Dense 层；卷积层、循环层等其他层类型未涉及。

## 关联

- [[隐藏层]] — 组合使用
- [[激活函数]] — 组合使用
- [[权重矩阵]] — 组合使用
- [[前向传播]] — 组合使用
- [[TensorFlow]] — 组合使用

## 自测

Dense(units=3) 输出几个激活值？::3 个。
Dense 层里的 activation 参数作用是什么？::指定该层使用的激活函数。


### 补充 · 2026-11-30

Dense 层中，第 l 层每个 unit 的输入是前一层所有 activations，通过权重、偏置和激活函数计算本层 activation。它是此前课程中所有神经网络层的基础类型，可与卷积层等局部连接层对比。

- 每个 unit 接收前一层全部 n^[l-1] 个 activations
- 计算为加权和加偏置后过激活函数 g
- 仅用 dense 层也能构建强大的学习算法
Dense 层中一个 unit 的输入来自哪里？::前一层全部 activations。
- 出处：[(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p71 4.2 其他的网络层类型](https://www.bilibili.com/video/BV1Pa411X76s?p=71) · 2026-11-30

Dense 层做的是 z = W a_prev + b，再套一个激活函数输出 a。构造时通过第一个参数指定该层单元数（即输出维度），通过 activation 指定激活函数。多个 Dense 层顺序串联就构成最常见的全连接网络。

- Dense(3, activation='sigmoid') 表示 3 个单元、sigmoid 激活
- 单元数等于该层的输出维度，也决定下一层的输入维度
- 相邻层必须维度匹配，否则无法串联
Dense(3, activation='sigmoid') 里的 3 指的是什么？::该层的单元数，也就是这一层的输出维度。
为什么第一层是 3 个单元时，第二层的输入维度必须是 3？::因为前一层的输出直接作为后一层的输入，矩阵乘法要求维度对齐。
- 出处：[(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p52 3.3 搭建一个神经网络](https://www.bilibili.com/video/BV1Pa411X76s?p=52) · 2026-11-30

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p50 3.1 如何用代码实现推理](https://www.bilibili.com/video/BV1Pa411X76s?p=50) · 2026-11-30

---
term: TensorFlow
aliases: [TF, TensorFlow 框架]
kind: tool
domain: 机器学习/深度学习框架
tags: [概念/tool, 领域/机器学习]
stage: "P61 · 1.2 模型训练细节"
order: 61
created: 2026-11-30
updated: 2026-11-30
---

# TensorFlow

> 别名：TF、TensorFlow 框架

**Google 开源的深度学习框架，用层 API 和张量计算构建神经网络。**

## 解释

TensorFlow 提供 Dense 等层类型，可直接搭建前馈网络并做推理或训练。课程用它演示从输入特征向量 x 到预测输出 ŷ 的前向计算。

## 有什么用

- 搭建和训练神经网络
- 加载已训练参数做推理
- 快速实现 Dense 层堆叠模型

## 关键要点

- 主流框架还有 PyTorch，TensorFlow 并非唯一选择
- Dense(units=, activation=) 一行定义一个全连接层
- 推理时逐层调用层对象，如 a1=layer1(x)
- 库加载与参数加载细节在实验课中讲解

## 边界与易混淆

本节只演示推理，不涉及训练、反向传播和参数优化。

## 关联

- [[PyTorch]] — 对比项
- [[Dense 层]] — 组合使用
- [[推理（inference）]] — 组合使用

## 自测

TensorFlow 中定义一个 3 单元、Sigmoid 激活的 Dense 层怎么写？::Dense(units=3, activation="sigmoid")


### 补充 · 2026-11-30

在 TensorFlow 中训练模型对应三步：定义网络架构指定前向传播、compile 指定损失函数、fit 最小化代价函数。它自动完成反向传播与梯度计算，内部还可能采用比标准梯度下降更快的优化算法。类比排序库、开方库，底层实现已高度成熟但仍值得理解。

- 训练三步：架构定义 / compile / fit
- 内置 tf.keras，损失函数在其 losses 下
- fit 内部封装反向传播与优化器更新
TensorFlow 的 fit 内部至少替你做了哪两件事？::用反向传播计算各层梯度，并用优化算法更新参数。
- 出处：[(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p61 1.2 模型训练细节](https://www.bilibili.com/video/BV1Pa411X76s?p=61) · 2026-11-30

TensorFlow 为处理超大规模数据集而设计，因此与传统 NumPy 的表示习惯不同：它倾向于把数据（包括单个样本）表示为二维矩阵和张量，以提升内部计算效率。NumPy 数组传入后会被自动转换成 Tensor。

- 由 Google Brain 团队创建，晚于 NumPy，因此两者约定不一致
- 倾向用二维矩阵表示数据，单个样本也写成 1×2 矩阵
- NumPy 数组传入时自动转为 Tensor，输出可再转回数组
为什么 TensorFlow 更愿意把单个样本写成 1×2 矩阵而不是一维向量？::因为矩阵化表示能让 TF 在大规模数据上内部计算更高效，且与批量数据的形状约定统一。
- 出处：[(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p51 3.2 Tensorflow中数据形式](https://www.bilibili.com/video/BV1Pa411X76s?p=51) · 2026-11-30

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p50 3.1 如何用代码实现推理](https://www.bilibili.com/video/BV1Pa411X76s?p=50) · 2026-11-30

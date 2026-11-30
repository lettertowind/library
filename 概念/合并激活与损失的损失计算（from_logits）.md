---
term: 合并激活与损失的损失计算（from_logits）
aliases: [from_logits=True, from logits equals true, logits 直连损失, 合并 Softmax 与交叉熵]
kind: method
domain: 机器学习/深度学习
tags: [概念/method, 领域/机器学习]
stage: "P68 · 3.4 Softmax的改进实现"
order: 68
created: 2026-11-30
updated: 2026-11-30
---

# 合并激活与损失的损失计算（from_logits）

> 别名：from_logits=True、from logits equals true、logits 直连损失、合并 Softmax 与交叉熵

**把激活函数与交叉熵损失合成一步、直接以 logits 为输入的损失计算方式。**

## 解释

输出层改为线性激活，损失函数配置 from_logits=True，由框架内部把 Softmax/Sigmoid 与交叉熵重排为等价但更稳定的表达式（如 -z_y + log Σ e^{z_k}），从而避免显式算出概率再取对数。概念上与"先激活再算损失"完全等价，只是数值更准。

## 有什么用

- 含 Softmax 输出层的多分类网络训练
- 二分类 Logistic 输出层的损失计算
- 替代先算激活值再算交叉熵的两步写法

## 关键要点

- 多分类写法：输出 activation='linear' + SparseCategoricalCrossentropy(from_logits=True)
- 二分类写法：输出 activation='linear' + BinaryCrossentropy(from_logits=True)
- 概念等价于先激活再算损失，差别只在数值精度
- 输出语义变成 logits，需要概率时要手动 softmax/sigmoid
- 代价是代码可读性下降，看到该参数要能还原其含义

## 边界与易混淆

它只改变损失的数值计算方式，不改变模型学到的任务与预测含义；多标签分类不能用 Softmax 版合并。

## 关联

- [[数值舍入误差]] — 前置知识
- [[线性得分]] — 前置知识
- [[Softmax 函数]] — 组合使用
- [[稀疏类别交叉熵]] — 组合使用
- [[LogSumExp 技巧]] — 组合使用

## 自测

用 from_logits=True 之后，模型的分类含义改变了吗？为什么？::没有改变。改变的只是损失函数的数值计算路径，网络仍在学同一个分类任务，只是输出层直接给出 logits，需要概率时再手动映射。
为什么合并计算通常比"先 softmax 再取 -log"更稳？::两步写法要先算出可能极大或极小的 e^{z_j} 与概率 a_j；合并后框架可重排为 -z_y + log Σ e^{z_k} 并用稳定技巧计算，避开这些极端中间量。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p68 3.4 Softmax的改进实现](https://www.bilibili.com/video/BV1Pa411X76s?p=68) · 2026-11-30

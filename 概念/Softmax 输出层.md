---
term: Softmax 输出层
aliases: [Softmax output layer, softmax 层, Softmax 输出单元]
kind: method
domain: 机器学习/深度学习
tags: [概念/method, 领域/机器学习]
stage: "P67 · 3.3 神经网络的Softmax输出"
order: 67
created: 2026-11-30
updated: 2026-11-30
---

# Softmax 输出层

> 别名：Softmax output layer、softmax 层、Softmax 输出单元

**单元数等于类别数、对整层 logits 整体做 Softmax 以输出类别概率的神经网络最后一层。**

## 解释

把 Softmax 回归直接放进神经网络的输出层，就得到能处理互斥多类别分类的网络。隐藏层照常计算，输出层先算出与类别数相同的 logits 向量，再整体归一化成一组概率。这样网络就从二分类扩展到 k 类分类，且输出可直接解释为各类别概率估计。

## 有什么用

- 设计多类别分类网络的输出层
- 把二分类神经网络扩展为 10 类、100 类等

## 关键要点

- 输出单元数必须与类别数一致，10 类就用 10 个单元
- 先算整个 logits 向量 Z，再对整向量做 Softmax，不能逐元素算
- 每个输出 A_i 都是全部 Z_j 的函数，与 ReLU/sigmoid 逐元素性质不同
- 输出非负且总和为 1，可解读为 P(Y=i|X)
- 损失函数随之换成 sparse categorical cross entropy
- 教学示意代码可运行，但官方推荐写法在后续实现中给出

## 边界与易混淆

只适用于互斥单标签分类；若一个样本可同时属于多个类别（多标签），应改用在每个输出上独立使用 sigmoid 而非 Softmax。

## 关联

- [[Softmax 函数]] — 前置知识
- [[输出层]] — 上位概念
- [[多分类问题]] — 组合使用
- [[线性得分]] — 前置知识
- [[稀疏类别交叉熵]] — 组合使用

## 自测

为什么 10 类分类的输出层不能像 ReLU 那样对每个 Z_i 独立激活？::Softmax 的分母包含所有 Z_j，任一 A_i 都依赖整个向量；逐元素计算会破坏归一化，输出之和不再为 1。
一个样本同时可能带『猫』和『狗』两个标签，还能用 Softmax 输出层吗？::不能。Softmax 强制各类概率和为 1、互相竞争；多标签应给每个类别配一个 sigmoid 输出。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p67 3.3 神经网络的Softmax输出](https://www.bilibili.com/video/BV1Pa411X76s?p=67) · 2026-11-30

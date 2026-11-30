---
term: 自然常数 e
aliases: [Euler's number, 欧拉数, e≈2.718]
kind: concept
domain: 数学/基础
tags: [概念/concept, 领域/数学]
stage: "P32 · 1.2 逻辑回归"
order: 32
created: 2026-11-30
updated: 2026-11-30
---

# 自然常数 e

> 别名：Euler's number、欧拉数、e≈2.718

**约等于 2.718 的无理数，是自然对数的底，也是 e^{x} 这种指数增长的基底。**

## 解释

Sigmoid 函数的分母里出现 e^{-z}，正是这个常数。理解 e^{-z} 的增减方向就能理解 Sigmoid 的极限行为：z 越大 e^{-z} 越接近 0，z 越负 e^{-z} 越大。视频中把它近似记作 2.7。

## 有什么用

- 理解 Sigmoid / Softmax 等函数的形状
- 指数衰减、复利、增长率建模
- 对数与指数的换底计算

## 关键要点

- e≈2.718，是无理数，视频中约记为 2.7
- e^{0}=1，所以 z=0 时 Sigmoid 分母为 2、输出 0.5
- e^{-z} 随 z 增大而减小，是 Sigmoid 呈 S 形的关键
- 以 e 为底的对数即自然对数 ln

## 边界与易混淆

别与程序中科学计数法的 “e”（如 1e-3）混淆，后者表示 10 的幂。

## 关联

- [[Sigmoid 函数]] — 前置知识

## 自测

为什么 z 很大时 Sigmoid 输出接近 1？用 e 的性质解释。::因为 e^{-z} 随 z 增大迅速趋于 0，分母 1+e^{-z} 趋于 1，于是 g(z)≈1/1=1。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p32 1.2 逻辑回归](https://www.bilibili.com/video/BV1Pa411X76s?p=32) · 2026-11-30

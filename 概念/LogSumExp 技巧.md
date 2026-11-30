---
term: LogSumExp 技巧
aliases: [log-sum-exp, LSE, logsumexp 稳定化]
kind: method
domain: 计算机/编程/数值计算
tags: [概念/method, 领域/计算机]
stage: "P68 · 3.4 Softmax的改进实现"
order: 68
created: 2026-11-30
updated: 2026-11-30
---

# LogSumExp 技巧

> 别名：log-sum-exp、LSE、logsumexp 稳定化

**先减去最大值再求 log(Σ e^{z_k}) 的数值稳定计算技巧。**

## 解释

直接计算 log Σ e^{z_k} 时，z 很大就溢出、z 很小就下溢。改为先取 m = max(z)，计算 m + log Σ e^{z_k - m}，指数项始终不超过 1，结果在数学上完全不变但数值安全，是 Softmax 交叉熵稳定实现的基础。

## 有什么用

- 实现稳定的 Softmax 交叉熵损失
- 任何需要对指数和取对数的数值计算

## 关键要点

- Softmax 交叉熵可恒等化为 -z_y + log Σ e^{z_k}
- 减去最大值 m 后指数项最大为 1，不会溢出
- 数学结果与原式相同，仅改变计算路径
- 深度学习框架在 from_logits=True 内部自动完成

## 边界与易混淆

只是数值稳定化的实现技巧，不改变损失定义；课程仅提及未展开推导。

## 关联

- [[合并激活与损失的损失计算（from_logits）]] — 组合使用
- [[Softmax 函数]] — 前置知识

## 自测

log-sum-exp 为什么要先减去最大值？::让每个指数项 e^{z_k - m} 都不超过 1，避免 e^{z_k} 溢出或下溢，同时数学结果保持不变。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p68 3.4 Softmax的改进实现](https://www.bilibili.com/video/BV1Pa411X76s?p=68) · 2026-11-30

---
term: 期望回报（Expected Return）
aliases: [expected return, 期望收益, E[G_t], 期望累积奖励]
kind: metric
domain: 机器学习
tags: [概念/metric, 领域/机器学习]
stage: "P142 · 2.4 random stochastic environment（可选）"
order: 142
created: 2026-11-30
updated: 2026-11-30
---

# 期望回报（Expected Return）

> 别名：expected return、期望收益、E[G_t]、期望累积奖励

**同一策略下所有可能轨迹折扣回报的统计平均值。**

## 解释

随机环境中同一策略会产生多条轨迹，每条轨迹的 return 是随机变量；强化学习目标不是最大化某次采样的 return，而是最大化其期望。期望回报可通过对大量轨迹的 discounted return 求平均来估计。

## 有什么用

- 随机 MDP 的策略评估与优化目标
- 比较不同策略的平均长期收益

## 关键要点

- 目标写作 max_π E_π[Σ γ^k R_{t+k+1}]
- 单条轨迹 return 不能代表策略好坏
- 期望存在通常要求 γ∈[0,1) 或 episodic 任务
- 随机环境下 Bellman 方程因此含期望算子

## 边界与易混淆

期望回报是统计平均目标；若只关心单次实现或风险敏感目标，需另设效用函数。

## 关联

- [[回报（Return）]] — 前置知识
- [[随机环境（Stochastic Environment）]] — 组合使用
- [[最优策略]] — 组合使用
- [[折扣因子]] — 组合使用
- [[轨迹（Trajectory）]] — 前置知识

## 自测

为什么随机强化学习不能直接最大化一次试验的 return？::因为同一策略的 return 是随机变量，单次采样波动大，应最大化多次轨迹的平均值即期望回报。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p142 2.4 random stochastic environment（可选）](https://www.bilibili.com/video/BV1Pa411X76s?p=142) · 2026-11-30

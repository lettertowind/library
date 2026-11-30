---
term: 随机环境（Stochastic Environment）
aliases: [stochastic environment, 随机MDP, stochastic MDP, 随机马尔可夫决策过程, 随机环境]
kind: concept
domain: 机器学习
tags: [概念/concept, 领域/机器学习]
stage: "P142 · 2.4 random stochastic environment（可选）"
order: 142
created: 2026-11-30
updated: 2026-11-30
---

# 随机环境（Stochastic Environment）

> 别名：stochastic environment、随机MDP、stochastic MDP、随机马尔可夫决策过程

**同一状态—动作对可能产生多个随机下一状态的环境。**

## 解释

在随机环境中，动作执行结果不唯一，而由转移概率 P(s'|s,a) 描述；典型如火星车打滑、风力扰动。随机 MDP 常用五元组 (S,A,P,R,γ) 建模，策略可写为 π(a|s)。它用于现实环境结果不可靠时仍做最优序贯决策。

## 有什么用

- 机器人控制中动作执行有误差
- 环境动力学含随机扰动的序贯决策

## 关键要点

- 随机性由概率模型描述，不等于模型未知
- 转移概率 P(s'|s,a) 给出下一状态分布
- 同一策略下可能产生多条轨迹和不同回报
- 滑步概率趋近 0 时退化为确定性 MDP

## 边界与易混淆

适用于转移概率已知或可由模型给出的随机 MDP；若 P 未知，需 model-free RL 或探索估计方法。

## 关联

- [[马尔可夫决策过程（MDP）]] — 下位概念
- [[状态转移概率]] — 前置知识
- [[滑步概率（Misstep Probability）]] — 组合使用
- [[期望回报（Expected Return）]] — 组合使用
- [[策略（policy）]] — 组合使用

## 自测

随机环境与确定性环境的根本区别体现在哪个量上？::下一状态是否由 (s,a) 唯一确定，即是否存在 P(s'|s,a) 的随机分布。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p142 2.4 random stochastic environment（可选）](https://www.bilibili.com/video/BV1Pa411X76s?p=142) · 2026-11-30

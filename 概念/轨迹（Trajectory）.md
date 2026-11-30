---
term: 轨迹（Trajectory）
aliases: [trajectory, 状态序列, 奖励序列, 采样轨迹]
kind: concept
domain: 机器学习
tags: [概念/concept, 领域/机器学习]
stage: "P142 · 2.4 random stochastic environment（可选）"
order: 142
created: 2026-11-30
updated: 2026-11-30
---

# 轨迹（Trajectory）

> 别名：trajectory、状态序列、奖励序列、采样轨迹

**智能体按策略与环境交互产生的一串状态、动作和奖励。**

## 解释

在随机环境中，同一策略从同一状态出发也可能采样出不同轨迹，例如火星车全部成功、滑步重试或滑向另一目标。轨迹用于计算单次 return，多条轨迹用于估计期望回报。

## 有什么用

- 策略评估时采样回报
- 展示随机环境下结果的不确定性

## 关键要点

- 轨迹由状态序列、动作序列和奖励序列组成
- 同一策略可产生多条不同轨迹
- 每条轨迹对应一个 return 样本
- 大量轨迹平均可估计期望回报

## 边界与易混淆

单条轨迹只是随机过程的一次实现，不能直接等同于策略的期望表现。

## 关联

- [[期望回报（Expected Return）]] — 组合使用
- [[策略（policy）]] — 组合使用
- [[随机环境（Stochastic Environment）]] — 组合使用
- [[回报（Return）]] — 组合使用

## 自测

同一策略下为什么会出现不同轨迹？::因为环境转移是随机的，同一状态—动作对可能以不同概率到达不同下一状态。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p142 2.4 random stochastic environment（可选）](https://www.bilibili.com/video/BV1Pa411X76s?p=142) · 2026-11-30

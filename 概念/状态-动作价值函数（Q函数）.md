---
term: 状态-动作价值函数（Q函数）
aliases: [Q函数, Q(s,a), state-action value function, action value function]
kind: concept
domain: 机器学习
tags: [概念/concept, 领域/机器学习]
stage: "P145 · 3.3 学习状态值函数"
order: 145
created: 2026-11-30
updated: 2026-11-30
---

# 状态-动作价值函数（Q函数）

> 别名：Q函数、Q(s,a)、state-action value function、action value function

**在策略 π 下从状态 s 执行动作 a 后能获得的期望折扣回报**

## 解释

Q(s,a) 给每个「状态—动作」对打分，衡量这个动作有多好。有了它，最优策略就是每个状态选 Q 值最大的动作，从而把「如何决策」转化为「如何准确估计 Q」。

## 有什么用

- 离散动作空间中的动作选择依据
- 作为 DQN 等算法的学习目标

## 关键要点

- 本课用参数为 W,b 的神经网络 Q_{W,b}(s,a) 近似它
- 输入为 (s,a) 拼接向量（Lunar Lander 中是 12 维），输出一个标量
- 动作选择规则 a*=argmax_a Q(s,a)，需对每个动作各算一次
- 示例网络：两个 64 单元隐藏层 + 1 个输出单元
- 它与 Bellman 方程构成自洽关系，是训练的出发点

## 边界与易混淆

Q(s,a) 的值依赖所评估的策略 π；不同策略下的 Q 不可直接比较。动作连续时无法穷举 argmax。

## 关联

- [[贝尔曼方程]] — 组合使用
- [[DQN（Deep Q-Network）]] — 组合使用
- [[最优策略]] — 组合使用
- [[状态]] — 前置知识

## 自测

已知 Q(s, nothing)=1.2、Q(s, left)=0.8、Q(s, main)=12.5、Q(s, right)=0.3，贪心策略会选哪个动作？为什么？::选 main（点火主引擎），因为它的 Q 值最大，argmax 取到它。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p145 3.3 学习状态值函数](https://www.bilibili.com/video/BV1Pa411X76s?p=145) · 2026-11-30

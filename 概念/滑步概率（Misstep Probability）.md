---
term: 滑步概率（Misstep Probability）
aliases: [misstep probability, 滑步概率, 误步概率]
kind: metric
domain: 机器学习
tags: [概念/metric, 领域/机器学习]
stage: "P142 · 2.4 random stochastic environment（可选）"
order: 142
created: 2026-11-30
updated: 2026-11-30
---

# 滑步概率（Misstep Probability）

> 别名：misstep probability、滑步概率、误步概率

**命令机器人朝某方向时实际滑向相反方向的概率。**

## 解释

在火星车示例中，misstep probability=0.1 表示 90% 按指令、10% 反向；增大到 0.4 则控制可靠性下降。它把环境随机性参数化，便于实验观察对最优期望回报和 Q 值的影响。

## 有什么用

- 参数化随机环境的动作可靠性
- 实验分析随机性对最优策略价值的影响

## 关键要点

- 值越大，动作执行越不可靠
- 越大通常使最优期望回报与 Q(s,a) 降低
- 趋近 0 时随机 MDP 退化为确定性 MDP
- 在 optional lab 中可直接修改该参数观察变化

## 边界与易混淆

该参数是示例中的简化建模，只描述“按指令/反向”二项结果，不覆盖所有真实扰动。

## 关联

- [[随机环境（Stochastic Environment）]] — 组合使用
- [[状态转移概率]] — 组合使用
- [[火星车示例（Mars rover）]] — 组合使用

## 自测

把 misstep probability 从 0.1 调到 0.4，最优期望回报通常会怎样变化，为什么？::通常下降，因为机器人按指令运动的概率从 90% 降到 60%，控制能力变弱。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p142 2.4 random stochastic environment（可选）](https://www.bilibili.com/video/BV1Pa411X76s?p=142) · 2026-11-30

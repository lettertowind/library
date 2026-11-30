---
term: 多输出 Q 网络
aliases: [Multi-output Q-network, vector-valued Q-network, 多输出架构, all-actions Q network]
kind: model
domain: 机器学习
tags: [概念/model, 领域/机器学习]
stage: "P146 · 3.4 算法改进：改进的神经网络架构"
order: 146
created: 2026-11-30
updated: 2026-11-30
---

# 多输出 Q 网络

> 别名：Multi-output Q-network、vector-valued Q-network、多输出架构、all-actions Q network

**输入状态、一次前向输出所有离散动作 Q 值的 DQN 网络架构。**

## 解释

它让单个网络共享隐藏层，在输出层为每个离散动作设一个输出单元。给定状态只需一次推理即可得到全部动作的 Q 值并取最大。用于替代原“状态+动作输入、单 Q 输出”架构，提升动作选择和 Bellman 目标计算效率。

## 有什么用

- 离散动作空间的 DQN 实现
- 需要频繁计算 max_a Q(s,a) 的强化学习任务

## 关键要点

- 输入仅状态，输出维度等于离散动作数
- 动作选择只需 1 次 inference 再 argmax
- Bellman 目标中的 max_{A'} Q(S',A') 也只需 1 次 inference
- 多个输出共享隐藏层，不是每个动作一个独立网络
- 要求动作空间有限且可枚举

## 边界与易混淆

不直接适用于连续动作空间或极大规模动作空间；它只改变输出组织方式，不改变 Bellman 拟合目标。

## 关联

- [[DQN（Deep Q-Network）]] — 上位概念
- [[神经网络架构]] — 上位概念
- [[动作集合（action set）]] — 前置知识
- [[状态-动作价值函数（Q函数）]] — 组合使用
- [[推理（inference）]] — 前置知识

## 自测

多输出 Q 网络为什么能把“每个状态 4 次推理”降为 1 次？::因为网络输入仅状态，输出层 4 个单元共享一次前向计算，同时给出 4 个动作的 Q 值。
多输出架构是否改变了 Bellman 目标公式？::没有，仍是 R(S)+γmax_{A'}Q(S',A')，只是 max 所需 Q 值由一次推理得到。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p146 3.4 算法改进：改进的神经网络架构](https://www.bilibili.com/video/BV1Pa411X76s?p=146) · 2026-11-30

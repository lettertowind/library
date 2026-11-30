---
term: CPU
aliases: [central processing unit, 中央处理器]
kind: concept
domain: 计算机/硬件/处理器
tags: [概念/concept, 领域/计算机]
stage: "P22 · 1.2 向量化-part-1"
order: 22
created: 2026-11-30
updated: 2026-11-30
---

# CPU

> 别名：central processing unit、中央处理器

**中央处理器，执行通用计算的核心硬件。**

## 解释

CPU 是普通计算机的主处理器，执行程序指令并承担大部分通用计算。现代 CPU 具备多核和 SIMD 等并行能力，NumPy 等库可在 CPU 上直接利用这些能力加速向量运算。

## 有什么用

- 运行 Python/NumPy 数值计算
- 作为与 GPU 对比的通用计算硬件

## 关键要点

- 负责通用计算和程序指令执行。
- 现代 CPU 有多核与 SIMD 并行能力。
- 向量化在普通 CPU 上已能获得加速。
- GPU 不是向量化的必需条件。

## 边界与易混淆

CPU 并非只能顺序执行；与 GPU 的分工是通用 vs 大规模并行，而非有无并行。

## 关联

- [[GPU]] — 对比项
- [[NumPy]] — 组合使用

## 自测

向量化提速是否必须使用 GPU？::不必，NumPy 在 CPU 上也能利用并行指令加速；GPU 可进一步加速。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p22 1.2 向量化-part-1](https://www.bilibili.com/video/BV1Pa411X76s?p=22) · 2026-11-30

---
term: NumPy
aliases: [numpy, Numerical Python]
kind: tool
domain: 计算机/工具/科学计算
tags: [概念/tool, 领域/计算机]
stage: "P23 · 1.3 向量化-part-2"
order: 23
created: 2026-11-30
updated: 2026-11-30
---

# NumPy

> 别名：numpy、Numerical Python

**Python 的数值计算库，提供 ndarray 数组对象与向量化运算函数。**

## 解释

NumPy 是机器学习代码里最常用的 Python 库，核心是 ndarray：把数字列表变成数组后，加减乘除、点积等运算都能整体执行，不必写 for 循环。课程配套 Lab 就是用它来体验向量化编程与运行计时。

## 有什么用

- 存放特征向量、参数向量、导数项向量
- 用 dot 计算点积与批量线性组合
- 对比向量化与循环实现的运行速度

## 关键要点

- 核心数据结构是 ndarray，一维即向量、二维即矩阵
- 算术运算默认逐元素、整体执行，无需显式循环
- dot 函数一次完成两个向量的点积
- 语法较多，Lab 建议先保存 notebook 当参考手册

## 边界与易混淆

NumPy 只负责数值运算，不含自动求导与建模功能；课程中「数字列表」「numpy arrays」是同一回事，不要误以为列表本身就有向量化能力。

## 关联

- [[NumPy 数组]] — 下位概念
- [[向量化计算]] — 组合使用
- [[向量点积]] — 组合使用

## 自测

同一个点积，用 NumPy 的 dot 和手写 for 循环结果一样，为什么 dot 更快？::dot 由底层优化代码执行，能并行计算逐元素乘积并用专用硬件求和，省掉了 Python 层的循环开销。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p23 1.3 向量化-part-2](https://www.bilibili.com/video/BV1Pa411X76s?p=23) · 2026-11-30

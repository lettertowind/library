---
term: NumPy 数组
aliases: [ndarray, numpy array, numpy arrays, 数组对象]
kind: concept
domain: Numpy
tags: [概念/concept, 领域/Numpy]
stage: "P23 · 1.3 向量化-part-2"
order: 23
created: 2026-11-30
updated: 2026-11-30
---

# NumPy 数组

> 别名：ndarray、numpy array、numpy arrays、数组对象

**NumPy 中元素类型统一的多维数组，是向量化运算的数据载体。**

## 解释

Python 列表存的是任意对象的指针，做算术得靠循环；ndarray 元素同类型、内存连续，所以整表加减、乘标量都能由 C 层一次性处理。把参数 W 和导数项 D 放进数组，才有了 W - 0.1*D 这种写法。

## 有什么用

- 存储参数向量 W、导数向量 D、特征向量 X
- 承载点积、整体加减乘等向量化运算

## 关键要点

- 元素同类型、内存连续，是高效整体运算的基础
- 一维数组即向量，二维即矩阵
- 与 Python 列表的关键差别：数组支持整体算术运算
- 课程中口语称「数字列表」为 numpy arrays

## 边界与易混淆

数组之间做逐元素运算要求形状匹配，点积还要求维数一致；把列表直接参与数组运算前需先转换。

## 关联

- [[NumPy]] — 上位概念
- [[Numpy 二维数组]] — 下位概念
- [[向量化计算]] — 前置知识

## 自测

为什么 Python 列表不能直接整体减 0.1 乘某数组，而 NumPy 数组可以？::ndarray 元素同类型、内存连续，算术由底层统一按元素处理；list 只能靠 Python 层循环逐项算。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p23 1.3 向量化-part-2](https://www.bilibili.com/video/BV1Pa411X76s?p=23) · 2026-11-30

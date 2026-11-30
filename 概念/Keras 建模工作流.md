---
term: Keras 建模工作流
aliases: [TensorFlow 建模流程, Sequential 工作流, 建模五步]
kind: method
domain: 机器学习/深度学习框架
tags: [概念/method, 领域/机器学习]
stage: "P52 · 3.3 搭建一个神经网络"
order: 52
created: 2026-11-30
updated: 2026-11-30
---

# Keras 建模工作流

> 别名：TensorFlow 建模流程、Sequential 工作流、建模五步

**准备数据→声明层→Sequential 串联→compile→fit→predict 的固定建模流程。**

## 解释

这是 TensorFlow/Keras 中搭一个神经网络的标准套路：先把训练输入组织成矩阵 X、标签组织成数组 y，再按结构声明 Dense 层，用 Sequential 顺序串联，compile 配置训练参数，fit 在数据上拟合，最后 predict 对新样本推理。层数从两层扩到三层时，这套流程的代码结构基本不变。

## 有什么用

- 快速搭建前馈神经网络原型
- 把层按顺序堆叠的常规分类/回归任务

## 关键要点

- 数据先行：输入为 NumPy 矩阵 X（样本数×特征数），标签为数组 y
- 层在 Sequential 中按顺序声明，前一层输出自动成为后一层输入
- compile 只做配置，fit 才真正训练，predict 只做推理，三者职责不重叠
- 网络加深时只改层列表，compile/fit/predict 调用方式不变

## 边界与易混淆

仅适用于层可线性堆叠的网络；多输入、分支、跳跃连接等结构需要函数式 API，本素材未涉及。

## 关联

- [[Sequential 模型]] — 组合使用
- [[Dense 层]] — 组合使用
- [[model.compile]] — 组合使用
- [[model.fit]] — 组合使用
- [[model.predict]] — 组合使用

## 自测

把这套流程从两层网络换成三层网络，需要改哪些代码？::只需在 Sequential 的层列表里多声明一层，compile/fit/predict 的调用方式保持不变。
compile 和 fit 的分工是什么？::compile 配置训练相关参数（损失、优化器等），fit 才真正用数据训练模型参数。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p52 3.3 搭建一个神经网络](https://www.bilibili.com/video/BV1Pa411X76s?p=52) · 2026-11-30

---
term: Keras 函数式 API
aliases: [Functional API, tf.keras.Model, Model(inputs=, outputs=)]
kind: tool
domain: 机器学习/深度学习框架
tags: [概念/tool, 领域/机器学习]
stage: "P130 · 3.5 基于内容过滤的TensorFlow实现"
order: 130
created: 2026-11-30
updated: 2026-11-30
---

# Keras 函数式 API

> 别名：Functional API、tf.keras.Model、Model(inputs=, outputs=)

**通过显式声明输入张量与输出张量来定义任意拓扑结构的 Keras 建模接口**

## 解释

用 tf.keras.Model(inputs=[...], outputs=...) 把各层当作函数连接起来，支持多输入、多输出、分支与层共享。双塔模型正需要两个独立输入分支再在 Dot 层汇合，因此必须用它而不是顺序堆叠。

## 有什么用

- 构建双塔等多输入模型
- 定义分支、残差、多任务输出网络
- 把已有层组合成可训练模型

## 关键要点

- 以输入张量和输出张量描述计算图，结构不受线性限制
- 天然支持多输入多输出与层共享
- 是双塔模型唯一可行的 Keras 建模方式
- 定义完模型后仍需 compile 与 fit

## 边界与易混淆

结构简单的单输入单输出网络用 Sequential 更省事；函数式 API 写起来更啰嗦。

## 关联

- [[Keras]] — 上位概念
- [[Sequential 模型]] — 对比项
- [[双塔模型]] — 组合使用
- [[model.compile]] — 前置知识

## 自测

为什么双塔模型不能只用 Sequential 构建？::Sequential 只能把层线性堆叠成一条链，无法表达两个独立输入分支再汇合的结构。
在函数式 API 中，什么决定了一个模型的输入输出？::Model(inputs=..., outputs=...) 中传入的输入张量列表和输出张量。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p130 3.5 基于内容过滤的TensorFlow实现](https://www.bilibili.com/video/BV1Pa411X76s?p=130) · 2026-11-30

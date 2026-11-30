---
term: Sequential 模型
aliases: [tf.keras.Sequential, Sequential, 顺序模型]
kind: tool
domain: 机器学习/深度学习框架
tags: [概念/tool, 领域/机器学习]
stage: "P67 · 3.3 神经网络的Softmax输出"
order: 67
created: 2026-11-30
updated: 2026-11-30
---

# Sequential 模型

> 别名：tf.keras.Sequential、Sequential、顺序模型

**Keras 中按顺序逐层堆叠的线性模型容器**

## 解释

每层的输出自动成为下一层的输入，适合单输入单输出的前馈网络。构建双塔时可以分别用两个 Sequential 搭出用户塔和物品塔，再用函数式 API 把它们与 Dot 层拼成整体。

## 有什么用

- 快速搭建前馈神经网络
- 作为双塔模型中单个塔的内部结构

## 关键要点

- 只能线性堆叠，无法表达分支
- 单输入单输出的场景下代码最简洁
- 塔内部用它、塔之间用函数式 API 是常见组合
- 每层需给出输入维度或首层指定 input_shape

## 边界与易混淆

不支持多输入、多输出与层共享；这类需求必须改用函数式 API。

## 关联

- [[Keras]] — 上位概念
- [[Keras 函数式 API]] — 对比项
- [[Dense 层]] — 组合使用
- [[双塔模型]] — 组合使用

## 自测

双塔模型里 Sequential 和函数式 API 分别用在哪一层？::Sequential 用来搭每个塔内部；函数式 API 用来把两个塔和 Dot 层拼成整体模型。
什么情况下 Sequential 就不够用了？::需要多输入、多输出、分支结构或层共享的时候。


### 补充 · 2026-11-30

用 Sequential 依次 add 各层即可定义前馈网络，层间数据流是单线的。本例依次堆叠 25 个 ReLU 单元、15 个 ReLU 单元、10 个 Softmax 单元，直接对应前向传播中 A^[1]、A^[2]、A^[3] 的计算。

- 层按添加顺序依次计算，前一层的输出是后一层的输入
- 每层需指定单元数与激活函数
- 无法表达跳跃连接、多输入多输出等复杂拓扑
为什么 Sequential 里的顺序本身就有语义？::因为它定义了数据流方向，层序即前向传播的计算顺序，调换层序会得到完全不同的网络。
- 出处：[(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p67 3.3 神经网络的Softmax输出](https://www.bilibili.com/video/BV1Pa411X76s?p=67) · 2026-11-30

Sequential 只负责声明「这些层依次连接」，连接后由 TensorFlow 自动完成前向传播与推理调用。它不改变 z^[l]=W^[l]a^[l-1]+b^[l]、a^[l]=g^[l](z^[l]) 的数学本质，只是把逐层显式计算的样板代码省掉。构造时既可以先建变量再传入，也可以直接把层写进列表。

- 紧凑写法：model = Sequential([Dense(3, activation='sigmoid'), Dense(1, activation='sigmoid')])
- 串联后前一层的输出自动作为后一层的输入，不需要手动传激活值
- 训练用 model.fit(x, y)、推理用 model.predict(x_new)，与显式写法等价
用 Sequential 建模型后，为什么调一次 model.predict 就能得到输出？::因为层已在 Sequential 中按顺序串联，框架知道连接关系，调用 predict 时自动完成逐层前向传播。
Sequential 改变了前向传播的数学公式吗？::没有，仍然是逐层做 z=Wa+b 再套激活函数，只是把计算交给框架执行。
- 出处：[(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p52 3.3 搭建一个神经网络](https://www.bilibili.com/video/BV1Pa411X76s?p=52) · 2026-11-30

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p130 3.5 基于内容过滤的TensorFlow实现](https://www.bilibili.com/video/BV1Pa411X76s?p=130) · 2026-11-30

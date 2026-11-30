# 课程笔记：Softmax 的改进实现

## 1. 课程主题与核心结论

本节讨论如何改进含 Softmax 输出层的神经网络实现。上一节实现的 Softmax 网络在概念上正确且通常可以运行，但直接分步计算激活值与损失函数可能引入数值舍入误差；更推荐的做法是让 TensorFlow 将 Softmax 激活函数与交叉熵损失合并计算，即使用 `from_logits=True`，以提高数值稳定性。

核心结论：

- 浮点数在计算机中只能以有限精度存储，不同计算顺序可能导致不同的数值舍入误差。
- Logistic Regression 中，将 Sigmoid 激活与 Binary Cross Entropy 合并为单个损失计算，可减少舍入误差。
- Softmax 多类别分类中，将 Softmax 与交叉熵损失合并计算，可避免直接计算 \(e^{z_j}\) 时出现过大或过小数值。
- 改进后输出层改为线性激活，网络输出的是 logits \(z_1,\dots,z_{10}\)，而不是概率 \(a_1,\dots,a_{10}\)；若需要概率，仍需显式通过 Softmax 或 Sigmoid 映射。

## 2. 数值舍入误差的动机示例

本节主题句：计算机浮点运算的有限精度会使数学上等价的表达式产生不同数值结果，因此损失函数的实现方式会影响数值准确性。

定义：数值舍入误差（numerical round-off error）指由于计算机使用有限位数表示实数，在运算过程中对结果进行舍入而产生的误差。

讲师给出两个在数学上相等的表达式：

\[
x=\frac{2}{10000}=0.0002
\]

以及

\[
x=\left(1+\frac{1}{10000}\right)-\left(1-\frac{1}{10000}\right)
\]

理论上：

\[
\left(1+\frac{1}{10000}\right)-\left(1-\frac{1}{10000}\right)
=1+\frac{1}{10000}-1+\frac{1}{10000}
=\frac{2}{10000}
\]

实例记录：

- 第一组计算直接令 \(x=\frac{2}{10000}\)，并打印较多小数位，结果看起来较正常。
- 第二组计算先求 \(1+\frac{1}{10000}\)，再求 \(1-\frac{1}{10000}\)，最后相减；打印结果显示结果略有偏差，说明存在数值舍入误差。
- 原因：计算机只有有限内存来存储每个浮点数，计算顺序与中间量的表示精度会影响最终结果。

该示例用于类比 Softmax 损失实现：若坚持先显式计算中间概率 \(a_j\)，再计算 \(-\log a_j\)，可能不如让 TensorFlow 对完整表达式进行重排和稳定计算。

## 3. Logistic Regression 中的启发

本节主题句：Logistic Regression 的损失函数可以通过将输出激活函数与交叉熵损失合并，让 TensorFlow 重新排列计算项，从而提高数值精度。

定义与符号：

- 设线性输出为 \(z\)。
- Sigmoid 激活函数为
  \[
  a=g(z)=\sigma(z)=\frac{1}{1+e^{-z}}
  \]
- 二分类交叉熵损失可写为
  \[
  L(y,a)=-\left[y\log a+(1-y)\log(1-a)\right]
  \]
  其中 \(y\in\{0,1\}\) 为真实标签。

原始实现方式：

- 先计算输出激活：
  \[
  a=\frac{1}{1+e^{-z}}
  \]
- 再计算损失：
  \[
  L(y,a)=-\left[y\log a+(1-y)\log(1-a)\right]
  \]
- 这相当于强制 TensorFlow 显式计算中间量 \(a\)，类似前面示例中强制计算 \(1+\frac{1}{10000}\) 和 \(1-\frac{1}{10000}\) 再相减。

改进实现方式：

- 输出层只使用线性激活，得到 \(z\)，即 logits。
- 将 Sigmoid 与 Binary Cross Entropy 合并到损失函数中指定，并使用 `from_logits=True`。
- 代码概念形式为：输出层 `activation='linear'`，损失函数使用 `BinaryCrossentropy(from_logits=True)`。
- 转录中的 `from logis equals true` 即 TensorFlow 参数 `from_logits=True`。
- 此时 TensorFlow 可将损失表达式中的项重新排列，避免显式计算 \(a\) 作为中间量，从而得到更数值准确的损失计算。

术语定义：logits 指未经过 Sigmoid 或 Softmax 激活的线性输出值；在 Logistic Regression 中，logits 就是 \(z\)。

讲师说明：

- 对 Logistic Regression 而言，原实现通常也能正常工作，数值舍入误差一般不算严重。
- 但推荐使用合并后的实现，因为数值上更准确。
- 缺点是代码可读性下降，乍看不如先算 \(a\) 再算损失直观。
- 若阅读他人代码看到 `from_logits=True`，应理解其概念上等价于“先激活再计算损失”，只是数值计算更稳定。

## 4. Softmax 的原始实现与改进实现

本节主题句：Softmax 多类别分类可将 Softmax 激活与交叉熵损失合并，让 TensorFlow 使用更稳定的计算方式，避免 \(e^{z_j}\) 过大或过小导致的数值问题。

定义与符号：

- 设网络最终线性输出为 \(z_1,\dots,z_{10}\)，对应 10 个类别。
- Softmax 输出为
  \[
  a_j=\frac{e^{z_j}}{\sum_{k=1}^{10} e^{z_k}},\quad j=1,\dots,10
  \]
- 若真实类别为第 \(y\) 类，则损失为
  \[
  L=-\log a_y
  \]
- 若使用 one-hot 标签 \(y_j\)，则等价写为
  \[
  L=-\sum_{j=1}^{10} y_j\log a_j
  \]
  视频中以“真实类别对应的某一个 \(a_j\) 的负对数”描述。

原始实现步骤：

- 先计算 Softmax 激活：
  \[
  a_1,\dots,a_{10}=g(z_1,\dots,z_{10})
  \]
  其中
  \[
  a_j=\frac{e^{z_j}}{\sum_{k=1}^{10} e^{z_k}}
  \]
- 再根据真实标签 \(y\) 取对应的 \(a_y\)，计算：
  \[
  L=-\log a_y
  \]
- 该实现分两步完成：先得到概率向量，再计算交叉熵损失。

改进实现步骤：

- 输出层使用线性激活，只输出 \(z_1,\dots,z_{10}\)。
- 将 Softmax 激活与交叉熵损失合并到损失函数中，使用 `from_logits=True`。
- 代码概念形式为：输出层 `activation='linear'`，损失函数使用 `SparseCategoricalCrossentropy(from_logits=True)`。
- TensorFlow 可直接接收 logits \(z_1,\dots,z_{10}\)，并重新排列项，以更数值准确的方式计算损失。

关键恒等变换：

\[
-\log a_y
=-\log\left(\frac{e^{z_y}}{\sum_{k=1}^{10} e^{z_k}}\right)
=-z_y+\log\left(\sum_{k=1}^{10} e^{z_k}\right)
\]

该变换说明：交叉熵损失不必先显式算出 \(a_y\) 再取对数；可以直接利用 logits 进行重排计算。实际稳定实现通常采用与 log-sum-exp 相关的计算方式。

数值稳定性直觉：

- 若某个 \(z_j\) 很小，则 \(e^{z_j}\) 可能非常小。
- 若某个 \(z_j\) 很大，则 \(e^{z_j}\) 可能非常大。
- 直接计算 Softmax 再取对数，可能涉及非常小或非常大的中间数。
- 通过重排表达式，TensorFlow 可避免部分过大或过小中间量，从而得到更准确的损失。

## 5. 改进 Softmax 算法的规范化描述

算法名称：基于 logits 的 Softmax 交叉熵改进实现。

- **目标**：在多类别互斥分类中，使用 Softmax 输出层并稳定计算交叉熵损失，减少数值舍入误差。
- **假设**：每个样本属于且仅属于一个类别；共有 \(K=10\) 个类别；网络最终线性输出为 logits \(z_1,\dots,z_{10}\)；真实类别索引为 \(y\in\{1,\dots,10\}\)。
- **步骤**：
  - 网络最后一层使用线性激活，输出 \(z_1,\dots,z_{10}\)，不显式输出 Softmax 概率。
  - 将 \(z_1,\dots,z_{10}\) 直接送入带 `from_logits=True` 的交叉熵损失函数。
  - 由损失函数内部完成 Softmax 与交叉熵的合并计算，等价于计算
    \[
    L=-z_y+\log\left(\sum_{k=1}^{10} e^{z_k}\right)
    \]
    但采用数值更稳定的重排方式。
- **代价函数**：
  \[
  L=-\log a_y
  =-\log\left(\frac{e^{z_y}}{\sum_{k=1}^{10} e^{z_k}}\right)
  \]
  其中 \(a_j=\frac{e^{z_j}}{\sum_{k=1}^{10} e^{z_k}}\)。
- **适用条件**：多类别分类（multi-class classification），类别互斥，每个样本只有一个真实类别。视频结尾提到的 multi-label classification 属于另一类问题，本视频未展开。

对应 Logistic Regression 改进算法：

- **目标**：二分类任务中稳定计算 Sigmoid 交叉熵损失。
- **假设**：网络最终线性输出为 \(z\)；真实标签 \(y\in\{0,1\}\)。
- **步骤**：输出层使用线性激活得到 \(z\)；损失函数使用 `BinaryCrossentropy(from_logits=True)`，由 TensorFlow 内部合并 Sigmoid 与交叉熵。
- **代价函数**：
  \[
  L(y,z)=-\left[y\log\sigma(z)+(1-y)\log(1-\sigma(z))\right]
  \]
  其中 \(\sigma(z)=\frac{1}{1+e^{-z}}\)。
- **适用条件**：二分类 Logistic Regression 或二分类神经网络输出层。

## 6. 输出层语义的变化与注意事项

本节主题句：改进实现改变了最终层输出的语义，必须区分“logits”与“概率”。

要点记录：

- 原始 Softmax 实现中，最终层输出概率 \(a_1,\dots,a_{10}\)。
- 改进实现中，最终层改为线性激活，输出 \(z_1,\dots,z_{10}\)，即 logits。
- 改进代码在概念上与原始实现等价，但数值上更准确；缺点是代码可读性较差。
- 若需要实际概率，必须显式对 logits 进行映射：
  - Softmax 多类别：对 \(z_1,\dots,z_{10}\) 应用 Softmax 得到 \(a_1,\dots,a_{10}\)。
  - Logistic Regression 二分类：对 \(z\) 应用 Sigmoid 得到概率 \(a=\sigma(z)\)。
- 讲师指出，对 Logistic Regression 也需注意：若将输出激活函数与损失函数合并，则要获得概率时，仍需把输出值通过 Logistic 函数映射。
- 常见误解：使用 `from_logits=True` 并不是改变模型预测含义，而是改变损失函数的数值计算方式；网络仍在学习相同的分类任务。

## 7. 方法对比与边界情况

本节主题句：两种实现概念等价，但数值稳定性、可读性和使用方式不同。

对比记录：

- 原始实现：
  - 先显式计算激活值，再计算损失。
  - 代码较直观、可读性较好。
  - Logistic Regression 中通常误差不严重；Softmax 中数值舍入问题可能更明显。
- 改进实现：
  - 输出层使用线性激活，损失函数接收 logits 并使用 `from_logits=True`。
  - 数值上更准确，适合 Softmax 等可能涉及指数运算的场景。
  - 代码可读性下降，需要理解 logits 与合并损失的含义。

边界情况：

- \(z_j\) 很小：\(e^{z_j}\) 可能非常小。
- \(z_j\) 很大：\(e^{z_j}\) 可能非常大。
- 直接计算 Softmax 概率再取对数，可能放大上述数值问题；合并损失并重排计算可缓解。
- 多类别互斥分类适用 Softmax；多标签分类是另一种分类问题，视频结尾仅作预告，未在本节展开。

## 8. 本节结论

本节说明：含 Softmax 输出层的神经网络虽然可用“先算 Softmax 概率，再算交叉熵”的两步实现，但更推荐使用“线性输出层 + 合并 Softmax 与交叉熵损失 + `from_logits=True`”的实现。该实现让 TensorFlow 有机会重排计算项，减少浮点舍入误差，尤其能避免 Softmax 中指数项过大或过小带来的数值不稳定。代价是代码可读性略差，并且最终层输出由概率变为 logits；若需概率，必须额外应用 Softmax 或 Sigmoid。视频最后预告下一节将讨论 multi-label classification。
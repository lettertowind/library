# P64 2.3 为什么模型需要激活函数

## 1. 核心结论

**主题句：** 神经网络需要 activation function，并且隐藏层通常不能全部使用 linear activation function；否则网络的复合变换仍退化为线性模型，深度带来的表达能力被抵消。

- 若神经网络所有神经元均使用 linear activation function，则无论网络有多少层，整体前向传播仍等价于 linear regression。
- 若所有隐藏层使用 linear activation function，而输出层使用 logistic activation function，则整体等价于 logistic regression。
- 因此，常见经验规则是：不要在 hidden layers 中使用 linear activation function；隐藏层通常使用 ReLU activation function 等非线性激活函数即可。
- 输出层是否使用线性激活取决于任务：回归任务可使用线性输出；二分类任务使用 logistic activation function；多分类任务将在后续内容中讨论。

## 2. 符号、术语与定义

**主题句：** 为分析激活函数的作用，需要先明确神经网络各层符号、activation function 的定义以及线性激活的含义。

- **Activation function**：记作 \(g(z)\)，作用于某一层的线性组合 \(z\) 上，产生该层输出。
- **Linear activation function**：定义为
  \[
  g(z)=z.
  \]
  即激活函数不引入任何非线性变换。
- **Hidden layer**：位于输入层与输出层之间的层，其输出作为下一层输入。
- **Output layer**：神经网络的最后一层，其输出为网络预测值。
- 记第 \(l\) 层参数为 \(W^{[l]}, B^{[l]}\)，第 \(l\) 层输出为 \(A^{[l]}\)。在视频的标量示例中简写为 \(W_1,B_1,A_1\)、\(W_2,B_2,A_2\) 等。
- 在该标量示例中，\(W_1,W_2,B_1,B_2,A_1,A_2,X\) 均为标量；推广到一般神经网络时，\(W\) 为矩阵，\(B,A,X\) 为向量，偏置按广播方式相加。
- 线性函数的复合仍为线性函数：线性函数 of 线性函数 is itself a linear function。这是本节等价性推导的线性代数基础。

## 3. 标量单隐藏层网络示例

**主题句：** 视频用一个最简单的单输入、单隐藏单元、单输出单元网络说明：若所有层都使用 linear activation function，则整个网络可折叠为一个线性模型。

### 3.1 实例结构与数据

视频给出的示例数据与结构如下，逐条记录：

- 输入 \(X\) 只是一个数，即标量输入。
- 第一层为隐藏层，只有 1 个隐藏单元，参数为 \(W_1\) 和 \(B_1\)。
- 隐藏层输出为 \(A_1\)，在该示例中 \(A_1\) 只是一个数，即标量。
- 第二层为输出层，只有 1 个输出单元，参数为 \(W_2\) 和 \(B_2\)。
- 输出层输出为 \(A_2\)，在该示例中 \(A_2\) 只是一个数，即标量。
- 该网络的最终输出记作 \(f(X)\)，因此 \(A_2=f(X)\)。
- 该示例没有给出数值样本量；参数 \(W_1,B_1,W_2,B_2\) 均以符号形式出现。
- 设定所有层均使用 linear activation function：
  \[
  g(z)=z
  \]
  对所有 \(z\) 成立。

### 3.2 前向传播推导

隐藏层计算：
\[
A_1=g(W_1X+B_1).
\]
由于 \(g(z)=z\)，因此
\[
A_1=W_1X+B_1.
\]

输出层计算：
\[
A_2=g(W_2A_1+B_2).
\]
再次利用 \(g(z)=z\)，得
\[
A_2=W_2A_1+B_2.
\]

将 \(A_1=W_1X+B_1\) 代入：
\[
A_2=W_2(W_1X+B_1)+B_2.
\]
展开得：
\[
A_2=W_2W_1X+W_2B_1+B_2.
\]

令
\[
W=W_2W_1,\qquad B=W_2B_1+B_2,
\]
则有
\[
A_2=WX+B.
\]

### 3.3 结论与成立前提

- 结论：该单隐藏层神经网络在全部使用 linear activation function 时，输出 \(A_2\) 只是输入 \(X\) 的线性函数。
- 因此，与其使用“1 个隐藏层 + 1 个输出层”的神经网络，不如直接使用线性模型。
- 成立前提：所有层均使用 \(g(z)=z\)；各层之间为标准前向连接；参数维度匹配；偏置项允许存在并可合并到新的偏置 \(B\) 中。
- 该推导说明：只要激活函数是线性的，隐藏层不会引入新的非线性特征，网络深度没有改变模型假设空间。

## 4. 多层神经网络的推广

**主题句：** 上述结论可推广到多层网络：若隐藏层全部线性，则无论多少隐藏层，输出仍可写成输入的线性函数；若输出层再加 logistic activation function，则等价于 logistic regression。

### 4.1 全部层使用 linear activation function

对于多层神经网络，如果所有隐藏层都使用 linear activation function，并且输出层也使用 linear activation function，则整个模型计算出的输出完全等价于 linear regression。

视频中记多层网络输出为 \(A_4\)，则可表示为：
\[
A_4=WX+B
\]
其中 \(W,B\) 是经过多层线性复合后合并得到的参数。

因此，该网络不会比 linear regression 拟合更复杂的函数，也不会学习到比线性函数更复杂的特征。

### 4.2 隐藏层线性、输出层 logistic

若三个隐藏层均使用 linear activation function，而输出层使用 logistic activation function，则整个模型等价于 logistic regression。

此时输出可写成：
\[
A_4=\frac{1}{1+e^{-(WX+B)}}
\]
对某些合并后的参数 \(W,B\) 成立。

因此，该网络不会完成 logistic regression 无法完成的事情。

### 4.3 线性代数解释

该结果来自以下事实：
- 线性函数的线性函数仍然是线性函数。
- 多个线性层复合后，可合并为一个线性变换。
- 因此，若隐藏层全部线性，增加层数不会让网络计算更复杂的特征，也不会让网络学习比线性函数更复杂的函数。

## 5. 线性激活网络的等价性判定

**主题句：** 本节并非给出一个新的训练算法，而是给出一种判定：当隐藏层使用线性激活时，神经网络会退化为哪一个经典模型。

### 5.1 目标

判定一个标准前向神经网络在隐藏层使用 linear activation function 时，是否仍具有超越线性模型或 logistic regression 的表达能力。

### 5.2 假设

- 网络为标准前向全连接网络。
- 每一层先计算线性组合 \(W A+B\)，再逐元素应用 activation function \(g\)。
- 隐藏层均使用 linear activation function \(g(z)=z\)。
- 参数维度匹配，偏置项存在。
- 输出层根据任务选择 linear activation function 或 logistic activation function。

### 5.3 步骤

- 写出第一层：
  \[
  A_1=g(W_1X+B_1)=W_1X+B_1.
  \]
- 写出下一层：
  \[
  A_2=g(W_2A_1+B_2)=W_2A_1+B_2.
  \]
- 将前一层输出代入后一层，反复复合。
- 合并复合后的权重与偏置，例如：
  \[
  W=W_2W_1,\qquad B=W_2B_1+B_2.
  \]
- 若输出层为 linear activation function，得到 \(A_4=WX+B\)。
- 若输出层为 logistic activation function，得到
  \[
  A_4=\frac{1}{1+e^{-(WX+B)}}.
  \]

### 5.4 结论

- 隐藏层线性 + 输出层线性 \(\Rightarrow\) 等价于 linear regression。
- 隐藏层线性 + 输出层 logistic \(\Rightarrow\) 等价于 logistic regression。
- 隐藏层线性不会带来额外的非线性表达能力。

### 5.5 代价函数

本节视频未讨论具体训练算法与代价函数；上述等价性只由网络前向传播的函数形式决定，不依赖于具体代价函数。若将等价后的模型用于训练，则分别沿用 linear regression 或 logistic regression 对应的代价函数。

### 5.6 适用条件

- 结论适用于隐藏层全部使用 linear activation function 的情形。
- 若隐藏层使用非线性 activation function，例如 ReLU activation function，则不能将整个网络简单折叠为单一线性模型。
- 输出层是否线性取决于任务；隐藏层通常不应全部线性。

## 6. 常见误解、边界情况与方法对比

**主题句：** 视频特别强调了几类容易误解的地方：深度不等于复杂度、隐藏层线性通常无益、输出层线性并非绝对错误，以及不同输出层激活对应不同经典模型。

- **常见误解：网络层数越多，模型一定越复杂。**  
  纠正：若所有隐藏层均使用 linear activation function，则层数增加不会增加模型表达能力，整体仍等价于线性模型。

- **常见误解：在隐藏层使用 linear activation function 也能自动学习复杂特征。**  
  纠正：线性函数的复合仍是线性函数，隐藏层不会产生新的非线性特征。

- **边界情况：输出层使用 linear activation function 并不总是错误。**  
  对于回归任务，输出 \(Y\) 可以取负值、正值或非负值时，输出层可以使用线性激活；隐藏层仍应使用非线性激活。

- **边界情况：二分类任务输出层使用 logistic activation function。**  
  当 \(Y\in\{0,1\}\) 时，输出层可使用 logistic activation function；但若隐藏层全部线性，则整体仍等价于 logistic regression。

- **方法对比：linear regression 与全线性神经网络。**  
  全线性神经网络可合并为 \(WX+B\)，因此不会超过 linear regression。

- **方法对比：logistic regression 与“线性隐藏层 + logistic 输出层”网络。**  
  后者可写成
  \[
  \frac{1}{1+e^{-(WX+B)}},
  \]
  因此不会超过 logistic regression。

- **建议：隐藏层不要使用 linear activation function。**  
  视频建议隐藏层使用 ReLU activation function 等非线性激活函数；转录中“real activation function”按课程常见表述应理解为 ReLU activation function。

## 7. 任务类型与后续内容

**主题句：** 本节结束时回顾了已学任务类型，并引出下一节的多类别分类问题。

- 已学习二分类问题：\(Y\in\{0,1\}\)。
- 已学习回归问题：\(Y\) 可以取负值或正值，也可以只取正值或非负值。
- 下一视频将推广分类问题：当 \(Y\) 不只取两个值，而可能取 3 个、4 个、10 个甚至更多类别值时，如何构建神经网络分类模型。
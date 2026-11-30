# 2.1 Sigmoid 激活函数的替代方案

## 1. 课程定位与核心命题

本节的核心命题是：此前在神经网络中，隐藏层与输出层的所有节点均使用 **sigmoid activation function**，但这并非唯一选择；改用其他激活函数可以使神经网络更加强大。此前采用 sigmoid 的原因是：先以 **logistic regression** 为基础，构造大量 logistic regression units，再将它们串联成神经网络。

本节引入并比较三种常用激活函数：

- **Sigmoid activation function**
- **ReLU（Rectified Linear Unit）activation function**
- **Linear activation function**

并提及 **Softmax activation function** 将在本周稍后介绍。

## 2. 符号与术语约定

为便于后续表述，约定如下符号：

- 输入向量记为 $x$，权重记为 $w$，偏置记为 $b$。
- 节点预激活值记为  
  $$
  z = w^{T}x + b
  $$
  视频中也写作 $w \cdot x + b$。
- 激活函数记为 $g(\cdot)$，节点输出记为  
  $$
  a = g(z)
  $$
- 对需求预测例子中用于估计 awareness 的第二个隐藏单元，其输出记为 $a_2$。

常用激活函数的严格定义如下：

- **Sigmoid activation function**  
  $$
  g(z) = \sigma(z) = \frac{1}{1+e^{-z}}
  $$
  其输出通常位于 $0$ 与 $1$ 之间，可解释为概率或二值倾向。

- **ReLU activation function**  
  $$
  g(z) = \max(0,z)
  $$
  其输出范围为 $[0,\infty)$。

- **Linear activation function**  
  $$
  g(z) = z
  $$
  其输出范围为 $(-\infty,\infty)$。

## 3. 动机：需求预测例子中 sigmoid 的局限

本节先以一个需求预测例子说明为何需要考虑 sigmoid 之外的激活函数。该例子来自上一周内容：给定价格、运费、营销材料等信息，尝试预测产品是否具有高可负担性、良好 awareness 和高质量，并据此预测产品是否为 top seller。

视频中逐条给出的逻辑关系可记录如下：

- 输入变量包括：
  - price；
  - shipping cost；
  - marketing material。
- 中间判断包括：
  - 产品是否 highly affordable；
  - awareness 是否良好；
  - 产品质量是否高。
- 最终输出为：
  - 产品是否为 top seller。

其中，awareness 的建模方式存在关键问题。原假设将 awareness 视为二值变量：用户要么知道产品，要么不知道产品；或者用 sigmoid 估计 awareness 的概率，使输出落在 $0$ 到 $1$ 之间。但视频指出，用户对 T-shirt 的 awareness 程度未必是二值的：

- 用户可能只有一点 awareness；
- 用户可能 extremely aware；
- 产品也可能已经 completely viral；
- 因此 awareness 可能是任意非负数值，从 $0$ 一直到非常大的数。

也就是说，awareness 不应被强制建模为二值 $0/1$，也不应仅建模为 $0$ 到 $1$ 之间的概率；它更自然地应取任意非负值。

原先用于计算第二个隐藏单元激活值的公式为：

$$
a_2 = g(z)
$$

其中 $g$ 为 sigmoid function，输出被限制在 $0$ 到 $1$ 之间。若希望 $a_2$ 能够取得更大的正值，就需要将 sigmoid 替换为其他激活函数。

## 4. ReLU 激活函数

ReLU 是本节重点介绍的替代方案。其定义式为：

$$
g(z) = \max(0,z)
$$

分段形式为：

$$
g(z)=
\begin{cases}
0, & z<0 \\
z, & z \ge 0
\end{cases}
$$

其图形特征为：

- 当 $z<0$ 时，函数值为 $0$，图像位于横轴；
- 当 $z \ge 0$ 时，函数值为 $z$，图像为斜率为 $1$ 的 45 度直线；
- 当 $z=0$ 时，$g(0)=0$。

若 $a_2 = g(z)$ 且 $g$ 为 ReLU，则 $a_2$ 可以取 $0$ 或任意非负值。这正好适合 awareness 这类可取非负且可能远大于 $1$ 的中间变量。

该激活函数的名称为 **Rectified Linear Unit**，通常简称为 **ReLU**。视频说明，不必过度追究 “rectified” 与 “linear unit” 的字面含义；这是作者提出该激活函数时使用的名称，深度学习中通常直接称其为 ReLU。

按照「目标—假设—步骤—代价函数—适用条件」组织 ReLU 节点运算如下：

- **目标**：允许隐藏单元输出 $0$ 或任意非负值，突破 sigmoid 输出上界 $1$ 的限制。
- **假设**：节点先计算线性组合 $z=w^{T}x+b$，再对 $z$ 逐元素应用激活函数。
- **步骤**：
  1. 计算预激活值 $z=w^{T}x+b$；
  2. 计算激活输出 $a=\max(0,z)$。
- **代价函数**：本节未定义训练代价函数；ReLU 本身不规定代价函数，代价函数需由具体任务与网络训练目标决定。
- **适用条件**：当中间变量可能非负且需要取较大正值时，例如 awareness 程度；ReLU 也是神经网络隐藏层中非常常用的激活函数。
- **边界情况**：当 $z<0$ 时输出恒为 $0$；当 $z=0$ 时输出为 $0$；当 $z>0$ 时输出等于 $z$。

## 5. Linear 激活函数与“无激活函数”说法

Linear activation function 定义为：

$$
g(z) = z
$$

若节点使用线性激活函数，则节点输出为：

$$
a = g(z) = z = w^{T}x+b
$$

视频指出，使用 linear activation function 时，有时人们会说“没有使用任何激活函数”。原因是：若 $a=g(z)$ 且 $g(z)=z$，则 $a$ 直接等于线性组合 $w^{T}x+b$，看起来如同没有 $g$ 一样。但本课程中仍称其为使用 **linear activation function**，而不是“没有激活函数”。若听到他人使用“no activation function”的说法，其含义通常就是指线性激活函数。

按照「目标—假设—步骤—代价函数—适用条件」组织 linear 节点运算如下：

- **目标**：使节点输出保持为输入的线性组合，不施加非线性压缩或截断。
- **假设**：节点先计算线性组合 $z=w^{T}x+b$。
- **步骤**：
  1. 计算 $z=w^{T}x+b$；
  2. 计算 $a=z$。
- **代价函数**：本节未定义训练代价函数；linear activation 本身不规定代价函数。
- **适用条件**：当希望节点保持线性变换时使用；本节未进一步展开其具体适用场景。
- **常见误解**：所谓“没有激活函数”通常指 $g(z)=z$ 的 linear activation，而不是节点完全不进行激活计算。

## 6. 常用激活函数对比

视频中列出的常用激活函数可总结如下：

| 激活函数 | 公式 | 输出范围 | 主要特点 |
|---|---|---|---|
| Sigmoid | $g(z)=\dfrac{1}{1+e^{-z}}$ | 通常为 $(0,1)$ | 将输出压缩到 $0$ 到 $1$ 之间，可用于概率解释 |
| ReLU | $g(z)=\max(0,z)$ | $[0,\infty)$ | 负值截断为 $0$，非负值保持原值，可输出较大正值 |
| Linear | $g(z)=z$ | $(-\infty,\infty)$ | 等价于恒等映射，常被称为“无激活函数” |
| Softmax | 本节未给出公式 | 本节未展开 | 本周稍后介绍，是另一种激活函数 |

视频强调，这三种激活函数，即 sigmoid、ReLU、linear，可能是神经网络中最为常用的激活函数；利用这些激活函数可以构建丰富而强大的神经网络。至于在构建神经网络时，每个神经元应选择 sigmoid、ReLU 还是 linear activation function，将在下一个视频中讨论。

## 7. 常见误解、边界情况与对比要点

- **误解一：神经网络中必须使用 sigmoid activation function。**  
  视频明确指出，此前所有隐藏层和输出层节点使用 sigmoid，是为了从 logistic regression 单元逐步构建网络；但使用其他激活函数可以使网络更加强大。

- **误解二：awareness 必须建模为二值变量或 $0$ 到 $1$ 的概率。**  
  视频指出，awareness 程度可以是 little、extremely，甚至 completely viral，因此更适合建模为任意非负值。

- **误解三：linear activation function 等于完全没有激活函数。**  
  严格说，linear activation function 是 $g(z)=z$；日常说法中的“没有激活函数”通常指这种恒等映射。

- **边界情况：ReLU 在 $z<0$ 时输出恒为 $0$。**  
  这意味着负的预激活值会被截断为零；当 $z \ge 0$ 时，ReLU 输出等于 $z$。

- **对比：sigmoid 与 ReLU 的输出范围不同。**  
  Sigmoid 将输出限制在 $0$ 到 $1$ 之间；ReLU 允许输出 $0$ 或任意非负值，因此可表示更大的正值。

- **对比：linear 与 ReLU 的非线性不同。**  
  Linear 是恒等映射 $g(z)=z$；ReLU 在 $z<0$ 时截断为 $0$，因此是非线性激活函数。

## 8. 本节结论

本节结论可归纳为：

- 此前使用 sigmoid activation function 是为了从 logistic regression 单元构建神经网络，但它并不是唯一选择。
- 使用其他激活函数可以使神经网络更加强大。
- 当中间变量需要取非负且可能远大于 $1$ 的值时，ReLU $g(z)=\max(0,z)$ 是常用替代方案。
- Linear activation function 为 $g(z)=z$，有时被口语化地称为“没有使用激活函数”。
- 视频还提到 Softmax activation function 将在本周稍后介绍。
- 本节未给出具体样本量、参数取值或数值演算过程；需求预测例子主要以变量关系与定性逻辑呈现。
# 计算图（Computation Graph）课程笔记

本笔记基于吴恩达 DeepLearning.ai 机器学习课程 p73 5.2 节内容整理，主题为计算图及其在神经网络前向传播与反向传播中的作用。计算图是深度学习中的关键思想，也是 TensorFlow、PyTorch 等框架计算神经网络导数的基础。

## 1. 计算图的基本概念与符号约定

本节说明计算图的严格含义及其与普通函数图像的区别。

**定义**：计算图（computation graph）是计算机科学意义下的有向图。图中的节点表示变量、参数、中间量或运算，边表示数据依赖关系或函数依赖关系，箭头表示计算方向。计算图不是以 x 轴、y 轴绘制的函数图像，而是由节点和边组成的计算结构。

**符号约定**：
- 输入特征记为 $x$。
- 网络参数记为 $w$ 与 $b$。
- 网络输出或激活值记为 $a$。
- 真实标签记为 $y$。
- 代价函数记为 $J$。
- 中间变量可记为 $c,d$ 等。
- 偏导数记号 $\frac{\partial J}{\partial v}$ 表示变量 $v$ 发生微小变化时，$J$ 的近似变化率。

计算图的核心作用是把复杂计算分解为若干小步骤，使前向计算和导数计算都可以按节点顺序系统完成。

## 2. 示例神经网络与前向传播

本节给出一个最小神经网络示例，说明如何用计算图表示前向传播。

### 2.1 网络结构

示例网络只有一层，且该层也是输出层，输出层只有一个单元。网络采用线性激活函数，输出为：

$$
a = wx + b
$$

该结构本质上就是线性回归，但被表示为一个具有单个输出单元的神经网络。

给定输出 $a$，代价函数为：

$$
J = \frac{1}{2}(a-y)^2
$$

其中 $a$ 是预测值，$y$ 是真实观测值。转录中出现的“1.5”或“1, half”属于语音识别误差，按课程上下文应为 $\frac{1}{2}$。

### 2.2 单训练样本数据

本示例只使用一个训练样本，具体取值如下：

- 输入：$x = -2$
- 真实输出：$y = 2$
- 参数：$w = 2$
- 参数：$b = 8$

### 2.3 前向传播的分解步骤

将代价函数 $J$ 的计算拆成以下节点：

$$
c = wx
$$

$$
a = c + b
$$

$$
d = a - y
$$

$$
J = \frac{1}{2}d^2
$$

逐步代入数值：

$$
c = wx = 2 \times (-2) = -4
$$

$$
a = c + b = -4 + 8 = 4
$$

$$
d = a - y = 4 - 2 = 2
$$

$$
J = \frac{1}{2}d^2 = \frac{1}{2}\times 2^2 = 2
$$

因此，在该组参数和样本下，代价函数值为 $J=2$。

### 2.4 前向传播算法整理

**目标**：根据输入 $x$、真实值 $y$ 和参数 $w,b$，计算神经网络输出 $a$ 以及代价函数 $J$。

**假设**：计算图是有向无环图；给定参数和样本；本示例为标量、单训练样本、单层单输出、线性激活。

**步骤**：
- 从输入和参数节点开始，按拓扑顺序从左到右计算。
- 先计算 $c=wx$。
- 再计算 $a=c+b$。
- 再计算 $d=a-y$。
- 最后计算 $J=\frac{1}{2}d^2$。

**代价函数**：

$$
J=\frac{1}{2}(a-y)^2=\frac{1}{2}d^2
$$

**适用条件**：前向传播适用于任意可微计算图；本示例用于说明单样本标量情形，后续可推广到更大神经网络。

## 3. 反向传播与链式法则

本节说明如何在计算图上从右到左计算代价函数对中间量和参数的偏导数。

反向传播（back propagation，简称 back prop）与 forward propagation 的方向相反：forward propagation 从左到右计算代价函数，back propagation 从右到左计算导数。之所以称为 back propagation，是因为它从计算图右侧输出节点开始，向左侧输入方向反向传播梯度。

### 3.1 对输出节点 $J$ 的导数

最终节点为：

$$
J = \frac{1}{2}d^2
$$

先求 $J$ 对 $d$ 的偏导：

$$
\frac{\partial J}{\partial d} = d
$$

在当前数值 $d=2$ 下：

$$
\frac{\partial J}{\partial d} = 2
$$

直观理解：若 $d$ 从 $2$ 增加到 $2.01$，即增加 $\epsilon=0.01$，则 $J$ 约从 $2$ 增加到 $2.02$，增加约 $2\epsilon$，所以 $\frac{\partial J}{\partial d}=2$。

### 3.2 对 $a$ 的导数与链式法则

节点关系为：

$$
d = a-y
$$

因此：

$$
\frac{\partial d}{\partial a}=1
$$

由链式法则（chain rule）：

$$
\frac{\partial J}{\partial a}
=
\frac{\partial J}{\partial d}
\frac{\partial d}{\partial a}
=
2 \times 1
=
2
$$

所以：

$$
\frac{\partial J}{\partial a}=2
$$

若 $a$ 增加 $0.01$，则 $d$ 增加 $0.01$，而 $J$ 约增加 $2\times 0.01$，因此 $J$ 对 $a$ 的导数仍为 $2$。

### 3.3 对 $c$ 与 $b$ 的导数

节点关系为：

$$
a = c+b
$$

因此：

$$
\frac{\partial a}{\partial c}=1,
\qquad
\frac{\partial a}{\partial b}=1
$$

对 $c$：

$$
\frac{\partial J}{\partial c}
=
\frac{\partial J}{\partial a}
\frac{\partial a}{\partial c}
=
2 \times 1
=
2
$$

对 $b$：

$$
\frac{\partial J}{\partial b}
=
\frac{\partial J}{\partial a}
\frac{\partial a}{\partial b}
=
2 \times 1
=
2
$$

所以：

$$
\frac{\partial J}{\partial c}=2,
\qquad
\frac{\partial J}{\partial b}=2
$$

解释：若 $c$ 增加 $\epsilon$，则 $a$ 增加 $\epsilon$，进而 $J$ 增加约 $2\epsilon$；$b$ 的情形同理。

### 3.4 对 $w$ 的导数

节点关系为：

$$
c = wx
$$

因此：

$$
\frac{\partial c}{\partial w}=x=-2
$$

由链式法则：

$$
\frac{\partial J}{\partial w}
=
\frac{\partial J}{\partial c}
\frac{\partial c}{\partial w}
=
2 \times (-2)
=
-4
$$

所以：

$$
\frac{\partial J}{\partial w}=-4
$$

解释：若 $w$ 增加 $\epsilon=0.01$，由于 $x=-2$，$c$ 会减少约 $2\epsilon$，即 $c$ 增加 $-2\epsilon$；又因为 $\frac{\partial J}{\partial c}=2$，所以 $J$ 约增加 $2\times(-2\epsilon)=-4\epsilon$。因此 $w$ 增加时 $J$ 下降，导数为负。

### 3.5 反向传播数值汇总

| 量 | 前向计算值 | 偏导数 |
|---|---:|---:|
| $d$ | $2$ | $\frac{\partial J}{\partial d}=2$ |
| $a$ | $4$ | $\frac{\partial J}{\partial a}=2$ |
| $c$ | $-4$ | $\frac{\partial J}{\partial c}=2$ |
| $b$ | $8$ | $\frac{\partial J}{\partial b}=2$ |
| $w$ | $2$ | $\frac{\partial J}{\partial w}=-4$ |

### 3.6 数值验证

对 $w$ 做微小扰动验证。若 $w$ 从 $2$ 增加到 $2.01$，则：

$$
a = 2.01 \times (-2) + 8 = 3.98
$$

$$
d = a-y = 3.98-2 = 1.98
$$

$$
J = \frac{1}{2}(1.98)^2 = \frac{1}{2}\times 3.9204 = 1.9602
$$

因此 $J$ 从 $2$ 下降到约 $1.9602$，下降约 $0.0398$，约等于 $4\epsilon$，与 $\frac{\partial J}{\partial w}=-4$ 一致。视频口述中 $J$ 约为 $1.996$ 或接近 $2$，存在近似或转录误差；按给定公式复核，变化趋势与导数结论一致。

对 $b$ 做微小扰动验证。若 $b$ 从 $8$ 增加到 $8.01$，则：

$$
a = 2\times(-2)+8.01 = 4.01
$$

$$
d = a-y = 4.01-2 = 2.01
$$

$$
J = \frac{1}{2}(2.01)^2 = \frac{1}{2}\times 4.0401 = 2.02005
$$

因此 $J$ 增加约 $0.02005$，约等于 $2\epsilon$，与 $\frac{\partial J}{\partial b}=2$ 一致。

### 3.7 反向传播算法整理

**目标**：高效计算代价函数 $J$ 对计算图中所有中间量和参数 $w,b$ 的偏导数。

**假设**：函数可微；计算图为有向无环图；前向传播的各节点数值已计算完成。

**步骤**：
- 从输出节点 $J$ 开始，按逆拓扑顺序从右到左计算。
- 对当前节点，用链式法则将上游梯度与局部导数相乘。
- 求 $\frac{\partial J}{\partial d}$。
- 求 $\frac{\partial J}{\partial a}$。
- 求 $\frac{\partial J}{\partial c}$ 与 $\frac{\partial J}{\partial b}$。
- 求 $\frac{\partial J}{\partial w}$。
- 复用已计算的中间梯度，例如 $\frac{\partial J}{\partial a}$ 同时用于计算 $\frac{\partial J}{\partial w}$ 和 $\frac{\partial J}{\partial b}$。

**代价函数**：

$$
J=\frac{1}{2}(a-y)^2
$$

**适用条件**：反向传播适用于任意可微计算图；本示例为单样本、标量、线性激活、单层网络。实际深度学习中，计算图规模更大，但计算思想相同。

## 4. 为什么反向传播从右到左计算

本节说明反向传播方向选择的原因及其效率优势。

若想求 $\frac{\partial J}{\partial w}$，需要知道 $w$ 的变化如何通过 $c$ 影响 $J$。因此需要先知道 $\frac{\partial J}{\partial c}$。而求 $\frac{\partial J}{\partial c}$ 需要先知道 $\frac{\partial J}{\partial a}$。求 $\frac{\partial J}{\partial a}$ 又需要先知道 $\frac{\partial J}{\partial d}$。因此，从输出端向输入端反向计算，可以按依赖关系依次得到所需梯度。

反向传播的效率来自梯度复用。例如，$\frac{\partial J}{\partial a}$ 只需计算一次，随后可同时用于计算 $\frac{\partial J}{\partial w}$ 和 $\frac{\partial J}{\partial b}$。若计算图有 $n$ 个节点、$p$ 个参数，反向传播约需 $n+p$ 步即可计算 $J$ 对所有参数的导数，而不是 $n\times p$ 步。

视频给出的规模例子为：若神经网络约有 $10{,}000$ 个节点、$100{,}000$ 个参数，则反向传播约需：

$$
10{,}000+100{,}000=110{,}000
$$

步；而逐参数分别计算可能需：

$$
10{,}000\times100{,}000=1{,}000{,}000{,}000
$$

步。因此，基于计算图的反向传播是深度学习算法高效实现的关键思想。

## 5. 常见误解、边界情况与对比

本节汇总课程中强调的易错点和适用边界。

- 计算图不是 x-y 坐标图。它是计算机科学中的有向图，由节点和边或箭头连接而成。
- 前向传播（forward propagation）是从左到右计算输出和代价函数；反向传播（back propagation）是从右到左计算导数。
- 反向传播依赖链式法则（chain rule）。若尚未学习链式法则，也可以用“若某变量增加 $\epsilon$，$J$ 增加多少”的微小扰动逻辑理解导数。
- $\frac{\partial J}{\partial a}$ 等中间梯度会被多个参数共享，因此不能把每个参数的导数都独立从头计算。
- 本示例是单训练样本、标量、单层、单输出、线性激活的简化情形。真实神经网络通常有大量节点、参数和向量化计算，但计算图分解与反向传播逻辑一致。
- 本示例中 $a=wx+b$ 是线性激活；若激活函数非线性，则需在相应节点使用其局部导数。
- 视频中出现的“construction j”是语音识别误差，应为 cost function $J$；“tomato compute”等也为识别误差，课程原意为 TensorFlow、PyTorch 等框架利用计算图计算导数。

## 6. 小结

计算图将神经网络输出 $a$ 与代价函数 $J$ 的计算分解为多个节点和边。前向传播按从左到右的顺序计算各节点值并得到 $J$；反向传播按从右到左的顺序应用链式法则，计算 $J$ 对中间量及参数 $w,b$ 的偏导。反向传播通过复用中间梯度，以约 $O(n+p)$ 的代价完成所有导数计算，是深度学习框架和神经网络训练中的核心机制。
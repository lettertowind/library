# 大型神经网络案例：computation graph、backprop 与 auto-diff

## 1. 主题与课程定位

本节是 Backprop 直觉讲解部分的最后一节，主题句为：**通过一个较大的神经网络数值案例，说明前向计算如何写成 computation graph，以及 backprop 如何高效计算代价函数对所有参数的偏导数**。

- 课程为了便于手算，没有直接使用真正的大型网络，而是采用一个**单隐藏层、单隐藏单元**的神经网络作为数值实例。
- 该实例虽小，但其 computation graph、forward propagation、backprop 和 auto-diff 的组织方式可直接推广到参数更多的大型神经网络。
- backprop 的输出梯度随后可送入 gradient descent 或 Adam optimization algorithm，用于训练网络参数。

## 2. 网络结构、符号与假设

网络结构为：

\[
x \rightarrow z_1=w_1x+b_1 \rightarrow a_1=g(z_1)
\rightarrow z_2=w_2a_1+b_2 \rightarrow a_2=g(z_2)
\]

其中：

- \(a_1\)：隐藏层输出，也是输出层的输入。
- \(a_2\)：最终预测值。
- \(w_1,b_1\)：第一层参数。
- \(w_2,b_2\)：第二层参数。
- 激活函数采用 ReLU：

\[
g(z)=\max(0,z)
\]

本讲使用单个训练样本：

\[
x=1,\qquad y=5
\]

网络参数取值为：

\[
w_1=2,\quad b_1=0,\quad w_2=3,\quad b_2=1
\]

代价函数采用平方误差形式：

\[
J=\frac{1}{2}(a_2-y)^2
\]

在本例中，由于 \(z_1=2>0\)、\(z_2=7>0\)，ReLU 处于正半轴线性区，因此：

\[
g'(z_1)=1,\qquad g'(z_2)=1
\]

## 3. 前向传播的数值计算

### 3.1 前向传播流程要素

- **目标**：由输入 \(x\) 和当前参数 \(w_1,b_1,w_2,b_2\) 计算各层中间变量、预测值 \(a_2\) 与代价 \(J\)。
- **假设**：网络结构、激活函数和各参数已知；本例为单样本计算。
- **步骤**：计算 \(z_1=w_1x+b_1\)，再计算 \(a_1=g(z_1)\)；计算 \(z_2=w_2a_1+b_2\)，再计算 \(a_2=g(z_2)\)；最后计算 \(J=\frac{1}{2}(a_2-y)^2\)。
- **代价函数**：\(J=\frac{1}{2}(a_2-y)^2\)。
- **适用条件**：用于前向推断以及为反向传播缓存中间变量；要求网络的前向计算图已定义。

### 3.2 具体数值

第一层：

\[
z_1=w_1x+b_1=2\cdot1+0=2
\]

\[
a_1=g(z_1)=g(2)=\max(0,2)=2
\]

第二层：

\[
z_2=w_2a_1+b_2=3\cdot2+1=7
\]

\[
a_2=g(z_2)=g(7)=\max(0,7)=7
\]

代价：

\[
J=\frac{1}{2}(a_2-y)^2
=\frac{1}{2}(7-5)^2
=\frac{1}{2}\cdot2^2
=2
\]

## 4. computation graph 表示

将前向计算拆成临时变量，可写为：

\[
t_1=w_1x
\]

\[
z_1=t_1+b_1
\]

\[
a_1=g(z_1)
\]

\[
t_2=w_2a_1
\]

\[
z_2=t_2+b_2
\]

\[
a_2=g(z_2)
\]

\[
J=\frac{1}{2}(a_2-y)^2
\]

代入本例数值：

| 节点 | 计算式 | 数值 |
|---|---|---:|
| \(t_1\) | \(w_1x\) | \(2\cdot1=2\) |
| \(z_1\) | \(t_1+b_1\) | \(2+0=2\) |
| \(a_1\) | \(g(z_1)\) | \(g(2)=2\) |
| \(t_2\) | \(w_2a_1\) | \(3\cdot2=6\) |
| \(z_2\) | \(t_2+b_2\) | \(6+1=7\) |
| \(a_2\) | \(g(z_2)\) | \(g(7)=7\) |
| \(J\) | \(\frac{1}{2}(a_2-y)^2\) | \(\frac{1}{2}(7-5)^2=2\) |

computation graph 的作用是：前向阶段按节点逐步计算并保存中间值；反向阶段则可沿图反向应用链式法则，计算 \(J\) 对各参数和各中间变量的偏导。

## 5. 反向传播与梯度计算

### 5.1 backprop 算法要素

- **目标**：高效计算代价函数 \(J\) 对网络全部参数 \(w_1,b_1,w_2,b_2\) 的偏导数：
  \[
  \frac{\partial J}{\partial w_1},\quad
  \frac{\partial J}{\partial b_1},\quad
  \frac{\partial J}{\partial w_2},\quad
  \frac{\partial J}{\partial b_2}
  \]
- **假设**：前向计算已经完成并保存了 computation graph 中的中间变量；激活函数和代价函数可微或分段可微。
- **步骤**：从代价函数 \(J\) 开始，先对输出 \(a_2\) 求导，再反向经过输出层激活函数、仿射变换、隐藏层激活函数和第一层仿射变换，逐节点应用链式法则。
- **代价函数**：本例为
  \[
  J=\frac{1}{2}(a_2-y)^2
  \]
- **适用条件**：适用于由基本可微运算和分段可微激活函数组成的计算图；本例中 ReLU 在正区间，故可直接取 \(g'(z)=1\)。

### 5.2 本例偏导数计算

由于：

\[
z_1=2>0,\qquad z_2=7>0
\]

因此：

\[
g'(z_1)=1,\qquad g'(z_2)=1
\]

从输出端开始反向计算：

\[
\frac{\partial J}{\partial a_2}=a_2-y=7-5=2
\]

\[
\frac{\partial J}{\partial z_2}
=\frac{\partial J}{\partial a_2}g'(z_2)
=2\cdot1=2
\]

对 \(b_2\)：

\[
\frac{\partial J}{\partial b_2}
=\frac{\partial J}{\partial z_2}
=2
\]

对 \(w_2\)：

\[
\frac{\partial J}{\partial w_2}
=\frac{\partial J}{\partial z_2}\cdot a_1
=2\cdot2=4
\]

继续向隐藏层反传：

\[
\frac{\partial J}{\partial a_1}
=\frac{\partial J}{\partial z_2}\cdot w_2
=2\cdot3=6
\]

\[
\frac{\partial J}{\partial z_1}
=\frac{\partial J}{\partial a_1}g'(z_1)
=6\cdot1=6
\]

对 \(b_1\)：

\[
\frac{\partial J}{\partial b_1}
=\frac{\partial J}{\partial z_1}
=6
\]

对 \(w_1\)：

\[
\frac{\partial J}{\partial w_1}
=\frac{\partial J}{\partial z_1}\cdot x
=6\cdot1=6
\]

因此本例中：

\[
\frac{\partial J}{\partial w_1}=6,\qquad
\frac{\partial J}{\partial b_1}=6,\qquad
\frac{\partial J}{\partial w_2}=4,\qquad
\frac{\partial J}{\partial b_2}=2
\]

视频中重点检查了：

\[
\frac{\partial J}{\partial w_1}=6
\]

并用数值扰动法验证其合理性。

## 6. 数值梯度检查示例

讲师通过将 \(w_1\) 增加一个小量 \(\epsilon=0.01\)，检查 \(J\) 的变化是否约等于：

\[
6\epsilon
\]

原参数为：

\[
w_1=2,\quad b_1=0,\quad w_2=3,\quad b_2=1
\]

取新参数：

\[
w_1'=2.01
\]

则前向计算变为：

\[
z_1'=w_1'x+b_1=2.01\cdot1+0=2.01
\]

\[
a_1'=g(z_1')=2.01
\]

\[
z_2'=w_2a_1'+b_2=3\cdot2.01+1=7.03
\]

\[
a_2'=g(z_2')=7.03
\]

新的代价为：

\[
J'=\frac{1}{2}(a_2'-y)^2
=\frac{1}{2}(7.03-5)^2
=\frac{1}{2}(2.03)^2
\approx2.06045
\]

原代价为：

\[
J=2
\]

因此：

\[
\Delta J\approx2.06045-2=0.06045
\]

\[
\frac{\Delta J}{\Delta w_1}
=\frac{0.06045}{0.01}
\approx6.045
\]

忽略高阶项后，与解析求导结果：

\[
\frac{\partial J}{\partial w_1}=6
\]

一致。视频中概括为：若 \(w_1\) 增加 \(0.01\)，则 \(J\) 约增加 \(6\times0.01=0.06\)，即从约 \(2\) 增加到约 \(2.06\)。

## 7. 计算效率、auto-diff 与优化器关系

### 7.1 数值有限差分与 backprop 的对比

- 若用数值扰动法逐个参数计算梯度，需要对每个参数分别将参数增加一个小量，再重新计算 \(J\)，从而估计对应偏导。
- 这种做法虽然可用于检查梯度，但训练时非常低效。
- 视频给出的复杂度直觉为：若 computation graph 有 \(n\) 个节点、\(p\) 个参数，逐参数数值扰动大约需要 \(n\times p\) 步；而 backprop 一次前向、一次反向即可得到全部参数梯度，课程中表述为约 \(n+p\) 步。
- 在大型神经网络中，参数数量 \(p\) 和节点数量 \(n\) 都可能很大，因此 backprop 与逐参数数值扰动的效率差异显著。

**常见误解**：backprop 不是对每个参数分别做数值扰动；它利用 computation graph 和链式法则，在反向过程中复用中间导数，从而高效得到所有参数的偏导。

### 7.2 自动微分 auto-diff

- **目标**：由程序自动计算计算图中输出对输入和参数的导数，避免人工手写所有微积分推导。
- **假设**：前向计算由可微或分段可微的基本运算组成，且计算图可被框架记录。
- **步骤**：用户在前向代码中定义网络和代价函数；框架记录 computation graph；反向阶段自动应用链式法则计算梯度。
- **代价函数**：不限于本例的平方误差；本例中为 \(J=\frac{1}{2}(a_2-y)^2\)。
- **适用条件**：现代深度学习框架如 TensorFlow、PyTorch 通常提供自动微分；视频指出这类技术常称为 auto-diff 或 automatic differentiation。

### 7.3 与 gradient descent / Adam 的关系

- **目标**：利用 backprop 或 auto-diff 得到的梯度更新网络参数，使代价函数下降。
- **假设**：已经获得代价函数对各参数的偏导数。
- **步骤**：将
  \[
  \frac{\partial J}{\partial w_1},\quad
  \frac{\partial J}{\partial b_1},\quad
  \frac{\partial J}{\partial w_2},\quad
  \frac{\partial J}{\partial b_2}
  \]
  送入 gradient descent 或 Adam optimization algorithm，由优化器完成参数更新。
- **代价函数**：本例仍为 \(J=\frac{1}{2}(a_2-y)^2\)。
- **适用条件**：视频未展开 gradient descent 与 Adam 的内部公式；本讲重点是说明 backprop 为这些优化器提供高效梯度计算。

### 7.4 历史对比与边界注意

- 在 TensorFlow、PyTorch 等框架流行之前，研究者常需要手动使用微积分推导神经网络导数，再手写 backprop 方程。
- 现代框架允许用户只定义 forward prop，由 auto-diff 自动处理 backprop，因此研究者手工推导所有导数的负担显著降低。
- **边界情况**：本例中 ReLU 的输入 \(z_1,z_2\) 均为正，因此处于线性区，\(g'(z)=1\)。若 ReLU 输入进入负区间，则其分段导数为 \(0\)，反向经过该激活函数时的梯度行为会不同。
- **对比结论**：逐参数数值扰动适合做梯度检查，但计算代价高；backprop 利用 computation graph 反向复用中间结果，是训练神经网络时更高效的梯度计算方法。

## 8. 小结

- 本节用单隐层单隐藏单元网络演示了较大网络中 computation graph 的前向展开方式。
- 前向计算得到 \(a_1=2\)、\(a_2=7\)、\(J=2\)。
- 反向传播得到本例梯度：
  \[
  \frac{\partial J}{\partial w_1}=6,\quad
  \frac{\partial J}{\partial b_1}=6,\quad
  \frac{\partial J}{\partial w_2}=4,\quad
  \frac{\partial J}{\partial b_2}=2
  \]
- 数值扰动检查验证了 \(\frac{\partial J}{\partial w_1}\approx6\)。
- backprop 的核心价值在于：通过一次前向和一次反向计算，高效获得所有参数梯度，并由现代框架的 auto-diff 自动完成，最终供 gradient descent 或 Adam 等优化算法训练网络。
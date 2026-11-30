# 正则化线性回归的梯度下降方法（p40 4.4）

## 1. 主题与目标

本节主题为：如何将 **gradient descent（梯度下降）** 用于 **regularized linear regression（正则化线性回归）**。核心目标是寻找参数 \(w\) 与 \(b\)，使带有正则化项的代价函数最小化。视频首先给出正则化线性回归的梯度下降更新公式，随后用可选推导说明正则项如何在每轮迭代中使参数 \(w_j\) 收缩。

## 2. 符号与问题设定

- \(m\)：训练样本数量。
- \(n\)：特征数量。
- \(x^{(i)}\)：第 \(i\) 个训练样本，\(x^{(i)} \in \mathbb{R}^n\)。
- \(y^{(i)}\)：第 \(i\) 个训练样本的标签。
- \(w_j\)：第 \(j\) 个特征对应的参数，\(j=1,\dots,n\)。
- \(b\)：偏置参数。
- \(\alpha\)：学习率，取很小的正数。
- \(\lambda\)：正则化参数，用于控制正则化强度。
- 线性回归模型定义为  
  \[
  f_{w,b}(x)=w\cdot x+b=\sum_{j=1}^{n}w_jx_j+b.
  \]

需要强调：正则化只惩罚参数 \(w_j\)，不惩罚偏置 \(b\)。因此 \(b\) 的更新公式与未正则化线性回归相同。

## 3. 正则化线性回归的代价函数

正则化线性回归的代价函数由两部分组成：第一项为通常的平方误差代价，第二项为正则化项：

\[
J(w,b)=
\frac{1}{2m}\sum_{i=1}^{m}\left(f_{w,b}(x^{(i)})-y^{(i)}\right)^2
+
\frac{\lambda}{2m}\sum_{j=1}^{n}w_j^2.
\]

其中：

- 第一项  
  \[
  \frac{1}{2m}\sum_{i=1}^{m}\left(f_{w,b}(x^{(i)})-y^{(i)}\right)^2
  \]
  为原始线性回归的平方误差代价。
- 第二项  
  \[
  \frac{\lambda}{2m}\sum_{j=1}^{n}w_j^2
  \]
  为正则化项，用来抑制参数 \(w_j\) 过大。
- \(\lambda\) 为正则化参数；\(\lambda\) 越大，对 \(w_j\) 的惩罚通常越强。

## 4. 梯度计算

对 \(w_j\) 求偏导。原平方误差部分为：

\[
\frac{\partial}{\partial w_j}
\left[
\frac{1}{2m}\sum_{i=1}^{m}\left(w\cdot x^{(i)}+b-y^{(i)}\right)^2
\right]
=
\frac{1}{m}\sum_{i=1}^{m}\left(f_{w,b}(x^{(i)})-y^{(i)}\right)x_j^{(i)}.
\]

正则化项的导数为：

\[
\frac{\partial}{\partial w_j}
\left[
\frac{\lambda}{2m}\sum_{k=1}^{n}w_k^2
\right]
=
\frac{\lambda}{2m}\cdot 2w_j
=
\frac{\lambda}{m}w_j.
\]

因此：

\[
\frac{\partial J}{\partial w_j}
=
\frac{1}{m}\sum_{i=1}^{m}\left(f_{w,b}(x^{(i)})-y^{(i)}\right)x_j^{(i)}
+
\frac{\lambda}{m}w_j,
\quad j=1,\dots,n.
\]

对 \(b\) 求偏导时，由于正则化项不包含 \(b\)，所以：

\[
\frac{\partial J}{\partial b}
=
\frac{1}{m}\sum_{i=1}^{m}\left(f_{w,b}(x^{(i)})-y^{(i)}\right).
\]

关键差异：加入正则化后，\(\partial J/\partial w_j\) 多出一项 \(\frac{\lambda}{m}w_j\)；而 \(\partial J/\partial b\) 保持不变。视频还指出，正则化项对 \(w_j\) 求导后不再保留对 \(j=1\) 到 \(n\) 的求和符号，因为该项只与当前被求导的 \(w_j\) 有关。

## 5. 算法：正则化线性回归的梯度下降

### 目标

通过 gradient descent 最小化正则化线性回归的代价函数 \(J(w,b)\)，得到参数 \(w\) 与 \(b\)。

### 假设

模型为线性模型  
\[
f_{w,b}(x)=w\cdot x+b.
\]
使用平方误差损失，并仅对 \(w_j\) 施加 \(L_2\) 正则化；偏置 \(b\) 不正则化。

### 步骤

反复执行以下更新，直到收敛。对所有 \(j=1,\dots,n\)：

\[
w_j :=
w_j-\alpha
\left[
\frac{1}{m}\sum_{i=1}^{m}\left(f_{w,b}(x^{(i)})-y^{(i)}\right)x_j^{(i)}
+
\frac{\lambda}{m}w_j
\right].
\]

同时更新 \(b\)：

\[
b :=
b-\alpha
\left[
\frac{1}{m}\sum_{i=1}^{m}\left(f_{w,b}(x^{(i)})-y^{(i)}\right)
\right].
\]

必须注意：所有参数的更新应当同时进行，即先计算当前轮所有梯度，再统一更新 \(w_j\) 与 \(b\)。

### 代价函数

\[
J(w,b)=
\frac{1}{2m}\sum_{i=1}^{m}\left(f_{w,b}(x^{(i)})-y^{(i)}\right)^2
+
\frac{\lambda}{2m}\sum_{j=1}^{n}w_j^2.
\]

### 适用条件

正则化线性回归适用于特征数量较多、训练集相对较小、普通线性回归容易过拟合的情形。视频最后指出，使用正则化后，当特征很多且训练集相对较小时，可以明显降低过拟合风险，并使线性回归在许多问题上工作得更好。

## 6. 更新规则的等价重写与“收缩”直觉

将 \(w_j\) 的更新公式重新整理：

\[
w_j :=
w_j-\alpha\frac{\lambda}{m}w_j
-\alpha\frac{1}{m}\sum_{i=1}^{m}\left(f_{w,b}(x^{(i)})-y^{(i)}\right)x_j^{(i)}.
\]

合并含 \(w_j\) 的项：

\[
w_j :=
\left(1-\alpha\frac{\lambda}{m}\right)w_j
-\alpha\frac{1}{m}\sum_{i=1}^{m}\left(f_{w,b}(x^{(i)})-y^{(i)}\right)x_j^{(i)}.
\]

其中第二项

\[
-\alpha\frac{1}{m}\sum_{i=1}^{m}\left(f_{w,b}(x^{(i)})-y^{(i)}\right)x_j^{(i)}
\]

正是未正则化线性回归中通常的 gradient descent 更新部分。加入正则化后，唯一新增的效果是：每轮迭代先将 \(w_j\) 乘以一个略小于 \(1\) 的因子

\[
1-\alpha\frac{\lambda}{m}.
\]

因此，正则化在每次迭代中都会使 \(w_j\) 略微收缩。这就是正则化具有“shrinking parameters（收缩参数）”效果的一种直观解释。

## 7. 数值示例（按视频口述记录）

讲师给出如下示例数据：

- 学习率 \(\alpha=0.01\)。
- 正则化参数 \(\lambda=1\)。
- 训练样本数 \(m=50\)。
- 视频口述称  
  \[
  \alpha\frac{\lambda}{m}\approx 0.002.
  \]
- 因而收缩因子约为  
  \[
  1-\alpha\frac{\lambda}{m}\approx 0.998.
  \]
- 其含义是：每轮迭代将 \(w_j\) 乘以约 \(0.998\)，即把 \(w_j\) 略微缩小，然后再执行通常的 gradient descent 更新。

需要说明：按公式直接计算，
\[
\alpha\frac{\lambda}{m}=0.01\times\frac{1}{50}=0.0002,
\]
对应收缩因子为 \(0.9998\)。转录中口述数值与直接计算存在不一致，但其教学结论不变：每轮将 \(w_j\) 乘以一个略小于 \(1\) 的正数，从而产生参数收缩效果。

## 8. 常见误解、边界情况与方法对比

- 正则化不是对所有参数一视同仁：视频强调 \(b\) 不正则化，因此 \(b\) 的更新公式保持不变；只有 \(w_j\) 的更新中增加了正则项。
- 正则化改变的是参数更新过程，而不仅是最终结果：从等价重写可见，每轮迭代都会将 \(w_j\) 乘以 \(1-\alpha\lambda/m\)，因此收缩作用发生在每次更新中。
- 正则化项导致 \(w_j\) 的导数多出 \(\frac{\lambda}{m}w_j\)，而 \(b\) 的导数不增加该项。
- 与未正则化线性回归相比，正则化线性回归的 gradient descent 形式基本一致，区别仅在于 \(w_j\) 的梯度中增加 \(\frac{\lambda}{m}w_j\)，且每轮更新中体现为对 \(w_j\) 的额外收缩。
- 视频指出，本节的后续推导属于可选材料，不掌握该推导也不影响完成实践实验和测验；但该推导有助于理解正则化为何会使参数收缩。
- 视频最后指出，下一节将把正则化思想应用到 **logistic regression**，以避免 logistic regression 的过拟合问题。

## 9. 结论

正则化线性回归的 gradient descent 实现可概括为：在原始线性回归梯度中，对每个 \(w_j\) 增加 \(\frac{\lambda}{m}w_j\) 项，并保持 \(b\) 的梯度不变。其更新公式为

\[
w_j :=
w_j-\alpha
\left[
\frac{1}{m}\sum_{i=1}^{m}\left(f_{w,b}(x^{(i)})-y^{(i)}\right)x_j^{(i)}
+
\frac{\lambda}{m}w_j
\right],
\]

\[
b :=
b-\alpha
\left[
\frac{1}{m}\sum_{i=1}^{m}\left(f_{w,b}(x^{(i)})-y^{(i)}\right)
\right].
\]

等价地，每轮迭代先将 \(w_j\) 乘以 \(1-\alpha\lambda/m\) 使其略微收缩，再执行普通 gradient descent 更新。该方法是处理特征多、训练集相对较小以及过拟合问题的重要工具。
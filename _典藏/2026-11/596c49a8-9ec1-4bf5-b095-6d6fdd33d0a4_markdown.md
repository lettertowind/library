# 最新吴恩达机器学习 Deeplearning.ai 课程 p33 1.3 决策边界 — 课程笔记

## 1. 课程定位与符号约定

本节在 logistic regression 输出公式的基础上，引入 **decision boundary（决策边界）**，用于说明 logistic regression 如何把概率输出转化为离散类别预测。符号约定如下：输入特征记为 \(x\)，模型参数记为 \(w\) 与 \(b\)，标签记为 \(y\in\{0,1\}\)，预测值记为 \(\hat{y}\)。Logistic regression 的 sigmoid 函数，也称 logistic function，定义为

\[
g(z)=\frac{1}{1+e^{-z}}
\]

模型输出可写为

\[
f(x)=g(w\cdot x+b)
\]

其中 \(w\cdot x+b\) 可展开为 \(\sum_j w_j x_j+b\)。该输出被解释为在给定 \(x\) 与参数 \(w,b\) 时 \(y=1\) 的概率，即

\[
f(x)=P(y=1\mid x;w,b)
\]

因此 \(f(x)\) 的取值可为类似 \(0.7\) 或 \(0.3\) 的概率值，而不是直接的类别标签。

## 2. Logistic Regression 的两阶段计算与概率解释

Logistic regression 的输出计算可分为两步。第一步计算线性组合

\[
z=w\cdot x+b
\]

第二步将 \(z\) 输入 sigmoid 函数：

\[
f(x)=g(z)=g(w\cdot x+b)
\]

代入 sigmoid 定义得

\[
f(x)=\frac{1}{1+e^{-(w\cdot x+b)}}
\]

该式的概率解释为：模型估计样本属于正类 \(y=1\) 的概率。由于 sigmoid 函数输出位于 \((0,1)\)，因此需要进一步设置阈值，才能将概率输出转化为 \(\hat{y}=0\) 或 \(\hat{y}=1\)。

## 3. 阈值化预测规则

若希望算法输出离散类别预测，常见做法是选取阈值 \(0.5\)。当

\[
f(x)\ge 0.5
\]

时预测

\[
\hat{y}=1
\]

当

\[
f(x)<0.5
\]

时预测

\[
\hat{y}=0
\]

进一步推导：因为 \(f(x)=g(z)\)，而 sigmoid 函数 \(g(z)\) 单调递增且满足 \(g(0)=0.5\)，所以

\[
g(z)\ge 0.5 \Longleftrightarrow z\ge 0
\]

又因为 \(z=w\cdot x+b\)，故得到核心预测规则：

\[
w\cdot x+b\ge 0 \Longrightarrow \hat{y}=1
\]

\[
w\cdot x+b<0 \Longrightarrow \hat{y}=0
\]

上述推导的成立前提是：使用默认阈值 \(0.5\)，且采用标准 sigmoid 函数。若阈值不是 \(0.5\)，则预测分界会相应改变，不再简单对应 \(z=0\)。

## 4. Decision Boundary 的定义

Decision boundary 是模型对类别判断处于临界位置的轨迹。在默认阈值 \(0.5\) 下，它由

\[
w\cdot x+b=0
\]

定义。此时

\[
f(x)=g(0)=0.5
\]

模型对 \(y=0\) 与 \(y=1\) 的判断几乎中立。需要注意，decision boundary 是由模型参数与特征表示共同决定的几何轨迹，并不保证训练样本一定被完美分开，也不等同于训练集本身的统计分界。

当参数 \(w,b\) 改变时，decision boundary 会改变；当特征从一次项扩展为多项式项时，decision boundary 也可以从直线变为曲线或更复杂形状。

## 5. 线性 Decision Boundary 实例

考虑一个二特征分类问题，特征为 \(x_1,x_2\)。训练集中，红色叉号表示正样本 \(y=1\)，蓝色圆圈表示负样本 \(y=0\)。Logistic regression 模型使用

\[
z=w_1x_1+w_2x_2+b
\]

\[
f(x)=g(z)
\]

在本例中，参数取值为

\[
w_1=1,\qquad w_2=1,\qquad b=-3
\]

于是

\[
z=x_1+x_2-3
\]

Decision boundary 由 \(z=0\) 给出：

\[
x_1+x_2-3=0
\]

即

\[
x_1+x_2=3
\]

这是一条直线。根据预测规则，满足 \(x_1+x_2\ge 3\) 的一侧预测 \(\hat{y}=1\)，满足 \(x_1+x_2<3\) 的另一侧预测 \(\hat{y}=0\)。转录中将该几何关系描述为直线右侧预测 \(1\)、左侧预测 \(0\)；更精确地可用 \(x_1+x_2\ge 3\) 与 \(x_1+x_2<3\) 表示两侧区域。

## 6. 多项式特征与非线性 Decision Boundary

Logistic regression 可以通过引入多项式特征得到非线性 decision boundary。设

\[
z=w_1x_1^2+w_2x_2^2+b
\]

则模型输出为

\[
f(x)=g(z)=g(w_1x_1^2+w_2x_2^2+b)
\]

取参数

\[
w_1=1,\qquad w_2=1,\qquad b=-1
\]

得到

\[
z=x_1^2+x_2^2-1
\]

Decision boundary 由 \(z=0\) 给出：

\[
x_1^2+x_2^2-1=0
\]

即

\[
x_1^2+x_2^2=1
\]

该边界是一个圆。根据预测规则：当

\[
x_1^2+x_2^2\ge 1
\]

即位于圆外区域时，预测 \(\hat{y}=1\)；当

\[
x_1^2+x_2^2<1
\]

即位于圆内区域时，预测 \(\hat{y}=0\)。

进一步使用更高阶多项式项时，可得到更复杂的 decision boundary。例如转录中给出形式

\[
z=w_1x_1+w_2x_2+w_3x_1^2+w_4x_1x_2+w_5x_2^2
\]

该式在转录中未显式写出偏置 \(b\)，一般可额外加入常数项。通过选择不同参数，可得到椭圆等形状；在更复杂参数下，边界可呈现更复杂曲线。示例中模型可在形状内部预测 \(y=1\)，在形状外部预测 \(y=0\)。

若模型只使用一次特征 \(x_1,x_2\) 而不加入高阶多项式项，则 logistic regression 的 decision boundary 始终是线性的，即始终为一条直线或高维空间中的超平面。

## 7. 算法化组织：预测与 Decision Boundary 的计算

### 目标

在给定已训练参数 \(w,b\) 与输入特征 \(x\) 时，计算正类概率 \(f(x)\)、离散预测 \(\hat{y}\)，并确定 decision boundary。

### 假设

模型采用 sigmoid 函数，且默认分类阈值为 \(0.5\)。模型输出 \(f(x)\) 被解释为 \(P(y=1\mid x;w,b)\)。Sigmoid 函数单调递增，且 \(g(0)=0.5\)。

### 步骤

- 计算线性组合：\(z=w\cdot x+b\)。
- 计算概率输出：\(f(x)=g(z)=\frac{1}{1+e^{-z}}\)。
- 若 \(f(x)\ge 0.5\)，则预测 \(\hat{y}=1\)；若 \(f(x)<0.5\)，则预测 \(\hat{y}=0\)。
- 等价地，若 \(w\cdot x+b\ge 0\)，预测 \(1\)；若 \(w\cdot x+b<0\)，预测 \(0\)。
- Decision boundary 为 \(w\cdot x+b=0\)。在二特征线性情形中，该边界为直线；在多项式特征情形中，该边界可为圆、椭圆或其他复杂曲线。

### 代价函数

本节未给出 logistic regression 的 cost function，也未展开梯度下降过程。课程下一部分将讨论 logistic regression 的 cost function，并进一步说明如何对其应用 gradient descent。因此，本节的 decision boundary 分析以参数 \(w,b\) 已给定为前提。

### 适用条件

- 若只使用一次特征 \(x_1,x_2,\dots\)，decision boundary 为线性边界。
- 若引入 \(x_1^2,x_2^2,x_1x_2\) 等高阶多项式特征，decision boundary 可为非线性边界。
- Decision boundary 的形状与位置由参数 \(w,b\) 和特征工程方式共同决定。
- 默认阈值 \(0.5\) 下，边界对应 \(w\cdot x+b=0\)。若阈值 \(T\neq 0.5\)，则边界应由

\[
g(w\cdot x+b)=T
\]

确定，等价于

\[
w\cdot x+b=\ln\frac{T}{1-T}
\]

本节主要讨论 \(T=0.5\) 的常见情形。

## 8. 常见误解、边界情况与对比

- 常见误解一：logistic regression 只能产生直线 decision boundary。实际上，是否线性取决于是否使用高阶多项式特征；加入多项式项后可得到圆、椭圆及更复杂边界。
- 常见误解二：decision boundary 必然把训练样本完美分开。实际上，边界由模型参数和阈值决定，模型仍可能产生误分类；decision boundary 表示的是预测概率达到阈值的轨迹。
- 边界情况：当 \(f(x)=0.5\) 时，按本节默认规则 \(f(x)\ge 0.5\) 预测 \(\hat{y}=1\)。此时对应 \(w\cdot x+b=0\)，模型判断接近中立。
- 参数影响：改变 \(w\) 会改变边界方向与形状，改变 \(b\) 会平移边界；在多项式特征情形下，参数选择会显著改变边界几何形态。
- 与线性回归对比：线性回归通常输出连续值，logistic regression 输出正类概率并用于分类；线性回归中可使用多项式特征的思想，同样可迁移到 logistic regression 中。
- 与线性分类器对比：无高阶项时，logistic regression 的 decision boundary 为线性边界；引入高阶项后，其表达能力增强，可拟合更复杂的数据分布。
- 课程衔接：可选 lab 中将给出 decision boundary 的代码实现；示例包含两个特征，因此可将 decision boundary 可视化为一条线。随后课程将进入 cost function 与 gradient descent。

## 9. 小结

本节说明了 logistic regression 如何由线性组合 \(z=w\cdot x+b\) 与 sigmoid 函数 \(g(z)\) 得到概率输出 \(f(x)=P(y=1\mid x;w,b)\)，并在默认阈值 \(0.5\) 下导出分类规则：\(w\cdot x+b\ge 0\) 预测 \(1\)，\(w\cdot x+b<0\) 预测 \(0\)。Decision boundary 由 \(w\cdot x+b=0\) 定义。只使用一次特征时边界为线性；引入多项式特征后可得到圆、椭圆及更复杂的非线性边界。下一阶段将讨论 logistic regression 的 cost function 以及如何应用 gradient descent 进行训练。
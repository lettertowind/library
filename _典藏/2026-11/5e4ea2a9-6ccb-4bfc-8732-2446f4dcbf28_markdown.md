# 吴恩达机器学习课程笔记：One-hot Encoding（独热编码）

## 1. 问题背景与动机（00:00–00:37）

本节的主题是：当类别特征可取两个以上离散值时，如何使用 **one-hot encoding** 将其转换为适合机器学习模型处理的二元特征。

此前示例中的特征均为二值特征，例如：

- **ear shape**：取值为 pointy 或 floppy；
- **face shape**：取值为 round 或 not round；
- **whiskers**：取值为 presence 或 absent。

新的训练集仅改变 **ear shape** 特征：它不再只取 pointy 与 floppy，而可以取以下三个值：

- pointy；
- floppy；
- oval。

因此，**ear shape** 仍是一个 categorical value feature，但可取的离散值数量从 2 个增加到 3 个。

若决策树直接在该特征上分裂，则会生成三个数据子集，并建立三个子分支。但本节介绍另一种处理多取值类别特征的方法：one-hot encoding。

## 2. One-hot Encoding 的定义与符号记法（01:21–03:18）

设某个类别特征 \(A\) 可取 \(K\) 个互不相同的离散值，其候选取值集合为：

\[
V=\{v_1,v_2,\ldots,v_K\}
\]

对第 \(i\) 个样本，定义 \(K\) 个二元指示特征：

\[
x_{i,j}=\mathbb{1}\{A_i=v_j\},\quad j=1,\ldots,K
\]

其中 \(\mathbb{1}\{\cdot\}\) 为指示函数：当条件成立时取 1，否则取 0。

于是第 \(i\) 个样本的编码向量为：

\[
x_i=(x_{i,1},x_{i,2},\ldots,x_{i,K})^\top\in\{0,1\}^K
\]

由于每个样本只属于一个类别，因此编码向量满足：

\[
\sum_{j=1}^{K}x_{i,j}=1
\]

也就是说，每一行中恰好有一个特征的取值为 1。这个取值为 1 的特征称为 **hot feature**，这正是 **one-hot encoding** 名称的来源。

一般规则为：若一个 categorical feature 可取 \(K\) 个可能值，则用 \(K\) 个只能取 0 或 1 的二元特征替代原特征。

## 3. 实例演算：三值 ear shape 的 one-hot 编码（01:21–02:35）

在本节示例中，\(K=3\)，ear shape 的候选取值为：

\[
V=\{\text{pointy},\text{floppy},\text{oval}\}
\]

因此创建三个新的二元特征：

- 该动物是否有 pointy ears；
- 该动物是否有 floppy ears；
- 该动物是否有 oval ears。

编码映射如下：

- 若样本的 ear shape 为 pointy，则编码为  
  \[
  (\text{pointy}=1,\ \text{floppy}=0,\ \text{oval}=0)
  \]
  即向量形式：
  \[
  (1,0,0)^\top
  \]

- 若样本的 ear shape 为 oval，则编码为  
  \[
  (\text{pointy}=0,\ \text{floppy}=0,\ \text{oval}=1)
  \]
  即向量形式：
  \[
  (0,0,1)^\top
  \]

- 按同一规则，若样本的 ear shape 为 floppy，则编码为  
  \[
  (\text{pointy}=0,\ \text{floppy}=1,\ \text{oval}=0)
  \]
  即向量形式：
  \[
  (0,1,0)^\top
  \]

视频中未给出训练集样本总数；此处记录的是视频展示的编码规则与可见样本的数值映射。

经过该变换后，原本一个可取 3 个值的 ear shape 特征，被替换为三个只能取 0 或 1 的二元特征。每一行中恰好只有一个特征取值为 1。

## 4. One-hot Encoding 算法整理

### 目标

将可取 \(K\) 个离散值的类别特征转换为 \(K\) 个二元数值特征，使下游模型可以使用数值输入进行训练。

### 假设

- 原特征是 categorical feature，而非连续数值特征；
- 该特征的候选取值集合有限，记为 \(V=\{v_1,\ldots,v_K\}\)；
- 每个样本只属于其中一个类别；
- \(K\) 可以大于 2。

### 步骤

- 确定类别特征 \(A\) 的全部候选取值 \(V=\{v_1,\ldots,v_K\}\)。
- 为每一个候选值 \(v_j\) 创建一个新的二元特征 \(x_j\)。
- 对每个样本 \(i\)，若其原特征值 \(A_i=v_j\)，则令 \(x_{i,j}=1\)，并令其余 \(x_{i,k}=0\ (k\neq j)\)。
- 用这 \(K\) 个新特征替代原类别特征，得到编码后的数据矩阵。

### 代价函数

One-hot encoding 本身是一种确定性的特征变换，不涉及需要优化的参数，因此没有独立的代价函数或损失函数。下游模型使用其自身的目标函数与损失函数。

### 适用条件

- 适用于具有有限个离散取值的 categorical features；
- 特别适用于可取值数量大于 2 的类别特征；
- 可配合决策树、神经网络、线性回归、logistic regression 等以数值为输入的模型使用；
- 不直接适用于连续数值特征；连续值特征的处理在后续视频中讨论。

## 5. 编码后与决策树学习的接口（02:35–03:30）

经过 one-hot encoding 后，每个特征重新变为只取 0 或 1 的二值特征。因此，决策树学习算法可以回到原来的二值特征设置中直接应用，无需针对多取值类别特征作额外修改。

对比两种方式：

- 直接在三值类别特征上分裂：会生成三个数据子集，并产生三个子分支；
- 使用 one-hot encoding：将一个三值类别特征替换为三个二元特征，每个二元特征只取 0 或 1。

因此，one-hot encoding 的核心作用是：将多取值类别特征转换为多个二值特征，使标准决策树学习流程可以直接使用。

## 6. 扩展到神经网络与其他模型（03:30–04:56）

One-hot encoding 并不只适用于决策树。视频明确指出，使用 one-hot encoding 编码 categorical features 的思想同样适用于训练神经网络。

例如，对已有类别特征进行数值化：

- face shape：
  - round 映射为 1；
  - not round 映射为 0。
- whiskers：
  - presence 映射为 1；
  - absence 映射为 0。
- ear shape：
  - 通过 one-hot encoding 生成 3 个二元特征。

因此最终可得到：

\[
3\ \text{个 ear shape 的 one-hot 特征}
+1\ \text{个 face shape 特征}
+1\ \text{个 whiskers 特征}
=5\ \text{个特征}
\]

这 5 个数值特征可以输入神经网络，也可以用于线性回归或 logistic regression 等模型的训练。神经网络通常期望数值输入，因此 one-hot encoding 可将离散类别信息转换为 0/1 数值表示。

## 7. 常见误解、边界情况与对比

- **误解一：one-hot encoding 只适用于决策树。**  
  不成立。视频明确指出，该方法也适用于神经网络、线性回归和 logistic regression 等模型。

- **误解二：直接在三值类别特征上分裂与 one-hot encoding 等价。**  
  两者处理方式不同。直接分裂会生成三个数据子集和三个子分支；one-hot encoding 则创建三个二元特征，使每个特征只取 0 或 1。

- **边界情况：特征可取 \(K\) 个离散值。**  
  One-hot encoding 创建 \(K\) 个二元特征，而不是一个任意多值特征；每个样本的编码向量满足 \(\sum_{j=1}^K x_{i,j}=1\)，即恰好一个位置为 1。

- **边界情况：连续数值特征不适用。**  
  本视频处理的是有限离散取值的 categorical features。对于可以取任意数值的 continuous value features，需要后续视频中的方法。

- **对比：二值类别特征与多值类别特征。**  
  二值类别特征可直接映射为 1 和 0；当类别特征有 \(K>2\) 个可能值时，可使用 one-hot encoding 生成 \(K\) 个二元特征。

## 8. 关键结论

- One-hot encoding 用于将可取多个离散值的类别特征转换为多个 0/1 二元特征。
- 若类别特征有 \(K\) 个可能取值，则创建 \(K\) 个二元特征。
- 对每个样本，编码向量中恰好一个特征为 1，其余为 0。
- 编码后，每个特征只取 0 或 1，因此标准决策树学习算法可直接应用。
- One-hot encoding 同样适用于神经网络、线性回归和 logistic regression 等数值输入模型。
- 对于连续数值特征，需要采用后续视频介绍的其他处理方法。
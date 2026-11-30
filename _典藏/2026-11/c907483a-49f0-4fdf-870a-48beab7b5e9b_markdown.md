# 矩阵乘法（Machine Learning 课程笔记）

## 一、课程主题与符号约定

本节主题是：从向量点积出发，定义并推导向量—矩阵乘法与矩阵—矩阵乘法，说明矩阵乘法的本质是按规则组织的大量向量点积。视频以具体数值为例，展示如何通过转置与逐列点积构造结果矩阵。

- **矩阵**：一个二维数组或按行、列排列的数块。矩阵可视为若干列向量堆叠而成。
- **向量**：一维数组。本节默认使用列向量记法，例如  
  \[
  a=\begin{bmatrix}1\\2\end{bmatrix}
  \]
- **转置**：将列向量横放为行向量，或将矩阵的列逐列横放为行。记作 \((\cdot)^T\)。例如  
  \[
  a^T=\begin{bmatrix}1&2\end{bmatrix}
  \]
- **点积**：两个同维向量的对应元素相乘后求和。
- **符号约定**：设 \(A\) 的列为 \(A_1,A_2,\dots\)，\(W\) 的列为 \(w_1,w_2,\dots\)。若 \(A^T W\) 为结果矩阵，则其第 \(i\) 行第 \(j\) 列元素由 \(A^T\) 的第 \(i\) 行与 \(W\) 的第 \(j\) 列做点积得到。

## 二、向量点积及其转置写法

向量点积是理解矩阵乘法的基本单元。两个向量做点积时，对应位置元素相乘，再将所有乘积相加。

设
\[
a=\begin{bmatrix}1\\2\end{bmatrix},\qquad
w=\begin{bmatrix}3\\4\end{bmatrix}
\]
则点积 \(z=a\cdot w\) 为：
\[
z=1\times 3+2\times 4=3+8=11
\]

更一般地，若 \(a,w\in\mathbb{R}^{n}\)，则
\[
z=a\cdot w=\sum_{i=1}^{n}a_iw_i
\]

讲师强调，点积还有等价的转置写法。将列向量 \(a\) 转置为行向量 \(a^T\)，再与列向量 \(w\) 相乘：
\[
z=a^T w
\]
其中
\[
a^T=\begin{bmatrix}1&2\end{bmatrix},\qquad
w=\begin{bmatrix}3\\4\end{bmatrix}
\]
因此
\[
a^T w
=
\begin{bmatrix}1&2\end{bmatrix}
\begin{bmatrix}3\\4\end{bmatrix}
=
1\times 3+2\times 4
=
11
\]

关键结论：向量点积的两种写法等价：
\[
a\cdot w=a^T w
\]
这是后续理解矩阵乘法的基础。

## 三、向量—矩阵乘法

向量—矩阵乘法是指用一个行向量左乘一个矩阵，或等价地，用列向量转置后与矩阵相乘。其计算结果是矩阵各列分别与行向量做点积后排列成的新向量。

设
\[
a=\begin{bmatrix}1\\2\end{bmatrix},\qquad
a^T=\begin{bmatrix}1&2\end{bmatrix}
\]
再设矩阵 \(W\) 的两列为
\[
w_1=\begin{bmatrix}3\\4\end{bmatrix},\qquad
w_2=\begin{bmatrix}5\\6\end{bmatrix}
\]
因此
\[
W=
\begin{bmatrix}
3&5\\
4&6
\end{bmatrix}
\]

计算
\[
z=a^T W
\]
时，\(a^T\) 为 \(1\times 2\) 行向量，\(W\) 为 \(2\times 2\) 矩阵，结果应为 \(1\times 2\) 行向量。

第一个元素由 \(a^T\) 与 \(W\) 的第一列 \(w_1\) 做点积：
\[
z_1
=
\begin{bmatrix}1&2\end{bmatrix}
\begin{bmatrix}3\\4\end{bmatrix}
=
1\times 3+2\times 4
=
3+8
=
11
\]

第二个元素由 \(a^T\) 与 \(W\) 的第二列 \(w_2\) 做点积：
\[
z_2
=
\begin{bmatrix}1&2\end{bmatrix}
\begin{bmatrix}5\\6\end{bmatrix}
=
1\times 5+2\times 6
=
5+12
=
17
\]

所以
\[
z=a^T W=
\begin{bmatrix}
11&17
\end{bmatrix}
\]

一般地，若 \(a^T\in\mathbb{R}^{1\times n}\)，\(W\in\mathbb{R}^{n\times p}\)，则
\[
(a^T W)_j=\sum_{i=1}^{n}a_iW_{ij}
\]
即结果的第 \(j\) 个元素是 \(a^T\) 与 \(W\) 第 \(j\) 列的点积。注意：按矩阵维度规则，\(a^T W\) 的结果是 \(1\times p\) 行向量；不应误写为列向量。

## 四、矩阵—矩阵乘法

矩阵—矩阵乘法可以看作向量—矩阵乘法的推广：将左侧矩阵按列拆成若干向量，分别转置后与右侧矩阵相乘，再把结果按行堆叠。

设矩阵
\[
A=
\begin{bmatrix}
1&-1\\
2&-2
\end{bmatrix}
\]
其两列为
\[
A_1=\begin{bmatrix}1\\2\end{bmatrix},\qquad
A_2=\begin{bmatrix}-1\\-2\end{bmatrix}
\]
因此
\[
A^T=
\begin{bmatrix}
1&2\\
-1&-2
\end{bmatrix}
\]
其中 \(A^T\) 的第一行是 \(A_1^T\)，第二行是 \(A_2^T\)。

仍取
\[
W=
\begin{bmatrix}
3&5\\
4&6
\end{bmatrix}
\]
其列为
\[
w_1=\begin{bmatrix}3\\4\end{bmatrix},\qquad
w_2=\begin{bmatrix}5\\6\end{bmatrix}
\]

计算 \(A^T W\) 时，逐行处理 \(A^T\)。

第一步，取 \(A^T\) 的第一行 \(A_1^T=\begin{bmatrix}1&2\end{bmatrix}\)，与 \(W\) 计算：
\[
A_1^T w_1
=
\begin{bmatrix}1&2\end{bmatrix}
\begin{bmatrix}3\\4\end{bmatrix}
=
1\times 3+2\times 4
=
3+8
=
11
\]
\[
A_1^T w_2
=
\begin{bmatrix}1&2\end{bmatrix}
\begin{bmatrix}5\\6\end{bmatrix}
=
1\times 5+2\times 6
=
5+12
=
17
\]
因此第一行为
\[
\begin{bmatrix}11&17\end{bmatrix}
\]

第二步，取 \(A^T\) 的第二行 \(A_2^T=\begin{bmatrix}-1&-2\end{bmatrix}\)，与 \(W\) 计算：
\[
A_2^T w_1
=
\begin{bmatrix}-1&-2\end{bmatrix}
\begin{bmatrix}3\\4\end{bmatrix}
=
(-1)\times 3+(-2)\times 4
=
-3-8
=
-11
\]
\[
A_2^T w_2
=
\begin{bmatrix}-1&-2\end{bmatrix}
\begin{bmatrix}5\\6\end{bmatrix}
=
(-1)\times 5+(-2)\times 6
=
-5-12
=
-17
\]
因此第二行为
\[
\begin{bmatrix}-11&-17\end{bmatrix}
\]

最终得到
\[
A^T W=
\begin{bmatrix}
11&17\\
-11&-17
\end{bmatrix}
\]

计算规律可概括为：
\[
A^T W=
\begin{bmatrix}
A_1^T W\\
A_2^T W
\end{bmatrix}
\]
即 \(A^T W\) 的第 \(i\) 行等于 \(A\) 的第 \(i\) 列转置后左乘 \(W\)。

## 五、一般形式、维度规则与计算流程

矩阵乘法的通用元素公式为：设 \(A\in\mathbb{R}^{n\times m}\)，\(W\in\mathbb{R}^{n\times p}\)，则
\[
C=A^T W\in\mathbb{R}^{m\times p}
\]
其中
\[
C_{ij}
=
(A^T\text{ 的第 }i\text{ 行})\cdot(W\text{ 的第 }j\text{ 列})
\]
即
\[
C_{ij}
=
\sum_{k=1}^{n}(A^T)_{ik}W_{kj}
=
\sum_{k=1}^{n}A_{ki}W_{kj}
\]

该公式说明：结果 \(C\) 的第 \((i,j)\) 个元素，是 \(A\) 的第 \(i\) 列与 \(W\) 的第 \(j\) 列的点积。

**矩阵乘法的计算流程**

- **目标**：计算 \(C=A^T W\)，其中 \(A\) 与 \(W\) 为实数矩阵。
- **假设**：内维必须匹配，即 \(A^T\) 的列数等于 \(W\) 的行数；对 \(A\in\mathbb{R}^{n\times m}\)、\(W\in\mathbb{R}^{n\times p}\)，公共维为 \(n\)。点积所涉及的两个向量必须同维。
- **步骤**：  
  - 将 \(A\) 的列逐列横放，得到 \(A^T\) 的行。  
  - 取 \(A^T\) 的第 \(i\) 行，与 \(W\) 的第 \(j\) 列做点积，得到 \(C_{ij}\)。  
  - 对所有 \(i,j\) 重复上述过程，填入结果矩阵。  
- **代价函数**：本节为确定性代数运算，不涉及机器学习优化中的代价函数。若只计基本乘法次数，结果有 \(m p\) 个元素，每个元素需 \(n\) 次乘加，计算量约为 \(O(mnp)\)。
- **适用条件**：矩阵维度满足内维相等；本节讨论实数矩阵与向量。矩阵乘法一般不满足交换律，结果形状由外侧维度决定。

## 六、常见误解、边界情况与方法对比

- **常见误解一：矩阵乘法是逐元素相乘。**  
  本节强调，矩阵乘法不是简单地把对应位置元素相乘，而是按“行与列的点积”规则组织计算。例如 \(A^T W\) 的每个元素都来自一次完整点积。

- **常见误解二：转置只是符号变化。**  
  转置会重排元素：列向量 \(a\) 转置后横放为行向量；矩阵 \(A\) 转置时，将其列逐列横放为 \(A^T\) 的行。视频指出，看到矩阵时可关注其列；看到矩阵转置时，可关注其行。

- **常见误解三：\(a^T W\) 的结果方向。**  
  若 \(a^T\) 为 \(1\times n\)，\(W\) 为 \(n\times p\)，则 \(a^T W\) 为 \(1\times p\) 行向量。应严格按维度规则判断结果形状。

- **边界情况：维度不匹配则不能相乘。**  
  向量点积要求两个向量长度相同；矩阵乘法要求左侧矩阵列数等于右侧矩阵行数。本节中 \(A^T\) 为 \(2\times 2\)，\(W\) 为 \(2\times 2\)，内维匹配，因此可乘。

- **方法对比一：点积与转置乘法。**  
  \(z=a\cdot w\) 与 \(z=a^T w\) 是同一计算的两种写法。前者是向量观点，后者是矩阵形状观点。

- **方法对比二：向量—矩阵乘法是矩阵—矩阵乘法的特例。**  
  当左侧矩阵 \(A\) 退化为单个列向量 \(a\) 时，\(A^T=a^T\)，矩阵—矩阵乘法退化为向量—矩阵乘法。矩阵—矩阵乘法可视为多个“列转置后乘 \(W\)”的结果按行堆叠。

- **方法对比三：矩阵—矩阵乘法可分解为多次向量—矩阵乘法。**  
  在例子中，\(A^T W\) 的第一行由 \(A_1^T W\) 得到，第二行由 \(A_2^T W\) 得到；每一行内部又由与 \(W\) 各列的点积构成。

## 七、关键结论

- 矩阵是二维数组，也可理解为若干列向量的集合；矩阵转置后可理解为若干行向量的集合。
- 向量点积公式为  
  \[
  z=a\cdot w=\sum_{i=1}^{n}a_iw_i
  \]
  等价转置写法为  
  \[
  z=a^T w
  \]
- 向量—矩阵乘法通过行向量与矩阵各列做点积实现。例中  
  \[
  \begin{bmatrix}1&2\end{bmatrix}
  \begin{bmatrix}3&5\\4&6\end{bmatrix}
  =
  \begin{bmatrix}11&17\end{bmatrix}
  \]
- 矩阵—矩阵乘法通过逐行点积构造结果。例中  
  \[
  \begin{bmatrix}
  1&2\\
  -1&-2
  \end{bmatrix}
  \begin{bmatrix}
  3&5\\
  4&6
  \end{bmatrix}
  =
  \begin{bmatrix}
  11&17\\
  -11&-17
  \end{bmatrix}
  \]
- 一般元素公式为  
  \[
  (A^T W)_{ij}
  =
  \sum_{k=1}^{n}A_{ki}W_{kj}
  \]
  其成立前提是内维匹配：\(A^T\) 的列数等于 \(W\) 的行数。
- 视频末尾指出，本节已通过具体例子展示矩阵乘法如何由点积逐元素构造；更一般的矩阵乘法形式将在后续视频中继续说明。
# 决策树中的信息增益与拆分特征选择（P95 2.2）

## 1. 主题与核心结论

本节主题：决策树在某个节点选择拆分特征时，应依据“该特征能带来多大的熵减少”来决定；在 decision tree learning 中，熵的减少量称为 **information gain（信息增益）**。

核心结论如下：

- 在每个节点上，选择使 entropy 或 impurity 下降最多、即使 purity 提升最大的特征进行拆分。
- 信息增益衡量的是：与不拆分相比，使用某个特征拆分后，子节点加权熵相对父节点熵的减少量。
- 在课程示例的根节点中，共有 \(10\) 个样本，正类比例为 \(p_1=5/10=0.5\)，根节点熵为 \(H(0.5)=1\)。
- 候选特征为 **Ear shape**、**Face shape**、**Whiskers**。三者对应的 information gain 分别约为 \(0.28\)、\(0.03\)、\(0.12\)，因此应选择 **Ear shape** 作为根节点拆分特征。

## 2. 符号、定义与熵公式

本节主题：为了计算信息增益，需要先定义正类比例、二元熵、左右分支样本权重等符号。

设节点中正类样本比例为 \(p_1\)。二元分类情形下，熵定义为：

\[
H(p_1)
=
-p_1\log_2 p_1
-
(1-p_1)\log_2(1-p_1)
\]

其中：

- \(p_1\)：当前节点中正类样本所占比例。
- \(1-p_1\)：当前节点中负类样本所占比例。
- \(H(p_1)\)：以 bit 为单位的熵，用于衡量节点的不纯度。
- 当 \(p_1=0.5\) 时，二元熵达到最大值：
  \[
  H(0.5)
  =
  -0.5\log_2 0.5
  -
  0.5\log_2 0.5
  =
  1
  \]
  这表示最大不纯度。
- 当节点越纯，即 \(p_1\) 越接近 \(0\) 或 \(1\)，熵越小。

对于根节点，记：

\[
N^{root}
\]

为根节点样本总数。对于一次二路拆分，记：

\[
N^{left}
\]

为进入左分支的样本数，

\[
N^{right}
\]

为进入右分支的样本数。

左右分支样本权重定义为：

\[
W^{left}
=
\frac{N^{left}}{N^{root}}
\]

\[
W^{right}
=
\frac{N^{right}}{N^{root}}
\]

在二路拆分中满足：

\[
W^{left}+W^{right}=1
\]

左分支正类比例为：

\[
p_1^{left}
=
\frac{N_1^{left}}{N^{left}}
\]

右分支正类比例为：

\[
p_1^{right}
=
\frac{N_1^{right}}{N^{right}}
\]

根节点正类比例为：

\[
p_1^{root}
=
\frac{N_1^{root}}{N^{root}}
\]

信息增益的公式为：

\[
IG
=
H(p_1^{root})
-
\left[
W^{left}H(p_1^{left})
+
W^{right}H(p_1^{right})
\right]
\]

其中：

- \(IG\)：information gain，即信息增益。
- \(H(p_1^{root})\)：拆分前父节点的熵。
- \(W^{left}H(p_1^{left})+W^{right}H(p_1^{right})\)：拆分后左右子节点的加权平均熵。
- 信息增益越大，表示拆分后熵下降越多，子节点越纯。

若扩展到多路拆分，可写为：

\[
IG
=
H(p_1^{root})
-
\sum_{k}
W_k H(p_1^{k})
\]

其中：

\[
W_k=\frac{N_k}{N^{root}},
\qquad
p_1^{k}=\frac{N_{1,k}}{N_k}
\]

课程示例采用二路拆分，因此主要使用左右分支形式。

## 3. 基于信息增益选择拆分特征的算法

本节主题：本段视频并未给出完整决策树构建算法，而是给出“在某个节点上选择哪个特征进行拆分”的准则；完整决策树构建算法在下一视频中继续整合。

### 3.1 目标

在给定节点上，从候选特征集合中选出使 information gain 最大的特征，使拆分后左右子分支的加权熵最小、纯度最高。

等价地，由于父节点熵 \(H(p_1^{root})\) 对当前节点的所有候选特征相同，因此：

\[
\arg\max_f IG_f
=
\arg\min_f
\left[
W^{left}_f H(p_1^{left})
+
W^{right}_f H(p_1^{right})
\right]
\]

其中 \(f\) 表示某个候选特征。

### 3.2 假设

- 当前任务为分类任务，示例为二分类，正类比例记为 \(p_1\)。
- 使用 entropy 作为不纯度度量。
- 当前节点包含若干候选特征，可在这些特征上尝试拆分。
- 课程示例采用二路拆分；多路拆分可将加权平均项改为对各分支求和。
- 每个候选特征在当前节点上的拆分结果可计算左右分支样本数、正类比例和熵。

### 3.3 步骤

步骤一：计算当前父节点的正类比例与熵。

\[
p_1^{root}
=
\frac{N_1^{root}}{N^{root}}
\]

\[
H(p_1^{root})
=
-p_1^{root}\log_2 p_1^{root}
-
(1-p_1^{root})\log_2(1-p_1^{root})
\]

步骤二：对每个候选特征 \(f\)，按该特征将当前节点样本划分为左右分支。

步骤三：计算左右分支的样本权重。

\[
W^{left}_f
=
\frac{N^{left}_f}{N^{root}}
\]

\[
W^{right}_f
=
\frac{N^{right}_f}{N^{root}}
\]

步骤四：计算左右分支的正类比例与熵。

\[
p_1^{left}
=
\frac{N_1^{left}}{N^{left}},
\qquad
p_1^{right}
=
\frac{N_1^{right}}{N^{right}}
\]

\[
H(p_1^{left})
=
-p_1^{left}\log_2 p_1^{left}
-
(1-p_1^{left})\log_2(1-p_1^{left})
\]

\[
H(p_1^{right})
=
-p_1^{right}\log_2 p_1^{right}
-
(1-p_1^{right})\log_2(1-p_1^{right})
\]

步骤五：计算该特征拆分后的加权平均熵。

\[
E_f
=
W^{left}_f H(p_1^{left})
+
W^{right}_f H(p_1^{right})
\]

步骤六：计算该特征的信息增益。

\[
IG_f
=
H(p_1^{root})
-
E_f
\]

步骤七：选择信息增益最大的特征。

\[
f^{*}
=
\arg\max_f IG_f
\]

在课程示例中：

\[
f^{*}
=
\text{Ear shape}
\]

因为其 information gain 最大。

步骤八：可设置停止条件。

如果最大信息增益过小，低于某个阈值，则说明继续拆分的收益很低，可以决定不再拆分，以避免无必要地增大树规模并带来 overfitting 风险。

### 3.4 代价函数或评分函数

若将信息增益作为评分函数，则选择：

\[
\max_f IG_f
\]

若写成最小化形式，则可定义：

\[
J(f)
=
-
IG_f
\]

选择使 \(J(f)\) 最小的特征。等价地，也可直接最小化拆分后的加权平均熵：

\[
J(f)
=
W^{left}_f H(p_1^{left})
+
W^{right}_f H(p_1^{right})
\]

在同一个父节点下，由于 \(H(p_1^{root})\) 对所有候选特征相同，因此：

\[
\max_f IG_f
\]

与：

\[
\min_f
\left[
W^{left}_f H(p_1^{left})
+
W^{right}_f H(p_1^{right})
\right]
\]

得到相同的最优特征选择结果。

### 3.5 适用条件

- 适用于基于 entropy 的 classification decision tree。
- 适用于候选特征可产生离散分支的情形；课程示例为二路拆分。
- 若扩展到多路拆分，需使用：

\[
IG
=
H(p_1^{root})
-
\sum_k W_k H(p_1^{k})
\]

- 信息增益可用于节点拆分选择，也可用于停止条件：若熵减少量过小，则不再拆分。
- 课程本段仅讨论节点拆分特征选择；完整决策树构建算法需要结合递归建树、停止条件等后续内容。

## 4. 课程示例：三种候选特征的逐步数值演算

本节主题：课程使用“识别猫与非猫”的二分类示例，在根节点比较 Ear shape、Face shape、Whiskers 三个候选特征的 information gain。

以下特征名称按课程含义记录为 **Ear shape**、**Face shape**、**Whiskers**。

### 4.1 根节点数据与根节点熵

根节点共有 \(10\) 个样本，正类样本数为 \(5\)，负类样本数为 \(5\)。因此：

\[
p_1^{root}
=
\frac{5}{10}
=
0.5
\]

根节点熵为：

\[
H(p_1^{root})
=
H(0.5)
=
1
\]

这表示根节点在拆分前具有最大不纯度。

### 4.2 候选特征一：Ear shape

若在根节点使用 **Ear shape** 进行拆分：

- 左分支样本数：
  \[
  N^{left}=5
  \]
- 左分支正类样本数：
  \[
  N_1^{left}=4
  \]
- 左分支正类比例：
  \[
  p_1^{left}
  =
  \frac{4}{5}
  =
  0.8
  \]
- 左分支熵：
  \[
  H(0.8)\approx 0.72
  \]

右分支情况：

- 右分支样本数：
  \[
  N^{right}=5
  \]
- 右分支正类样本数：
  \[
  N_1^{right}=1
  \]
- 右分支正类比例：
  \[
  p_1^{right}
  =
  \frac{1}{5}
  =
  0.2
  \]
- 右分支熵：
  \[
  H(0.2)\approx 0.72
  \]

左右分支权重：

\[
W^{left}
=
\frac{5}{10}
\]

\[
W^{right}
=
\frac{5}{10}
\]

加权平均熵：

\[
E_{\text{Ear shape}}
=
\frac{5}{10}H(0.8)
+
\frac{5}{10}H(0.2)
\]

代入数值：

\[
E_{\text{Ear shape}}
\approx
\frac{5}{10}\times 0.72
+
\frac{5}{10}\times 0.72
=
0.72
\]

信息增益：

\[
IG_{\text{Ear shape}}
=
H(0.5)
-
E_{\text{Ear shape}}
\]

\[
IG_{\text{Ear shape}}
\approx
1-0.72
=
0.28
\]

因此，Ear shape 的 information gain 约为：

\[
0.28
\]

### 4.3 候选特征二：Face shape

若在根节点使用 **Face shape** 进行拆分：

- 左分支样本数：
  \[
  N^{left}=7
  \]
- 左分支正类样本数：
  \[
  N_1^{left}=4
  \]
- 左分支正类比例：
  \[
  p_1^{left}
  =
  \frac{4}{7}
  \approx
  0.57
  \]
- 左分支熵：
  \[
  H\left(\frac{4}{7}\right)
  \approx
  0.99
  \]

右分支情况：

- 右分支样本数：
  \[
  N^{right}=3
  \]
- 右分支正类样本数：
  \[
  N_1^{right}=1
  \]
- 右分支正类比例：
  \[
  p_1^{right}
  =
  \frac{1}{3}
  \approx
  0.33
  \]
- 右分支熵：
  \[
  H\left(\frac{1}{3}\right)
  \approx
  0.92
  \]

左右分支权重：

\[
W^{left}
=
\frac{7}{10}
\]

\[
W^{right}
=
\frac{3}{10}
\]

加权平均熵：

\[
E_{\text{Face shape}}
=
\frac{7}{10}H\left(\frac{4}{7}\right)
+
\frac{3}{10}H\left(\frac{1}{3}\right)
\]

代入课程给出的熵值：

\[
E_{\text{Face shape}}
\approx
\frac{7}{10}\times 0.99
+
\frac{3}{10}\times 0.92
\approx
0.969
\]

信息增益：

\[
IG_{\text{Face shape}}
=
H(0.5)
-
E_{\text{Face shape}}
\]

\[
IG_{\text{Face shape}}
\approx
1-0.969
\approx
0.031
\approx
0.03
\]

因此，Face shape 的 information gain 约为：

\[
0.03
\]

### 4.4 候选特征三：Whiskers

若在根节点使用 **Whiskers** 进行拆分：

- 左分支正类比例：
  \[
  p_1^{left}
  =
  \frac{3}{4}
  =
  0.75
  \]
- 由总样本数为 \(10\)、右分支样本数为 \(6\)，可得左分支样本数为：
  \[
  N^{left}=4
  \]
- 左分支熵：
  \[
  H(0.75)
  \approx
  0.81
  \]

右分支情况：

- 右分支样本数：
  \[
  N^{right}=6
  \]
- 右分支正类比例：
  \[
  p_1^{right}
  =
  \frac{2}{6}
  =
  \frac{1}{3}
  \approx
  0.33
  \]
- 右分支熵：
  \[
  H\left(\frac{1}{3}\right)
  \approx
  0.92
  \]

左右分支权重：

\[
W^{left}
=
\frac{4}{10}
\]

\[
W^{right}
=
\frac{6}{10}
\]

加权平均熵：

\[
E_{\text{Whiskers}}
=
\frac{4}{10}H(0.75)
+
\frac{6}{10}H\left(\frac{1}{3}\right)
\]

代入数值：

\[
E_{\text{Whiskers}}
\approx
\frac{4}{10}\times 0.81
+
\frac{6}{10}\times 0.92
\approx
0.876
\]

信息增益：

\[
IG_{\text{Whiskers}}
=
H(0.5)
-
E_{\text{Whiskers}}
\]

\[
IG_{\text{Whiskers}}
\approx
1-0.876
\approx
0.124
\approx
0.12
\]

因此，Whiskers 的 information gain 约为：

\[
0.12
\]

### 4.5 三种候选特征比较与选择

三种候选特征的 information gain 汇总如下：

- Ear shape：
  \[
  IG \approx 0.28
  \]
- Face shape：
  \[
  IG \approx 0.03
  \]
- Whiskers：
  \[
  IG \approx 0.12
  \]

比较可得：

\[
IG_{\text{Ear shape}}
>
IG_{\text{Whiskers}}
>
IG_{\text{Face shape}}
\]

即：

\[
0.28
>
0.12
>
0.03
\]

因此，根节点应选择 **Ear shape** 作为拆分特征。原因是它带来的熵减少最大，即 information gain 最大。

## 5. 加权平均、常见误解与边界情况

本节主题：选择拆分特征时不能孤立比较左右子节点的熵，必须结合各分支样本比例计算加权平均熵；同时，信息增益与加权平均熵的关系以及“增益过小”的停止条件需要明确。

### 5.1 为什么必须使用加权平均熵

课程指出，不能只比较左右子分支的熵值，而应取加权平均。原因是：

- 如果一个节点包含大量样本且熵很高，其不纯度问题更严重。
- 如果一个节点只包含少量样本且熵很高，其影响相对较小。
- 因此，样本数更多的分支应赋予更高权重。

例如在 Face shape 示例中：

- 左分支有 \(7\) 个样本，熵约为 \(0.99\)；
- 右分支有 \(3\) 个样本，熵约为 \(0.92\)。

左分支熵更高且样本更多，因此左分支对加权平均熵的影响更大：

\[
E_{\text{Face shape}}
=
\frac{7}{10}\times 0.99
+
\frac{3}{10}\times 0.92
\]

而不能简单写成：

\[
0.99+0.92
\]

或忽略样本比例直接比较。

### 5.2 常见误解：只比较左右子节点熵

常见误解是：看到某个拆分的左右子节点熵分别为 \(0.72\) 和 \(0.72\)，就认为它比左右子节点熵为 \(0.99\) 和 \(0.92\) 的拆分更好或更差；但正确做法是先将左右子节点熵按样本比例加权，再比较加权平均熵或 information gain。

例如：

- Ear shape 的左右熵都约为 \(0.72\)，加权平均熵约为 \(0.72\)。
- Face shape 的左右熵约为 \(0.99\) 与 \(0.92\)，加权平均熵约为 \(0.969\)。
- 因此 Ear shape 优于 Face shape。

### 5.3 信息增益与加权平均熵的对比

课程特别说明：在构建决策树时，实际公式常写成“父节点熵减去子节点加权平均熵”，即 information gain；但也可以只计算子节点加权平均熵并选择最小值。

两者在本节点选择特征时结果一致，因为：

\[
IG_f
=
H(p_1^{root})
-
E_f
\]

其中 \(H(p_1^{root})\) 对于当前节点的所有候选特征都是同一个常数。因此：

\[
\max_f IG_f
\]

等价于：

\[
\min_f E_f
\]

但使用 information gain 还有一个额外好处：它可以衡量“相对于不拆分时熵减少了多少”，因此可用于判断是否值得继续拆分。

### 5.4 边界情况：信息增益过小则停止拆分

课程指出，决定何时不再继续拆分的一个停止准则，是信息增益是否过小。如果某次拆分带来的熵减少低于某个阈值，则可以决定不再拆分。

这样做的原因是：

- 继续拆分可能只是无必要地增大树规模。
- 过大的树可能带来 overfitting 风险。
- 若 information gain 太小，说明该拆分对提高纯度帮助有限。

因此可设置条件：若最大信息增益低于阈值，则当前节点不再拆分。

### 5.5 多分支情形的推广

课程示例为二路拆分，但 information gain 可推广到多分支：

\[
IG
=
H(p_1^{root})
-
\sum_{k}
W_k H(p_1^{k})
\]

其中：

\[
W_k=\frac{N_k}{N^{root}}
\]

\[
p_1^{k}=\frac{N_{1,k}}{N_k}
\]

该式表示：用父节点熵减去所有子分支熵的加权和，得到拆分带来的熵减少量。

## 6. 本节总结

本节主题：决策树节点拆分特征的选择标准是最大化 information gain，即最大化熵的减少量；课程示例表明 Ear shape 是根节点的最优拆分特征。

关键要点如下：

- 在 decision tree 的每个节点上，选择使 entropy 或 impurity 下降最多的特征。
- 熵的减少量称为 **information gain**。
- 二元熵公式为：
  \[
  H(p_1)
  =
  -p_1\log_2 p_1
  -
  (1-p_1)\log_2(1-p_1)
  \]
- 信息增益公式为：
  \[
  IG
  =
  H(p_1^{root})
  -
  \left[
  W^{left}H(p_1^{left})
  +
  W^{right}H(p_1^{right})
  \right]
  \]
- 左右分支权重为：
  \[
  W^{left}
  =
  \frac{N^{left}}{N^{root}},
  \qquad
  W^{right}
  =
  \frac{N^{right}}{N^{root}}
  \]
- 在课程示例中，根节点 \(N=10\)，\(p_1=5/10=0.5\)，\(H(0.5)=1\)。
- 三种候选特征的 information gain 分别约为：
  \[
  IG_{\text{Ear shape}}\approx 0.28
  \]
  \[
  IG_{\text{Face shape}}\approx 0.03
  \]
  \[
  IG_{\text{Whiskers}}\approx 0.12
  \]
- 因而选择 **Ear shape** 作为根节点拆分特征。
- 若信息增益过小，可作为停止拆分的一个依据，以避免树规模无必要增大和 overfitting 风险。
- 本段视频给出的是节点拆分特征选择准则；完整决策树构建算法将在下一视频中整合。
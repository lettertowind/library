# 运行梯度下降：Linear Regression 与 Batch Gradient Descent

## 1. 本节主题与问题设定

本节通过可视化演示说明：如何运行 gradient descent 来拟合单变量 linear regression 模型，并明确 **batch gradient descent** 的定义、更新规则及其与其它 gradient descent 变体的区别。

符号记法如下：

- \(m\)：训练样本数量；
- \((x^{(i)}, y^{(i)})\)：第 \(i\) 个训练样本，\(i=1,2,\dots,m\)；
- \(x\)：输入特征，例如房屋面积；
- \(y\)：目标值，例如房屋价格；
- \(w,b\)：模型参数；
- 单变量线性回归模型为  
  \[
  f_{w,b}(x)=wx+b
  \]
- 学习率为 \(\alpha\)；
- 代价函数记为 \(J(w,b)\)。

视频演示中，通常可将 \(w\) 和 \(b\) 初始化为 \(0\)，但为了清楚展示 gradient descent 的运动轨迹，演示采用特殊初始化：
\[
w=-0.1,\qquad b=900
\]
因此初始模型为：
\[
f(x)=-0.1x+900
\]

## 2. 梯度下降运行过程的可视化

主题句：本节用三联图展示参数更新如何同时改变代价函数位置与模型拟合直线。

可视化布局包括：

- 左上图：模型 \(f(x)\) 与训练数据的拟合情况；
- 右上图：代价函数 \(J(w,b)\) 的等高线图；
- 底部图：同一代价函数 \(J(w,b)\) 的曲面图。

演示过程如下：

- 初始参数为 \(w=-0.1,\ b=900\)，对应模型  
  \[
  f(x)=-0.1x+900
  \]
  此时参数位于代价函数中代价较高的初始点。
- 执行一步 gradient descent 后，参数从初始点移动到代价函数图上的新位置，方向为“右下”方向；同时左上图中的拟合直线发生小幅变化。
- 再执行一步后，代价函数移动到第三个点，模型 \(f(x)\) 再次改变。
- 随着迭代次数增加，每次更新后代价函数值均下降，参数 \(w,b\) 沿一条轨迹逐步移动。
- 最终参数到达 global minimum。该 global minimum 对应一条相对较好的直线拟合，使模型对数据的拟合效果优于初始状态。

该演示的直观结论是：gradient descent 通过反复更新参数，使代价函数逐步下降，并改善 linear regression 模型的拟合效果。

## 3. 使用拟合模型进行预测

主题句：训练得到 \(f_{w,b}(x)\) 后，可将新输入代入模型得到预测值。

视频给出的示例为房屋价格预测：

- 若房屋大小为 \(1{,}250\) square feet；
- 使用拟合后的模型 \(f(x)\) 读取或计算预测值；
- 视频中给出的近似预测价格为约 \(\$250{,}000\)。

该示例说明：线性回归模型拟合完成后，可用于对新样本进行连续值预测。

## 4. Batch Gradient Descent 的定义与对比

主题句：本节明确指出，用于 linear regression 的 gradient descent 具体形式称为 **batch gradient descent**。

严格定义：

- **Batch gradient descent** 指在 gradient descent 的每一步更新中，计算梯度时使用全部 \(m\) 个训练样本，而不是只使用训练集的一个子集。
- 在计算导数时，需要对所有训练样本求和，即出现如下求和形式：
  \[
  \sum_{i=1}^{m}
  \]

名称说明与常见误解：

- 讲师指出，**batch gradient descent** 这一名称可能不是最直观的，但机器学习社区通常这样称呼它。
- 这里的 “batch” 指“整个训练样本批次”，即每次更新查看全部训练样本。
- DeepLearning.ai 的 newsletter 名为 **The Batch**，其命名也与机器学习中的这一概念有关。

与其他 gradient descent 版本的对比：

- 存在其它版本的 gradient descent，它们在每次更新时不查看整个训练集，而只查看训练数据的小子集。
- 本课程在线性回归中采用的是 batch gradient descent，即每次更新都使用全部训练样本。

## 5. Linear Regression 与 Batch Gradient Descent 的算法规范

### 5.1 目标

通过最小化代价函数 \(J(w,b)\)，学习参数 \(w,b\)，使线性模型
\[
f_{w,b}(x)=wx+b
\]
能够较好拟合训练数据。

### 5.2 假设与前提

- 模型为单变量线性模型：\(f_{w,b}(x)=wx+b\)；
- 训练集包含 \(m\) 个样本；
- 使用平方误差代价函数；
- 每次参数更新均使用全部 \(m\) 个训练样本，即 batch gradient descent；
- 学习率 \(\alpha>0\)；
- 更新时应同时更新 \(w\) 和 \(b\)。

### 5.3 代价函数

单变量线性回归的平方误差代价函数为：
\[
J(w,b)=\frac{1}{2m}\sum_{i=1}^{m}\left(f_{w,b}(x^{(i)})-y^{(i)}\right)^2
\]
代入 \(f_{w,b}(x^{(i)})=wx^{(i)}+b\)，得：
\[
J(w,b)=\frac{1}{2m}\sum_{i=1}^{m}\left(wx^{(i)}+b-y^{(i)}\right)^2
\]

### 5.4 梯度计算与推导

令第 \(i\) 个样本的预测误差为：
\[
e_i=f_{w,b}(x^{(i)})-y^{(i)}=wx^{(i)}+b-y^{(i)}
\]
则代价函数可写为：
\[
J(w,b)=\frac{1}{2m}\sum_{i=1}^{m}e_i^2
\]

对 \(w\) 求偏导：
\[
\frac{\partial J}{\partial w}
=
\frac{1}{m}\sum_{i=1}^{m}
\left(f_{w,b}(x^{(i)})-y^{(i)}\right)x^{(i)}
\]

对 \(b\) 求偏导：
\[
\frac{\partial J}{\partial b}
=
\frac{1}{m}\sum_{i=1}^{m}
\left(f_{w,b}(x^{(i)})-y^{(i)}\right)
\]

推导要点：对 \(\frac{1}{2m}\sum e_i^2\) 使用链式法则，平方项求导产生因子 \(2\)，与分母中的 \(2\) 相消；再对 \(e_i=wx^{(i)}+b-y^{(i)}\) 分别关于 \(w\) 和 \(b\) 求导，分别得到 \(x^{(i)}\) 和 \(1\)。

### 5.5 参数更新步骤

Batch gradient descent 的更新规则为：
\[
w := w-\alpha\frac{\partial J}{\partial w}
\]
\[
b := b-\alpha\frac{\partial J}{\partial b}
\]

代入梯度后得到：
\[
w := w-\alpha\frac{1}{m}\sum_{i=1}^{m}
\left(f_{w,b}(x^{(i)})-y^{(i)}\right)x^{(i)}
\]
\[
b := b-\alpha\frac{1}{m}\sum_{i=1}^{m}
\left(f_{w,b}(x^{(i)})-y^{(i)}\right)
\]

算法步骤：

- 初始化参数 \(w,b\)，视频演示中取 \(w=-0.1,\ b=900\)，通常也可初始化为 \(0\)；
- 计算当前参数下所有训练样本的预测值和误差；
- 对全部 \(m\) 个样本求和，计算 \(\partial J/\partial w\) 与 \(\partial J/\partial b\)；
- 使用学习率 \(\alpha\) 同时更新 \(w\) 与 \(b\)；
- 重复上述步骤，直到代价函数下降至较小值或达到收敛条件。

### 5.6 适用条件

- 适用于本节讨论的单变量 linear regression；
- 每次更新都需要遍历全部训练样本，因此单步计算与 \(m\) 相关；
- 本节只讨论 batch gradient descent；其它 gradient descent 变体每次可能只使用训练数据的小子集，但本课程此处对线性回归使用 batch gradient descent。

## 6. 可选实验与实践建议

主题句：视频后的 optional lab 用于巩固 gradient descent 的理解与代码实现。

Optional lab 内容包括：

- 复习 gradient descent 算法；
- 演示如何用代码实现 gradient descent；
- 绘制代价函数随训练迭代次数增加而下降的曲线；
- 绘制等高线图，观察随着 gradient descent 找到更好的参数 \(w,b\)，代价函数值逐步接近 global minimum。

实践建议：

- 阅读并运行 optional lab 中的代码；
- 不仅运行代码，还应尝试自己编写代码；
- 熟悉 gradient descent 代码，有助于未来实现该算法及类似算法。

关于 practice quizzes：

- 可通过 practice quizzes 检查对概念的理解；
- 第一次没有全部答对是正常的；
- 可多次参加 quiz，直到获得期望分数。

## 7. 本周总结与后续内容

主题句：本节结束第一周单变量 linear regression 的内容，并引出下一周的扩展方向。

本周结论：

- 已学习如何实现带一个变量的 linear regression；
- 已理解 gradient descent 如何更新参数并降低代价函数；
- 已理解 batch gradient descent 每次更新使用全部训练样本。

下一周将学习：

- 让 linear regression 处理多个特征，而不仅是一个特征，例如房屋面积之外的更多特征；
- 使 linear regression 拟合非线性曲线；
- 线性回归在实际应用中的实用技巧，以提升算法的实用性。

## 8. 关键易错点与结论

- **Batch 的含义**：batch gradient descent 中的 “batch” 指全部训练样本，不是每次只使用一个小批量样本。
- **求和范围**：梯度计算中的求和为 \(\sum_{i=1}^{m}\)，即遍历全部训练样本。
- **系数位置**：代价函数中为 \(\frac{1}{2m}\)，但梯度中平方项求导后变为 \(\frac{1}{m}\)。
- **初始化**：通常可将 \(w,b\) 初始化为 \(0\)；视频为展示运动轨迹，采用 \(w=-0.1,\ b=900\)。
- **更新方式**：应同时更新 \(w\) 与 \(b\)，并重复迭代，使代价函数逐步下降。
- **演示结论**：随着 gradient descent 迭代，代价函数下降，参数沿轨迹移动，最终到达 global minimum，并得到相对较好的直线拟合。
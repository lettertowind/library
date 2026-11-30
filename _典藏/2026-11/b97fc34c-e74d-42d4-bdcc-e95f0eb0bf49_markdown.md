## 1. 课程定位：从掌握算法到做出项目决策

本节主题句：课程已介绍多种 machine learning 算法，本节关注如何有效使用这些工具，即如何在 machine learning project 中反复决定“下一步做什么”。

- 已涉及的算法包括 linear regression、neural networks 与 deep learning；后续还会介绍 decision trees。
- 讲师观察到：有团队声称需要六个月构建 machine learning 系统，而更熟练的团队可能数周即可完成。
- 构建 machine learning 系统的效率，很大程度上取决于能否持续对“下一步做什么”做出良好决策。
- 本周目标是分享决策建议，减少在无效方向上的时间投入。

## 2. 核心问题：模型预测误差不可接受时的决策

本节主题句：当学习算法训练后误差仍然很大时，工程师通常面临多个候选改进方向，关键不是盲目尝试，而是判断哪个方向值得投入。

以 regularized linear regression 预测 housing prices 为例：

- 已实现 regularized linear regression，并采用“平方误差 + 正则化项”的代价函数。
- 训练模型后发现预测中存在不可接受的大误差，即 “unacceptably large errors in the predictions”。
- 此时需要决定下一步尝试什么。

视频列出的候选动作包括：

- 获取更多训练样本（more training examples），理由是更多数据可能提升性能。
- 若认为特征过多，尝试使用更小的特征集（smaller set of features）。
- 获取额外特征（additional features），例如加入房屋的其他属性。
- 对已有特征 $x_1,x_2,\dots$ 添加 polynomial features（多项式特征），例如 $x_1^2,x_2^2,x_1x_2$ 等。
- 调整正则化参数 $\lambda$：若认为 $\lambda$ 过大则减小；若认为 $\lambda$ 过小则增大。

讲师强调：在任一 machine learning application 中，上述措施有些可能有效，有些可能无效；有效构建系统的关键在于对时间投资方向做出好选择。

## 3. 案例中的算法组织：regularized linear regression

本节主题句：视频以 regularized linear regression 作为 housing prices 预测案例，但重点不在推导新算法，而在说明“误差大时如何决策”。为保持学术笔记完整性，以下按“目标—假设—步骤—代价函数—适用条件”整理该案例中涉及的算法框架。

### 3.1 目标

- 预测连续值 housing prices。
- 在拟合训练数据的同时，通过正则化项控制模型复杂度。
- 当训练后预测误差不可接受时，通过 diagnostics 判断应优先采取哪类改进措施。

### 3.2 假设与符号记法

采用课程常用符号：

- $m$：训练样本数。
- $n$：特征数。
- $x^{(i)}\in\mathbb{R}^n$：第 $i$ 个训练样本的输入特征向量。
- $y^{(i)}\in\mathbb{R}$：第 $i$ 个训练样本的目标值。
- $h_\theta(x)$：参数为 $\theta$ 的假设函数。
- $\lambda$：正则化参数，用于权衡平方误差项与正则化项。

线性假设可写为：

$$
h_\theta(x)=\theta_0+\theta_1x_1+\cdots+\theta_nx_n=\sum_{j=0}^{n}\theta_jx_j
$$

其中可令 $x_0=1$。若加入 polynomial features，则 $x_j$ 可表示 $x_1^2$、$x_2^2$、$x_1x_2$ 等变换后的特征。

### 3.3 步骤

- 准备 housing prices 数据与特征。
- 选择线性模型，或对已有特征构造 polynomial features。
- 选择正则化参数 $\lambda$。
- 优化正则化线性回归代价函数，得到参数 $\theta$。
- 训练后检查预测误差；若误差不可接受，则先运行 diagnostics，再决定是否增加数据、增删特征、增加 polynomial features 或调整 $\lambda$。

### 3.4 代价函数

视频仅说明该案例使用 “square error plus this regularization term”，未在转录中展开具体系数。按该课程常用 L2 正则化记法，代价函数可写为：

$$
J(\theta)=\frac{1}{2m}\sum_{i=1}^{m}\left(h_\theta(x^{(i)})-y^{(i)}\right)^2+\frac{\lambda}{2m}\sum_{j=1}^{n}\theta_j^2
$$

其中通常不对截距项 $\theta_0$ 正则化；若包含 $\theta_0$，则正则项求和下标可改为 $j=0$，但课程常规做法是 $j=1,\dots,n$。视频未给出该公式的逐步推导，也未明确正则项范数；上述为课程常用形式，用于保留“平方误差项 + 正则化项”的结构。

### 3.5 适用条件

- 任务为回归任务，目标值为连续值。
- 假设函数采用线性形式，或通过 polynomial features/特征映射扩展为线性可拟合形式。
- 需要选择 $\lambda$；$\lambda$ 过大或过小都可能影响性能。
- 视频未给出具体样本量、特征数量、误差数值或 $\lambda$ 取值，因此不能从本节转录中量化判断某一改进措施的效果。

## 4. 关键方法论：diagnostics

本节主题句：本周核心方法是使用 diagnostics 来指导 machine learning project 的下一步决策。

讲师给出的定义：

- diagnostic 是 “a test you can run to gain insight into what is or isn't working with a learning algorithm, to gain guidance into improving the performance”。
- 即：诊断是一种可运行的测试，用于洞察学习算法中哪些部分有效、哪些无效，并为提升性能提供指导。

diagnostics 的作用：

- 判断是否值得花费数周甚至数月收集更多训练数据。
- 如果诊断表明更多数据值得收集，则可进行数据收集投资，并期望提升性能。
- 如果诊断表明不值得，则可避免数月无效工作，从而节省时间。

成本与收益：

- diagnostics 可能需要时间来实现。
- 但运行诊断通常是对时间的良好利用，因为它能避免在错误方向上大量投入。
- 讲师强调：machine learning 项目的效率取决于能否反复做出关于“下一步做什么”的好决策。

## 5. 常见误解、边界情况与对比

本节主题句：视频明确指出，改进模型时不能把“更多数据”或“更多尝试”简单等同于更好性能，需要区分不同措施的有效性。

常见误解：

- 误解一：更多训练样本总是有帮助。讲师指出，有时更多训练数据帮助很大，有时帮助不大；有团队曾花费许多个月收集更多训练样本，但效果并不稳定。
- 误解二：预测误差大时，直接同时尝试增加数据、减少特征、增加特征、增加 polynomial features、调整 $\lambda$ 等方法即可。视频强调应先通过 diagnostics 判断问题所在与投入方向。
- 误解三：diagnostics 实现耗时，因此不值得做。讲师认为，虽然实现诊断需要时间，但运行诊断可节省数月时间，是很值得的时间投资。

边界情况：

- 当误差不可接受时，候选动作包括获取更多数据、减少特征、增加特征、增加 polynomial features、调整 $\lambda$，但这些动作并非对每个问题都有效。
- 视频未提供具体样本量、特征数、误差阈值或 $\lambda$ 数值，因此本节只能给出决策框架，不能给出数值化结论。
- diagnostics 本身可能需要额外实现成本；其价值在于帮助判断后续时间投入是否值得。

与其他方向的对比：

- 盲目收集数据：可能耗费数月且不一定提升性能。
- 先运行 diagnostics：可先判断“收集更多数据是否值得”，再决定是否投资数据收集。
- 调整模型结构/特征与调整正则化参数 $\lambda$ 属于不同改进方向；视频未在本节比较其优劣，而是将它们列为误差大时可能尝试的候选动作。

## 6. 本节结论与后续衔接

本节主题句：本节建立了 machine learning project 的决策问题：误差大时，应先诊断再选择改进方向，而不是盲目尝试所有候选措施。

- 本节未引入新的复杂算法，而是强调有效使用已有 machine learning 工具的方法论。
- 关键建议：对“下一步做什么”进行反复、良好的决策；利用 diagnostics 获得关于算法有效性与改进方向的洞察。
- 后续内容将首先讨论如何评估学习算法的性能，再展开不同 diagnostics 的使用方法。
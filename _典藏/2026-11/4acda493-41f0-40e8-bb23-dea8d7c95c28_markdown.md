# 倾斜数据集的误差指标（吴恩达机器学习 Deeplearning.ai p90 4.1）

**视频标签**：AI、神经网络、Python、人工智能、机器学习、深度学习、线上课堂

## 1. 问题背景：偏斜数据集下准确率指标失效

**主题句：** 当机器学习任务中正负样本比例严重偏离 50:50，即正类（rare class）极少时，常用的分类准确率（accuracy）和分类错误率（classification error）可能无法反映模型是否真正有用。

- **偏斜数据集（skewed data set）** 指正负样本比例远离均衡分布的数据集，尤其常见于罕见事件检测任务。视频以二元分类器检测罕见疾病为例：
  - 设 \(Y=1\) 表示患者患有该疾病，\(Y=0\) 表示未患病。
  - 假设模型在测试集上取得 \(1\%\) error，即 \(99\%\) correct diagnosis。表面上似乎很好。
  - 但若该疾病在人群中患病率仅为 \(0.5\%\)，即 \(P(Y=1)=0.005\)，则一个永远输出 \(Y=0\) 的非学习算法也会获得很高准确率。
- 常数预测算法 \(g(x)=0\) 的效果：
  - 该算法对所有患者都预测 \(Y=0\)。
  - 由于只有 \(0.5\%\) 患者实际患病，因此其错误率为 \(0.5\%\)，准确率为 \(99.5\%\)。
  - 该“笨算法”的 error 为 \(0.5\%\)，反而优于一个 error 为 \(1\%\) 的学习算法。
  - 但该算法从不诊断任何患者患病，因此不是有用的诊断工具。
- 这说明：仅看 \(1\%\) error 无法判断模型结果是真正好还是坏。
- 视频进一步指出，若有多个算法分别达到 \(99.5\%\)、\(99.2\%\)、\(99.6\%\) 的 accuracy，或分别具有 \(0.5\%\)、\(1\%\)、\(1.2\%\) 的 error，也很难直接判断哪个最好，因为最低 error 的算法可能只是永远预测 \(Y=0\)，没有诊断出任何正类。
- **关键结论：** 在偏斜数据集上，应使用不同于普通分类错误率的指标，例如 precision 和 recall，来评估学习算法。

## 2. 混淆矩阵：定义与符号记法

**主题句：** 为在罕见正类场景下评估学习算法，应构造 \(2\times 2\) 的混淆矩阵（confusion matrix），分别统计真实类别与预测类别的四种组合。

- 符号记法：
  - \(Y\in\{0,1\}\)：真实类别。视频中令 \(Y=1\) 表示罕见正类，例如罕见疾病；\(Y=0\) 表示负类。
  - \(\hat Y\in\{0,1\}\)：学习算法的预测类别。
  - \(TP\)：true positive，真实为正类且预测为正类。
  - \(FP\)：false positive，真实为负类但预测为正类。
  - \(FN\)：false negative，真实为正类但预测为负类。
  - \(TN\)：true negative，真实为负类且预测为负类。
- 视频中的混淆矩阵方向为：列表示 actual class，行表示 predicted class。可写为：

\[
\begin{array}{c|cc}
 & Y=1 & Y=0 \\\hline
\hat Y=1 & TP & FP \\
\hat Y=0 & FN & TN
\end{array}
\]

- 四个单元格的严格定义：
  - \(TP=\#\{i:Y_i=1,\hat Y_i=1\}\)：预测 positive，且真实 positive，因此称为 true positive。
  - \(TN=\#\{i:Y_i=0,\hat Y_i=0\}\)：预测 negative，且真实 negative，因此称为 true negative。
  - \(FP=\#\{i:Y_i=0,\hat Y_i=1\}\)：预测 positive，但真实不是 positive，因此称为 false positive。
  - \(FN=\#\{i:Y_i=1,\hat Y_i=0\}\)：预测 negative，但真实不是 negative，因此称为 false negative。
- 由混淆矩阵可得：
  - 实际正类总数：\(N_{\text{pos}}=TP+FN\)。
  - 实际负类总数：\(N_{\text{neg}}=FP+TN\)。
  - 预测为正类的总数：\(\#\{\hat Y=1\}=TP+FP\)。
  - 预测为负类的总数：\(\#\{\hat Y=0\}=FN+TN\)。

## 3. 实例数据：100 个交叉验证样本

**主题句：** 视频用一个包含 100 个交叉验证样本的例子说明混淆矩阵各单元格的计数方式，并据此计算 precision 与 recall。

- 在交叉验证集或测试集上共有 \(100\) 个样本。
- 逐项计数如下：
  - 真实类别 \(Y=1\)，预测类别 \(\hat Y=1\)：\(TP=15\)。
  - 真实类别 \(Y=0\)，预测类别 \(\hat Y=1\)：\(FP=5\)。
  - 真实类别 \(Y=1\)，预测类别 \(\hat Y=0\)：\(FN=10\)。
  - 真实类别 \(Y=0\)，预测类别 \(\hat Y=0\)：\(TN=70\)。
- 校验总数：
  \[
  TP+FP+FN+TN=15+5+10+70=100
  \]
- 实际正类总数：
  \[
  N_{\text{pos}}=TP+FN=15+10=25
  \]
- 实际负类总数：
  \[
  N_{\text{neg}}=FP+TN=5+70=75
  \]
- 该例中正负样本为 \(25\) 与 \(75\)，偏斜程度没有前述 \(0.5\%\) 罕见病例子那么极端，但仍属于正类较少的场景。

## 4. Precision 与 Recall 的定义与计算

**主题句：** 在罕见正类任务中，precision 衡量“预测为正类的样本中有多少是真正正类”，recall 衡量“实际正类中有多少被成功检测出来”。

### 4.1 Precision

- **定义：** precision 计算在所有预测为 \(Y=1\) 的患者中，实际患有该罕见疾病的比例。
- 公式：
  \[
  \text{Precision}
  =\frac{TP}{TP+FP}
  =\frac{TP}{\#\{\hat Y=1\}}
  \]
- 分母推导：预测为正类的样本被分为 true positive 与 false positive 两部分，因此预测正类总数等于 \(TP+FP\)。
- 在实例中：
  \[
  \text{Precision}
  =\frac{15}{15+5}
  =\frac{15}{20}
  =0.75
  =75\%
  \]
- 解释：在所有被模型判断为患病的患者中，模型有 \(75\%\) 的判断是正确的。

### 4.2 Recall

- **定义：** recall 计算在所有实际患有该罕见疾病的患者中，模型正确检测出患病的比例。
- 公式：
  \[
  \text{Recall}
  =\frac{TP}{TP+FN}
  =\frac{TP}{\#\{Y=1\}}
  \]
- 分母推导：实际正类样本被分为 true positive 与 false negative 两部分，因此实际正类总数等于 \(TP+FN\)。
- 在实例中：
  \[
  \text{Recall}
  =\frac{15}{15+10}
  =\frac{15}{25}
  =0.60
  =60\%
  \]
- 解释：在所有真正患病的患者中，模型检测出了 \(60\%\)。
- 因此，该学习算法在此例中具有：
  \[
  \text{Precision}=0.75,\qquad \text{Recall}=0.60
  \]

## 5. 与 Accuracy / Error 的对比及常见误解

**主题句：** 普通 accuracy 或 classification error 只给出整体错误比例，而 precision 与 recall 能分别揭示假阳性与假阴性问题，因此在偏斜数据中更有诊断价值。

- 一般分类准确率与错误率可写为：
  \[
  \text{Accuracy}
  =\frac{TP+TN}{TP+FP+FN+TN}
  \]
  \[
  \text{Error}
  =\frac{FP+FN}{TP+FP+FN+TN}
  =1-\text{Accuracy}
  \]
- 在偏斜数据中，多数负类会主导 accuracy。例如若 \(P(Y=1)=0.005\)，常数预测 \(Y=0\) 的算法有：
  \[
  TP=0,\quad FP=0,\quad FN=N_{\text{pos}},\quad TN=N_{\text{neg}}
  \]
  \[
  \text{Accuracy}
  =\frac{0+N_{\text{neg}}}{N}
  =\frac{N_{\text{neg}}}{N}
  =1-P(Y=1)
  =0.995
  \]
  \[
  \text{Error}
  =\frac{0+N_{\text{pos}}}{N}
  =P(Y=1)
  =0.005
  \]
  即 accuracy 为 \(99.5\%\)，error 为 \(0.5\%\)，但模型没有检测出任何正类。
- 对该常数预测算法：
  \[
  \text{Recall}
  =\frac{TP}{TP+FN}
  =\frac{0}{0+N_{\text{pos}}}
  =0
  \]
  因而 recall 能暴露该算法“从不预测正类”的问题。
- Precision 在“从不预测正类”时：
  \[
  \text{Precision}
  =\frac{TP}{TP+FP}
  =\frac{0}{0+0}
  \]
  数学上为 \(0/0\)，即未定义；实践中若算法没有预测出任何正类，通常将 precision 记为 \(0\)。
- 常见误解与边界情况：
  - 误解一：accuracy 高就说明模型好。偏斜数据中，永远预测多数类也可能取得很高 accuracy。
  - 误解二：error 最低的算法就是最好的。最低 error 可能来自从不预测正类的模型，因而不具备实际诊断价值。
  - 误解三：混淆 precision 与 recall 的分母。Precision 的分母是预测正类数 \(TP+FP\)；Recall 的分母是实际正类数 \(TP+FN\)。
  - 边界情况：若模型从不预测 positive，则 \(TP=0,FP=0\)，precision 为 \(0/0\)，实践中记为 0；recall 为 0。
  - 一般判断：一个算法若 precision 为 0 或 recall 为 0，通常不是有用算法。
- 视频强调：当存在 rare class 时，应同时查看 precision 与 recall，并确认两者都较高，才能更有信心认为学习算法给出了有用预测。

## 6. 视频中作为反例的“常数预测算法”

**主题句：** 视频用“永远预测 \(Y=0\)”的常数分类器作为非学习基线，说明仅依赖 accuracy/error 会导致错误判断。

### 6.1 常数预测算法 \(g(x)=0\)

- **目标：** 对所有输入样本输出 \(Y=0\)，作为偏斜数据下的反例基线，揭示高 accuracy 不等于有用。
- **假设：** 正类 \(Y=1\) 极罕见，负类 \(Y=0\) 占多数；模型不使用任何输入特征，也不进行学习。
- **步骤：**
  - 对每个样本 \(x\)，直接令预测值 \(\hat Y=0\)。
  - 在交叉验证集或测试集上统计混淆矩阵。
  - 计算 accuracy、error、precision、recall 等指标。
- **代价函数：** 该算法没有可训练参数，也没有优化目标，因此不存在传统意义上的代价函数；其评估仅依赖上述统计指标。
- **适用条件：** 仅适合作为基线或反例，用来说明偏斜数据中 accuracy/error 的局限性；在疾病诊断等需要识别正类的场景中不适用。
- **数值表现：** 若 \(P(Y=1)=0.005\)，则该算法的 accuracy 为 \(99.5\%\)，error 为 \(0.5\%\)，recall 为 \(0\)，precision 数学上未定义、实践中记为 \(0\)。尽管 accuracy 很高，但它没有诊断出任何患病患者。

## 7. 本节结论

**主题句：** 对于正负样本比例严重偏斜的任务，应使用混淆矩阵以及 precision、recall 等指标替代单一 accuracy/error 评估，并同时关注两类错误。

- 偏斜数据中，accuracy 和 classification error 可能被多数类主导。
- Precision 关注预测为正类的可靠性：\(\text{Precision}=TP/(TP+FP)\)。
- Recall 关注实际正类的检出率：\(\text{Recall}=TP/(TP+FN)\)。
- 在罕见病例子中，永远预测 \(Y=0\) 的算法 accuracy 为 \(99.5\%\)，但 recall 为 \(0\)，说明其无实际诊断价值。
- 在 100 个交叉验证样本的实例中：
  - \(TP=15\)，\(FP=5\)，\(FN=10\)，\(TN=70\)。
  - \(\text{Precision}=15/(15+5)=75\%\)。
  - \(\text{Recall}=15/(15+10)=60\%\)。
- 视频最后指出，下一节将讨论如何在 precision 与 recall 之间进行 trade-off，以优化学习算法性能。
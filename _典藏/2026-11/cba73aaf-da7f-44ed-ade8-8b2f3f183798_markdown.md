# 制定用于性能评估的基准（Baseline）

## 1. 主题与符号定义

本节讨论如何通过比较训练误差、交叉验证误差与基准性能（baseline level performance），判断学习算法是否存在 high bias 或 high variance。核心观点是：**不能只看训练误差的绝对值，而应看训练误差相对于合理期望性能的差距**，以及交叉验证误差相对于训练误差的差距。

符号记法如下：

- \(J_{\text{train}}\)：训练误差（training error）。在语音识别例子中，定义为训练集中算法未能完整、正确转录的音频片段所占百分比。
- \(J_{\text{cv}}\)：交叉验证误差（cross-validation error）。在独立交叉验证集上，按同一错误度量计算的错误率。
- \(J_{\text{baseline}}\)：基准性能水平（baseline level performance）。即可合理希望学习算法最终达到的错误水平。
- \(J_{\text{human}}\)：人类水平性能（human-level performance）。在语音识别例子中，定义为流利说话者转录同一批音频片段时的错误率。

误差率越低越好。诊断时重点关注两个差值：

\[
\Delta_{\text{bias}} = J_{\text{train}} - J_{\text{baseline}}
\]

\[
\Delta_{\text{var}} = J_{\text{cv}} - J_{\text{train}}
\]

其中：

- 若 \(\Delta_{\text{bias}}\) 较大，说明训练误差明显高于合理期望性能，算法可能存在 high bias 问题。
- 若 \(\Delta_{\text{var}}\) 较大，说明交叉验证误差明显高于训练误差，算法可能存在 high variance 问题。

“较大”没有固定绝对阈值，需要结合任务、数据噪声和可达到的性能经验判断。

## 2. 为什么需要基准性能

仅看训练误差可能产生误判。以语音识别为例，移动端网页搜索中用户常用语音输入，例如：

- “What is today’s weather?”
- “Coffee shops near me.”
- “I’m going to navigate too.”

这类音频中可能包含大量噪声，甚至人类也无法准确转录。因此，训练误差即使不为 0，也未必说明算法训练得很差。更合理的判断方式是：**训练误差是否显著高于人类水平或其它基准性能**。

基准性能的建立方式包括：

- 人类水平性能：在非结构化数据（如 audio、images、text）中常用。人类通常擅长理解语音、图像和文本，因此 human-level performance 是重要 benchmark。
- 已有竞争算法、先前实现或竞争者算法：若能测量其性能，可作为 baseline。
- 基于经验猜测：在缺乏直接测量时，可估计合理可达到的错误水平。
- 设计目标性能：即希望算法最终达到的错误水平。

注意：若任务可达到完美性能，baseline 可为 \(0\%\)；但对语音识别等含噪声任务，baseline 可能远高于 \(0\%\)。

## 3. 基准—偏差/方差诊断流程

以下按「目标—假设—步骤—代价函数—适用条件」组织该诊断流程。

### 目标

判断一个学习算法当前主要受 high bias 影响，还是主要受 high variance 影响，或二者兼有。

### 假设

- 可以测量或估计 \(J_{\text{train}}\)、\(J_{\text{cv}}\) 与 \(J_{\text{baseline}}\)。
- 训练集与交叉验证集使用一致的错误度量。
- 交叉验证集应独立于训练集，能够反映泛化性能。
- baseline 是合理的、可达到的性能参考，而非随意设定的理想值。

### 步骤

1. 在训练集上计算 \(J_{\text{train}}\)。
2. 在独立交叉验证集上计算 \(J_{\text{cv}}\)。
3. 估计或确定 \(J_{\text{baseline}}\)，例如人类水平性能。
4. 计算偏差差距：
   \[
   \Delta_{\text{bias}} = J_{\text{train}} - J_{\text{baseline}}
   \]
5. 计算方差差距：
   \[
   \Delta_{\text{var}} = J_{\text{cv}} - J_{\text{train}}
   \]
6. 根据两个差距判断 high bias / high variance。

### 判断准则

- 若 \(J_{\text{train}} - J_{\text{baseline}}\) 大，则存在 high bias。
- 若 \(J_{\text{cv}} - J_{\text{train}}\) 大，则存在 high variance。
- 若两个差距都大，则算法可能同时存在 high bias 和 high variance。

### 代价函数

该诊断流程本身不是训练算法，因此没有额外的训练代价函数。其诊断量为：

\[
\Delta_{\text{bias}} = J_{\text{train}} - J_{\text{baseline}}
\]

\[
\Delta_{\text{var}} = J_{\text{cv}} - J_{\text{train}}
\]

诊断的核心是解释这两个差值，而不是最小化某个新的训练目标。

### 适用条件

- 当数据存在噪声，或达到 \(0\) 误差不现实时，尤其需要使用 baseline。
- 当训练误差绝对值看似较高时，应改为询问：训练误差相对于希望达到的性能是否高。
- 当交叉验证误差显著高于训练误差时，应重点考虑 high variance。
- 该方法可用于语音识别、图像、文本等非结构化数据任务，也适用于其它可建立合理 baseline 的监督学习任务。

## 4. 语音识别实例

### 4.1 实例一：主要问题为 high variance

给定语音识别任务，测得：

\[
J_{\text{human}} = 10.6\%
\]

\[
J_{\text{train}} = 10.8\%
\]

\[
J_{\text{cv}} = 14.8\%
\]

计算偏差差距：

\[
\Delta_{\text{bias}} = J_{\text{train}} - J_{\text{baseline}}
= 10.8\% - 10.6\%
= 0.2 \text{ 个百分点}
\]

视频中将该差距表述为约 \(0.2\%\) 的差距。

计算方差差距：

\[
\Delta_{\text{var}} = J_{\text{cv}} - J_{\text{train}}
= 14.8\% - 10.8\%
= 4.0 \text{ 个百分点}
\]

视频中表述为约 \(4\%\) 的差距。

判断：

- \(J_{\text{train}}=10.8\%\) 单独看似乎较高，且会让人误以为存在 high bias。
- 但人类水平性能为 \(10.6\%\)，训练误差仅比人类高约 \(0.2\) 个百分点，说明训练集表现已接近人类水平。
- 交叉验证误差 \(14.8\%\) 明显高于训练误差 \(10.8\%\)，二者差距约 \(4.0\) 个百分点。
- 因此，该算法的主要问题是 high variance，而不是 high bias。

常见误解：如果只看训练误差 \(10.8\%\)，可能认为“训练集错误率超过 10%，所以一定是 high bias”。但在含噪声语音数据中，人类也会产生 \(10.6\%\) 的错误，因此必须相对 baseline 判断。

### 4.2 实例二：主要问题为 high bias

第二个例子中，若基准性能、训练误差和交叉验证误差呈现如下关系：

\[
\Delta_{\text{bias}} = J_{\text{train}} - J_{\text{baseline}} = 4.4\%
\]

而 \(J_{\text{cv}}\) 仅比 \(J_{\text{train}}\) 略大，即：

\[
\Delta_{\text{var}} = J_{\text{cv}} - J_{\text{train}} \text{ 较小}
\]

判断：

- 训练误差远高于人类水平或希望达到的 baseline，偏差差距为 \(4.4\%\)。
- 交叉验证误差只比训练误差略高，方差差距小。
- 因此，该算法主要问题是 high bias。

### 4.3 实例三：同时存在 high bias 与 high variance

若测得：

\[
\Delta_{\text{bias}} = J_{\text{train}} - J_{\text{baseline}} = 4.6\%
\]

\[
\Delta_{\text{var}} = J_{\text{cv}} - J_{\text{train}} = 4.2\%
\]

判断：

- 训练误差相对 baseline 的差距较大，为 \(4.6\%\)，说明存在 high bias。
- 交叉验证误差相对训练误差的差距也较大，为 \(4.2\%\)，说明存在 high variance。
- 因此，算法可能同时存在 high bias 和 high variance。
- 讲师指出，这种情况可能发生，但在实际学习应用中不一定会经常出现。

## 5. 常见误解、边界情况与对比

- **误解：训练误差高就一定 high bias。**  
  正确理解：应比较 \(J_{\text{train}}\) 与 \(J_{\text{baseline}}\)。若数据本身噪声很大，人类也只有 \(10.6\%\) 错误率，则 \(J_{\text{train}}=10.8\%\) 并不说明训练表现差。

- **误解：交叉验证误差高于训练误差就一定只说明过拟合。**  
  在本节语境中，\(J_{\text{cv}} - J_{\text{train}}\) 大是 high variance 的信号；但若训练误差本身也远高于 baseline，则可能同时存在 high bias 与 high variance。

- **边界：baseline 不一定为 \(0\%\)。**  
  对可完美完成的任务，baseline 可为 \(0\%\)；对含噪声语音等任务，baseline 可能远高于 \(0\%\)。因此不能机械地以 \(0\%\) 作为训练误差目标。

- **边界：baseline 的可靠性影响诊断。**  
  若 baseline 估计过低，可能夸大 high bias；若 baseline 估计过高，可能掩盖 high bias。因此 baseline 应来自人类水平、已有算法、先前实现或合理经验估计。

- **对比：只看绝对训练误差 vs 看相对差距。**  
  绝对训练误差 \(10.8\%\) 可能显得高；但相对 human-level performance 只差 \(0.2\) 个百分点时，训练表现已接近可达到水平。诊断应主要看两个 gap：\(J_{\text{train}}-J_{\text{baseline}}\) 与 \(J_{\text{cv}}-J_{\text{train}}\)。

- **前提：错误度量一致。**  
  \(J_{\text{train}}\)、\(J_{\text{cv}}\) 与 \(J_{\text{baseline}}\) 应使用同一错误定义，例如语音识别中均定义为“未能完整正确转录的音频片段百分比”。

## 6. 总结

判断学习算法是否存在 high bias 或 high variance 时，应建立合理的 baseline level performance，并测量三个量：\(J_{\text{baseline}}\)、\(J_{\text{train}}\)、\(J_{\text{cv}}\)。

关键诊断规则为：

\[
J_{\text{train}} - J_{\text{baseline}} \text{ 大} \Rightarrow \text{high bias}
\]

\[
J_{\text{cv}} - J_{\text{train}} \text{ 大} \Rightarrow \text{high variance}
\]

两个差距都大时，算法可能同时存在 high bias 与 high variance。对语音、图像、文本等非结构化数据任务，human-level performance 常是重要 baseline；但在含噪声数据中，不应期待误差降到 \(0\%\)，而应判断训练误差是否显著高于合理可达到的性能水平。
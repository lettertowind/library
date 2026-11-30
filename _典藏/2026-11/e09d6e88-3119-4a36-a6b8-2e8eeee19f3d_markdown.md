# 3.1 使用多个决策树（Tree Ensemble）

> 课程主题：单一 Decision Tree 的脆弱性与 Tree Ensemble 的基本思想。  
> 注：转录文本中的 “year shape/year” 按语义应记作 **ear shape/ears**；以下使用正确术语，并保留英文专有名词。

## 1. 主题句与核心结论

**主题句：** 单一 Decision Tree 对训练数据的小扰动可能高度敏感，因此更稳健的做法是训练多棵 Decision Tree 组成 **Tree Ensemble**，并通过投票聚合各树预测。  
**核心结论：** 视频以“猫/非猫”分类为例说明：仅改变一个训练样本即可改变根节点最优分裂特征，并导致后续子树完全不同；采用三棵树的 Tree Ensemble 后，最终预测由多数投票决定，从而降低对任一单树行为的敏感性。

- 单一 Decision Tree 的弱点：对数据小变化高度敏感（highly sensitive to small changes in the data）。
- 解决思路：不只构建一棵树，而构建大量 Decision Tree，称为 **Tree Ensemble**。
- Tree Ensemble 的定义：一组多棵树的集合（a collection of multiple trees）。
- 聚合方式：对新的测试样本，让各树分别推理并投票，取多数票作为最终预测。

## 2. 术语定义与符号记法

**主题句：** 为后续讨论，先明确本节涉及的关键术语与符号；视频未引入复杂数学符号，以下符号化表述用于清晰记录投票机制。

- **Decision Tree（决策树）**：一种递归地依据特征进行数据划分、并在叶节点给出预测的分类模型。
- **Tree Ensemble（树集成）**：由多棵 Decision Tree 组成的集合；其预测由各树预测聚合得到。本节采用 **majority vote（多数投票）**。
- **Root node（根节点）**：决策树最顶层的分裂节点；其分裂特征由信息增益等准则选择。
- **Information gain（信息增益）**：决策树选择分裂特征时使用的准则，用于衡量分裂带来的纯度提升；视频指出根节点会选择“最高信息增益特征”，但未给出显式公式。
- **Training example（训练样本）**：用于训练模型的一个样本实例。
- **Inference（推理）**：将新样本沿已训练的树从根节点走到叶节点并得到预测的过程。
- **Majority vote（多数投票）**：各树给出预测后，以票数最多的类别作为最终预测。

**符号记法：** 设树集成包含 \(m\) 棵树 \(T_1,\dots,T_m\)，测试样本为 \(x\)，第 \(i\) 棵树的预测为 \(\hat y_i=T_i(x)\)。本节视频示例中 \(m=3\)。多数投票可记为：

\[
\hat y=\operatorname{majority}(\hat y_1,\dots,\hat y_m)
\]

本节视频中：

\[
\hat y=\operatorname{majority}(\text{cat},\ \text{not cat},\ \text{cat})=\text{cat}
\]

说明：视频未给出 Information gain 的显式公式、树深度、叶子数或训练代价函数；上述多数投票公式是为记录聚合机制而补充的符号化表述，不是讲师板书公式。

## 3. 单一 Decision Tree 的脆弱性：实例记录

**主题句：** 视频通过“仅改变一个训练样本”的例子论证单一 Decision Tree 的不稳健性：根节点分裂特征会改变，左右子集与递归子树也随之完全不同。

- 数据集规模：视频示例涉及 **10 个训练样本**。
- 原始样本设定：一个猫样本具有 **pointy ears（尖耳）**、**round face（圆脸）**、**whiskers absent（无胡须）**。
- 修改操作：仅将该样本改为另一个猫样本，属性变为 **floppy ears（垂耳）**、**round face（圆脸）**、**whiskers present（有胡须）**。
- 修改前根节点最优分裂特征：**ear shape（耳朵形状）**。
- 修改后根节点最高信息增益特征：变为 **whiskers（胡须）**，而非 ear shape。
- 直接后果：根节点左右子集变为完全不同的数据子集。
- 递归后果：继续递归运行 Decision Tree 学习算法后，左右两侧构建出的子树也完全不同。
- 结论：改变一个训练样本即可导致根节点选择不同分裂，并产生完全不同的树；因此单一 Decision Tree 算法不够稳健（not that robust）。

## 4. Tree Ensemble 的预测机制（算法化整理）

**主题句：** Tree Ensemble 通过训练多棵合理但可能略有差异的树，并在预测时聚合各树输出，以提高整体鲁棒性与预测准确性。以下按“目标—假设—步骤—代价函数—适用条件”组织。

### 4.1 目标

- 提高预测准确性（more accurate predictions）。
- 降低整体算法对任一单棵树行为的敏感性。
- 通过多棵树投票，使最终预测更稳健（more robust）。

### 4.2 假设

- 每棵树都是一个“看似合理但可能略有不同”的分类器（plausible but maybe slightly different decision trees）。
- 各树可能对同一测试样本给出不同预测；通过投票可聚合分歧。
- 本节示例假设各树具有相同投票权重，采用多数投票。

### 4.3 步骤

- 步骤 1：训练得到多棵 Decision Tree，组成 Tree Ensemble。
- 步骤 2：对一个新的测试样本 \(x\)，让每棵树分别执行 inference。
- 步骤 3：收集各树预测 \(\hat y_1,\dots,\hat y_m\)。
- 步骤 4：进行 majority vote，以票数最多的类别作为最终预测。
- 步骤 5：输出最终预测 \(\hat y\)。

### 4.4 代价函数

- 视频本节未给出 Tree Ensemble 的显式代价函数或目标函数。
- 视频仅说明单棵树内部会依据 Information gain 选择分裂特征；未展开 Information gain 公式。
- 因此，本节不补写代价函数公式，以避免引入视频未讨论的内容。

### 4.5 适用条件

- 适用于分类任务；本节实例为“猫 vs 非猫”二分类。
- 适用于单一 Decision Tree 对训练数据扰动敏感、需要提升鲁棒性的场景。
- 需要定义多棵树预测的聚合方式；本节采用多数投票。
- 视频未讨论回归任务、概率平均、加权投票或树数量对性能的影响等边界条件。

## 5. 三棵树投票实例

**主题句：** 视频使用三棵树的 Tree Ensemble 展示多数投票过程：三棵树对同一测试样本给出不同预测，最终由多数票得到“猫”。

- 测试样本属性：
  - **pointy ears（尖耳）**
  - **not round face shape（非圆脸）**
  - **whiskers present（有胡须）**
- 第一棵树：按自身路径执行 inference，预测为 **cat**。
- 第二棵树：按自身路径执行 inference，预测为 **not cat**。
- 第三棵树：按自身路径执行 inference，预测为 **cat**。
- 投票统计：三棵树中 **2 票 cat**、**1 票 not cat**。
- 多数投票结果：最终预测为 **cat**。
- 视频说明：该最终预测恰好是正确预测。
- 鲁棒性解释：每棵树只拥有 3 票中的 1 票，或在更多树中只拥有众多票中的 1 票，因此整体算法不会过度受任一单棵树影响。

## 6. 常见误解、边界情况与方法对比

**主题句：** 本节的核心对比是单一 Decision Tree 与 Tree Ensemble；视频同时指出单树不稳健的边界情况，但未展开树集成的全部训练细节。

- 常见误解：认为训练出一棵 Decision Tree 后模型就足够稳定。视频反例表明，仅改变一个训练样本即可改变根节点分裂特征，并导致完全不同的树。
- 边界情况：数据小扰动能显著影响根节点最优分裂；本节示例中根节点分裂特征由 **ear shape** 变为 **whiskers**。
- 方法对比：
  - 单一 Decision Tree：结构可能对训练样本变化高度敏感，鲁棒性不足。
  - Tree Ensemble：由多棵树投票，降低对任一单树的依赖，提高整体鲁棒性。
- 投票边界：本节仅说明多数投票；未讨论平票处理、加权投票、树间相关性、树数量选择等问题。
- 训练边界：本节尚未说明如何得到“多棵不同但合理的树”；该问题留待后续视频讨论。

## 7. 后续内容与关键伏笔

**主题句：** 视频末尾指出，构建多棵合理但略有差异的 Decision Tree 需要统计学中的有放回抽样技术，这是后续构建 Tree Ensemble 的关键。

- 下一视频主题：统计学中的 **sampling with replacement（有放回抽样）**；转录文本近似为 “something worth replacement”，按语义应为 sampling with replacement。
- 该技术的作用：用于构建多棵不同的 Decision Tree，从而形成可投票的 Tree Ensemble。
- 本节尚未展开：如何具体采样、如何训练每棵树、如何控制树之间差异。

## 8. 本节总结

**主题句：** 本节从单一 Decision Tree 的敏感性出发，引出 Tree Ensemble 的定义、动机与多数投票预测机制。

- 单一 Decision Tree 可能因一个训练样本变化而产生不同根分裂和完全不同子树。
- Tree Ensemble 是包含多棵 Decision Tree 的集合。
- 对测试样本，各树分别 inference 并 majority vote。
- 三棵树示例中，预测票数为 cat: 2、not cat: 1，最终预测 cat。
- 多树投票使整体算法对任一单树行为不敏感，从而更稳健。
- 后续将介绍 sampling with replacement 作为构建树集成的关键技术。
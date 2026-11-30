---
term: TPFPFNTN 四项计数
aliases: [TP, FP, FN, TN, true positive, false positive, 真阳性, 假阳性, 假阴性, 真阴性]
kind: concept
domain: 机器学习
tags: [概念/concept, 领域/机器学习]
stage: "P90 · 4.1 倾斜数据集的误差指标"
order: 90
created: 2026-11-30
updated: 2026-11-30
---

# TPFPFNTN 四项计数

> 别名：TP、FP、FN、TN、true positive、false positive、真阳性、假阳性、假阴性、真阴性

**混淆矩阵中按预测正误与真实类别组合出的四个样本计数。**

## 解释

TP 是预测正且真实正，FP 是预测正但真实负（误报），FN 是预测负但真实正（漏报），TN 是预测负且真实负。命名规则是：第一个词表示预测对不对，第二个词表示预测成了什么类。

## 有什么用

- 手工统计小数据集上的模型表现
- 推导 precision、recall、accuracy 的分子分母

## 关键要点

- TP=#{Y=1, Ŷ=1}；TN=#{Y=0, Ŷ=0}
- FP=#{Y=0, Ŷ=1}，即误报、假警报
- FN=#{Y=1, Ŷ=0}，即漏报，罕见病场景中最危险
- 校验恒等式：TP+FP+FN+TN=样本总数
- 实际正类数=TP+FN；预测正类数=TP+FP

## 边界与易混淆

命名以「预测结果」为主语，容易与真实类别混淆；记法是 True/False 修饰 Positive/Negative。

## 关联

- [[混淆矩阵]] — 上位概念
- [[精确率]] — 组合使用
- [[召回率]] — 组合使用

## 自测

患者实际没病但模型预测有病，属于哪一项？对 precision 还是 recall 有害？::FP（假阳性），它会拉低 precision（进入分母 TP+FP），不影响 recall。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p90 4.1 倾斜数据集的误差指标](https://www.bilibili.com/video/BV1Pa411X76s?p=90) · 2026-11-30

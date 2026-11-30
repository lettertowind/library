---
term: Privacy-preserving computing
aliases: [隐私保护计算, privacy-preserving computing]
kind: concept
domain: 计算机/安全/隐私
tags: [概念/concept, 领域/计算机]
stage: "P42 · （选修）Andrew Ng对话Feifei Li-以人为本的人工智能研究"
order: 42
created: 2026-11-30
updated: 2026-11-30
---

# Privacy-preserving computing

> 别名：隐私保护计算、privacy-preserving computing

**不暴露原始敏感数据也能完成计算与模型训练的技术集合。**

## 解释

在医疗等真实人类场景中，隐私是 AI 落地的关键约束，相关工具箱包括端侧推理、联邦学习、差分隐私与加密。

## 有什么用

- 医疗 AI 的隐私合规
- 在不共享原始数据的前提下训练模型

## 关键要点

- 深度相机不采集 RGB 可保护隐私
- 端侧推理减少原始数据外传
- 联邦学习在本地训练、聚合参数
- 差分隐私与加密提供形式化保护
- 需求正推动医疗场景的新 ML 技术

## 边界与易混淆

是技术集合，不是单一算法；访谈未展开各技术细节。

## 关联

- [[Ambient Intelligence]] — 组合使用
- [[部署]] — 组合使用

## 自测

为什么端侧推理有助于隐私保护？::原始数据可在本地设备处理，减少上传到中心服务器的暴露面。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p42 （选修）Andrew Ng对话Feifei Li-以人为本的人工智能研究](https://www.bilibili.com/video/BV1Pa411X76s?p=42) · 2026-11-30

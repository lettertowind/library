---
term: K-means 图像压缩
aliases: [image compression, K-means 图像压缩, 图像压缩]
kind: concept
domain: 计算机/AI/应用
tags: [概念/concept, 领域/计算机]
stage: "P112 · 2.6 选择聚类数量"
order: 112
created: 2026-11-30
updated: 2026-11-30
---

# K-means 图像压缩

> 别名：image compression、K-means 图像压缩、图像压缩

**用 K-means 把图像像素颜色聚成 K 种代表色以减少存储的应用。**

## 解释

把每个像素视为颜色空间中的样本，K-means 得到 K 个簇中心作为调色板，再用中心颜色替换原像素。K 越大图像质量越好，但压缩收益越小，需要在质量与文件大小间权衡。

## 有什么用

- 图像有损压缩
- 直观演示 K-means

## 关键要点

- 像素颜色作为样本，簇中心作为压缩后的代表色。
- K 小 → 压缩强、质量差；K 大 → 质量好、压缩弱。
- 编程练习中常用来演示 K-means。
- K 的选择取决于对图像质量和文件大小的要求。

## 边界与易混淆

属于有损压缩；颜色空间和像素数会影响效果。

## 关联

- [[K-means 算法]] — 组合使用
- [[选择聚类数量]] — 组合使用

## 自测

图像压缩中增大 K 的 trade-off 是什么？::图像质量提升，但压缩程度/节省空间下降。

## 出处

- [(强推|双字)最新吴恩达机器学习Deeplearning.ai课程 p112 2.6 选择聚类数量](https://www.bilibili.com/video/BV1Pa411X76s?p=112) · 2026-11-30

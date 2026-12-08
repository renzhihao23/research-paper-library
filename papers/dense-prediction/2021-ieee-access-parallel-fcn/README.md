---
paper_id: 2021-ieee-access-parallel-fcn
title: "Parallel Fully Convolutional Network for Semantic Segmentation"
authors:
  - Jian Ji
  - Xiaocong Lu
  - Mai Luo
  - Minghui Yin
  - Qiguang Miao
  - Xiangzeng Liu
year: 2021
venue: IEEE Access
doi: 10.1109/ACCESS.2020.3042254
status: skimmed
primary_category: dense-prediction
secondary_tags:
  - Semantic-Segmentation
  - Fully-Convolutional-Network
  - Edge-Aware-Segmentation
  - CNN
pdf: ./paper.pdf
sha256: 6E91DE6071EABD94D3AA0FC45CB38A85AE3EE9B61D0BA8CB7D17DFCF1F2DE36A
note: null
citation_map: null
zotero_item_key: 6EVE5I3E
zotero_citation_key: 2021-ieee-access-parallel-fcn
---

# Parallel Fully Convolutional Network

## 一句话结论

使用并行全卷积结构并结合 HED 边缘信息，缓减反复上采样和反卷积带来的信息损失，提高语义分割的边界与空间一致性。

## 问题与方法

- 问题：FCN 中的重复上采样和反卷积会造成信息损失。
- 问题：像素之间关系不足，边界区域容易出现预测不一致。
- 方法：构建并行全卷积网络，并整合 holistically-nested edge detection。
- 融合：利用边缘信息改善语义分割结果。

## 关键信息

- PDF 共 10 页。
- 摘要报告在 PASCAL VOC 2012、PASCAL-Context 和 Cityscapes 上评估。
- 主贡献是语义分割结构，归入 `dense-prediction`。

## 阅读入口

- [论文 PDF](./paper.pdf)

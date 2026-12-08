---
paper_id: 2019-ieee-access-bootstrap-dbn
title: "A Construction Approach to Prediction Intervals Based on Bootstrap and Deep Belief Network"
authors:
  - Jian Ji
  - Yong Sun
  - Fandong Kong
  - Qiguang Miao
year: 2019
venue: IEEE Access
doi: 10.1109/ACCESS.2019.2938214
status: skimmed
primary_category: learning-methods
secondary_tags:
  - Uncertainty-Quantification
  - Prediction-Intervals
  - Deep-Belief-Network
  - Bootstrap
pdf: ./paper.pdf
sha256: 87853B2A4659F8D3D3FB710276BA12163427D60B029A1D762E7B6BD75DE30B0E
note: null
citation_map: null
zotero_item_key: DKSZF2M5
zotero_citation_key: 2019-ieee-access-bootstrap-dbn
---

# Bootstrap and Deep Belief Network for Prediction Intervals

## 一句话结论

使用深层 belief network 完成预测，通过 Bootstrap 构造预测区间，并把区间质量纳入网络代价函数，以改善复杂、高噪声问题中的不确定性表达。

## 问题与方法

- 问题：复杂预测任务受多因素和高噪声影响，传统神经网络给出的预测区间质量不足。
- 预测器：使用多层 Deep Belief Network 学习输入与目标之间的映射。
- 区间构造：使用 Bootstrap 提升抗干扰能力并简化区间构造。
- 训练目标：引入基于预测区间的代价函数。

## 关键信息

- PDF 共 11 页。
- 论文在 5 个合成或真实案例上评估预测区间质量。
- 文献重点是预测区间宽度、置信水平与可靠性，不是图像分类。

## 阅读入口

- [论文 PDF](./paper.pdf)

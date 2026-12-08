---
paper_id: 2027-pr-spectvit
title: "SpectVit: Spectral-spatial gating for efficient vision transformers"
authors:
  - Teng Sun
  - Jian Ji
  - Junkun Li
  - Zeye Xu
year: 2027
venue: Pattern Recognition
doi: 10.1016/j.patcog.2026.114749
status: reviewed
primary_category: models-and-architectures
secondary_tags:
  - Vision-Transformer
  - Window-Attention
  - Spectral-Modeling
  - Global-Context
  - Hierarchical-Backbone
  - Lightweight
  - Dense-Prediction
pdf: ./paper.pdf
sha256: 6E979EF23CB8257A52BCBEF577F3F57E1B7B18F2A31EDF7EAE517EDCB461C1EC
note: ../../../notes/2027-pr-spectvit-close-reading.md
citation_map: ../../../notes/2027-pr-spectvit-citation-map.md
zotero_item_key: LIVXFRQ8
zotero_citation_key: 2027-pr-spectvit
---

# SpectVit

## 一句话结论

SpectVit 用一条轻量、全局的频域门控分支补足窗口注意力的跨窗口结构建模能力，同时保留局部窗口分支的细节优势，在相近参数量和 FLOPs 下取得更强的精度—效率平衡。

## 问题与方法

- 问题：窗口自注意力降低复杂度，但感受野受窗口限制，全局结构难以直接交互。
- 核心方案：Spectral Window Self-Attention（SWSA），双分支融合局部窗口注意力与全图 2D FFT 频域门控。
- 局部增强：窗口分支前使用 Coordinate Attention；MLP 改为四组多尺度深度可分离卷积。
- 架构：四阶段层级视觉主干，提供 T/S/B 三种规模。

## 关键结果

- ImageNet-1K：SpectVit-T 为 75.6% / 4.1M / 0.5G；SpectVit-S 为 78.7% / 9.0M / 1.1G；SpectVit-B 为 80.3% / 14.1M / 1.7G。
- COCO RetinaNet：SpectVit-B 达到 37.6 mAP。
- ADE20K Semantic FPN：SpectVit-S 达到 37.5 mIoU。
- 消融：相对于普通窗口注意力，频谱—空间门控带来 +1.8% Top-1；再加入多尺度卷积 MLP 后总提升 +2.5%。

## 主要限制

- FFT 在极低功耗或超高分辨率场景的收益仍需单独验证。
- 频域门控有效性的理论解释弱于实证与可视化证据。
- 分割任务的提升较温和，不能表述为全面大幅领先。

## 阅读入口

- [完整精读](../../../notes/2027-pr-spectvit-close-reading.md)
- [引用知识地图](../../../notes/2027-pr-spectvit-citation-map.md)
- [论文 PDF](./paper.pdf)

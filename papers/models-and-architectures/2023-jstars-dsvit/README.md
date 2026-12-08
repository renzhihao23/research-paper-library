---
paper_id: 2023-jstars-dsvit
title: "DSViT: Dynamically Scalable Vision Transformer for Remote Sensing Image Segmentation and Classification"
authors:
  - Falin Wang
  - Jian Ji
  - Yuan Wang
year: 2023
venue: IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing
doi: 10.1109/JSTARS.2023.3285259
status: skimmed
primary_category: models-and-architectures
secondary_tags:
  - Vision-Transformer
  - CNN-Transformer-Hybrid
  - Dynamic-Depth
  - Remote-Sensing
  - Semantic-Segmentation
  - Image-Classification
pdf: ./paper.pdf
sha256: F88849530C31AE0C82602B6788D65C3B97F3FC80EAFA3CE2ED30B8544F2D68FE
note: null
citation_map: null
zotero_item_key: R7EC482F
zotero_citation_key: 2023-jstars-dsvit
---

# DSViT

## 一句话结论

DSViT 结合卷积特征和 Transformer 特征，并依据输入图像规模动态选择模型深度，在遥感分类和分割任务中平衡全局建模与计算开销。

## 问题与方法

- 问题：单卷积模型难以充分提取全局信息。
- 问题：纯 Transformer 模型的计算开销较高。
- 方法：构建动态可扩展的注意力模型，融合 CNN 和 Transformer 特征。
- 深度：根据输入图像大小动态选择模型深度。

## 关键信息

- PDF 共 12 页。
- 摘要报告在 2 个遥感分类数据集和 2 个遥感分割数据集上验证。
- UC Merced 分类准确率为 96.16%，mPA 为 93.44%。
- Potsdam 分割准确率为 91.5%，F1 为 92.86%。

## 阅读入口

- [论文 PDF](./paper.pdf)

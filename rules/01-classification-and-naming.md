# 分类与命名规则

## 分类原则

按论文的**主要技术贡献**分类，不按它偶然使用的数据集分类。每篇论文只有一个主分类，可以有多个标签。

当前一级分类：

| 分类 | 判定 |
| --- | --- |
| `01_高效视觉主干` | 提出可迁移到分类、检测、分割的 backbone |
| `02_经典注意力与ViT` | 基础 ViT 或注意力机制本身 |
| `03_频域建模` | 核心创新是 Fourier、wavelet 或 spectral operator |
| `04_密集预测` | 目标检测、实例分割、语义分割的结构创新 |
| `05_轻量化主干` | 主要目标是移动端、低 FLOPs/低延迟部署 |

如果论文同时是“高效主干 + 频域增强”，以 `01_高效视觉主干` 为主分类，`频域增强` 和 `高效ViT` 作为标签。

## 推荐标签

- `Vision-Transformer`
- `Window-Attention`
- `Spectral-Modeling`
- `Global-Context`
- `Hierarchical-Backbone`
- `Lightweight`
- `Dense-Prediction`
- `Reproduction-Ready`
- `Survey`

标签词表由 `00_阅读索引/标签词表.md` 统一维护；优先复用已有标签。

## PDF 文件名

```text
YYYY_Venue_ModelOrTopic_Short-English-Title_Paper.pdf
```

要求：

- 使用 ASCII 字母、数字、下划线和连字符。
- 不使用空格、斜杠、冒号、问号、全角标点或版本号作为唯一区分。
- `Venue` 使用简短缩写，如 `CVPR`、`ICCV`、`PR`、`arXiv`。
- 短标题控制在便于扫读的长度，优先保留模型名和核心技术。
- 补充材料使用 `_Supp.pdf`，预印本使用 `YYYY_arXiv_..._Preprint.pdf`。

## 非 PDF 文件

- `README.md`：论文元数据与入口。
- `YYYY_..._Note.md`：仅当单篇笔记必须与 PDF 同目录时使用。
- `YYYY_..._Figures/`：从论文导出的关键图，仅用于必要展示并注明页码。


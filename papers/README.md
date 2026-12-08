# 论文库

按论文的主要技术贡献划分宽分类。每篇论文只保留一个目录，细分主题通过标签和精读笔记表达。

| 目录 | 收录范围 |
| --- | --- |
| `models-and-architectures` | ViT、CNN、混合架构、高效主干和频域增强模型 |
| `learning-methods` | 表示学习、正则化、概率预测和不确定性建模 |
| `dense-prediction` | 检测、实例分割和语义分割方法 |
| `uncategorized` | 已入库但尚未完成分类判断的论文 |

## 存储协议

```text
papers/
└─ broad-category/
   └─ YYYY-venue-paper-id/
      ├─ README.md
      ├─ paper.pdf
      ├─ assets/
      ├─ supplement/
      └─ reproduce/
```

- 一个目录只放一篇论文。
- 目录层级最多为 `papers/宽分类/论文ID/`。
- `paper.pdf` 是稳定文件名，论文身份由目录 ID 表达。
- 论文卡片固定为 `README.md`。
- `assets/`、`supplement/` 和 `reproduce/` 只在确有内容时创建。
- 研究方向、任务和模型特征使用标签表达，不为每个小主题建立目录。

新增宽分类时，必须同时更新本文件、分类规范、论文索引和导航链接。

新增论文时，同时更新论文卡片、论文索引和阅读队列。

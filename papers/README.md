# 论文库

按论文的主要技术贡献分类。每篇论文只在一个主目录下保留原件，跨领域关系通过标签和精读笔记表达。下表是默认分类，不是封闭枚举；长期出现新方向时可以增加一级或二级分类。

| 目录 | 收录范围 |
| --- | --- |
| `efficient-backbones` | 可迁移到分类、检测和分割的高效 backbone |
| `attention-and-vit` | ViT、窗口注意力、路由注意力和注意力机制基础 |
| `frequency-modeling` | Fourier、wavelet、spectral filter 等频域方法 |
| `dense-prediction` | 检测、实例分割、语义分割的结构创新 |
| `lightweight-backbones` | 以移动端、低延迟和低功耗为主要目标 |
| `uncategorized` | 已入库但尚未完成分类判断的论文 |

## 存储协议

```text
一级分类/
└─ 二级主题/
   └─ YYYY-venue-paper-id/
      ├─ README.md
      ├─ paper.pdf
      ├─ assets/
      ├─ supplement/
      └─ reproduce/
```

- 一个目录只放一篇论文。
- `paper.pdf` 是稳定文件名，论文身份由目录 ID 表达。
- 论文卡片固定为 `README.md`。
- `assets/`、`supplement/` 和 `reproduce/` 只在确有内容时创建。
- 两侧题目录都应有 `README.md`，解释收录边界。

新增一级或二级分类时，必须同时更新本文件、分类规范、论文索引和导航链接。

新增论文时，同时更新论文卡片、论文索引和阅读队列。

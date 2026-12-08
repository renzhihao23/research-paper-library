# 分类与命名规则

## 仓库命名

GitHub 没有强制的目录命名标准。本项目采用主流仓库的通用惯例：

- 技术目录使用小写 ASCII 字母。
- 单词之间使用短横线 `-`。
- 集合目录优先使用简短复数，如 `papers`、`notes`、`topics`。
- 不使用 `01_`、`80_`、`90_` 等无实际含义的排序前缀。
- 只有顺序本身属于数据时才使用数字，如日期、版本或论文 ID。
- 不使用空格、下划线、全角标点和大小写混写。
- 标准文件保留大写：`README.md`、`AGENTS.md`、`SKILL.md`。
- 中文用于标题和正文；路径和文件名使用稳定的英文语义名。
- 一个概念只保留一种名称，改名后同步更新链接。

## 分类原则

按论文的**主要技术贡献**分类，不按它偶然使用的数据集分类。每篇论文只有一个主分类，可以有多个标签。

当前默认一级分类：

| 分类 | 判定 |
| --- | --- |
| `models-and-architectures` | ViT、CNN、混合架构、高效主干和频域增强模型 |
| `learning-methods` | 表示学习、正则化、概率预测和不确定性建模 |
| `dense-prediction` | 目标检测、实例分割和语义分割方法 |
| `uncategorized` | 暂时无法可靠判断主分类 |

如果论文同时涉及多个方法方向，只保留一个最接近主要贡献的宽分类，其余全部作为标签。

分类不是封闭枚举。只有出现稳定的新研究方向时才新增宽分类，并同步更新 `papers/README.md`、索引和导航链接。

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

标签词表由 `catalog/tags.md` 统一维护；优先复用已有标签。

## 论文目录

每篇论文使用独立目录，禁止在主题目录中直接平铺 PDF：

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

论文 ID 要求：

- 使用小写 ASCII 字母、数字和连字符。
- 不使用空格、下划线、斜杠、冒号、问号或全角标点。
- `Venue` 使用简短缩写，如 `CVPR`、`ICCV`、`PR`、`arXiv`。
- 优先保留模型名；没有模型名时使用最能区分论文的短主题。
- 示例：`2027-pr-spectvit`。

论文目录内使用稳定文件名：

- `paper.pdf`
- `README.md`
- `assets/`
- `supplement/`
- `reproduce/`

## 非 PDF 文件

- `README.md`：论文元数据与入口。
- `assets/`：从论文导出的关键图或少量自制示意图。
- `supplement/`：补充材料。
- `reproduce/`：只与该论文有关的复现入口。
- 中心精读笔记使用 `YYYY-venue-paper-id-close-reading.md`，不要使用全局流水号。

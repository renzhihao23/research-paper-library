# SpectVit 引用知识地图

目标不是读完全部 52 条引用，而是按“理解本文主线所需”建立最小必要知识。A 级是优先补课内容；B 级用于理解组件和实验；C 级知道用途即可。

## A 级：先掌握这 6 篇

| 优先级 | 引用 | 在 SpectVit 中的角色 | 必须掌握什么 | 阅读状态 |
| --- | --- | --- | --- | --- |
| 1 | [4] Swin Transformer, ICCV 2021 | 窗口注意力的直接技术基线 | W-MSA、shifted window、层级结构、复杂度为何降到线性 | 仅据本文转述 |
| 2 | [1] ViT, ICLR 2021 | 整个视觉 Transformer 的起点 | patch embedding、MHSA、Q/K/V、位置编码、全局注意力的二次复杂度 | 仅据本文转述 |
| 3 | [16] FNet, arXiv 2021 | “用 Fourier 做 token mixing”的基础路线 | 2D FFT 混合 token、`N log N` 复杂度、为什么固定频域变换缺少自适应性 | 仅据本文转述 |
| 4 | [17] GFNet, NeurIPS 2021 | 可学习全局频域滤波的代表 | 全局 spectral filter、频域复数乘法、全局感受野 | 仅据本文转述 |
| 5 | [7] AFNO, ICLR 2022 | 自适应频域 token mixer | AFNO 如何从固定 Fourier 滤波推进到自适应频域算子 | 仅据本文转述 |
| 6 | [8] SpectFormer, WACV 2025 | 最近的 spectral + attention 竞争方案 | 频域模块如何与注意力组合；它与 SpectVit 的“替代/全局增强/窗口补足”差异 | 仅据本文转述 |

### 最关键的对比关系

```text
FNet:      自注意力 -> Fourier token mixing
GFNet:     在频域学习全局滤波器
AFNO:      自适应学习频域 token mixing
SpectFormer: spectral processing + attention
SpectVit:  窗口注意力负责局部 + 全局 spectral gating 负责补足跨窗口结构
```

读到这里应能回答：为什么已有 FNet/GFNet/AFNO 还不够？因为它们主要把频域作为替代或全局 token mixer，没有专门针对窗口注意力“局部有精度、全局交互缺失”的结构缺口。

## B 级：理解结构与训练设置

| 引用 | 为什么重要 | 掌握到什么程度 |
| --- | --- | --- |
| [2] PVT, ICCV 2021 | 层级式 Transformer backbone 与 dense prediction | 四阶段金字塔、空间缩减注意力、为何适合检测/分割 |
| [20] PVTv2, CVM 2022 | 主要下游基线之一 | 与 PVT 的改进差异，以及检测/分割结果如何公平比较 |
| [21] Coordinate Attention, CVPR 2021 | 局部窗口分支增加方向位置信息 | 水平/垂直池化如何编码位置，为什么计算便宜 |
| [10] DeiT, ICML 2021 | ImageNet 训练配方与 data-efficient ViT | 知识蒸馏、增强、优化器和训练轮次；本文为何不使用蒸馏 |
| [33] AdamW | 训练优化器 | 解耦权重衰减，不需要掌握全部推导 |
| [18] SE-Net, CVPR 2018 | 通道重标定的背景来源 | squeeze、excitation 与本文 spectral gating 的相似/不同 |

### 必会公式

| 路线 | 复杂度 | 直觉 |
| --- | --- | --- |
| 全局 MHSA | `O(N^2)`，文中写作 `2C(HW)^2` 项 | 所有 token 两两比较 |
| 窗口 W-MSA | 固定窗口时对 `HW` 线性 | 只在窗口内部比较 |
| FFT | `O(HW log(HW))` 每通道 | 全局变换，但增长慢于二次注意力 |

## C 级：实验与工具背景

| 引用 | 用途 | 只需掌握 |
| --- | --- | --- |
| [9] ImageNet | 分类预训练与评测 | 1000 类、1.28M 训练图、Top-1 |
| [22] COCO | 检测和实例分割 | mAP/AP50/AP75、box AP 与 mask AP |
| [23] ADE20K | 语义分割 | 约 20k 训练图、mIoU |
| [48] MMDetection | 检测实验框架 | RetinaNet 与 Mask R-CNN 协议 |
| [49] RetinaNet | 一阶段检测基线 | dense anchor、focal loss |
| [50] Mask R-CNN | 实例分割基线 | box + mask 双分支 |
| [51] MMSegmentation | 分割实验框架 | Semantic FPN 实验入口 |
| [52] Semantic FPN | 语义分割头 | FPN 特征融合与逐像素分类 |

## 必须形成的 8 个知识块

### 1. 自注意力与 token mixing

自注意力把每个 token 作为 query，与所有 key 比较，再加权聚合 values。它擅长建模 token 间关系，但全局版本对 token 数量平方增长。token mixing 是更抽象的说法：只要一个模块让不同 token 的信息发生交换，都可算 token mixer。

### 2. 窗口注意力

把图像切成互不重叠的小窗口，在每个窗口里分别做注意力。计算便宜，但相邻甚至远处窗口没有直接交互。Swin 通过 shifted window 缓解，SpectVit 通过全图 FFT 分支补足。

### 3. Fourier 频域究竟表示什么

2D FFT 把空间特征分解成不同空间频率的正弦/余弦成分：

- 低频：大尺度形状、平滑布局、慢变化结构。
- 高频：边缘、纹理、突变和局部细节。
- 实部与虚部是复数表示的两个分量；幅值和相角都由二者共同计算。

### 4. 为什么频域能提供全局信息

FFT 在整张特征图上执行，单个频域系数由全图响应共同决定。因此频域门控可以携带跨越空间窗口的统计信息。但这不等于标准自注意力那种逐 token 两两交互。

### 5. 门控机制

本文把 real/imaginary 两部分的全局池化统计压成通道权重，经 sigmoid 映射到 `[0,1]`，再调制频域特征。它类似一种自适应的通道重标定，但作用对象是频域分量。

### 6. 多尺度深度卷积

把通道拆成四组，分别使用 `3x3`、`1x5 + 5x1`、`1x7 + 7x1` 和恒等映射。不同卷积核提供不同感受野，depthwise 设计控制参数和计算量。

### 7. 层级 backbone 与 dense prediction

四阶段逐渐降低空间分辨率并增加通道数，形成多尺度特征。分类只看最终全局表示；检测和分割需要中间多尺度特征，因此要求 backbone 具备层级结构。

### 8. 效率评测

- Params：模型参数规模。
- FLOPs：理论乘加次数近似。
- Latency：真实硬件延迟，受内存访问、并行度和算子支持影响。

三者不能互相替代。低 FLOPs 不保证低延迟。

## 建议阅读顺序

### 两小时版本

1. ViT 摘要 + 架构图。
2. Swin 摘要 + W-MSA 公式。
3. FNet 摘要 + Fourier mixing 图。
4. SpectVit 第 3 节、Table 7、结论。

### 两天版本

1. 第一天：ViT -> Swin -> FNet。
2. 第二天：GFNet -> AFNO -> SpectFormer -> SpectVit。
3. 每个方法只回答三件事：如何混合 token、复杂度是什么、局限是什么。

### 一周版本

在两天版本基础上，补 PVT/PVTv2、Coordinate Attention、DeiT，并用原始代码确认 FFT、门控和残差连接的实际维度。

## 读完后的自测

1. 为什么 SpectVit 不直接把所有窗口拼起来做全局注意力？
2. FFT 分支为什么不用关注局部窗口，仍然有跨窗口统计？
3. `O(N log N)` 为什么仍可能比 `O(N)` 的窗口注意力慢？
4. SpectVit 与 SpectFormer 的核心定位差异是什么？
5. 频域分支的消融增益为什么不能单独证明“全局结构建模”是唯一原因？
6. 在 COCO 和 ADE20K 上，为什么分类精度优势没有同比例复制？

## 来源边界

本表对引用论文的定位来自 SpectVit 正文的相关工作、方法引用和实验引用。除当前论文外，其他文献尚未在本库中完成全文精读；带“仅据本文转述”标签的内容不能当作对原文献的独立审稿结论。


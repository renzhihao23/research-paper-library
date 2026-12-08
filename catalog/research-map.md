# 研究地图

## 模型与架构

研究问题：如何在控制计算量的同时增强局部建模、全局上下文或跨任务泛化？

- [SpectVit](../papers/models-and-architectures/2027-pr-spectvit/README.md)：窗口注意力与频域门控互补。
- [DSViT](../papers/models-and-architectures/2023-jstars-dsvit/README.md)：CNN 与 Transformer 特征融合，并按输入动态调整深度。

阅读顺序：

1. 先读 SpectVit 卡片和精读笔记。
2. 再读 DSViT，重点比较局部窗口、全局频域和动态深度三种效率策略。

## 学习方法

研究问题：少标注、高噪声和分布复杂时，如何学习稳定表示或可靠预测？

- [稀疏自编码器](../papers/learning-methods/2019-ijars-sparsity-autoencoder/README.md)：稀疏表示和集成特征学习。
- [Bootstrap + DBN](../papers/learning-methods/2019-ieee-access-bootstrap-dbn/README.md)：预测区间和不确定性建模。
- [高光谱无监督正则化](../papers/learning-methods/2023-jstars-hsic-regularization/README.md)：利用无标签信息缓解少样本过拟合。

阅读顺序：

1. 从稀疏自编码器理解表示学习。
2. 再读高光谱正则化，理解无监督信息如何约束监督模型。
3. 最后读 Bootstrap + DBN，区分“预测精度”和“预测不确定性”。

## 密集预测

研究问题：如何保留边界信息，并在局部细节与全局语义之间取得平衡？

- [Parallel FCN](../papers/dense-prediction/2021-ieee-access-parallel-fcn/README.md)：并行全卷积结构与边缘信息融合。

## 横向问题

- 局部建模与全局建模如何互补？
- 频域信息、无监督正则化和不确定性估计分别解决什么问题？
- Params、FLOPs 和真实延迟之间为什么不能直接画等号？
- 在分类任务上的提升为什么不一定等比例转移到检测和分割？

## 建议入口

1. 选择一个问题，而不是先打开文件夹。
2. 阅读对应论文卡片，用 1 分钟建立问题、方法和结果。
3. 需要公式、实验与局限时，再进入精读笔记。
4. 当同一问题积累 3 篇以上论文时，建立横向比较笔记。

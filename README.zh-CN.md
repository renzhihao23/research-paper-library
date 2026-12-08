# Research Paper Library

[English](README.md) | 简体中文

一个用 Git 管理的本地论文知识库，用于归档 PDF、阅读论文、整理引用和沉淀笔记。

## 快速入口

- 查找论文：[论文索引](./catalog/paper-index.md)
- 按问题阅读：[研究地图](./catalog/research-map.md)
- 查看进度：[阅读队列](./catalog/reading-queue.md)
- 浏览笔记：[精读笔记](./notes/README.md)
- 添加论文：[入库规范](./rules/paper-intake.md)
- 提交规范：[Git 工作流](./rules/git-workflow.md)
- Zotero 集成：[Zotero 规范](./rules/zotero-integration.md)
- 查看规范：[rules/](./rules/README.md)

## 安装

- 无需安装依赖。
- 克隆仓库后即可使用 Markdown 阅读。

```powershell
git clone https://github.com/renzhihao23/research-paper-library.git
cd research-paper-library
```

## 目录

```text
.
├─ catalog/       # 总索引、阅读队列和标签
├─ papers/        # PDF、论文卡片和附件
├─ notes/         # 精读、引用地图和比较
├─ topics/        # 跨论文方法总结
├─ reproduction/  # 复现记录
├─ attachments/   # 共享附件
├─ rules/         # 项目规范
└─ templates/     # Markdown 模板
```

## 论文目录

```text
papers/
└─ 一级分类/
   └─ 二级主题/
      └─ YYYY-venue-paper-id/
         ├─ README.md
         └─ paper.pdf
```

- 一篇论文一个目录。
- PDF 固定保存为 `paper.pdf`。
- 论文卡片固定保存为 `README.md`。
- 可选目录：`assets/`、`supplement/`、`reproduce/`。

## 添加论文

1. 核验元数据和重复项。
2. 生成论文 ID。
3. 建立论文目录。
4. 保存 `paper.pdf`。
5. 创建论文卡片。
6. 更新论文索引。
7. 按需加入阅读队列。

完整步骤见 [入库规范](./rules/paper-intake.md)。

## 阅读论文

1. 快读结构、图表和贡献。
2. 精读方法、实验和证据。
3. 记录引用关系和局限。
4. 更新论文卡片和索引。

规范见 [阅读规范](./rules/reading-protocol.md) 和 [引用规范](./rules/citation-protocol.md)。

## 命名

- 论文目录：`YYYY-venue-paper-id/`
- 论文原件：`paper.pdf`
- 论文卡片：`README.md`
- 精读笔记：`YYYY-venue-paper-id-close-reading.md`
- 引用地图：`YYYY-venue-paper-id-citation-map.md`
- 横向比较：`topic-comparison.md`

## 状态

- `inbox`：已收到，未核验
- `queued`：等待阅读
- `skimmed`：已快读
- `read`：已精读
- `reviewed`：已复核
- `archived`：已归档

## 维护

- 原始 PDF 只读。
- 关键结论写到页码或图表。
- 未读文献不得写成已读结论。
- 文件移动后检查链接。
- 临时文件不提交 Git。
- README 使用短句和列表。

README 写法见 [README 规范](./rules/readme-style.md)。

## 文档

- 项目技能：[SKILL.md](./SKILL.md)
- 项目约束：[AGENTS.md](./AGENTS.md)
- 全部规则：[rules/README.md](./rules/README.md)
- 索引说明：[catalog/README.md](./catalog/README.md)
- 论文库说明：[papers/README.md](./papers/README.md)

## 许可

- 仓库自身的许可证尚未指定。
- 论文和补充材料遵循原出版方的版权要求。

# Zotero 集成

## 职责边界

- 本仓库保存论文 PDF、分类、精读笔记和 Git 历史。
- Zotero 保存标准文献元数据、Collection、Citation Key 和写作时的引用入口。
- PDF 默认以本仓库为唯一主副本。
- Zotero 使用链接附件指向本仓库的 `paper.pdf`，避免重复存储。

## 稳定标识

- 仓库论文 ID：`YYYY-venue-paper-id`
- Zotero Item Key：Zotero 内部随机键，不能替代论文 ID
- BibTeX Citation Key：建议直接设置为仓库论文 ID

Zotero 的 `Extra` 字段建议写入：

```text
library-id: <repo-paper-id>
library-path: papers/<primary>/<topic>/<repo-paper-id>
```

## Collection 映射

Zotero Collection 使用与仓库一致的层级：

```text
Research Paper Library/
└─ <primary-category>/
   └─ <topic>/
```

不要把同一个条目复制到多个 Collection。跨主题关系使用标签表达。

## 新增论文

1. 按仓库规则完成 PDF 和论文卡片。
2. 启动 Zotero，确认本地 API 可用。
3. 在 Zotero 中通过 DOI 或 arXiv ID 添加条目。
4. 把 BibTeX Citation Key 设置为仓库论文 ID。
5. 在 `Extra` 写入 `library-id` 与 `library-path`。
6. 使用“链接文件”指向仓库中的 `paper.pdf`。
7. 把 Zotero Item Key 和 Citation Key 写回论文卡片。

## 引用文件

- 统一导出到 `catalog/references.bib`。
- 导出前确认没有重复条目。
- 每次新增或更新核心论文后重新导出并检查 diff。
- 不手工修改 Zotero 自动导出的 BibTeX 字段；需要修正时回到 Zotero 元数据。

## 本地 API

- Zotero 本地 API 默认地址：`http://127.0.0.1:23119`
- 使用前先启动 Zotero Desktop。
- 本地 API 已启用但 Zotero 未运行时，Codex 不能直接读取文献库。

## 禁止事项

- 不把 Zotero Item Key 当作仓库论文 ID。
- 不同时维护两份独立 PDF。
- 不让 Zotero 自动重命名仓库中的 `paper.pdf`。
- 不在未确认目标条目的情况下批量导入。

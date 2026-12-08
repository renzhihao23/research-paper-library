# Git 工作流

## 提交标题

使用 Conventional Commits：

```text
type(scope): summary
```

常用类型：

- `docs(paper-id): add metadata card`
- `notes(paper-id): map core references`
- `refactor(library): normalize paper filenames`
- `chore(repo): initialize paper-library guidelines`

要求：

- `type` 使用 `feat`、`docs`、`refactor`、`fix` 或 `chore`。
- `scope` 使用目录、论文 ID 或功能名。
- `summary` 使用短句，说明一个目标。
- 标题不加句号。

## 提交正文

- 标题和正文之间保留一个空行。
- 正文使用 Markdown 无序列表。
- 每一项只描述一个变更。
- 使用与 README 快速入口一致的形式：`- 变更：[文件](路径)：说明`。
- 链接使用仓库根目录相对路径。
- 正文默认使用简体中文；代码、命令、路径和字段名保持原文。
- 不粘贴大段日志、密钥、凭据或无关输出。

推荐格式：

```text
docs(readme): add bilingual navigation

- 快速入口：[README.md](README.md)：加入提交规范入口。
- 中文版本：[README.zh-CN.md](README.zh-CN.md)：同步中文说明。
- 规则文档：[git-workflow.md](rules/git-workflow.md)：定义提交正文格式。
```

## 提交粒度

一次提交只完成一个可说明的目标。提交前按正文格式列出实际变更，不写与 diff 不一致的内容。

## 提交前检查

```powershell
git status --short
git diff --check
git diff --stat
```

确认没有临时渲染、日志、模型权重或无关文件后再提交。

## 二进制文件

- PDF 属于知识资产，可以纳入 Git；不要把它当成可重新生成的小型构建产物。
- 单篇 PDF 较小时普通 Git 即可。当 PDF 数量和总大小显著增长，或需要频繁替换版本时，再启用 Git LFS。
- 不提交 `tmp/`、`*.log`、`checkpoints/`、`runs/` 和本地编辑器缓存。

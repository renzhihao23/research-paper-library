# Git 工作流

## 提交粒度

一次提交只完成一个可说明的目标：

- `docs(index): add SpectVit metadata card`
- `notes(spectvit): map core references`
- `refactor(library): normalize paper filenames`
- `chore(repo): initialize paper-library guidelines`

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


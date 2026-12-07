---
name: research-paper-library
description: Maintain and use this local research-paper library for PDF intake, taxonomy and naming, evidence-based paper reading, citation mapping, literature notes, and quality review. Use when adding, classifying, renaming, summarizing, comparing, or extracting references from papers in this repository.
metadata:
  short-description: Organize and read papers in this library
---

# Research Paper Library

Use this skill to keep the paper library searchable and its notes trustworthy. The repository is a durable knowledge base, not a scratch folder.

## Outcome

Every paper should have one preserved PDF, one metadata card, one canonical location, a reading status, and links to its notes. Important claims in notes should point to a page, section, table, or figure in the source.

## Workflow

1. Inspect the repository before changing structure. Preserve existing user files and avoid duplicate PDFs.
2. Intake the paper with [rules/paper-intake.md](rules/paper-intake.md): verify metadata, hash the PDF, and check for duplicates.
3. Classify and name the paper with [rules/classification-and-naming.md](rules/classification-and-naming.md). Choose one primary category; record cross-cutting topics as tags.
4. Read with [rules/reading-protocol.md](rules/reading-protocol.md). Separate the paper's claims, the evidence it provides, and your own inference.
5. Build a citation map with [rules/citation-protocol.md](rules/citation-protocol.md). Prioritize references that supply the paper's core concepts, baselines, or datasets.
6. Write or update the paper card and notes using [rules/note-standard.md](rules/note-standard.md) and the files in `templates/`.
7. Update `catalog/paper-index.md` and any affected method-topic index.
8. Keep README files short and list-first with [rules/readme-style.md](rules/readme-style.md).
9. Run [rules/quality-gate.md](rules/quality-gate.md) before declaring the task complete.
10. For version control, follow [rules/git-workflow.md](rules/git-workflow.md).

## Non-negotiable rules

- Never rewrite an original PDF or silently replace it with another version.
- Never infer full content of a cited paper from its title alone.
- Label content as `原文结论`, `证据`, `审稿判断`, or `待验证` when the distinction affects trust.
- Keep source files under `papers/`; keep interpretation under `notes/` or method topics under `topics/`.
- Use relative Markdown links inside the repository.
- Treat README as an entry page; put detailed procedures in `rules/`.
- Do not claim an experiment was reproduced unless code, data, configuration, and observed outputs were actually available.

## Entry points

- [README.md](README.md)
- [Paper index](catalog/paper-index.md)
- [Reading queue](catalog/reading-queue.md)
- [Paper library](papers/README.md)
- [Reading notes](notes/README.md)
- [Templates](templates/)

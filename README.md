# Research Paper Library

English | [简体中文](README.zh-CN.md)

A Git-managed local knowledge base for archiving papers, reading literature, organizing citations, and recording notes.

## Quick Links

- Find papers: [Paper index](./catalog/paper-index.md)
- Browse by question: [Research map](./catalog/research-map.md)
- Track reading: [Reading queue](./catalog/reading-queue.md)
- Browse notes: [Reading notes](./notes/README.md)
- Add a paper: [Paper intake](./rules/paper-intake.md)
- Commit format: [Git workflow](./rules/git-workflow.md)
- Zotero workflow: [Zotero integration](./rules/zotero-integration.md)
- Read the rules: [rules/](./rules/README.md)

## Installation

- No dependencies are required.
- Clone the repository and browse the Markdown files.

```powershell
git clone https://github.com/renzhihao23/research-paper-library.git
cd research-paper-library
```

## Repository Layout

```text
.
├─ catalog/       # Indexes, reading queue, and tags
├─ papers/        # PDFs, paper cards, and attachments
├─ notes/         # Close reading and citation maps
├─ topics/        # Cross-paper method summaries
├─ reproduction/  # Reproduction records
├─ attachments/   # Shared attachments
├─ rules/         # Project rules
└─ templates/     # Markdown templates
```

## Paper Layout

```text
papers/
└─ primary-category/
   └─ topic/
      └─ YYYY-venue-paper-id/
         ├─ README.md
         └─ paper.pdf
```

- One directory contains one paper.
- The source PDF is always `paper.pdf`.
- The paper card is always `README.md`.
- Optional directories: `assets/`, `supplement/`, and `reproduce/`.

## Add a Paper

1. Verify metadata and check for duplicates.
2. Create a stable paper ID.
3. Create the paper directory.
4. Save the source as `paper.pdf`.
5. Create the paper card.
6. Update the paper index.
7. Add the paper to the reading queue when needed.

See [Paper intake](./rules/paper-intake.md) for the full workflow.

## Read a Paper

1. Skim the structure, figures, and claimed contributions.
2. Read the method, experiments, and evidence carefully.
3. Record citation relationships and limitations.
4. Update the paper card and index.

See [Reading protocol](./rules/reading-protocol.md) and [Citation protocol](./rules/citation-protocol.md).

## Naming

- Paper directory: `YYYY-venue-paper-id/`
- Source PDF: `paper.pdf`
- Paper card: `README.md`
- Close reading: `YYYY-venue-paper-id-close-reading.md`
- Citation map: `YYYY-venue-paper-id-citation-map.md`
- Comparison: `topic-comparison.md`

## Status

- `inbox`: received but not verified
- `queued`: verified and waiting to be read
- `skimmed`: structure has been reviewed
- `read`: paper has been read closely
- `reviewed`: notes and links have been checked
- `archived`: conclusions are complete and frozen

## Maintenance

- Treat source PDFs as read-only.
- Anchor important conclusions to pages or figures.
- Never present an unread reference as a verified conclusion.
- Check links after moving or renaming files.
- Do not commit temporary files.
- Keep README files short and list-first.

See [README style](./rules/readme-style.md) for details.

## Documentation

- Project skill: [SKILL.md](./SKILL.md)
- Project instructions: [AGENTS.md](./AGENTS.md)
- Complete rules: [rules/README.md](./rules/README.md)
- Catalog guide: [catalog/README.md](./catalog/README.md)
- Paper library guide: [papers/README.md](./papers/README.md)

## License

- No repository license has been specified.
- Papers and supplementary materials remain subject to publisher copyright.

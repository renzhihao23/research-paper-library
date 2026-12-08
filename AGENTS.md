# Project Instructions

These instructions apply to the entire repository.

## Scope

- This repository organizes research papers. Its current collection focuses on vision transformers, efficient visual backbones, attention, frequency-domain modeling, dense prediction, and related evaluation methods.
- Use Chinese for explanations and notes by default. Keep important technical terms in English in parentheses when that improves precision.

## Source discipline

- Treat PDFs and supplementary files as read-only sources.
- Do not rename or move user files outside the requested change without checking dependencies and updating links.
- Do not fabricate bibliographic metadata. If a field cannot be verified, mark it `unknown`.
- Do not state what a cited paper says unless the cited paper was read or the claim is explicitly attributed to the current paper.

## Library discipline

- Follow `SKILL.md` and the rules in `rules/`.
- One PDF has one canonical location. Use tags for secondary topics.
- Every paper folder contains a `README.md` metadata card.
- Update `catalog/paper-index.md` whenever a paper is added, renamed, reclassified, or changes reading status.

## Writing discipline

- Separate `原文结论`, `证据`, `审稿判断`, and `待验证`.
- Include page, section, table, or figure locators for material claims.
- Prefer concise tables and explicit trade-offs over generic praise or criticism.
- Use relative Markdown links so the repository remains portable.
- Keep README files list-first, short, and focused on navigation or quick start.
- Put detailed explanations in `rules/`, notes, or topic documents, not in the root README.
- Keep the root English and Simplified Chinese README versions synchronized.
- Keep the repository PDF as the canonical copy and use Zotero linked attachments.

## Version control

- Keep commits atomic.
- Do not commit generated PDFs, logs, checkpoints, or temporary renders unless they are intentional deliverables.
- Use commit messages in the form `type(scope): summary`.

---
name: paper-project-organizer
description: Build a reusable academic paper project workspace with English-named folders, intake questions, material triage, manuscript/version organization, and optional multi-thread coordination. Use when a user wants to organize messy paper materials, create a general paper workflow, split a complex manuscript project into specialized Codex threads, prepare a GitHub-shareable research workspace, or standardize folders for outlines, data, code, drafts, references, reviews, and handoff notes.
---

# Paper Project Organizer

## Overview

Use this skill to turn a paper idea, draft folder, or scattered project materials into a clean research workspace. The skill creates an English-named folder framework, sorts existing materials, writes a project index, and optionally creates or plans specialized Codex threads that stay connected through handoff files.

## First Response: Intake

Before creating files or threads, ask the user for the missing essentials. Keep the question set short; use defaults when the user prefers speed.

Ask for:

1. **Project name**: English slug for the workspace, e.g. `urban-carbon-lock-in`.
2. **Paper stage**: idea, outline, draft, revision, data analysis, or submission.
3. **Available materials**: folders/files containing outlines, drafts, PDFs, data, code, figures, notes, grants, or project reports.
4. **Desired operations**: organize files only, create folders, classify materials, create thread plan, create actual threads, or all.
5. **Thread strategy**: single thread, controller plus specialist threads, or folder-only.
6. **Manuscript priority**: which file is the current main draft, if known.
7. **Move vs copy**: move generated paper materials, copy external/source materials, or copy everything.

If the user already gives enough information, proceed without asking. For destructive or ambiguous moves, prefer copy or ask once.

## Default Folder Framework

Create this under the chosen project root, using English names only:

```text
paper-research/
|- README.md
|- 00-project-source/
|- 01-literature-theory/
|- 02-framework-outline/
|- 03-manuscript/
|- 04-data/
|- 05-code/
|- 06-figures-tables/
|- 07-review-handoff/
`- 08-submission/
```

Use `paper-research` unless the user requests a project-specific name. Keep user-facing titles inside files; keep directory and file names English.

### Folder meanings

- `00-project-source`: official project materials, policies, proposals, proof materials, grants, reports, and source documents.
- `01-literature-theory`: literature notes, reference banks, theory memos, citation support, reading plans.
- `02-framework-outline`: research questions, paper outline, argument map, technical route, project plan.
- `03-manuscript`: Word, Markdown, LaTeX, and manuscript versions.
- `04-data`: raw data, processed data, spatial boundaries, variable dictionaries, data provenance notes.
- `05-code`: scripts, notebooks, model code, document generation code.
- `06-figures-tables`: figures, tables, charts, maps, figure captions.
- `07-review-handoff`: audits, handoff notes, claim registers, review responses, cross-thread summaries.
- `08-submission`: target journal notes, cover letters, supplementary files, final submission packages.

## Material Triage Rules

Classify files by meaning, not only extension. Use these defaults:

- Drafts: names containing `draft`, `manuscript`, `paper`, `initial draft`, `manuscript`, `paper` -> `03-manuscript`.
- Outlines/frameworks: names containing `outline`, `framework`, `outline`, `framework`, `idea`, `research plan` -> `02-framework-outline`.
- Literature/theory: names containing `literature`, `reference`, `citation`, `theory`, `literature`, `reference`, `theory` -> `01-literature-theory`.
- Data: `.csv`, `.xlsx`, `.xls`, `.tsv`, `.geojson`, `.shp`, `.gpkg`, `.gdb`, `.tif`, `.tiff`, `.nc`, variable dictionaries -> `04-data`.
- Code: `.py`, `.r`, `.R`, `.ipynb`, `.do`, `.jl`, `.m`, scripts -> `05-code`.
- Figures/tables: `.png`, `.jpg`, `.jpeg`, `.svg`, `.pdf` figures, map exports, tables -> `06-figures-tables`, unless clearly source/project material.
- Project source: proposals, proof PDFs, policy documents, award/grant/report materials -> `00-project-source`.
- Process outputs: audits, evidence banks, claim registers, section blueprints, handoff notes -> `07-review-handoff`.
- Submission: cover letters, response letters, journal checklists, final PDFs, supplementary files -> `08-submission`.

When moving files:

- Keep unrelated user files in place.
- Preserve original source materials by copying unless the user explicitly asks to move them.
- If a file is locked, copy it to the destination and report that the original remains.
- Avoid overwriting; append a timestamp or version suffix when needed.

## README Requirements

Generate `paper-research/README.md` with:

- project title or slug;
- folder map;
- current main draft path;
- current stage;
- thread strategy;
- handoff file convention;
- next recommended action.

Keep it short enough to be useful as context for future threads.

## Thread Strategy

For complex paper projects, recommend:

```text
paper-controller_{project-slug}
theory-literature_{project-slug}
data-indicators_{project-slug}
methods-code_{project-slug}
manuscript-writing_{project-slug}
```

Use the current thread as controller when appropriate. Create new threads only when the user asks or clearly approves. If thread tools are available, create project threads in the same workspace/project as the current thread; verify that `cwd` matches.

### Thread responsibilities

- `paper-controller`: argument, research question, scope, version decisions, integration.
- `theory-literature`: concepts, theory, literature review, citation support, contribution.
- `data-indicators`: study area, datasets, variables, indicators, data dictionary.
- `methods-code`: data processing, models, reproducible code, robustness checks.
- `manuscript-writing`: prose, section drafting, Word/LaTeX/Markdown version integration.

Each specialist thread must write a handoff file in `07-review-handoff`.

## Specialist Thread Prompt Template

When creating a specialist thread, use this pattern:

```text
You are "{thread-name}" for the paper project "{project-title}".
Workspace root: {workspace-root}
Paper project root: {paper-project-root}

Your responsibilities:
- ...

You do not own:
- ...

Read first:
1. {paper-project-root}/README.md
2. {relevant folders/files}

First task:
1. ...
2. ...

Write important conclusions to:
{paper-project-root}/07-review-handoff/handoff_{topic}.md
```

For full handoff templates, read `references/handoff-template.md` only when creating or updating handoff files.

## Workflow

1. **Intake**: collect project slug, stage, materials, operations, and thread strategy.
2. **Survey**: list candidate files and detect current main draft. Use fast search/listing tools first.
3. **Plan**: show proposed folder framework, file moves/copies, and thread structure if substantial.
4. **Create folders**: build the English-named framework.
5. **Triage materials**: move or copy files according to user preference and safety rules.
6. **Write README**: summarize structure and current state.
7. **Create or plan threads**: create only if requested/approved and tools are available.
8. **Verify**: list resulting tree, report locked files and unresolved classification choices.

## Output Contract

Finish with:

- path to the project root;
- current main draft path, if identified;
- created folders;
- created thread names/IDs, if any;
- files that could not be moved;
- next recommended action.

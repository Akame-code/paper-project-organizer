# Paper Project Organizer

`paper-project-organizer` is a reusable Codex Skill for setting up structured academic paper workspaces. It helps organize scattered paper materials, create a clean folder framework, plan specialist AI threads, and maintain cross-thread handoff notes.

The skill is designed for complex paper projects where one long chat becomes too crowded, but many disconnected chats would lose the research storyline.

## What It Does

- Creates an English-named paper workspace.
- Sorts drafts, outlines, literature notes, data, code, figures, project materials, and review outputs.
- Generates a short project `README.md`.
- Recommends or creates a controller-plus-specialists thread structure.
- Uses handoff files to keep multiple AI threads synchronized.

Default workspace structure:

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

## Repository Structure

```text
paper-project-organizer/
|- README.md
`- paper-project-organizer/
   |- SKILL.md
   |- agents/
   |  `- openai.yaml
   `- references/
      |- handoff-template.md
      `- thread-prompts.md
```

The inner `paper-project-organizer/` folder is the actual Codex Skill.

## Use With Codex

Install or copy the inner skill folder to your Codex skills directory:

```text
~/.codex/skills/paper-project-organizer
```

On Windows, this is usually:

```text
C:\Users\<YourName>\.codex\skills\paper-project-organizer
```

Then ask Codex:

```text
Use $paper-project-organizer to organize my paper project folder, create a standard paper workspace, and suggest specialist threads.
```

## Use With Other AI Agents

This repository is written in Codex Skill format, so Codex can trigger it natively. Other AI agents can still use it as a plain Markdown workflow.

For Claude Code, Cursor, Cline, Roo Code, or similar tools, use:

```text
Please read paper-project-organizer/SKILL.md and follow its workflow to organize my academic paper project.
```

For general chat models, copy the contents of `paper-project-organizer/SKILL.md` into the conversation and ask the model to follow it.

## Recommended Thread Model

For large paper projects, the skill recommends:

```text
paper-controller_{project-slug}
theory-literature_{project-slug}
data-indicators_{project-slug}
methods-code_{project-slug}
manuscript-writing_{project-slug}
```

Each specialist writes a handoff note to:

```text
paper-research/07-review-handoff/
```

This keeps the main paper story coherent while letting each thread stay focused.

## License

Add your preferred license before publishing publicly.


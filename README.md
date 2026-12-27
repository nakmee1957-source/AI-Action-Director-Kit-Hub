# AI ACTION DIRECTOR KIT HUB

**Version:** 1.0.0 — Foundation build  
**Target workflow:** Seedance 2.0 Fast  
**Purpose:** A modular knowledge hub and browser-based prompt-planning interface for cinematic AI video creation.

> Important: this is a structured foundation built from the requirements and skill details currently available in the project context. It is not a reconstruction of the full historical 159-page and 171-page manuals. Those source manuals must be imported before their full contents can be represented as authoritative documentation.

## What is included

- `docs/` — operating principles, director engine, prompt assembly workflow, quality gates and recovery notes.
- `skills/` — individual skill dossiers with known rules, boundaries and explicitly marked gaps.
- `app/index.html` — a standalone browser prototype for selecting skills and assembling a detailed prompt brief.
- `schemas/` — machine-readable skill registry and prompt brief schema.
- `CHANGELOG.md` — version history.

## Core architecture

1. **Skill Library** stores modular skill knowledge and separates confirmed rules from incomplete notes.
2. **Master Director Engine** interprets the user's request, selects compatible skills, resolves conflicts and preserves ownership of abilities.
3. **Prompt Generator** turns the approved creative plan into a complete English, copy-ready Seedance 2.0 Fast prompt.
4. **Quality Gate** checks continuity, timing, camera logic, reference locks, physics and negative constraints.

## Important operating rules

- Never claim an incomplete skill dossier is a full manual.
- Do not invent missing rules to make a document appear complete.
- When source manuals become available, import and reconcile their actual contents; preserve provenance.
- Skill modules are composable, but their responsibilities must remain distinct.
- A short user command may trigger a full detailed prompt. Short command does not mean short output.
- Do not mention Seedance 2.5 in generated final prompts.
- Use original descriptive wording instead of copyrighted franchise names in final prompts.

## Quick start

Open `app/index.html` in a browser. Choose a duration, aspect ratio, scene premise and relevant skills. The prototype builds a structured production brief; it does not call Seedance or an external AI service.

## Current knowledge status

The registry distinguishes:
- `documented_from_context`: multiple concrete rules are available.
- `partial`: some rules or concepts are available, but a full manual is not.
- `name_only`: the skill name is known but its detailed mechanics are not recovered.

The previously created Beautiful Visual and Continuous Chained Combat Combo manuals are recorded in project history as 171-page and 159-page PDFs respectively. Their complete source text is not present in this package. Import the original PDFs to complete those modules accurately.

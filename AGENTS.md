# Guide for agents

This file explains how to change Humanizer without breaking its package or prompt.

## What this repo contains

Humanizer is an agent skill written in Markdown. This fork edits prose in Spanish from Spain. `SKILL.md` is the prompt that agents read. The repo has no build step.

Keep the skill portable. Do not write instructions that limit it to one or two agent tools.

## Key files

- `SKILL.md` at the repo root is the source of truth. It contains portable YAML metadata, editing instructions and 26 patterns grouped in six sections.
- GitHub CLI reads a copy at `skills/humanizer/SKILL.md`. After editing the root prompt, run `cp SKILL.md skills/humanizer/SKILL.md`. Keep the copy out of ZIP downloads via `.gitattributes`.
- `README.md` explains installation, use, and patterns.
- `CHANGELOG.md` holds the release notes, newest first. Old notes keep the pattern numbers their release used.
- `.claude-plugin/plugin.json` describes the Claude plugin and points its skill loader at the root `SKILL.md`.
- `.claude-plugin/marketplace.json` lets users add this repo as a Claude marketplace.
- `.cursor-plugin/plugin.json` describes the Cursor plugin. Omit a `skills` path so Cursor loads the root `SKILL.md`.
- `package.json` makes the repo a pi package. Its `pi.skills` entry points at the repo root so pi loads the root `SKILL.md`. Do not add a `version` field; pi installs from git.
- `agents/openai.yaml` holds the display name, short description, and default prompt for OpenAI-compatible agents.
- `scripts/validate-package.py` checks package files and shared values. [Editing checks](tests/edits.md) cover behavior.

## Language

- Write `SKILL.md`, `README.md`, `tests/edits.md`, new `CHANGELOG.md` notes, and plugin descriptions in Spanish from Spain.
- Use watched phrases that appear in real Spanish drafts. Do not translate English ones word for word.
- When you bring in changes from `blader/humanizer`, adapt the rule and write a new Spanish example. Pattern 10 differs: here it covers calques from English.

## Bringing in upstream changes

`main` mirrors the last `blader/humanizer` commit reviewed. The Spanish version lives in `espanol-de-espana`. Never merge one into the other.

When the user asks to check or adapt upstream changes:

1. If the `upstream` remote is missing, add `https://github.com/blader/humanizer.git`. Run `git fetch upstream` and `git log --oneline main..upstream/main`. If there are no commits, say so and stop.
2. Read `git diff main upstream/main`. Sort each change: adapt, not applicable to Spanish, or already covered. Show the list and wait for approval.
3. Apply the approved changes on `espanol-de-espana`. Keep this fork's language, links, and pattern 10.
4. Set the version to the new upstream version plus `-es`, add a `CHANGELOG.md` note, refresh the CLI copy, and run the validator.
5. Try the changed patterns on Spanish drafts. Include one draft that must stay unchanged.
6. Ask before committing. Then fast-forward `main` to the upstream commit you reviewed, even if nothing needed adapting.
7. Build the ZIP from the repo root: `git archive --format=zip --prefix=humanizer/ -o ../humanizer-es.zip espanol-de-espana`. The user uploads it to claude.ai.

## Rules for changes

Keep `SKILL.md` and `README.md` in sync.

- **Patterns:** Patterns are numbered from 1 without gaps, strongest and most frequent first. A new tell earns a pattern only when no existing pattern already implies it; prefer folding it into an existing pattern. If you add, remove, or renumber a pattern, update the README tables, the README section title, and every §reference. The validator derives the count from the headings and checks that README pattern names match them.
- **Version:** Use the upstream version this fork is based on plus `-es`, such as `5.0.2-es`. For later changes on the same base, use `5.0.2-es.2`, then `5.0.2-es.3`. Keep the same version in `SKILL.md` under `metadata.version`, the first `CHANGELOG.md` heading, `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json`, and `.codex-plugin/plugin.json`. Do not add a top-level `version` field to the skill.
- **Compatibility:** Keep install and use instructions neutral across agents. Names such as Claude Code, Cursor, OpenCode, and Codex are examples, not limits.
- **Description:** The plugin manifests use the first sentence of the `SKILL.md` description.
- **Length:** Every word of `SKILL.md` is read on each use. The validator caps it at 5,500 words; a change that adds words should earn them.
- **History:** Add a short `CHANGELOG.md` note for any behavior change or non-obvious fix.
- **Checks:** Before publishing, run `python3 scripts/validate-package.py`, `npx skills add . --list`, `claude plugin validate .`, and `gh skill publish ./skills --dry-run`.

## Writing style

Use Plain Language in code comments, prompts, documentation, descriptions, validation messages, and progress reports.

- Lead with the main point.
- Use common words and active voice.
- Keep sentences and paragraphs short.
- Use one term for the same item.
- Use `must` for requirements.
- Use headings, lists, and tables when they help the reader.
- Remove repeated or unnecessary words.
- Limit acronyms and explain technical terms.
- Avoid double negatives.
- Keep exact identifiers, commands, paths, schema fields, quotations, watched phrases, and behavior-bearing examples.
- Keep the full technical meaning.

## Editing the skill

- Keep the YAML metadata valid.
- Treat the prompt below the metadata as the product.
- Prefer a short, clear instruction over another exception or repeated explanation.

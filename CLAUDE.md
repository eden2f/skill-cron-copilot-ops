# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Nature

This repo is **not a code project** — it is a documentation-only [Agent Skills](https://agentskills.io)
package. It packages natural-language operating instructions for an external tool ([CronCopilot](https://github.com/eden2f/cron-copilot),
a separate Python project not present in this tree). There is no build system, no tests, no lint,
and no runtime. Edits are made directly to Markdown files.

## Architecture

The skill consists of exactly two files inside `cron-copilot-ops/`, and they have a deliberate
two-tier relationship:

- `cron-copilot-ops/SKILL.md` — **always loaded** by host AI assistants. Must stay concise. Its
  YAML frontmatter (`name`, `description`, `license`, `metadata.author`, `metadata.version`) is
  required by the Agent Skills spec — do not remove or rename those fields.
- `cron-copilot-ops/REFERENCE.md` — **loaded on demand** when SKILL.md links to it. Holds exhaustive
  CLI options, config schemas, troubleshooting, and examples that would bloat the skill if inlined.

When adding new content, decide tier first: short operational guidance that every invocation needs
goes in SKILL.md; full option tables and edge cases go in REFERENCE.md, with SKILL.md linking to the
relevant anchor (e.g. `[REFERENCE.md](REFERENCE.md#croncopilot-task-add-options)`). Keep cross-links
in sync when renaming headings — REFERENCE.md anchors are the contract SKILL.md depends on.

The skill describes CronCopilot v0.1.0 (see the compatibility note at the top of REFERENCE.md). When
documenting features added in newer versions, mark them with version notes rather than silently
assuming availability — `service` subcommand is the existing precedent.

## Distribution

Users install by copying the `cron-copilot-ops/` directory into a host-specific skills folder
(`~/.claude/skills/`, `~/.qoder/skills/`, etc. — full list in README.md). The repo's `cron-copilot-ops.zip`
is a packaged release of that same directory. After editing `SKILL.md` or `REFERENCE.md`, regenerate
the zip if you intend to publish a release:

```bash
cd /Users/eden/codes/eden2f/skill-cron-copilot-ops
rm -f cron-copilot-ops.zip
zip -r cron-copilot-ops.zip cron-copilot-ops -x '*.DS_Store'
```

## Language & Audience Conventions

- README.md is written in **Chinese** for end users choosing/installing the skill.
- SKILL.md and REFERENCE.md are written in **English** because they are consumed by AI assistants;
  the auto-activation hint in SKILL.md explicitly lists Chinese trigger keywords so Chinese-speaking
  users still activate it. Preserve both languages in their respective files.

# claude-diary-skill

A Claude Code skill that logs sessions as structured, reflective diary entries in an [Obsidian](https://obsidian.md) vault.

---

## What It Does

When invoked, the skill:
1. Summarizes the current session using a Sonnet subagent (what was done, decisions made, open questions, artifacts)
2. Infers tone and reflection (what felt hard, what went well)
3. Renders a structured Obsidian-compatible markdown entry with YAML frontmatter
4. Previews the entry and asks for confirmation before writing
5. Writes to the correct folder in your vault (auto-detects project from `cwd`)

---

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | Claude Code skill — invoke with `/diary` |
| `diary.cowork-skill` | Cowork variant for use in Cowork sessions |
| `template.md` | Obsidian entry template (reference) |

---

## Installation

Copy the skill files to your user-level Claude skills directory:

```bash
# Windows
xcopy /E /I <this-repo> "%USERPROFILE%\.claude\skills\diary"

# macOS / Linux
cp -r <this-repo> ~/.claude/skills/diary
```

The skill will be available as `/diary` in any Claude Code session.

---

## Usage

```
/diary          → checkpoint (session stays open)
/diary close    → mark session as complete
```

- **Checkpoint:** saves the entry with `session: open` — can be re-invoked later to update
- **Close:** appends a `## Session Closed` section and sets `session: closed`

---

## Configuration

Edit the comment block at the top of `SKILL.md`:

```markdown
<!-- DIARY_VAULT: F:\thoughts -->
<!-- DIARY_FALLBACK_FOLDER: diary -->
```

| Setting | Default | Description |
|---|---|---|
| `DIARY_VAULT` | `F:\thoughts` | Root path of your Obsidian vault |
| `DIARY_FALLBACK_FOLDER` | `diary` | Subfolder used when no project is detected |

---

## Entry Format

Each entry is written as Obsidian-compatible markdown with Dataview-friendly YAML frontmatter:

```markdown
---
date: 2026-05-02
time: 14:30
project: my-project
session: open
tone: productive
auto: false
tags: [diary, claude-session]
---

## Summary
...

## What Was Done
- ...

## Key Decisions
- ...

## Open Questions
- ...

## Artifacts
- ...

## Reflection
**Tone:** productive
**What felt hard:** ...
**What went well:** ...
```

---

## Requirements

- [Claude Code](https://claude.ai/code)
- An Obsidian vault (or any folder you write markdown to)
- Optional: [Desktop Commander MCP](https://github.com/wonderwhy-er/DesktopCommanderMCP) for append-mode checkpoints (falls back to full rewrite without it)

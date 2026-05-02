---
name: diary
description: Log current Claude session as a structured, reflective diary entry in an Obsidian vault. Use `/diary` for a checkpoint, `/diary close` to mark session complete.
---

<!-- CONFIGURATION — edit values below to customize -->
<!-- DIARY_VAULT: F:\thoughts -->
<!-- DIARY_FALLBACK_FOLDER: diary -->
<!-- END CONFIGURATION -->

When invoked, follow every step in order. Do not skip steps. Do not ask clarifying questions — use defaults.

## Step 1: Read Configuration
- DIARY_VAULT = `F:\thoughts`
- DIARY_FALLBACK_FOLDER = `diary`

To change defaults, edit the comment block above and update the values in this step.

## Step 2: Determine Mode
- If invocation arguments contain "close" → MODE = close
- If conversation context contains the text `DIARY_TRIGGER:` → MODE = auto
- Otherwise → MODE = checkpoint

## Step 3: Detect Desktop Commander
Attempt `mcp__Desktop_Commander__list_directory` with path = DIARY_VAULT.
- Success → FILE_OP = desktop_commander
- Any error or tool unavailable → FILE_OP = write_tool

## Step 4: Detect Project
Read `cwd` (current working directory).

- If cwd starts with DIARY_VAULT: PROJECT = first path segment after the vault root
  - Example: `F:\thoughts\DeepC\Technical` → PROJECT = `DeepC`
- If cwd is outside DIARY_VAULT: scan the last 10 conversation messages for explicit project names, repo names, or file paths. Use the most prominent match as PROJECT.
- If nothing matches → PROJECT = null

Set DIARY_FOLDER:
- PROJECT is set: `{DIARY_VAULT}\{PROJECT}\diary`
- PROJECT is null: `{DIARY_VAULT}\{DIARY_FALLBACK_FOLDER}`

## Step 5: Discover or Name Session File
List files in DIARY_FOLDER matching `{TODAY}-*.md` where TODAY = current date as `YYYY-MM-DD`.

- Matches found → SESSION_FILE = the alphabetically last match (most recent by name)
- No matches → SESSION_FILE = `{DIARY_FOLDER}\{TODAY}-{HHMM}{if PROJECT: "-" + lowercase(PROJECT)}.md`

If DIARY_FOLDER does not exist, create it before continuing.

## Step 6: Dispatch Summarization Subagent
Dispatch a subagent with model `claude-sonnet-4-6`. Send this prompt verbatim, with the full current session transcript appended at the end:

---
You are summarizing a Claude Code session for a personal diary.
Output ONLY a single valid JSON object. No markdown fences, no explanation, no text outside the JSON.

{
  "project": "<project name if detectable from transcript, else null>",
  "summary": "<2–3 sentences: what was this session about and what was accomplished>",
  "done": ["<completed task or shipped feature>"],
  "decisions": ["<key decision made + one-line reason>"],
  "open_questions": ["<unresolved question or deferred item>"],
  "artifacts": ["<file path, PR URL, doc name, or other concrete output>"],
  "tone": "<exactly one of: productive | exploratory | frustrating | blocked | mixed>",
  "felt_hard": "<one sentence inferred from repeated errors, rework, or stuck moments — or null if not evident>",
  "went_well": "<one sentence inferred from clean completions or quick wins — or null if not evident>"
}

Rules:
- felt_hard and went_well: infer from evidence only; never fabricate; null if not inferrable
- Keep list items to one line each
- Emit nothing outside the JSON object

Session transcript:
[FULL SESSION TRANSCRIPT]
---

Receive the JSON response. Parse it into variables. Do not show it to the user.

## Step 7: Render Entry
Construct the following markdown, substituting every placeholder:

```
---
date: {YYYY-MM-DD}
time: {HH:MM}
project: {json.project if not null, else "general"}
session: {if MODE=close → "closed", else "open"}
tone: {json.tone}
auto: {if MODE=auto → true, else false}
tags: [diary, claude-session]
---

## Summary
{json.summary}

## What Was Done
{json.done rendered as "- item" bullets; if empty → "- Nothing completed this session."}

## Key Decisions
{json.decisions rendered as "- item" bullets; if empty → "- None."}

## Open Questions
{json.open_questions rendered as "- item" bullets; if empty → "- None."}

## Artifacts
{json.artifacts rendered as "- item" bullets; if empty → "- None."}

## Reflection
**Tone:** {json.tone}
**What felt hard:** {json.felt_hard if not null, else "<!-- fill in -->"}
**What went well:** {json.went_well if not null, else "<!-- fill in -->"}

---
*Logged by Claude · {YYYY-MM-DD HH:MM}*
```

If MODE = close, append after the last line:
```
## Session Closed · {HH:MM}
*This session is complete.*
```

If MODE = auto, append after the last line:
```
*Auto-saved at context threshold.*
```

## Step 8: Preview (Manual Modes Only)
If MODE = checkpoint or MODE = close:
- Display the full rendered entry to the user
- Print: "Write this to `{SESSION_FILE}`? (y/n)"
- If user responds with anything other than "y" or "yes" → stop. Do not write.

If MODE = auto: skip this step entirely.

## Step 9: Write to Vault

**If FILE_OP = desktop_commander:**
- SESSION_FILE exists:
  1. Read existing content: `mcp__Desktop_Commander__read_file` path=SESSION_FILE
  2. Concatenate: existing_content + `\n\n---\n\n` + rendered_entry
  3. Write combined: `mcp__Desktop_Commander__write_file` path=SESSION_FILE content=combined
- SESSION_FILE does not exist:
  1. Write full entry: `mcp__Desktop_Commander__write_file` path=SESSION_FILE content=rendered_entry

**If FILE_OP = write_tool:**
- Always write the full rendered entry using the Write tool (overwrites if exists)
- Note: each re-invoke regenerates from full transcript — earlier checkpoints are not preserved in this mode

Confirm: `Diary entry saved → {SESSION_FILE}`

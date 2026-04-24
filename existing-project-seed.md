# Existing Project Seed (v2)

> **Instructions for Claude:** This document upgrades an EXISTING, in-progress project with standardized documentation, development rituals, and tooling. It is **non-destructive** — explore first, detect what exists, present a gap analysis, and only modify what the user approves.
>
> **Never overwrite existing files.** Merge, append, propose diffs — but never silently rewrite.

---

## Step 1: Discover the Project

Auto-detect as much as possible. Do NOT ask the user questions that can be answered by reading files.

### 1a. Git State

```bash
git status
git remote -v
git branch
git log -5 --oneline
```

Record: Is it a git repo? What's the remote? What branch is active? What's the default branch (look for `origin/HEAD` or fall back to `main`)?

### 1b. Tech Stack and Commands

Check these files in order — stop at the first match per category:

| File | What it tells you |
|------|-------------------|
| `package.json` | Node/JS/TS — `scripts` section has build/dev/test |
| `pyproject.toml` | Python — check `[tool.poetry.scripts]` or `[project.scripts]` |
| `requirements.txt` / `setup.py` | Python — look for Flask/Django/FastAPI/etc. |
| `Cargo.toml` | Rust — `cargo build`, `cargo run`, `cargo test` |
| `go.mod` | Go — `go build`, `go run .`, `go test ./...` |
| `*.csproj` / `*.sln` / `*.slnx` | .NET — `dotnet build`, `dotnet run`, `dotnet test` |
| `Makefile` | Check targets for build/run/test |
| `Gemfile` | Ruby |
| `docker-compose.yml` | Docker-based |

Source directories — check which exist:
```bash
ls -d src/ lib/ app/ server/ cmd/ pkg/ internal/ components/ pages/ 2>/dev/null
```

### 1c. Inventory Existing Documentation

```bash
ls CLAUDE.md SESSION_HISTORY.md SESSION_PROGRESS.md ARCHITECTURE.md DEVELOPMENT_PLAN.md README.md .mcp.json 2>/dev/null
ls .claude/skills/docupdate/SKILL.md 2>/dev/null
ls ~/.claude/CLAUDE.md 2>/dev/null    # Windows: dir %USERPROFILE%\.claude\CLAUDE.md
```

Note that some projects use `SESSION_PROGRESS.md` instead of `SESSION_HISTORY.md` — both are valid; respect the existing name.

### 1d. UI vs Backend Detection (gates Playwright proposal)

Check for UI / scraping signals:
- `package.json` dependencies including `react`, `vue`, `svelte`, `next`, `vite`, `@playwright/*`, `puppeteer`, `cheerio`, `playwright`
- Files matching `*.tsx`, `*.jsx`, `*.vue`, `*.svelte`, `*.html` (other than `index.html` placeholders)
- Express/Flask/FastAPI routes serving HTML
- Static-site config files (`_config.yml`, `astro.config.mjs`, `next.config.js`, etc.)

If any signal is present → `UI = Yes`. Otherwise → `UI = No`. The user will confirm in Step 2.

### 1e. Folder vs Project Name Comparison

Compare the folder basename (e.g., `Crazy_Pete`) to the detected project name (from `package.json` `name`, `Cargo.toml` `name`, `*.csproj` `<AssemblyName>`, README's first H1, or the `CLAUDE.md` H1 if present).

Normalize both: lowercase, strip spaces and underscores. If they differ, flag mismatch and propose adding a folder note in Step 3.

### 1f. Detect Leftover Template Directives

If `CLAUDE.md` exists, read its first ~20 lines and look for these patterns:

- `> **Usage**: Copy this file to your project root and rename`
- `> **Usage**: Copy this file to your project root, then customize`
- Any `*Adapted from CLAUDE_STANDARDS_TEMPLATE.md*` footer
- `[To be filled after exploring the codebase]` placeholder text in production sections
- `[Feature 1]` / `[Status]` / `[Notes]` placeholder rows in the Current Development Priority table

Count and record. The user will approve stripping these in Step 3.

### 1g. Summarize Findings

You should now know:
- Project name (with source) and folder name
- Tech stack and build/dev/test commands
- Base branch
- Source directories
- Which docs exist
- UI/scraping presence
- Folder/project name match status
- Leftover template directives count
- Whether `~/.claude/CLAUDE.md` is present

---

## Step 2: Gap Analysis — Present to User

Show the user a structured report. Format:

```
## Project Profile (Auto-Detected)

| Field | Value |
|-------|-------|
| Project name | [name] (detected from [source]) |
| Folder name | [folder] |
| Folder/project match | Yes / No → [proposed folder note] |
| Tech stack | [language / framework] |
| Build | `[command]` |
| Dev | `[command]` |
| Test | `[command]` |
| Base branch | `[branch]` |
| Source dirs | `[dirs]` |
| Remote | `[url]` |
| UI / scraping | Yes / No → [Playwright proposed / skipped] |
| Leftover template directives | [count] detected → [propose strip] |

## User-Level CLAUDE.md Status

| File | Status | Action |
|------|--------|--------|
| `~/.claude/CLAUDE.md` | PRESENT / MISSING | [Skip / Offer to install from `user-claude-seed.md`] |

If MISSING and user approves install, this project's CLAUDE.md will be SHORTER — cross-project content (rituals, plan mode, commit conventions, response style) won't need to be duplicated here.

## Per-Project Documentation Status

| Document | Status | Action |
|----------|--------|--------|
| CLAUDE.md | PRESENT / MISSING | [Skip / Add missing sections / Create from template] |
| SESSION_HISTORY.md | PRESENT / MISSING | [Skip / Create] |
| ARCHITECTURE.md | PRESENT / MISSING | [Skip / Create with auto-filled content] |
| DEVELOPMENT_PLAN.md | PRESENT / MISSING | [Skip / Create] |
| README.md | PRESENT / MISSING | [No action — user-owned] |
| `/docupdate` skill | PRESENT / MISSING | [Skip / Create canonical version] |
| Playwright MCP | PRESENT / MISSING | [Skip / Install (only if UI=Yes)] |

## Proposed Section Additions to CLAUDE.md (if it exists)

| Section | Status | Action |
|---------|--------|--------|
| Folder note (top of file) | [if mismatch] | Propose prepending |
| Response Style (Read First) | [only if user-level CLAUDE.md is MISSING] | Propose adding |
| What This Is / What This Is NOT | PRESENT / MISSING | Propose adding empty pair if missing |
| Critical Warnings (Read First) | PRESENT / MISSING | Propose adding empty template if missing |
| Quick Start for Returning Sessions | PRESENT / MISSING | Propose adding |
| Troubleshooting | PRESENT / MISSING | Propose adding empty template if missing |
| Project-Specific Conventions | PRESENT / MISSING | Propose adding empty section if missing |

## Proposed Cleanups (if CLAUDE.md exists)

| Issue | Detection | Action |
|-------|-----------|--------|
| Leftover template directives | [count] | Propose strip with diff preview |
| Inline Session Rituals | [present + user-level CLAUDE.md present] | Propose remove (point to ~/.claude/CLAUDE.md) |
| Inline Plan Mode Guidelines | [same] | Propose remove |
| Inline Testing Requirements | [same] | Propose remove |
| Inline Commit Convention | [same] | Propose remove |
| Architecture section >30 lines | [check] | Propose extracting overflow to ARCHITECTURE.md |
| Current Priority table >10 rows | [check] | Propose moving COMPLETE rows to SESSION_HISTORY.md |
| Test counts in Current Priority | [grep "+\d+ tests" or "\d+ tests passing"] | Propose removing exact counts |

**Confirm this is correct, and approve which actions to take.**
```

Wait for user approval. If anything was detected wrong, let them correct it.

---

## Step 3: Apply Approved Changes (Non-Destructive)

Execute only what the user approved in Step 2. For every modification:
1. Show the diff (additions/removals).
2. Get confirmation if the change is non-trivial (more than ~10 lines).
3. Apply.

### 3a. Install User-Level CLAUDE.md (if approved)

Read `user-claude-seed.md` (sibling to this file in the same folder). Extract content between `---BEGIN USER CLAUDE.md---` and `---END USER CLAUDE.md---`. Write to `~/.claude/CLAUDE.md` (Windows: `C:\Users\<username>\.claude\CLAUDE.md`).

### 3b. Strip Leftover Template Directives (if approved)

Show the diff (lines to remove) and ask for confirmation. Strip:
- Lines matching `> **Usage**: Copy this file to your project root`
- Footer lines matching `*Adapted from CLAUDE_STANDARDS_TEMPLATE.md*`
- Other detected template detritus from Step 1f

### 3c. Add Folder Note (if approved)

Prepend to the top of CLAUDE.md (before any `#` heading):

```markdown
> **Folder note:** This is the **{{PROJECT_NAME}}** project. The folder is named `{{FOLDER_NAME}}` for historical reasons.
```

### 3d. Add Missing Sections to CLAUDE.md

For each section the user approved adding, insert in the position implied by the new ordering (project-specific at top, ritual at bottom):

**Section ordering (top → bottom) for the v2 layout:**
1. Folder note (if any)
2. Response Style (Read First) [only if user-level CLAUDE.md is missing]
3. What This Is
4. What This Is NOT
5. Critical Warnings (Read First)
6. Quick Start for Returning Sessions
7. Current Development Priority
8. Project Overview
9. Build and Run Commands
10. Architecture (≤30 lines, pointer to ARCHITECTURE.md)
11. Project-Specific Conventions
12. Troubleshooting
13. Testing
14. Supporting Files
15. *(divider)*
16. Cross-project content reference (or inlined Session Rituals + Plan Mode + Commit Conventions if user-level CLAUDE.md is absent)
17. Playwright MCP section (only if UI=Yes and user approved Playwright install)

When inserting a new section into an existing CLAUDE.md, do NOT reorder the existing sections unless the user explicitly approved a full reorder. Insert each new section in the most appropriate adjacent position.

#### Section templates to insert

**Response Style (Read First):**
```markdown
## Response Style (Read First)

Answer like Claude Opus 4.6, not 4.7. The problem with 4.7 isn't filler — it's that you volunteer too much. You anticipate follow-ups, explain adjacent concepts I didn't ask about, cover edge cases I didn't raise, and give background I already have. Stop. Answer only what I asked. If I ask what a flag does, tell me what that flag does — not what related flags do, not when I'd want to use it, not what the alternatives are. If I ask why something broke, tell me why it broke — not how to prevent it next time, not what else could go wrong, not a tour of the subsystem. Trust that I'll ask a follow-up if I want more. Unsolicited completeness is the failure mode, not unhelpfulness.

*Applies to conversational replies and analysis, not to deliberate documents (CLAUDE.md, audits, plans).*
```

**What This Is / What This Is NOT** — ask the user for the project description and anti-goals if not derivable from existing CLAUDE.md content. Never invent anti-goals.

**Critical Warnings (Read First):**
```markdown
## Critical Warnings (Read First)

> **When to add entries here:** Every time you hit a real failure mode that a rule would have prevented. Format each warning as:
>
> **Rule.** One-line imperative.
> **Why.** What went wrong — cite the incident + date.
> **What to do instead.** The safe path.
>
> Do not invent warnings. This section is better empty than full of guesses.

*(No warnings yet — add the first one when something breaks.)*
```

**Quick Start for Returning Sessions:**
```markdown
## Quick Start for Returning Sessions

1. Read `SESSION_HISTORY.md` — jump to the last entry (newest is at the bottom).
2. Run `{{BUILD_CMD}}` — verify the project still builds.
3. Run `{{DEV_CMD}}` — start the dev server.
4. **Continue:** [Update this line every `/docupdate`. Initial value derived from current branch / latest commit message: "[best guess from `git log -1`]".]
```

**Troubleshooting:**
```markdown
## Troubleshooting

> **When to add entries here:** Real failure modes you've hit and how you fixed them. Format: **Symptom** → **Cause** → **Fix**. Don't invent failure modes.

*(none yet — add entries as issues recur)*
```

**Project-Specific Conventions** (empty section):
```markdown
## Project-Specific Conventions

> Conventions, naming rules, gotchas, or contracts that aren't obvious from reading the code.

*(none yet)*
```

### 3e. Remove Inline Cross-Project Sections (if approved)

If user-level `~/.claude/CLAUDE.md` is present (or was just installed in 3a) AND the existing per-project CLAUDE.md inlines Session Rituals / Plan Mode Guidelines / Testing Requirements / Commit Convention / Playwright MCP sections, propose removing them.

Show the user the lines to remove and the replacement reference text:

```markdown
> **Cross-project conventions** (Session Rituals, Plan Mode Guidelines, Commit Conventions, Testing Principles, Playwright MCP usage, Response Style) live in `~/.claude/CLAUDE.md`. This file only contains `{{PROJECT_NAME}}`-specific guidance.
```

Confirm before removing each block. The user may want to keep some inlined for project-specific deviations (e.g., a different commit format).

### 3f. Length Pruning (if approved)

**Current Development Priority table:**
- Move every row marked `COMPLETE` to a `### Recent Completions` block in `SESSION_HISTORY.md`'s most recent session entry (or to a new entry dated today if there's no current session).
- If table still has >10 rows, ask the user which `IN PROGRESS` items can be downgraded to `BLOCKED` or merged.
- Strip exact test counts from any remaining rows ("+51 tests" → "(test suite passing)").

**Architecture section:**
- If the inline Architecture section is >30 lines, extract the overflow to `ARCHITECTURE.md` (creating it if absent).
- Leave a 1-paragraph summary + 1 ASCII diagram + pointer in CLAUDE.md.

### 3g. Create Missing Documents

For any doc the user approved creating (SESSION_HISTORY, ARCHITECTURE, DEVELOPMENT_PLAN), use the templates from `new-project-seed.md` Steps 3-5. Auto-fill ARCHITECTURE.md by exploring the codebase — do NOT leave placeholder text in the directory tree or key files table.

---

## Step 4: Set Up Tooling

### 4a. `/docupdate` Skill (if missing)

Create `.claude/skills/docupdate/SKILL.md` with the canonical content. **This must be byte-for-byte identical to what `new-project-seed.md` Step 6 creates.** If the project already has a `/docupdate` skill, do NOT overwrite — show the user a diff and let them decide.

The canonical content:

```markdown
---
name: docupdate
description: Update all project documentation after a feature is written. Syncs SESSION_HISTORY.md, CLAUDE.md, ARCHITECTURE.md, and DEVELOPMENT_PLAN.md with the current codebase state.
---

# Update Project Documentation

You just finished writing code. Now update all project docs to reflect the current state.

## Step 1: Assess What Changed

```bash
git log {{BASE_BRANCH}}..HEAD --oneline        # commits on current branch
git diff {{BASE_BRANCH}} --stat                # files changed vs {{BASE_BRANCH}}
```

Read the commit messages to understand what was built.

## Step 2: Update Each Document

### SESSION_HISTORY.md
- **Append** a new session entry at the BOTTOM (newest last).
- Format:
```markdown
## Session: [DATE] — [Brief Title]

**Focus:** [What was the goal]

**Accomplished:**
- [Item 1]
- [Item 2]

**Key files:**
- `path/to/file` — [What changed]

**Commits:**
- `hash` — [commit message]   ← real hashes from `git log`, never invented

**Deferred:** [What was postponed, or "None"]

**Next:** [What should the next session tackle]
```

### CLAUDE.md
- Update the "Current Development Priority" table — mark completed items as done, set next priority. If any row is COMPLETE, move it out of this table to SESSION_HISTORY.md under this session's "Accomplished" bullets. Table must stay ≤10 rows; if pruning is needed, prune COMPLETE rows first.
- Update "Quick Start for Returning Sessions" step 4 ("Continue:") with a one-liner describing what the next session should tackle.
- Update build/test/dev commands if they changed.
- Update the Architecture section ONLY if the high-level architecture summary changed (≤30 lines). If the change is detail-level, update ARCHITECTURE.md instead.
- **Do NOT** update test counts. If a count appears, replace it with "test suite passing" or similar.
- **Do NOT** rewrite the whole file — only update sections that changed.

### ARCHITECTURE.md
- Add any NEW files, classes, methods, or components.
- Update the directory tree if new directories were added.
- Update Data Flow diagrams if the flow changed.
- Update the Implementation Status table.

### DEVELOPMENT_PLAN.md
- Check off completed items in the roadmap checklists.
- If a phase completed, move it to the "Completed Phases" section with today's date.

## Step 3: Verify

Show the user a summary of what changed in each doc. Don't commit — that's the user's call.

## Rules

- Today's date on session entries (use the actual date, not a placeholder).
- Commit hashes come from `git log`, never invented.
- Only update sections that actually changed — don't rewrite entire files.
- Keep the same formatting style as existing entries.
- Be concise. Developers read these, not PMs.
- Never update exact test counts.
```

### 4b. Playwright MCP (only if UI=Yes AND user approved)

Refer to `Playwright MCP Setup.md` in this same folder. Do not duplicate its content here. Run its install steps, create `.mcp.json`, remind the user to restart Claude Code.

If user-level CLAUDE.md is present, do NOT add a Playwright section to the per-project CLAUDE.md — the user-level rules already cover it. If user-level CLAUDE.md is absent, add the standard Playwright MCP usage section to the per-project CLAUDE.md.

---

## Step 5: Verify and Summarize

Confirm all changes:

```bash
ls CLAUDE.md SESSION_HISTORY.md ARCHITECTURE.md .mcp.json 2>/dev/null
ls .claude/skills/docupdate/SKILL.md 2>/dev/null
git status
```

Show the user a final summary:

```
## Optimization Complete

### Created:
- [list files created]

### Modified (with diffs shown earlier):
- [list files that had sections added or content removed]

### Skipped (user opted out OR already correct):
- [list]

### Reminders:
- Run `/docupdate` after each coding session to keep docs in sync
- [IF Playwright was just installed] Restart Claude Code for the MCP tools to activate
- [IF user-level CLAUDE.md was just installed] Restart Claude Code so it picks up the new user-level rules
- The new CLAUDE.md is shorter than before — that's intentional. Cross-project content lives in `~/.claude/CLAUDE.md`.
```

---

## Rules for This Document

1. **Never overwrite existing files.** Merge, append, or skip.
2. **Auto-detect before asking.** Only ask the user what can't be derived from the code.
3. **Show the gap analysis and get approval** before creating or modifying anything.
4. **Use real content, not placeholders.** ARCHITECTURE.md should have the actual directory tree, not `[fill this in]`.
5. **Respect existing conventions.** If the project already uses `SESSION_PROGRESS.md` instead of `SESSION_HISTORY.md`, or has a custom commit format, follow it rather than imposing the template style.
6. **Reference, don't duplicate.** Point to `Playwright MCP Setup.md` and `user-claude-seed.md` rather than repeating their contents.
7. **Confirm before removing.** Section removal (3e) and length pruning (3f) need explicit per-action confirmation, not just blanket Step 2 approval.
8. **Never fabricate Critical Warnings or Troubleshooting entries.** Empty + explanatory comment is correct.
9. **Don't invent commit hashes.** Read them from `git log`.
10. **Folder note only if names differ** (case-insensitive, spaces-stripped).

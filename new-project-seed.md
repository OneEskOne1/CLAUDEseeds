# New Project Seed (v2)

> **Instructions for Claude:** Read this entire document first, then execute each step in order. This document bootstraps a NEW (or near-empty) project with standardized documentation, development rituals, and tooling.
>
> **Non-destructive clause:** If the project already has a `CLAUDE.md`, stop immediately and tell the user to use `existing-project-seed.md` instead. This seed creates files from scratch.

---

## Step 0: Verify User-Level CLAUDE.md

Check whether `~/.claude/CLAUDE.md` exists (Windows: `C:\Users\<username>\.claude\CLAUDE.md`).

```bash
ls ~/.claude/CLAUDE.md 2>/dev/null    # or on Windows: dir %USERPROFILE%\.claude\CLAUDE.md
```

**If present:** Record this fact. The per-project `CLAUDE.md` will be *short* because cross-project conventions already live at the user level. Skip to Step 1.

**If missing:** Tell the user:

> "You don't have `~/.claude/CLAUDE.md` yet. I strongly recommend installing one — it contains cross-project conventions (session rituals, plan mode guidelines, commit conventions, response style) that otherwise get duplicated in every project's CLAUDE.md, bloating each one by ~150 lines.
>
> The content lives in `user-claude-seed.md` (sibling to this file). Want me to install it at `~/.claude/CLAUDE.md` now? (Yes/No)"

- If **Yes:** Read `user-claude-seed.md`, extract the content between `---BEGIN USER CLAUDE.md---` and `---END USER CLAUDE.md---`, write it to `~/.claude/CLAUDE.md`. Confirm install, then proceed.
- If **No:** Proceed, but note that this project's `CLAUDE.md` will inline the cross-project content and end up longer than necessary.

---

## Step 1: Ask About the Project

Ask the user these questions. Do **not** guess answers from context — the user's explicit answers are authoritative.

1. **Project name** — What is this project called? (Used in all doc headers.)
2. **Tech stack** — What language/framework/runtime? (e.g., React/TypeScript/Node, Python/FastAPI, C#/.NET, Rust.)
3. **Build command** — How do you build? (e.g., `npm run build`, `dotnet build`, `cargo build`.)
4. **Test command** — How do you run tests? (e.g., `npm run test:run`, `dotnet test`, `pytest`. If there's no test suite yet, say "none".)
5. **Run/dev command** — How do you start the dev server? (e.g., `npm run dev`, `dotnet run`, `cargo run`.)
6. **Base branch** — What's the default branch? (`main`, `master`, `develop`.)
7. **Source directories** — Where does source code live? (`src/`, `server/`, `lib/`, `app/`.)
8. **Brief description** — One sentence about what the project does.
9. **Anti-goals** (recommended) — What does this project deliberately NOT do? Examples: "the LLM never executes trades", "mobile is read-only — creation happens on web", "this is sales prep, not financial advice". One line is fine. If there are no explicit anti-goals, the user can say "none".
10. **UI or web scraping?** (Yes/No) — Does this project have a UI you'd visually verify, or scrape web pages? This gates whether Playwright MCP gets installed. If No, skip Playwright entirely.
11. **Folder name** — What folder will this `CLAUDE.md` live in? Auto-detect from the current working directory and confirm. If the folder name does NOT match the project name (case-insensitive, spaces-ignored), a "folder note" will be prepended to the CLAUDE.md explaining the mismatch.

Use the answers to fill in placeholders (`{{PROJECT_NAME}}`, `{{BUILD_CMD}}`, etc.) throughout the files below.

---

## Step 2: Create CLAUDE.md

Create `CLAUDE.md` in the project root with the content below. Fill in placeholders from Step 1. Pay attention to the conditional blocks marked `[ONLY IF ...]`.

```markdown
# {{PROJECT_NAME}}

[ONLY IF Q11 folder name ≠ Q1 project name (fuzzy match):]
> **Folder note:** This is the **{{PROJECT_NAME}}** project. The folder is named `{{FOLDER_NAME}}` for historical reasons.

[ONLY IF Step 0 resulted in NO user-level CLAUDE.md:]
## Response Style (Read First)

Answer like Claude Opus 4.6, not 4.7. The problem with 4.7 isn't filler — it's that you volunteer too much. You anticipate follow-ups, explain adjacent concepts I didn't ask about, cover edge cases I didn't raise, and give background I already have. Stop. Answer only what I asked. If I ask what a flag does, tell me what that flag does — not what related flags do, not when I'd want to use it, not what the alternatives are. If I ask why something broke, tell me why it broke — not how to prevent it next time, not what else could go wrong, not a tour of the subsystem. Trust that I'll ask a follow-up if I want more. Unsolicited completeness is the failure mode, not unhelpfulness.

*Applies to conversational replies and analysis, not to deliberate documents (CLAUDE.md, audits, plans).*

## What This Is

{{BRIEF_DESCRIPTION}}

## What This Is NOT

[IF Q9 = "none" or empty:]
> *(No explicit anti-goals declared yet. When a misunderstanding happens that this section would have prevented, add it here as a one-liner.)*

[OTHERWISE:]
{{ANTI_GOALS}}

## Critical Warnings (Read First)

> **When to add entries here:** Every time you hit a real failure mode that a rule would have prevented. Format each warning as:
>
> **Rule.** One-line imperative.
> **Why.** What went wrong — cite the incident + date.
> **What to do instead.** The safe path.
>
> Do not invent warnings. This section is better empty than full of guesses.

*(No warnings yet — add the first one when something breaks.)*

## Quick Start for Returning Sessions

1. Read `SESSION_HISTORY.md` — jump to the last entry (newest is at the bottom).
2. Run `{{BUILD_CMD}}` — verify the project still builds.
3. Run `{{DEV_CMD}}` — start the dev server.
4. **Continue:** [Claude: update this line every `/docupdate` with a one-liner of what the next session should tackle. Initial value: "initial setup complete — pick a first feature".]

## Current Development Priority

> **Rules:** ≤10 rows. Only `IN PROGRESS`, `NEXT`, or `BLOCKED`. Move `COMPLETE` rows to `SESSION_HISTORY.md` next session. Do NOT let this table become a changelog.

| Priority | Status | Notes |
|----------|--------|-------|
| [first feature] | NEXT | [notes] |

## Project Overview

{{BRIEF_DESCRIPTION}}

**Tech stack:**

| Layer | Technology |
|-------|------------|
| [e.g., Language] | {{TECH_STACK}} |
| [e.g., Framework] | ... |
| [e.g., Runtime] | ... |

## Build and Run Commands

```bash
# Build
{{BUILD_CMD}}

# Run / Dev
{{DEV_CMD}}

# Test
{{TEST_CMD}}
```

## Architecture

> **Rule:** Keep this section ≤30 lines (prose + 1 ASCII diagram). If it grows past 30 lines, move the detail to `ARCHITECTURE.md` and leave only a summary + pointer here.

[One paragraph summary — to be filled in after exploring the codebase.]

```
[ASCII diagram — mandatory if the project has multiple processes, languages, or services. Optional for single-process projects.]
```

**For full detail, see `ARCHITECTURE.md`.**

## Project-Specific Conventions

> **When to add entries here:** Conventions, naming rules, gotchas, or contracts that aren't obvious from reading the code.

*(none yet)*

## Troubleshooting

> **When to add entries here:** Real failure modes you've hit and how you fixed them. Format: **Symptom** → **Cause** → **Fix**. Don't invent failure modes.

*(none yet — add entries as issues recur)*

## Testing

**Top line:** Run `{{TEST_CMD}}` to run the suite.

> **Rule:** Don't track exact test counts in this file — they go stale instantly. If you need a live count, add a CI badge to `README.md` or run the test command.

[IF Q4 = "none":]
No test suite configured yet. When one is added, update this section with the command.

## Supporting Files

- `SESSION_HISTORY.md` — session-by-session development log (append-only, newest at bottom)
- `ARCHITECTURE.md` — full system architecture reference
- `DEVELOPMENT_PLAN.md` — roadmap with phases and checklists
- `.claude/skills/docupdate/SKILL.md` — documentation update skill (run `/docupdate` after a feature)

[ONLY IF Step 0 resulted in user-level CLAUDE.md being PRESENT:]
---

> **Cross-project conventions** (Session Rituals, Plan Mode Guidelines, Commit Conventions, Testing Principles, Playwright MCP usage, Response Style) live in `~/.claude/CLAUDE.md`. This file only contains `{{PROJECT_NAME}}`-specific guidance.

[ONLY IF Step 0 resulted in NO user-level CLAUDE.md — inline the cross-project content here:]
---

## Session Rituals

[Inline the Session Start Ritual + Session End Ritual from user-claude-seed.md, adapted with this project's {{BUILD_CMD}}, {{DEV_CMD}}, {{BASE_BRANCH}}.]

## Commit Message Convention

[Inline the 7-prefix table from user-claude-seed.md.]

## Plan Mode Guidelines

[Inline the Required Plan Sections, Plan Quality Checklist, Plan Anti-Patterns from user-claude-seed.md.]

## Testing Principles

[Inline the DO/DON'T lists, naming convention, pre-merge checklist from user-claude-seed.md.]

[ONLY IF Q10 = Yes:]
## Playwright MCP (Visual Verification)

- Playwright MCP is installed and configured in `.mcp.json`.
- When building or debugging any scraping tool, navigate to the target site and screenshot BEFORE writing selectors.
- When building or modifying UI components, screenshot after every visual change.
- When scraping tools return unexpected data, screenshot the source page to inspect the actual DOM.

---

*Seeded with CLAUDE Project Seed v2*
```

---

## Step 3: Create SESSION_HISTORY.md

Create `SESSION_HISTORY.md` in the project root:

```markdown
# {{PROJECT_NAME}} — Session History

> **Convention:** Append-only. Newest entries at the **bottom**. Read with `tail` or `Read` + `offset` to see recent work without loading the whole file.
>
> When this file exceeds ~2000 lines, archive the oldest 50% to `docs/archive/SESSION_HISTORY_ARCHIVE.md` and leave a one-line marker at the top here noting where older sessions moved.

---

## Session: [TODAY'S DATE] — Project Setup

**Focus:** Initialize project documentation and Claude Code standards.

**Accomplished:**
- Created `CLAUDE.md` with project standards
- Created `SESSION_HISTORY.md`, `ARCHITECTURE.md`, `DEVELOPMENT_PLAN.md`
- Set up `/docupdate` skill
- [IF Playwright installed] Configured Playwright MCP in `.mcp.json`

**Key files:**
- `CLAUDE.md` — initial version
- `ARCHITECTURE.md` — initial version

**Commits:**
- *(no commits yet — user should commit the setup)*

**Deferred:** None.

**Next:** [First development task.]
```

---

## Step 4: Create ARCHITECTURE.md

Create `ARCHITECTURE.md` in the project root. This file carries the FULL architecture detail; `CLAUDE.md` only carries a 30-line summary.

```markdown
# {{PROJECT_NAME}} — Architecture

## Overview

{{BRIEF_DESCRIPTION}}

## Tech Stack

{{TECH_STACK}} — expand as needed (layer / technology table).

## Directory Structure

```
[Claude: after initial setup, explore the project and fill in the actual directory tree here.]
```

## Data Flow

```
[Claude: describe the primary data flow after exploring the codebase. ASCII diagram preferred. If the project is single-process and simple, write "N/A — single-process CLI" or similar.]
```

## Key Files

| File | Purpose |
|------|---------|
| [path] | [description] |

## Implementation Status

| Component | Status | Notes |
|-----------|--------|-------|
| [Component] | [Status] | [Notes] |
```

---

## Step 5: Create DEVELOPMENT_PLAN.md

Create `DEVELOPMENT_PLAN.md` in the project root:

```markdown
# {{PROJECT_NAME}} — Development Plan

## Roadmap

### Phase 1: [Name]
- [ ] Task 1
- [ ] Task 2

### Phase 2: [Name]
- [ ] Task 1
- [ ] Task 2

---

## Completed Phases

*(move completed phases here with dates)*
```

---

## Step 6: Create `/docupdate` Skill

Create `.claude/skills/docupdate/SKILL.md` (create directories as needed). This content must match byte-for-byte what the `existing-project-seed.md` creates — there is ONE canonical `/docupdate` skill.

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

---

## Step 7: Set Up Playwright MCP (only if Q10 = Yes)

**If the user answered No to Q10, skip this step entirely.** Do not install Chromium, do not create `.mcp.json`, do not add a Playwright section to `CLAUDE.md`.

**If Q10 = Yes:**

Refer to the sibling document `Playwright MCP Setup.md` in this same folder. Its instructions are authoritative. Do not duplicate them here.

Summary of what that doc does:
1. Runs `npx playwright install chromium`
2. Creates `.mcp.json` in the project root with the `playwright` MCP server entry
3. Tells the user to restart Claude Code to activate the MCP tools

On Windows: `.mcp.json` must use `npx.cmd`, not `npx`.

---

## Step 8: Verify Setup

Confirm all files were created:

```bash
ls CLAUDE.md SESSION_HISTORY.md ARCHITECTURE.md DEVELOPMENT_PLAN.md 2>/dev/null
ls .claude/skills/docupdate/SKILL.md 2>/dev/null
[IF Q10=Yes] ls .mcp.json 2>/dev/null
```

Show the user a summary:
- Files created (with paths)
- Whether user-level `~/.claude/CLAUDE.md` was installed (from Step 0)
- Command to run after every feature: `/docupdate`
- [IF Q10=Yes] Reminder to restart Claude Code for Playwright MCP tools

---

## Post-Setup: Explore the Codebase

If the project already has existing code (near-empty but not truly blank):

1. Explore the directory structure with `Glob` / `ls`.
2. Fill in `ARCHITECTURE.md`'s Directory Structure tree with the actual layout.
3. Fill in the Key Files table by reading the main source files.
4. Update `CLAUDE.md`'s Architecture section with a 1-paragraph summary + ASCII diagram (stay under 30 lines).
5. Note any existing tests, CI/CD, or deployment patterns under Project-Specific Conventions.

If this is a truly brand-new project with no code, skip this step. The Architecture section stays as a placeholder until the first feature lands.

---

## Rules for This Document

1. **Respect user answers.** If the user says `{{BUILD_CMD}}` is `make build`, use `make build` — don't second-guess to `npm run build` because package.json exists.
2. **Respect Q10.** If Q10 = No, skip Playwright end-to-end. No `.mcp.json`, no CLAUDE.md section.
3. **Respect Step 0.** If user-level CLAUDE.md was installed or already present, the per-project CLAUDE.md does NOT inline Session Rituals, Plan Mode Guidelines, Commit Conventions, Testing Principles, Response Style, or Playwright rules. Only the delta.
4. **Never fabricate content for Critical Warnings or Troubleshooting.** Empty + explanatory comment is correct at creation time.
5. **Folder note only if names differ.** Don't add a folder note if `{{PROJECT_NAME}}` and `{{FOLDER_NAME}}` match (ignore case and spaces).

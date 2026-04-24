# Claude Code Seed Docs (v2)

A self-contained set of documents for bootstrapping and maintaining Claude Code documentation across all your projects. Designed from real-world findings audited across 7 working projects.

---

## What's In This Folder

| File | Purpose | When to use |
|------|---------|-------------|
| **`user-claude-seed.md`** | The canonical content for `~/.claude/CLAUDE.md`. Install once per machine. | First-time setup on a new machine, OR when you want to refresh your user-level rules. |
| **`new-project-seed.md`** | Bootstraps a brand-new project with CLAUDE.md, SESSION_HISTORY.md, ARCHITECTURE.md, DEVELOPMENT_PLAN.md, the `/docupdate` skill, and (optionally) Playwright MCP. | Starting a project from scratch, or one with no existing Claude Code docs. |
| **`existing-project-seed.md`** | Non-destructive upgrade for projects that already have CLAUDE.md (or partial docs). Detects what's missing, presents a gap analysis, applies only what you approve. | Adding standard tooling to an existing project, or refreshing an old project to v2 conventions. |
| **`Playwright MCP Setup.md`** | Standalone install guide for Playwright MCP (browser automation tools — navigate, screenshot, click, evaluate). Referenced — not duplicated — by the project seeds. | When a project answers "Yes" to the UI/scraping question during seeding. |

---

## Why These Docs Exist (the short version)

A previous version of these seed docs produced 7 working CLAUDE.md files across a real working set of repos. Auditing those outputs surfaced consistent issues:

- ~150 lines of identical boilerplate (Session Rituals, Plan Mode, Commit Conventions, Playwright rules) duplicated in every project's CLAUDE.md
- Project-specific content (Current Priority, Architecture) buried at the bottom of every file
- Two real-world patterns ("Critical Warnings — Read First" from Lee_CRM and "What This Is NOT" from Black_Box) proven valuable but absent from the seeds
- Playwright MCP installed unconditionally even on backend-only projects
- Test counts tracked everywhere, always stale
- Current Development Priority tables that became unbounded changelogs

The v2 seeds fix these by:

1. **Pushing cross-project content to user-level** (`~/.claude/CLAUDE.md`) so each project's CLAUDE.md only carries the project-specific delta.
2. **Reordering the template** so project-specific content is at the top.
3. **Adding the proven real-world patterns** (Critical Warnings, What This Is NOT, Quick Start, Troubleshooting) as first-class sections.
4. **Gating Playwright** on a yes/no question.
5. **Adding length discipline rules** (≤30 line architecture, ≤10 priority rows, no exact test counts).
6. **Standardizing what previously diverged** (SESSION_HISTORY ordering = newest at bottom; one canonical `/docupdate` skill).

---

## Installation Order

**Always install the user-level seed first.** The two project seeds will check for it and behave differently depending on whether it's present. If you skip the user-level install, every per-project CLAUDE.md will end up ~150 lines longer because it has to inline the cross-project content.

### Step 1: Install the User-Level CLAUDE.md (one time, per machine)

You have two ways to do this.

**Option A — Tell Claude to do it.** From any project, say:

> "Read `C:\Users\JDick\Documents\AI\Claude seed docs\Claude suggested seeds\user-claude-seed.md` and install it at `~/.claude/CLAUDE.md`."

Claude will extract the content between `---BEGIN USER CLAUDE.md---` and `---END USER CLAUDE.md---` and write it to the right path. If a file already exists there, Claude will show you a diff and merge instead of overwriting.

**Option B — Copy it manually.**
1. Open `user-claude-seed.md` in any text editor.
2. Copy everything between the `---BEGIN USER CLAUDE.md---` and `---END USER CLAUDE.md---` markers.
3. Paste it into `~/.claude/CLAUDE.md` (Windows: `C:\Users\<username>\.claude\CLAUDE.md`). Create the `.claude` directory if it doesn't exist.
4. Restart Claude Code so it picks up the new user-level rules.

**Verify:** Open Claude Code and ask "what's in my user CLAUDE.md?" — it should be able to summarize the response style, session rituals, etc.

### Step 2: Use One of the Project Seeds (per project)

Decide which seed to use:

- **New or near-empty project** (no `CLAUDE.md` yet, no docs to preserve) → `new-project-seed.md`
- **Existing project with some docs** (any of: existing `CLAUDE.md`, `SESSION_HISTORY.md`, `.mcp.json`) → `existing-project-seed.md`

In a Claude Code session inside the project directory, say:

> "Read `C:\Users\JDick\Documents\AI\Claude seed docs\Claude suggested seeds\new-project-seed.md` and follow the instructions."

(or `existing-project-seed.md` for the existing-project case).

Claude will work through the steps with you, asking questions where needed.

---

## How Each Seed Works

### `user-claude-seed.md`

- Self-contained. Install once and forget.
- The "actual content" to install is fenced between `---BEGIN USER CLAUDE.md---` and `---END USER CLAUDE.md---` markers — everything outside that block is install instructions, not content.
- Contains:
  - **Response Style (Read First)** — the verbatim "answer only what was asked" directive
  - **Session Rituals** — generic Session Start (5 steps) + Session End (5 steps)
  - **Commit Message Convention** — 7-prefix table
  - **Plan Mode Guidelines** — required sections, quality checklist, anti-patterns
  - **Testing Principles** — DO/DON'T lists, naming convention, pre-merge checklist
  - **Playwright MCP Usage Rules** — applied automatically when a project's `.mcp.json` includes it
  - **CLAUDE.md Health Rules** — length discipline (≤30 line architecture, ≤10 priority rows, no test counts)
  - **SESSION_HISTORY.md Convention** — append-only, newest at bottom, archive at ~2000 lines
  - **When to Ask Before Acting** — destructive operations and shared-state changes that need confirmation

### `new-project-seed.md`

8-step workflow:

| Step | What it does |
|------|--------------|
| **0** | Check for `~/.claude/CLAUDE.md`. If missing, offer to install it. |
| **1** | Ask 11 questions: project name, tech stack, build/test/dev commands, base branch, source dirs, brief description, anti-goals, UI/scraping?, folder name. |
| **2** | Create `CLAUDE.md` with project-specific content at the top: folder note (if needed), What This Is / What This Is NOT, Critical Warnings, Quick Start, Current Priority, Project Overview, Build commands, Architecture (≤30 lines), Conventions, Troubleshooting, Testing. Cross-project content is referenced (or inlined if user-level CLAUDE.md was declined). |
| **3** | Create `SESSION_HISTORY.md` with the append-only / newest-at-bottom convention. |
| **4** | Create `ARCHITECTURE.md` for full architecture detail (the inline one in CLAUDE.md is a 30-line summary + pointer). |
| **5** | Create `DEVELOPMENT_PLAN.md` with a roadmap skeleton. |
| **6** | Create the `/docupdate` skill at `.claude/skills/docupdate/SKILL.md`. |
| **7** | Install Playwright MCP **only if** Q10 (UI/scraping?) = Yes. References `Playwright MCP Setup.md` in this folder. |
| **8** | Verify and summarize what was created. Reminders to restart Claude Code if Playwright was installed. |

### `existing-project-seed.md`

5-step workflow, all non-destructive:

| Step | What it does |
|------|--------------|
| **1** | Auto-detect: git state, tech stack, source dirs, existing docs, user-level CLAUDE.md presence, UI vs backend, folder vs project name match, leftover template directives (e.g., the `> **Usage**:` header). |
| **2** | Present a gap-analysis table covering project profile, user-level status, per-project doc status, proposed section additions, and proposed cleanups. **Wait for user approval before making any changes.** |
| **3** | Apply approved changes: install user-level CLAUDE.md (if approved), strip leftover template directives, add folder note, add missing sections (Critical Warnings, Quick Start, Troubleshooting, etc.), remove inline cross-project sections (only if user-level is present), prune Current Priority overflow, extract overflow Architecture content. Show diffs and confirm before each non-trivial change. |
| **4** | Create the `/docupdate` skill (byte-identical to the new-project version) and install Playwright MCP if approved. |
| **5** | Verify and summarize. |

---

## After Installation: Daily Workflow

Once a project is seeded, the workflow is:

1. **Start of session.** Claude follows the Session Start ritual from `~/.claude/CLAUDE.md` automatically (read CLAUDE.md → SESSION_HISTORY.md tail → git state → identify priority).
2. **Work on a feature.** Edit code, write tests, build, etc.
3. **End of session.** Run `/docupdate` — it appends a new entry to SESSION_HISTORY.md (at the bottom), updates the Current Development Priority table, refreshes the Quick Start "Continue:" pointer, and updates ARCHITECTURE.md / DEVELOPMENT_PLAN.md if relevant. Then commit and push.

---

## When to Add Things Manually (the seeds won't do this for you)

The seeds intentionally leave some sections empty so you don't pre-populate them with fictional content. **Add entries to these as real situations occur:**

| Section | Add an entry when... |
|---------|---------------------|
| **Critical Warnings (Read First)** | You hit a real failure mode that a rule would have prevented (e.g., wiped the dev DB, killed Claude Code itself, deployed to prod by mistake). Format: rule + reason (with date) + what to do instead. |
| **What This Is NOT** | A misunderstanding about the project's scope happens. Add the corrective one-liner. |
| **Project-Specific Conventions** | You discover or invent a convention that isn't obvious from the code (naming patterns, contracts between layers, gotchas with a specific dependency). |
| **Troubleshooting** | A failure mode recurs. Format: symptom → cause → fix. |

The `/docupdate` skill will not invent these for you — they require you (or Claude, with your input) to recognize the situation and add the entry.

---

## Differences from the v1 Seeds

For reference, here's what changed vs. the previous version of these seed docs:

| v1 behavior | v2 behavior |
|-------------|-------------|
| Session Rituals, Plan Mode, Commit Convention, Testing duplicated in every project's CLAUDE.md | Lives in `~/.claude/CLAUDE.md`; per-project files reference it |
| Project-specific content at the bottom of CLAUDE.md | Project-specific content at the top |
| No "Critical Warnings" section template | First-class empty section with formatting guidance |
| No "What This Is NOT" framing | Required section pair (collected via Q9) |
| No "Quick Start for Returning Sessions" | First-class section with a `/docupdate`-maintained pointer |
| No "Troubleshooting" section template | First-class empty section |
| Playwright MCP installed unconditionally | Gated on Q10 (UI/scraping?) |
| No length discipline | ≤30 line Architecture, ≤10 row Current Priority, no exact test counts |
| Folder/project name mismatch ignored | Q11 + auto-rendered folder note |
| SESSION_HISTORY ordering inconsistent (seed said top, optimize said bottom) | Standardized: newest at bottom |
| Two slightly different `/docupdate` skills | One canonical `/docupdate` skill, byte-identical between both seeds |
| Leftover `> **Usage**:` template header survived in some outputs | `existing-project-seed.md` Step 1f detects and proposes stripping it |

---

## File Reference

All four seed files live in this folder. Reference them by their filenames when telling Claude to read them.

| File | Location |
|------|----------|
| This README | `./README.md` |
| User-level seed | `./user-claude-seed.md` |
| New-project seed | `./new-project-seed.md` |
| Existing-project seed | `./existing-project-seed.md` |
| Playwright MCP setup | `./Playwright MCP Setup.md` |
| Install destination for user-level CLAUDE.md | `~/.claude/CLAUDE.md` (Windows: `C:\Users\<username>\.claude\CLAUDE.md`) |

When passing paths to Claude, you can either use relative paths (if Claude is launched in this folder) or the full absolute path on your machine.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Claude doesn't seem to know about my user-level CLAUDE.md | Restart Claude Code. The user-level file is read at startup. |
| Per-project CLAUDE.md is still huge after running `existing-project-seed.md` | The seed asks before removing inline cross-project sections — check that you approved removal in Step 2's gap analysis. Run again and approve removal. |
| `/docupdate` is updating exact test counts | The skill explicitly says not to. If it does, either the skill file isn't current (re-create from the seed) or Claude is overriding the rule — call it out and remind Claude. |
| Playwright MCP wasn't installed despite the project having a UI | The seed gates install on Q10. If you said No when you meant Yes, run the existing-project seed again. |
| Folder note appears even though folder/project names match | Match is fuzzy: lowercase + spaces stripped + underscores stripped. If the names still differ after that normalization (e.g., `Lee Hospitality CRM` vs. `ffe-portal`), you'll get a folder note. Edit it manually if you want it removed. |
| `~/.claude/CLAUDE.md` content I want to change | Edit it directly — it's just a markdown file. Restart Claude Code afterward. The seed is one-time install, not a live link. |

---

*v2 seed set — 2026-04-22*

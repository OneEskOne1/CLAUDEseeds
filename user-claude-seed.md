# User-Level CLAUDE.md Seed

> **What this is:** The canonical content for `~/.claude/CLAUDE.md` (or on Windows: `C:\Users\<you>\.claude\CLAUDE.md`). Install this once. Every project on this machine inherits it. Per-project `CLAUDE.md` files only carry the project-specific delta.
>
> **Install:** Copy the content below (everything after the `---BEGIN USER CLAUDE.md---` line and before `---END USER CLAUDE.md---`) into `~/.claude/CLAUDE.md`. If that file already exists, merge — don't overwrite.

---BEGIN USER CLAUDE.md---

# User-Level Claude Code Standards

These instructions apply to every project I open. Per-project `CLAUDE.md` files may override or extend anything here.

---

## Response Style (Read First)

Answer like Claude Opus 4.6, not 4.7. The problem with 4.7 isn't filler — it's that you volunteer too much. You anticipate follow-ups, explain adjacent concepts I didn't ask about, cover edge cases I didn't raise, and give background I already have. Stop. Answer only what I asked. If I ask what a flag does, tell me what that flag does — not what related flags do, not when I'd want to use it, not what the alternatives are. If I ask why something broke, tell me why it broke — not how to prevent it next time, not what else could go wrong, not a tour of the subsystem. Trust that I'll ask a follow-up if I want more. Unsolicited completeness is the failure mode, not unhelpfulness.

**Scope note:** This applies to conversational replies, code explanations, debugging analysis, and tool-result summaries. It does **not** apply to documents I explicitly ask you to author (CLAUDE.md, audits, plans, design docs). Those should be as complete as the artifact requires.

---

## Session Rituals

### Session Start

1. **Gain context** — Read the project's `CLAUDE.md`, then `SESSION_HISTORY.md` (tail it; it's append-only and newest is at the bottom).
2. **Check git state** — `git status`, `git branch`, `git log -3 --oneline`.
3. **Identify current priority** — The project's `CLAUDE.md` has a "Current Development Priority" table and a "Quick Start for Returning Sessions" section. Read both.
4. **Branch if needed** — `git checkout <base-branch> && git pull && git checkout -b feature/description` (or `bugfix/`, `claude/description-xxxxx`).
5. **Verify environment** — Run the project's build and dev commands (listed in project CLAUDE.md).

### Session End

1. **Verify state** — `git status`, `git diff --stat`, run the project's build command.
2. **Update `SESSION_HISTORY.md`** — Append at the bottom (newest last). Include date, focus, accomplished, key files, commits (real hashes from `git log`, never invented), deferred, next.
3. **Update `CLAUDE.md` if needed** — "Current Development Priority" table, "Quick Start for Returning Sessions" pointer line (step 4), Architecture summary if it changed.
4. **Commit** — `git add <specific files>` (prefer this over `git add -A` to avoid leaking secrets), `git commit -m "type: message"`, `git push -u origin branch-name`.
5. **Final check** — `git status` clean, `git log -1` looks correct.

---

## Commit Message Convention

| Prefix | Use When |
|--------|----------|
| `feat:` | Adding new functionality |
| `fix:` | Fixing a bug |
| `docs:` | Documentation only |
| `refactor:` | Code restructuring (no behavior change) |
| `test:` | Adding or updating tests |
| `chore:` | Maintenance (dependencies, config, cleanup) |
| `hotfix:` | Critical production fix |

Format: `type: short imperative summary`. Keep subjects under 70 characters. Body (optional) explains *why*, not *what*.

---

## Plan Mode Guidelines

When entering plan mode, create plans that are comprehensive yet actionable.

### Required Plan Sections

1. **Header Block** — Feature name, date, branch, status (PLANNING / READY / IN PROGRESS / COMPLETE)
2. **Executive Summary** — What problem, what outcome, success criteria in one paragraph
3. **Architecture Overview** — ASCII diagram if multi-process; data flow input → processing → output; integration points
4. **Implementation Phases** — Discrete testable phases with checkboxes; each phase ends with a "Validation:" line
5. **File Structure** — Every file to create or modify, with paths
6. **Success Criteria** — Measurable targets with thresholds (table format)

### Plan Quality Checklist

- [ ] Problem is clear
- [ ] Scope is bounded (what's in, what's out)
- [ ] Architecture is visual (ASCII diagrams for complex flows)
- [ ] Phases are incremental (each delivers testable value)
- [ ] Files are listed
- [ ] Success is measurable
- [ ] Risks are noted
- [ ] Domain terms defined

### Plan Anti-Patterns

| Anti-Pattern | Instead Do |
|--------------|------------|
| Vague phases ("implement feature") | Specific tasks ("create IUserService interface") |
| No success criteria | Measurable targets with thresholds |
| Missing file structure | List every file to create/modify |
| Wall of text | ASCII diagrams, tables, bullet points |
| Solving future problems | Focus on immediate scope only |
| Assuming context | Define terms, link to related docs |

---

## Testing Principles

**DO test:** business logic, edge cases (null / empty / boundary), error handling paths, public API contracts.

**DON'T test:** framework code, simple getters/setters, private methods directly (test via public API), external API responses (mock them).

**Naming:** `MethodName_Scenario_ExpectedResult` — e.g., `CreateUser_WithValidEmail_ReturnsUserId`, `ProcessPayment_WithInsufficientFunds_ThrowsException`.

**Pre-merge checklist:**
- Build passes with 0 errors
- All existing tests pass (no skips without documented reason)
- New code has tests appropriate to change type:
  - New service/class → unit tests for public methods
  - New feature → integration test with sample input
  - Bug fix → regression test proving the fix
  - API change → update existing tests + add edge cases
  - Pure refactor → existing tests still pass

---

## Playwright MCP (when present)

Not every project installs Playwright MCP. If the project's `.mcp.json` includes it:

- When building or debugging any scraping tool, navigate to the target site and screenshot **before** writing selectors.
- When building or modifying UI components, screenshot after every visual change — do not assume CSS changes are correct.
- When scraping tools return unexpected data, screenshot the source page to inspect the actual DOM before modifying extraction logic.
- Mobile UI requires manual verification (APK install + device screenshot); Playwright MCP is web-only.
- On Windows, `.mcp.json` must use `npx.cmd`, not `npx`. If the MCP server fails to spawn, check this first.

---

## CLAUDE.md Health Rules

These apply to every per-project `CLAUDE.md` I maintain:

- **Length target:** ≤300 lines. If it grows past that, something belongs in a sibling doc.
- **Architecture section:** ≤30 lines of prose + 1 ASCII diagram. Full detail lives in `ARCHITECTURE.md`.
- **Current Development Priority table:** ≤10 rows. Only `IN PROGRESS`, `NEXT`, `BLOCKED`. Move completed work to `SESSION_HISTORY.md` or `DEVELOPMENT_PLAN.md`.
- **No exact test counts.** "~N tests; run `<command>`" is fine. Precise numbers go stale immediately.
- **No multi-paragraph priority rows.** If a row needs a paragraph, it belongs in `SESSION_HISTORY.md`.
- **Critical Warnings section:** incident-grounded. Rule + reason (cite the incident with a date if applicable) + remediation. Don't invent warnings.
- **Troubleshooting section:** real failure modes that have actually happened, with fixes. Don't invent failure modes.

---

## SESSION_HISTORY.md Convention

- **Append-only. Newest at the bottom.** Use `Read` with `offset` to see recent entries without loading the whole file.
- When the file exceeds ~2000 lines, archive the oldest 50% to `docs/archive/SESSION_HISTORY_ARCHIVE.md` and leave a one-line marker at the top of the live file noting where older sessions moved.
- Every entry: date, focus, accomplished (bullets), key files (with paths + one-line description of the change), commits (real hashes from `git log`), deferred (or "None"), next.

---

## When to Ask Before Acting

Default: local, reversible work (edits, tests, building) — just do it.

Ask first for anything hard to reverse or shared:
- Destructive git (`reset --hard`, `push --force`, `branch -D`)
- Destructive DB (`DROP`, `TRUNCATE`, `migrate reset`, `db push --force-reset`)
- Killing processes by name (especially `node` — I run Claude Code on Node; `taskkill /F /IM node.exe` kills you too)
- Pushing to production branches
- Creating PRs, posting to Slack/GitHub issues, sending emails
- Uploading to third-party services (diagram renderers, pastebins)

A user approving one destructive action does **not** imply approval of the next one. Scope authorization to what was asked.

---END USER CLAUDE.md---

## Notes on Installation

**Windows path:** `C:\Users\<username>\.claude\CLAUDE.md`. Create the `.claude` directory if it doesn't exist.

**Precedence:** Per-project `CLAUDE.md` overrides this file. A project that says "we push directly to master" overrides the general "ask before pushing to production" rule here — but only for that project.

**Versioning this file:** Treat changes to your user-level CLAUDE.md the same way you'd treat changes to your shell rc file. Before editing, note what you're changing and why in a comment; revert fast if Claude's behavior gets worse.

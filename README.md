# Autonomous Engine

**A self-healing autonomous coding engine for Claude Code. Post-execution review, intelligent error recovery, and diff-based learning — your AI engineer that never makes the same mistake twice.**

---

## What makes this different

Standard AI coding: you describe a task → AI writes code → you review it → repeat.

Autonomous Engine: task arrives → pre-check learned anti-patterns → implement with TDD → 5-dimensional code review → auto-fix critical issues → commit only when clean → log what was learned.

| Feature | Standard AI coding | Autonomous Engine |
|---|---|---|
| Code review | You do it | 5 parallel automated checks |
| Error recovery | You debug | Self-healing loop with 10 error categories |
| Repeated mistakes | Happens | Blocked after 2nd occurrence |
| Session continuity | Starts fresh | Resumes from `.handoff/` state |
| Context overflow | Silent degradation | Monitored, forced compact at 60% |

---

## Three novel features

**1. Post-Execution Review**
After every implementation and before every commit, 5 specialized agents run in parallel: security, type safety, architecture, performance, and compliance. CRITICAL findings are auto-fixed. INFO findings are logged to memory. The commit only happens when everything is clean.

**2. Self-Healing Loop**
When a build, test, or command fails, the engine classifies the error into one of 10 categories (TYPE, IMPORT, RUNTIME, BUILD, DB, INFRA, LINT, TEST, AUTH, UNKNOWN) and applies a targeted fix strategy. Three attempts, then stops and reports instead of spinning.

**3. Diff-Based Learning**
Every finding from post-execution review is stored in `.memory/patterns/`. If the same anti-pattern appears a second time, the occurrence counter increments. If it reaches 2+, it gets added to the pre-check list — the engine scans for it before starting any future implementation. The same mistake is never made three times.

---

## Installation

### 1. Copy the skill to Claude Code

```bash
mkdir -p ~/.claude/skills/autonomous-engine
cp SKILL.md ~/.claude/skills/autonomous-engine/SKILL.md
```

That's it. Claude Code picks up skills from `~/.claude/skills/` automatically. The skill has `invocation: auto` so it is always active.

### 2. Configure for your project

```bash
# In your project root
cp /path/to/autonomous-engine/.engine-config.example.md .engine-config.md
```

Edit `.engine-config.md` to set your stack, build commands, quality rules, and compliance requirements. The engine reads this file at session start.

### 3. Add memory directories

```bash
mkdir -p .memory/patterns .memory/blockers .memory/decisions .handoff
```

The engine creates files here as it learns. Add these directories to version control (track the knowledge) or `.gitignore` them (keep it local). Either works.

---

## How it works

```
TASK ARRIVES
    ↓
PRE-CHECK: scan .memory/patterns/ for known anti-patterns
    ↓
IMPLEMENT: Level 1 (direct) | Level 2 (explore first) | Level 3 (spec first)
           with TDD: RED → GREEN → REFACTOR
    ↓
QUALITY GATE: type-check + build + tests must all pass
    ↓
POST-EXECUTION REVIEW (5 parallel agents):
  Security → Types → Architecture → Performance → Compliance
  CRITICAL: auto-fix + re-review (max 3 rounds)
  WARNING:  fix or document
  INFO:     log to .memory/patterns/
    ↓
SELF-HEALING (if anything fails):
  Classify error → targeted strategy → 3 attempts → stop if stuck
    ↓
LEARNING:
  New pattern → create .memory/patterns/[name].md
  Known pattern → occurrences++ → add to pre-check if ≥ 2
    ↓
COMMIT (only when everything is clean)
```

---

## The learning cycle

```
.memory/patterns/use-effect-fetch-loop.md
---
type: anti-pattern
occurrences: 3
---
## Anti-pattern: useEffect data fetch loop
What happened: useEffect + setState + dependency list → infinite render loop
Correct approach: React Query / SWR
Detection: useEffect + fetch + setState in same component
```

Once a pattern has `occurrences: 2`, the engine checks for it before starting any implementation. If it detects a match, it avoids the anti-pattern without being asked.

You can also manually add patterns to `.memory/patterns/` to teach the engine about your codebase before it discovers them the hard way.

---

## Thinking levels

The engine selects automatically:

- **Level 1** — < 3 files, clear task → direct execution, no overhead
- **Level 2** — ≥ 3 files or unclear root cause → explore agents first, then implement
- **Level 3** — new module or large refactor → spec to `.planning/specs/` → user approval → implement

---

## Safety boundaries

The engine asks permission before:
- `git push`
- Merging into `main`/`master`
- Database migrations on production
- `npm publish` / deploy
- Editing `.env` files
- `rm -rf` / `git reset --hard`
- Installing new dependencies

Everything else runs without confirmation.

---

## Configuration reference

`.engine-config.md` controls:

| Setting | What it does |
|---|---|
| Build/test commands | What runs in the quality gate |
| Quality rules | What the post-review checks enforce |
| Commit format | Type and scope conventions |
| Compliance section | The 5th review check (GDPR, HIPAA, SOC2, custom) |
| Anti-patterns | Project-specific patterns added to pre-check |

See `.engine-config.example.md` for a full template with comments.

---

## License

MIT — see [LICENSE](LICENSE)

---

Made by [TPCore](https://tpcore.fi)

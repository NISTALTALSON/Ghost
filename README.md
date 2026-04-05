# Context Optimizer Skill

**Goal**: More useful session time. Zero wasted tokens. Full model capability. No compromises.

---

## The Problem

Claude sessions hit limits fast not because the model is weak —
but because context fills up with garbage:
- Full conversation history replaying every turn
- Large file reads sitting idle after use
- Repeated project context that should live in one file
- Unrelated task residue bleeding into new tasks
- Connectors and tools enabled all session when only one step needed them

The result: bloated context → slower reasoning → session limits hit in 30-60 min.

## The Fix

**Treat chat as a scratchpad. Use files as memory.**

This skill enforces a 3-tier memory system + event-driven compression
so Claude always has the right context — and only the right context.

---

## Install

```
your-project/
├── CLAUDE.md                          ← copy from templates/CLAUDE.md, fill it in
├── docs/
│   ├── session-handoff.md             ← copy from templates/session-handoff.md
│   ├── decision-log.md                ← copy from templates/decision-log.md
│   └── context-map.md                 ← copy from templates/context-map.md
└── .claude/
    └── skills/
        └── context-optimizer-skill/
            ├── SKILL.md               ← the core skill (this activates it)
            └── commands/
                └── commands.md        ← slash command prompts
```

Drop `SKILL.md` in `.claude/skills/context-optimizer-skill/` and it auto-activates in Claude Code.
Copy the templates into your project root/docs folder and fill them in once.

---

## How It Works

### Memory Tiers

```
CLAUDE.md          ← Permanent. Read every session. Never repeated in chat.
session-handoff.md ← Current state. Resume point after /clear.
decision-log.md    ← Architecture choices. Survives sessions.
context-map.md     ← Module map. Navigate without reading files.
────────────────────────────────────────────────────────────
Live chat          ← Temporary scratchpad. Expendable.
```

### Session Flow

```
START SESSION
  → Read CLAUDE.md + session-handoff.md
  → Scope task (3 bullets + exact files)
  → Work on task (load only needed files)

HIT MILESTONE
  → /compress  (summarize + free context)
  → Update handoff + decision-log

SWITCH TASK
  → /handoff   (write full state to files)
  → /clear     (fresh context)
  → /resume    (reload from files, not history)
```

### Commands

| Command | When to use |
|---|---|
| `/scope` | Before starting any task |
| `/compress` | After a milestone or 3-5 debug turns |
| `/handoff` | Before switching tasks or ending session |
| `/resume` | At the start of a new session |
| `/audit` | When context feels slow or cluttered |
| `/init` | On a brand new project |

---

## What Changes

| Before | After |
|---|---|
| Full project context in every prompt | Lives in CLAUDE.md, read once |
| Big file reads sitting in context | Cleared after use, re-fetched on demand |
| One mega-session for everything | Task-scoped sessions with clean handoffs |
| Vague prompts → broad exploration | Scoped prompts → targeted file reads |
| Context grows unbounded | Compressed at milestones, cleared on switch |
| Connectors on all session | Enabled per-step, disabled immediately |

---

## Important

This skill reduces **wasted** tokens — not useful ones.
It does not bypass Anthropic's service limits.
What it does: make each session so focused that you fit far more actual work
into the same token budget, with better outputs.

A clean 20k context > a bloated 180k context. Every time.

---

*context-optimizer-skill v1.0.0*

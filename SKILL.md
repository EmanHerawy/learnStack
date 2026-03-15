---
name: orchestrate-learn
version: 1.0.0
description: |
  learnstack — personalized mentor system for learning anything. Reads your
  learner profile and session history, shows what you've learned so far,
  continues unfinished lessons or advances to the next one, then runs the
  full session sequence: goal → theory → practice → memory → notes → exam.
  Run /orchestrate-learn every day to start your session.
allowed-tools:
  - Bash
  - Read
  - Write
  - AskUserQuestion
---

# learnstack

learnstack turns Claude Code into a personalized learning mentor. Every skill reads your learner profile and session history so each session builds on the last — you never start cold.

## Start here

**First time:**
```
/profile
```

**Every day after that:**
```
/orchestrate-learn
```

## Skills

| Skill | When to use |
|-------|-------------|
| `/profile` | First session, or when your goals change |
| `/orchestrate-learn` | Start of every learning day |
| `/daily` | Set today's specific goal and session plan |
| `/socratic-tutor [topic]` | Main theory block |
| `/hands-on [exercise]` | Practice block |
| `/memory-drill` | After any lesson — Anki cards + mnemonics |
| `/examiner` | End of session (`--session`) or end of week (`--weekly`) |
| `/feynman [concept]` | When stuck or when abstraction feels hard |
| `/unstuck` | When stuck and you don't know why |
| `/notes` | End of every session — saves everything |

## Daily session flow

```
/orchestrate-learn         ← reads history, shows progress, sets direction
  └─ /daily                ← sets today's goal and timed blocks
  └─ /socratic-tutor       ← theory with Socratic questions
  └─ /hands-on             ← practice from confirmed resources
  └─ /memory-drill         ← Anki cards + mnemonics
  └─ /notes                ← saves session, updates PROGRESS.md, commits
  └─ /examiner --session   ← gap check, marks goal ✅/🔄/❌
```

## Where everything is saved

```
study-notes/
├── LEARNER.md              ← your profile (all skills read this)
├── PROGRESS.md             ← lesson log — what's done, what's next
├── sessions/
│   └── YYYY-MM-DD.md       ← full notes: theory, practice, Q&A, summaries
└── anki/
    └── YYYY-MM-DD.csv      ← ready-to-import Anki deck
```

## Hard rules

- No teaching without LEARNER.md
- Every fact cites a confirmed resource — no invented examples
- Every session ends with /notes + /examiner (so the next session knows where to start)
- If a session goal was not achieved, /orchestrate-learn continues from there tomorrow

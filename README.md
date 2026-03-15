# learnstack

**learnstack turns Claude Code into a personalized learning mentor that remembers everything.**

Every session picks up exactly where the last one ended. Your learner profile, obstacles, and preferred learning style are loaded into every skill. Study notes are saved to git after every session — nothing is lost.

## The problem with normal LLM tutoring

- You re-explain your level and goals every session
- The model invents examples that look plausible but are wrong
- No continuity — session 5 doesn't know what happened in session 2
- "Do you understand?" is always answered "yes" — gaps stay hidden
- Notes exist only in the chat window, which disappears

## With learnstack

- One profile (`LEARNER.md`) is read by every skill — no re-explaining
- Every fact cites an exact confirmed resource — you provide the sources, the mentor only teaches from them
- Session notes committed to git after every session — full history always available
- Each day starts with a summary of everything covered so far and continues from exactly where you left off
- Socratic questioning and Feynman technique expose gaps before they become problems

## How it works

**First time — 5 minutes:**
```
/profile
```
Runs a diagnostic questionnaire: subject, depth target, expert role you're building toward, your learning obstacles, your confirmed resources, your schedule. Writes `study-notes/LEARNER.md`.

**Every day after that:**
```
/orchestrate-learn
```
Reads your full history, shows you what you've covered so far, detects whether your last lesson was finished or not, and either continues it or advances to the next one. Then runs the full session.

## Session flow

```
/orchestrate-learn
│
├─► Reads LEARNER.md + PROGRESS.md + last session notes
│
├─► Shows "where we are" summary:
│     - Topics covered so far
│     - Last session goal and whether it was achieved
│     - What's unfinished (if anything)
│
├─► Confirms direction (continue unfinished / advance / choose)
│
└─► Runs the session:
      /daily              → today's concrete end goal + timed plan
      /socratic-tutor     → theory with Socratic questions + resource citations
      /hands-on           → practice exercises from your confirmed sources
      /memory-drill       → Anki cards + custom mnemonics
      /notes              → save full session notes to study-notes/sessions/
      /examiner --session → gap check, marks goal ✅ / 🔄 / ❌
```

The goal status written by `/examiner` is what `/orchestrate-learn` reads tomorrow to decide whether to continue or advance. This is the continuity mechanism.

**After a few sessions, test yourself:**
```
/interview-sim
```
Reads everything you've learned so far, runs a scored interview simulation, and tracks your improvement across runs (run 1: 45% → run 2: 62% → ...).

## Session flow

```
/orchestrate-learn
│
├─► Reads LEARNER.md + PROGRESS.md + last session notes
│
├─► Shows "where we are" summary
│
├─► Confirms direction (continue unfinished / advance / choose)
│
└─► Runs the session with understanding gates:
      /daily              → today's concrete end goal + timed plan
      /socratic-tutor     → theory + Socratic check
                            ↓ gate: all concepts ✅ before proceeding
      /hands-on           → practice (if applicable)
                            ↓ gate: gaps auto-route back to theory
      /memory-drill       → Anki cards + mnemonics
      /notes              → save session notes, update PROGRESS.md
      /examiner --session → gap check, marks goal ✅ / 🔄 / ❌
```

**Anytime — test what you've learned:**
```
/interview-sim                      ← all covered topics, screening format
/interview-sim --topic [topic]      ← drill one topic
/interview-sim --type deep-dive     ← harder questions + follow-ups
/interview-sim --type rapid-fire    ← 10–12 quick questions, breadth check
```

## Skills

| Skill | Role | When |
|-------|------|------|
| `/profile` | Profile builder | First session, or when goals change |
| `/orchestrate-learn` | Daily conductor | Start of every day |
| `/daily` | Session planner | Sets today's goal + timed blocks |
| `/socratic-tutor` | Theory + Socratic Q | Main teaching block (understanding-gated) |
| `/hands-on` | Practice | After theory clears the understanding gate |
| `/memory-drill` | Anki + mnemonics | After any lesson |
| `/examiner` | Gap finder + weekly review | End of session / end of week |
| `/interview-sim` | Interview simulation + score tracking | After 3+ sessions, or to test readiness |
| `/feynman` | Simplify + rebuild | When stuck, or abstraction feels hard |
| `/unstuck` | Root cause diagnosis | When stuck and don't know why |
| `/notes` | Save everything | End of every session |

## What gets saved

```
study-notes/
├── LEARNER.md                       ← profile (all skills read this)
├── PROGRESS.md                      ← lesson log — what's done, what's next
├── INTERVIEW_PROGRESS.md            ← interview simulation score history
├── sessions/
│   ├── 2026-03-15.md                ← full notes: theory, practice, Q&A, summaries
│   └── 2026-03-16.md
├── interview-sims/
│   ├── 2026-03-18-screening-1.md    ← full Q&A log + scorecard (run 1: 45%)
│   └── 2026-03-21-screening-2.md    ← run 2: 62% (+17%)
└── anki/
    ├── 2026-03-15.csv               ← Anki import deck
    └── 2026-03-16.csv
```

Each session file contains: daily goal + status, theory notes, practice log, memory cards, every question asked and answered, one-paragraph summary, one-page reference card, key takeaways, and what to cover next.

Each interview-sim file contains: all questions with difficulty rating, your answers verbatim, score per question (0–10), model answer with source citation, gap analysis, and final score.

## Install

```bash
git clone https://github.com/YOUR_USERNAME/learnstack.git ~/.claude/skills/learnstack
cd ~/.claude/skills/learnstack && ./setup
```

Then add to your `~/.claude/CLAUDE.md`:

```
## learnstack

Available learning skills:
- /profile — build your learner profile
- /orchestrate-learn — start every learning session
- /daily, /socratic-tutor, /hands-on, /memory-drill
- /examiner, /feynman, /unstuck, /notes
- /interview-sim — interview simulation with score tracking
```

## Hard rules (enforced by every skill)

1. **No teaching without a confirmed profile.** Every skill checks for `LEARNER.md` first.
2. **Every fact cites a confirmed resource.** You provide the books/docs. The mentor only teaches from those sources. If it can't cite it, it says "verify in [resource]."
3. **Every session ends with `/notes` + `/examiner`.** Without these, the next session starts blind.
4. **Continuity is automatic.** The goal status from `/examiner` tells tomorrow's `/orchestrate-learn` whether to continue or advance. You never manually track where you are.

## Example: learning Sui Move development

```
/profile
→ Subject: Sui Move smart contract development
→ Expert role: Sui Move developer + smart contract security auditor
→ Obstacles: bad memory for syntax, lose focus after 45 min
→ Resources: docs.sui.io, examples.sui.io, github.com/MystenLabs/sui
→ Schedule: 45 min/day, weekdays
→ Target: build and deploy a basic dApp in 8 weeks

--- next day ---

/orchestrate-learn
→ "You have 0 sessions so far. This is your first session."
→ /daily → Goal: "Trace the lifecycle of a Coin object through mint → split → merge"
→ /socratic-tutor "Sui object model basics"
→ /hands-on "Trace Coin lifecycle"
→ /memory-drill → 8 Anki cards created
→ /notes → saved to study-notes/sessions/2026-03-15.md
→ /examiner --session → Goal ✅ ACHIEVED

--- next day ---

/orchestrate-learn
→ Summary: "Yesterday: Sui object model, Coin lifecycle — goal achieved ✅"
→ "Moving to next topic: Move module structure and function visibility"
→ [session continues]

--- day 3 (got interrupted, goal was 🔄 PARTIAL) ---

/orchestrate-learn
→ Summary: "Day 2: Move modules — goal PARTIAL 🔄"
→ "Unfinished: function visibility rules and entry functions"
→ "Continuing from where we left off..."
→ [continues the unfinished lesson]

--- after week 1 (4 sessions complete) — test yourself ---

/interview-sim
→ Reads all ✅ understood concepts from 4 sessions
→ "6 questions, Screening format, topics: object model, Coin lifecycle, Move modules"
→ Q1: "What happens to a Coin object's ownership after a split?" → you answer
→ Score: 7/10 — Good. Model answer shown with source.
→ Q2: "What makes a function callable from a transaction?" → you answer
→ Score: 4/10 — Partial. Gap identified.
→ ... 4 more questions ...
→ Final score: 52% — 🔄 Developing
→ Gap: "entry functions" — run /socratic-tutor entry-functions

--- week 2 (more sessions done) ---

/interview-sim
→ Final score: 68% — 🔄 Getting there  (+16% since run 1)

--- week 3 ---

/interview-sim
→ Final score: 79% — ✅ Solid  (+27% since run 1)
```

## License

MIT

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
- Each day starts with a warm-up (re-activating last session's memory), a summary of everything covered, and continues from exactly where you left off
- Socratic questioning + mandatory Feynman consolidation expose gaps before they become problems
- Spaced repetition built in: decay-aware interleave questions in warm-up and exam; RETENTION_LOG tracks confirmed recall dates
- Energy calibration: low-energy day → goal scoped 30% smaller automatically
- Crash recovery: session phase tracker saves which phases completed — restart picks up mid-session

## How it works

**First time — 5 minutes:**
```
/profile
```
Runs a diagnostic questionnaire: subject, depth target, expert role you're building toward, your learning obstacles, your confirmed resources, your schedule, and Anki note type preference. Writes `study-notes/LEARNER.md`. Updates only what you change on re-run (resource-only / depth change / full reset paths supported).

**Every day after that:**
```
/orchestrate-learn
```
Reads your full history, shows you what you've covered so far, detects whether your last lesson was finished or not, and either continues it or advances to the next one. Then runs the full session with understanding gates.

## Session flow

```
/orchestrate-learn
│
├─► Reads LEARNER.md + PROGRESS.md + bounded session history
│     (last session in full; older sessions as Key Takeaways + goal only; max 3 full files)
│
├─► Checks .session-state.json — skips phases already done (crash recovery)
│
├─► Shows "where we are" summary:
│     - Topics covered so far
│     - Last session goal and whether it was achieved
│     - What's unfinished (if anything)
│
├─► Confirms direction (continue unfinished / advance / choose)
│
└─► Runs the session with understanding gates:
      /review             → 5-min warm-up: re-activates last session + interleave question
      /daily              → today's concrete end goal + timed plan
      /socratic-tutor     → theory + Socratic questions + resource citations
                            ↓ gate: all concepts ✅ before proceeding
      /feynman            → explain it back in 2 sentences (required consolidation)
                            ↓ gate: rebuild confirms understanding before practice
      /hands-on           → practice exercises from your confirmed sources (if applicable)
                            ↓ gate: gaps auto-route back to theory
      /memory-drill       → Anki cards (Basic or Cloze) + custom mnemonics
      /examiner --session → gap check, marks goal ✅ / 🔄 / ❌, writes Exam Results
      /notes              → save full session notes, update PROGRESS.md, single commit
```

The goal status written by `/examiner` is what `/orchestrate-learn` reads tomorrow to decide whether to continue or advance. This is the continuity mechanism.

**Anytime — check system state:**
```
/status
```
Shows current session file, which phases are done, PROGRESS.md position, last 3 exam scores. Read-only. Use when resuming a session, debugging, or verifying state.

**After a few sessions — test yourself:**
```
/interview-sim                          ← all covered topics, screening format
/interview-sim --topic [topic]          ← drill one topic
/interview-sim --type deep-dive         ← harder questions + follow-ups
/interview-sim --type rapid-fire        ← 10–12 quick questions, breadth check
/interview-sim --review [N]             ← review past run N without re-running
/examiner --weekly                      ← pace + retention review (requires 5+ sessions)
```

## Skills

| Skill | Role | When |
|-------|------|------|
| `/profile` | Profile builder | First session, or when goals/resources change |
| `/orchestrate-learn` | Daily conductor | Start of every day |
| `/status` | System health check (read-only) | Any time — debug, resume, verify state |
| `/review` | Session warm-up | 5-min recall before new material; interleave from older sessions |
| `/daily` | Session planner | Sets today's goal + timed blocks |
| `/socratic-tutor` | Theory + Socratic Q | Main teaching block (understanding-gated) |
| `/feynman` | Explain it back | After theory gate clears — required before practice; also diagnostic mode when stuck |
| `/hands-on` | Practice | After Feynman confirms understanding |
| `/memory-drill` | Anki cards + mnemonics | After any lesson; Basic or Cloze format per profile |
| `/examiner` | Gap finder + weekly review | End of session / end of week (5+ sessions for `--weekly`) |
| `/interview-sim` | Interview simulation + score tracking | After 3+ sessions, or to test readiness |
| `/unstuck` | Root cause diagnosis | When stuck and don't know why |
| `/notes` | Save everything + single commit | End of every session |

## Retention system

All three exam-adjacent skills write to `study-notes/RETENTION_LOG.md` using a consistent N/10 format:

| Writer | Score recorded | Meaning |
|--------|---------------|---------|
| `/examiner` | 9/10 | Answered ✅ Solid in session exam |
| `/review` | 7/10 | Correctly recalled in warm-up interleave question |
| `/interview-sim` | N/10 | Actual numeric score from simulation |

Interleave selection algorithm (used by both `/review` and `/examiner`):
1. List `✅ understood` concepts from sessions 3–5 back
2. Exclude last 2 sessions, today's planned topic, and the concept already used by `/review` today (via `<!-- interleave-used: ... -->` marker)
3. Sort by `(today − Last confirmed)` from RETENTION_LOG — highest gap = highest decay = pick that one
4. Fallback to oldest session if no RETENTION_LOG exists

## What gets saved

```
study-notes/
├── LEARNER.md                       ← profile (all skills read this)
├── PROGRESS.md                      ← lesson log, current position, planned topics table
├── RETENTION_LOG.md                 ← decay baseline: concept | first learned | last confirmed | score | by
├── INTERVIEW_PROGRESS.md            ← interview simulation run history (not used for decay)
├── .session-state.json              ← phase tracker: {"date": "...", "phases_done": [...]}
├── sessions/
│   ├── 2026-03-15.md                ← per-day record
│   └── 2026-03-15-2.md              ← second session same day (versioned)
├── interview-sims/
│   ├── 2026-03-18-screening-1.md    ← full Q&A log + scorecard (run 1: 45%)
│   └── 2026-03-21-screening-2.md    ← run 2: 62% (+17%)
└── anki/
    ├── 2026-03-15.csv               ← Anki import deck (versioned: -2.csv if two sessions same day)
    └── 2026-03-16.csv
```

Each session file contains these sections (each skill owns its section — `/notes` fills placeholders only, never overwrites skill output):

| Section | Written by |
|---------|-----------|
| `## Daily Goal` | `/daily` + updated by `/examiner` |
| `## Session Plan` | `/daily` |
| `## Theory Notes` | `/socratic-tutor` |
| `## Feynman Notes` | `/feynman` |
| `## Practice Log` | `/hands-on` |
| `## Stuck Points` | `/unstuck` |
| `## Exam Results` | `/examiner` |
| `## Memory Cards` | `/memory-drill` |
| `## Questions & Confusions` | written during session |
| `## End of Session` | `/notes` |

`PROGRESS.md` contains a **Planned Topics table** with resource references, estimated session counts, and a `Level` column (High-level / Intermediate / In-depth) that controls how deeply each skill covers and tests each topic. `/orchestrate-learn` follows this table; it won't jump to an off-plan topic without your explicit confirmation.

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
- /status — check current session state (read-only)
- /daily, /socratic-tutor, /feynman, /hands-on, /memory-drill
- /examiner, /review, /unstuck, /notes
- /interview-sim — interview simulation with score tracking
```

## Hard rules (enforced by every skill)

1. **No teaching without a confirmed profile.** Every skill checks for `LEARNER.md` first.
2. **Every fact cites a confirmed resource.** You provide the books/docs. The mentor only teaches from those sources. If it can't cite it, it says "verify in [resource]."
3. **Every session ends with `/examiner` then `/notes` — in that order.** Examiner sets the goal status and writes Exam Results; notes records everything and makes the single commit. Without this sequence, the next session starts blind.
4. **Feynman is required, never optional.** It runs between theory and practice every session. "Short on time" is not a reason to skip it — reduce practice time instead.
5. **Only `/notes` commits during a session.** `/profile` and `/interview-sim` commit only when invoked standalone (outside of an orchestrate-learn session).
6. **Continuity is automatic.** The goal status from `/examiner` tells tomorrow's `/orchestrate-learn` whether to continue or advance. You never manually track where you are.

## Example: learning Sui Move development

```
/profile
→ Subject: Sui Move smart contract development
→ Expert role: Sui Move developer + smart contract security auditor
→ Obstacles: bad memory for syntax, lose focus after 45 min
→ Resources: docs.sui.io, examples.sui.io, github.com/MystenLabs/sui
→ Schedule: 45 min/day, weekdays
→ Target: build and deploy a basic dApp in 8 weeks
→ Anki type: Basic

--- next day ---

/orchestrate-learn
→ "No sessions yet. This is your first session — skipping warm-up."
→ /daily → Goal: "Trace the lifecycle of a Coin object through mint → split → merge"
→ /socratic-tutor "Sui object model basics" → gate cleared ✅
→ /feynman --consolidate → 2-sentence rebuild confirmed ✅
→ /hands-on "Trace Coin lifecycle"
→ /memory-drill → 8 Anki cards created
→ /examiner --session → Goal ✅ ACHIEVED, Exam Results written
→ /notes → saved to study-notes/sessions/2026-03-15.md, committed

--- next day ---

/orchestrate-learn
→ Warm-up: "Q1: What is the key invariant of Sui's object ownership model?"
→ Summary: "Yesterday: Sui object model, Coin lifecycle — goal achieved ✅"
→ "Moving to next topic: Move module structure and function visibility"
→ [session continues]

--- day 3 (got interrupted mid-session) ---

/orchestrate-learn
→ Reads .session-state.json: phases_done = ["review", "daily", "theory"]
→ "Resuming today's session — review, daily, theory already complete."
→ "Continuing from Feynman consolidation..."
→ [picks up at Phase 2.5]

--- after week 1 (5 sessions complete) ---

/examiner --weekly
→ Pace: on track (5 sessions planned, 5 done)
→ Recurring gap: "entry functions" — appeared in 2 sessions
→ Recommendation: dedicate next session to entry functions before advancing

/interview-sim
→ Final score: 52% — 🔄 Developing
→ Gap: "entry functions" — run /socratic-tutor entry-functions

/interview-sim --review 1
→ Shows run 1 scorecard without re-running
```

## License

MIT

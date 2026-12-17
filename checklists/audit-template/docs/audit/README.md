# Audit Trail

This folder contains the paper trail for all AI Factory agent work on this project.

## Structure

```
sessions/     ← one markdown file per work session
decisions.md  ← running register of all key decisions
assumptions.md ← all open hypotheses flagged by agents
```

## How to read a session log

Each session log covers one working session. Within each log, **Work Units** are the main sections — each one covers a distinct task (a design question, an agent dispatch, a decision). Read in order to follow the reasoning, or jump to **Decision** sections to see what was chosen and why.

**`[hypothesis: ...]`** tags mark claims that were assumed, not verified. Check `assumptions.md` for the full list and validation status.

**`[external::claude-knowledge]`** tags on references mean the information came from the AI's training data — not a live source. Treat with appropriate skepticism and verify before citing externally.

## How to give pinpointed feedback

1. Find the session log for the work you want to revisit
2. Find the relevant Work Unit
3. Look at the **Open assumptions** in the Decision section
4. That tells you exactly where the reasoning is weakest — where a different assumption would change the conclusion
5. Raise that assumption with a specific counter-claim or question

## Format spec

See `~/ai-factory/checklists/session-audit.md` for the full format standard.

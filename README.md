# AI PM Factory

One PM can't be every specialty at once. AI PM Factory assembles a specialist
agent team around a problem — product, engineering, research, design, and data
perspectives arguing from their own positions — to ideate, brainstorm, and run
the product development lifecycle, with human gates on what actually ships.

It is a working practice, not a framework: named agent personas with immutable
anchors, pre-assembled teams, a citation standard so claims carry receipts, and
a self-improving instruction loop where recurring feedback becomes versioned
instruction changes — only with your approval.

## Quick start

Use it as a Claude Code plugin:

```
/plugin marketplace add mugenjoka1234/ai-pm-factory
/plugin install ai-pm-factory@ai-pm-factory
```

Or clone it and work inside the directory — `CLAUDE.md` is the operating guide
Claude reads to run the factory from a cold start.

Then just ask:

```
"Get me my product team"            → loads teams/product-build.yaml
"I need a security review"          → recruits Sterling solo
"Alex, what do you think about X"   → spawns Alex with full persona
"Brainstorm ways to solve Y"        → assembles the relevant specialists
```

## How it works

1. Describe a task, idea, or problem
2. Claude assembles the right team from `agents/` and `teams/`
3. Specialists work in parallel from their own positions; Claude synthesizes
4. Feedback is logged to `sessions/` and `patterns/`
5. After 3 occurrences of the same feedback, an instruction update is proposed
6. You approve → the agent file is versioned and the change is recorded in
   `instructions/change-log.yaml`

## What's here

```
CLAUDE.md                     Operating guide — start here
INSTRUCTION_SYSTEM.md         Self-improving loop spec
CITATION_STANDARD.md          Source attribution rules (non-negotiable)
agents/                       38 specialist personas (product, UX, design,
                              engineering, data, research, QA, security, and
                              domain experts)
teams/
  product-build.yaml          Primary product team
  data-science.yaml           Data science / ML team
checklists/
  session-audit.md            Session log format and orchestrator duties
  external-deliverable.md     Pre-delivery checklist
  audit-template/             Copy into any new project to initialize auditing
instructions/
  mutable-surface-registry.yaml   What may change per agent, and what may not
  change-log.yaml             Versioned record of instruction changes
patterns/pattern-log.yaml     Recurring feedback signals
sessions/token-log.md         Cross-project token usage log
```

## Rules that make it work

- Every agent carries the citation-standard anchor: unattributed numbers are
  invalid outputs, hypotheses are tagged `[hypothesis]`
- Immutable anchors cannot change without explicit human review
- Session logs are the institutional memory — they are never deleted
- Humans gate what ships; agents propose, argue, and check

## Attribution

A few personas (Sloane, River, Blake) were adapted from the open
[agency-agents](https://github.com/msitarzewski/agency-agents) library and
rewritten for this factory's format and standards.

## License

MIT — see [LICENSE](LICENSE).

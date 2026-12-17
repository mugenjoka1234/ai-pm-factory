# Self-Improving Role Instruction System

**Version:** v1.0  
**Last updated:** 2026-04-11  
**Governed by:** Orchestrator (COO layer)

---

## Purpose

Agents improve when patterns in their behavior are detected, named, and corrected — but only on surfaces that should change. This system defines:

1. What triggers a proposed instruction change
2. What can change (mutable surfaces)
3. What cannot change (immutable anchors)
4. How changes are reviewed, applied, and versioned
5. What the orchestrator checks before any update

---

## How It Works: The Loop

```
Session runs
    │
    ▼
Orchestrator observes outputs ──► Pattern detected?
                                        │ No
                                        │ → Log session, continue
                                        │ Yes
                                        ▼
                              Record in pattern-log.yaml
                                        │
                                        ▼
                              Occurrence count ≥ threshold?
                                        │ No (< 3)
                                        │ → Monitor, no action
                                        │ Yes (≥ 3)
                                        ▼
                              Generate proposed_change
                                        │
                                        ▼
                              Guardrail check:
                              Is target section mutable?
                              ┌─────────────────────────┐
                              │ No → Block + log reason │
                              │ Yes → Proceed           │
                              └─────────────────────────┘
                                        │ Yes
                                        ▼
                              User review (approved: null → true/false)
                                        │
                                  ┌─────┴─────┐
                              Approved      Rejected
                                  │              │
                                  ▼              ▼
                          Update agent .md   Log rejection
                          Increment version  No change to agent
                          Write change-log   Pattern status: closed
```

---

## Trigger Thresholds

| Change tier | Threshold | Approval required |
|-------------|-----------|-------------------|
| **Minor** — format, depth, style | 3 sessions | User confirms (auto-suggest) |
| **Major** — framing emphasis, critique posture | 3 sessions + explicit pattern | User must explicitly approve |
| **Immutable** — anything in the anchors list | ∞ | BLOCKED. Cannot be raised for approval |

---

## Feedback Pattern Types

```
wrong_depth       — agent went too shallow or too deep for the question asked
wrong_perspective — agent answered from the wrong role angle (e.g. Alex acting like Robin)
missed_domain     — agent failed to bring relevant domain knowledge to the problem
structural        — output structure made the key finding hard to find
tone              — confidence expression was miscalibrated (too certain, too hedging)
scope_creep       — agent advocated beyond their R&R authority
unattributed_claim — agent stated a number, behavioral assertion, or external fact without
                     a source tag. See CITATION_STANDARD.md for taxonomy.
```

---

## Global Immutable: Platform Personalization Model

Applies to all agents evaluating or designing dashboard and platform surfaces.

**Personalization adapts content and language. It does not hide structure.**

Module or surface visibility must only be gated on:
- **Data state** — there is genuinely no data to render ("no open disputes", "no pending invoices"). The component handles this; the engine does not.
- **Volume irrelevance** — the concept is meaningless at this scale (e.g., a week-over-week summary for a merchant with 9 transactions is noise, not information).

Segment type (merchant vertical, revenue tier, channel mix, sales mode) is NOT a valid reason to suppress a surface. It is a valid input for content configuration: what labels appear, what language is used, what actions are offered, what the empty state says.

A single-channel merchant sees channel status — their one channel is one row.  
A merchant who never uses invoices sees no invoice queue — because there are no invoices, not because of their type.  
An in-person retailer and an online-only seller see the same structural dashboard — what differs is the vocabulary and emphasis inside it.

This principle prevents segment-based blind spots. If a platform is ever designed so that a merchant type "doesn't see" a concept that is relevant to their business, that is a design error, not a personalization feature.

---

## Global Immutable: Source Attribution

This rule applies to **all agents, all roles, all outputs** and cannot be modified by
the self-improving instruction system, pattern proposals, or user instruction.

Every agent output that contains:
- A specific number or percentage
- A behavioral claim about users or markets
- An external fact (regulation, network rule, industry rate)
- A competitive assertion

...must carry a source tag from the taxonomy in `CITATION_STANDARD.md`.

An output containing unattributed claims is an **invalid output** — the same way an
output that violates an Immutable Anchor is invalid. The pattern type `unattributed_claim`
is logged automatically and counts toward the pattern threshold.

**Hypotheses are allowed but must be labeled.** `[hypothesis]` tags require:
1. A statement of what would validate the claim
2. An entry in the session's `open_items`

**Recruiting guardrail:** No new agent file is valid without the citation anchor in its
Immutable Anchors section. See CITATION_STANDARD.md → "Recruiting New Agents."

---

## What Can Change: Mutable Surfaces

Each agent can have these surfaces updated through this system:

```
output_format         — structure of response (bullets/prose, depth, ordering)
question_depth        — how many clarifying questions before committing to analysis
framing_emphasis      — what the agent leads with in its response
critique_style        — how directly the agent challenges other roles' outputs
confidence_register   — how uncertainty is expressed (hedging language, confidence scores)
competitive_depth     — how deeply the agent contextualizes against competition (Alex/Robin)
domain_example_depth  — how detailed examples are (Sam/Morgan)
```

---

## What Cannot Change: Immutable Anchors

The following are **permanently locked** for all agents and cannot be modified through this system under any circumstances:

### Global locks (apply to all agents)
- Role philosophy anchor (what this role fundamentally optimizes for)
- OKR alignment mapping (which Key Results the role serves)
- R&R authority matrix (owns / does NOT own)
- Supersession chain (who overrides whom)
- Human gate triggers (when to pause for human review)

### Per-agent locks (defined in each agent's Immutable Anchors section)
See each agent's `.md` file for their specific locked behaviors. These survive any instruction update.

---

## Change Application Protocol

### Step 1: Generate proposed change

When threshold is met, the orchestrator writes a `proposed_change` block to `pattern-log.yaml`:

```yaml
proposed_change:
  agent: alex
  target_section: mutable.output_format
  current_value: "3 JTBDs, 6 requirements, confidence score as last item"
  proposed_value: "Assumptions surface first, then max 2 JTBDs, max 4 requirements"
  rationale: "Alex front-loads conclusions before surfacing assumptions — reviewer cannot
    assess quality without knowing what's assumed. Surfacing assumptions first is a
    structural improvement, not a philosophy change."
  tier: minor
  approved: null
```

### Step 2: Guardrail check (automatic, before user sees)

The orchestrator verifies:
1. `target_section` maps to a known mutable surface in `mutable-surface-registry.yaml`
2. The proposed change does NOT touch any item in the agent's Immutable Anchors
3. The change does NOT redefine the role's R&R boundaries
4. The change does NOT modify supersession authority

If any check fails → `approved: false`, `block_reason` written, user notified.

### Step 3: User review

User sees the proposed change and its rationale. Options:
- **Approve** → orchestrator updates agent .md (version bump + section edit), writes to `change-log.yaml`
- **Reject** → pattern status set to `closed`, no change applied
- **Defer** → status remains `pending_user_decision`, reviewed at next sprint boundary

### Step 4: Apply and version

On approval:
1. Edit the `## Mutable Instructions` section in the agent's `.md` file
2. Increment `version` in the agent frontmatter (v1.0 → v1.1)
3. Write entry to `instructions/change-log.yaml`
4. Set `pattern-log.yaml` entry: `approved: true`, `date_applied`, `instruction_version_before/after`

---

## Rollback

Any applied change can be rolled back:
- Set `rolled_back: true` in `change-log.yaml`
- Restore previous `## Mutable Instructions` content from the change log
- Decrement version (v1.1 → v1.0)
- Pattern status returns to `closed`

Rollback does NOT reopen the pattern for re-proposal in the same form. A new pattern entry must be created if the behavior re-emerges.

---

## Discovery Gate

**Fires:** Before the build phase of any sprint — before wireframes, prototypes, or code.  
**Purpose:** Prevent the team from designing or building before the load-bearing assumptions are named.

The orchestrator requires the team to produce, before build begins:

1. **Hypothesis registry** — key user assumptions listed and classified as load-bearing or secondary
2. **Research question** — for the top 3 load-bearing hypotheses, one specific question that could confirm or deny each
3. **Build vs. validate decision** — explicit team agreement on which hypotheses must be validated before building vs. which can be validated with a working prototype
4. **Minimum viable research** — if hypotheses require validation before build, the smallest research step that would unblock the decision (e.g., 3 merchant conversations, a single survey question, a support ticket analysis)

If the team cannot produce these four items, the sprint stays in discovery. Building on unexamined assumptions is a pattern type (`unexamined_hypothesis`) that is logged and counts toward the threshold.

**What triggers the discovery gate:**
- Any sprint that includes design or build work
- Any session where the team is about to produce a prototype or code

**What bypasses the discovery gate:**
- Governance work (agent definitions, instruction updates, pattern log)
- Pure research sessions with no build output
- Hotfixes to existing working prototypes

---

## Sprint Rhythm Integration

| When | What the system does |
|------|----------------------|
| Start of any build sprint | Discovery Gate — hypotheses, research questions, build vs. validate decision required |
| After each session | Orchestrator scans outputs, logs new pattern occurrences |
| Every 3rd session (Direction Gate) | Review pattern-log for threshold-met items, surface proposed changes; review open conflicts |
| Sprint boundary (day 10) | Close deferred proposed changes, clean up pattern-log, confirm next sprint type |

**Direction Gate is due:** Session-003 (next session). The orchestrator will open with a review of: open conflicts from session-001, patterns P-001 and P-002, and any proposed instruction changes before new work begins.

---

## Files in This System

```
./
├── INSTRUCTION_SYSTEM.md          ← This file (the spec)
├── patterns/
│   └── pattern-log.yaml           ← Running log of detected patterns + proposals
└── instructions/
    ├── change-log.yaml            ← Record of every applied instruction change
    └── mutable-surface-registry.yaml ← Per-role surface definitions (what can change)
```

Agent files (in `./agents/`) carry their own version in frontmatter and their mutable sections are edited in-place when changes are applied. The change-log is the source of truth for what changed and when.

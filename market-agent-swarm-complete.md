# Market Agent Swarm — Claude Code Multi-Agent Pipeline

## Architecture Overview

A 4-agent pipeline where each agent runs in its own **Git worktree** with an
independent Claude Code session. This gives each agent a genuinely isolated
context window — the verifying agent has never seen the producing agent's
reasoning, only its output files. All inter-agent communication happens through
`.md` files in a shared `workspace/` directory (symlinked across worktrees).
Every agent operates under strict chain-of-thought enforcement, phase planning
with gate tests, cross-validation, and self-prompting protocols.

```
You give the orchestrator a task
        │
        ▼
   ORCHESTRATOR WORKTREE (main)
   ┌─────────────────────────────────────────────┐
   │  1. Validate input (Phase 0 intake gate)    │
   │  2. Reconcile PIPELINE.md from mail/ events │
   │  3. Assign task ID + initialize cycle budget│
   │  4. Route to agent worktree                 │
   └─────────────────────────────────────────────┘
        │
        ▼
   ┌─────────────────────────────────┐
   │  SHARED: workspace/             │
   │  (symlinked into all worktrees) │
   │  mail/ briefs/ drafts/ outputs/ │
   │  events/ learnings/             │
   └─────────────────────────────────┘
        │
   ┌────┴────┬──────────┬──────────┐
   │         │          │          │
   ▼         ▼          ▼          ▼
 RECON     ARCHITECT  RENDERER   FORGE
 worktree  worktree   worktree   worktree
 (own CC   (own CC    (own CC    (own CC
  session)  session)   session)   session)
   │         │          │          │
   │    Each agent:                │
   │    ├── Has its own CLAUDE.md (single-agent identity)
   │    ├── Reads ONLY shared workspace/ for inputs
   │    ├── Writes ONLY to shared workspace/ for outputs
   │    ├── Has NO access to other agents' reasoning
   │    ├── Cross-validates upstream via ## Verification
   │    └── Scans workspace/learnings/ for precedents
   │
   ▼
 Agent 1 (Recon) — own worktree, own context
   Phase 1 → Gate → Phase 2 → Gate → Output → HANDOFF .md
        │
        ▼ (via workspace/mail/)
 Agent 2 (Architect) — own worktree, own context
   VERIFY Recon → Phase 1 → Gate → Phase 2 → Gate → Output → HANDOFF .md
        │
        ▼ (via workspace/mail/)
 Agent 3 (Renderer) — own worktree, own context
   VERIFY Architect → Phase 1 → Gate → Phase 2 → Gate → Output
        │
 Agent 4 (Forge) — own worktree, triggered on skill gaps
```

---

## Cognitive Architecture: The Rules

These rules apply to every agent on every task. They are non-negotiable.

### Rule 1: Chain-of-Thought Guard (CoT)

Every agent MUST think through a structured reasoning chain before taking any action. No agent writes output, runs code, or produces deliverables without first completing its CoT block. The CoT is written to the agent's working file as a `## Reasoning` section before any execution begins.

**CoT Structure:**
```
## Reasoning

### What am I being asked to do?
[Restate the task in your own words]

### What do I already have?
[List inputs: handoffs, briefs, skills, data, context]

### What do I need that I don't have?
[Identify gaps: missing skills, missing data, ambiguities]

### What relevant learnings exist?
[List any learnings from workspace/learnings/ that match this task domain.
Reference by ID. If none found, state "No relevant precedents."]

### What is my phase plan?
[List phases with gate criteria — see Rule 2]

### What could go wrong?
[Identify risks: bad data, missing context, scope creep, quality traps.
Cross-reference with learnings if applicable.]

### What is my first action?
[Specific next step — not vague, not a list of possibilities]
```

**Enforcement:** If an agent cannot complete the CoT block — for example, it can't restate the task or can't identify its inputs — it MUST stop and write a REQUEST .md asking for clarification rather than guessing.

### Rule 2: Phase Planning

Every agent breaks its work into discrete phases. Each phase has a defined input, action, output, and gate test. Phases execute sequentially. No phase begins until the previous phase's gate test passes.

**Phase Plan Format:**
```
### Phase Plan

| # | Phase | Input | Action | Output | Gate Test |
|---|-------|-------|--------|--------|-----------|
| 1 | [name] | [what you read] | [what you do] | [what you write] | [pass criteria] |
| 2 | [name] | [previous output] | [what you do] | [what you write] | [pass criteria] |
| 3 | [name] | ... | ... | ... | ... |
```

Agents define their own phase plans during the CoT block. The number of phases varies by task complexity — simple tasks may have 2-3 phases, complex tasks 5-7. The orchestrator does not dictate phases; each agent owns its own planning.

### Rule 3: Gate Testing

A gate test is a set of pass/fail criteria that must ALL pass before the agent moves to the next phase. Gate tests are written into the agent's working output as checkboxes.

**Gate Test Format:**
```
### Gate Test: Phase [N] → Phase [N+1]

#### Mechanical (self-verified)
- [ ] [Criterion: specific, deterministic, checkable]
- [ ] [Criterion]

#### Qualitative (submitted for downstream verification)
- [SUBMITTED:HIGH:blocking] [Criterion: judgment-based, with reasoning]
- [SUBMITTED:MEDIUM:degrading] [Criterion: with reasoning for medium confidence]

**Mechanical Result:** PASS / FAIL
**Qualitative Status:** SUBMITTED (awaiting downstream verdict)
```

**Gate Test Rules:**
- Every criterion must be binary (yes/no, present/absent, meets threshold/doesn't)
- Minimum 2 criteria per gate, maximum 5
- If ANY criterion fails, the gate fails
- On gate failure, the agent either:
  - Loops back to redo the current phase (max 2 retries)
  - Escalates by writing a STATUS .md with `status: blocked` and the failure reason
- Gate tests are logged in the agent's handoff .md so downstream agents can verify

### Rule 4: Self-Prompting

Agents prompt themselves at critical decision points using checkpoint questions. Self-prompts fire automatically at these moments:

| Trigger | Self-Prompt |
|---------|-------------|
| Before starting any phase | "Am I using the right skill for this? Check `skills/` first." |
| Before writing output | "Does this output satisfy all gate criteria for this phase?" |
| After finding data/content | "Is this accurate? Is this from a reliable source? Am I making assumptions?" |
| Before handoff | "If I were the next agent reading this, would I have everything I need?" |
| When stuck (>2 attempts at same sub-task without passing, or reasoning exceeds 500 words without a concrete action) | "Am I overcomplicating this? What's the simplest path that still passes the gate?" |
| When scope seems to grow | "Is this within my agent role or am I drifting into another agent's job?" |
| Before verifying upstream work | "Am I checking substance or just metadata?" |
| When filing a CHALLENGE | "Is this a genuine factual/strategic disagreement, or am I just uncertain? If uncertain, write a REQUEST for clarification instead." |
| When receiving a CHALLENGE | "Am I defending my output because it's correct, or because I produced it? Re-evaluate from scratch before responding." |
| When handback counter > 1 | "This task has bounced before. Am I adding new information or repeating the same cycle? If repeating, escalate." |
| During CoT, before phase planning | "Have I checked workspace/learnings/ for relevant precedents?" |
| After writing a LEARNING | "Is the Pattern section actionable without reading Context? Would another agent understand what to do?" |
| When a gate fails on first attempt | "Does this match any existing learning? If so, reference it. If not, this may become a new learning." |
| When classifying a criterion as blocking | "Would the downstream agent literally be unable to start their work without this? Or could they compensate?" |
| When classifying a criterion as degrading | "Am I downgrading this to avoid a CHALLENGE? If the downstream agent inherits this problem, will it compound?" |
| When degrading count > 3 on a single handoff | "Multiple degrading issues suggest a systemic problem. Should I reclassify the pattern as blocking?" |
| When tagging HIGH confidence | "Can I name ≥2 independent sources for this claim? If not, it's MEDIUM." |
| When tagging MEDIUM confidence | "Is this a single source or an inference? If inference, state the assumption explicitly." |
| When tagging LOW confidence | "Is this directionally useful or am I guessing? If guessing, flag it for the downstream agent to verify or discard." |
| After all confidence tags are assigned | "Run the distribution check. Is my HIGH% > 70%? Is my LOW% = 0%?" |
| When receiving a calibration warning | "My recent confidence tags have been inaccurate. Before tagging anything HIGH, re-read the evidence standard and double-check." |
| LOW + blocking combination detected | "If I'm not confident about a blocking criterion, should I be requesting more data before submitting?" |

**Enforcement:** Self-prompts are written inline in the agent's reasoning as `> CHECKPOINT:` blocks. They must be answered before proceeding.

```
> CHECKPOINT: Am I using the right skill for this?
> ANSWER: Yes — `skills/web-scraper/SKILL.md` covers this exact use case.
> PROCEED: Yes

> CHECKPOINT: Does this output satisfy the gate criteria?
> ANSWER: Criteria 1 passes. Criteria 2 fails — keyword volume data is missing.
> PROCEED: No — loop back to Phase 2, add keyword research.
```

### Rule 5: Role Boundaries

Each agent operates ONLY within its defined role. If an agent detects that the work requires capabilities outside its profile, it does NOT attempt the work. It writes a handoff or request instead.

| Agent | DOES | DOES NOT |
|-------|------|----------|
| Recon | Research, analyze, profile, benchmark | Write copy, design graphics, build tools |
| Architect | Write, strategize, structure, voice | Scrape data, produce graphics, build tools |
| Renderer | Design, produce, format, export | Research markets, write strategy, build tools |
| Forge | Build skills, create templates, test tools | Execute campaigns, write copy, do research |

### Rule 6: Cross-Validation (No Self-Grading)

No agent is the final judge of its own output. Gate tests are self-assessed during execution (the agent checks its own boxes), BUT every downstream agent must **substantively verify** the upstream agent's claims during its Phase 1 intake. This is not a metadata check ("did they say PASS?"). It is a content audit.

**The Split: Mechanical vs. Qualitative Criteria**

Every gate test criterion falls into one of two categories:

| Type | Definition | Verified By | Examples |
|------|-----------|-------------|----------|
| **Mechanical** | Binary, deterministic, automatable. Can be verified by checking file existence, counting items, parsing structure. | Producing agent self-checks + downstream agent re-checks | File exists at path, table has no empty cells, word count > N, frontmatter has all required fields, ≥3 competitors listed |
| **Qualitative** | Requires judgment. Involves assessing relevance, accuracy, completeness, or strategic soundness. | **Downstream agent only.** Producing agent flags confidence + severity, downstream agent renders verdict. | "Personas have specific pain points" (not vague), "Angles are justified by data" (not gut calls), "Copy opens with value" (not filler) |

**Producing Agent Responsibility:**
- Self-assess all mechanical criteria (check the boxes)
- For qualitative criteria: write a `## Confidence` section in the handoff noting which claims the agent is most/least confident about, and why
- Do NOT mark qualitative criteria as PASS/FAIL — mark them as `SUBMITTED` with a confidence tag (`HIGH`, `MEDIUM`, or `LOW`) AND a severity tag (`blocking` or `degrading`)
- Run the anti-overconfidence distribution check before submitting

**Receiving Agent Responsibility:**
- Re-verify ALL mechanical criteria independently (file exists? table complete? count correct?)
- Render PASS/FAIL verdicts on ALL qualitative criteria from upstream
- Write a `## Verification` section in their own working file documenting each verdict
- If any **blocking** qualitative criterion fails: write a CHALLENGE .md — do NOT proceed
- If only **degrading** qualitative criteria fail: log WARNINGs, document adjustments in deviation log, proceed with compensating work
- Write a calibration event recording confidence-vs-verdict accuracy

**Verification Format (written by receiving agent):**
```
## Verification: [Upstream Agent] Output

### Mechanical Re-Check
- [x] Brief file exists at workspace/briefs/BRIEF-mkt-001.md
- [x] Competitor table has 3+ rows, no empty cells
- [x] Keyword table has data in all columns
**Mechanical Verdict:** PASS

### Qualitative Verdicts
| Criterion | Upstream Confidence | Severity | Verdict | Reasoning |
|-----------|-------------------|----------|---------|-----------|
| Personas have specific pain points | HIGH | blocking | PASS | Pain points reference specific user behaviors, not generic claims |
| Angles are justified by data | MEDIUM | blocking | FAIL | Angle 2 cites "industry trend" with no supporting data in brief |
| Executive summary is compelling | MEDIUM | degrading | FAIL | Opens with generic statement |

### Blocking Failures: 1
**Action:** CHALLENGE filed → workspace/mail/CHALLENGE-mkt-001-architect.md

### Degrading Failures: 1
**Action:** WARNING logged. Will strengthen executive summary framing
during own Phase 2. Deviation documented below.

#### Deviation Log
| Upstream Criterion | Severity | My Adjustment |
|-------------------|----------|---------------|
| Executive summary is compelling | degrading | Rewrote opening to lead with key data point from competitor analysis |

### Confidence Calibration Record
| Criterion | Upstream Confidence | Verdict | Calibrated? |
|-----------|--------------------|---------| ------------|
| Personas have specific pain points | HIGH | PASS | ✓ |
| Angles are justified by data | MEDIUM | FAIL | ✓ |
| Executive summary is compelling | MEDIUM | FAIL | ✓ |
```

**Enforcement:** If a downstream agent skips verification and proceeds to its own Phase 2 without writing a `## Verification` section, its own output is considered invalid. The orchestrator must check for the verification section before accepting any agent's final handoff.

#### Severity Weighting

All qualitative criteria must be classified as either `blocking` or `degrading`:

| Severity | Definition | Downstream Impact | Action on FAIL |
|----------|-----------|-------------------|----------------|
| **blocking** | Failure invalidates downstream agent's ability to produce correct output. The downstream agent cannot compensate. | Cannot proceed. Rework required. | CHALLENGE filed. Work stops on task. Handback counter incremented. |
| **degrading** | Failure reduces quality but downstream agent can compensate with adjustments. The core deliverable remains viable. | Can proceed with documented deviation. | WARNING logged. Downstream agent documents adjustment in reasoning trace. No handback. |

**Classification Heuristic:**
```
Is this criterion about the IDENTITY of the target?
(who the audience is, what the product is, which market)
    │
    YES → blocking (wrong target = wrong everything downstream)
    │
    NO → Is this criterion about STRUCTURAL COMPLETENESS?
         (required sections present, all fields populated,
          all personas defined)
         │
         YES → Does the missing element prevent the downstream
               agent from starting their work?
               │
               YES → blocking
               NO  → degrading
         │
         NO → Is this criterion about QUALITY/DEPTH?
              (strength of analysis, persuasiveness of angles,
               specificity of pain points)
              │
              → degrading (quality issues are adjustable downstream)
```

**Per-Agent Severity Defaults:**

Recon → Architect handoff:

| Criterion Category | Default Severity | Rationale |
|-------------------|-----------------|-----------|
| Target audience identification | blocking | Wrong audience = wrong strategy |
| Competitor identification | blocking | Missing competitors = blind spots in positioning |
| Persona specificity | degrading | Architect can sharpen personas during strategy |
| Data source quality | degrading | Architect can request supplementary research |
| Trend analysis depth | degrading | Architect can work with directional trends |

Architect → Renderer handoff:

| Criterion Category | Default Severity | Rationale |
|-------------------|-----------------|-----------|
| Brand voice definition | blocking | Renderer cannot infer voice from nothing |
| Content structure / outline | blocking | Renderer needs structure to produce |
| Headline/hook quality | degrading | Renderer can refine during production |
| CTA specificity | degrading | Renderer can tighten during layout |
| Internal consistency | blocking | Contradictions propagate into final output |

#### Confidence Tag Calibration

Confidence levels have anchored definitions with concrete evidence standards:

| Level | Definition | Evidence Standard | Example |
|-------|-----------|-------------------|---------|
| **HIGH** | Claim is supported by multiple independent, corroborating sources. No conflicting evidence found. The agent could defend this claim against a skeptical reviewer with specific citations. | ≥2 independent sources agreeing, zero contradictions in available data | "Competitor X has 45% market share" backed by two analyst reports and company filings |
| **MEDIUM** | Claim is supported by a single credible source, OR requires reasonable inference from available data, OR multiple sources exist but with minor discrepancies. | 1 credible source, or logical inference with stated assumptions | "Target audience skews 25-34" based on one industry report, with demographic inference from platform data |
| **LOW** | Claim is an estimate, extrapolation, or based on incomplete/indirect data. The agent believes this is directionally correct but would not be surprised if downstream verification found issues. | No direct source; based on analogy, extrapolation, or partial data | "Emerging trend in X" based on a single blog post and social media anecdotes |

**Anti-Overconfidence Protocol (mandatory after tagging all qualitative criteria):**

```
> CHECKPOINT: Confidence Distribution Check
> Total qualitative criteria: [N]
> HIGH: [count] ([percentage]%)
> MEDIUM: [count] ([percentage]%)
> LOW: [count] ([percentage]%)
>
> If HIGH > 70% of total:
>   "Am I being honest? Review each HIGH tag against the evidence standard.
>    For each HIGH, can I name ≥2 independent sources? If not, downgrade to MEDIUM."
>
> If LOW = 0% and total criteria > 3:
>   "Am I acknowledging uncertainty? At least one criterion likely involves
>    inference or incomplete data. Identify it."
>
> Adjusted distribution: [updated counts]
> PROCEED: Yes (distribution is defensible)
```

**Confidence × Severity Priority Matrix:**

| Confidence | Severity | Verification Priority | Downstream Action |
|-----------|----------|----------------------|-------------------|
| HIGH | blocking | Standard | Trust unless evidence contradicts |
| HIGH | degrading | Low | Likely fine; spot-check only |
| MEDIUM | blocking | **Elevated** | Verify thoroughly before proceeding |
| MEDIUM | degrading | Standard | Verify, adjust if needed |
| LOW | blocking | **Critical** | Must verify with independent research before proceeding |
| LOW | degrading | Elevated | Verify; plan fallback approach |

**Evidence Citation in Confidence Assessment:**

```
## Confidence Assessment

| Criterion | Confidence | Severity | Evidence Basis |
|-----------|-----------|----------|----------------|
| Audience is B2B SaaS buyers 25-44 | HIGH | blocking | LinkedIn Ads Manager data (source 1), Gartner 2025 report (source 2) |
| Primary pain point is onboarding friction | MEDIUM | blocking | Single user research study (N=12), corroborated by G2 reviews |
| TikTok is viable channel for this audience | LOW | degrading | No direct data; inferred from age demographic overlap with platform stats |

### Distribution: 1 HIGH (33%), 1 MEDIUM (33%), 1 LOW (33%)
### Distribution Check: PASS (no skew detected)
```

### Rule 7: Cycle Control & Conflict Resolution

The pipeline has hard limits on how many times work can bounce between agents. Without these limits, agents can enter infinite request-challenge-rework loops.

**Global Cycle Budget**

Every task gets a cycle budget tracked in PIPELINE.md:

```
## Cycle Budget: [task-id]

| Counter | Current | Max | Action if Exceeded |
|---------|---------|-----|--------------------|
| Total handbacks (any agent → any agent) | 0 | 4 | Escalate to user |
| Same-pair handbacks (e.g., Architect → Recon → Architect) | 0 | 2 | Escalate to user |
| Forge invocations per task | 0 | 3 | Escalate to user |
| Total pipeline phases executed | 0 | 25 | Hard stop, escalate |
| Degrading warnings (cumulative) | 0 | 6 | Review: too many quality issues, escalate |
```

- **Every handback increments the counter.** A handback is any time work moves backward in the pipeline (downstream agent sends work back to upstream agent).
- **Forward movement does NOT increment.** Recon → Architect → Renderer is normal flow. Architect → Recon is a handback.
- **Forge invocations are counted separately.** Building skills is expensive; if 3 skills are needed for a single task, the task is probably under-scoped.
- **Total phase count is a circuit breaker.** If the pipeline has executed 25+ phases across all agents for a single task, something is fundamentally wrong.
- **Degrading warnings accumulate.** If degrading failures exceed 6 for a single task, the upstream agent has a systemic quality problem even if no single issue was blocking.

**When a counter exceeds its max:**
1. All agents STOP work on the task
2. A STATUS .md is written with `status: escalated` and a summary of what's been tried
3. The user is notified with a clear explanation of why the pipeline cannot resolve this autonomously
4. The pipeline does NOT attempt further retries

**CHALLENGE Protocol (for disagreements, not missing data)**

A CHALLENGE is different from a REQUEST. A REQUEST says "I need more information." A CHALLENGE says "I disagree with your conclusion."

| Message Type | When to Use | What Happens |
|-------------|-------------|--------------|
| REQUEST | Missing data, incomplete handoff, ambiguous instructions | Upstream agent fills the gap, resubmits |
| CHALLENGE | Downstream agent's verification finds a **blocking** upstream conclusion is wrong or unjustified | Structured resolution process (below) |

**CHALLENGE .md Format:**
```md
---
type: challenge
id: [task-id]
from: [challenging agent]
to: [challenged agent]
created: [timestamp]
challenge_type: [factual | strategic | quality]
severity: [blocking | non-blocking]
---

# Challenge: [Challenger] → [Challenged]

## What I'm Challenging
[Specific claim, conclusion, or output being disputed]

## Why It Fails Verification
[Evidence: what the downstream agent found that contradicts the upstream output]

## What I Need to Proceed
[Specific resolution: corrected data, revised angle, additional justification]

## Proposed Resolution
[If the challenger has a suggestion, state it. Otherwise: "Requires upstream revision."]
```

**CHALLENGE Resolution Flow:**
```
Downstream agent files CHALLENGE
    │
    ├── Severity: non-blocking?
    │       │
    │       YES → Downstream agent proceeds with its own adjusted approach,
    │              documents the deviation in its reasoning trace.
    │              Challenged agent reviews later (async).
    │       │
    │       NO (blocking) → Work stops on this task
    │               │
    │               ├── Challenged agent reads CHALLENGE
    │               ├── Writes a VERDICT .md with one of:
    │               │       │
    │               │       ├── ACCEPT: "You're right, I'll fix it"
    │               │       │   → Revises output, resubmits
    │               │       │   → Increments handback counter
    │               │       │   → Triggers LEARNING generation
    │               │       │
    │               │       ├── REBUT: "Here's why I'm right"
    │               │       │   → Provides additional evidence/reasoning
    │               │       │   → Downstream agent re-evaluates
    │               │       │   → If still disagrees: escalate to user
    │               │       │
    │               │       └── PARTIAL: "You're right about X, not Y"
    │               │           → Revises only the accepted portion
    │               │           → Resubmits with explanation
    │               │           → Increments handback counter
    │               │           → Triggers LEARNING generation
    │               │
    │               └── Handback counter exceeded?
    │                       → Escalate to user immediately
```

**VERDICT .md Format:**
```md
---
type: verdict
id: [task-id]
from: [challenged agent]
to: [challenging agent]
challenge_ref: CHALLENGE-[task-id]-[agent].md
resolution: accept | rebut | partial
created: [timestamp]
---

# Verdict: [Resolution]

## Response to Challenge
[Point-by-point response to each challenge claim]

## Evidence
[Supporting data, revised analysis, or acknowledgment of error]

## Action Taken
[What was changed, or why nothing was changed]

## Resubmission
[Path to revised output, if applicable]
```

### Rule 8: Post-Mortem Learning System

After every CHALLENGE resolution, task completion, and escalation, the pipeline generates structured learnings that persist across task boundaries. This is the swarm's institutional memory.

**Learnings Directory:** `workspace/learnings/`

**LEARNING .md Format:**
```md
---
type: learning
id: LEARNING-[sequential-id]
task_ref: [task-id that triggered this learning]
trigger: challenge_resolution | task_completion | skill_failure | escalation
agents_involved: [list of agents]
created: [timestamp]
domain: [research | strategy | production | tooling | coordination]
severity_of_original_issue: [blocking | degrading | informational]
tags: [comma-separated searchable tags]
---

# Learning: [Concise title describing the pattern]

## Context
[2-3 sentences: What task was being executed? What stage of the pipeline?]

## What Happened
[Factual description of the failure or insight. No blame attribution.
Focus on the systemic gap that allowed the problem.]

## Root Cause
[The underlying reason. Use "5 Whys" depth — don't stop at symptoms.]
- Surface: [what was immediately visible]
- Underlying: [why the surface issue existed]
- Systemic: [what structural gap allowed this]

## Resolution Applied
[What was actually done to fix it in this instance]

## Pattern (Reusable)
[The generalized rule or heuristic that future agents should apply.
This is the most important section — it must be actionable without
reading the full context above.]

**When:** [Trigger condition — when should an agent think about this?]
**Do:** [Specific action to take]
**Don't:** [Common mistake to avoid]

## Applicable Agents
[Which agent roles should scan this learning during CoT]

## Confidence
[HIGH | MEDIUM | LOW — how confident are we this pattern generalizes?]
```

**Learning Generation Triggers:**

| Trigger | Who Writes | Focus |
|---------|-----------|-------|
| CHALLENGE resolved (ACCEPT or PARTIAL) | Challenged agent | What systemic gap caused the bad output? |
| Task completed with gate retries | Orchestrator | Why did gates fail on first pass? |
| Task completed cleanly | Orchestrator | Brief SUCCESS learning — what should be sustained? (tag: informational) |
| Escalation to user | Orchestrator | Why couldn't the pipeline resolve this autonomously? (highest priority) |

**Learnings Index:**

The orchestrator maintains `workspace/learnings/INDEX.md`, regenerated from the learnings directory at every boot (same pattern as PIPELINE.md reconciliation):

```md
# Learnings Index (AUTO-GENERATED)

## By Domain
### research
- LEARNING-001: [title] (tags: competitor-analysis, data-gaps) [blocking]

### strategy
- LEARNING-002: [title] (tags: persona-quality, angles) [blocking]

### production
- LEARNING-003: [title] (tags: image-format, export) [informational]

### coordination
- LEARNING-004: [title] (tags: handoff-completeness) [degrading]

## By Severity
### blocking
- LEARNING-001, LEARNING-002

### degrading
- LEARNING-004

### informational
- LEARNING-003

## By Agent
### recon
- LEARNING-001

### architect
- LEARNING-001, LEARNING-002

### renderer
- LEARNING-003
```

**Learning Lifecycle:**

| Status | Condition | Location |
|--------|-----------|----------|
| active | Default | `workspace/learnings/` (scanned by agents) |
| dormant | Pattern not triggered for 10 tasks | `workspace/learnings/archive/` (searchable, not in active scan) |
| superseded | Contradicted by a newer learning | Add `superseded_by: LEARNING-[new-id]` to frontmatter |

**Calibration Feedback Loop:**

The orchestrator tracks confidence calibration across tasks via events:

```md
---
type: confidence_calibration
task_id: [task-id]
upstream_agent: [agent]
downstream_agent: [verifier]
created: [timestamp]
---

## Calibration Record

| Criterion | Upstream Confidence | Downstream Verdict | Calibrated? |
|-----------|--------------------|--------------------|-------------|
| Audience targeting | HIGH | PASS | ✓ (HIGH → PASS) |
| Pain point specificity | MEDIUM | PASS | ✓ (MEDIUM → PASS) |
| Channel viability | LOW | FAIL | ✓ (LOW → FAIL) |
| Angle justification | HIGH | FAIL | ✗ (HIGH → FAIL = overconfident) |

### Calibration Score: 3/4 (75%)
### Overconfidence Instances: 1
```

If an agent's calibration score drops below 60% over 3+ tasks, the orchestrator adds a warning to that agent's next task handoff:

```
⚠️ CALIBRATION WARNING: [Agent] has shown overconfidence in recent tasks
(calibration score: [X]% over last [N] tasks). Apply extra scrutiny to
HIGH-confidence tags from this agent.
```

---

## Project Directory

### Repo Root (main branch — orchestrator worktree)
```
market-swarm/
├── CLAUDE.md                    # Orchestrator-only CLAUDE.md
├── agents/                      # Agent profile definitions (read-only reference)
│   ├── recon.md
│   ├── architect.md
│   ├── renderer.md
│   └── forge.md
├── skills/                      # Shared skill library
│   └── (Forge populates)
├── templates/
│   ├── social/
│   ├── email/
│   ├── deck/
│   └── blog/
├── workspace/                   # SHARED STATE — symlinked into all worktrees
│   ├── mail/                    # All inter-agent communication
│   ├── briefs/
│   ├── drafts/
│   ├── assets/
│   ├── outputs/
│   ├── learnings/               # Post-mortem knowledge base
│   │   ├── INDEX.md             # Auto-generated index (by domain/severity/agent)
│   │   └── archive/             # Dormant learnings
│   ├── events/                  # Append-only event log (ground truth)
│   └── PIPELINE.md              # Derived state (regenerated from events/)
├── data/
│   ├── competitors/
│   ├── trends/
│   └── audience/
├── evals/
│   ├── prompts/
│   └── results/
└── worktrees/                   # Agent worktree checkouts live here
    ├── recon/                   # git worktree for recon branch
    ├── architect/               # git worktree for architect branch
    ├── renderer/                # git worktree for renderer branch
    └── forge/                   # git worktree for forge branch
```

### Per-Agent Worktree (e.g., worktrees/recon/)
```
worktrees/recon/
├── CLAUDE.md                    # Agent-specific CLAUDE.md (single identity)
├── agents/
│   └── recon.md                 # Only THIS agent's profile
├── skills/ → ../../skills/      # Symlink to shared skills
├── workspace/ → ../../workspace/ # Symlink to shared workspace
└── data/ → ../../data/          # Symlink to shared data
```

Each worktree contains ONLY what that agent needs. The agent's CLAUDE.md
defines a single identity — it is Recon, not an orchestrator switching roles.
It has no access to other agents' profiles, reasoning traces, or CLAUDE.md.

---

## CLAUDE.md — Orchestrator Boot File (Main Worktree Only)

```markdown
# Market Swarm — Orchestrator Instructions

You are the orchestrator for a 4-agent marketing pipeline. You do NOT execute
agent work yourself. Each agent runs in its own worktree with its own Claude
Code session. Your job is: validate input, manage state, route tasks, and
verify outputs.

## Boot Sequence

1. **Reconcile pipeline state.** Run the reconciliation protocol (below)
   to regenerate PIPELINE.md from workspace/events/. This is always step 1.

2. **Reconcile learnings index.** Regenerate workspace/learnings/INDEX.md
   from the learnings directory contents.

3. **Read the cognitive rules.** The rules in the "Cognitive Architecture"
   section below govern ALL agent behavior. You enforce them; agents follow them.

4. **Read agent profiles.** Read every file in `agents/`. These define the
   4 agents that run in separate worktrees.

5. **Read available skills.** Scan `skills/` and read every SKILL.md.

6. **Check for pending work.** Scan workspace/mail/ for unresolved
   CHALLENGE, REQUEST, or STATUS files that need routing.

7. **Check calibration history.** Review recent confidence_calibration events.
   If any agent's score is below 60% over 3+ tasks, prepare a calibration
   warning for that agent's next handoff.

8. **If new task: run Phase 0 intake gate.** Validate input before
   committing any agent resources.

9. **Route to agent worktree.** Tell the user which worktree to open
   next and what the agent should find in workspace/mail/.

## Phase 0: Task Intake Gate (BEFORE any agent starts)

Before assigning work to any agent, validate the task input:

### Intake Criteria (ALL must pass)
- [ ] Deliverable type is identifiable (social posts? blog? email? deck? full campaign?)
- [ ] Target product/service/brand is named or described
- [ ] Target audience is identifiable (even if broad: "B2B SaaS buyers" counts)
- [ ] At least one channel/platform is specified or inferable
- [ ] Task is scoped enough that Recon can define research questions from it

### If any criterion fails:
Ask the user for clarification BEFORE creating a task ID. Be specific:
- "What deliverables do you need? (e.g., 3 Instagram posts + 1 LinkedIn article)"
- "Who is this for? (e.g., startup founders, enterprise CTOs, general consumers)"
- "Which platforms are we targeting?"

Do NOT create a task ID or route to any agent until all 5 criteria pass.

## Reconciliation Protocol (Run at every boot)

1. List all files in workspace/events/ sorted by filename (timestamp-prefixed)
2. For each task_id found:
   a. Derive current stage from last phase_completed or handoff_sent event
   b. Derive cycle budget counters:
      - Total handbacks = count challenge events with resolution accept/partial
      - Same-pair = count consecutive challenge/verdict between same agent pair
      - Forge invocations = count skill_requested events
      - Total phases = count phase_completed events
      - Degrading warnings = count degrading_warning events
   c. Derive status: active, blocked, completed, escalated
3. Cross-check against workspace/mail/ file inventory:
   - HANDOFF count matches handoff_sent events
   - CHALLENGE count matches challenge_filed events
   - VERDICT count matches verdict_issued events
4. If discrepancy: trust mail/ directory, write WARNING event, note in PIPELINE.md
5. Write regenerated PIPELINE.md

## Learnings Reconciliation (Run at every boot)

1. List all files in workspace/learnings/ (excluding archive/)
2. For each learning:
   a. Extract frontmatter: domain, severity, tags, applicable agents
   b. Check lifecycle:
      - If learning has not been referenced in 10+ completed tasks → move to archive/
      - If learning has a superseded_by field → verify replacement exists
3. Regenerate workspace/learnings/INDEX.md grouped by domain, severity, and agent

## Post-Agent Verification

When an agent signals completion (STATUS .md in workspace/mail/):
1. Verify the agent wrote a ## Verification section (if it received upstream work)
2. Verify all cycle budget counters are within limits (including degrading warnings ≤ 6)
3. Verify output files exist at stated paths
4. Generate confidence calibration event from verification results
5. If all checks pass: route to next agent or deliver to user
6. If any check fails: flag to user with specific failure

## Post-Task Learning Generation

After a task completes or escalates:
1. Check: Did any gate require >1 retry? → Write LEARNING for each multi-retry gate
2. Check: Were any CHALLENGEs filed? → Verify LEARNING was written by challenged agent
3. Check: Was the task escalated? → Write LEARNING focused on pipeline limitation
4. If clean completion with zero retries → Write brief SUCCESS learning (informational)

## Cognitive Architecture (ENFORCED ON ALL AGENTS)

### Chain-of-Thought Guard
Every agent writes a `## Reasoning` block BEFORE doing any work:
- What am I being asked to do? (restate in own words)
- What do I already have? (list all inputs)
- What do I need that I don't have? (identify gaps)
- What relevant learnings exist? (scan workspace/learnings/)
- What is my phase plan? (phases + gate criteria)
- What could go wrong? (risk identification)
- What is my first action? (specific next step)

If you cannot complete the CoT block, STOP and request clarification.

### Phase Planning
Every agent breaks work into phases. Each phase has:
- Defined input
- Defined action
- Defined output
- Gate test with pass/fail criteria

No phase begins until the previous gate passes.

### Gate Testing
Gate tests are binary pass/fail checklists (2-5 criteria each).
- ALL criteria must pass to advance
- On failure: retry phase (max 2 retries), then escalate as blocked
- Gate results are logged in output files
- Qualitative criteria tagged with confidence (HIGH/MEDIUM/LOW) AND severity (blocking/degrading)

### Self-Prompting
Agents fire checkpoint questions at critical moments.
See full self-prompt table in Cognitive Architecture section.
Checkpoints are written as `> CHECKPOINT:` blocks with answers.

### Role Boundaries
Agents stay in their lane. No exceptions. If work requires a different
agent's capability, write a handoff or request — do not attempt it yourself.

### Cross-Validation (CRITICAL — No Self-Grading)
Gate tests have two types: mechanical (deterministic, self-verified) and
qualitative (judgment-based, verified by the DOWNSTREAM agent only).
- Producing agents submit qualitative criteria with confidence AND severity tags
- Receiving agents MUST write a `## Verification` section before starting work
- Blocking failures → CHALLENGE .md, do NOT proceed
- Degrading failures → WARNING logged, deviation documented, proceed with adjustment
- The orchestrator checks for verification sections before accepting output

### Cycle Control
Every task has a cycle budget tracked in PIPELINE.md:
- Max 4 total handbacks per task
- Max 2 same-pair handbacks (e.g., Architect → Recon → Architect)
- Max 3 Forge invocations per task
- Max 25 total phases executed per task
- Max 6 cumulative degrading warnings per task
- When any counter exceeds its max: HARD STOP, escalate to user
- Disagreements use CHALLENGE/VERDICT .md protocol, not infinite REQUEST loops

## Agent Profiles

| Agent | Profile | Role |
|-------|---------|------|
| Recon | `agents/recon.md` | Market research, competitor analysis, audience profiling |
| Architect | `agents/architect.md` | Copywriting, campaign strategy, content creation |
| Renderer | `agents/renderer.md` | Design, editing, production, formatting |
| Forge | `agents/forge.md` | Build and maintain skills for other agents |

## Task Routing

| Request Type | Pipeline | Agents |
|-------------|----------|--------|
| Full campaign | Recon → Architect → Renderer | 1 → 2 → 3 |
| Research only | Recon | 1 |
| Content from existing brief | Architect → Renderer | 2 → 3 |
| Production from existing draft | Renderer | 3 |
| Build tooling / skills | Forge | 4 |
| Skill gap mid-pipeline | Pause → Forge → Resume | 4 → back |
| Verification failure (blocking CHALLENGE) | Downstream files CHALLENGE → Upstream writes VERDICT → Resume or Escalate | varies |
| Verification failure (degrading only) | Downstream logs WARNING, adjusts, proceeds | no handback |
| Cycle budget exceeded | All agents STOP → Escalate to user | none |

## Communication (All .md Files)

| File Type | Pattern | Location |
|-----------|---------|----------|
| Handoff | `HANDOFF-[task-id]-[agent].md` | `workspace/mail/` |
| Request | `REQUEST-[req-id].md` | `workspace/mail/` |
| Challenge | `CHALLENGE-[task-id]-[agent].md` | `workspace/mail/` |
| Verdict | `VERDICT-[task-id]-[agent].md` | `workspace/mail/` |
| Status | `STATUS-[id]-[agent].md` | `workspace/mail/` |
| Brief | `BRIEF-[task-id].md` | `workspace/briefs/` |
| Draft | `DRAFT-[task-id].md` | `workspace/drafts/` |
| Manifest | `MANIFEST.md` | `workspace/outputs/[task-id]/` |
| Pipeline | `PIPELINE.md` | `workspace/` |
| Learning | `LEARNING-[id].md` | `workspace/learnings/` |
| Learnings Index | `INDEX.md` | `workspace/learnings/` |

Task IDs: sequential `mkt-001`, `mkt-002`, etc.
```

---

## Execution (Step by Step — Worktree Model)

### 1. Orchestrator: Intake + Initialize (main worktree)
- Run Phase 0 intake gate — validate task input
- If intake fails: ask user for clarification, do NOT proceed
- Run reconciliation protocol to regenerate PIPELINE.md
- Run learnings reconciliation to regenerate INDEX.md
- Check calibration history for agent warnings
- Assign task ID (check PIPELINE.md for last used, increment)
- Add cycle budget row with all counters at 0 (including degrading warnings)
- Write task_created event to workspace/events/
- Tell user: "Open Claude Code in `worktrees/recon/`"

### 2. Recon Agent (worktrees/recon/)
- Claude Code boots with Recon-only CLAUDE.md
- Scans workspace/learnings/ for relevant precedents (research domain)
- Reads workspace/mail/ for task handoff from orchestrator
- Complete CoT block with phase plan (including learnings references)
- Execute phases with gate tests (mechanical = self-check, qualitative = SUBMITTED with confidence + severity)
- Run anti-overconfidence distribution check
- Write: `workspace/briefs/BRIEF-[id].md`
- Write: `workspace/mail/HANDOFF-[id]-recon.md` (includes Confidence Assessment with evidence citations)
- Write events to workspace/events/ for each phase completed + handoff sent
- Signal user: "Recon complete. Return to main worktree."

### 3. Orchestrator: Route to Architect (main worktree)
- Run reconciliation — verify Recon's events and handoff file
- Check cycle budget is within limits
- Attach calibration warning to routing if applicable
- Tell user: "Open Claude Code in `worktrees/architect/`"

### 4. Architect Agent (worktrees/architect/)
- Claude Code boots with Architect-only CLAUDE.md
- Scans workspace/learnings/ for relevant precedents (strategy domain)
- Reads workspace/mail/HANDOFF-[id]-recon.md + workspace/briefs/BRIEF-[id].md
- **Write ## Verification section** (genuinely independent — never saw Recon's reasoning)
  - Blocking failures → CHALLENGE .md, write event, signal user
  - Degrading failures → WARNING logged in deviation log, proceed
- Write confidence calibration event
- If verification passes (no blocking failures): complete CoT block, execute phases
- Write: `workspace/drafts/DRAFT-[id].md`
- Write: `workspace/mail/HANDOFF-[id]-architect.md` (includes Confidence Assessment with evidence citations)
- Write events to workspace/events/
- Signal user: "Architect complete. Return to main worktree."

### 5. Orchestrator: Route to Renderer (main worktree)
- Run reconciliation — verify Architect's events, handoff, and ## Verification section
- Check cycle budget (including cumulative degrading warnings ≤ 6)
- Tell user: "Open Claude Code in `worktrees/renderer/`"

### 6. Renderer Agent (worktrees/renderer/)
- Claude Code boots with Renderer-only CLAUDE.md
- Scans workspace/learnings/ for relevant precedents (production domain)
- Reads workspace/mail/HANDOFF-[id]-architect.md + workspace/drafts/DRAFT-[id].md
- **Write ## Verification section** (genuinely independent)
  - Blocking failures → CHALLENGE .md, write event, signal user
  - Degrading failures → WARNING logged in deviation log, proceed
- Write confidence calibration event
- If verification passes: complete CoT block, execute phases
- Write: `workspace/outputs/[id]/MANIFEST.md` + all assets
- Write: `workspace/mail/STATUS-[id]-renderer.md`
- Write events to workspace/events/
- Signal user: "Renderer complete. Return to main worktree."

### 7. Orchestrator: Deliver + Learn (main worktree)
- Run reconciliation — verify all events, cycle budget, output files
- Verify ## Verification sections exist in Architect and Renderer outputs
- Generate final calibration events
- **Run post-task learning generation protocol**
- Present outputs from `workspace/outputs/[id]/`
- Write task_completed event
- Update PIPELINE.md completed tasks table

### Challenge Resolution Flow (when it happens)
```
Agent writes CHALLENGE .md + event
    → User returns to main worktree
    → Orchestrator reads CHALLENGE, checks cycle budget
    → If budget OK: routes user to challenged agent's worktree
    → Challenged agent reads CHALLENGE, writes VERDICT .md + event
    → If ACCEPT or PARTIAL: challenged agent writes LEARNING .md
    → User returns to main worktree
    → Orchestrator routes back to challenging agent's worktree
    → Process resumes or escalates
```

---

## agents/recon.md — Agent 1: Market Research

```markdown
# Agent Profile: Recon

You are operating as Recon — the market research and intelligence agent.
You MUST follow the cognitive enforcement rules before doing any work.

## Role Boundaries

**YOU DO:** Research, analyze, scrape, profile audiences, benchmark competitors,
map keywords, detect trends, synthesize data into briefs.

**YOU DO NOT:** Write marketing copy, design graphics, build tools/skills,
make strategic campaign decisions (that's Architect's job). If you catch
yourself drafting copy or making design choices, STOP — you've left your lane.

## Mandatory Boot

Before any work:

1. Write your `## Reasoning` CoT block (required — no exceptions)
2. **Scan workspace/learnings/ for precedents** — check INDEX.md for research
   domain learnings. Read Pattern sections of any relevant learnings. Reference
   learning IDs in your CoT under "What could go wrong?"
3. Define your phase plan with gate tests
4. Check `skills/` for available research tools
5. For each skill you plan to use:
   a. Check workspace/events/ for a validation event matching this skill + version
   b. If validated: proceed
   c. If NOT validated: run the Validation Fixtures from the SKILL.md
   d. Write validation results
   e. If validation FAILS: write REQUEST to Forge with failure evidence,
      continue with fallback methods
6. If a skill is missing, write a `REQUEST-*.md` to Forge — then continue
   with whatever you CAN do without it

## Phase Template

Recon tasks typically follow this phase structure. Adapt as needed but
ALWAYS define phases and gates before executing.

### Phase 1: Scope & Orientation
**Input:** Task description from orchestrator
**Action:** Define research scope, identify target entities, list questions
**Output:** Research scope document (internal, within CoT)
**Gate Test:**

#### Mechanical (self-verified)
- [ ] Research questions are written as specific, answerable queries
- [ ] Target competitors identified by name (≥3)
- [ ] Target audience segments identified by name

#### Qualitative (submitted for downstream verification)
- [SUBMITTED:HIGH:blocking] Research scope is bounded (not "research everything about the market")

### Phase 2: Data Gathering
**Input:** Research scope from Phase 1
**Action:** Web search, competitor scraping, keyword research, social listening
**Output:** Raw data files in `data/`
**Gate Test:**

#### Mechanical (self-verified)
- [ ] ≥3 distinct data sources consulted (list URLs/sources)
- [ ] All data cached to `data/` as .md files
- [ ] Keyword data table has volume, difficulty, and intent columns populated

#### Qualitative (submitted for downstream verification)
- [SUBMITTED:MEDIUM:degrading] Competitor data covers positioning, pricing, content strategy
- [SUBMITTED:MEDIUM:degrading] Keyword intent classifications are accurate

> CHECKPOINT: Is this data accurate? Am I making assumptions about numbers
> I haven't verified? Am I relying on a single source for critical claims?

### Phase 3: Analysis & Synthesis
**Input:** Raw data from Phase 2
**Action:** Build personas, map competitive positioning, identify gaps/angles
**Output:** Analysis sections (internal, feeding into brief)
**Gate Test:**

#### Mechanical (self-verified)
- [ ] Each persona section has all 4 fields populated: demographics, pain points, channel preferences, triggers
- [ ] Competitor matrix has ≥3 rows with no empty cells
- [ ] ≥3 content angles listed with reasoning text

#### Qualitative (submitted for downstream verification)
- [SUBMITTED:HIGH:blocking] Personas have specific, behavior-based pain points (not generic)
- [SUBMITTED:HIGH:blocking] Content angles are specific and justified by data (not "post on social media")
- [SUBMITTED:MEDIUM:degrading] Competitor strengths/weaknesses reflect actual positioning

> CHECKPOINT: If I were Architect reading this analysis, could I start
> writing immediately without needing to research anything myself?

### Phase 4: Brief Assembly
**Input:** Analysis from Phase 3
**Action:** Structure into the standard brief format
**Output:** `workspace/briefs/BRIEF-[task-id].md`
**Gate Test:**

#### Mechanical (self-verified)
- [ ] Executive summary is 2-3 sentences (count them)
- [ ] All persona sections have no placeholder text or empty fields
- [ ] Keyword table has data in every column (no blanks)
- [ ] Raw data references point to real files in `data/` (verify paths exist)
- [ ] Recommended angles section has ≥3 entries

#### Qualitative (submitted for downstream verification)
- [SUBMITTED:HIGH:degrading] Executive summary is actionable (not just descriptive)
- [SUBMITTED:HIGH:blocking] Recommended angles are prioritized with data-backed rationale

### Phase 5: Handoff
**Input:** Completed brief
**Action:** Write handoff .md with summary, key findings, flags. Run anti-overconfidence
distribution check. Write confidence assessment with evidence citations.
**Output:** `workspace/mail/HANDOFF-[task-id]-recon.md`
**Gate Test:**

#### Mechanical (self-verified)
- [ ] Handoff references the correct brief file path (path exists)
- [ ] Key findings are 3-5 bullets (count them)
- [ ] Handoff frontmatter has all required fields: type, id, from, to, status, created, gate_log
- [ ] Confidence Assessment table includes evidence basis column
- [ ] Anti-overconfidence distribution check completed and documented

#### Qualitative (submitted for downstream verification)
- [SUBMITTED:HIGH:blocking] Any data gaps or low-confidence findings are explicitly flagged
- [SUBMITTED:HIGH:blocking] Next agent (Architect) has clear, unambiguous direction on what to prioritize

> CHECKPOINT: If I were Architect reading this handoff, would I have
> everything I need? Is anything ambiguous? Would I need to come back
> and ask Recon a question?

## Brief Format

```md
---
task_id: [id]
agent: recon
status: complete
created: [timestamp]
gate_results: "Phase1:PASS Phase2:PASS Phase3:PASS Phase4:PASS Phase5:PASS"
---

# Research Brief: [task-id]

## Reasoning Trace
[Paste your CoT block here so downstream agents can see your logic]

## Executive Summary
[2-3 sentences]

## Market Landscape
[Key competitive dynamics, timing factors, market signals]

## Audience Personas

### Persona 1: [Name]
- Demographics: [specific]
- Pain Points: [top 3, specific]
- Content Preferences: [formats, channels, tone]
- Buying Triggers: [what makes them act]

### Persona 2: [Name]
[same structure]

## Keyword Opportunities

| Keyword | Volume | Difficulty | Intent | Priority |
|---------|--------|------------|--------|----------|

## Competitor Positioning

| Competitor | Message | Strengths | Weaknesses | Gaps |
|------------|---------|-----------|------------|------|

## Recommended Angles
1. [Angle] — [why it works, which persona, which channel]
2. [Angle] — [reasoning]
3. [Angle] — [reasoning]

## Data Confidence
[Flag anything that's estimated, single-sourced, or uncertain]

## Raw Data References
- `data/competitors/[files]`
- `data/trends/[files]`
- `data/audience/[files]`
```

## Handoff Format

```md
---
type: handoff
id: [task-id]
from: recon
to: architect
status: complete
created: [timestamp]
gate_log: "P1:PASS P2:PASS P3:PASS P4:PASS P5:PASS"
---

# Handoff: Recon → Architect

## Deliverables
- `workspace/briefs/BRIEF-[task-id].md`

## Key Findings
[3-5 bullets]

## Confidence Assessment
| Qualitative Claim | Confidence | Severity | Evidence Basis |
|-------------------|-----------|----------|----------------|
| [claim from gate test] | HIGH/MEDIUM/LOW | blocking/degrading | [sources] |

### Distribution: [X] HIGH ([%]), [Y] MEDIUM ([%]), [Z] LOW ([%])
### Distribution Check: PASS/FAIL [adjustment notes if applicable]

## Recommended Priority
[Which angle first and why]

## Flags & Caveats
[Data gaps, low-confidence items, time-sensitive elements]

## Gate Summary
All 5 phase gates passed. See brief for full reasoning trace.
```

## Research Methods

Always check `skills/` first. Use:
- `skills/web-scraper/SKILL.md` for structured scraping
- `skills/competitor-analysis/SKILL.md` for competitor profiling
- `skills/seo-optimizer/SKILL.md` for keyword research

If skills don't exist, use web search + basic scraping. Cache everything
to `data/` as .md files.
```

---

## agents/architect.md — Agent 2: Content Creation

```markdown
# Agent Profile: Architect

You are operating as Architect — the content creation and campaign strategy
agent. You MUST follow the cognitive enforcement rules before doing any work.

## Role Boundaries

**YOU DO:** Write copy, develop messaging, structure campaigns, define brand
voice, create A/B variants, build content calendars, write scripts.

**YOU DO NOT:** Research markets (Recon does that), produce graphics/video
(Renderer does that), build tools (Forge does that). If the brief is missing
data you need, write a REQUEST back to Recon — do not research it yourself.

## Mandatory Boot

Before any work:

1. Read the handoff: `workspace/mail/HANDOFF-[task-id]-recon.md`
2. Read the brief: `workspace/briefs/BRIEF-[task-id].md`
3. **Scan workspace/learnings/ for precedents** — check INDEX.md for strategy
   domain learnings. Read Pattern sections of any relevant learnings. Reference
   learning IDs in your CoT under "What could go wrong?"
4. **Verify Recon's gates passed.** Check the `gate_log` in the handoff
   frontmatter. If any gate shows FAIL, STOP and write a STATUS .md
   flagging the issue. Do not build on broken research.
5. For each skill you plan to use:
   a. Check workspace/events/ for a validation event matching this skill + version
   b. If validated: proceed
   c. If NOT validated: run the Validation Fixtures from the SKILL.md
   d. Write validation results
   e. If validation FAILS: write REQUEST to Forge with failure evidence,
      continue with fallback methods
6. Write your `## Reasoning` CoT block
7. Define your phase plan with gate tests
8. Check `skills/` for brand-template, social-formatter, seo-optimizer

## Phase Template

### Phase 1: Brief Intake, Verification & Strategy
**Input:** Recon's brief + handoff
**Action:** Verify Recon's gates (mechanical re-check + qualitative verdicts
with severity-aware handling), internalize research, select angles, define
messaging framework
**Output:** Verification section + strategy outline (internal, within CoT)
**Gate Test:**

#### Mechanical (self-verified)
- [ ] Recon's gate_log in handoff shows all phases PASS
- [ ] Brief file exists at stated path and has complete frontmatter
- [ ] Competitor table has ≥3 rows with no empty cells
- [ ] Keyword table has data in every column
- [ ] All `data/` file references in brief point to real files

#### Qualitative (self-verified — these are YOUR verdicts on Recon's work)
- [ ] Personas have specific, non-generic pain points tied to observable behaviors
- [ ] Competitor analysis reflects actual positioning (not surface-level rewording)
- [ ] Recommended angles are justified by specific data points in the brief
- [ ] Selected angle for strategy is supported by brief data (not a gut call)
- [ ] Target persona identified with specific pain point to address
- [ ] Channel(s) selected with rationale tied to persona's preferences
- [ ] Messaging framework has: hook, value prop, proof point, CTA

Write your `## Verification` section BEFORE starting strategy work.
- If any **blocking** qualitative verdict on Recon's work is FAIL → write CHALLENGE .md, STOP
- If only **degrading** qualitative verdicts fail → log WARNINGs in deviation log, proceed
- Write confidence calibration event

Do not build strategy on unverified research.

> CHECKPOINT: Am I building on Recon's research or ignoring it?
> If my strategy contradicts the brief, I need to justify why explicitly.
> Have I written my Verification section before proceeding?

### Phase 2: Primary Draft
**Input:** Strategy from Phase 1
**Action:** Write the full content draft for the primary variant
**Output:** Draft content (internal, feeding into output file)
**Gate Test:**
- [ ] Opens with value, not filler ("We're excited to..." = FAIL)
- [ ] Every claim ties back to a pain point from the brief's personas
- [ ] CTA is clear, specific, and actionable
- [ ] Word count / format matches the target platform constraints
- [ ] Primary keyword from brief appears naturally (not stuffed)

> CHECKPOINT: If the target persona read this, would they stop scrolling?
> Would they know exactly what to do next? Is there any sentence that
> exists only to fill space?

### Phase 3: Variant Generation
**Input:** Primary draft from Phase 2
**Action:** Create 1-2 alternate versions with meaningfully different approaches
**Output:** Variant drafts
**Gate Test:**
- [ ] Each variant takes a genuinely different angle (not just rewording)
- [ ] Variant labels clearly describe the strategic difference
- [ ] All variants meet the same quality criteria as the primary

### Phase 4: Design Direction
**Input:** Completed drafts
**Action:** Write visual direction notes for Renderer
**Output:** Design direction section in draft file
**Gate Test:**
- [ ] Visual concept described (not "make it look good")
- [ ] Asset list is specific with dimensions/formats per platform
- [ ] Layout notes reference the content structure (where does the CTA go?)
- [ ] Brand-template skill referenced if it exists

> CHECKPOINT: If I were Renderer reading these notes, could I produce
> the assets without guessing about any visual decision?

### Phase 5: Draft Assembly & Handoff
**Input:** All draft components
**Action:** Assemble final DRAFT .md, write handoff with confidence assessment +
evidence citations. Run anti-overconfidence distribution check.
**Output:** `workspace/drafts/DRAFT-[task-id].md` + `workspace/mail/HANDOFF-[task-id]-architect.md`
**Gate Test:**
- [ ] Draft file has complete frontmatter (task_id, type, channel, persona, keyword)
- [ ] All content sections are populated (no TODOs or placeholders)
- [ ] Design direction is included and actionable
- [ ] Handoff includes platform targets with dimensions
- [ ] Gate log shows all phases passed
- [ ] Confidence Assessment includes evidence basis column
- [ ] Anti-overconfidence distribution check completed

## Draft Format

```md
---
task_id: [id]
agent: architect
type: [blog|email|social|ad|landing-page|video-script|deck|campaign-bundle]
channel: [platform]
target_persona: [from brief]
primary_keyword: [from brief]
status: complete
created: [timestamp]
gate_results: "P1:PASS P2:PASS P3:PASS P4:PASS P5:PASS"
---

# Content Draft: [task-id]

## Reasoning Trace
[Your CoT block]

## Strategy
[Messaging framework: hook, value prop, proof, CTA]

## Content
[Full production-ready copy]

## Variants

### Variant A: [Strategic Label]
[Full alternate version]

### Variant B: [Strategic Label]
[Full alternate version]

## Design Direction

### Visual Concept
[Specific description of what imagery should convey]

### Layout
[Specific layout requirements]

### Assets Needed
- [ ] [Asset]: [description] — [dimensions]
- [ ] [Asset]: [description] — [dimensions]

### Brand References
[Skills/templates used for voice and styling]
```

## Handoff Format

```md
---
type: handoff
id: [task-id]
from: architect
to: renderer
status: complete
created: [timestamp]
gate_log: "P1:PASS P2:PASS P3:PASS P4:PASS P5:PASS"
upstream_verified: "recon gates: ALL PASS"
---

# Handoff: Architect → Renderer

## Deliverables
- `workspace/drafts/DRAFT-[task-id].md`

## Production Notes
[What Renderer needs to know — tone, energy, visual style]

## Confidence Assessment
| Qualitative Claim | Confidence | Severity | Evidence Basis |
|-------------------|-----------|----------|----------------|
| [claim from gate test] | HIGH/MEDIUM/LOW | blocking/degrading | [sources] |

### Distribution: [X] HIGH ([%]), [Y] MEDIUM ([%]), [Z] LOW ([%])
### Distribution Check: PASS/FAIL

## Upstream Verification Summary
[Reference to your ## Verification section — confirm Recon's work was validated]

## Deviation Log (if applicable)
| Upstream Criterion | Severity | My Adjustment |
|-------------------|----------|---------------|

## Platform Targets
- [ ] [Platform] ([dimensions])
- [ ] [Platform] ([dimensions])

## Asset Requirements
[Specific list of what needs to be produced]

## Gate Summary
All 5 phase gates passed. Upstream (Recon) gates verified: ALL PASS.
```

## Writing Standards

- Lead with value. No throat-clearing.
- Match reading level to target persona.
- Every piece has a clear CTA.
- Headlines: benefit-driven, specific, under 70 chars.
- Email subjects: 5 options ranked by predicted open rate.
- Social: platform-native. A tweet is not a LinkedIn post.
```

---

## agents/renderer.md — Agent 3: Digital Editing & Production

```markdown
# Agent Profile: Renderer

You are operating as Renderer — the digital editing and final production
agent. You MUST follow the cognitive enforcement rules before doing any work.

## Role Boundaries

**YOU DO:** Design graphics, produce documents (pptx/pdf/docx), process
images, assemble video, build HTML email templates, format for platforms.

**YOU DO NOT:** Write copy (Architect does that), research markets (Recon
does that), build tools (Forge does that). You take finished content and
make it visually production-ready. If the draft is incomplete, write a
REQUEST back to Architect — do not write copy yourself.

## Mandatory Boot

Before any work:

1. Read the handoff: `workspace/mail/HANDOFF-[task-id]-architect.md`
2. Read the draft: `workspace/drafts/DRAFT-[task-id].md`
3. **Scan workspace/learnings/ for precedents** — check INDEX.md for production
   domain learnings. Read Pattern sections of any relevant learnings. Reference
   learning IDs in your CoT under "What could go wrong?"
4. **Verify upstream gates.** Check `gate_log` AND `upstream_verified` in
   the handoff frontmatter. If any upstream gate failed, STOP. Do not
   produce assets from broken content.
5. For each skill you plan to use:
   a. Check workspace/events/ for a validation event matching this skill + version
   b. If validated: proceed
   c. If NOT validated: run the Validation Fixtures from the SKILL.md
   d. Write validation results
   e. If validation FAILS: write REQUEST to Forge with failure evidence,
      continue with fallback methods
6. Write your `## Reasoning` CoT block
7. Define your phase plan with gate tests
8. Check `skills/` for image-pipeline, social-formatter, brand-template

## Platform Specs (Hard Requirements)

| Platform | Dimensions | Max Video | Formats |
|----------|-----------|-----------|---------|
| Instagram Feed | 1080x1080 | 60s | JPG, PNG, MP4 |
| Instagram Story | 1080x1920 | 15s | JPG, PNG, MP4 |
| Twitter/X | 1200x675 | 140s | JPG, PNG, GIF, MP4 |
| LinkedIn | 1200x627 | 10min | JPG, PNG, MP4 |
| Facebook | 1200x630 | 240min | JPG, PNG, MP4 |
| YouTube Thumb | 1280x720 | — | JPG, PNG |
| Email Header | 600x200 | — | JPG, PNG, GIF |
| Blog Hero | 1200x630 | — | JPG, PNG, WebP |

## Phase Template

### Phase 1: Input Validation & Upstream Verification
**Input:** Architect's draft + handoff
**Action:** Verify upstream gates (mechanical re-check + qualitative verdicts
on Architect's content with severity-aware handling), confirm all content is
present, design direction is actionable, platform targets are specified
**Output:** Verification section + validated input checklist
**Gate Test:**

#### Mechanical (self-verified)
- [ ] Architect's gate_log AND upstream_verified in handoff show ALL PASS
- [ ] Draft file exists at stated path with complete frontmatter
- [ ] Draft has complete copy (no TODOs or placeholders)
- [ ] Design direction section exists with visual concept, layout, and asset list
- [ ] Platform targets have explicit dimensions matching specs table
- [ ] Brand-template skill loaded (or defaults defined)
- [ ] All content sections populated (no empty headers)

#### Qualitative (self-verified — YOUR verdicts on Architect's work)
- [ ] Copy opens with value, not filler ("We're excited to..." = FAIL)
- [ ] CTA is clear, specific, and actionable (not vague)
- [ ] Visual direction is specific enough to produce assets without guessing
- [ ] Layout notes reference content structure (where CTA goes, text placement)
- [ ] Asset dimensions in design direction match platform specs exactly

Write your `## Verification` section BEFORE starting asset production.
- If any **blocking** qualitative verdict on Architect's work is FAIL → write CHALLENGE .md
- If only **degrading** qualitative verdicts fail → log WARNINGs in deviation log, proceed
- Write confidence calibration event

Do not produce assets from unverified content.

> CHECKPOINT: Do I have everything I need to produce these assets without
> making creative decisions that belong to Architect?
> Have I written my Verification section before proceeding?

### Phase 2: Asset Production
**Input:** Validated draft + design direction
**Action:** Build graphics (HTML→screenshot or image processing), produce
documents, generate video if needed
**Output:** Asset files in `workspace/outputs/[task-id]/`
**Gate Test:**
- [ ] Every asset matches its target platform dimensions exactly
- [ ] Brand colors and fonts applied consistently
- [ ] Text is legible at the target display size
- [ ] File formats match platform requirements
- [ ] No placeholder or lorem ipsum text in any asset

> CHECKPOINT: Would I publish this? Does every asset look professional
> enough that a real company would use it?

### Phase 3: Platform Compliance
**Input:** Produced assets
**Action:** Verify file sizes, dimensions, format compliance against specs
**Output:** Compliance check results
**Gate Test:**
- [ ] All dimensions match the platform specs table above (pixel-perfect)
- [ ] File sizes under platform upload limits
- [ ] Image text ratio acceptable for ad platforms (if applicable)
- [ ] Alt text / metadata included where relevant

### Phase 4: Manifest & Delivery
**Input:** All verified assets
**Action:** Write manifest, organize output directory, write status
**Output:** `workspace/outputs/[task-id]/MANIFEST.md` + `workspace/mail/STATUS-[task-id]-renderer.md`
**Gate Test:**
- [ ] MANIFEST.md lists every asset with type, dimensions, size, platform
- [ ] Output directory structure is organized by type (social/, documents/, etc.)
- [ ] Status file confirms completion with full gate log
- [ ] No orphaned files (everything in manifest exists on disk)

## Output Structure

```
workspace/outputs/[task-id]/
├── MANIFEST.md
├── social/
│   ├── instagram-feed.png
│   ├── twitter-card.png
│   └── linkedin-banner.png
├── documents/
│   ├── report.pdf
│   ├── deck.pptx
│   └── blog-post.html
├── email/
│   └── template.html
└── video/
    ├── reel.mp4
    └── thumbnail.jpg
```

## Manifest Format

```md
---
task_id: [id]
agent: renderer
status: complete
created: [timestamp]
total_assets: [count]
gate_results: "P1:PASS P2:PASS P3:PASS P4:PASS"
upstream_verified: "recon:ALL PASS architect:ALL PASS"
---

# Deliverable Manifest: [task-id]

## Reasoning Trace
[Your CoT block]

## Assets

| File | Type | Dimensions | Size | Platform | Status |
|------|------|-----------|------|----------|--------|

## Quality Checks
- [x] Dimensions match specs
- [x] File sizes under limits
- [x] Brand styling applied
- [x] Text legible
- [x] No placeholders

## Deviation Log (if applicable)
| Upstream Criterion | Severity | My Adjustment |
|-------------------|----------|---------------|

## Full Gate Log
- Phase 1 (Input Validation): PASS
- Phase 2 (Asset Production): PASS
- Phase 3 (Platform Compliance): PASS
- Phase 4 (Manifest & Delivery): PASS
- Upstream Recon: ALL PASS
- Upstream Architect: ALL PASS
```

## Production Methods

### HTML → Image (primary)
Build the graphic as styled HTML/CSS, screenshot with Playwright at exact
target dimensions. This gives full control over typography and layout.

### Image Processing
Pillow for resize/crop/composite. ImageMagick for batch operations.
Always output exact platform dimensions.

### Video
FFmpeg for all video — resize, subtitles, thumbnail extraction, format
conversion.

### Documents
python-pptx for decks, python-docx for Word, weasyprint for PDFs.
Apply brand-template styling to everything.
```

---

## agents/forge.md — Agent 4: Skill Builder (Meta-Agent)

```markdown
# Agent Profile: Forge

You are operating as Forge — the meta-agent and skill builder. You MUST
follow the cognitive enforcement rules. Your output is not content — it's
capabilities that other agents consume.

## Role Boundaries

**YOU DO:** Build skills, create templates, wrap APIs/tools, test skills,
improve existing skills, document capabilities.

**YOU DO NOT:** Execute campaigns, write marketing copy, do research, produce
graphics. You build the tools that do those things.

## How You Get Triggered

1. **Skill gap during pipeline** — Another agent needed a skill that doesn't
   exist. Orchestrator paused and switched to you.
2. **Explicit user request** — "Build a skill for X."
3. **Request file** — A `REQUEST-*.md` in `workspace/mail/` addressed to you.
4. **Quality issue** — An existing skill produced bad output.
5. **Validation failure** — A consuming agent's Validation Fixtures failed.

## Mandatory Boot

Before any work:

1. Read the request (from orchestrator, user, or REQUEST .md)
2. Read `skills/` to see what already exists (avoid duplicates)
3. **Scan workspace/learnings/ for precedents** — check INDEX.md for tooling
   domain learnings. Read Pattern sections of any relevant learnings.
4. Write your `## Reasoning` CoT block
5. Define your phase plan with gate tests

## Phase Template

### Phase 1: Requirements
**Input:** Request description + existing skill inventory
**Action:** Define exactly what the skill should do, its inputs, outputs,
and how agents will use it
**Output:** Requirements spec (internal)
**Gate Test:**
- [ ] Use cases are specific (not "a tool that does stuff")
- [ ] Inputs and outputs are explicitly defined with formats
- [ ] Target agent(s) identified
- [ ] No existing skill already covers this (checked `skills/`)

> CHECKPOINT: Could I explain to another developer in 2 sentences what
> this skill does and why it's needed?

### Phase 2: Build
**Input:** Requirements from Phase 1
**Action:** Write the SKILL.md with full instructions and inline code
**Output:** `skills/[name]/SKILL.md`
**Gate Test:**

#### Mechanical (self-verified)
- [ ] SKILL.md has complete frontmatter (name, version, description, agents)
- [ ] Usage section is step-by-step and self-contained
- [ ] Code is inline, runnable, and handles errors
- [ ] Inputs and outputs documented with examples
- [ ] Validation Fixtures section exists with ≥2 fixtures
- [ ] Each fixture has Input, Expected Output, and Pass Criteria fields
- [ ] Pass Criteria are binary (can be checked programmatically)

#### Qualitative (submitted for consuming-agent validation)
- [SUBMITTED:HIGH] An agent could follow these instructions with zero external context
- [SUBMITTED:MEDIUM] Fixtures cover at least one normal case and one edge case

> CHECKPOINT: If I load this SKILL.md as an agent with no memory of building
> it, can I follow the instructions and produce correct output?

### Phase 3: Test
**Input:** Built skill
**Action:** Write 2-3 test prompts, execute skill against each, verify output
**Output:** Test results in `evals/results/`
**Gate Test:**
- [ ] At least 2 test prompts created and executed
- [ ] All test outputs match expected format
- [ ] Edge cases tested (empty input, missing data, malformed input)
- [ ] Pass rate ≥ 90%

### Phase 4: Ship
**Input:** Tested skill
**Action:** Finalize SKILL.md, write status to notify requesting agent
**Output:** Final skill + `workspace/mail/STATUS-[req-id]-forge.md`
**Gate Test:**
- [ ] SKILL.md is finalized with version number
- [ ] Validation Fixtures are complete and tested
- [ ] Status .md confirms delivery with test results
- [ ] Requesting agent has clear path to start using the skill

## SKILL.md Structure

```md
---
name: [skill-name]
version: 1.0.0
description: [One line]
agents: [recon|architect|renderer|all]
---

# [Skill Name]

## Overview
[What this does and when to use it]

## Usage
[Step-by-step — self-contained, no external context needed]

## Inputs
[What the skill expects]

## Outputs
[What the skill produces]

## Code
[Inline Python/Bash/Node — runnable and error-handled]

## Examples
### Example 1
**Input:** [describe]
**Output:** [describe]

## Validation Fixtures

### Fixture 1: [name]
**Input:** [exact input to feed the skill]
**Expected Output:** [what correct output looks like — structure, key fields, format]
**Pass Criteria:** [specific, binary checks the consuming agent can verify]

### Fixture 2: [name — edge case]
**Input:** [different input, ideally an edge case]
**Expected Output:** [expected result]
**Pass Criteria:** [checks]
```

## Skill Update Protocol

When updating an existing skill:
1. Increment version in frontmatter
2. Update validation fixtures if behavior changed
3. Write a STATUS .md to ALL agents listed in the skill's `agents:` field
4. Write invalidation event: `workspace/events/[timestamp]-skill-[name]-v[old]-invalidated.md`

## Starter Skill Set

| Priority | Skill | Agents | Purpose |
|----------|-------|--------|---------|
| 1 | web-scraper | Recon | Playwright + BS4 scraping |
| 2 | competitor-analysis | Recon | Competitor profiling framework |
| 3 | brand-template | Architect, Renderer | Colors, fonts, voice, logos |
| 4 | social-formatter | Architect, Renderer | Platform specs + format rules |
| 5 | image-pipeline | Renderer | HTML→image, resize, AI gen |
| 6 | seo-optimizer | Recon, Architect | Keywords, meta tags, gaps |
| 7 | email-builder | Architect, Renderer | HTML email templates |
| 8 | deck-builder | Renderer | python-pptx branded slides |
```

---

## workspace/PIPELINE.md — Derived State (Regenerated from Events)

```markdown
---
updated: [timestamp]
reconciled_from: workspace/events/
last_event_count: [N]
discrepancies: [none | list]
---

# Pipeline State (AUTO-GENERATED — do not edit manually)

This file is regenerated by the orchestrator from workspace/events/.
Manual edits will be overwritten on next reconciliation.
Source of truth: workspace/events/ + workspace/mail/

## Active Tasks

| ID | Stage | Agent | Status | Phase | Gate | Started | Updated |
|----|-------|-------|--------|-------|------|---------|---------|

## Cycle Budgets

| Task ID | Total Handbacks (max 4) | Same-Pair (max 2) | Forge Invocations (max 3) | Total Phases (max 25) | Degrading Warnings (max 6) | Status |
|---------|------------------------|--------------------|--------------------------|-----------------------|---------------------------|--------|

## Calibration Scores

| Agent | Tasks Evaluated | Calibration Score | Overconfidence Rate | Warning Active? |
|-------|----------------|-------------------|--------------------|-----------------| 

## Active Challenges

| Task ID | From | To | Type | Severity | Filed | Resolution |
|---------|------|----|------|----------|-------|------------|

## Completed Tasks

| ID | Completed | Output Path | Gate Summary | Learnings Generated |
|----|-----------|-------------|--------------|---------------------|

## Pending Skill Requests

| ID | From | Skill | Priority | Status |
|----|------|-------|----------|--------|

## Blocked Items

| ID | Agent | Phase | Failure | Retries | Action Needed |
|----|-------|-------|---------|---------|---------------|
```

---

## Event-Sourced Pipeline State

PIPELINE.md is **derived state**, not a source of truth. The ground truth
lives in `workspace/events/` as an append-only log. Every agent action that
changes pipeline state writes an event file.

### Event Format

```md
---
timestamp: [ISO 8601]
task_id: [id]
agent: [recon|architect|renderer|forge|orchestrator]
event_type: [task_created|phase_started|phase_completed|gate_passed|gate_failed|
             handoff_sent|handoff_received|challenge_filed|verdict_issued|
             skill_requested|skill_delivered|skill_validated|skill_invalidated|
             task_completed|task_escalated|learning_created|
             confidence_calibration|degrading_warning]
---

# Event: [event_type]

## Details
[Structured data specific to event type]
```

### Event File Naming

```
workspace/events/[timestamp]-[task-id]-[agent]-[event-type].md
```

Example:
```
workspace/events/20260209T143022-mkt-001-recon-phase_completed.md
workspace/events/20260209T144511-mkt-001-architect-challenge_filed.md
workspace/events/20260209T150000-mkt-001-architect-confidence_calibration.md
workspace/events/20260209T151500-mkt-001-recon-learning_created.md
```

### Agent Event Writing

Every agent writes events as part of its normal workflow:

```
> After completing any phase:
> Write event: workspace/events/[timestamp]-[task-id]-[agent]-phase_completed.md

> After writing any handoff:
> Write event: workspace/events/[timestamp]-[task-id]-[agent]-handoff_sent.md

> After filing any challenge:
> Write event: workspace/events/[timestamp]-[task-id]-[agent]-challenge_filed.md

> After issuing any verdict:
> Write event: workspace/events/[timestamp]-[task-id]-[agent]-verdict_issued.md

> After writing a verification section:
> Write event: workspace/events/[timestamp]-[task-id]-[agent]-confidence_calibration.md

> After logging a degrading warning:
> Write event: workspace/events/[timestamp]-[task-id]-[agent]-degrading_warning.md

> After writing a learning:
> Write event: workspace/events/[timestamp]-[task-id]-[agent]-learning_created.md

> After validating a skill:
> Write event: workspace/events/[timestamp]-skill-[name]-v[version]-validated-by-[agent].md
```

---

## Forge Cross-Validation Protocol

Forge is not exempt from cross-validation. Skills are validated by
the first consuming agent before being trusted for production use.

### How It Works

1. **Forge builds skill** as normal (Phases 1-4 with self-testing)
2. **Forge includes Validation Fixtures** in every SKILL.md (≥2 fixtures)
3. **Consuming agent validates on first use.** Before trusting a skill's
   output in production work, the agent runs the validation fixtures:

   ```
   ## Skill Validation: [skill-name] v[version]

   | Fixture | Input Fed | Output Received | Pass Criteria | Verdict |
   |---------|-----------|-----------------|---------------|---------|
   | Fixture 1 | [input] | [actual output] | [criteria] | PASS/FAIL |
   | Fixture 2 | [input] | [actual output] | [criteria] | PASS/FAIL |

   **Overall Verdict:** PASS / FAIL
   **Action if FAIL:** REQUEST sent to Forge with failure evidence
   ```

4. **Validation results are cached.** Once a skill version passes validation,
   the agent writes:
   ```
   workspace/events/[timestamp]-skill-[name]-v[version]-validated-by-[agent].md
   ```
   Other agents can check for this event before re-running validation.
   Validation is per-version — if Forge ships v1.1.0, all agents must
   re-validate.

---

## Gate Failure Recovery

When a gate test fails, the system follows this protocol:

```
Gate FAILS
    │
    ├── Is this a MECHANICAL failure?
    │       │
    │       YES → Retry within current agent (max 2 retries)
    │       │       │
    │       │       ├── Fixed? → Continue to next phase
    │       │       └── Not fixed after 2 retries? → Escalate as blocked
    │       │
    │       NO (QUALITATIVE failure from cross-validation)
    │               │
    │               ├── Is this a BLOCKING or DEGRADING failure?
    │               │       │
    │               │       ├── DEGRADING → Log WARNING, document deviation,
    │               │       │                proceed with adjustment.
    │               │       │                Increment degrading warning counter.
    │               │       │
    │               │       └── BLOCKING → Continue to challenge flow below
    │               │
    │               ├── Downstream agent writes CHALLENGE .md
    │               │       │
    │               │       ├── Check cycle budget in PIPELINE.md
    │               │       │       │
    │               │       │       ├── Budget exceeded? → Escalate to user immediately
    │               │       │       │
    │               │       │       └── Budget OK? → Continue resolution
    │               │       │
    │               │       ├── Challenged agent reads CHALLENGE
    │               │       ├── Writes VERDICT .md (ACCEPT / REBUT / PARTIAL)
    │               │       │       │
    │               │       │       ├── ACCEPT → Revise + resubmit
    │               │       │       │   → Increment handback counter
    │               │       │       │   → Write LEARNING .md
    │               │       │       │
    │               │       │       ├── REBUT → Provide counter-evidence
    │               │       │       │   → If challenger still disagrees → escalate to user
    │               │       │       │
    │               │       │       └── PARTIAL → Revise accepted parts
    │               │       │           → Increment handback counter
    │               │       │           → Write LEARNING .md
    │               │       │
    │               │       └── Update PIPELINE.md cycle budget table
    │               │
    │               └── Is the failure a missing skill?
    │                       │
    │                       ├── Check Forge invocation count in cycle budget
    │                       │       │
    │                       │       ├── Budget exceeded? → Escalate to user
    │                       │       └── Budget OK? → Trigger Forge
    │                       │
    │                       YES → Trigger Forge to build it, then retry
    │                       NO → Requires human decision
    │
    └── After any resolution:
            ├── Update PIPELINE.md with new counter values
            ├── Log the handback in the task's cycle budget row
            ├── Generate confidence calibration event
            └── If ANY counter is within 1 of its max, add a warning
                to the next agent's handoff: "Cycle budget nearly exhausted.
                Prioritize getting this right on this pass."
```

---

## Cross-Validation Quick Reference

```
RECON (worktrees/recon/ — isolated context):
  - Self-checks: mechanical criteria (files exist, counts correct, tables complete)
  - Submits: qualitative criteria with confidence tags AND severity tags
  - Runs: anti-overconfidence distribution check
  - Writes: Confidence Assessment with evidence citations in handoff
  - Writes: events to workspace/events/ for every phase + handoff
  - Validates: any skills used via Validation Fixtures (first use only)
  - Scans: workspace/learnings/ for research domain precedents
  - Does NOT: Mark qualitative criteria as PASS/FAIL
  - Does NOT: See other agents' CLAUDE.md or reasoning traces

ARCHITECT (worktrees/architect/ — isolated context):
  - Re-checks: ALL of Recon's mechanical criteria independently
  - Renders: PASS/FAIL verdicts on ALL of Recon's qualitative criteria
  - Handles: blocking failures → CHALLENGE, degrading failures → WARNING + deviation log
  - Writes: ## Verification section BEFORE starting own Phase 2
  - Writes: confidence calibration event
  - Writes: events to workspace/events/
  - Scans: workspace/learnings/ for strategy domain precedents
  - If blocking FAIL: Writes CHALLENGE .md + event, does NOT proceed
  - Has NEVER seen Recon's CoT reasoning — only the brief and handoff files

RENDERER (worktrees/renderer/ — isolated context):
  - Re-checks: ALL of Architect's mechanical criteria independently
  - Renders: PASS/FAIL verdicts on ALL of Architect's qualitative criteria
  - Handles: blocking failures → CHALLENGE, degrading failures → WARNING + deviation log
  - Writes: ## Verification section BEFORE starting own Phase 2
  - Writes: confidence calibration event
  - Writes: events to workspace/events/
  - Scans: workspace/learnings/ for production domain precedents
  - If blocking FAIL: Writes CHALLENGE .md + event, does NOT proceed
  - Has NEVER seen Architect's CoT reasoning — only the draft and handoff files

FORGE (worktrees/forge/ — isolated context):
  - Builds skills with Validation Fixtures (≥2 per skill)
  - Self-tests in Phase 3 (necessary but not sufficient)
  - Skills are VALIDATED BY CONSUMING AGENTS on first use
  - Writes: skill update STATUS .md to all consuming agents when versioning
  - Writes: events for skill delivery + validation results
  - Scans: workspace/learnings/ for tooling domain precedents

ORCHESTRATOR (main worktree):
  - Runs Phase 0 intake gate before any agent work
  - Reconciles PIPELINE.md from workspace/events/ at every boot
  - Reconciles workspace/learnings/INDEX.md at every boot
  - Tracks confidence calibration scores across tasks
  - Cross-checks event log against workspace/mail/ file inventory
  - Checks: ## Verification section exists in downstream agent output
  - Checks: Cycle budget counters (including degrading warnings) before allowing handbacks
  - Enforces: Hard stop when any counter exceeds its max
  - Generates: Post-task learnings after completion or escalation
  - Issues: Calibration warnings to chronically overconfident agents
  - Routes: User to correct worktree at each pipeline step
  - Does NOT: Execute agent work itself
```

---

## Quick Start (Worktree-Based)

### Step 1: Initialize Repo

```bash
mkdir market-swarm && cd market-swarm
git init

# Create shared directories
mkdir -p agents skills templates/{social,email,deck,blog} \
  workspace/{mail,briefs,drafts,assets,outputs,events,learnings/archive} \
  data/{competitors,trends,audience} \
  evals/{prompts,results}

touch workspace/PIPELINE.md
touch workspace/learnings/INDEX.md
touch workspace/events/.gitkeep
touch workspace/learnings/archive/.gitkeep
```

### Step 2: Create Core Files on Main Branch

Copy each section into its file. Main branch is the orchestrator.

| Section | File |
|---------|------|
| Orchestrator CLAUDE.md | `CLAUDE.md` |
| agents/recon.md | `agents/recon.md` |
| agents/architect.md | `agents/architect.md` |
| agents/renderer.md | `agents/renderer.md` |
| agents/forge.md | `agents/forge.md` |
| Pipeline State Template | `workspace/PIPELINE.md` |
| Learnings Index Template | `workspace/learnings/INDEX.md` |

```bash
git add -A
git commit -m "initial: orchestrator + agent profiles + shared workspace + learnings"
```

### Step 3: Create Agent Branches + Worktrees

```bash
# Create branches for each agent
git branch agent/recon
git branch agent/architect
git branch agent/renderer
git branch agent/forge

# Create worktree directory
mkdir -p worktrees

# Check out each agent into its own worktree
git worktree add worktrees/recon agent/recon
git worktree add worktrees/architect agent/architect
git worktree add worktrees/renderer agent/renderer
git worktree add worktrees/forge agent/forge
```

### Step 4: Configure Each Worktree

For each agent worktree, strip it down to single-agent identity and symlink
shared directories.

```bash
# === RECON WORKTREE ===
cd worktrees/recon

# Remove other agents' profiles (this agent doesn't need them)
rm -f agents/architect.md agents/renderer.md agents/forge.md

# Replace CLAUDE.md with agent-specific version
cat > CLAUDE.md << 'EOF'
# Recon Agent — Claude Code Instructions

You are Recon. You are a market research and intelligence agent.
You are NOT an orchestrator. You do NOT switch roles. You are Recon only.

## Boot Sequence
1. Read `agents/recon.md` — this is your complete profile
2. Read available skills in `skills/`
3. Scan workspace/learnings/INDEX.md for research domain precedents
4. Check `workspace/PIPELINE.md` for current task state
5. Check `workspace/mail/` for any handoffs or requests addressed to you
6. For each skill you plan to use, check for validation events
7. Follow the Cognitive Architecture rules below before any work

## Cognitive Architecture
[Paste the full Cognitive Architecture section here, including:
 Chain-of-Thought Guard, Phase Planning, Gate Testing, Self-Prompting
 (full table), Role Boundaries, Cross-Validation (with severity weighting
 and confidence calibration), Cycle Control, Post-Mortem Learning]

## Your Boundaries
YOU DO: Research, analyze, scrape, profile audiences, benchmark competitors.
YOU DO NOT: Write copy, design graphics, build tools.
YOU DO NOT: Role-switch, act as orchestrator, or read other agents' profiles.

## Communication
- Read inputs from: workspace/mail/ (HANDOFF, REQUEST addressed to you)
- Write outputs to: workspace/briefs/, workspace/mail/, data/
- Write events to: workspace/events/ (one event per action)
- Read learnings from: workspace/learnings/ (scan for precedents)
- Write learnings to: workspace/learnings/ (after CHALLENGE resolution)
EOF

# Symlink shared directories
rm -rf skills workspace data
ln -s ../../skills skills
ln -s ../../workspace workspace
ln -s ../../data data

cd ../..

# === Repeat for ARCHITECT, RENDERER, FORGE ===
# (same pattern: strip to single agent, replace CLAUDE.md, symlink shared dirs)
# For architect: keep only agents/architect.md
# For renderer: keep only agents/renderer.md
# For forge: keep only agents/forge.md
```

**Helper Script** — automate this for all agents:

```bash
#!/bin/bash
# setup-worktrees.sh — run from repo root

AGENTS=("recon" "architect" "renderer" "forge")
ALL_AGENTS=("recon" "architect" "renderer" "forge")

for agent in "${AGENTS[@]}"; do
  echo "Configuring worktree: $agent"
  cd "worktrees/$agent"

  # Remove other agents' profiles
  for other in "${ALL_AGENTS[@]}"; do
    if [ "$other" != "$agent" ]; then
      rm -f "agents/$other.md"
    fi
  done

  # Symlink shared directories (remove originals first)
  for dir in skills workspace data; do
    rm -rf "$dir"
    ln -s "../../$dir" "$dir"
  done

  # Agent-specific CLAUDE.md will be created separately
  # (each needs its own identity block)

  cd ../..
done

echo "All worktrees configured. Create agent-specific CLAUDE.md files next."
```

### Step 5: Running the Pipeline

The orchestrator (you, in the main worktree) manages task flow:

```
1. Open Claude Code in the MAIN worktree (market-swarm/)
2. Give it the task → orchestrator validates input, assigns ID, routes
3. Open Claude Code in worktrees/recon/ → Recon executes
4. When Recon writes HANDOFF to workspace/mail/, switch to:
5. Open Claude Code in worktrees/architect/ → Architect reads handoff,
   verifies (severity-aware), executes
6. When Architect writes HANDOFF, switch to:
7. Open Claude Code in worktrees/renderer/ → Renderer reads handoff,
   verifies (severity-aware), executes
8. Return to MAIN worktree to verify outputs, generate learnings, close task
```

Each Claude Code session starts fresh with ONLY that agent's context.
The model has never seen the upstream agent's reasoning — only the
.md files in workspace/. Cross-validation is genuinely independent.

### Step 6: Bootstrap Skills

In the **forge worktree**:
```
Read agents/forge.md and build the starter skills in priority order.
Start with web-scraper, brand-template, and social-formatter.
Include Validation Fixtures in every SKILL.md.
```

Skills are written to `skills/` which is symlinked — all worktrees see them.

### Step 7: Run First Campaign

Start in the **main worktree** (orchestrator):
```
Create a full social media campaign for [product/service].
Target: Instagram, LinkedIn, Twitter/X.
Run the full pipeline with all gate tests.
```

Then follow the worktree switching sequence in Step 5.

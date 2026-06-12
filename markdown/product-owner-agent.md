# Requirement-to-Jira Agent Orchestration Design

This document describes the architecture for an agent system that converts product requirements into enriched, domain-scoped Jira issues using a Product Agent (orchestrator) and multiple Domain Agents.

## Overview

The system automates the path from a written requirement to enriched issues in Jira. A Product Agent decomposes approved design docs into a dependency-aware graph of domain-scoped epics. Domain Agents expand epics into issues, enrich them with domain context, and write them to Jira. A shared Work Ledger and Event Bus give the Product Agent continuous, accurate awareness of work status — including changes made by humans directly in Jira — so it can re-plan, re-prioritize, and unblock downstream work without polling other agents.

Unlike a peer-to-peer agent mesh, this design is deliberately **hierarchical with shared state**. Agents do not coordinate with each other directly; all cross-domain coordination flows through dependency edges in the Work Ledger.

## Architecture Principles

### Hub-and-Spoke Orchestration, Not Mesh

The Product Agent is the single decomposition and planning authority. Domain Agents are stateless workers with a narrow contract: receive an epic, produce enriched issues, emit lifecycle events.

- Domain Agents never message each other directly
- Cross-domain dependencies are edges in the epic DAG, owned by the Product Agent
- Adding a domain means registering one new agent, not N new communication paths

```mermaid
flowchart TD
    PA["Product Agent"]
    DA1["Payments Agent"]
    DA2["Platform Agent"]
    DA3["Data Agent"]
    LEDGER[("Work Ledger<br/>epic DAG")]
    BUS[/"Event Bus<br/>status truth"/]

    PA -->|"A2A task"| DA1
    PA --> DA2
    PA --> DA3
    PA <-->|"plan / reconcile"| LEDGER
    BUS -.->|"events"| PA
```

### Jira Is the Source of Truth for Status

Once issues exist in Jira, humans work on them — dragging, blocking, reassigning. Agent self-reported status diverges from reality the moment a human touches a ticket. Therefore:

- Issue/epic **content and status** live in Jira
- The Work Ledger stores **structure** (the DAG, dependencies, refs) — never mirrored issue bodies
- Status flows back via Jira webhooks, not agent claims
- Agent lifecycle events report _agent task_ progress only ("decomposition complete"), not work status

### Design Docs Are the Input Format

The system consumes written context; output quality is bounded by it:

- The Product Agent decomposes from a **signed design doc**, not a chat transcript
- Each Domain Agent receives a versioned **Context Pack** at dispatch (ADRs, API conventions, naming standards, architecture overviews)
- Teams with stale Context Packs get visibly worse issues — a self-enforcing freshness incentive
- The Product Agent drafts design-doc updates from grill sessions; a human reviews and signs

### A2A as the Agent Contract

Domain Agents are exposed behind the A2A protocol (agent cards for capability discovery, standard task lifecycle: `submitted → working → completed | failed`). This keeps the agent interface stable if domain teams later own and implement their agents on different stacks. The protocol is the contract; the topology remains hub-and-spoke.

## System Components

```mermaid
flowchart TD
    REQ["Raw Requirement"] --> GRILL{"Grill Session<br/>product agent ⇄ human<br/>(checkpoint 1: decomposition)"}
    GRILL --> DOC["Signed Design Doc"]
    DOC --> KNOW["Knowledge Layer<br/>design docs + context packs"]
    DOC --> PA["Product Agent"]

    PA -->|"write epic DAG"| LEDGER[("Work Ledger")]
    LEDGER -->|"eligible epics"| PA
    PA ==>|"eligible epics"| ORCH["Orchestrator<br/>routing · retries · audit"]
    ORCH ==>|"A2A task"| DA["Domain Agents"]
    KNOW -.->|"context pack<br/>pinned on dispatch"| DA

    DA ==>|"issue drafts"| QG{"Quality Gate<br/>checks + confidence threshold<br/>(checkpoint 2: promotion)"}
    QG ==>|"approved"| JA["Jira Adapter"]
    QG -->|"needs review"| HR["Human Review"] --> JA
    QG -->|"rejected + feedback"| ORCH
    JA ==> JIRA["Jira"]
    ENG["Engineers"] <-->|"work tickets"| JIRA

    DA -.->|"task lifecycle events"| BUS[/"Event Bus"/]
    JIRA -.->|"webhooks"| BUS
    BUS -.->|"consume"| PA
    PA -->|"reconcile"| LEDGER
```

| Component       | Responsibility                                                                                           |
| --------------- | -------------------------------------------------------------------------------------------------------- |
| Product Agent   | Grill requirements, decompose into epic DAG, plan against current status, re-plan on change              |
| Orchestrator    | A2A routing, retries, idempotency, dispatch policy, audit — no LLM reasoning in the reliability path     |
| Domain Agent    | Expand one epic into enriched **issue drafts** (AC, estimates, links, components), emit lifecycle events |
| Quality Gate    | Deterministic checks on drafts: schema validation, duplicate detection, AC presence, dependency sanity   |
| Jira Adapter    | Promote approved drafts to Jira; the only component holding Jira write credentials                       |
| Work Ledger     | Epic DAG with cross-domain dependency edges, issue drafts, Jira refs, append-only event log              |
| Event Bus       | Transport for agent lifecycle events and Jira webhook events                                             |
| Knowledge Layer | Signed design docs + per-domain Context Packs (versioned, owned)                                         |
| Observability   | Traces per agent task, draft-quality evals, cost/latency, promotion-rate metrics                         |
| Jira            | System of record for epics, issues, and status                                                           |

## Data Model

### Epic Record

| Field                 | Type     | Description                                                                          |
| --------------------- | -------- | ------------------------------------------------------------------------------------ |
| `epic_id`             | string   | Unique identifier (e.g., `E-0012`)                                                   |
| `requirement_id`      | string   | Source design doc / requirement reference                                            |
| `domain`              | string   | Owning domain (e.g., `payments`, `platform`, `data`)                                 |
| `summary`             | string   | One-line epic summary                                                                |
| `acceptance_criteria` | string[] | Epic-level acceptance criteria                                                       |
| `depends_on`          | string[] | Epic IDs that must complete first (cross-domain allowed)                             |
| `status`              | enum     | `draft`, `dispatched`, `decomposed`, `in_progress`, `blocked`, `done`, `invalidated` |
| `jira_epic_key`       | string   | Jira key once created (e.g., `PAYM-300`)                                             |
| `doc_version`         | string   | Version of the design doc this epic derives from                                     |

```json
{
    "epic_id": "E-0012",
    "requirement_id": "REQ-2026-014",
    "domain": "payments",
    "summary": "Settlement ledger for split payouts",
    "depends_on": ["E-0007"],
    "status": "dispatched",
    "jira_epic_key": "PAYM-300",
    "doc_version": "v3"
}
```

### Issue Draft

Domain Agents never write to Jira directly. They produce drafts — first-class entities with their own lifecycle — and Jira creation is an explicit promotion step.

| Field                   | Type     | Description                                                                  |
| ----------------------- | -------- | ---------------------------------------------------------------------------- |
| `draft_id`              | string   | Unique identifier                                                            |
| `epic_id`               | string   | Parent epic                                                                  |
| `issue_type`            | string   | `story`, `task`, `bug`, `spike`                                              |
| `title` / `description` | string   | Generated content                                                            |
| `acceptance_criteria`   | string[] | Given/when/then, with test hints                                             |
| `labels` / `components` | string[] | Jira metadata                                                                |
| `estimate_points`       | int      | Agent estimate (advisory; see open questions)                                |
| `confidence`            | float    | Agent self-assessed confidence; drives the promotion gate                    |
| `status`                | enum     | `generated`, `validated`, `needs_review`, `approved`, `rejected`, `promoted` |
| `jira_key`              | string   | Set on promotion                                                             |

### Issue Reference

Once promoted, the ledger tracks references only — never mirrored issue content:

| Field            | Type      | Description                                          |
| ---------------- | --------- | ---------------------------------------------------- |
| `epic_id`        | string    | Parent epic                                          |
| `draft_id`       | string    | Originating draft (audit chain)                      |
| `jira_key`       | string    | Jira issue key                                       |
| `status`         | string    | Last known Jira status (cache, refreshed by webhook) |
| `last_synced_at` | timestamp | Last webhook/reconcile update                        |

### Agent Task

Every dispatch is recorded with enough to reproduce it:

| Field                         | Type      | Description                                               |
| ----------------------------- | --------- | --------------------------------------------------------- |
| `task_id`                     | string    | Unique identifier                                         |
| `a2a_task_id`                 | string    | Correlation with the A2A task lifecycle                   |
| `agent_id`                    | string    | Executing Domain Agent (from agent registry / agent card) |
| `epic_id`                     | string    | Epic worked on                                            |
| `doc_version`                 | string    | Design doc version the epic derives from                  |
| `context_pack_version`        | string    | Context Pack version pinned for this run                  |
| `state`                       | enum      | `submitted`, `working`, `completed`, `failed`             |
| `input_hash` / `output_hash`  | string    | Reproducibility and change detection                      |
| `started_at` / `completed_at` | timestamp | Timing                                                    |

`doc_version` + `context_pack_version` + `input_hash` is what makes "why did the agent produce this?" answerable six months later, and what lets eval tooling attribute draft quality to a specific pack version.

### Event Envelope

All events — agent and Jira — share one envelope and are stored append-only:

| Field       | Type      | Description                                                                                       |
| ----------- | --------- | ------------------------------------------------------------------------------------------------- |
| `event_id`  | string    | Unique, monotonic                                                                                 |
| `type`      | string    | e.g., `epic.dispatched`, `agent.task.completed`, `jira.issue.transitioned`, `requirement.changed` |
| `source`    | string    | `product-agent`, `payments-agent`, `jira-webhook`                                                 |
| `entity_id` | string    | Epic ID or Jira key                                                                               |
| `payload`   | object    | Type-specific body                                                                                |
| `ts`        | timestamp | Event time                                                                                        |

Append-only events give replay, audit, and re-derivation of ledger state for free.

### Dependency Edges

Dependencies exist at two levels and must not be conflated:

- **Epic-level** edges `(from_epic, to_epic, kind)` are the planning layer. Everything interesting the Product Agent does — eligibility, unblock detection, change propagation, critical-path estimation — is a traversal over these. They are first-class ledger entities.
- **Issue-level** dependencies live on drafts as execution detail (`from_draft_id`, `to_issue_or_external_ref`, `blocking_reason`) and map to Jira issue links on promotion. The Product Agent does not plan over them.

A model with only issue-level dependencies cannot support the Product Agent's planning role.

## Workflow

### 1. Intake and Checkpoint

1. A raw requirement enters a **grill session**: the Product Agent interrogates the requester — scope, non-goals, cross-domain implications, ambiguities
2. The session output is a drafted design doc; a human edits and **signs** it
3. The signed doc is versioned into the Knowledge Layer

The grill session is the sole human checkpoint before issues appear in Jira.

### 2. Decomposition

1. Product Agent decomposes the signed doc into domain-scoped epics
2. Cross-domain dependencies are made explicit as DAG edges
3. The DAG is written to the Work Ledger; `epic.created` events are emitted

### 3. Dispatch

1. Product Agent queries the ledger for epics whose dependencies are satisfied
2. Eligible epics are handed to the **Orchestrator**, which dispatches A2A tasks — owning routing, retries with backoff, and idempotency on `epic_id + doc_version`
3. The domain Context Pack is injected with the task; its version is recorded on the Agent Task record

### 4. Execution

1. Domain Agent expands the epic into **issue drafts**, written to the ledger — not to Jira
2. Enrichment: acceptance criteria, estimates, links, components, labels — grounded in the Context Pack; each draft carries a confidence score
3. `agent.task.completed` is emitted with draft IDs and input/output hashes

### 5. Quality Gate and Promotion

1. Deterministic checks run on each draft: schema validation, duplicate detection against existing Jira issues, AC presence, dependency sanity
2. Drafts passing checks **and** above the auto-approve confidence threshold are approved automatically; the rest go to human review (PM / EM / tech lead)
3. The **Jira Adapter** — the only principal with Jira write credentials — creates issues for approved drafts and links keys back to the ledger
4. Rejected drafts return to the Orchestrator with reviewer feedback for a targeted re-run

### 6. Feedback and Reconciliation

1. Jira webhooks publish all status transitions (human and agent-caused) to the Event Bus
2. Product Agent consumes events, updates ledger refs, and:
    - dispatches newly unblocked epics
    - flags drift between agent claims and Jira state
    - surfaces blocked critical-path epics to humans

### Requirement Changes Mid-Flight

When a signed design doc is revised:

1. Product Agent re-decomposes against the new doc version
2. New DAG is diffed against the ledger
3. Epics invalidated by the change are marked `invalidated`; affected dispatched work is flagged for human review (the system never silently deletes Jira issues)
4. `requirement.changed` events capture the diff for audit

The append-only event log makes this a re-derivation rather than a forensic exercise. This capability is the strongest argument for shared state over message-passing: in a mesh, this history lives nowhere.

## Write Gating and the Trust Dial

Gated writes are the v1 posture, not the permanent architecture. The promotion gate is a **dial**, not a wall:

1. **v1**: all drafts pass human review before Jira creation (auto-approve threshold effectively 1.0)
2. **Ratchet**: as promotion-rate and human-override metrics accumulate per domain, the threshold is lowered for domains where reviewers consistently approve unchanged
3. **Target**: high-confidence drafts promote automatically; review effort concentrates on low-confidence and novel work

The `confidence` field on drafts and the per-domain override metrics in Observability exist specifically to drive this ratchet. Without stating this explicitly, the v1 gate fossilizes and the system becomes a draft generator with a manual bottleneck forever.

Two human checkpoints remain regardless of threshold: the **grill session** at intake (catches wrong decomposition before any agent work is spent — end-stage review cannot do this) and the **promotion gate** at output (catches bad issues). They guard different failure modes; neither substitutes for the other.

## Status Semantics

| Signal                 | Source        | Trusted for                                  |
| ---------------------- | ------------- | -------------------------------------------- |
| Agent lifecycle events | Domain Agents | Agent task progress (decompose/enrich/write) |
| Jira webhooks          | Jira          | Work status (the only truth)                 |
| Ledger status field    | Derived       | Planning queries; rebuilt from events        |

Drift detection: if an agent reports `completed` but expected Jira keys are absent or in unexpected states after a grace window, the Product Agent raises an alert rather than trusting either side.

## Observability

| Signal                                              | Purpose                                                         |
| --------------------------------------------------- | --------------------------------------------------------------- |
| Traces per Agent Task (correlated on `a2a_task_id`) | Debugging, latency attribution                                  |
| Draft-quality evals keyed on `context_pack_version` | Attribute issue quality to pack versions; drives pack freshness |
| Promotion rate + human-override rate per domain     | The metrics that move the trust dial                            |
| Cost per epic / per domain                          | Budget and model-choice decisions                               |

**Transport note**: v1 may replace the Event Bus with a Jira sync worker writing directly to the ledger. This is acceptable with a single consumer (the Product Agent); revisit when a second consumer appears.

## Security Considerations

### Least Privilege per Agent

Domain Agents hold **no Jira credentials at all** — the draft/promotion split concentrates Jira write access in one auditable principal:

| Principal             | Jira scope                         | Ledger scope                     |
| --------------------- | ---------------------------------- | -------------------------------- |
| Product Agent         | Read-only                          | Read/write epics + DAG           |
| Orchestrator          | n/a                                | Read/write task records          |
| Domain Agent          | None                               | Append drafts + events only      |
| Jira Adapter          | Create/update in approved projects | Read approved drafts, write refs |
| Webhook/sync consumer | Read                               | Append events only               |

### Credentials

- Jira tokens are per-agent service accounts, scoped per project, rotated via admin tooling
- A2A task payloads carry no credentials; Domain Agents hold their own
- Context Packs may contain internal architecture detail — access mirrors domain team membership

### Auditability

Every issue created by an agent is traceable: `jira_key → epic_id → requirement_id → doc_version → grill session`. The event log is the audit trail.

## Comparison: Hub-and-Spoke + Shared State vs. Agent Mesh

| Aspect                      | Hub-and-Spoke + Ledger/Events (this design)  | Full A2A Mesh                             |
| --------------------------- | -------------------------------------------- | ----------------------------------------- |
| Status awareness            | Event stream + Jira webhooks; always current | Agent self-reports; drifts from Jira      |
| Cross-domain coordination   | DAG edges, mediated by Product Agent         | Peer negotiation; emergent, hard to debug |
| Communication paths         | N (one per agent)                            | N²                                        |
| Replay / audit              | Append-only event log                        | No central history                        |
| Requirement change handling | Diff + re-derivation                         | Re-broadcast and hope                     |
| Adding a domain             | Register one agent                           | Wire to all peers                         |
| A2A protocol                | Used as agent contract                       | Used as contract _and_ topology           |

## Failure Modes

| Failure                       | Handling                                                                                        |
| ----------------------------- | ----------------------------------------------------------------------------------------------- |
| Domain Agent task fails       | A2A `failed` state; Product Agent retries with backoff, then flags for human                    |
| Webhook delivery gap          | Periodic reconcile job diffs Jira state against ledger refs                                     |
| Stale Context Pack            | Surfaced via issue-quality feedback; pack versions are pinned per dispatch for reproducibility  |
| Quality gate rejects en masse | Likely a bad pack or doc version — flag the version via `agent_task` correlation, not the agent |
| Duplicate dispatch            | Epic dispatch is idempotent on `epic_id` + `doc_version`                                        |
| Circular dependencies in DAG  | Rejected at decomposition; grill session resolves                                               |

## Open Questions

- Initial auto-approve confidence threshold and the ratchet criteria for lowering it per domain
- Granularity of Context Packs: per domain vs. per service
- Whether estimates should be agent-generated at all, or left to humans during sprint planning
- Retention policy for the event log (replay window vs. storage cost)
- Whether the grill session should support async/multi-stakeholder mode for large requirements

## Related Documentation

- Architecture diagram (mermaid): `agent_system_design_v2.mermaid`
- A2A protocol specification (agent cards, task lifecycle)
- Jira webhook configuration guide
- Context Pack authoring guide (per domain)

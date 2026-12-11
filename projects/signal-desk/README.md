# Signal Desk: checkout triage

An independent support operations prototype developed from Chizitalu Obiajulu's portfolio concept. This first iteration handles checkout failures only, using transparent rules and synthetic tickets.


## Product Requirements (PRD)

> Retrospective MVP specification for this portfolio prototype. User personas, validation targets and future launch gates are proposed, not evidence of production adoption.

### Problem statement
Support teams handling checkout incidents need to identify which failures block purchases and prioritize them consistently. Arrival order alone can bury widespread or uncompensated failures, while unclear workaround status creates triage uncertainty.

### Target users
- Primary: support agents and incident triage leads.
- Secondary: ecommerce operations and customer experience managers.

### Goals and non-goals
- Goals: classify checkout incidents transparently, surface purchase-blocking failures, and rerank the queue as impact changes.
- Non-goals: automated ticket resolution, revenue-loss prediction, live AI, integrations, notifications or production SLA enforcement.

### User stories
- As an agent, I want to see why a ticket is critical so I can act confidently.
- As a triage lead, I want tickets ordered by severity, affected customer count and age so I can allocate attention consistently.
- As an agent, I want an explicit action when workaround status is unknown so uncertainty does not hide a potentially blocking issue.

### Requirements
| Priority | Requirement | Acceptance criteria |
| --- | --- | --- |
| P0 | Classify checkout incidents | No working link is Critical; confirmed working link is High; unknown is Critical with Needs triage and a link-check instruction. |
| P0 | Rank the queue | Sort by priority, descending affected customers, oldest arrival, then ticket ID for exact ties. |
| P0 | Recalculate on edits | Changes to workaround or customer count immediately update classification and queue order without mutating input records. |
| P1 | Explain decisions | Display priority rationale and next action; customer count is not represented as revenue loss. |

### Success metrics
Proposed targets, not measured results:
- At least 95% agreement with expert-labeled incident priority scenarios; zero missed Critical cases in the validation set.
- At least 30% lower median triage decision time versus manual ordering.
- At least 90% of agents correctly explain the priority and next action during usability testing.
- Monitor maximum wait by severity and customer-count band to detect starvation before pilot expansion.

### Launch plan
1. Current stage: local checkout triage and queue prototype with synthetic tickets and documented tests.
2. Validate labels and explanations with support leads; compare manual and prototype triage using the same cases.
3. Add strict timestamp validation, aging/escalation policy, overrides, integrations, access controls and audit records before a controlled pilot.
4. Expand to other incident types only after checkout accuracy and fairness gates pass.

## Run

From this folder, start a local server:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000 for the single-ticket card or http://localhost:8000/queue.html for the queue. No package installation, backend, or API key required.

## Product rules

- No working payment link: Critical.
- Confirmed working payment link: High. Purchases can continue, but extra friction may cause abandonment.
- Unknown workaround: Critical, Needs triage, with the instruction “Check status of payment link”.
- Queue order: priority, customer count descending, then oldest arrival. Exact ties use ticket ID for deterministic ordering.
- Customer count signals breadth of impact, not measured revenue loss. Customer size does not enter this initial model.

## Walkthrough

1. Start with SD-1042 at 2 customers: the Critical ticket affecting 50 customers appears first.
2. Change SD-1042 to 60 customers: it becomes first.
3. Change it to 50: its older arrival breaks the tie.
4. Set its payment link to working: its priority becomes High and it moves below Critical tickets.
5. Set its payment link to unknown: Critical and the triage instruction return.

The creator confirmed these interactions in the in-conversation preview. The repository version uses the same rule functions, with module imports rather than the preview's embedded scripts. Standalone browser automation has not been completed.

## Code map

- priority.mjs: a single ticket's priority, explanation, and next action.
- queue.mjs: assigns priorities and sorts tickets without changing the original array.
- card.mjs and queue-ui.mjs: connect input changes to visible results.
- index.html and queue.html: runnable pages.
- card.html and queue-fragment.html: preview markup sources. Keep their corresponding page markup synchronized when editing.

## Tests

Requires Node.js 18+:

```sh
node --test *.test.mjs
```

11 tests cover priority decisions, unknown status, invalid inputs, ordering, ties, and reranking after edits.

## Scope

No live AI, customer integrations, persistent storage, authentication, notifications, overrides, or SLA escalation. Ticket ages are fixed for this exercise. Customer counts are entered manually. Arrival timestamps must be parseable by JavaScript. A production version needs explicit date validation and a policy preventing small incidents from waiting indefinitely. User research and business outcomes have not been validated.

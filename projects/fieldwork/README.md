# Fieldwork

A technician-dispatch portfolio prototype using synthetic records.


## Product Requirements (PRD)

> Retrospective MVP specification for this portfolio prototype. User personas, validation targets and future launch gates are proposed, not evidence of production adoption.

### Problem statement
Dispatchers need to fill field-service jobs quickly without sending technicians who lack required qualifications or are already committed. Selecting on proximity alone can cause unsafe assignments, rework and missed service windows.

### Target users
- Primary: field-service dispatchers and operations coordinators.
- Secondary: technicians managing job progress and availability; service managers.

### Goals and non-goals
- Goals: enforce qualification and availability constraints, minimize estimated travel among eligible technicians, and prevent premature reassignment.
- Non-goals: live GPS routing, credential verification, payroll, external notifications, or production multi-dispatcher coordination.

### User stories
- As a dispatcher, I want only qualified and confirmed available technicians considered so I can avoid invalid assignments.
- As a technician, I want to update job progress and explicitly confirm readiness for another job.
- As a dispatcher, I want a pending job to remain unassigned when no technician qualifies.

### Requirements
| Priority | Requirement | Acceptance criteria |
| --- | --- | --- |
| P0 | Enforce hard eligibility | Missing or mismatched certifications, busy technicians and unconfirmed availability cannot qualify. |
| P0 | Select and reserve | Shortest supplied travel estimate wins among eligible candidates; ties are deterministic; assignment updates job and roster together. |
| P0 | Enforce job lifecycle | Assigned → En route → In progress → Completed; completion clears reservation but does not restore availability. |
| P0 | Handle no match | Job remains pending and no technician is reserved. |
| P1 | Confirm readiness | Only a nonbusy technician can explicitly confirm availability with a timestamp. |

### Success metrics
Proposed targets, not measured results:
- Zero ineligible assignments across a labeled scenario suite.
- At least 30% lower median dispatch decision time versus manual selection.
- 100% of tested completed jobs require explicit availability confirmation before reassignment.
- At least 90% unassisted completion of dispatch and job-cycle tasks in usability testing.

### Launch plan
1. Current stage: local synthetic dispatch and lifecycle prototype with documented tests.
2. Test with dispatchers and technicians using qualification, no-match and busy-worker scenarios.
3. Add verified credentials, live travel estimates, authenticated users, stale-availability handling and atomic reservations before a limited pilot.
4. Expand after safety, assignment accuracy and operational workflow gates pass.

## First approved rule

The job's required certification is a hard eligibility condition. A closer technician without it cannot qualify through travel time. `eligibility.mjs` checks an exact certification identifier in the supplied list. Missing credential information is flagged for verification rather than assumed valid.

This first step checks qualifications only. It does not assign jobs, check availability, verify credentials or expiration, or calculate routes. Credential verification and jurisdiction-specific requirements would need separate implementation before real use.

## Dispatch selection

`dispatch.mjs` excludes unqualified technicians, unconfirmed/unavailable technicians, and anyone with an active job. Among remaining candidates, the shortest supplied travel estimate wins; equal estimates use technician ID for repeatable ordering. Busy technicians are excluded rather than selected on an unknown completion estimate. If nobody qualifies, the function returns no match. Travel estimates are synthetic inputs, not live routing data. This selects a technician without reserving them or assigning the job yet.

## Automatic assignment

`assignJob` uses the selection result to assign an unassigned pending job immediately. `available: true` means technician-confirmed availability in this model; the card provides a simulated technician confirmation action and records its timestamp. Assignment records the technician on the job and marks them unavailable with an active job in the returned roster. The caller must retain both updated records. A returned notice confirms assignment; no external message is sent. Nobody eligible leaves the job pending. Cancellation, stale-availability rules, persistent storage, and concurrent dispatch protection remain future work.

From the repository root, run `node --test projects/fieldwork/*.test.mjs` with Node.js 18+.

## Interactive dispatch card

Run `python3 -m http.server 8000` from this folder and open http://localhost:8000. The sample starts with A unqualified, B busy, and C qualified and confirmed available. Dispatch job automatically chooses and reserves an eligible technician; there is no separate technician acceptance step. Availability controls simulate technician confirmations and are disabled for active jobs. Set C unavailable before dispatch to test the no-match case. Reset restores sample data. Files stay in browser memory; no hosting or external notifications.

## Job completion and availability

`job-lifecycle.mjs` advances Assigned → En route → In progress → Completed. The job's assigned technician and roster reservation must match. Completion clears the active job but keeps availability false and flags confirmation as required. `confirmAvailability` is a separate explicit action with a timestamp; it rejects busy or unknown job states. The card connects lifecycle buttons and a separate Confirm available control to this logic. Technician identity is a supplied record, not authenticated. Completing work does not imply readiness for a new assignment.

Job-cycle walkthrough: Dispatch job → Mark en route → Start work → Complete job. C must remain unavailable with confirmation required. Create next sample job preserves the roster; dispatch finds nobody eligible until C explicitly confirms availability. The demo shows one job at a time and does not retain earlier jobs in a history view.

## Validation

All 19 Node tests pass. The creator manually verified the in-conversation dispatch and job-cycle previews, including confirmation after completion. Standalone browser automation remains incomplete. No real credentials, location feeds, or external notifications are connected.

# ZEDCU Delivery Order Correction

**Date:** 2026-11-29  
**Applies to:** Master roadmap issue #4 and milestone issues #5 through #15

This document supersedes the milestone order in the original roadmap document. The change reflects the owner's explicit priority: make the operational system work first. Agent conversation visualization and the virtual office are the final delivery phase.

## Canonical repository responsibilities

* `zakshub/project-os` remains the separate governance and delivery framework.
* `zakshub/zedcu` remains the agent council, orchestration, execution and evidence system.
* ZEDCU must operationally consume relevant Project OS standards, procedures, skills, templates and checklists.
* Do not merge the repositories or duplicate the complete Project OS system inside ZEDCU.
* Keep `zakshub/ai-automation` unused for now. Do not create a second runtime.

## Revised milestone order

| Phase | Issue | Outcome |
|---|---:|---|
| M0 | #5 | Reconcile existing branches and establish verified baseline |
| M1 | #15 | Integrate Project OS governance and delivery workflows into ZEDCU |
| M2 | #6 | Antigravity primary and explicitly gated ChatGPT fallback |
| M3 | #7 | Durable versioned plans, exact approvals and worker recovery |
| M4 | #8 | Sirfaraz orchestration and real specialist council |
| M5 | #9 | Independent Raza verification and durable event/evidence ledger |
| M6 | #10 | Functional mobile operations and approval panel |
| M7 | #12 | On demand workers and cloud control plane validation |
| M8 | #13 | Controlled end to end pilot and release readiness |
| M9 FINAL | #11 | Visual agent conversations, virtual office and event driven swarm view |

## Final phase restriction

M9 must not begin until M0 through M8 pass their acceptance criteria and the controlled end to end pilot passes.

The following capabilities must exist earlier as real backend functionality:
* Actual provider generated agent messages and deliberation records.
* Persisted proposals, objections, decisions and task events.
* Real task state and artifact evidence.
* Urdu explanation generated from the actual recorded discussion.

Only the visual presentation of these capabilities is deferred to M9. Do not fake conversations, typing, progress, presence or activity.

## Execution safeguards

1. Preserve the established 15 agent identities and authority hierarchy.
2. Sirfaraz remains the sole normal command agent; Raza remains independent and read only.
3. Keep PR #1 open and untouched pending a separate review.
4. Do not merge PR #2 or #3 automatically.
5. Correct and verify PR #3 defects before treating its changes as merge ready.
6. Automated OpenAI API usage remains disabled until access, billing and an explicit spend cap are verified and authorized.
7. No paid infrastructure provisioning, deployment, destructive operation, external publication or secret access without explicit approval.
8. Do not mark work complete without artifacts, exact commit SHAs, passing checks and independent Raza verification.
9. Use the existing Zakshub Portfolio Project #2. Do not create another board.
10. If GitHub Projects v2 access is unavailable, record the exact pending board updates. Do not claim they were applied.

## Current access blocker

Antigravity reported HTTP 403 when attempting to read the private `zakshub/project-os` repository. The ChatGPT GitHub connector also cannot fetch that private repository in the current session. The authorized Antigravity GitHub App must be granted access to both `zakshub/project-os` and `zakshub/zedcu` through the Antigravity project or repository connection settings.

The existing M0 audit report is currently in Antigravity's workspace and still needs to be committed to ZEDCU before M0 can be closed.

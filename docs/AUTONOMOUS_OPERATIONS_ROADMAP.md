# ZEDCU Autonomous Agent Operations Roadmap

**Roadmap owner:** Zak  
**Command authority:** Sirfaraz  
**Independent verifier:** Raza  
**Last updated:** 2026-11-28  
**Master tracking issue:** https://github.com/zakshub/zedcu/issues/4

## Product definition

ZEDCU is the autonomous agent operations system. It retains the agent council, identities, authority hierarchy, execution policy, orchestration, evidence ledger and operating rules.

The intended operating model is:

1. Zak submits a goal from the mobile operations panel.
2. Sirfaraz frames the problem, creates a plan and asks relevant specialists to discuss it.
3. Specialists provide real proposals, evidence, objections and alternatives.
4. Sirfaraz consolidates the discussion into a versioned plan.
5. Zak approves any action that crosses an approval boundary.
6. The authorized execution provider performs the work in a scoped workspace.
7. Raza independently checks artifacts, commits, tests and runtime evidence.
8. The mobile panel presents actual activity and a clear Urdu explanation.
9. Workers stop when no work remains. Durable state remains available for the next task.

Antigravity is the primary execution environment. OpenAI ChatGPT is the intended fallback. Automated API fallback must not be enabled until the exact access method, billing model, provider terms and owner approved spend limit are configured. A ChatGPT product subscription is not proof of OpenAI API access or API credits.

## Architecture decisions

### Repository ownership

* `zakshub/zedcu` is the canonical agent council and runtime repository.
* `zakshub/ai-automation` is currently empty. Do not duplicate the ZEDCU runtime there.
* `zakshub/project-os` remains the governance and delivery standards source.
* The Zakshub Portfolio remains the central project tracking surface.

### Authority and roles

* Zak is the final authority.
* Sirfaraz is the sole normal command agent.
* Raza is independent, read only and may report discrepancies directly to Zak.
* Preserve the established ZEDCU specialist identities and role profiles.
* Do not apply the alternative name list in the implementation branch without separate owner approval.

### Cost and provider rules

* Provider selection is capability aware and ordered.
* Antigravity is primary.
* ChatGPT is fallback only through an explicitly verified integration.
* Do not assume ChatGPT app access equals API access.
* Do not send billable API requests while spend authorization is absent.
* The default automated API spend cap remains zero until Zak explicitly changes it.
* Record provider, model, gateway, attempt, duration, usage and cost evidence.
* Bound retries and never repeat completed side effects after a fallback.
* Preserve checkpoints across provider changes.

### Runtime rules

* Mobile is the control and observation surface, not the compute host.
* Start workers only when work exists and stop them when idle.
* Keep durable storage separate from ephemeral workers.
* Local workspace tasks must declare when Zak's local machine is required.
* Cloud execution must not depend on the phone or laptop being online.
* Deployment and paid infrastructure provisioning require explicit approval.

### Truth and safety rules

* Actual provider responses and task events drive discussion and animation.
* No fabricated typing, activity, progress or completion.
* A plan is not an approval.
* A changed plan invalidates approval of the previous plan.
* Completion requires inspectable artifacts and passing checks.
* Raza must verify completion independently.
* Destructive operations, external publication, deployment, billing changes and secret access require explicit approval.

## Verified baseline on 2026-11-28

### Existing implementation

PR #2: https://github.com/zakshub/zedcu/pull/2

* Branch: `feat/phase-1-runtime-baseline`
* Head: `b43ecf750e49905a870b76d5e820fe2a66c6bbb8`
* Exact head has a successful CI run.
* Both `checks` and `postgres-schema` jobs completed successfully.
* Includes TypeScript baseline, PostgreSQL task store and queue, worker, authenticated task API, starter dashboard, generic OpenAI compatible adapter, free route policy, deterministic Sirfaraz planning preview and initial Raza audit endpoints.
* It is still a draft PR and has not been merged.

PR #3: https://github.com/zakshub/zedcu/pull/3

* Branch: `feat/phase-2-worker-recovery`
* Head: `f537b3500a829ba15e6229d2dec6697e5dcd05f1`
* Stacked on PR #2.
* Adds worker recovery logic and migration 002 for versioned plans and approval decisions.
* No workflow run was returned for this exact head at audit time.
* The PR explicitly says the plan and approval tables are not yet wired into TaskService, API or worker execution.

### Current gaps

* Antigravity is not yet an execution adapter.
* ChatGPT fallback is not yet implemented as a verified provider integration.
* Existing provider execution is based on generic OpenAI compatible routes and a zero spend policy.
* Sirfaraz planning is deterministic, not model driven, not persisted and does not dispatch the specialist team.
* The 15 specialist profiles exist, but executable dispatch and enforced per role permissions remain incomplete.
* Raza is an API module, not a separately isolated and scheduled monitor.
* The starter dashboard is not yet the full mobile operations panel.
* The live office and event driven swarm visualization do not exist yet.
* No cloud runtime, hosted database, real provider route or deployment is verified.

## Milestones

The milestone issues are the actionable source of truth. Each issue contains tasks, dependencies, acceptance criteria and risk.

| Milestone | Goal | Issue | Depends on |
|---|---|---|---|
| M0 | Reconcile branches and establish verified baseline | https://github.com/zakshub/zedcu/issues/5 | None |
| M1 | Antigravity primary and ChatGPT fallback provider architecture | https://github.com/zakshub/zedcu/issues/6 | M0 |
| M2 | Durable plans, exact approvals and worker recovery | https://github.com/zakshub/zedcu/issues/7 | M0, M1 contracts |
| M3 | Sirfaraz orchestration and real specialist council | https://github.com/zakshub/zedcu/issues/8 | M0, M2 |
| M4 | Independent Raza, event history and evidence ledger | https://github.com/zakshub/zedcu/issues/9 | M0, M2, M3 event contracts |
| M5 | Mobile operations dashboard | https://github.com/zakshub/zedcu/issues/10 | M2, M3, M4 |
| M6 | Event driven agent office and swarm view | https://github.com/zakshub/zedcu/issues/11 | M3, M4, M5 |
| M7 | On demand workers and cloud readiness | https://github.com/zakshub/zedcu/issues/12 | M1, M2, M4 |
| M8 | End to end pilot and release readiness | https://github.com/zakshub/zedcu/issues/13 | M0 through M7, with local pilot allowed earlier |

## Milestone outcomes

### M0. Baseline reconciliation

Outcome: one trusted starting point, no duplicate implementation, no false completion claims.

Deliverables:
* Exact PR and commit audit.
* Stacked branch integration plan.
* Verified CI and migration status.
* Canonical architecture decisions.
* Updated status and implementation truth.

### M1. Provider access and routing

Outcome: reliable provider selection without silent spend or loss of work.

Deliverables:
* Provider neutral execution contract.
* Antigravity primary adapter.
* ChatGPT fallback adapter or explicit manual fallback boundary.
* Capability matching and provider health.
* Bounded retries, cost controls, cancellation and attempt history.
* Mock provider contract tests.

### M2. Plans, approvals and recovery

Outcome: no gated task can execute without approval of the exact current plan.

Deliverables:
* Persisted versioned plans and hashes.
* Actor attributed approval and denial records.
* Worker enforcement at execution boundary.
* Stale approval rejection.
* Idempotent recovery and checkpoint continuation.
* PostgreSQL integration tests.

### M3. Sirfaraz and specialist council

Outcome: real multi agent planning and execution with one commander.

Deliverables:
* Request decomposition and dependency planning.
* Versioned specialist contracts and scoped permissions.
* Real discussion, proposals, objections and decisions.
* Sirfaraz decision consolidation.
* Urdu explanation of the actual discussion.
* Structured artifacts and acceptance criteria.

### M4. Raza and evidence

Outcome: executor cannot certify its own work.

Deliverables:
* Independent read only monitor boundary.
* Append only task event history.
* Commit, file, test, CI and artifact verification.
* Discrepancy alerts.
* Evidence bundle for each completed task.

### M5. Mobile operations panel

Outcome: Zak can operate and understand the system from a phone.

Deliverables:
* Task intake and history.
* Plan review and approval inbox.
* Live discussion with Urdu explanations.
* Task state, logs, files, tests, provider attempts and cost.
* Pause, resume, cancel and safe retry.
* Clear blocked, waiting, failed, completed and verified states.

### M6. Visual agent office

Outcome: an observable office and swarm view grounded in actual work.

Deliverables:
* Agent state visualization.
* Real task linked discussions.
* Event driven movement and activity.
* Persisted state reconstruction after refresh.
* Mobile friendly controls and reduced motion option.

### M7. On demand runtime

Outcome: cloud tasks can run without personal devices remaining online and idle worker compute is minimized.

Deliverables:
* Minimal persistent control plane.
* Task triggered workers.
* Durable database, queue, checkpoints and artifact storage.
* Worker shutdown when idle.
* Hosting and cost evaluation.
* Backup, restore, monitoring and security runbooks.
* Deployment plan awaiting explicit approval.

### M8. Pilot and release readiness

Outcome: a complete, independently verified task lifecycle.

Deliverables:
* One authorized pilot repository.
* Real agent discussion and approved plan.
* Antigravity execution and authorized fallback test.
* Failure, pause, recovery and cancellation tests.
* Raza verification.
* Dashboard and office event consistency.
* Security, cost and restore evidence.
* Release readiness report and owner approval request.

## Portfolio view configuration

When GitHub Projects v2 access is available, update the central Zakshub Portfolio as follows:

* Portfolio Roadmap: add ZEDCU as a first class project and display M0 through M8 in dependency order.
* Work Board: add the milestone issues and group by Status.
* My Work: show the owner assigned issues for Zak.
* Bugs and Risks: expose provider access, billing, security, recovery, approval and verification risks.
* Releases: do not add a release until a real release candidate exists.

Do not set speculative due dates or mark planned work as in progress. The GitHub connector currently supports repository and issue operations but does not expose Project v2 item or view configuration. The board update is therefore pending a supported Project v2 interface.

## Execution sequence

1. Finish M0 audit and reconcile the existing PRs without merging them automatically.
2. Implement M1 and M2 in small, tested slices.
3. Build real Sirfaraz dispatch and Raza verification.
4. Connect the event ledger to the mobile dashboard.
5. Add the visual office only after real event data exists.
6. Validate on demand workers and hosting before any deployment.
7. Run one controlled pilot and produce release evidence.

## Release gates

A milestone is complete only when:
* Its acceptance criteria pass.
* Artifacts and exact commit SHAs are available.
* Required tests pass on the exact candidate commit.
* Raza independently verifies the evidence.
* Remaining limitations are explicit.
* Any required owner approval is recorded.

No merge, deployment, paid provider use, billing change, destructive operation or external publication is implied by this roadmap.

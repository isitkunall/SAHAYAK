# CCA Compliance Checklist

> Against *CCA Team Project Guidelines (UG)* §2–§10. Status: **Done** = content exists in this repo · **Partial** = drafted, needs team completion · **Team input** = only the team can produce it (evidence, real activity, presentation).
> Last consistency review: design baseline v1.0 (all 13 Mermaid diagrams render without errors; FR1–FR26 traced to modules, components, DFD processes, API/DB and tests; all DFD flows defined in the data dictionary).

## 1. Submission items (§2)

| Item | Status | Where / what is missing |
|---|---|---|
| Written project report | Partial | Content in `docs/`; assemble per `docs/report/report-outline.md`, export PDF with figure numbers |
| Project board (tasks, owners, status, milestones, schedule) | Team input | Create GitHub Projects board from WBS (`project-plan.md` §1–3); screenshot/export |
| GitHub repository (files, diagrams, README, history) | Partial | Files ready; team must `git init`, push, commit incrementally from individual accounts |
| Presentation & oral demo | Team input | Demo script in `report-outline.md`; slides in `docs/presentation/` |
| Evidence of each member's contribution | Team input | GitHub Insights, issues, PR reviews (`CONTRIBUTING.md`); allocation in plan is **proposed only** |

## 2. Stage deliverables (§3)

| Stage | Required evidence | Status | Location |
|---|---|---|---|
| 1 Problem & scope | Problem statement, stakeholders, scope, assumptions, initial requirements | Done | `docs/requirements/SRS.md` §1–§5 |
| 2 Process model | Diagram + justification | Done | `docs/planning/process-model.md`, `00-process-model.mmd` |
| 3 Planning | WBS, task board, Gantt, responsibility allocation, risk list | Partial | WBS, Gantt, allocation, risks done in `project-plan.md`; **task board and real dates = team input** |
| 4 Design | DFD L0/L1/L2, data dictionary, sequence, architecture + explanation | Done | `docs/diagrams/01–11`, `docs/design/*` |
| 5 Repository & tool use | Repo URL, README, commit history, board screenshot, folder structure | Partial | README + structure done; URL, history, screenshot = team input |
| 6 Ethics | Issue–mitigation table + professional responsibilities | Done | `docs/ethics/ethics.md` |
| 7 Integration & presentation | Consistency review, demo scenario, state transition, slides, every member speaks | Partial | Consistency: `traceability.md`; state transition: `07-state-sos.mmd`; slides/rehearsal = team input |

## 3. Design-model minimums (§4)

| Requirement | Status | Evidence |
|---|---|---|
| DFD L0: one process, external entities, flows | Done | `01-dfd-level0.mmd` (6 entities) |
| DFD L1: major processes, stores, flows | Done | `02-dfd-level1.mmd` (8 processes, 6 stores) |
| DFD L2: ≥ 1 process decomposed, balanced | Done | `03-…-scam-check.mmd` (4.0), `04-…-sos.mmd` (6.0); balancing notes in file headers |
| Data dictionary (flows, stores, elements) | Done | `docs/design/data-dictionary.md` |
| Sequence: actors/objects, ordered messages | Done | `05-sequence-scam-check.mmd`, `06-sequence-sos.mmd` |
| Normal + ≥ 1 alternative/error flow | Done | Scam: invalid input, LLM failure (degraded), offline · SOS: no contacts, cancel, GPS timeout, SMS failure |
| State transitions explained | Done (doc) / Team input (live) | `07-state-sos.mmd` |
| Architecture: layers, labelled tech, justification | Done | `08-architecture.mmd`, `architecture.md` §1–2 |
| Scalability capabilities, limitations, bottlenecks | Done | `architecture.md` §6 |
| Deployment environment & hosting | Done (host choice open — U2) | `11-deployment.mmd`, `architecture.md` §5 |

## 4. Project management & GitHub workflow (§5)

| Practice | Status | Notes |
|---|---|---|
| Board with Backlog/To Do/In Progress/Review/Done | Team input | Columns specified in `project-plan.md` §5 |
| One task per deliverable with owner, priority, due date | Partial | Task list T1–T23 with dependencies; owners proposed; due dates from Gantt (assumed) |
| Repo with README (title, purpose, team, tools, setup) | Done | `README.md` |
| Folders /requirements /planning /diagrams /report /presentation | Done (under `docs/`) | Conflict C6 noted |
| Meaningful commits, branches, reviews | Team input | Rules in `CONTRIBUTING.md`, PR template, CI |
| Link issues/commits to tasks | Partial | Issue templates + commit convention ready |
| URLs + screenshots in report | Team input | Placeholders in README "Team" section |

## 5. Ethics checklist (§6)

| Area | Status | Rows in `ethics.md` |
|---|---|---|
| Privacy & consent | Done | 1–3 |
| Security | Done | 4–5 (+ `security-privacy.md`) |
| Fairness & accessibility | Done | 6–8 |
| Intellectual property | Partial | 14–15; `docs/THIRD_PARTY.md` to be created with dependencies |
| Accuracy & safety | Done | 9–13 |
| Transparency & accountability | Done | 16–18, limitations §3 |

## 6. Rubric readiness (§8)

| Criterion (marks) | Readiness | Main remaining action |
|---|---|---|
| Process model (4) | Ready | Rehearse justification vs. Waterfall/Scrum |
| Planning & scheduling (4) | Mostly ready | Set real dates; build and keep updating the board |
| Design/modelling (3) | Ready | Export clear PNG/draw.io versions with figure numbers |
| Use of PM tools / Git (3) | **Not yet** | Push repo, commit regularly, use issues/PRs — evidence must be real |
| Ethics (3) | Ready | Present 4–5 key rows with mitigations |
| Presentation & participation (3) | Team input | Every member presents their module |

## 7. Submission guideline checks (§9)

| Check | Status |
|---|---|
| Names **and roles** on cover page | Partial — roles proposed; confirm |
| Readable diagrams with titles, labels, figure numbers | Partial — Mermaid sources + figure map in `docs/diagrams/README.md`; export needed |
| Board URL and repo URL in report; access checked | Team input |
| References cited | Partial — complete [11], [12] (U9) |
| All members can explain the work | Team input |

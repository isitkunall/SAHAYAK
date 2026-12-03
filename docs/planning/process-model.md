# Software Process Model — Incremental Model with UI Prototyping

> Report placement: Chapter 3 (Selected Process Model). Diagram source: `docs/diagrams/00-process-model.mmd`.

## 1. Selected model

**Incremental model**: the requirements baseline (SRS) and the architecture are fixed once, then the system is built and delivered in **four increments**, each passing through design → implementation → testing → review. Inside Increment 1 the team uses **throw-away paper/Figma prototyping** of the elderly-facing UI, because usability needs are the least certain requirement.

## 2. Justification

| Factor | SAHAYAK situation | Why Incremental fits |
|---|---|---|
| Requirements stability | Functional scope is fixed by the synopsis (FR1–FR26); UI details for elderly users are uncertain | Stable core allows up-front architecture; prototyping handles UI uncertainty |
| Modularity | Seven loosely coupled modules (voice, tutorials, scam, reminders, SOS, evaluation, advisor) | Each increment adds complete, testable modules |
| Technical risk | SMS sending, exact alarms and LLM behaviour are platform/vendor risks | Risk spike in Increment 0; risky modules get their own increment and early testing |
| Review schedule | Guide reviews and CCA presentation need demonstrable progress | Every increment ends in a working APK demo |
| Team | 4 students, no dedicated product owner, limited experience | Lighter than Scrum ceremonies; clearer than Spiral risk analysis |
| Evaluation | Pilot needs a stable, complete build | Final increment is dedicated to evaluation and hardening |

**Rejected alternatives**
- *Waterfall*: no working software until late; elderly UI feedback would arrive too late to act on.
- *Scrum*: needs a product owner, sprint ceremonies and stable velocity; overhead for a 4-person academic team. The team still borrows a **Kanban board** (GitHub Projects) and weekly stand-up.
- *Spiral*: formal risk analysis per cycle is heavier than needed; risks are handled through the risk register plus Increment 0 spikes.
- *Pure prototyping*: risks discarding architecture work and encourages scope creep.

## 3. Model diagram

```mermaid
flowchart LR
    R[Requirements baseline<br/>SRS v1.0] --> D[Architecture &<br/>high-level design]
    D --> I0
    subgraph I0[Increment 0 — Foundation & spikes]
      direction TB
      a0[Repo, CI, skeleton apps] --> b0[Spikes: SMS channel, exact alarm, STT Hindi, LLM JSON output]
    end
    I0 --> I1
    subgraph I1[Increment 1 — Voice + Tutorials]
      direction TB
      p1[UI prototype & feedback] --> c1[Design] --> d1[Implement] --> t1[Test] --> r1[Review/demo]
    end
    I1 --> I2
    subgraph I2[Increment 2 — Backend, Masking, Assist, Scam check]
      direction TB
      c2[Design] --> d2[Implement] --> t2[Test] --> r2[Review/demo]
    end
    I2 --> I3
    subgraph I3[Increment 3 — Reminders, Contacts, SOS]
      direction TB
      c3[Design] --> d3[Implement] --> t3[Test incl. SOS trials] --> r3[Review/demo]
    end
    I3 --> I4
    subgraph I4[Increment 4 — Evaluation & hardening]
      direction TB
      e4[Scam dataset eval] --> f4[Pilot study] --> g4[Fixes, optional advisor] --> h4[Final release]
    end
    I4 --> REL[Final report & presentation]
    r1 -. feedback .-> c2
    r2 -. feedback .-> c3
    r3 -. feedback .-> e4
```

## 4. Phases applied to SAHAYAK

| Phase | Activities | Output |
|---|---|---|
| Requirements | Synopsis analysis, SRS, prioritisation, risk list | `docs/requirements/SRS.md` |
| Architecture & design | Layered architecture, DFD 0/1/2, sequence, ER, API spec | `docs/design/*`, `docs/diagrams/*` |
| Increment 0 | Repo, CI, Flutter + FastAPI skeletons, 4 technical spikes | Spike notes in issues; go/no-go on SMS channel |
| Increment 1 | Voice I/O, accessibility settings, local intent router, 10 tutorials | APK v0.1 (offline-capable) |
| Increment 2 | FastAPI `/assist`, `/scam-check`, shared masking rules, LLM client, validators | APK v0.2 + backend v0.2 |
| Increment 3 | SQLite schema, reminders, contacts, SOS + state machine, SOS trial log | APK v0.3 |
| Increment 4 | Scam evaluation, SOS 10-trial test, pilot study, bug fixes, optional advisor | v1.0, evaluation report |

## 5. Development workflow per increment

1. Create GitHub issues for each task in the increment milestone (label `inc-N`).
2. Branch `feature/<issue#>-<short-name>` from `main`.
3. Implement with unit tests; open PR using the template; CI must pass.
4. At least one other member reviews and approves; squash-merge.
5. Increment review: tag release `v0.N`, demo to guide, record feedback as new issues.

## 6. Milestones

| ID | Milestone | Exit criterion |
|---|---|---|
| M0 | Design baseline | SRS, design docs and diagrams merged; CCA documentation ready |
| M1 | Increment 0 done | CI green; SMS spike sends real SMS; exact-alarm spike fires offline |
| M2 | v0.1 | Voice Q&A loop + 10 tutorials working offline |
| M3 | v0.2 | `/assist` and `/scam-check` deployed; masking parity tests 100% |
| M4 | v0.3 | Reminders offline; SOS ≤ 10 s in internal trials |
| M5 | v1.0 | Evaluation report; final report & presentation |

Dates: see Gantt chart in `docs/planning/project-plan.md`.

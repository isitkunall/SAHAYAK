# Project Plan — WBS, Allocation, Schedule, Risks

> Report placement: Chapter 4 (Project Plan).
> **Status labels:** everything in this file is **PLANNED / PROPOSED**. No task is complete and no individual contribution is recorded here. Actual contribution evidence comes from GitHub commits, issues, PR reviews and the project board.
> **Dates are an assumption** (start Mon 07-Dec-2026, ~15 weeks). The team must align them with the official academic calendar and review dates.

## 1. Work Breakdown Structure

```text
1  SAHAYAK
├── 1.1 Project management
│   ├── 1.1.1 Project board (GitHub Projects) & milestones
│   ├── 1.1.2 Weekly stand-up notes & guide meetings
│   └── 1.1.3 Risk register upkeep
├── 1.2 Requirements
│   ├── 1.2.1 SRS (FR/NFR, assumptions)
│   ├── 1.2.2 Tutorial topic selection (10) & content verification on test phones
│   └── 1.2.3 Scam taxonomy (KYC, bill threat, digital arrest, refund link, lottery, job)
├── 1.3 Design
│   ├── 1.3.1 Architecture & component design
│   ├── 1.3.2 DFD L0/L1/L2 + data dictionary
│   ├── 1.3.3 Sequence & state diagrams
│   ├── 1.3.4 API specification
│   └── 1.3.5 SQLite schema & ER diagram
├── 1.4 Increment 0 — Foundation
│   ├── 1.4.1 Repo, CI workflows, templates
│   ├── 1.4.2 Flutter & FastAPI skeletons
│   └── 1.4.3 Spikes: SMS channel, exact alarm, Hindi STT/TTS, LLM structured output
├── 1.5 Increment 1 — Voice & tutorials
│   ├── 1.5.1 Accessible UI theme, settings, onboarding/consent
│   ├── 1.5.2 Speech service (STT/TTS) & conversation screen
│   ├── 1.5.3 Local intent router
│   └── 1.5.4 Tutorial player + 10 tutorial JSON files (EN/HI)
├── 1.6 Increment 2 — Backend & AI
│   ├── 1.6.1 FastAPI app, config, error model, rate limit
│   ├── 1.6.2 PII masker (Dart + Python) with shared test vectors
│   ├── 1.6.3 LLM client, prompt builder, response validator
│   ├── 1.6.4 /assist endpoint + client integration
│   └── 1.6.5 Scam rules + /scam-check endpoint + share-intent UI
├── 1.7 Increment 3 — Device utilities
│   ├── 1.7.1 SQLite database layer & migrations
│   ├── 1.7.2 Reminders CRUD + notification scheduling + boot restore
│   ├── 1.7.3 Emergency contacts
│   └── 1.7.4 SOS state machine, location, Kotlin SMS channel, SOS log
├── 1.8 Increment 4 — Evaluation & release
│   ├── 1.8.1 Labelled Indian scam dataset (≥ 200 msgs, target)
│   ├── 1.8.2 Scam evaluation script & results
│   ├── 1.8.3 SOS 10-trial reliability test
│   ├── 1.8.4 Pilot study (10–15 users) with consent
│   ├── 1.8.5 Bug fixing & hardening
│   └── 1.8.6 (Optional) Smartphone advisor
└── 1.9 Documentation & CCA
    ├── 1.9.1 README & CONTRIBUTING
    ├── 1.9.2 Ethics & professional considerations
    ├── 1.9.3 Final report (PDF)
    └── 1.9.4 Presentation & demo rehearsal
```

## 2. Proposed responsibility allocation (RACI-lite)

**Proposed only — the team must confirm.** Every member also writes tests for their own modules, reviews others' PRs and presents their part.

| Member | Proposed primary role | Primary WBS items | Secondary |
|---|---|---|---|
| Kunal Rai | Backend & AI integration lead | 1.6.1, 1.6.3, 1.6.4, 1.6.5, 1.4.3 (LLM spike) | 1.1 project board, 1.3.4 API spec |
| Shreyansh Kumar | Flutter UI, voice & accessibility | 1.5.1, 1.5.2, 1.5.3, 1.5.4, 1.4.3 (STT/TTS spike) | 1.8.6 advisor, 1.9.4 slides |
| Tushar Moonka | Device services (SQLite, notifications, SOS) | 1.7.1–1.7.4, 1.4.3 (SMS & alarm spikes) | 1.3.5 schema/ER, 1.8.3 SOS trials |
| Nitin | QA, privacy & evaluation | 1.6.2 masking (both sides), 1.8.1, 1.8.2, 1.8.4, CI 1.4.1 | 1.3.2 DFD/data dictionary, 1.9.2 ethics |
| All | — | 1.2, 1.3.1, 1.9.3 report, increment reviews | — |

## 3. Task list with estimates and dependencies

| ID | Task | Est. (person-days) | Depends on | Proposed owner |
|---|---|---|---|---|
| T1 | SRS & design docs, diagrams | 6 | — | All |
| T2 | Repo, CI, templates, skeletons | 3 | T1 | Nitin / Kunal |
| T3 | SMS + exact-alarm spikes | 3 | T2 | Tushar |
| T4 | STT/TTS Hindi spike | 2 | T2 | Shreyansh |
| T5 | LLM structured-output spike & provider choice | 2 | T2 | Kunal |
| T6 | Accessible theme, settings, onboarding | 4 | T2 | Shreyansh |
| T7 | Speech service + conversation screen | 5 | T4, T6 | Shreyansh |
| T8 | Intent router (local) | 2 | T7 | Shreyansh |
| T9 | 10 tutorials content (EN/HI) verified on devices | 6 | T1 | All (content), Shreyansh (player) |
| T10 | Tutorial player | 3 | T8 | Shreyansh |
| T11 | FastAPI core (config, errors, rate limit, health) | 3 | T2 | Kunal |
| T12 | PII masker Dart + Python + shared vectors | 4 | T2 | Nitin |
| T13 | LLM client + prompt builder + validator | 5 | T5, T11 | Kunal |
| T14 | `/assist` + app integration | 3 | T8, T12, T13 | Kunal / Shreyansh |
| T15 | Scam rules + `/scam-check` + share intent UI | 5 | T12, T13 | Kunal / Nitin |
| T16 | SQLite layer & migrations | 2 | T2 | Tushar |
| T17 | Reminders + notifications + boot restore | 5 | T3, T16 | Tushar |
| T18 | Contacts + SOS state machine + SMS channel + log | 6 | T3, T16 | Tushar |
| T19 | Scam dataset + evaluation script | 5 | T15 | Nitin |
| T20 | SOS 10-trial test | 1 | T18 | Tushar / Nitin |
| T21 | Pilot study (prep, sessions, analysis) | 6 | T14, T15, T17, T18 | All (lead: Nitin) |
| T22 | Optional advisor | 3 | T6 | Shreyansh |
| T23 | Final report, README, slides | 5 | T19–T21 | All |

**Critical path:** T1 → T2 → T3 → T18 → T21 → T23 (SOS and pilot gate the final evaluation). Also T5 → T13 → T15 → T19.

## 4. Gantt chart

Source: `docs/diagrams/00-gantt.mmd` (also below).

```mermaid
gantt
    title SAHAYAK schedule (PROPOSED — dates are assumptions)
    dateFormat  YYYY-MM-DD
    axisFormat  %d-%b
    section Baseline
    SRS, design, diagrams (T1)            :t1, 2026-12-07, 7d
    M0 Design baseline                     :milestone, m0, after t1, 0d
    section Increment 0
    Repo, CI, skeletons (T2)              :t2, after t1, 4d
    Spikes SMS/alarm/STT/LLM (T3-T5)      :t3, after t2, 7d
    M1 Increment 0 done                    :milestone, m1, after t3, 0d
    section Increment 1
    Theme, settings, onboarding (T6)      :t6, after t3, 6d
    Speech service & chat UI (T7-T8)      :t7, after t6, 8d
    Tutorial content & player (T9-T10)    :t9, after t3, 16d
    M2 v0.1                                :milestone, m2, after t9, 0d
    section Increment 2
    FastAPI core (T11)                     :t11, after t3, 5d
    PII masker + vectors (T12)             :t12, after t3, 7d
    LLM client & validator (T13)           :t13, after t11, 8d
    /assist + /scam-check (T14-T15)        :t14, after t13, 10d
    M3 v0.2                                :milestone, m3, after t14, 0d
    section Increment 3
    SQLite & reminders (T16-T17)           :t16, after t3, 14d
    Contacts & SOS (T18)                   :t18, after t16, 10d
    M4 v0.3                                :milestone, m4, after t18, 0d
    section Increment 4
    Scam dataset & evaluation (T19)        :t19, after t14, 10d
    SOS 10-trial test (T20)                :t20, after t18, 2d
    Pilot study (T21)                      :t21, after t20, 12d
    Optional advisor (T22)                 :t22, after t20, 5d
    section Documentation
    Report, README, slides (T23)          :t23, after t21, 7d
    M5 v1.0 & final presentation           :milestone, m5, after t23, 0d
```

## 5. Project-management workflow

| Practice | Tool | Rule |
|---|---|---|
| Board | GitHub Projects (columns: Backlog, To Do, In Progress, Review, Done) | Every WBS leaf = one issue with owner, priority label, due date, milestone |
| Milestones | GitHub milestones M0–M5 | Issues assigned to exactly one milestone |
| Stand-up | Weekly 15-min meeting | Notes in `docs/planning/meeting-notes/YYYY-MM-DD.md` (create when the first meeting happens) |
| Guide review | Each increment end | Feedback → new issues labelled `feedback` |
| Risk review | Weekly | Update §6 status column |

## 6. Risk register

| ID | Risk | L | I | Mitigation | Owner (proposed) |
|---|---|---|---|---|---|
| R1 | Play policy forbids `SEND_SMS` for non-SMS apps | H | M | Distribute APK by side-load for pilot; document as limitation; composer-intent fallback | Tushar |
| R2 | GPS fix exceeds 10 s | M | H | Last-known location first; 5 s fresh-fix timeout; send without location rather than wait | Tushar |
| R3 | OEM battery savers kill/delay reminders | H | M | Onboarding guide to disable optimisation; test on 2 OEMs; inexact fallback warning | Tushar |
| R4 | Hindi STT poor on elderly speech/accents | M | H | Show recognised text for confirmation; buttons for every voice action; record in pilot | Shreyansh |
| R5 | LLM hallucination / long or technical replies | M | H | Tutorials from local content only; structured output; server-side sentence/jargon validator; tutorial-ID allow-list | Kunal |
| R6 | LLM API outage, quota or cost | M | M | Timeouts, rule-based scam fallback, provider-agnostic client, usage cap | Kunal |
| R7 | PII leakage to LLM or logs | M | H | Client + server masking; shared test vectors; no content logging; code review checklist | Nitin |
| R8 | Scam false negatives create false trust | M | H | Never label "Safe"; uncertainty wording; fixed safety advice on every verdict | Kunal / Nitin |
| R9 | Pilot recruitment/consent delays | M | M | Start recruitment in Increment 3; simple consent form; guide approval early | Nitin |
| R10 | Team skill gaps (Flutter/FastAPI/LLM) | M | M | Spikes in Inc 0; pair programming; small PRs | All |
| R11 | Schedule slip | M | M | Optional advisor dropped first; weekly burn-down review | Kunal |
| R12 | API key leaked in repo/APK | L | H | Key only in backend `.env`; `.gitignore`; GitHub secret scanning enabled | Kunal |
| R13 | Accidental SOS triggers | M | M | Hold-to-trigger / cancellable countdown; voice SOS asks confirmation | Tushar |
| R14 | Scam dataset licensing / real personal data | M | M | Use team-written synthetic messages and openly licensed sources; strip real numbers | Nitin |

L = likelihood, I = impact (H/M/L).

## 7. GitHub collaboration & contribution tracking

See `CONTRIBUTING.md` for the full rules. Summary:
- Protected `main`; changes only via PR with ≥ 1 approving review and green CI.
- Branches: `feature/<issue>-<slug>`, `fix/<issue>-<slug>`, `docs/<slug>`.
- Commits: Conventional Commits (`feat(sos): add SMS method channel`), each referencing an issue (`#12`).
- Contribution evidence for the CCA: GitHub Insights → Contributors, closed issues per assignee, PR reviews, and board export/screenshot. **Each member commits their own work from their own account.**

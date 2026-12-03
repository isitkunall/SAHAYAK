# SAHAYAK — A Multilingual AI Chatbot for Digital Inclusion and Scam Protection among the Elderly

> **Project status: Design baseline (v1.0 docs). No application code is implemented or tested yet.**
> Mini Project (BCS506) and Software Engineering CCA · Dept. of CSE, BMS Institute of Technology and Management, Bengaluru · 2026-27

SAHAYAK is a planned voice-first Android assistant for elderly and less-literate users. It answers spoken questions in English and Hindi in at most three short sentences, guides users through ten everyday phone tasks using prepared step-by-step content, explains whether a message looks like a scam, and provides offline medicine/bill reminders and a one-tap SOS that sends the user's location by SMS.

## Contents
[Problem](#problem-statement) · [Objectives](#objectives) · [Features](#features-and-status) · [Stack](#technology-stack) · [Architecture](#system-architecture) · [Diagrams](#diagrams) · [Repository](#repository-structure) · [Setup](#setup) · [API](#api) · [Testing](#testing) · [Security](#security-and-privacy) · [Evaluation](#evaluation-methodology) · [Deployment](#deployment) · [Team](#team) · [Licence](#licence-and-acknowledgements)

## Problem statement
Design a mobile chatbot that gives simple, non-technical, voice-first assistance to elderly and less-educated users for basic smartphone tasks, reminders, emergency help and protection against fraudulent messages and scams. Existing assistants expect fluent commands, LLM chatbots can invent menu steps, scam filters do not explain their decisions, help is scattered across apps, and cloud assistants send raw OTPs and stop working offline.

## Objectives
| | Objective |
|---|---|
| O1 | Voice-first chatbot (EN + HI), ≤ 3 short sentences as speech + large text; 10 guided tutorials |
| O2 | Explainable scam check with a one-sentence reason; OTPs and phone numbers masked before the LLM |
| O3 | Offline reminders with audible alerts; SOS location SMS ≤ 10 s in ≥ 9/10 trials; optional phone advisor |
| O4 | Pilot with 10–15 elderly users; detection and false-alarm rates on a labelled Indian scam set |

## Features and status
| Feature | Priority | Runs | Status |
|---|---|---|---|
| Voice assistant (STT/TTS, EN/HI, large text) | Core | Device + backend + LLM | Planned (Inc 1–2) |
| 10 curated tutorials | Core | Device (offline) | Planned (Inc 1) — tutorial list in `mobile/assets/tutorials/index.json` |
| PII masking (client + server) | Core | Device + backend | Planned (Inc 2) — test vectors in `datasets/pii_masking_cases.json` |
| Explainable scam check (3-level, never "Safe") | Core | Device + backend + LLM | Planned (Inc 2) |
| Offline reminders | Supporting | Device | Planned (Inc 3) |
| Emergency SOS by SMS | Supporting | Device (cellular) | Planned (Inc 3) |
| Evaluation framework | Supporting | Scripts + device log | Planned (Inc 4) |
| Smartphone advisor | Optional | Device | Only if time permits |

## Technology stack
| Layer | Technology | Why |
|---|---|---|
| Mobile | Flutter / Dart (Android 8–15), Riverpod, go_router | One codebase, accessible widgets, team familiarity |
| Speech | `speech_to_text`, `flutter_tts` (Android engines) | Native EN/HI support without extra cost |
| Local data | SQLite (`sqflite`), bundled JSON assets | Offline, private |
| Device services | `flutter_local_notifications`, `geolocator`, Kotlin `SmsManager` channel | Offline reminders and SOS |
| Backend | Python 3.12, FastAPI, Uvicorn, Pydantic v2, httpx | Typed validation, async LLM calls, auto OpenAPI |
| AI | External LLM API via provider adapter (provider TBD — U1) | Plain-language replies and scam explanations |
| Testing | `flutter_test`, `pytest`, `respx` | Unit/widget/API tests with mocked LLM |
| DevOps | Git, GitHub Projects, GitHub Actions, Docker | Tracking, CI, reproducible hosting |

## System architecture
Offline-first Flutter client + **stateless** FastAPI proxy. The LLM key lives only on the server; only masked text leaves the phone; tutorials, reminders and SOS never need the backend.

```mermaid
flowchart LR
    U[Elderly user] -->|voice / tap| APP[Flutter app<br/>UI · intent router · masking<br/>SQLite · notifications · SOS]
    APP -->|HTTPS, masked text| API[FastAPI backend<br/>/assist · /scam-check<br/>re-mask · rules · validation]
    API -->|prompt| LLM[External LLM API]
    APP -->|SMS, no internet| FAM[Family contact]
    APP -.->|speech| OS[Android speech engine]
```

Details: [`docs/design/architecture.md`](docs/design/architecture.md) · modules: [`docs/design/module-design.md`](docs/design/module-design.md).

## Diagrams
All sources are Mermaid files in [`docs/diagrams/`](docs/diagrams/) and render on GitHub in [`docs/diagrams/README.md`](docs/diagrams/README.md).

| Diagram | File |
|---|---|
| Process model, Gantt | `00-process-model.mmd`, `00-gantt.mmd` |
| DFD Level 0 / Level 1 | `01-dfd-level0.mmd`, `02-dfd-level1.mmd` |
| DFD Level 2 (scam check, SOS) | `03-dfd-level2-scam-check.mmd`, `04-dfd-level2-sos.mmd` |
| Sequence (scam check, SOS), SOS state | `05-…`, `06-…`, `07-state-sos.mmd` |
| Architecture, component, ER, deployment | `08-…`, `09-…`, `10-er-sqlite.mmd`, `11-deployment.mmd` |

Export to PNG for the report (requires Node.js):
```powershell
npx -y @mermaid-js/mermaid-cli -i docs/diagrams/02-dfd-level1.mmd -o docs/diagrams/png/02-dfd-level1.png -w 2000
```

## Repository structure
CCA folders (`requirements`, `planning`, `diagrams`, `report`, `presentation`) live under `docs/`.

```text
.
├── README.md · CONTRIBUTING.md · LICENSE · .gitignore
├── .github/
│   ├── workflows/{backend-ci,mobile-ci,docs-check}.yml
│   ├── ISSUE_TEMPLATE/{task,bug}.yml
│   └── pull_request_template.md
├── docs/
│   ├── requirements/SRS.md              # FR/NFR, feasibility, permissions
│   ├── planning/{process-model,project-plan}.md
│   ├── design/{architecture,module-design,api-spec,database-design,data-dictionary,security-privacy}.md
│   ├── diagrams/*.mmd + README.md       # generated index
│   ├── content/tutorial.schema.json
│   ├── ethics/ethics.md
│   ├── evaluation/evaluation-plan.md
│   └── report/{report-outline,cca-compliance-checklist,traceability,unresolved-decisions,references}.md
├── mobile/                               # Flutter app (to be created with `flutter create .`)
│   ├── README.md                         # planned lib/ layout, packages, manifest
│   └── assets/tutorials/index.json       # 10-tutorial allow-list
├── backend/                              # FastAPI (Increment 2)
│   ├── README.md · requirements*.txt · pyproject.toml · Dockerfile · .env.example
├── datasets/
│   ├── pii_masking_cases.json            # shared Dart/Python test vectors
│   └── scam_eval/messages.csv            # header only — team builds dataset
└── scripts/build_diagram_index.py
```

## Setup
### Prerequisites
Git · Flutter SDK (stable) + Android Studio + Android SDK 35 · Python 3.12 · two Android test phones (API 26+) with SIM · LLM provider API key (backend only).

### Backend
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
Copy-Item .env.example .env
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```
Environment variables are documented in [`backend/.env.example`](backend/.env.example) and [`docs/design/security-privacy.md`](docs/design/security-privacy.md#5-secrets-and-configuration).

### Mobile
```powershell
cd mobile
flutter create --org com.sahayakteam --project-name sahayak --platforms android .
flutter run --dart-define=API_BASE_URL=http://<LAN-IP>:8000/api/v1 --dart-define=APP_SHARED_TOKEN=dev-token-change-me
```

### Database initialisation
No manual step: the app creates `sahayak.db` (schema v1, [`docs/design/database-design.md`](docs/design/database-design.md)) on first launch via `sqflite` `onCreate`. There is no server database.

## API
| Method | Route | Purpose |
|---|---|---|
| GET | `/api/v1/health` | Liveness |
| POST | `/api/v1/assist` | ≤ 3-sentence reply + optional tutorial suggestion |
| POST | `/api/v1/scam-check` | `likely_scam` / `suspicious` / `no_obvious_signs` + one-sentence reason |

Full schemas and errors: [`docs/design/api-spec.md`](docs/design/api-spec.md). Swagger UI at `/docs` in development.

## Testing
```powershell
cd backend; pytest
cd mobile; flutter test
python scripts/build_diagram_index.py
```
CI (`.github/workflows`) runs lint + tests on every PR and skips jobs until the corresponding code exists. LLM calls are always mocked in tests. Device-level tests (reminders in airplane mode/reboot, SOS 10-trial test) are manual and documented in [`docs/evaluation/evaluation-plan.md`](docs/evaluation/evaluation-plan.md).

## Security and privacy
- LLM API key only on the backend; never in the APK or repository.
- OTPs, phone numbers, Aadhaar-like and card numbers, e-mails, UPI IDs and URL query strings masked on device **and** on server.
- No conversation or message content stored or logged; contacts, reminders and SOS log stay on the phone.
- Scam check never says "Safe"; every result includes "never share OTP/PIN — call 1930".
- SMS sending needs `SEND_SMS`, which Google Play restricts → pilot uses a side-loaded APK.

See [`docs/design/security-privacy.md`](docs/design/security-privacy.md) and [`docs/ethics/ethics.md`](docs/ethics/ethics.md).

## Evaluation methodology
Planned (no results yet): pilot study with 10–15 elderly participants (unaided task completion, observed difficulties); scam check detection rate and false-alarm rate on a frozen, labelled Indian scam test set; SOS ≥ 9/10 trials ≤ 10 s; reminder firing reliability. Protocol and consent template: [`docs/evaluation/evaluation-plan.md`](docs/evaluation/evaluation-plan.md).

## Deployment
Development: backend on a team laptop over LAN, debug APK. Pilot/demo: backend Docker container on a small cloud host with HTTPS (host TBD — U2), signed release APK distributed via GitHub Releases. Diagram: `docs/diagrams/11-deployment.mmd`.

## Limitations
Not an emergency service or a guaranteed scam detector; voice and AI need internet; EN/HI only; OEM battery savers may delay reminders; small pilot.

## Team
| Name | USN | Proposed role (to be confirmed) |
|---|---|---|
| Kunal Rai | 1BY24CS133 | Backend & AI integration |
| Shreyansh Kumar | 1TE24CS275 | Flutter UI, voice & accessibility |
| Tushar Moonka | 1BY24CS317 | Device services: SQLite, reminders, SOS |
| Nitin | 1TE24CS192 | QA, privacy masking & evaluation |

**Guide:** Dr. Ravi Hosur, Associate Professor, Dept. of CSE, BMSIT&M.
Repository: https://github.com/isitkunall/SAHAYAK · Project board: _add GitHub Projects URL_

## Licence and acknowledgements
MIT (see [`LICENSE`](LICENSE); decision U3). Literature that shaped the design is listed in [`docs/report/references.md`](docs/report/references.md). Third-party packages keep their own licences. SAHAYAK is not affiliated with WhatsApp, NPCI/UPI apps or any bank mentioned in tutorials.

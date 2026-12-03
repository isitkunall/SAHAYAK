# Requirements Traceability Matrix

> Report placement: Chapter 5 (end) or Appendix A. Used in the final consistency review.

| FR | Module | Architecture components | DFD process | API | SQLite / store | Verification |
|---|---|---|---|---|---|---|
| FR1 voice input EN/HI | M1 | SpeechService, AssistantController | 1.0 | — | D5 app_settings | Widget + device test |
| FR2 speech + large text | M1 | TtsService, Presentation | 1.0 | — | D5 | Widget test (200% scale), pilot |
| FR3 language/text/speech settings | M1 | Settings feature, SettingsRepository | 7.0 | — | D5 app_settings | Unit test |
| FR4 local intent routing | M1 | IntentRouter | 1.0 | — | D4 keywords | Unit test (≥ 40 cases) |
| FR5 ≤ 3-sentence general reply | M1 | AssistantController, ApiClient, AssistService, LLM adapter | 3.0 | `/assist` | — | pytest validator + API tests |
| FR6 offline message | M1 | ApiClient, AssistantController | 1.0 / 3.0 | — | — | Widget test (mock network error) |
| FR7 10 bundled tutorials | M2 | TutorialRepository, assets | 2.0 | — | D4 | docs-check schema CI + unit test |
| FR8 step-by-step player | M2 | TutorialController | 2.0 | — | D4 | Widget test, pilot |
| FR9 tutorial suggestion by allow-listed ID | M1/M2 | AssistService, ResponseValidator | 3.0 → 1.0 → 2.0 | `/assist` | D4 index | pytest (unknown ID → null) |
| FR10 client masking | M3 | PiiMasker (Dart) | 4.2 (and 3.0) | — | — | Shared vectors (Dart) |
| FR11 server masking, no content logs | M3 | PiiMasker (Py), logging middleware | 4.3 | `/assist`, `/scam-check` | — | Shared vectors (pytest), log test |
| FR12 paste/share input | M3 | ScamCheckScreen, share intent | 4.1 | — | — | Device test |
| FR13 3-level verdict + 1-sentence reason | M3 | ScamService, ResponseValidator | 4.5, 4.6 | `/scam-check` | D6 rules | pytest truth table |
| FR14 fixed safety advice | M3 | ScamCheckController, assets | 4.7 | — | D4 | Widget test |
| FR15 degraded rule-only mode | M3 | ScamService, ScamRules | 4.4, 4.6 | `/scam-check` (`degraded`) | D6 | pytest (LLM timeout mock) |
| FR16 reminder CRUD | M4 | ReminderController, ReminderRepository | 5.0 | — | D1 reminders | Unit tests |
| FR17 offline alert + spoken on open | M4 | NotificationService | 5.0 | — | D1 | Device test (airplane mode) |
| FR18 restore after reboot/update | M4 | NotificationService boot receiver | 5.0 | — | D1 | Device test (reboot) |
| FR19 contacts 1–5 | M5 | ContactRepository | 7.0 | — | D2 emergency_contacts | Unit tests (constraints) |
| FR20 SOS trigger with cancel | M5 | SosController, IntentRouter | 6.1 | — | — | State-machine unit tests |
| FR21 location + SMS ≤ 10 s | M5 | LocationService, SmsChannel | 6.2–6.4 | — | D2 | 10-trial device test |
| FR22 no-location / failure fallback | M5 | SosController, url_launcher | 6.2, 6.4 | — | — | Unit + device test |
| FR23 SOS event log | M5 | SosLogRepository | 6.5 | — | D3 sos_events, sos_dispatches | Unit test |
| FR24 consent + just-in-time permissions | M1 | Onboarding, permission_handler | 7.0 | — | D5 consent_ai | Widget test, review |
| FR25 evaluation tooling | M6 | `backend/eval`, SOS log export | 8.0 | `/scam-check` (`source=eval`) | D3, dataset CSV | Script run on frozen test set |
| FR26 advisor (optional) | M7 | AdvisorController, phones.json | — (optional) | — | asset | Widget test |

## Reverse check

| Item | Covered by |
|---|---|
| DFD processes 1.0–8.0 | all appear above |
| Data stores D1–D6 | D1 FR16–18 · D2 FR19–22 · D3 FR23, FR25 · D4 FR4, FR7–9, FR14 · D5 FR1–3, FR24 · D6 FR13, FR15 |
| API endpoints | `/assist` FR5, FR9, FR11 · `/scam-check` FR11, FR13, FR15, FR25 · `/health` operational (app start-up check, NFR8 monitoring) |
| SQLite tables (ER) | reminders D1 · emergency_contacts D2 · sos_events + sos_dispatches D3 · app_settings D5 |
| NFRs | NFR1–2 M1/M2 · NFR3–4 M3 · NFR5 M2/M4/M5 · NFR6 M5 · NFR7 M4 · NFR8 API · NFR9 security · NFR10 test devices · NFR11 CI · NFR12 l10n |

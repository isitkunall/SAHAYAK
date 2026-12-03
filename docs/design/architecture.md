# System Architecture

> Report placement: Chapter 5.4 (Architecture diagram and design explanation).
> Diagrams: `docs/diagrams/08-architecture.mmd` (Fig. 5.8), `09-component.mmd` (Fig. 5.9), `11-deployment.mmd` (Fig. 5.11).

## 1. Architectural style and key decisions

**Style:** offline-first mobile client + thin, **stateless** backend proxy (layered client, 3-layer backend: router → service → adapter).

| # | Decision | Rationale | Rejected alternative |
|---|---|---|---|
| AD1 | LLM is called **only from the backend** | API key never ships in the APK; server-side masking, validation and rate limiting | Direct app→LLM calls (key extractable from APK) |
| AD2 | Backend is **stateless, no database** | Nothing needs to be stored server-side; less PII risk; trivially restartable | Server DB for chat history (privacy risk, no requirement) |
| AD3 | Tutorials are **bundled JSON assets**, not LLM output and not a backend endpoint | Synopsis requires non-invented steps; works offline; reviewable in Git | LLM-generated steps (hallucination), backend CMS (unnecessary) |
| AD4 | **Local intent router** runs before any network call | SOS, reminders and tutorials must work offline and instantly | LLM-based intent detection for everything (fails offline, slow) |
| AD5 | **Masking twice** (Dart client, Python server) from **one shared test-vector file** | Defence in depth; parity proven by tests | Server-only masking (raw PII would cross the network) |
| AD6 | Scam verdict = **rules + LLM, three levels, never "Safe"** | Explainability + uncertainty; graceful degradation when LLM fails | Binary safe/unsafe from LLM only |
| AD7 | SOS SMS via **own Kotlin MethodChannel** to `SmsManager` | Reliable "sent" callback for latency measurement; maintained code | Unmaintained third-party SMS plugins; `sms:` intent only (needs user tap → misses 10 s target) |
| AD8 | Reminder audio = **bundled pre-recorded clips** as notification sound; TTS on open | TTS cannot run reliably when the app is killed | TTS at alarm time from background isolate (unreliable across OEMs) |
| AD9 | State management: **Riverpod**; navigation: **go_router**; HTTP: **Dio** | Testable, well documented, common in Flutter teams | BLoC (more boilerplate for a student team) |
| AD10 | LLM access through a **provider adapter** interface | Provider not yet chosen; swap without touching services | Hard-wiring one vendor SDK across services |

## 2. Layers

| Layer | Runs on | Components | Technology |
|---|---|---|---|
| Presentation | Phone | Home, Conversation, Tutorial player, Scam check, Reminders, SOS, Contacts, Settings/Onboarding | Flutter widgets, Material 3 high-contrast theme, ARB l10n (EN/HI) |
| Application | Phone | IntentRouter, AssistantController, TutorialController, ScamCheckController, ReminderController, SosController (state machine) | Dart, Riverpod |
| Device services | Phone | SpeechService, TtsService, PiiMasker, ApiClient, NotificationService, LocationService, SmsChannel | `speech_to_text`, `flutter_tts`, `dio`, `flutter_local_notifications`, `timezone`, `geolocator`, Kotlin `SmsManager` |
| Local data | Phone | SQLite DB, bundled assets | `sqflite`, JSON assets, audio clips |
| Backend API | Server | Middleware, routers `/health`, `/assist`, `/scam-check` | FastAPI, Pydantic v2, Uvicorn |
| Backend services | Server | AssistService, ScamService, PiiMasker, ScamRules, PromptBuilder, ResponseValidator | Python 3.12 |
| AI integration | Server → external | LlmClient (provider adapter) | `httpx` async, provider REST API |
| External | Internet / device | LLM API, Google/OEM speech services, GNSS, cellular SMS | — |

## 3. Where each operation executes

| Operation | Local only | Needs backend | Needs other internet service |
|---|---|---|---|
| Speech-to-text | Engine on device | — | Usually yes (Google speech) unless offline pack installed |
| Text-to-speech | ✔ (installed voices) | — | — |
| Intent routing (SOS/reminder/tutorial keywords) | ✔ | — | — |
| Tutorials | ✔ | — | — |
| General assistant reply | — | ✔ `/assist` | ✔ LLM API |
| PII masking | ✔ (first pass) | ✔ (second pass) | — |
| Scam check | Input + masking + advice | ✔ `/scam-check` | ✔ LLM (degrades to rules if down) |
| Reminders (CRUD, alerts) | ✔ | — | — |
| SOS (location + SMS) | ✔ | — | Cellular network only (not internet) |
| Contacts, settings, consent | ✔ | — | — |
| Scam evaluation | — | ✔ (script calls API) | ✔ LLM |
| SOS evaluation | ✔ (log export) | — | — |
| Optional advisor | ✔ (curated catalogue) | — | — |

## 4. Communication

- App ↔ backend: REST/JSON over HTTPS, base path `/api/v1`, headers `X-App-Token` (shared token, see security), `X-Install-Id` (random UUID generated at install, used only for rate limiting), `Accept-Language`.
- Backend ↔ LLM: HTTPS via provider adapter; JSON/structured output mode; timeout 12 s; no retries for `/assist` (latency), one retry on HTTP 429/5xx for evaluation runs only.
- Flutter ↔ Android: `MethodChannel("sahayak/sms")` with methods `sendSms(phone, body) -> {status, errorCode}` and `canSendSms() -> bool`.
- No push notifications, no websockets, no background sync.

## 5. Deployment environment

| Environment | Backend | App | Notes |
|---|---|---|---|
| Development | `uvicorn --reload` on team laptop, LAN | Debug build; `network_security_config` permits cleartext to LAN IP **in debug only** | `.env` from `.env.example` |
| Pilot / demo | Docker container on one small cloud VM or PaaS with managed TLS (provider = unresolved decision) | Signed release APK distributed via GitHub Releases / USB install | `LLM_API_KEY` as platform secret |
| CI | GitHub Actions (ubuntu-latest) | `flutter analyze`, `flutter test`; backend `ruff`, `pytest` | No secrets needed; LLM mocked in tests |

## 6. Scalability — capabilities and limitations

| Aspect | Capability | Limitation / bottleneck |
|---|---|---|
| Backend | Stateless → horizontal scaling behind a load balancer; async I/O handles many concurrent LLM waits | In-memory rate limiter is per-instance (needs Redis if scaled out) |
| LLM | Provider scales | **Main bottleneck**: per-key rate limits, latency (seconds), cost per request |
| Device features | Reminders/SOS/tutorials scale with users at zero server cost | SMS cost on user; OEM background limits |
| Data | No server data growth | No cross-device sync or backup (by design) |
| Content | Tutorials updated only by app release | No remote content updates (accepted for pilot) |
| Pilot load | 10–15 users ≈ < 1 req/s | Far below any single-instance limit |

## 7. Architectural critique of the original proposal (resolved here)

| Issue in proposal | Risk | Resolution |
|---|---|---|
| Deck flow sends "Tutorial" queries to the FastAPI server and LLM | Tutorials fail offline; LLM may invent steps | Tutorials fully local (AD3); LLM may only suggest a tutorial ID |
| "Safe / unsafe" binary verdict | Over-trust; false "safe" on new scams | Three-level verdict, never "Safe" (AD6) |
| "Spoken alert" reminders offline | TTS in killed app is unreliable | Bundled audio clip + TTS on open (AD8) |
| "Voice SOS" | Implies always-listening | In-app voice command only, with confirmation |
| SOS "within 10 s" | Cold GPS fix can take > 10 s | Last-known first, 5 s timeout, send without location if needed |
| SMS from app | Play Store restriction | Side-loaded APK; documented limitation |
| Synopsis: "regional language (Hindi or Kannada)"; deck: Hindi | Scope ambiguity | Hindi in scope; Kannada future scope (requires team/guide confirmation) |

# SAHAYAK — Software Requirements Specification (SRS)

| Item | Value |
|---|---|
| Project | SAHAYAK: A Multilingual AI Chatbot for Digital Inclusion and Scam Protection among the Elderly |
| Institution | Dept. of CSE, BMS Institute of Technology and Management, Bengaluru (2026-27) |
| Guide | Dr. Ravi Hosur |
| Team | Kunal Rai (1BY24CS133), Shreyansh Kumar (1TE24CS275), Tushar Moonka (1BY24CS317), Nitin (1TE24CS192) |
| Document status | Design baseline v1.0 — **no feature is implemented yet** |
| Sources | Synopsis (01/10/2026), Review-1 deck, CCA Team Project Guidelines |

> Report placement: Chapter 1 (Introduction) and Chapter 2 (Requirements).

---

## 1. Introduction

### 1.1 Problem statement
Design a mobile chatbot that gives simple, non-technical, voice-first assistance to elderly and less-educated users for basic smartphone tasks, reminders, emergency help and protection against fraudulent messages and scams (Synopsis, Review-1 slide 4).

Gaps identified in existing approaches (from the synopsis): (1) assistants built for fluent, expert users; (2) LLM answers that invent menu steps; (3) scam filters that do not explain why; (4) help scattered across apps; (5) raw OTPs/phone numbers sent to cloud models and assistants that stop working offline.

### 1.2 Objectives
| ID | Objective | Measured by |
|---|---|---|
| O1 | Voice-first Android chatbot (English + Hindi), replies ≤ 3 short non-technical sentences as speech + large text; guides 10 everyday tasks | Pilot: share of tasks completed unaided |
| O2 | Explainable scam check with a one-sentence reason; OTPs and phone numbers masked before any LLM call | Detection rate, false-alarm rate, masking coverage |
| O3 | Offline utilities: spoken medicine/bill reminders; one-tap/voice SOS with location SMS ≤ 10 s in ≥ 9/10 trials; optional phone advisor | Reminder firing tests, SOS trial log |
| O4 | Evaluation: pilot with 10–15 elderly users; labelled Indian scam set | Evaluation report |

### 1.3 Scope
**In scope:** Android app (Flutter), stateless FastAPI backend, external LLM API, English + Hindi, 10 curated tutorials, scam check of pasted/shared text and links, offline reminders, SOS SMS, evaluation tooling.
**Out of scope:** iOS; call screening/interception of incoming SMS or calls; automatic reading of the user's SMS inbox; opening/visiting suspicious URLs; payments performed by the app; always-listening wake word; user accounts or cloud sync; medical advice; Play Store publication (see §6.3).

### 1.4 Stakeholders
| Stakeholder | Interest |
|---|---|
| Elderly / less-literate user (primary user) | Simple voice help, safety, independence |
| Family member / emergency contact | Receives SOS SMS; may help with first-time setup |
| Pilot participants and caregivers | Informed consent, privacy, low burden |
| Development team (4 students) | Feasible scope, demonstrable increments |
| Project guide and CCA evaluators | Correct SE process, models, ethics |
| LLM API provider | Terms of use, quota, data handling |
| Cybercrime helpline (1930) / cybercrime.gov.in | Referenced as official reporting channels (no integration) |

### 1.5 User roles
SAHAYAK has **one runtime role: the User**. There is no login and no admin UI. A **Setup Helper** (family member) is not a separate role — they use the same screens to add contacts and reminders. The **Evaluator** (team member) runs offline evaluation scripts; this is a development-time role, not an app role.

---

## 2. Feature prioritisation

| Priority | Features |
|---|---|
| **Mandatory core** | Voice assistant (STT/TTS, EN+HI, ≤3 sentences, large text); 10 curated tutorials; explainable scam check; client + server PII masking |
| **Supporting (mandatory per synopsis O3/O4)** | Offline reminders; emergency SOS; emergency-contact management; settings/consent onboarding; evaluation framework |
| **Optional enhancement** | Smartphone advisor (4 questions) — only if time permits |
| **Future scope** | Kannada (synopsis mentions "Hindi or Kannada"); on-device LLM / offline assistant; iOS; incoming-SMS auto-scan; caregiver dashboard; Play Store release with SMS-policy compliance |

---

## 3. Functional requirements

Deck FR1–FR6 (Review-1, slide 10) are refined into the IDs below. Traceability: deck FR1 → FR1–FR3; FR2 → FR4–FR6; FR3 → FR7–FR9; FR4 → FR10–FR11; FR5 → FR12–FR13; FR6 → FR14–FR17.

### 3.1 Voice assistant and accessibility (Module M1)
| ID | Requirement | Priority |
|---|---|---|
| FR1 | The app shall accept spoken input in English and Hindi via a single large microphone button, and show the recognised text for confirmation. | Core |
| FR2 | The app shall present every assistant reply both as speech (TTS in the selected language) and as large on-screen text, with "Repeat" and "Stop" controls. | Core |
| FR3 | The user shall be able to choose the app language (English/Hindi), text size (min. 3 steps) and speech rate; choices persist locally. | Core |
| FR4 | The app shall route a query locally before any network call: SOS phrases → SOS (M5), reminder phrases → Reminders (M4), tutorial phrases → Tutorials (M2), otherwise → general assistant (backend). | Core |
| FR5 | For general questions the app shall obtain a reply from the backend `/assist` endpoint; the reply shall contain at most **three short, non-technical sentences**. | Core |
| FR6 | When the backend or internet is unavailable, the app shall say so in one plain sentence and offer the offline features (tutorials, reminders, SOS). | Core |

### 3.2 Tutorials (Module M2)
| ID | Requirement | Priority |
|---|---|---|
| FR7 | The app shall ship **10 curated tutorials** as bundled, version-controlled content (EN + HI) — never generated by the LLM at runtime. | Core |
| FR8 | Tutorials shall be presented one step at a time with spoken text and controls Next / Repeat / Back / Exit (buttons and voice). | Core |
| FR9 | The general assistant may *suggest* a tutorial only by an ID from the fixed allow-list; the steps always come from local content. | Core |

### 3.3 PII masking and scam check (Module M3)
| ID | Requirement | Priority |
|---|---|---|
| FR10 | Before any text leaves the device, the app shall mask OTPs and phone numbers (plus Aadhaar-like numbers, card numbers, e-mail addresses, UPI IDs and URL query strings) with typed placeholders, e.g. `[OTP]`, `[PHONE]`. | Core |
| FR11 | The backend shall re-apply the same masking rules to every inbound text (defence in depth) and shall never log message content. | Core |
| FR12 | The user shall be able to submit a message or link for checking by pasting it or by sharing it to SAHAYAK from another app (Android share sheet). | Core |
| FR13 | The scam check shall return one of three verdicts — **Likely scam / Suspicious / No obvious scam signs** — with a **one-sentence plain-language reason**, spoken and shown. It shall never display "Safe" or guarantee safety. | Core |
| FR14 | Every verdict shall include fixed safety advice (never share OTP/PIN; report at helpline 1930 / cybercrime.gov.in) taken from local content, not from the LLM. | Core |
| FR15 | If the LLM is unavailable, the backend shall return a rule-based verdict flagged as `degraded`, and the app shall state that the check was limited. | Core |

### 3.4 Reminders (Module M4)
| ID | Requirement | Priority |
|---|---|---|
| FR16 | The user shall create, view, edit, enable/disable and delete medicine and bill reminders (title, type, time, repeat: once/daily/weekly/monthly). | Supporting |
| FR17 | Reminders shall be stored in local SQLite and scheduled as local notifications that fire **without internet**, with a distinctive alert sound and a pre-recorded spoken clip; the reminder text is read aloud by TTS when the notification is opened. | Supporting |
| FR18 | Scheduled reminders shall be restored after device reboot and after app update. | Supporting |

### 3.5 Emergency SOS (Module M5)
| ID | Requirement | Priority |
|---|---|---|
| FR19 | The user shall manage 1–5 emergency contacts (name, phone, priority) stored locally. | Supporting |
| FR20 | SOS shall be triggered by a large SOS button (press-and-hold 2 s or tap + 5 s cancellable countdown) or by an in-app voice command ("help", "bachao", "SOS"), always with a short cancel window. | Supporting |
| FR21 | On trigger, the app shall obtain a location fix (last-known immediately, fresh fix with ≤ 5 s timeout) and send an SMS containing a Google Maps link, accuracy and timestamp to all contacts directly via the device SMS service — no internet required. | Supporting |
| FR22 | If no location is available within the timeout, the SMS shall still be sent without coordinates ("location unavailable"). If direct sending fails, the app shall open the SMS composer pre-filled as a fallback and offer to call the first contact. | Supporting |
| FR23 | Each SOS event shall be logged locally (trigger time, dispatch time, latency, location source, per-contact status) for reliability evaluation. | Supporting |

### 3.6 Settings, consent and evaluation
| ID | Requirement | Priority |
|---|---|---|
| FR24 | On first launch the app shall show a plain-language privacy notice (spoken + text) and obtain consent for sending masked text to the AI service; permissions are requested just-in-time with an explanation. | Supporting |
| FR25 | The evaluation framework shall (a) compute detection rate and false-alarm rate of the scam check over a labelled CSV dataset, (b) export the SOS trial log, and (c) provide a pilot task sheet. | Supporting |
| FR26 | *(Optional)* A smartphone advisor asks 4 questions (budget, camera, battery, size/usage) and lists matching phones from a curated local catalogue. | Optional |

---

## 4. Non-functional requirements

| ID | Category | Requirement (measurable) |
|---|---|---|
| NFR1 | Usability | Body text ≥ 20 sp (default) scalable to ≥ 32 sp; touch targets ≥ 64 dp; max 3 primary actions per screen; contrast ≥ 4.5:1 (WCAG 2.1 AA). |
| NFR2 | Usability | Assistant reply ≤ 3 sentences, each ≤ 20 words (EN) / ≤ 25 words (HI); scam reason exactly 1 sentence ≤ 25 words; no jargon (validated server-side). |
| NFR3 | Privacy | 100% of masking test vectors pass on both client (Dart) and server (Python) using one shared test file. |
| NFR4 | Privacy | No message content persisted on device or server; backend logs only request ID, endpoint, status, latency. |
| NFR5 | Offline | Tutorials, reminders, SOS, contacts and settings fully usable in airplane mode (SOS needs cellular SMS service). |
| NFR6 | Reliability | SOS SMS dispatch (SmsManager "sent" callback) within 10 s of trigger confirmation in ≥ 9 of 10 trials. |
| NFR7 | Reliability | Reminder fires within ±1 min of scheduled time in ≥ 95% of test cases on the 2 test devices with battery optimisation disabled. |
| NFR8 | Performance | `/assist` and `/scam-check` p90 end-to-end ≤ 8 s on 4G (assumption: LLM latency ≤ 5 s); client timeout 20 s. |
| NFR9 | Security | LLM API key only on the backend (never in the APK or repo); HTTPS for all non-development traffic; request size ≤ 2 000 chars; rate limit 20 req/min per install ID. |
| NFR10 | Compatibility | Android 8.0 (API 26) to Android 15 (API 35); tested on ≥ 2 physical devices from different OEMs. |
| NFR11 | Maintainability | Feature-first Flutter structure; backend routers/services/schemas separation; CI runs lint + tests on every PR. |
| NFR12 | Localisation | All UI strings, tutorials and safety advice available in EN and HI via ARB/JSON files; no hard-coded strings. |

---

## 5. Assumptions and constraints

| ID | Type | Statement |
|---|---|---|
| A1 | Assumption | Target devices have Google speech services (or an equivalent recogniser) installed; Hindi STT generally needs internet unless the offline language pack is downloaded. |
| A2 | Assumption | Users have a SIM with SMS balance for SOS. |
| A3 | Assumption | An LLM API with JSON/structured output and Hindi capability is available within the team's budget (provider not yet chosen — see unresolved decisions). |
| A4 | Assumption | Backend is hosted on one small cloud instance or a team laptop during demos; no high availability. |
| A5 | Assumption | The app is distributed as a side-loaded APK for the pilot, not via Play Store. |
| C1 | Constraint | Fixed stack: Flutter, FastAPI, SQLite, external LLM API. |
| C2 | Constraint | Four-member student team; one semester. |
| C3 | Constraint | Pilot with human participants requires informed consent and guide approval (and institutional ethics approval if the institute requires it). |
| C4 | Constraint | Android background-execution, exact-alarm and SMS policies (see §6). |

---

## 6. Feasibility analysis

### 6.1 Technical feasibility
| Capability | Feasible? | Implementation requirement | Platform restriction / limitation |
|---|---|---|---|
| STT EN/HI | Yes | `speech_to_text` (Android `SpeechRecognizer`) | Online in most configurations; accuracy on elderly speech and accents is a known risk; foreground only. |
| TTS EN/HI | Yes | `flutter_tts` | Hindi voice must be installed in the device TTS engine; check at onboarding. |
| Local DB | Yes | `sqflite` | — |
| Offline reminders | Yes, with care | `flutter_local_notifications` `zonedSchedule`, `timezone`, boot receiver | Android 12+: exact alarms need `SCHEDULE_EXACT_ALARM` (user-granted; denied by default on Android 14 for new installs) — fall back to inexact. Android 13+: `POST_NOTIFICATIONS` runtime permission. OEM battery savers (Xiaomi, Oppo, Vivo, Realme) may delay/kill — onboarding must guide user to whitelist. |
| Spoken reminder when app is closed | **Partly** | Bundle short pre-recorded EN/HI audio clips as custom notification sounds ("Medicine time", "Bill reminder") | Running TTS from a killed app at alarm time is unreliable; full TTS of the reminder text happens when the user taps the notification. |
| SOS SMS without user tap | Yes (side-load) | Kotlin `MethodChannel` → `SmsManager.sendTextMessage` with sent `PendingIntent`; `SEND_SMS` permission | **Google Play restricts `SEND_SMS` to default SMS apps / approved exceptions** — acceptable for pilot APK, blocks Play release. Third-party Flutter SMS plugins are poorly maintained → own platform channel recommended. |
| Location within 10 s | Mostly | `geolocator`: last-known first, fresh fix with 5 s timeout | Cold GPS fix indoors may exceed 10 s → send last-known/“unavailable” rather than wait. |
| Voice-triggered SOS | Only in foreground | Local keyword match on STT output | No background hot-word listening (battery, privacy, OS limits). |
| Share-to-app for scam check | Yes | Android `ACTION_SEND` text intent filter + `receive_sharing_intent` | Text only (no images/OCR in scope). |
| LLM scam explanation | Yes | Backend LLM client with structured output | Accuracy not guaranteed; needs validation and fallback. |

### 6.2 Operational feasibility
Voice-first UI and large text address the target group; the pilot (10–15 users) checks real usability. Initial setup (contacts, permissions) likely needs a family member — documented as an accepted limitation.

### 6.3 Economic feasibility
Open-source tooling; costs are the LLM API (estimated low for a pilot: few hundred requests) and an optional small cloud instance (free tier possible). SMS cost is borne by the user's plan. **Exact LLM pricing must be checked by the team for the chosen provider.**

### 6.4 Schedule feasibility
Feasible within one semester if the optional advisor is deferred and the team keeps the incremental plan in `docs/planning/project-plan.md`.

---

## 7. Android permissions

| Permission | Module | Request timing | Notes |
|---|---|---|---|
| `INTERNET` | M1, M3 | install-time | Normal permission |
| `RECORD_AUDIO` | M1 | first mic tap | Runtime |
| `POST_NOTIFICATIONS` | M4 | first reminder (API 33+) | Runtime |
| `SCHEDULE_EXACT_ALARM` | M4 | first reminder (API 31+) | Special access via settings; fallback inexact |
| `RECEIVE_BOOT_COMPLETED` | M4 | install-time | Reschedule after reboot |
| `VIBRATE` | M4 | install-time | — |
| `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` | M5 | SOS setup (not at SOS time) | Foreground only — no background location needed |
| `SEND_SMS` | M5 | SOS setup | Play-policy restricted (side-load only) |
| `CALL_PHONE` *(optional)* | M5 | SOS setup | Only if "call first contact" is implemented; else use dialer intent (no permission) |

Not requested: `READ_SMS`, `RECEIVE_SMS`, `READ_CONTACTS` (contacts typed or picked via system picker intent), background location.

---

## 8. Failure scenarios and fallbacks (summary)

| Scenario | Fallback |
|---|---|
| No internet / backend down | Plain message + offer offline features; tutorials, reminders, SOS unaffected |
| STT fails / no speech | Re-prompt once; show large "Type instead" option |
| Hindi TTS voice missing | Show text, prompt to install voice data during onboarding |
| LLM timeout / invalid output | `/assist`: generic safe fallback sentence; `/scam-check`: rule-based verdict with `degraded=true` |
| LLM reply > 3 sentences | Server truncates to 3 sentences after validation |
| Permission denied (SMS/location) | SOS falls back to pre-filled SMS composer / dialer; warning badge on SOS card |
| Exact alarm denied | Inexact scheduling with on-screen warning |
| No emergency contacts | SOS button prompts to add a contact; dialer to 112 offered |
| SMS send failure (no SIM/balance) | Composer fallback + dial 112 option; event logged as failed |

Detailed design: `docs/design/module-design.md`.

---

## 9. Risk identification

See `docs/planning/project-plan.md` §6 (risk register with mitigation).

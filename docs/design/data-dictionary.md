# Data Dictionary

> Report placement: Chapter 5.2 (after the DFDs). Covers every data flow and data store in `01-dfd-level0.mmd`, `02-dfd-level1.mmd`, `03-dfd-level2-scam-check.mmd` and `04-dfd-level2-sos.mmd`.
> Notation (DeMarco): `=` is composed of, `+` and, `[a | b]` one of, `{x}` repetition, `(x)` optional, `n{x}m` between n and m repetitions, `* … *` comment.

## 1. External entities

| ID | Entity | Description |
|---|---|---|
| E1 | Elderly User | Primary user of the Android app (and setup helper) |
| E2 | Emergency Contact | Family member's phone number receiving SOS SMS |
| E3 | External LLM API | Third-party large language model service reached only from the backend |
| E4 | Location Provider | Android fused location / GNSS |
| E5 | Device Speech Engine | Android speech recogniser and TTS engine |
| E6 | Evaluator | Team member running evaluation scripts and trials |

## 2. Processes

| ID | Name | Level | Runs on |
|---|---|---|---|
| 0 | SAHAYAK System | 0 | — |
| 1.0 | Handle Voice Interaction & Route Intent | 1 | Device |
| 2.0 | Provide Tutorial Guidance | 1 | Device |
| 3.0 | Answer General Query | 1 | Device + backend |
| 4.0 | Check Message for Scam | 1 | Device + backend |
| 4.1 | Capture Message | 2 | Device |
| 4.2 | Mask PII on Device | 2 | Device |
| 4.3 | Validate & Re-mask | 2 | Backend |
| 4.4 | Extract Rule Signals | 2 | Backend |
| 4.5 | Classify & Explain via LLM | 2 | Backend |
| 4.6 | Combine & Validate Verdict | 2 | Backend |
| 4.7 | Attach Safety Advice | 2 | Device |
| 5.0 | Manage Reminders | 1 | Device |
| 6.0 | Trigger Emergency SOS | 1 | Device |
| 6.1 | Confirm Trigger | 2 | Device |
| 6.2 | Acquire Location | 2 | Device |
| 6.3 | Compose SOS Message | 2 | Device |
| 6.4 | Dispatch SMS | 2 | Device |
| 6.5 | Record Event & Report Status | 2 | Device |
| 7.0 | Manage Contacts & Settings | 1 | Device |
| 8.0 | Evaluate System | 1 | Team laptop (scripts) + device log export |

## 3. Data stores

| ID | Store | Composition | Implementation |
|---|---|---|---|
| D1 | Reminders | `{reminder record}` | SQLite `reminders` |
| D2 | Emergency Contacts | `1{contact record}5` | SQLite `emergency_contacts` |
| D3 | SOS Event Log | `{SOS event}` | SQLite `sos_events` + `sos_dispatches` |
| D4 | Local Content | `10{tutorial content} + safety advice + intent keywords` | Bundled JSON assets |
| D5 | App Settings | `{settings record}` | SQLite `app_settings` |
| D6 | Scam Rule Set | `rules version + {rule}` | `backend/app/scam/rules_v1.json` |

## 4. Data flows

| Data flow | From → To | Composition |
|---|---|---|
| voice query / typed query | E1 → 1.0 | `[audio stream | query text]` |
| audio for recognition / text to speak | 1.0 → E5 | `[audio stream + locale | response text + locale + speech rate]` |
| recognised text / synthesised speech | E5 → 1.0 | `[query text | speech audio]` |
| language & accessibility prefs | D5 → 1.0 | `language + text scale + speech rate` |
| spoken & large-text response | 1.0 → E1 | `response text + speech audio` *response text = [assistant reply | tutorial step | scam verdict | offline notice]* |
| tutorial request | 1.0 → 2.0 | `tutorial id + language` |
| tutorial content | D4 → 2.0 | `tutorial id + title + 3{step}15 + verified on` |
| tutorial step | 2.0 → 1.0 | `step number + step text + (image ref)` |
| general query | 1.0 → 3.0 | `query text + language + 0{turn}4` |
| language | D5 → 3.0 | `["en" | "hi"]` |
| masked prompt | 3.0/4.5 → E3 | `system instructions + masked text + (rule signals) + output schema` |
| LLM response | E3 → 3.0/4.5 | `JSON text` *parsed into assistant reply or LLM verdict* |
| assistant reply | 3.0 → 1.0 | `reply text + (suggested tutorial id) + fallback flag` |
| message to check | E1 → 4.0 / 4.1 | `message text` *1–2000 chars; pasted or shared; may contain URL* |
| raw message | 4.1 → 4.2 | `message text + language + source` |
| masked message | 4.2 → 4.3 | `masked text + language + source` *sent over HTTPS* |
| test message | 8.0 → 4.0 / 4.3 | `masked text + language + source="eval" + dataset id` |
| validated masked text | 4.3 → 4.4, 4.5 | `masked text + masked entity counts` |
| scam rules | D6 → 4.0 / 4.4 | `rules version + {rule code + keywords + weight}` |
| rule signals | 4.4 → 4.6 | `{signal code} + rule score` |
| LLM verdict | 4.5 → 4.6 | `label + reason` |
| final verdict | 4.6 → 4.7 | `verdict + reason + {signal code} + degraded flag` |
| test verdict | 4.6 / 4.0 → 8.0 | `dataset id + verdict + {signal code} + degraded flag` |
| safety advice | D4 → 4.0 / 4.7 | `advice text (EN/HI)` |
| scam verdict | 4.0 / 4.7 → 1.0 | `final verdict + safety advice` |
| reminder intent | 1.0 → 5.0 | `reminder type` |
| reminder details | E1 → 5.0 | `title + reminder type + time of day + start date + repeat rule + (weekday) + (day of month) + (notes)` |
| reminder record | 5.0 ↔ D1 | `reminder id + reminder details + is enabled + created at + updated at` |
| reminder alert | 5.0 → E1 | `notification title + alert sound clip + (spoken reminder text)` |
| SOS trigger | E1 → 6.0 / 6.1 | `trigger type + trigger time` |
| voice SOS command | 1.0 → 6.0 / 6.1 | `trigger type="voice" + trigger time` |
| confirmed trigger | 6.1 → 6.2, 6.5 | `trigger type + triggered at + confirmed at` |
| emergency contacts | D2 → 6.0 / 6.3 | `1{contact record}5` |
| location fix | E4 → 6.0 / 6.2 | `latitude + longitude + accuracy + fix time` |
| location record | 6.2 → 6.3 | `[location fix + location source | location source="none"]` |
| SMS payload | 6.3 → 6.4 | `1{phone number + SMS body}5` |
| SOS SMS | 6.0 / 6.4 → E2 | `SMS body` *"SAHAYAK SOS: … Location: maps link …"* |
| dispatch results | 6.4 → 6.5 | `1{contact id + dispatch status + (error code) + (sent at)}5` |
| SOS event | 6.0 / 6.5 → D3; D3 → 8.0 | `SOS event record + {dispatch record}` |
| SOS status | 6.0 / 6.5 → E1 | `[countdown | sending | sent | partial | failed | cancelled | no contacts] + sent count` |
| contact details, settings & consent | E1 → 7.0 | `[contact details | setting key + value | consent decision]` |
| contact record | 7.0 → D2 | `contact id + name + phone number + priority + created at` |
| settings record | 7.0 → D5 | `setting key + value + updated at` |
| labelled scam dataset | E6 → 8.0 | `{dataset id + message text + language + label + category + source + licence}` |
| evaluation report | 8.0 → E6 | `scam metrics + SOS reliability metrics + reminder test results` |

## 5. Data elements

| Element | Type / format | Valid values / constraints |
|---|---|---|
| language | string | `en`, `hi` |
| query text | string | 1–500 chars |
| message text | string | 1–2000 chars |
| masked text | string | message text with placeholders `[OTP]`, `[PHONE]`, `[AADHAAR]`, `[CARD]`, `[EMAIL]`, `[UPI_ID]`, `?[PARAMS]` |
| masked entity counts | map string→int | keys = placeholder types |
| turn | object | role ∈ {user, assistant} + text ≤ 500 chars |
| reply text | string | ≤ 3 sentences; each ≤ 20 words (EN) / 25 (HI) |
| tutorial id | string | one of 10 allow-listed IDs, e.g. `video_call_whatsapp` |
| step | object | number + text (≤ 30 words) + optional image ref |
| verdict | enum | `likely_scam`, `suspicious`, `no_obvious_signs` |
| reason | string | exactly 1 sentence, ≤ 25 words, not containing "safe/guaranteed/100%" |
| signal code | enum | see module-design M3b rule list |
| degraded flag | bool | true when LLM unavailable |
| fallback flag | bool | true when template reply used in `/assist` |
| reminder type | enum | `medicine`, `bill` |
| time of day | string | `HH:MM`, 24 h |
| repeat rule | enum | `once`, `daily`, `weekly`, `monthly` |
| weekday | int | 1 (Mon)–7 (Sun), weekly only |
| day of month | int | 1–28, monthly only |
| phone number | string | E.164, default country +91 |
| priority | int | 1–5, unique |
| trigger type | enum | `button`, `voice` |
| location source | enum | `fresh`, `last_known`, `none` |
| dispatch status | enum | `sent`, `failed`, `fallback_composer` |
| SOS event status | enum | `sent`, `partial`, `failed`, `cancelled` |
| latency_ms | int | completed_at − confirmed_at, ≥ 0 |
| consent decision | bool + version | `consent_ai`, `consent_version` |
| label (dataset) | enum | `scam`, `legitimate` |
| category (dataset) | enum | `kyc`, `bill_threat`, `digital_arrest`, `refund_link`, `lottery_prize`, `job_investment`, `delivery`, `bank_genuine`, `other` |

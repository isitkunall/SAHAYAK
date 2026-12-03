# Security and Privacy Design

> Report placement: Chapter 5.5 (design) and Chapter 7 (ethics cross-reference). References: OWASP MASVS v2, OWASP API Security Top 10 (2023), NIST AI RMF 1.0.

## 1. Data inventory and minimisation

| Data | Collected? | Stored where | Leaves device? | Retention |
|---|---|---|---|---|
| Voice audio | Yes (while mic active) | Not stored by app | To OS speech engine (Google/OEM) — disclosed | — |
| Query / message text | Yes | Not stored | **Masked** text only, to backend → LLM | Not retained by backend; LLM provider retention per its policy (check & disclose) |
| Reminders | Yes | SQLite | No | Until user deletes |
| Emergency contacts | Yes | SQLite | Only as SMS recipients | Until user deletes |
| Location | Only during SOS | SQLite (`sos_events`) | In SOS SMS to user's contacts | 90 days |
| Install ID (random UUID) | Yes | SQLite settings | Header for rate limiting | Until uninstall |
| Name, age, account, analytics | **No** | — | — | — |

## 2. Threat model (STRIDE-lite)

| Threat | Asset | Mitigation |
|---|---|---|
| LLM key theft | `LLM_API_KEY` | Key only in backend env/secret store; never in APK, repo or logs; `.env` git-ignored; GitHub secret scanning + push protection |
| Abuse of backend as free LLM proxy | Quota, cost | `X-App-Token` (limits casual abuse; extractable from APK — **known limitation**), rate limits per install ID and IP, strict prompt templates (no free-form system prompt), output limits, provider spending cap |
| PII exposure to third party | OTPs, phone numbers | Client masking + server masking; parity tests; no content logging |
| Prompt injection inside scanned message | Verdict integrity | Message delimited as data; JSON schema output; validator; rules independent of LLM; instructions in message raise a signal |
| Spoofed tutorial content | User safety | Tutorials only from bundled reviewed assets; LLM can only reference allow-listed IDs |
| Tampered/MITM traffic | Text, verdicts | HTTPS only in release; cleartext limited to debug `network_security_config` |
| SSRF / malware via submitted links | Backend | Backend never resolves or fetches URLs |
| Local data theft | Contacts, SOS log | App-private storage, `allowBackup=false`; no SQLCipher in v1 (rooted/unlocked phone risk accepted, documented) |
| Accidental / malicious SOS | Family alarm, SMS cost | Hold/countdown, confirmation for voice, 60 s repeat guard |
| Denial of service | Backend | Rate limits, body size limit, LLM timeout, stateless restart |
| Information disclosure via errors | Backend | Generic error bodies, no stack traces, `/docs` disabled in production |

## 3. OWASP mapping (selected)

| Control | Where addressed |
|---|---|
| MASVS-STORAGE: no sensitive data in logs/backups | No content logging; `allowBackup=false` |
| MASVS-CRYPTO / NETWORK: TLS | HTTPS release builds; Android default cleartext blocking |
| MASVS-AUTH | No user accounts by design (nothing to protect behind login) |
| MASVS-PRIVACY: minimisation, transparency | §1 inventory; onboarding notice; consent |
| API4:2023 Unrestricted resource consumption | Rate limits, size limits, timeouts |
| API8:2023 Security misconfiguration | `/docs` off in prod, env-based config, CI lint |
| API10:2023 Unsafe consumption of APIs | LLM output schema-validated, never executed or rendered as HTML |

## 4. Consent and permission UX

1. First launch: language choice → spoken privacy notice (what is sent, to whom, what is never stored) → "I agree" / "Not now". If "Not now", AI features are disabled; tutorials, reminders, SOS still work.
2. Permissions requested just-in-time with a one-sentence spoken reason (mic on first mic tap; SMS + location when setting up SOS; notifications on first reminder).
3. Settings → "Privacy" shows the notice again and lets the user withdraw consent.

## 5. Secrets and configuration

| Variable | Where | Purpose |
|---|---|---|
| `LLM_API_KEY` | backend env | Provider key |
| `LLM_PROVIDER`, `LLM_MODEL`, `LLM_BASE_URL` | backend env | Provider adapter selection |
| `APP_SHARED_TOKEN` | backend env; app via `--dart-define` at build time | Basic client check |
| `EVAL_TOKEN` | backend env; eval script env | Separates evaluation traffic |
| `API_BASE_URL` | app `--dart-define` | Backend URL per build |

`--dart-define` values are compiled into the APK and therefore **not secret**; only the LLM key is a true secret and it never leaves the server.

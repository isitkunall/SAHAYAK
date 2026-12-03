# REST API Specification (FastAPI) — v1

> Report placement: Chapter 5.5 / Appendix C. Status: **specification only — not implemented.**
> FastAPI will also publish the live OpenAPI document at `/docs` (Swagger UI) once implemented; disable it in production or protect it.

## 1. Conventions

| Item | Value |
|---|---|
| Base URL | `https://<host>/api/v1` (dev: `http://<LAN-IP>:8000/api/v1`, debug builds only) |
| Format | `application/json; charset=utf-8` |
| Required headers | `X-App-Token: <shared token>` (all except `/health`), `X-Install-Id: <uuid4>` |
| Optional headers | `X-Request-Id` (else server generates; echoed in response) |
| Max body | 8 KB (middleware rejects larger with 413) |
| Rate limit | 20 requests/min per `X-Install-Id`, 60/min per IP → 429 with `Retry-After` |
| Languages | `en`, `hi` |
| Time budget | Server LLM timeout 12 s; client timeout 20 s |

**Deliberately absent endpoints:** reminders, contacts, SOS, tutorials, settings, advisor — all on-device (see `architecture.md` §3). No auth/login endpoints (no accounts).

## 2. Endpoint summary

| Name | Method & route | Purpose | Auth |
|---|---|---|---|
| Health | `GET /api/v1/health` | Liveness + config sanity for app start-up and uptime check | none |
| Assist | `POST /api/v1/assist` | General assistant reply (≤ 3 sentences) + optional tutorial suggestion | token |
| Scam check | `POST /api/v1/scam-check` | Explainable 3-level scam verdict | token |

## 3. Schemas (Pydantic v2)

```python
Language = Literal["en", "hi"]

class Turn(BaseModel):
    role: Literal["user", "assistant"]
    text: constr(min_length=1, max_length=500)

class AssistRequest(BaseModel):
    text: constr(strip_whitespace=True, min_length=1, max_length=500)
    language: Language
    history: conlist(Turn, max_length=4) = []      # last turns, already masked on device

class AssistResponse(BaseModel):
    request_id: str
    reply: str                                     # <= 3 sentences, validated
    language: Language
    suggested_tutorial_id: Optional[TutorialId]    # Literal of the 10 allow-listed IDs
    masked_entities: dict[str, int]                # e.g. {"OTP": 1} found by SERVER pass
    fallback: bool                                 # true if LLM failed and a template reply was used

class ScamCheckRequest(BaseModel):
    text: constr(strip_whitespace=True, min_length=1, max_length=2000)
    language: Language
    source: Literal["paste", "share", "eval"]

class ScamCheckResponse(BaseModel):
    request_id: str
    verdict: Literal["likely_scam", "suspicious", "no_obvious_signs"]
    reason: str                                    # exactly 1 sentence, <= 25 words
    signals: list[ScamSignal]                      # enum of rule signal codes
    degraded: bool                                 # true = rules only, LLM unavailable
    rules_version: str                             # e.g. "rules_v1"
    masked_entities: dict[str, int]

class HealthResponse(BaseModel):
    status: Literal["ok", "degraded"]
    version: str
    llm_configured: bool

class ErrorBody(BaseModel):
    code: str                                      # machine code, see §5
    message: str                                   # short plain-language text (en)
    request_id: str

class ErrorResponse(BaseModel):
    error: ErrorBody
```

## 4. Endpoint details

### 4.1 `GET /api/v1/health`
| Item | Detail |
|---|---|
| Request | none |
| Response 200 | `{"status":"ok","version":"0.2.0","llm_configured":true}` |
| Processing | Returns build version; checks that `LLM_API_KEY` is set (does **not** call the LLM) |
| Errors | none expected; 503 if app misconfigured |

### 4.2 `POST /api/v1/assist`
| Item | Detail |
|---|---|
| Request example | `{"text":"How do I talk to my grandson on video?","language":"en","history":[]}` |
| Response 200 example | `{"request_id":"7f3c…","reply":"I can show you how to make a video call on WhatsApp. Tap the button below to start.","language":"en","suggested_tutorial_id":"video_call_whatsapp","masked_entities":{},"fallback":false}` |
| Validation | Pydantic constraints above; `language` must match supported list; history ≤ 4 turns |
| Processing | 1 re-mask text + history → 2 build prompt (system rules, tutorial ID list, language) → 3 call LLM (JSON mode) → 4 parse; validate: ≤ 3 sentences (truncate), word limits, strip markdown/URLs, reject PII placeholders echoed back, `suggested_tutorial_id` ∈ allow-list else null → 5 respond. On LLM failure: template reply "I cannot answer right now. Please try again in a little while." with `fallback=true` (HTTP 200, so the app can still speak it). |
| Errors | 401 `invalid_token`; 413 `payload_too_large`; 422 `validation_error`; 429 `rate_limited`; 500 `internal_error` |

### 4.3 `POST /api/v1/scam-check`
| Item | Detail |
|---|---|
| Request example | `{"text":"Dear customer your SBI KYC expires today, update at http://sbi-kyc.co/x?id=[PARAMS] or account will be blocked","language":"en","source":"share"}` |
| Response 200 example | `{"request_id":"a91d…","verdict":"likely_scam","reason":"Banks never ask you to update KYC through a message link with a threat to block your account.","signals":["kyc_or_account_block_threat","urgency_deadline","shortened_or_lookalike_url"],"degraded":false,"rules_version":"rules_v1","masked_entities":{}}` |
| Validation | text 1–2 000 chars after trim; `source` enum; non-printable characters stripped; `eval` source allowed only with eval token (separate env var) to keep metrics separate |
| Processing | re-mask → rule signals → LLM classify (JSON) → validate reason (1 sentence, ≤ 25 words, no "safe/guaranteed/100%") → combine (see module-design M3b) → respond. Server never fetches the URL. |
| Errors | 401, 413, 422, 429, 500 as above. LLM failure is **not** an error: 200 with `degraded=true`. |

## 5. Error model

| HTTP | `code` | When | App behaviour |
|---|---|---|---|
| 401 | `invalid_token` | Missing/wrong `X-App-Token` | "App needs update" message; log |
| 413 | `payload_too_large` | Body > 8 KB or text over limit | "Please share a shorter message" |
| 422 | `validation_error` | Schema violation | Generic retry message (bug — should not happen from app) |
| 429 | `rate_limited` | Limits exceeded | "Please wait a minute and try again" |
| 500 | `internal_error` | Unhandled exception | Generic message + offline features |
| 503 | `service_unavailable` | Misconfiguration (no API key) | Same as network failure |
| — | network/timeout (client side) | No internet, DNS, 20 s timeout | FR6 offline message |

All error bodies use `ErrorResponse`; stack traces never returned. Logs contain `request_id`, route, status, latency, masked-entity counts — **never request text or LLM output**.

## 6. Backend processing responsibilities by component

| Component | Responsibility |
|---|---|
| `app/main.py` | App factory, middleware registration, router inclusion, OpenAPI config |
| `app/core/config.py` | `pydantic-settings` reading env vars |
| `app/core/security.py` | `X-App-Token` dependency, rate limiter (`slowapi` in-memory) |
| `app/core/errors.py` | Exception handlers → `ErrorResponse` |
| `app/routers/{health,assist,scam}.py` | HTTP layer only: validation, dependency injection, response models |
| `app/services/{assist_service,scam_service}.py` | Orchestration: mask → rules → LLM → validate → combine |
| `app/privacy/pii_masker.py` | Masking rules (parity with Dart) |
| `app/scam/rules.py` + `rules_v1.json` | Rule signals and weights |
| `app/llm/{client,prompt_builder,response_validator}.py` | Provider adapter, prompt templates, output validation |
| `app/schemas/*.py` | Pydantic request/response models above |

# Database Design — On-device SQLite

> Report placement: Chapter 5.5 / Appendix D. ER diagram: `docs/diagrams/10-er-sqlite.mmd` (Fig. 5.10).

## 1. Storage map

| Data | Where | Why |
|---|---|---|
| Reminders, emergency contacts, SOS log, settings/consent | **SQLite on device** (`sahayak.db`) | Must work offline; personal data stays on phone |
| Tutorials, safety advice, intent keywords, advisor catalogue | **Bundled JSON assets** (read-only, versioned in Git) | Reviewed content, updated by app release |
| Scam rules | **Backend file** `backend/app/scam/rules_v1.json` | Shared by API and evaluation; versioned |
| Scam evaluation dataset & results | **Repository files** (`datasets/`, `eval_results/` git-ignored except summaries) | Development artefacts, not runtime data |
| Conversation text, scam messages | **Not stored anywhere** | Privacy by design |
| Server database | **None** | No requirement justifies one (AD2) |

## 2. DDL (schema version 1)

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE reminders (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,      -- also used as notification id
  title         TEXT    NOT NULL CHECK (length(title) BETWEEN 1 AND 60),
  reminder_type TEXT    NOT NULL CHECK (reminder_type IN ('medicine','bill')),
  notes         TEXT             CHECK (notes IS NULL OR length(notes) <= 120),
  time_of_day   TEXT    NOT NULL CHECK (time_of_day GLOB '[0-2][0-9]:[0-5][0-9]'),
  start_date    TEXT    NOT NULL,                       -- YYYY-MM-DD
  repeat_rule   TEXT    NOT NULL CHECK (repeat_rule IN ('once','daily','weekly','monthly')),
  weekday       INTEGER          CHECK (weekday BETWEEN 1 AND 7),
  day_of_month  INTEGER          CHECK (day_of_month BETWEEN 1 AND 28),
  is_enabled    INTEGER NOT NULL DEFAULT 1 CHECK (is_enabled IN (0,1)),
  created_at    INTEGER NOT NULL,
  updated_at    INTEGER NOT NULL,
  CHECK (repeat_rule <> 'weekly'  OR weekday IS NOT NULL),
  CHECK (repeat_rule <> 'monthly' OR day_of_month IS NOT NULL)
);

CREATE TABLE emergency_contacts (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  name        TEXT    NOT NULL CHECK (length(name) BETWEEN 1 AND 40),
  phone_e164  TEXT    NOT NULL UNIQUE CHECK (phone_e164 GLOB '+[1-9]*' AND length(phone_e164) BETWEEN 8 AND 16),
  priority    INTEGER NOT NULL UNIQUE CHECK (priority BETWEEN 1 AND 5),
  created_at  INTEGER NOT NULL
);

CREATE TABLE sos_events (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  trigger_type    TEXT    NOT NULL CHECK (trigger_type IN ('button','voice')),
  triggered_at    INTEGER NOT NULL,
  confirmed_at    INTEGER,
  completed_at    INTEGER,
  latency_ms      INTEGER CHECK (latency_ms IS NULL OR latency_ms >= 0),
  latitude        REAL    CHECK (latitude  IS NULL OR latitude  BETWEEN -90  AND 90),
  longitude       REAL    CHECK (longitude IS NULL OR longitude BETWEEN -180 AND 180),
  accuracy_m      REAL,
  location_source TEXT    NOT NULL DEFAULT 'none' CHECK (location_source IN ('fresh','last_known','none')),
  status          TEXT    NOT NULL CHECK (status IN ('sent','partial','failed','cancelled')),
  is_test         INTEGER NOT NULL DEFAULT 0 CHECK (is_test IN (0,1))
);

CREATE TABLE sos_dispatches (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  sos_event_id  INTEGER NOT NULL REFERENCES sos_events(id) ON DELETE CASCADE,
  contact_id    INTEGER          REFERENCES emergency_contacts(id) ON DELETE SET NULL,
  contact_label TEXT    NOT NULL,
  status        TEXT    NOT NULL CHECK (status IN ('sent','failed','fallback_composer')),
  error_code    TEXT,
  sent_at       INTEGER
);
CREATE INDEX idx_sos_dispatches_event ON sos_dispatches(sos_event_id);

CREATE TABLE app_settings (
  key        TEXT PRIMARY KEY,
  value      TEXT NOT NULL,
  updated_at INTEGER NOT NULL
);
```

## 3. Relationships and rules

| Relationship | Cardinality | Rule |
|---|---|---|
| `sos_events` → `sos_dispatches` | 1 : 0..N (0 when cancelled) | Cascade delete with event |
| `emergency_contacts` → `sos_dispatches` | 0..1 : 0..N | `SET NULL` on contact delete; `contact_label` keeps history readable |
| `reminders`, `app_settings` | independent | — |

Application-level rules (SQLite cannot express easily): max 5 contacts (also enforced by `priority` 1–5 UNIQUE); phone normalised to E.164 (`+91` default) before insert; SOS log retention 90 days (purge on app start); `app_settings` keys whitelisted: `language`, `text_scale`, `speech_rate`, `consent_ai` (`true|false`), `consent_version`, `onboarding_done`, `hide_notification_details`.

## 4. Migrations

`AppDatabase` uses `sqflite` `onCreate` / `onUpgrade` with `PRAGMA user_version`. Each schema change gets a numbered migration function and a unit test that upgrades v1→vN on an in-memory DB (`sqflite_common_ffi` in tests).

## 5. Security of local data

SQLite file lives in app-private storage (not readable by other apps on non-rooted devices). Encryption (SQLCipher) is **not** used in v1 — trade-off documented in `security-privacy.md`. `android:allowBackup="false"` prevents cloud backup of contacts/SOS log.

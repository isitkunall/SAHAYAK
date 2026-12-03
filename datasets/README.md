# Datasets

| File | Purpose | Status |
|---|---|---|
| `pii_masking_cases.json` | Shared masking test vectors for Dart and Python (NFR3) | v1 — 15 synthetic cases; extend during Increment 2 |
| `scam_eval/messages.csv` | Labelled Indian scam / legitimate messages for the scam-check evaluation (O4) | **Header only — to be built by the team** |

## Rules for `scam_eval/messages.csv`

- Columns: `id,text,language,label,category,source,license,notes`
- `language` ∈ `en,hi`; `label` ∈ `scam,legitimate`; `category` ∈ `kyc,bill_threat,digital_arrest,refund_link,lottery_prize,job_investment,delivery,bank_genuine,other`
- `source` ∈ `team_written`, `public_dataset:<name>`; `license` states the licence of the source text (e.g. `CC BY 4.0` for the SMS Spam Collection, `team_original` for team-written).
- **No real personal data**: replace numbers, names, account IDs and links with fictitious values.
- Keep a `dev` and a frozen `test` split (column `notes` = `split:dev|split:test`); report metrics on `test` only.
- Target ≥ 200 rows, both languages, ≥ 40% legitimate.

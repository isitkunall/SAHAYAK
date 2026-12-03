# Evaluation Plan (Objective O4) — PLANNED, no data collected yet

> Report placement: final project report (Results chapter). For the CCA report: summarise in Ch. 2 (NFR verification) and Ch. 7 (ethics of the pilot).

## 1. What is measured

| Metric | Target / reported as | Method | Source of truth |
|---|---|---|---|
| Unaided task completion | % of pilot tasks completed without help | Pilot study §3 | Observation sheet |
| Observed difficulties | Categorised list (STT errors, navigation, wording, eyesight…) | Pilot study | Observer notes |
| Scam detection rate | Recall on `scam` rows (strict & cautious mapping) | `backend/eval/run_scam_eval.py` | `metrics.json` |
| Scam false-alarm rate | FP / (FP + TN) on `legitimate` rows | same | `metrics.json` |
| Masking coverage | masked / annotated PII entities | Masking test set | test report |
| SOS reliability | ≥ 9 of 10 trials sent with latency ≤ 10 s | Device trials, `is_test=1` | exported `sos_events` CSV |
| Reminder reliability | ≥ 95% fire within ±1 min | 20 reminders × 2 devices | test sheet |
| Reply length compliance | % replies ≤ 3 sentences after validation, % truncated | Backend counters (no content) | logs |

## 2. Scam dataset rules

`datasets/scam_eval/messages.csv` — columns `id,text,language,label,category,source,license,notes`.
- Write messages from publicly described scam patterns (KYC, electricity bill, digital arrest, refund, lottery, job/investment) **in the team's own words**; include genuine-style legitimate messages (bank debit alerts, delivery updates, OTP messages from services).
- Replace every number, name and link with fictitious values (e.g. `98XXXXXX01`, `example-bank.in`).
- Freeze the dataset (tag `dataset-v1`) **before** tuning rules/prompts on a separate dev split; report results on the frozen test split only to avoid overfitting.

## 3. Pilot study protocol (10–15 participants)

1. **Approval:** guide approval (and institutional ethics approval if required) before recruitment.
2. **Recruitment:** adults 60+, Android users, through family/community contacts; no payment pressure.
3. **Consent:** read aloud in the participant's language; written or recorded verbal consent; family member may be present; withdraw anytime.
4. **Session (≈ 30 min, team-owned test phone with test SIM preferred):**
   - Warm-up: ask SAHAYAK one question by voice.
   - Tasks (≥ 5): follow the video-call tutorial; ask how to send money with UPI (stop before any real payment); check a sample scam message from a printed card; set a medicine reminder; trigger SOS in **test mode** to a team phone.
   - Record per task: completed unaided / with hint / not completed, time, difficulties.
   - Short questionnaire (5-point faces scale): ease, clarity of voice, confidence, trust in scam check.
5. **Data handling:** participant codes P01–P15; no names, phone numbers or audio stored; sheets digitised into a git-ignored folder; only aggregates committed.
6. **Safety:** no real money transfers, no real personal accounts used.

## 4. Consent form (template — to be translated to Hindi and approved by the guide)

> **SAHAYAK pilot study — participant information and consent**
> We are students of BMSIT&M testing a phone helper app for older adults. You will try a few phone tasks with our app for about 30 minutes. We will note whether each task was easy or difficult. We will not record your voice, name or phone number. You can stop at any time without giving a reason. Your answers will be shown only as totals, without names.
> I understand the above and agree to take part. ☐ Yes ☐ No
> Participant code: ____ Date: ____ Signature/thumb or verbal consent witnessed by: ____

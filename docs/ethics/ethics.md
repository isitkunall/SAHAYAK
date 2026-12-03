# Ethical and Professional Considerations

> Report placement: Chapter 7. Aligned with CCA Guidelines §6 checklist and Stage 6.

## 1. Issue–impact–mitigation register

| # | Area (CCA §6) | Issue | Impact on elderly users | Mitigation | Owner (proposed) | Status |
|---|---|---|---|---|---|---|
| 1 | Privacy & consent | Text sent to a third-party LLM | Exposure of OTPs, numbers, personal details | Two-pass masking (FR10–FR11); consent screen before any AI use; AI features optional | Nitin | Designed |
| 2 | Privacy & consent | Voice processed by OS speech service | Users may not know audio leaves the app | Disclosed in spoken privacy notice; mic only on tap | Shreyansh | Designed |
| 3 | Privacy & consent | Pilot study with human participants | Vulnerable group; coercion, data misuse | Written + verbal informed consent, right to withdraw, participant codes, no recordings without separate consent, guide/institutional approval | Nitin | Planned |
| 4 | Security | API key leakage | Financial abuse of account | Server-only key, secret scanning, `.env` ignored | Kunal | Designed |
| 5 | Security | Location in SOS SMS | Location revealed | Sent only to user-chosen contacts; only on SOS | Tushar | Designed |
| 6 | Fairness & accessibility | Users with low literacy, poor eyesight, tremor | Exclusion | Voice-first, ≥ 20 sp text, 64 dp targets, no typing needed, Hindi | Shreyansh | Designed |
| 7 | Fairness & accessibility | STT less accurate for older voices, accents, Hinglish | Unequal service quality | Confirm recognised text; buttons for all actions; measure in pilot | Shreyansh | Planned |
| 8 | Fairness & bias | Only EN + HI | Non-Hindi regional users excluded | Stated limitation; Kannada as future scope | All | Documented |
| 9 | Accuracy & safety | LLM hallucination in help replies | Wrong actions on phone | Tutorials from verified content; ≤ 3 sentences; no menu steps from LLM; validator | Kunal | Designed |
| 10 | Accuracy & safety | Scam false negatives | User trusts a scam | Never "Safe"; uncertainty wording; fixed advice + 1930 on every result | Kunal / Nitin | Designed |
| 11 | Accuracy & safety | Scam false positives | Genuine bank messages ignored | Measure false-alarm rate; "suspicious" wording, not accusation | Nitin | Planned |
| 12 | Accuracy & safety | SOS failure | Help does not arrive | Reliability test (9/10), fallback composer/dialer, 112 shown, documented that SAHAYAK is not an emergency service | Tushar | Designed |
| 13 | Accuracy & safety | Medicine reminders misinterpreted as medical advice | Health risk | Reminders are user-entered only; assistant refuses medical advice | Shreyansh | Designed |
| 14 | Intellectual property | Third-party code, icons, audio, datasets | Licence violations | Only OSI-licensed packages; record licences in `docs/THIRD_PARTY.md` (to be created when dependencies are added); team-recorded audio; synthetic or openly licensed scam messages; cite SMS Spam Collection if used | All | Planned |
| 15 | Intellectual property | Brand names in tutorials (WhatsApp, UPI apps) | Trademark misuse / implied endorsement | Nominative use only, no logos copied, disclaimer of non-affiliation | All | Planned |
| 16 | Transparency & accountability | Users may think the AI is a person or infallible | Over-trust | Assistant introduces itself as an app; limitations screen; README limitations section | All | Designed |
| 17 | Transparency & accountability | Who answers for errors | Unclear responsibility | Named module owners; issue tracker; change log | All | Planned |
| 18 | Professional | Claims in reports | Misleading evaluation | Report only measured results; no invented survey/pilot data; label planned vs done | All | Ongoing |

## 2. Statement of professional responsibilities

As developers we commit to: (1) collect only the data needed for each feature and explain why; (2) never upload passwords, API keys or participants' personal data to the repository; (3) present SAHAYAK's scam check as an aid, not a guarantee, and its SOS as a supplement to, not a replacement for, emergency services (112) and the cybercrime helpline (1930); (4) report evaluation results honestly, including failures and limitations; (5) credit all sources, libraries and contributors; (6) ensure every team member can explain the submitted work; (7) follow the ACM Code of Ethics principles of avoiding harm, honesty and respecting privacy.

## 3. Known limitations (to be stated in report and README)

- Not a certified security or medical product; no guarantee of scam detection.
- Voice recognition and AI replies need internet; Hindi only besides English.
- SMS sending relies on side-loaded APK (Play policy) and cellular coverage.
- OEM battery optimisation may delay reminders unless the user changes settings.
- Pilot of 10–15 users is small and not statistically generalisable.

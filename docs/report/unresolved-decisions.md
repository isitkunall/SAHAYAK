# Unresolved Decisions, Conflicts and Assumptions

> Report placement: Appendix B. Each item needs a team (or guide) decision; the "Recommended" column is the design default used in all other documents.

## 1. Conflicts found between source documents

| ID | Conflict | Sources | Recommended resolution | Decide by |
|---|---|---|---|---|
| C1 | Regional language: "Hindi or Kannada" vs "English + Hindi" | Synopsis Objective 1 vs Review-1 slides 3, 5 | Hindi in scope; Kannada future scope | Team + guide |
| C2 | "Safe or unsafe" binary label vs requirement to communicate uncertainty | Synopsis O2 / deck vs this prompt & NIST AI RMF [16] | 3-level verdict, never "Safe"; evaluation maps to binary | Team + guide |
| C3 | Deck architecture routes *Tutorial* through server/LLM vs "prepared content, no invented steps" | Review-1 slide 8 vs slides 6, 11 | Tutorials fully on-device; LLM only suggests an allow-listed ID | Team |
| C4 | "Voice-triggered SOS" vs no always-on listening | Synopsis O3 | In-app voice command with confirmation only | Team |
| C5 | Spoken reminder alert "even without internet" vs TTS reliability when app is closed | Synopsis O3 | Pre-recorded clip + TTS on open | Team |
| C6 | CCA suggests top-level `/requirements /planning /diagrams /report /presentation`; this design nests them under `docs/` | CCA §5 | Keep `docs/<folder>` (same names, one level down); mention in README | Team |
| C7 | CCA asks for a "transaction/sequence scenario" — deck has none | CCA §4B | Scam-check sequence as primary, SOS as secondary | — (resolved) |

## 2. Open technical decisions

| ID | Decision | Options | Recommended | Needed by |
|---|---|---|---|---|
| U1 | LLM provider and model | Any provider with JSON output + good Hindi | Choose after Increment-0 spike comparing Hindi quality, latency, price, data-retention terms | M1 |
| U2 | Backend hosting for pilot | Cloud VM / PaaS free tier / institute server | PaaS with managed TLS; institute server if available | M3 |
| U3 | Licence | MIT / Apache-2.0 / GPL | MIT (simple, permissive) — `LICENSE` file added; change if guide/institute requires | M0 |
| U4 | Final list of 10 tutorials | See module-design M2 | First 4 fixed by synopsis; confirm remaining 6 with pilot participants' needs | M2 |
| U5 | Which UPI app the UPI tutorial targets | Google Pay / PhonePe / BHIM / generic | Generic UPI steps + the most common app among pilot users | M2 |
| U6 | Two test devices (OEMs) | — | One Samsung/Motorola + one Xiaomi/Realme (aggressive battery management) | M1 |
| U7 | Exact project dates | — | Gantt uses assumed start 07-Dec-2026 | M0 |
| U8 | Project board tool | GitHub Projects / Trello / OpenProject | GitHub Projects (links issues ↔ commits) | M0 |
| U9 | Incomplete references [11], [12] | Complete / remove | Complete with primary sources or drop the statistics | Before report |
| U10 | Institutional ethics approval for pilot | Required? | Ask guide; plan as if required | Before pilot |
| U11 | SQLCipher encryption of local DB | Yes / No | No in v1 (complexity); revisit if guide requires | M4 |

## 3. Assumptions made in this design

Listed in `docs/requirements/SRS.md` §5 (A1–A5) plus: backend logs are retained ≤ 14 days; `X-App-Token` is a basic abuse filter, not authentication; pilot uses a team test phone and test SIM where possible; SOS latency is measured from countdown end (confirmation) to the last SMS "sent" callback, not to delivery on the recipient's phone (delivery depends on the carrier).

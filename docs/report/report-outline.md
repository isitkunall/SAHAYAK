# CCA Report — Structure and Source Mapping

> Follows CCA Guidelines §10 "Suggested Report Structure". Each section lists the repository file that supplies its content. Export the final report to PDF (`docs/report/SAHAYAK_CCA_Report.pdf`, to be produced by the team).

| Report section | Content | Source file(s) | Figures / tables |
|---|---|---|---|
| **Cover page** | Title, course (Software Engineering — CCA), team names + USNs + **roles**, guide, date | `README.md` (team table), `docs/planning/project-plan.md` §2 | — |
| **1. Introduction** | Problem statement, objectives O1–O4, scope, stakeholders | `docs/requirements/SRS.md` §1 | Table: objectives; stakeholder table |
| **2. Requirements** | FR1–FR26, NFR1–NFR12, prioritisation, assumptions & constraints, feasibility, permissions | `docs/requirements/SRS.md` §2–§8 | FR/NFR tables |
| **3. Selected Process Model** | Incremental model, diagram, phases, justification, milestones | `docs/planning/process-model.md` | Fig. 3.1 |
| **4. Project Plan** | WBS, allocation (marked proposed), task list, Gantt, milestones, risk register | `docs/planning/project-plan.md` | Fig. 4.1, risk table |
| **5. Software Design** | 5.1 DFD L0/L1/L2; 5.2 data dictionary; 5.3 sequence (normal + alternative flows) and state diagram; 5.4 architecture, component, deployment, technology justification, scalability; 5.5 module design, API, database, security | `docs/diagrams/*`, `docs/design/*` | Fig. 5.1–5.11 |
| **6. Tools and Collaboration** | GitHub Projects board (URL + screenshot), GitHub repo (URL), branching/PR workflow, CI, contribution evidence | `CONTRIBUTING.md`, `docs/planning/project-plan.md` §5, §7 | Board screenshot, Insights → Contributors screenshot (**team input**) |
| **7. Ethical and Professional Considerations** | Issue–impact–mitigation, professional responsibilities, limitations | `docs/ethics/ethics.md`, `docs/design/security-privacy.md` | Ethics table |
| **8. Conclusion and References** | Summary, limitations, future scope; IEEE references [1]–[17] from synopsis + OWASP, Flutter, FastAPI docs | `docs/report/references.md` | — |
| Appendix A | Compliance checklist | `docs/report/cca-compliance-checklist.md` | — |
| Appendix B | Unresolved decisions & assumptions | `docs/report/unresolved-decisions.md` | — |
| Appendix C | API specification | `docs/design/api-spec.md` | — |
| Appendix D | Database DDL | `docs/design/database-design.md` | — |

**Presentation (Stage 7):** slides go in `docs/presentation/` (create when the deck exists). Demo script: (1) problem & users; (2) process model; (3) open GitHub Projects board; (4) DFD L0 → L1 → L2 (scam check); (5) walk through scam-check sequence and SOS state transitions (Countdown → Locating → Sending → Sent/Partial); (6) architecture & deployment & scalability; (7) GitHub README, folders, commit history; (8) ethics table. **Every member speaks** — suggested split follows the proposed roles.

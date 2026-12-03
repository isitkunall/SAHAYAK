# Contributing to SAHAYAK

## Workflow
1. Pick or create an issue on the GitHub Projects board (Backlog → To Do → In Progress → Review → Done). Assign yourself, set milestone (M0–M5) and label (`inc-N`).
2. Branch from `main`: `feature/<issue#>-<slug>`, `fix/<issue#>-<slug>` or `docs/<slug>`.
3. Commit small, meaningful changes using [Conventional Commits](https://www.conventionalcommits.org/):
   `feat(sos): add SmsManager method channel (#42)` · `test(masking): add Hindi OTP vectors (#31)` · `docs(dfd): balance level-2 scam flows (#12)`
4. Open a PR with the template; CI must pass; at least **one other member** reviews; squash-merge.
5. Move the card to Done; tag increment releases `v0.N.0`.

## Branch protection (set by the repo owner)
`main`: require PR, 1 approval, passing status checks (`backend-ci`, `mobile-ci`, `docs-check`), no force-push. Enable secret scanning and push protection.

## Contribution evidence (CCA)
Commit from your **own** GitHub account; reviews count as contributions. Evidence for the report = Insights → Contributors, closed issues per assignee, PR reviews, board export. Do not commit on behalf of another member.

## Never commit
`.env`, API keys, keystores (`*.jks`, `key.properties`), real phone numbers, pilot participant data, screenshots containing personal data.

## Code style
- Dart: `flutter_lints`, `dart format`. Python: `ruff`, type hints, Pydantic models for all I/O.
- All user-facing strings in ARB/JSON for EN and HI.
- Diagrams: edit `.mmd` sources, then run `python scripts/build_diagram_index.py`.

# SAHAYAK backend (FastAPI) — status: NOT IMPLEMENTED (Increment 2)

Stateless API: `GET /api/v1/health`, `POST /api/v1/assist`, `POST /api/v1/scam-check`.
Specification: [`../docs/design/api-spec.md`](../docs/design/api-spec.md).

## Planned layout

```text
backend/
├── app/
│   ├── main.py                    # app factory, middleware, routers
│   ├── core/{config,security,errors,logging}.py
│   ├── routers/{health,assist,scam}.py
│   ├── schemas/{common,assist,scam}.py      # Pydantic models (no ORM: there is no server DB)
│   ├── services/{assist_service,scam_service}.py
│   ├── privacy/pii_masker.py
│   ├── scam/{rules.py,rules_v1.json}
│   └── llm/{client,prompt_builder,response_validator}.py
├── eval/run_scam_eval.py          # M6 evaluation script
├── tests/                         # pytest; LLM mocked with respx
├── requirements.txt / requirements-dev.txt / pyproject.toml
├── Dockerfile
└── .env.example
```

## Run (once implemented)

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
Copy-Item .env.example .env   # then edit values
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
pytest
```

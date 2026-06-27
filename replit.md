# ADR Reporting API

A Python FastAPI service for submitting, managing, and querying Adverse Drug Reaction (ADR) reports.

## Run & Operate

- **ADR API**: `cd artifacts/adr-api/src && python -m uvicorn main:app --host 0.0.0.0 --port 8000 --reload`
- **Interactive docs**: `http://localhost:8000/docs` (Swagger UI)
- **ReDoc**: `http://localhost:8000/redoc`
- **Health check**: `GET /healthz`

## Stack

- Python 3.11
- FastAPI + Uvicorn
- SQLAlchemy 2.0 (ORM)
- Pydantic v2 (validation)
- SQLite (dev, file: `artifacts/adr-api/src/adr_reports.db`)
- PostgreSQL-ready (set `DATABASE_URL` env var)

## Where things live

```
artifacts/adr-api/
├── src/
│   ├── main.py              # FastAPI app entry point
│   ├── db/database.py       # SQLAlchemy engine + session
│   ├── models/adr.py        # ORM model: ADRReport
│   ├── schemas/adr.py       # Pydantic schemas (request/response)
│   └── routes/adr.py        # All route handlers
├── requirements.txt
└── .replit-artifact/
```

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | API info |
| GET | `/healthz` | Health check |
| POST | `/reports/` | Submit a new ADR report |
| GET | `/reports/` | List reports (filterable) |
| GET | `/reports/summary` | Aggregate stats & top drugs |
| GET | `/reports/{id}` | Get report by ID |
| GET | `/reports/number/{number}` | Get report by report number |
| PATCH | `/reports/{id}` | Update report fields |
| PATCH | `/reports/{id}/status` | Update report status |
| DELETE | `/reports/{id}` | Delete report |

## Data Model

**ADR Report** fields:
- Patient: age, gender, weight_kg
- Reaction: description, onset/end date, severity (mild/moderate/severe/life_threatening/fatal), outcome
- Suspected drug: name, dose, route, indication, start/stop date
- Reporter: name, email, type, country
- Status: pending → under_review → approved → closed

## Architecture decisions

- SQLite for dev (zero-config), PostgreSQL for production via `DATABASE_URL` env var
- Auto-generates a unique report number (e.g. `ADR-202606-A1B2C3D4`) on creation
- `--reload` flag in dev mode for live code reloading
- CORS open in dev; restrict in production

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Set `DATABASE_URL` env var to switch from SQLite to PostgreSQL
- All timestamps are stored in UTC
- Report numbers are auto-generated and cannot be changed after creation

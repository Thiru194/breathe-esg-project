# BREATHE ESG

An emissions data **ingestion and review** platform. It ingests raw ESG/emissions
data from multiple sources (SAP exports, utility bills, travel logs), normalizes it,
flags suspicious entries, and lets reviewers approve, reject, or lock records.

The project has two parts:

| Part | Stack | Location |
| --- | --- | --- |
| Backend API | Django 6 + Django REST Framework, SQLite | [`backend/`](backend/) |
| Frontend | React 19 (Create React App), axios, Bootstrap | [`frontend/`](frontend/) |

## Getting Started

### Backend

```bash
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

The API runs at `http://localhost:8000/`.

### Frontend

```bash
cd frontend
npm install
npm start
```

The app runs at `http://localhost:3000/` and talks to the backend API.

## API Endpoints

All endpoints are served under `/api/`:

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/records/` | List all emission records |
| POST | `/api/upload-sap/` | Upload and ingest SAP data |
| POST | `/api/upload-utility/` | Upload and ingest utility data |
| POST | `/api/upload-travel/` | Upload and ingest travel data |
| POST | `/api/approve/<id>/` | Approve a record |
| POST | `/api/reject/<id>/` | Reject a record |
| POST | `/api/lock/<id>/` | Lock a record from further edits |

## Data Model

Each `EmissionRecord` tracks the source company, `source_type`
(`SAP` / `UTILITY` / `TRAVEL`), category, the raw and normalized payloads, a
`suspicious` flag, a review `status` (`PENDING` / `APPROVED` / `REJECTED`), and a
`locked` flag.

## Project Notes

Design decisions, the data model, research sources, and trade-offs are documented in
[`DECISIONS.md`](DECISIONS.md), [`MODEL.md`](MODEL.md), [`SOURCES.md`](SOURCES.md),
and [`TRADEOFFS.md`](TRADEOFFS.md).

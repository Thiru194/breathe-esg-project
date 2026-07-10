# Breathe ESG

An ESG emissions **data ingestion and review platform**. Companies upload raw
activity data (fuel, electricity, business travel) as CSV files; the backend
normalizes each row into a greenhouse-gas emission record, auto-flags anomalous
values as *suspicious*, and presents everything on an analyst dashboard where the
records can be reviewed, approved, rejected, and locked for audit.

- **Backend:** Django 6 + Django REST Framework (SQLite)
- **Frontend:** React 19 (Create React App) + Bootstrap 5 + axios
- **Live backend:** https://breathe-esg-project-i6wa.onrender.com

---

## How it works

```
CSV upload ──▶ Django ingestion API ──▶ normalize + anomaly check ──▶ EmissionRecord (SQLite)
                                                                            │
                                                    React dashboard ◀───────┘
                                              (review · approve · reject · lock)
```

Data flows through three ingestion endpoints, one per source type. Each source
maps to a GHG scope and applies its own "suspicious" rule:

| Source    | Endpoint             | CSV columns                  | Category (Scope) | Flagged suspicious when          |
| --------- | -------------------- | ---------------------------- | ---------------- | -------------------------------- |
| SAP       | `/api/upload-sap/`   | `company_name`, `fuel_amount`     | Scope 1     | `fuel_amount < 0` or `> 100000`  |
| Utility   | `/api/upload-utility/` | `company_name`, `electricity_kwh` | Scope 2     | `electricity_kwh > 50000`        |
| Travel    | `/api/upload-travel/`  | `company_name`, `distance_km`     | Scope 3     | `distance_km < 50`               |

Every ingested row becomes an `EmissionRecord`, which keeps the original `raw_data`
alongside the `normalized_data`, plus review state (`status`, `suspicious`, `locked`).

A sample SAP file is provided at [`frontend/sample_sap.csv`](frontend/sample_sap.csv).

---

## Data model

`EmissionRecord` ([backend/emissions/models.py](backend/emissions/models.py)):

| Field             | Type      | Notes                                             |
| ----------------- | --------- | ------------------------------------------------- |
| `company_name`    | Char      | From the uploaded CSV                              |
| `source_type`     | Char      | `SAP` · `UTILITY` · `TRAVEL`                       |
| `category`        | Char      | GHG scope (`Scope1` / `Scope2` / `Scope3`)        |
| `raw_data`        | JSON      | The original CSV row                              |
| `normalized_data` | JSON      | Cleaned/normalized values                          |
| `suspicious`      | Boolean   | Set by the per-source anomaly rules                |
| `status`          | Char      | `PENDING` (default) · `APPROVED` · `REJECTED`      |
| `locked`          | Boolean   | When true, the record is audit-locked (read-only) |
| `uploaded_at`     | DateTime  | Auto-set on creation                              |

---

## API reference

Base path: `/api/`

| Method  | Path                    | Description                                   |
| ------- | ----------------------- | --------------------------------------------- |
| `GET`   | `/api/records/`         | List all records (newest first)               |
| `POST`  | `/api/upload-sap/`      | Upload a SAP fuel CSV                          |
| `POST`  | `/api/upload-utility/`  | Upload a utility electricity CSV              |
| `POST`  | `/api/upload-travel/`   | Upload a travel CSV                            |
| `PATCH` | `/api/approve/<id>/`    | Mark a record `APPROVED`                       |
| `PATCH` | `/api/reject/<id>/`     | Mark a record `REJECTED`                       |
| `PATCH` | `/api/lock/<id>/`       | Lock a record for audit                        |

Upload endpoints expect a `multipart/form-data` body with a single `file` field
containing a `.csv` file. The `GET` variant of each upload endpoint returns a
health-check message.

---

## Running locally

### Backend

```bash
cd backend
python -m venv venv
# Windows: venv\Scripts\activate   |   macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

The API is served at `http://127.0.0.1:8000/`. Create an admin user with
`python manage.py createsuperuser` to browse records at `/admin/`.

### Frontend

```bash
cd frontend
npm install
npm start
```

The app runs at `http://localhost:3000/`.

> **Note:** The frontend currently points at the deployed Render backend
> (hard-coded in [`frontend/src/pages/UploadPage.js`](frontend/src/pages/UploadPage.js)
> and [`frontend/src/pages/Dashboard.js`](frontend/src/pages/Dashboard.js)). To
> develop against your local backend, replace those
> `https://breathe-esg-project-i6wa.onrender.com` URLs with `http://127.0.0.1:8000`.

---

## Dashboard

The React dashboard ([frontend/src/pages/Dashboard.js](frontend/src/pages/Dashboard.js))
provides:

- **Summary cards** — total records, suspicious count, approved count, locked count
- **Company search** — live filter by company name
- **Review table** — per-record source, scope, status, suspicious/clean and
  locked/open badges, with **Approve / Reject / Lock** actions. Locked records
  become read-only ("Audit Locked").

---

## Project structure

```
breathe-esg-project/
├── backend/                  # Django + DRF ingestion API
│   ├── ingestion/            # Project config (settings, urls, wsgi/asgi)
│   ├── emissions/            # App: models, views, serializers, urls, migrations
│   ├── requirements.txt
│   ├── build.sh              # Render build: install, collectstatic, migrate
│   └── Procfile              # web: gunicorn backend.wsgi
└── frontend/                 # React (CRA) client
    ├── src/pages/            # UploadPage, Dashboard
    └── sample_sap.csv        # Example SAP upload
```

---

## Deployment

The backend is configured for [Render](https://render.com):

- `build.sh` installs dependencies, runs `collectstatic`, and applies migrations.
- `Procfile` starts the app with `gunicorn backend.wsgi`.
- `CORS_ALLOW_ALL_ORIGINS = True` and `ALLOWED_HOSTS = ['*']` are set for demo use.

> ⚠️ The current [settings](backend/ingestion/settings.py) run with `DEBUG = True`,
> a committed `SECRET_KEY`, and fully open CORS/hosts. Harden these before any
> production deployment.

# Stockroom Inventory

A small, production-oriented inventory manager with a FastAPI REST API, SQLAlchemy persistence, and a responsive browser dashboard.

## Run locally

Requires Python 3.10 or newer.

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) for the dashboard or [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) for interactive API documentation. The SQLite database is created as `inventory.db` on first startup.

Set `DATABASE_URL` to use another SQLAlchemy-supported database, for example `postgresql+psycopg://user:password@localhost/inventory`. Install the corresponding database driver separately.

## API

All inventory endpoints are under `/api/v1`.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/items?q=&category=&offset=0&limit=20` | Search, filter, and paginate items |
| `POST` | `/items` | Create an item (`201 Created`) |
| `GET` | `/items/{item_id}` | Retrieve an item |
| `PUT` | `/items/{item_id}` | Replace an item |
| `PATCH` | `/items/{item_id}` | Partially update an item |
| `DELETE` | `/items/{item_id}` | Delete an item (`204 No Content`) |
| `GET` | `/summary` | Inventory totals and low-stock count |

SKUs are trimmed and stored uppercase; they must be unique. Quantity and price cannot be negative. Invalid input returns `422`, duplicate SKUs return `409`, missing items return `404`, and an empty patch returns `400`. List requests allow up to 100 results per page. `GET /health` is available for a basic liveness check.

## Tests

```powershell
python -m pytest
```

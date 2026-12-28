# FastAPI Issue Tracker

A small FastAPI project for learning how to build a JSON REST API. It supports
creating, listing, reading, updating, and deleting issues. Issue data is stored
in `data/issues.json`.

## What you'll learn

- Defining API routes with FastAPI
- Validating request and response data with Pydantic
- Using enums for issue status and priority
- Returning HTTP status codes and handling missing resources
- Saving data to a JSON file
- Adding middleware and inspecting response headers

## Run locally

Use Python 3.9 or newer. From the project root, create and activate a virtual
environment, then install the two runtime packages:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install fastapi uvicorn
python -m uvicorn main:app --reload
```

Open [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) to try the
endpoints in Swagger UI. ReDoc is available at
[http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc).

## API

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Check that the API is running |
| `GET` | `/api/v1/issues/` | List all issues |
| `POST` | `/api/v1/issues/` | Create an issue |
| `GET` | `/api/v1/issues/{issue_id}` | Get one issue |
| `PUT` | `/api/v1/issues/{issue_id}` | Update the supplied fields |
| `DELETE` | `/api/v1/issues/{issue_id}` | Delete an issue |

New issues start with status `open`. Priority can be `low`, `medium`, or `high`;
it defaults to `medium`. The API returns `404` when an issue ID does not exist
and `201` when an issue is created. Request fields and lengths are validated by
the Pydantic models in `app/schemas.py`.

Every response passing through the timing middleware includes an
`X-Process-Time` header.

## Project layout

```text
main.py                 Application entry point
app/
  middleware/timer.py   Adds the X-Process-Time response header
  routes/issues.py      Issue CRUD endpoints
  schemas.py            Request/response models and enums
  storage.py            Reads and writes the JSON data file
data/issues.json        Example issue data
main copy.py            Earlier standalone items API practice example
docs/LEARNING_GUIDE.md  Walkthrough and suggested exercises
```

For a step-by-step explanation and practice tasks, see the
[learning guide](docs/LEARNING_GUIDE.md).

## Learning-project limitations

This project uses a local JSON file rather than a database. Run it from the
project root so the relative `data/issues.json` path points to the expected
file. JSON-file writes are not designed for concurrent requests or production
use. CORS is currently configured permissively for local practice; restrict it
to the origins your application needs before deployment.

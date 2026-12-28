# FastAPI Issue Tracker

A REST API for creating and managing issues, built with FastAPI. Issue records
are stored in a local JSON file.

## Features

- Create, list, retrieve, update, and delete issues
- Validate request and response data with Pydantic
- Set issue priorities (`low`, `medium`, `high`) and statuses (`open`,
  `in_progress`, `closed`)
- Include request processing time in the `X-Process-Time` response header

## Requirements

- Python 3.9+
- FastAPI
- Uvicorn

## Installation

From the project directory, create and activate a virtual environment and
install the dependencies:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install fastapi uvicorn
```

## Run the application

```powershell
python -m uvicorn main:app --reload
```

The API runs at `http://127.0.0.1:8000`. Interactive API documentation is
available at `http://127.0.0.1:8000/docs`.

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/health` | Check API status |
| `GET` | `/api/v1/issues/` | List issues |
| `POST` | `/api/v1/issues/` | Create an issue |
| `GET` | `/api/v1/issues/{issue_id}` | Retrieve an issue |
| `PUT` | `/api/v1/issues/{issue_id}` | Update an issue |
| `DELETE` | `/api/v1/issues/{issue_id}` | Delete an issue |

New issues start with the `open` status and `medium` priority. Missing issue
IDs return `404 Not Found`.

## Data storage

Issue data is stored in `data/issues.json`. Start the application from the
project directory so the relative data-file path resolves correctly. This
file-based storage is intended for a small example and is not designed for
concurrent writes.

## Project structure

```text
main.py                 Application entry point
app/
  middleware/timer.py   Request timing middleware
  routes/issues.py      Issue endpoints
  schemas.py            Request and response models
  storage.py            JSON file storage
data/issues.json        Issue data
main copy.py            Standalone items API example
```

# Learning Guide

This guide follows one issue from an HTTP request through the application and
back to the client. Start the server using the instructions in the project
README, then open `http://127.0.0.1:8000/docs`.

## 1. Explore the API

Try `GET /health` first. It is a small route in `main.py` that returns a
health-check response. Then use `GET /api/v1/issues/` to see the example
records loaded from `data/issues.json`.

Create an issue with `POST /api/v1/issues/` and this JSON body:

```json
{
  "title": "Learn request validation",
  "description": "Check how FastAPI validates this request body.",
  "priority": "high"
}
```

The response contains a generated ID and starts with status `open`. Copy the
ID and use it with the get, update, and delete routes. After creating or
updating an issue, list the issues again to see the saved data.

## 2. Follow a create request

1. `main.py` creates the FastAPI application and mounts the issues router.
2. `app/routes/issues.py` matches `POST /api/v1/issues/` and receives an
   `IssueCreate` value.
3. FastAPI uses the model in `app/schemas.py` to validate the title,
   description, and priority. Invalid input gets a validation response without
   entering the route function.
4. The route builds an issue with a UUID and the initial `open` status.
5. `app/storage.py` loads the current list, and then writes the updated list to
   `data/issues.json`.
6. FastAPI validates the returned value against `IssueOut` and serializes the
   response as JSON.

## 3. Learn the main building blocks

### Routes and HTTP errors

The router in `app/routes/issues.py` groups endpoints under `/api/v1/issues`
and tags them as `issues` in the generated API docs. The route functions use
`HTTPException` to return `404 Not Found` when a requested issue is absent.
Creation specifies `201 Created`; deletion specifies `204 No Content`.

### Pydantic models and enums

`IssueCreate` describes what a client must send when creating an issue.
`IssueUpdate` makes each field optional, and the update route changes only
fields that were supplied with non-null values. `IssueOut` describes the
shape clients receive. The status and priority enums constrain values to the
choices declared in `app/schemas.py`.

### File storage

`load_data()` reads the JSON file into Python values, and `save_data()` writes
the full list back. The configured path is relative to the process's current
working directory, so start Uvicorn from the project root. This simple storage
approach is easy to inspect while learning, but simultaneous writes can
overwrite one another; a database is a better fit for a multi-user service.

### Middleware

`app/middleware/timer.py` measures how long the downstream request takes and
sets the `X-Process-Time` response header. You can inspect this header in the
browser's network tools or with an HTTP client.

## 4. Try validation and error cases

- Create an issue with a title shorter than three characters.
- Omit the description or send one longer than 1,000 characters.
- Send a priority other than `low`, `medium`, or `high`.
- Request an ID that is not in the JSON file.
- Update a real issue, then try updating an unknown ID.

Observe which cases are rejected by request validation and which are handled
by the route with a `404` response.

## 5. Suggested exercises

1. Add a `GET /api/v1/issues/?status=open` filter.
2. Add a `created_at` field to the issue model and saved records.
3. Add tests for creating an issue and returning `404` for an unknown ID.
4. Replace JSON-file storage with SQLite while keeping the route response
   models unchanged.
5. Replace the permissive CORS settings in `main.py` with an explicit list of
   local frontend origins.

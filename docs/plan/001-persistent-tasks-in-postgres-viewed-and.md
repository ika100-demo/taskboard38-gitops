---
plan_id: 001-persistent-tasks-in-postgres-viewed-and
spec: 001-persistent-tasks-in-postgres-viewed-and
feature: Persistent tasks in Postgres, viewed and created in the web UI
gitops_app: ika100-demo/taskboard38-gitops
status: draft
repos:
  - id: taskboard38-gitops
    shape: gitops-app
    summary: Declare the system's Postgres database, let the Task API use it and wire the Task API's address into the web UI
    acs: [AC-001.1, AC-001.3, AC-001.5]
    order: before-merge
    gitops:
      - {resource: postgres}
      - {uses: postgres, component: taskboard38-api}
      - {env: {TASK_API_URL: 'http://taskboard38-api'}, component: taskboard38-web}
    depends_on: []
    done: false
  - id: taskboard38-api
    shape: service-python
    summary: Keep tasks in Postgres and answer 503 while the database is unreachable
    acs: [AC-001.1, AC-001.2, AC-001.8]
    criteria:
      - "Given tasks \"A\", \"B\" and \"C\" were created with `POST /tasks` against the database named by `DATABASE_URL`, when the API process is restarted with the same `DATABASE_URL`, then `GET /tasks` returns `200` with exactly those three tasks, each with the same `id`, `title`, `due_date` and `created_at` as returned on creation, ordered oldest first by `created_at` (system AC-001.1) (replaces AC-001.7)"
      - "Given an empty database without the API's tables, when the API starts and a client sends `GET /tasks`, then the API has created its schema itself and the response is `200` with `[]` (system AC-001.1)"
      - "Given the tasks are kept in the database, when a client sends `POST /tasks` with `{\"title\": \"Buy milk\", \"due_date\": \"2026-12-24\"}` or with only `{\"title\": \"Call Anna\"}`, then the response is `201` with `id` (a UUID string), the trimmed `title`, `due_date` `\"2026-12-24\"` or `null`, and `created_at` in the form `YYYY-MM-DDTHH:MM:SS.ffffffZ`, exactly as before the switch to the database (system AC-001.2)"
      - "Given the tasks are kept in the database, when a client sends `POST /tasks` with the title missing, not a string, empty, only whitespace or longer than 200 characters, or a `due_date` that is not a real calendar date `YYYY-MM-DD`, then the response is `422` whose `detail` list has an entry with `loc` `[\"body\", \"title\"]` or `[\"body\", \"due_date\"]` and a non-empty `msg`, a title entry also carries `rule` `title-required`, `title-min` or `title-max` as in the contract, and a following `GET /tasks` holds no new task (system AC-001.2)"
      - "Given the database cannot be reached, when a client sends `GET /tasks` or `POST /tasks`, then the API answers `503` with `{\"detail\": \"Task storage is unavailable\"}` within 6 seconds, stores nothing, `GET /ready` answers `503` and `GET /health` still answers `200` (system AC-001.8)"
      - "Given the database was unreachable and is reachable again, when a client sends `GET /tasks` and `POST /tasks` without the API being restarted, then both are answered as by a healthy service (`200` and `201`) and `GET /ready` answers `200` (system AC-001.8)"
    arguments: |
      Connection settings come from the `uses: postgres` wiring (DATABASE_URL and the PG* variables); never hard-code them.
      The API owns its schema (created or migrated at startup, idempotent); the database starts empty (spec A2).
      Startup must not fail when the database is down; /health stays 200 so Kubernetes does not restart-loop the pod.
      The shared title rules add a `rule` key to the 422 `detail` entries; `loc`, `msg` and `type` stay as they are.
    depends_on: []
    done: false
  - id: taskboard38-web
    shape: web-nextjs
    summary: Start page listing all tasks and creating a task through the Task API
    acs: [AC-001.3, AC-001.4, AC-001.5, AC-001.6, AC-001.7]
    criteria:
      - "Given `GET /tasks` of the Task API at `TASK_API_URL` returns tasks, when a person who is not logged in opens the start page `/`, then the page lists every task in the order the API returned them (oldest first), each showing its `title` and its `due_date` as `YYYY-MM-DD`, or the text \"No due date\" when `due_date` is `null` (system AC-001.3)"
      - "Given `GET /tasks` returns `[]`, when a person opens the start page, then it shows the message \"No tasks yet\" and no list (system AC-001.4)"
      - "Given the start page with its create form (a title text field and an optional date picker), when a person who is not logged in enters \"Buy milk\" and 2026-12-24 and submits, then the web UI sends `POST /tasks` with `{\"title\": \"Buy milk\", \"due_date\": \"2026-12-24\"}` (`due_date` `null` when no date is picked), and on `201` the returned task appears at the end of the list without a page reload and both fields are cleared (system AC-001.5)"
      - "Given the create form, when a person submits it with the title empty, only whitespace or longer than 200 characters (checked on the trimmed title, rules `title-required`, `title-min`, `title-max`), then the form shows an error message at the title field, keeps the entered values and sends no request (system AC-001.6)"
      - "Given the API answers `POST /tasks` with `422` and a `detail` entry whose `loc` ends in `title` or `due_date`, when the form receives it, then the form shows that entry's `msg` at that field, keeps the entered values and adds nothing to the list (system AC-001.6)"
      - "Given the Task API cannot be reached, does not answer `GET /tasks` within 3 seconds, or answers it with `503` or any status other than `200`, when a person opens the start page, then the page still loads with status `200` and shows \"Tasks could not be loaded. Please try again later.\" where the list would be, with the create form still shown (system AC-001.7)"
      - "Given the Task API cannot be reached, does not answer `POST /tasks` within 5 seconds, or answers it with `503` or any status other than `201` and `422`, when a person submits the create form, then the form shows \"The task could not be saved. Please try again.\", keeps the entered values and adds nothing to the list (system AC-001.7)"
    arguments: |
      The browser never calls the Task API: the page reads tasks on the server and the form submits through a Server Action or route handler of this app, which calls `TASK_API_URL` (server-side only, never a NEXT_PUBLIC_ variable).
      Wire tests/contract/adapter.ts to the create form; it must accept `loc` both as a path array and as a plain field name.
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard38-api
    overlay: dev
    apply_after: taskboard38-api
    note: the Postgres database and the API's DATABASE_URL wiring land with the gitops entry before merge, so the database-backed image can be pinned as soon as its PR merges
  - service: taskboard38-web
    overlay: dev
    apply_after: taskboard38-web
    note: TASK_API_URL is wired by the gitops entry; the web UI works against the written contract and shows its fixed error texts while the API is unreachable, so it needs no wait for the API
---

## taskboard38-gitops — Declare the system's Postgres database, let the Task API use it and wire the Task API's address into the web UI

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.3, AC-001.5 · **Depends on:** []

The system has no database yet and the web UI does not know where the Task API is (spec notes for the architect). This entry is pure data and ships as one PR before the components merge: a `postgres` resource (one in-cluster Postgres, spec A1/A9; it follows the Task API's instances, today dev only, and adds no paid service), `uses: postgres` for `taskboard38-api` (it receives `DATABASE_URL` and the PG* variables from the resource's Secret), and `TASK_API_URL=http://taskboard38-api` for `taskboard38-web` (the in-cluster Service address, port 80). It owns the infrastructure part of AC-001.1 (a durable store that outlives API restarts) and the wiring part of AC-001.3 and AC-001.5 (the web UI can reach the API). No exposure change: both components are already exposed in dev.

## taskboard38-api — Keep tasks in Postgres and answer 503 while the database is unreachable

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.8 · **Depends on:** []

The in-memory `TaskStore` is replaced by a Postgres-backed store behind the same `get_task_store()` seam (spec 001-create-and-list-in-memory-tasks, design.md). The API owns durability (AC-001.1, superseding its AC-001.7 "tasks are lost on restart"), keeps its create and list contract unchanged (AC-001.2, spec A3; the only addition is the `rule` key on title errors, which no existing client reads) and owns the database-down behaviour: `503`, not ready, recovery without restart (AC-001.8, spec A8). Ordering oldest first is by `created_at`, ties broken by insertion order.

## taskboard38-web — Start page listing all tasks and creating a task through the Task API

**Shape:** `web-nextjs` · **Criteria:** AC-001.3, AC-001.4, AC-001.5, AC-001.6, AC-001.7 · **Depends on:** []

The website gets its first feature: one start page (spec A4) with the task list and the create form, talking only to the Task API (spec A1). It owns everything a person sees: list order and date format (A6), the empty state and the create flow without reload. It checks the title in the browser with the API's rules and shows the `msg` of an API `422` at the field it names (A5). When the API or its database is unavailable it shows the English texts of AC-001.7 (A7). It needs no `depends_on`: the contract below is complete, and while the database-backed API is not yet pinned the existing in-memory API already answers the same contract.

Decomposition: one repo per concern the spec names (storage in the API, presentation in the web UI, infrastructure as gitops data); no shared library, because the two repos share no code, only the HTTP contract below.

## Contract

Provider: `taskboard38-api`. Consumer: `taskboard38-web`, server-side only, at `TASK_API_URL` (`http://taskboard38-api` in the cluster). Content type `application/json`. No authentication (spec non-goal). Base path: none. This is the existing contract of spec 001-create-and-list-in-memory-tasks of the API, unchanged except for the `rule` key on title errors and the new `503` answers.

### Task (response object)

| Field | Type | Meaning |
|---|---|---|
| `id` | string | server-assigned UUID4, lowercase hyphenated |
| `title` | string | the trimmed title, 1 to 200 characters |
| `due_date` | string `YYYY-MM-DD` or `null` | calendar date without time; past dates allowed |
| `created_at` | string | ISO 8601 UTC, `YYYY-MM-DDTHH:MM:SS.ffffffZ`; unchanged across restarts |

### `GET /tasks`

- `200`: JSON array of Task, all tasks, oldest first by `created_at`, no pagination; `[]` when there are none.
- `503`: `{"detail": "Task storage is unavailable"}` when the database cannot be reached.

### `POST /tasks`

Request body:

| Field | Type | Rules |
|---|---|---|
| `title` | string, required | JSON string only; trimmed of leading and trailing whitespace; 1 to 200 characters after trimming |
| `due_date` | string or `null`, optional (default `null`) | exactly `YYYY-MM-DD` and a real calendar date |

Other fields (`id`, `created_at`, anything else) are ignored.

- `201`: the created Task.
- `422`: validation error (see Errors); nothing is stored.
- `503`: `{"detail": "Task storage is unavailable"}` when the database cannot be reached; nothing is stored.

### Probes

- `GET /health`: `200` whenever the process runs, also while the database is down.
- `GET /ready`: `200` `{"status": "ready"}` when the database answers; `503` while it cannot be reached; back to `200` without restart once it answers again.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    provider: taskboard38-api
    consumers: [taskboard38-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    provider: taskboard38-api
    consumers: [taskboard38-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    provider: taskboard38-api
    consumers: [taskboard38-web]
```

Lengths count the title after trimming leading and trailing whitespace, so a title of only whitespace breaks `title-min`. `due_date` must be `null`, absent, or a real calendar date `YYYY-MM-DD` (`"24.12.2026"`, `"2026-02-30"` and `"2026-12-24T10:00:00"` are rejected with `loc` `["body", "due_date"]`); the web UI's date picker only produces valid dates, so it does not check the format itself, and shows the API's `msg` at the due date field if a `422` names it.

### Errors

```yaml
errors:
  status: 422
  body:
    list: detail
    field: loc
    rule: rule
    message: msg
  unlisted:
    message: "The task could not be saved. Please try again."
```

A `422` body is FastAPI's validation body: `{"detail": [{"loc": ["body", "title"], "msg": "...", "type": "...", "rule": "title-max"}]}`. `loc` is a path whose last element is the field (`title` or `due_date`); a consumer also accepts a plain field name there. `rule` is set to the rule id of the Rules above for title errors (missing or not a string: `title-required`; empty or whitespace: `title-min`; over 200: `title-max`) and absent otherwise. The web UI shows the entry's `msg` at the field its `loc` names and keeps the entered values; an entry naming no known field is shown as the form message "The task could not be saved. Please try again.".

A response the contract does not list (any other status, a `503`, a body that is not JSON, a network error or a timeout) is treated alike: on `POST /tasks` the form shows "The task could not be saved. Please try again." and keeps the entered values; on `GET /tasks` the start page shows "Tasks could not be loaded. Please try again later." in place of the list. The `503` body's `detail` is for logs only.

### Timeouts

- Web UI to API, `GET /tasks` (server-side, while rendering the start page): 3 seconds. On timeout or connection error the page renders with status `200` and "Tasks could not be loaded. Please try again later."; no retry within the request.
- Web UI to API, `POST /tasks`: 5 seconds. On timeout or connection error the form shows "The task could not be saved. Please try again." and keeps the entered values; never retried automatically, because a retried create could store the task twice.
- API to Postgres: connect timeout 2 seconds, statement timeout 3 seconds, so the API answers `503` within 6 seconds at worst while the database is down or slow. The connection pool re-validates connections, so the API recovers without restart once the database answers again; `/ready` checks the database with the same 2 second connect timeout.
- When the API is down altogether (pod not ready), the Service has no endpoint and the web UI sees a connection error, handled as above.

## gitops-app PR

The `taskboard38-gitops` entry ships first (`order: before-merge`): `cplat` adds the `postgres` resource, `uses: postgres` on `taskboard38-api` and `TASK_API_URL` on `taskboard38-web`, re-renders, and the PR merges before either component PR. After Argo reconciles dev, verify: the Postgres cluster of the system is healthy in the dev namespace, the `taskboard38-api` pod has `DATABASE_URL` from the resource's Secret (the running in-memory image ignores it), and the `taskboard38-web` pod has `TASK_API_URL=http://taskboard38-api`.

Pins (dev only; neither component has a staging or prod instance yet):

- `taskboard38-api` in dev after its PR merges. Verify: the dev smoke passes, a task created with `POST /tasks` is still listed after `kubectl rollout restart` of the API (AC-001.1), and `/ready` is `200`.
- `taskboard38-web` in dev after its PR merges. Verify: the dev smoke passes and the start page at `taskboard38-web.taskboard38-dev.localhost` lists the tasks and creates one (AC-001.3, AC-001.5).

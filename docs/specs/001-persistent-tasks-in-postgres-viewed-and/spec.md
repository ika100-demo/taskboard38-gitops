---
spec_id: 001-persistent-tasks-in-postgres-viewed-and
title: Persistent tasks in Postgres, viewed and created in the web UI
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks in Postgres, viewed and created in the web UI

## Problem

The Task API keeps tasks in memory only, so every restart or redeploy of the API loses every task that was recorded. And the only way to record or see a task is to call the API directly: the taskboard's website has no task features yet and is not connected to the API. Taskboard users therefore cannot rely on the taskboard at all. Now that create and list work in the API, keeping the tasks durably and putting them in front of people in the browser makes the taskboard usable for the first time.

## Stories

As a taskboard user, I want the tasks I recorded to still be there after the system restarts or is redeployed, so that I can rely on the taskboard as my list of things to do.
**Repos:** taskboard38-api, taskboard38-gitops

As a taskboard user, I want to see all tasks in the web UI, so that I do not need an API client to know what I have to do.
**Repos:** taskboard38-web, taskboard38-gitops

As a taskboard user, I want to create a task with a title and an optional due date in the web UI, so that I can write down a task from the browser.
**Repos:** taskboard38-web, taskboard38-api

## Acceptance criteria

- **AC-001.1** Given tasks "A", "B" and "C" were created through the Task API, when the API is restarted or redeployed, then `GET /tasks` returns `200` with exactly those three tasks, each with the same `id`, `title`, `due_date` and `created_at` as returned on creation, ordered oldest first.
- **AC-001.2** Given the tasks are kept in the database, when a client sends `POST /tasks` with a valid body or `GET /tasks`, then the responses keep the existing create and list contract of the Task API: `201` with `id`, `title`, `due_date`, `created_at` on create, `422` naming the field `title` or `due_date` for invalid input, and a rejected create adds no task. (guard)
- **AC-001.3** Given tasks exist, when a person who is not logged in opens the start page of the web UI, then it lists every task, oldest first, each showing its title and its due date as `YYYY-MM-DD`, or "No due date" when it has none.
- **AC-001.4** Given no task exists, when a person opens the start page of the web UI, then it shows the message "No tasks yet" instead of a list.
- **AC-001.5** Given the start page of the web UI, when a person who is not logged in enters the title "Buy milk" and the due date 2026-12-24 in the create form and submits it, then "Buy milk" with due date 2026-12-24 appears in the list without the person reloading the page, the form is cleared, and `GET /tasks` of the API contains the task.
- **AC-001.6** Given the create form of the web UI, when a person submits it with the title empty, only whitespace or longer than 200 characters, then the form shows an error message at the title field, keeps the entered values, and no task is created.
- **AC-001.7** Given the Task API or its database cannot be reached, when a person opens the start page of the web UI, then the page still loads and shows "Tasks could not be loaded. Please try again later." instead of the list; and when a person submits the create form, then it shows "The task could not be saved. Please try again." and keeps the entered values.
- **AC-001.8** Given the database cannot be reached, when a client sends `GET /tasks` or `POST /tasks`, then the API answers `503` with an error body and `/ready` reports not ready; and when the database is reachable again, then the API serves both requests again without being restarted.

## Non-goals

- Reading a single task, editing, completing or deleting tasks, in the API or in the web UI.
- Users, login, access control or per-user task lists: anyone who can reach the web UI or the API may see and create every task. Access control is a later spec, written before the system goes beyond dev.
- Filtering, sorting options, search and pagination of the list.
- Further task fields (description, priority, status, tags).
- Live updates of the list when another person creates a task (a page reload shows them).
- Carrying over tasks held in the API's memory at the moment of the switch.
- Database backups and restores (a later spec, when the system runs outside dev).

## Assumptions

- **A1** The database is one Postgres database of the system, run inside the cluster, used only by the Task API; the web UI never talks to the database directly, only to the Task API (other option: the web UI reads the database itself; affects AC-001.1, AC-001.3, AC-001.7).
- **A2** Tasks held in the API's memory when the database version is deployed are not carried over; they are lost as on any restart today, and the database starts empty (other option: a one-off copy of the in-memory tasks; affects AC-001.1, AC-001.4).
- **A3** The Task API's create and list contract stays as it is (endpoints, fields, `422` rules, oldest-first order); only the storage changes (other option: a versioned or changed contract; affects AC-001.2).
- **A4** The web UI is a single start page holding both the list and the create form, with a text field for the title and a date picker for the optional due date (other option: separate list and create pages; affects AC-001.3–AC-001.7).
- **A5** The web UI checks the title in the browser with the same rules as the API (trimmed, 1 to 200 characters) and also shows the API's `422` field error when one comes back (other option: rely on the API's answer alone; affects AC-001.6).
- **A6** The web UI lists tasks in the API's order, oldest first, and shows dates as `YYYY-MM-DD` (other option: newest first, or a localized date format; affects AC-001.3, AC-001.5).
- **A7** The error texts are English and fixed as written in AC-001.4 and AC-001.7 (other option: other wording or localization; affects AC-001.4, AC-001.7).
- **A8** When the database is down the API answers `503` and reports not ready, instead of falling back to memory (other option: a memory fallback; affects AC-001.8).
- **A9** The database lives wherever the Task API runs (today dev only) and follows it when it is promoted to staging and prod; it adds no paid service (other option: a managed database outside the cluster; affects AC-001.1).

## Notes for the architect

- AC-001.1 replaces the behaviour of the API repo's `AC-001.7` (spec `001-create-and-list-in-memory-tasks`: "tasks are lost on restart"); the API's component spec derived from this plan should supersede that criterion.
- The web UI needs the API's address wired as configuration of the system, and the API needs the database declared for the system.

## Open questions

- ~~Anyone who can reach the web UI (and today the exposed API) may see and create every task, without a login. Is that acceptable for now? (suggested: yes, no login in this spec; access control is a later spec before the system goes beyond dev; affects AC-001.3, AC-001.5)~~ Answered 2026-12-08: yes, for now; folded into AC-001.3, AC-001.5 and the non-goals.

<!-- Only what may not be decided by default (spec 149): security or access, money, destroying or migrating data, or a request too ambiguous to build. Approval is refused while any is open. Strike answered ones (~~…~~) and fold the answer into the criteria. -->

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-08 created
- 2026-12-08 priority P1 proposed: P1: normal bug or feature
- 2026-12-08 amended: open question on access answered (no login for now), folded into AC-001.3, AC-001.5 and the non-goals
- 2026-12-08 approved
- 2026-12-08 building
- 2026-12-08 done

# System Architecture

## 1. How the App Works

**FC-Command** is a single Python web application built with **FastAPI**. It serves HTML pages (using Jinja2 and HTMX) for managers on the floor and a JSON API (`/api/v1`) for automated security tests.

```mermaid
flowchart TD
    Client[Browser: HTMX and Tailwind] -->|HTTP + Cookie| Router[Routers]
    Router -->|1. Check Role| Deps[Dependencies: Auth and RBAC]
    Deps -->|403 Denied| Audit[Audit and Alerts]
    Router -->|2. Check Input| Schema[Pydantic Schemas]
    Router -->|3. Run Rules| Service[Services]
    Service -->|Pure Math| Sim[Simulation Core]
    Service -->|Save Data| DB[(PostgreSQL)]
    Service -->|Log Action| Audit
    Audit -->|Append Only| DB
    Router -->|HTML or JSON| Client
```

---

## 2. Folder Layers (Who Does What)

Code is split into separate folders so each part has only one job. Data moves strictly from top to bottom—a route never talks directly to the database.

| Folder | Role | What It Does | Talks to DB? |
| :--- | :--- | :--- | :--- |
| `app/routers/` | **The Waiter** | Receives web requests, calls a service, and sends back HTML or JSON. | No |
| `app/core/dependencies.py` | **The Bouncer** | Checks the user's login cookie and role before any route code runs. | Read-only (loads user) |
| `app/schemas/` | **The Filter** | Checks incoming data for mistakes and hides sensitive fields (like passwords) from responses. | No |
| `app/services/` | **The Chef** | Runs the business rules, saves changes, and triggers audit logs and alerts. | Yes |
| `app/simulation/` | **The Calculator** | Runs pure throughput and bottleneck math using plain numbers. | Never |
| `app/models/` | **The Blueprint** | Defines the PostgreSQL tables, relationships, and database rules. | Defines tables |
| `app/templates/` | **The Screen** | Renders safe HTML pages and small HTMX updates. | No |

---

## 3. Four Core Design Rules

* **Keep the Math Pure (`app/simulation/`):** The simulation code has zero database or web imports. This makes it fast and easy to test hundreds of bottleneck scenarios in milliseconds.
* **Check Permissions at the Door (`Depends()`):** Security checks run automatically before a route starts. If a user lacks permission, the request is blocked immediately with a `403` error.
* **All-or-Nothing Audit Logs:** Moving workers and recording the action in `audit_log` happen inside one database transaction. If the log fails to save, the worker move is cancelled so nothing happens unrecorded.
* **Deny by Default:** Every page is locked unless explicitly marked public (like `/login`). The server checks the user's role from the database on every single click.

---

## 4. How the Four Modules Connect

The codebase is organized into four security-focused modules with clear boundaries:

| Module | Focus | What It Provides to Other Modules |
| :--- | :--- | :--- |
| **Module A: Identity & Access** | Login, passwords, roles, permissions | Verified user details, permission checks (`require_permission`), and login/lockout events. |
| **Module B: API, Data & Audit** | Database tables, validation, audit chain | Safe database sessions, `audit_service.record()`, and `/api/v1` endpoints. |
| **Module C: Detection & Alerts** | Anomaly rules, alerts, incident reports | Alert checks (`anomaly_service`) plus `/alerts` and `/incidents` pages. |
| **Module D: Simulation & UI** | Zone math, dashboard, reallocation UI | Throughput formulas (`engine.py`) and the HTMX/Tailwind screens. |

---

## 5. Step-by-Step Example: Moving 3 Workers

Here is what happens when an Area Manager moves 3 workers from **Inbound** to **Pack**:

1. **Request:** The browser sends `POST /reallocations` with the form data and login cookie.
2. **Permission Check:** `dependencies.py` verifies the cookie, loads the user from PostgreSQL, and confirms they have `workers:reallocate` permission. (Associates get blocked here with `403`.)
3. **Rule Check:** `reallocation_service` checks that Inbound still has enough workers left to operate safely.
4. **Save & Log:** Inside one transaction, PostgreSQL updates the worker assignments, writes a SHA-256 hash-chained row to `audit_log`, and checks if this triggers a rapid-override alert.
5. **Update Screen:** FastAPI sends back updated HTML zone cards, and HTMX swaps them into the dashboard without reloading the page.
# Architectural & Security Decisions Log

This log records the key technical choices behind **FC-Command**, what alternatives were rejected, and when a different choice would make sense.

---

## 1. Web Framework: FastAPI (over Django and Flask)
* **Decision:** Use FastAPI with Pydantic v2 for validation and a versioned JSON API (`/api/v1`) alongside HTML routes.
* **Alternatives Considered:** Django and Flask.
* **Why It Won:** FastAPI's dependency injection (`Depends()`) enforces authentication and RBAC checks before a route executes, and Pydantic validates inputs automatically. Django's built-in admin panel and auth magic would hide the security controls I want to demonstrate, while Flask would require building validation and OpenAPI docs from scratch.

## 2. Database: PostgreSQL (over MongoDB and SQLite)
* **Decision:** Use PostgreSQL with SQLAlchemy 2.0 and Alembic migrations (using SQLite only for fast unit tests).
* **Alternatives Considered:** MongoDB and SQLite in production.
* **Why It Won:** Users, zones, worker assignments, and audit logs are strictly relational and require ACID transactions so a worker move and its audit entry succeed or fail together. PostgreSQL also allows revoking `UPDATE` and `DELETE` permissions on `audit_log` for the app user—something SQLite cannot enforce.

## 3. Authentication: Custom JWT Cookie Auth + Argon2id (over Firebase Auth)
* **Decision:** Implement sign-in using `argon2-cffi` for password hashing and `PyJWT` stored in short-lived `HttpOnly`, `SameSite=Lax` cookies.
* **Alternatives Considered:** Firebase Auth / Auth0 and `localStorage` tokens.
* **Why It Won:** Using proven cryptographic libraries avoids rolling custom crypto while letting me demonstrate password hashing, account lockouts, and session revocation directly. `HttpOnly` cookies protect session tokens from JavaScript XSS theft, whereas `localStorage` exposes tokens to scripts. *(Note: In a real enterprise deployment, I would integrate an SSO provider like Auth0 or Keycloak.)*

## 4. Frontend: Jinja2 + HTMX + Tailwind CSS (over React)
* **Decision:** Render HTML templates on the server with Jinja2 and use HTMX for live dashboard polling and partial updates.
* **Alternatives Considered:** A separate React Single-Page Application (SPA).
* **Why It Won:** One Python codebase means one deployment, zero CORS complexity, and a single source of truth for authorization on the server. Because FastAPI also exposes `/api/v1` JSON endpoints, a React frontend can be bolted on later without rewriting backend logic.

## 5. Account Lifecycle: Manager-Provisioned Accounts & Soft Deactivation (over Public Sign-Up)
* **Decision:** Area Managers provision new staff accounts; users are deactivated (`is_active = false`) rather than deleted.
* **Alternatives Considered:** Open self-registration and hard `DELETE` queries on users.
* **Why It Won:** An internal fulfillment center console should never allow random public sign-ups. Soft deactivation revokes login access immediately while preserving foreign-key links to historical `audit_log` and `incidents` records.

## 6. Anomaly Detection: Deterministic Rules (over Machine Learning)
* **Decision:** Use five configurable, rule-based checks (brute force, rapid overrides, privilege probing, off-shift activity, chain failure) that generate plain-English explanations.
* **Alternatives Considered:** Machine learning anomaly detection.
* **Why It Won:** Without real historical warehouse data, ML models are unexplainable black boxes. Deterministic rules with tunable thresholds and injectable clocks are transparent, repeatable in tests, and easy for a manager to trust.
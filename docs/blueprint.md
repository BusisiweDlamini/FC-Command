# System Blueprint: Permissions, Data & Security

## 1. Role-Based Access Control (Permission Matrix)

This matrix is the **single source of truth** for authorization. Routes check permissions (`resource:action`), never role names directly, and the server validates the user's active role from PostgreSQL on every request.

* **Roles:**
  * **Associate:** Floor worker; can view their own shift and report safety/security hazards.
  * **Process Assistant (PA):** Shift lead; can monitor zone metrics, flag bottlenecks, and triage incidents.
  * **Area Manager (AM):** Floor manager; full operational control, user provisioning, audit log verification, and security alert triage.

| Permission | Description | Associate | PA | AM |
| :--- | :--- | :---: | :---: | :---: |
| `shift:view_own` | View own assigned zone and shift hours | Yes | Yes | Yes |
| `safety:report` | Submit a safety or security incident report | Yes | Yes | Yes |
| `kpi:view` | View live 4-zone dashboard and metrics | No | Yes | Yes |
| `bottleneck:flag` | Flag a zone constraint for review | No | Yes | Yes |
| `incident:update` | Change incident status (`open` -> `investigating` -> `resolved`) | No | Yes | Yes |
| `workers:reallocate` | Preview and commit worker moves between zones | No | No | Yes |
| `scenario:load` | Load or reset simulated shift scenarios | No | No | Yes |
| `audit:view` | View and verify the tamper-evident audit log | No | No | Yes |
| `alerts:view` | View and acknowledge security anomaly alerts | No | No | Yes |
| `users:manage` | Provision new staff accounts and deactivate users | No | No | Yes |

---

## 2. Database Schema (ER Diagram)

**FC-Command** uses **PostgreSQL** with strict foreign keys, check constraints, and ACID transactions. Users are never deleted (only deactivated via `is_active = false`) so audit history is never orphaned.

```mermaid
erDiagram
    USERS ||--o{ ASSIGNMENTS : "assigned to"
    ZONES ||--o{ ASSIGNMENTS : "staffed by"
    ZONES ||--o{ METRIC_SNAPSHOTS : "logs"
    USERS ||--o{ INCIDENTS : "reports"
    USERS ||--o{ AUDIT_LOG : "performs"
    USERS ||--o{ SECURITY_ALERTS : "triggers"

    USERS {
        int id PK
        string email UK
        string name
        string password_hash
        string role
        boolean is_active
        int failed_logins
        datetime locked_until
        time shift_start
        time shift_end
    }
    ZONES {
        int id PK
        string name UK
        float rate_per_worker
        float max_capacity
        int max_workers
        int sort_order
    }
    ASSIGNMENTS {
        int id PK
        int user_id FK
        int zone_id FK
        date shift_date
        datetime created_at
    }
    METRIC_SNAPSHOTS {
        int id PK
        int zone_id FK
        datetime captured_at
        float uph
        int backlog
        float utilisation
        string scenario
    }
    INCIDENTS {
        int id PK
        int reporter_id FK
        string type
        string severity
        string description
        string status
        datetime created_at
    }
    AUDIT_LOG {
        int id PK
        int seq UK
        int actor_id FK
        string actor_role
        string action
        string resource_type
        string resource_id
        json previous_value
        json new_value
        datetime created_at
        string prev_hash
        string hash UK
    }
    SECURITY_ALERTS {
        int id PK
        string rule_id
        string severity
        int user_id FK
        string explanation
        json evidence_audit_ids
        string status
        datetime created_at
    }
```

### Key Database Rules
* **No Double-Booking:** `assignments` enforces a unique constraint on `(user_id, shift_date)` so a worker cannot be assigned to two zones on the same shift.
* **Append-Only Audit Log:** The application's database user is granted `INSERT` and `SELECT` only on `audit_log` (no `UPDATE` or `DELETE`). Each entry stores a SHA-256 hash combining its own data with `prev_hash`.
* **Disposable Simulation Metrics:** `metric_snapshots` is isolated from security records so scenarios can be reset cleanly without touching `audit_log` or `users`.

---

## 3. Threat Model & Security Controls (STRIDE)

Trust boundaries exist between the **Browser/API Client** (untrusted input), the **FastAPI Application** (enforces auth, validation, and business rules), and **PostgreSQL** (enforces relational constraints and append-only audit rules).

| Threat (STRIDE) | Attack Scenario | Security Control | Automated Test (`pytest`) |
| :--- | :--- | :--- | :--- |
| **Spoofing** | Attacker guesses a manager's password or forges a session cookie. | Argon2id password hashing; 15-min lockout after 5 failed logins; short-lived signed JWT in `HttpOnly`, `SameSite=Lax` cookie. | 5th failed login locks account and raises Alert `R1`; tampered/expired JWT returns `401`. |
| **Tampering** | Rogue manager alters database rows to hide an unauthorized reallocation. | SHA-256 hash chain on `audit_log`, serialised writes, and revoked DB `UPDATE`/`DELETE` permissions. | Modifying an audit row in SQL causes `verify_chain()` to fail and name the exact tampered sequence ID. |
| **Repudiation** | Manager denies moving workers or closing a critical safety incident. | Every state change writes an atomic audit record capturing `actor_id`, `actor_role`, timestamp, `previous_value`, and `new_value`. | Reallocation commit test verifies both assignment update and audit entry exist in the same transaction. |
| **Information Disclosure** | API leaks password hashes or Associate views confidential audit logs. | Strict Pydantic response schemas exclude secrets; RBAC blocks unauthorized routes; zero PII logged in audit entries. | Response schema tests confirm `password_hash` never appears in JSON; Associate gets `403` on `/audit`. |
| **Denial of Service** | Script floods login or reallocation endpoints to degrade floor operations. | Per-IP/user rate limiting on auth routes; per-action worker move caps; request size limits. | Rate-limit test confirms excessive requests receive `429 Too Many Requests`. |
| **Elevation of Privilege** | Associate sends a forged `POST /reallocations` request or injects `"role": "AM"` into a payload. | Server-side `require_permission` dependency on every route; role fields ignored in client request schemas. | Parametrised role-by-route matrix test confirms Associate gets `403` on every AM endpoint and triggers Alert `R3`. |

---

## 4. Core Demo User Stories (Acceptance Criteria)

These stories define the exact end-to-end flow for the MVP and map directly to automated integration and security tests:

1. **Blocked Unauthorized Reallocation (Security)**
   * **Given** I am logged in as an `Associate`, **when** I send a request to `POST /reallocations`, **then** the server blocks the request with `403 Forbidden`, records a permission-denial audit event, and triggers a Privilege Probing alert after 3 attempts.
2. **Bottleneck Identification (Operations)**
   * **Given** I am logged in as an `Area Manager` and the *Pack bottleneck* scenario is loaded, **when** I view the dashboard, **then** the `Pack` zone is flagged as the primary bottleneck with a plain-English explanation of inflow vs. capacity.
3. **Reallocation Preview & Commit (Decision Support)**
   * **Given** `Pack` is bottlenecked, **when** I preview moving 3 workers from `Inbound` to `Pack`, **then** I see projected UPH for both zones before saving; **when** I confirm, the assignments update and a hash-chained audit entry is recorded atomically.
4. **Tamper-Evident Audit Verification (Integrity)**
   * **Given** an audit row has been altered directly in the database, **when** I click **Verify Chain** on the Audit Log page, **then** the system flags a critical chain failure and identifies the first tampered entry.
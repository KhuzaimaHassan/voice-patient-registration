# Voice Patient Registration

<p align="center">
  <strong>Voice-first patient intake agent (Vapi.ai) and FastAPI + PostgreSQL backend (MVP)</strong>
</p>

<p align="center">
  <a href="https://github.com/KhuzaimaHassan/voice-patient-registration"><img src="https://img.shields.io/badge/GitHub-Repository-blue?logo=github" alt="Repository"></a>
  <a href="https://voice-patient-registration-b4n2.onrender.com/docs"><img src="https://img.shields.io/badge/Swagger%20Docs-OpenAPI-009688?logo=fastapi&logoColor=white" alt="Swagger Docs"></a>
  <img src="https://img.shields.io/badge/Python-3.11%2B-blue?logo=python&logoColor=white" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/FastAPI-0.141.1-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Postgres-Supabase-3ECF8E?logo=supabase&logoColor=white" alt="Supabase Postgres">
  <img src="https://img.shields.io/badge/Voice-Vapi.ai-7B2CBF" alt="Vapi.ai">
</p>

---

## Table of Contents

- [Overview & Deployment Links](#overview--deployment-links)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Conversational Intake Flow](#conversational-intake-flow)
- [API & Webhook Reference](#api--webhook-reference)
- [Design Decisions & Trade-offs](#design-decisions--trade-offs)
- [Local Development Setup](#local-development-setup)
- [Testing](#testing)
- [Repository Layout](#repository-layout)
- [Known Limitations & Roadmap](#known-limitations--roadmap)

---

## Overview & Deployment Links

This project implements a voice-based patient registration MVP. A caller dials a Vapi-provisioned U.S. phone number, speaks with an AI assistant configured in Vapi.ai to collect required and optional intake fields, verbally confirms a read-back summary, and triggers a webhook call to a FastAPI backend that validates and persists the record to PostgreSQL.

| Resource | Details |
|---|---|
| **Vapi Inbound Number** | `+1 (346) 344-1337` *(configured in Vapi dashboard)* |
| **API Base URL** | `https://voice-patient-registration-b4n2.onrender.com` |
| **Swagger UI / ReDoc** | [Swagger UI (`/docs`)](https://voice-patient-registration-b4n2.onrender.com/docs) · [ReDoc (`/redoc`)](https://voice-patient-registration-b4n2.onrender.com/redoc) |
| **Health Check** | [GET `/health`](https://voice-patient-registration-b4n2.onrender.com/health) |
| **Vapi Tool Webhook** | `POST https://voice-patient-registration-b4n2.onrender.com/vapi/register-patient` |
| **Repository** | [github.com/KhuzaimaHassan/voice-patient-registration](https://github.com/KhuzaimaHassan/voice-patient-registration) |

---

## System Architecture

```text
                       ┌─────────────────────────┐
                       │   Caller (Mobile/PSTN)  │
                       └────────────┬────────────┘
                                    │ Dial: +1 (346) 344-1337
                                    ▼
                       ┌─────────────────────────┐
                       │   Free Vapi US Number   │
                       │   (Vapi Telephony)      │
                       └────────────┬────────────┘
                                    │
                                    ▼
       ┌────────────────────────────────────────────────────────┐
       │             Vapi.ai Assistant (Dashboard)              │
       │  • Preset: Cost Saver (Soniox STT + GPT-5 Mini +       │
       │    Elliot v2 TTS)                                      │
       │  • Tool: register_patient                              │
       └────────────────────────────┬───────────────────────────┘
                                    │ POST /vapi/register-patient
                                    │ Header: X-Vapi-Secret (or Bearer)
                                    ▼
       ┌────────────────────────────────────────────────────────┐
       │             FastAPI Backend (Render.com)               │
       │  ├─ POST /vapi/register-patient  (Vapi envelope)       │
       │  ├─ /patients                    (REST CRUD API)       │
       │  ├─ Service: patient_service.create_patient_record()   │
       │  └─ Validation: Pydantic v2 (schemas.py)               │
       └────────────────────────────┬───────────────────────────┘
                                    │ SQLAlchemy 2.x (asyncpg)
                                    ▼
       ┌────────────────────────────────────────────────────────┐
       │           PostgreSQL (Supabase / PgBouncer)            │
       │  • Table: patients (DB CHECK constraints & indexes)    │
       │  • Soft delete: deleted_at IS NULL                     │
       └────────────────────────────────────────────────────────┘
```

### Key Backend Capabilities (Implemented in Code)
- **Dual Interface Sharing One Service Layer**: `POST /patients` (standard REST) and `POST /vapi/register-patient` (Vapi tool-call envelope) both validate with `PatientCreate` and persist via `app/services/patient_service.py:create_patient_record`.
- **Schema & Database Validation**: Enforced in both Pydantic (`app/schemas.py`) and PostgreSQL `CHECK` constraints (`app/models.py`):
  - `date_of_birth`: must be in the past and within the last 150 years.
  - `sex`: `male`, `female`, `other`, or `prefer_not_to_say`.
  - `phone_number` & `emergency_contact_phone`: E.164 format (`^\+[1-9]\d{7,14}$`).
  - `state`: 2 uppercase letters (`^[A-Z]{2}$`).
  - `zip_code`: 5-digit or ZIP+4 (`^\d{5}(-\d{4})?$`).
- **Webhook Authentication**: `POST /vapi/register-patient` strictly requires `VAPI_WEBHOOK_SECRET` to be configured and matched against the `x-vapi-secret` header or `Authorization: Bearer <secret>` header, returning `401 Unauthorized` otherwise.
- **Soft Deletes**: `DELETE /patients/{id}` sets `deleted_at` rather than removing rows; all `/patients` queries filter `deleted_at IS NULL`.
- **PgBouncer Compatibility**: `app/database.py` disables asyncpg statement caches (`statement_cache_size=0`, `prepared_statement_cache_size=0`) and bounds pooling (`pool_size=5`, `max_overflow=2`, `pool_pre_ping=True`).

---

## Tech Stack

| Layer | Component | Details |
|---|---|---|
| **Voice Platform** | Vapi.ai | Telephony, STT/LLM/TTS orchestration, and tool-call webhook (configured in Vapi dashboard; see `docs/11-vapi-assistant-config.md`) |
| **Vapi Preset** | Cost Saver | Soniox (`STT RT v5`), GPT-5 Mini (Vapi OpenAI integration), Elliot v2 voice (documented in `docs/01-tech-stack.md` & `docs/11-vapi-assistant-config.md`) |
| **API Framework** | FastAPI `0.141.1` | Python 3.11+, async routes, Swagger (`/docs`), ReDoc (`/redoc`) |
| **Validation** | Pydantic `2.13.5` | `pydantic-settings 2.15.0`, `email-validator 2.3.0` |
| **ORM & Migrations** | SQLAlchemy `2.0.52` + Alembic `1.19.2` | Async engine with `asyncpg 0.31.0` |
| **Database** | Supabase PostgreSQL | Managed Postgres (free tier, 500 MB) |
| **Hosting** | Render.com | Free Web Service configured via `render.yaml` |
| **Testing** | pytest `9.1.1` + httpx `0.28.1` | `pytest-asyncio 1.4.0` |

---

## Conversational Intake Flow

The assistant behavior is defined in the Vapi system prompt (`docs/11-vapi-assistant-config.md`), not enforced by backend state machines:

```mermaid
flowchart TD
    Start([Caller Dials In]) --> Greeting["Greeting & Explanation"]

    subgraph P1 ["Phase 1: Sequential Required Intake"]
        direction TB
        F1["First & Last Name"] --> F2["Date of Birth (YYYY-MM-DD)"]
        F2 --> F3["Sex (male / female / other / prefer_not_to_say)"]
        F3 --> F4["Phone Number (+1 E.164)"]
        F4 --> F5["Street Address"]
        F5 --> F6["City & State (2-letter code)"]
        F6 --> F7["ZIP Code (5 digits)"]
    end

    Greeting --> P1

    subgraph P2 ["Phase 2: Optional Fields Offer"]
        Offer{"Offer optional details?"}
        Offer -- Yes --> OptFields["Collect: Apt/Suite, Email,<br/>Insurance, Language, Emergency Contact"]
        Offer -- "No / Skip" --> ReadBack
        OptFields --> ReadBack
    end

    P1 --> Offer

    subgraph P3 ["Phase 3: Read-Back & Confirmation Loop"]
        ReadBack["Read back all collected details"]
        Confirm{"Caller confirms?"}
        ReadBack --> Confirm
        Confirm -- "No / Correction" --> Correct["Update field"]
        Correct --> ReadBack
    end

    Confirm -- "Yes" --> ToolCall["Call register_patient<br/>POST /vapi/register-patient"]
    ToolCall --> EndCall([Spoken Result & Hang Up])
```

---

## API & Webhook Reference

All standard endpoints and global error handlers (`404`, `422`, `500`, and `HTTPException` such as `401`) return the unified envelope:

```json
{
  "data": { ... },
  "error": null
}
```

`POST /vapi/register-patient` returns Vapi's expected `results` array on handled outcomes (validation errors, missing `toolCalls`, DB errors, and success) with HTTP `200`, and returns the standard `401` error envelope if authentication fails:

```json
{
  "results": [
    {
      "toolCallId": "<id>",
      "result": "Patient Jane Doe has been successfully registered with ID <uuid>."
    }
  ]
}
```

### Endpoints

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `GET` | `/` | Service metadata (`name`, `status`, `version`, links) | None |
| `GET` | `/health` | Health check (`{"data": {"status": "ok"}, "error": null}`) — does not query DB | None |
| `GET` | `/docs` | Swagger UI | None |
| `GET` | `/redoc` | ReDoc UI | None |
| `GET` | `/patients` | List active patients. Query params: `phone`, `last_name`, `city`, `state`, `limit` (1–200, default 50), `offset` (default 0) | None |
| `GET` | `/patients/{id}` | Retrieve active patient by UUID | None |
| `POST` | `/patients` | Create patient (`PatientCreate` JSON body) | None |
| `PUT` | `/patients/{id}` | Partial update (`PatientUpdate` JSON body; at least one field required) | None |
| `DELETE` | `/patients/{id}` | Soft-delete patient (sets `deleted_at`) | None |
| `POST` | `/vapi/register-patient` | Vapi tool-call webhook (`message.toolCalls[0].function.arguments`) | `X-Vapi-Secret` or `Authorization: Bearer` (**Required**) |

---

## Design Decisions & Trade-offs

1. **Vapi Free U.S. Number vs. Twilio**: Vapi's built-in Free Vapi Number was used instead of Twilio SIP trunking to avoid Twilio trial country and caller-verification restrictions.
2. **Vapi Cost Saver Preset vs. External Groq LLM**: The original plan (`docs/06-setup-provisioning.md`) targeted Groq (`llama-3.3-70b-versatile`) as a custom LLM. The active Vapi configuration uses Vapi's Cost Saver preset (Soniox STT, GPT-5 Mini, Elliot v2) for unified Vapi billing, built-in tool calling, and lower observed per-call spend during manual testing (Groq remains documented as a fallback in `docs/11-vapi-assistant-config.md`).
3. **Supabase Postgres vs. SQLite**: Render's free Web Service uses an ephemeral filesystem that resets on restarts/redeploys, so managed Supabase PostgreSQL is used for persistence.
4. **Separate `/vapi/register-patient` Route vs. Dual-Format `/patients`**: Keeping `/vapi/register-patient` separate preserves the clean REST contract on `/patients` while isolating Vapi's nested request/response envelope in `app/routers/vapi_webhook.py`.

---

## Local Development Setup

### Prerequisites
- Python 3.11+
- A running PostgreSQL database (local Postgres or Supabase)

### 1. Install Dependencies

```bash
git clone https://github.com/KhuzaimaHassan/voice-patient-registration.git
cd voice-patient-registration/backend

python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# macOS / Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

### 2. Configure Environment Variables

```bash
cp .env.example .env
```

Variables read by `app/config.py` (`Settings`):

| Variable | Required | Default | Description |
|---|---|---|---|
| `DATABASE_URL` | Yes | — | Async Postgres URL (`postgresql+asyncpg://...`) |
| `VAPI_WEBHOOK_SECRET` | Yes (at runtime for webhook) | `""` | Shared secret checked on `POST /vapi/register-patient` |
| `ENVIRONMENT` | No | `"production"` | `"development"` (enables SQLAlchemy `echo=True`) or `"production"` |
| `LOG_LEVEL` | No | `"INFO"` | `DEBUG`, `INFO`, `WARNING`, `ERROR`, or `CRITICAL` |
| `ALLOWED_ORIGINS` | No | `""` | Comma-separated CORS origins; if empty, CORS middleware is not added |

### 3. Run Migrations & Start Server

```bash
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

Interactive docs will be available at `http://localhost:8000/docs`.

---

## Testing

Tests live in `backend/tests/` (11 tests total across `test_patients_api.py` and `test_vapi_webhook.py`):

```bash
cd backend
pytest tests/ -v
```

> **Note:** The test suite connects to the PostgreSQL instance configured in `DATABASE_URL` (via `.env`). Eight tests covering system endpoints, webhook validation errors, missing `toolCalls`, and `X-Vapi-Secret` auth run without hitting the DB, while the 3 DB-backed integration tests (`test_patient_full_lifecycle`, `test_patient_validation_errors`, `test_vapi_register_patient_success`) require a reachable PostgreSQL server with migrations applied.

---

## Repository Layout

```text
voice-patient-registration/
├── .gitignore
├── README.md
├── render.yaml                                  # Render Blueprint configuration
├── docs/                                        # Architecture, API, schema, and Vapi specs
│   ├── 00-architecture.md
│   ├── 01-tech-stack.md
│   ├── 02-database-schema.md
│   ├── 03-api-spec.md
│   ├── 04-voice-agent-design.md
│   ├── 05-env-and-secrets.md
│   ├── 06-setup-provisioning.md
│   ├── 07-testing-plan.md
│   ├── 08-readme-template.md
│   ├── 09-next-steps-bonus.md
│   ├── 10-render-config.md
│   └── 11-vapi-assistant-config.md
└── backend/
    ├── .env.example
    ├── alembic.ini
    ├── pytest.ini
    ├── requirements.txt
    ├── alembic/
    │   ├── env.py
    │   ├── script.py.mako
    │   └── versions/
    │       └── 20260905_1354_0863f9b487d0_create_patients_table.py
    ├── app/
    │   ├── config.py                            # Settings & environment loading
    │   ├── database.py                          # Async SQLAlchemy engine & get_db
    │   ├── main.py                              # FastAPI app, CORS, error handlers, / & /health
    │   ├── models.py                            # Patient ORM model, CHECK constraints, indexes
    │   ├── schemas.py                           # Pydantic v2 schemas & field validators
    │   ├── routers/
    │   │   ├── patients.py                      # /patients CRUD endpoints
    │   │   └── vapi_webhook.py                  # POST /vapi/register-patient webhook
    │   └── services/
    │       └── patient_service.py               # create_patient_record()
    └── tests/
        ├── conftest.py
        ├── test_patients_api.py
        └── test_vapi_webhook.py
```

---

## Known Limitations & Roadmap

### Known Limitations
- **MVP Security Scope**: `POST /vapi/register-patient` enforces `X-Vapi-Secret` / `Bearer` authentication, but the `/patients` CRUD endpoints have no authentication or rate limiting.
- **Not HIPAA-Compliant**: No vendor BAAs, audit logging, or field-level encryption at rest are implemented.
- **No Duplicate-Caller Handling**: Duplicate phone numbers create new patient rows (the partial index `idx_patients_phone` exists in `models.py`, but HTTP `409` duplicate detection is not implemented).
- **Basic State Validation**: `state` is validated against `^[A-Z]{2}$` (any two uppercase letters), not against a list of valid U.S. postal abbreviations.
- **Free-Tier Constraints**: Render's free Web Service spins down after 15 minutes of inactivity (causing cold-start latency unless kept warm with an external `/health` ping), and Supabase/Vapi free tiers carry storage and trial-credit caps.

### Planned Enhancements (`docs/09-next-steps-bonus.md`)
- Duplicate caller detection (`409` + update flow via `PUT /patients/{id}`)
- Post-registration SMS confirmation
- Read-only admin dashboard
- Multilingual call routing
- Outbound EHR webhook notifications

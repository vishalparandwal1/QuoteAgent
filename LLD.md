# Low-Level Design (LLD)
## AI-Powered Agentic Platform for Automated Local Service Discovery & Quotation

| | |
|---|---|
| **Author** | Vishal Parandwal |
| **Version** | 1.0 |
| **Status** | Draft |
| **Companion Document** | `docs/HLD.md` |
| **Last Updated** | 2026-06-30 |

---

## Table of Contents

1. [Purpose of This Document](#1-purpose-of-this-document)
2. [Repository / Folder Structure](#2-repository--folder-structure)
3. [Agent State Schema](#3-agent-state-schema)
4. [Module Breakdown](#4-module-breakdown)
5. [LangGraph Node Specifications](#5-langgraph-node-specifications)
6. [LangGraph Graph Definition](#6-langgraph-graph-definition)
7. [Database Schema (DDL)](#7-database-schema-ddl)
8. [API Contract](#8-api-contract)
9. [Webhook Handling — Vapi Callbacks](#9-webhook-handling--vapi-callbacks)
10. [Error Handling Strategy](#10-error-handling-strategy)
11. [Retry & Idempotency Logic](#11-retry--idempotency-logic)
12. [Configuration & Environment Variables](#12-configuration--environment-variables)
13. [Class Diagrams](#13-class-diagrams)
14. [Testing Strategy](#14-testing-strategy)

---

## 1. Purpose of This Document

The HLD defines *what* the system does and how its major components relate. This LLD defines *how* each component is built internally — module boundaries, function signatures, state shapes, error handling, and the exact graph definition that becomes code. Everything in this document should translate to Python with minimal additional design decisions made at the keyboard.

---

## 2. Repository / Folder Structure

```
local-services-agent/
│
├── frontend/                          # Angular application
│   └── src/app/
│       ├── auth/
│       ├── dashboard/
│       ├── service-request/
│       └── quotation-comparison/
│
├── backend/
│   ├── main.py                        # FastAPI app entrypoint
│   │
│   ├── api/
│   │   ├── routes/
│   │   │   ├── auth.py                # /api/auth/*
│   │   │   ├── requests.py            # /api/requests/*
│   │   │   └── webhooks.py            # /api/webhooks/vapi
│   │   └── dependencies.py            # JWT auth dependency, DB session
│   │
│   ├── agent/
│   │   ├── graph.py                   # LangGraph StateGraph definition
│   │   ├── state.py                   # AgentState TypedDict
│   │   ├── nodes/
│   │   │   ├── parse_request.py
│   │   │   ├── search_businesses.py
│   │   │   ├── call_businesses.py
│   │   │   ├── extract_information.py
│   │   │   ├── negotiate.py
│   │   │   ├── compare_quotations.py
│   │   │   └── recommend.py
│   │   └── prompts/
│   │       ├── parse_prompt.py
│   │       ├── extract_prompt.py
│   │       └── recommend_prompt.py
│   │
│   ├── services/
│   │   ├── google_maps_service.py     # Places API wrapper
│   │   ├── vapi_service.py            # Vapi call trigger + status
│   │   ├── openai_service.py          # OpenAI client wrapper
│   │   └── pdf_service.py             # Quotation PDF export (future)
│   │
│   ├── models/                        # SQLAlchemy ORM models
│   │   ├── user.py
│   │   ├── service_request.py
│   │   ├── business.py
│   │   ├── call.py
│   │   ├── quote.py
│   │   └── recommendation.py
│   │
│   ├── schemas/                       # Pydantic request/response schemas
│   │   ├── auth_schema.py
│   │   ├── request_schema.py
│   │   └── quote_schema.py
│   │
│   ├── core/
│   │   ├── config.py                  # env var loading via pydantic-settings
│   │   ├── security.py                # JWT encode/decode, password hashing
│   │   └── logging.py                 # structured logger setup
│   │
│   ├── db/
│   │   ├── session.py                 # async SQLAlchemy session
│   │   └── migrations/                # Alembic migrations
│   │
│   └── tests/
│       ├── unit/
│       └── integration/
│
├── docker-compose.yml
├── Dockerfile.backend
├── Dockerfile.frontend
├── .env.example
└── docs/
    ├── HLD.md
    ├── LLD.md                          # this document
    └── API_CONTRACT.md
```

---

## 3. Agent State Schema

This is the single object that flows through every LangGraph node. Every node reads from it and returns a partial update merged back into it.

```python
# backend/agent/state.py

from typing import TypedDict, Literal, Optional
from datetime import datetime


class Intent(TypedDict):
    service_type: str          # e.g. "gym", "pest control"
    location: str               # e.g. "Bandra, Mumbai"
    budget: Optional[float]     # e.g. 2000.0
    currency: str                # default "INR"
    preferences: list[str]      # e.g. ["AC", "24x7", "personal trainer"]


class BusinessRecord(TypedDict):
    id: str                      # internal UUID, generated on insert
    google_place_id: str
    name: str
    phone: Optional[str]
    address: str
    rating: Optional[float]


class CallResult(TypedDict):
    business_id: str
    vapi_call_id: Optional[str]
    status: Literal["pending", "in_progress", "completed", "no_answer", "voicemail", "failed"]
    transcript: Optional[str]
    attempt_count: int
    called_at: Optional[datetime]


class ExtractedQuote(TypedDict):
    business_id: str
    price: Optional[float]
    hours: Optional[str]
    offer: Optional[str]
    notes: Optional[str]
    confidence_score: float      # 0.0 - 1.0, how sure the extraction is


class Recommendation(TypedDict):
    business_id: str
    justification: str
    rank: int


class AgentState(TypedDict):
    # input
    request_id: str
    user_id: str
    raw_request: str

    # populated by parse_request node
    intent: Optional[Intent]

    # populated by search_businesses node
    businesses: list[BusinessRecord]

    # populated by call_businesses node
    call_results: list[CallResult]

    # populated by extract_information node
    quotes: list[ExtractedQuote]

    # populated by negotiate node (optional path)
    negotiation_applied: bool

    # populated by compare_quotations + recommend nodes
    ranked_quotes: list[ExtractedQuote]
    recommendation: Optional[Recommendation]

    # workflow metadata
    status: Literal["running", "completed", "failed"]
    error: Optional[str]
    current_node: str
```

**Design rule:** nodes never mutate `AgentState` directly — each node function returns a `dict` containing only the keys it updates. LangGraph merges this into the running state. This keeps nodes pure and independently testable.

---

## 4. Module Breakdown

### 4.1 `services/google_maps_service.py`

```python
class GoogleMapsService:
    def __init__(self, api_key: str): ...

    async def search_businesses(
        self,
        service_type: str,
        location: str,
        max_results: int = 8
    ) -> list[BusinessRecord]:
        """
        Calls Google Places Text Search API.
        Returns up to max_results businesses with name, phone,
        address, rating, and google_place_id.
        Filters out results with no phone number.
        """

    async def get_place_details(self, place_id: str) -> dict:
        """Fetches full details for a single place (used for phone backfill)."""
```

### 4.2 `services/vapi_service.py`

```python
class VapiService:
    def __init__(self, api_key: str, webhook_url: str): ...

    async def initiate_call(
        self,
        phone_number: str,
        business_name: str,
        questions: list[str],
        request_id: str
    ) -> str:
        """
        Triggers an outbound AI voice call via Vapi.
        Passes request_id as call metadata so the webhook
        callback can be matched back to the correct AgentState.
        Returns vapi_call_id.
        """

    async def get_call_status(self, vapi_call_id: str) -> CallResult:
        """Polling fallback if webhook delivery fails."""
```

### 4.3 `services/openai_service.py`

```python
class OpenAIService:
    def __init__(self, api_key: str, model: str = "gpt-4.1"): ...

    async def parse_intent(self, raw_request: str) -> Intent:
        """Sends raw_request with a structured-output schema, returns Intent."""

    async def extract_quote(
        self,
        transcript: str,
        business_name: str
    ) -> ExtractedQuote:
        """Extracts price/hours/offer/notes + confidence_score from a transcript."""

    async def generate_recommendation(
        self,
        intent: Intent,
        quotes: list[ExtractedQuote]
    ) -> Recommendation:
        """Picks the best quote against user intent, returns justification text."""
```

### 4.4 `core/security.py`

```python
def hash_password(plain_password: str) -> str: ...
def verify_password(plain_password: str, hashed: str) -> bool: ...
def create_access_token(user_id: str, expires_minutes: int = 30) -> str: ...
def create_refresh_token(user_id: str) -> str: ...
def decode_token(token: str) -> dict: ...
```

---

## 5. LangGraph Node Specifications

Each node is a pure async function: `async def node(state: AgentState) -> dict`.

### 5.1 `parse_request`

```python
async def parse_request(state: AgentState) -> dict:
    intent = await openai_service.parse_intent(state["raw_request"])
    return {
        "intent": intent,
        "current_node": "parse_request"
    }
```

### 5.2 `search_businesses`

```python
async def search_businesses(state: AgentState) -> dict:
    intent = state["intent"]
    businesses = await maps_service.search_businesses(
        service_type=intent["service_type"],
        location=intent["location"]
    )
    # persist immediately so partial progress isn't lost on failure
    await persist_businesses(state["request_id"], businesses)
    return {
        "businesses": businesses,
        "current_node": "search_businesses"
    }
```

### 5.3 `call_businesses`

```python
async def call_businesses(state: AgentState) -> dict:
    intent = state["intent"]
    questions = build_questions_from_intent(intent)

    call_results = []
    # parallel dispatch, bounded concurrency to respect Vapi rate limits
    semaphore = asyncio.Semaphore(3)

    async def call_one(business: BusinessRecord) -> CallResult:
        async with semaphore:
            if not business["phone"]:
                return {"business_id": business["id"], "status": "failed",
                        "attempt_count": 0, "transcript": None,
                        "vapi_call_id": None, "called_at": None}
            call_id = await vapi_service.initiate_call(
                phone_number=business["phone"],
                business_name=business["name"],
                questions=questions,
                request_id=state["request_id"]
            )
            return {"business_id": business["id"], "vapi_call_id": call_id,
                     "status": "in_progress", "attempt_count": 1,
                     "transcript": None, "called_at": datetime.utcnow()}

    call_results = await asyncio.gather(*[call_one(b) for b in state["businesses"]])
    return {
        "call_results": list(call_results),
        "current_node": "call_businesses"
        # NOTE: actual transcripts arrive asynchronously via webhook,
        # not in this node's return value — see Section 9
    }
```

### 5.4 `extract_information`

```python
async def extract_information(state: AgentState) -> dict:
    quotes = []
    for call in state["call_results"]:
        if call["status"] != "completed" or not call["transcript"]:
            continue
        business = next(b for b in state["businesses"] if b["id"] == call["business_id"])
        quote = await openai_service.extract_quote(
            transcript=call["transcript"],
            business_name=business["name"]
        )
        quotes.append(quote)
    return {
        "quotes": quotes,
        "current_node": "extract_information"
    }
```

### 5.5 `negotiate` (conditional)

```python
async def negotiate(state: AgentState) -> dict:
    """
    Only runs if routing condition determines negotiation applies
    (e.g. all quotes exceed budget). Triggers a second round of
    calls with a counter-offer script. Kept simple in v1: flags
    over-budget quotes rather than re-calling automatically.
    """
    intent = state["intent"]
    budget = intent.get("budget")
    flagged = [q for q in state["quotes"] if budget and q["price"] and q["price"] > budget]
    return {
        "negotiation_applied": len(flagged) > 0,
        "current_node": "negotiate"
    }
```

### 5.6 `compare_quotations`

```python
async def compare_quotations(state: AgentState) -> dict:
    ranked = sorted(
        [q for q in state["quotes"] if q["price"] is not None],
        key=lambda q: (q["price"], -q["confidence_score"])
    )
    return {
        "ranked_quotes": ranked,
        "current_node": "compare_quotations"
    }
```

### 5.7 `recommend`

```python
async def recommend(state: AgentState) -> dict:
    if not state["ranked_quotes"]:
        return {
            "recommendation": None,
            "status": "failed",
            "error": "No valid quotes collected",
            "current_node": "recommend"
        }
    recommendation = await openai_service.generate_recommendation(
        intent=state["intent"],
        quotes=state["ranked_quotes"]
    )
    await persist_final_result(state["request_id"], state["ranked_quotes"], recommendation)
    return {
        "recommendation": recommendation,
        "status": "completed",
        "current_node": "recommend"
    }
```

---

## 6. LangGraph Graph Definition

```python
# backend/agent/graph.py

from langgraph.graph import StateGraph, END
from agent.state import AgentState
from agent.nodes import (
    parse_request, search_businesses, call_businesses,
    extract_information, negotiate, compare_quotations, recommend
)

def needs_negotiation(state: AgentState) -> str:
    return "negotiate" if state.get("negotiation_applied") else "compare_quotations"

def build_graph():
    graph = StateGraph(AgentState)

    graph.add_node("parse_request", parse_request)
    graph.add_node("search_businesses", search_businesses)
    graph.add_node("call_businesses", call_businesses)
    graph.add_node("extract_information", extract_information)
    graph.add_node("negotiate", negotiate)
    graph.add_node("compare_quotations", compare_quotations)
    graph.add_node("recommend", recommend)

    graph.set_entry_point("parse_request")
    graph.add_edge("parse_request", "search_businesses")
    graph.add_edge("search_businesses", "call_businesses")
    graph.add_edge("call_businesses", "extract_information")

    # conditional branch: negotiate only if over budget
    graph.add_conditional_edges(
        "extract_information",
        needs_negotiation,
        {"negotiate": "negotiate", "compare_quotations": "compare_quotations"}
    )
    graph.add_edge("negotiate", "compare_quotations")
    graph.add_edge("compare_quotations", "recommend")
    graph.add_edge("recommend", END)

    return graph.compile()


agent_graph = build_graph()
```

**Important runtime note:** because `call_businesses` triggers async Vapi calls that complete via webhook (not synchronously), the graph execution for v1 actually pauses after `call_businesses` and resumes when all webhooks for a `request_id` have been received (or a timeout elapses). This is implemented as a polling/wait step in the FastAPI route, not inside the graph itself — see Section 9.

---

## 7. Database Schema (DDL)

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    hashed_password VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE service_requests (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    raw_request TEXT NOT NULL,
    service_type VARCHAR(100),
    location VARCHAR(255),
    budget NUMERIC(10, 2),
    status VARCHAR(20) NOT NULL DEFAULT 'running',
    error TEXT,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE businesses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    request_id UUID NOT NULL REFERENCES service_requests(id),
    google_place_id VARCHAR(255),
    name VARCHAR(255) NOT NULL,
    phone VARCHAR(50),
    address TEXT,
    rating NUMERIC(2, 1),
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE calls (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    business_id UUID NOT NULL REFERENCES businesses(id),
    vapi_call_id VARCHAR(255),
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    transcript TEXT,
    attempt_count INT NOT NULL DEFAULT 0,
    called_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE quotes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id UUID NOT NULL REFERENCES calls(id),
    request_id UUID NOT NULL REFERENCES service_requests(id),
    price NUMERIC(10, 2),
    hours VARCHAR(100),
    offer TEXT,
    notes TEXT,
    confidence_score NUMERIC(3, 2),
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE recommendations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    request_id UUID NOT NULL REFERENCES service_requests(id),
    recommended_business_id UUID NOT NULL REFERENCES businesses(id),
    justification TEXT,
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_requests_user ON service_requests(user_id);
CREATE INDEX idx_businesses_request ON businesses(request_id);
CREATE INDEX idx_calls_business ON calls(business_id);
CREATE INDEX idx_quotes_request ON quotes(request_id);
```

---

## 8. API Contract

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/auth/register` | No | Create user account |
| POST | `/api/auth/login` | No | Returns access + refresh JWT |
| POST | `/api/auth/refresh` | Refresh token | Issues new access token |
| POST | `/api/requests` | JWT | Submit a new service request, starts agent workflow |
| GET | `/api/requests/{id}` | JWT | Poll current status + partial results |
| GET | `/api/requests/{id}/quotes` | JWT | Get final comparison table once completed |
| GET | `/api/requests` | JWT | List user's past requests |
| POST | `/api/webhooks/vapi` | Webhook signature | Receives call transcript callbacks from Vapi |

### Example: `POST /api/requests`

**Request**
```json
{
  "raw_request": "find me a gym near Bandra under 2000 per month"
}
```

**Response — 202 Accepted**
```json
{
  "request_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "status": "running"
}
```

### Example: `GET /api/requests/{id}`

**Response — in progress**
```json
{
  "request_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "status": "running",
  "current_node": "call_businesses",
  "businesses_found": 6,
  "calls_completed": 3,
  "calls_total": 6
}
```

**Response — completed**
```json
{
  "request_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "status": "completed",
  "quotes": [
    {"business": "FitLife Gym", "price": 1500, "hours": "6am-10pm", "offer": "first month free", "rating": 4.2},
    {"business": "Gold's Gym Bandra", "price": 1800, "hours": "5am-11pm", "offer": null, "rating": 4.5}
  ],
  "recommendation": {
    "business": "FitLife Gym",
    "justification": "Lowest price within budget with a first-month-free offer, and a strong 4.2 rating."
  }
}
```

---

## 9. Webhook Handling — Vapi Callbacks

```python
# backend/api/routes/webhooks.py

@router.post("/api/webhooks/vapi")
async def vapi_webhook(payload: VapiWebhookPayload, request: Request):
    verify_vapi_signature(request)  # reject if signature invalid

    call_id = payload.call_id
    request_id = payload.metadata["request_id"]   # set during initiate_call
    transcript = payload.transcript
    call_status = map_vapi_status(payload.status)   # completed/no_answer/voicemail/failed

    await update_call_record(call_id, status=call_status, transcript=transcript)

    # check if all calls for this request_id are resolved
    if await all_calls_resolved(request_id):
        await resume_agent_workflow(request_id)   # triggers extract_information onward

    return {"received": True}
```

**Why this design:** Vapi calls run for minutes, far longer than an HTTP request should block. The agent workflow pauses after dispatching calls; the webhook is what resumes it. This keeps FastAPI workers free and avoids long-held connections.

---

## 10. Error Handling Strategy

| Failure Point | Behavior |
|---|---|
| Google Places returns 0 results | Node returns empty `businesses` list; workflow short-circuits to `status: failed` with a clear `error` message, no calls attempted |
| Business has no phone number | Excluded from `call_businesses`; logged, does not block other calls |
| Vapi call times out / no answer | `CallResult.status = "no_answer"`; retried up to `MAX_RETRIES` (see Section 11), then marked `failed` |
| Vapi webhook never arrives | Background job times out the request after `WEBHOOK_TIMEOUT_SECONDS` (default 600s) and proceeds with whatever calls did complete |
| OpenAI extraction returns malformed JSON | Caught via Pydantic validation; `confidence_score = 0.0`, quote excluded from ranking, logged for review |
| All quotes excluded (no valid data) | `recommend` node sets `status: failed`, `error: "No valid quotes collected"`; user sees a clear message, not a silent empty result |
| Database write failure mid-workflow | Each node persists its own output immediately (not batched at the end) so partial progress is recoverable on retry |

---

## 11. Retry & Idempotency Logic

```python
MAX_CALL_RETRIES = 2
RETRY_DELAY_SECONDS = 30

async def call_with_retry(business: BusinessRecord, questions: list[str], request_id: str) -> CallResult:
    attempt = 0
    while attempt < MAX_CALL_RETRIES:
        call_id = await vapi_service.initiate_call(
            business["phone"], business["name"], questions, request_id
        )
        result = await wait_for_call_resolution(call_id, timeout=180)

        if result["status"] == "completed":
            return result
        if result["status"] == "voicemail":
            return result  # don't retry — message was left
        attempt += 1
        await asyncio.sleep(RETRY_DELAY_SECONDS)

    return {"status": "failed", "attempt_count": attempt, "transcript": None}
```

**Idempotency:** every webhook handler upserts by `vapi_call_id` rather than inserting blindly, so a duplicate webhook delivery (which Vapi may send) does not create duplicate call records.

---

## 12. Configuration & Environment Variables

```bash
# .env.example

# Database
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/local_services_db

# Auth
JWT_SECRET_KEY=
JWT_ACCESS_EXPIRE_MINUTES=30
JWT_REFRESH_EXPIRE_DAYS=7

# OpenAI
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4.1

# Google Maps
GOOGLE_MAPS_API_KEY=

# Vapi
VAPI_API_KEY=
VAPI_WEBHOOK_SECRET=
VAPI_WEBHOOK_URL=https://your-domain.com/api/webhooks/vapi

# Workflow tuning
MAX_CALL_RETRIES=2
RETRY_DELAY_SECONDS=30
WEBHOOK_TIMEOUT_SECONDS=600
MAX_CONCURRENT_CALLS=3
```

---

## 13. Class Diagrams

```mermaid
classDiagram
    class GoogleMapsService {
        -api_key: str
        +search_businesses(service_type, location, max_results) list~BusinessRecord~
        +get_place_details(place_id) dict
    }

    class VapiService {
        -api_key: str
        -webhook_url: str
        +initiate_call(phone, name, questions, request_id) str
        +get_call_status(call_id) CallResult
    }

    class OpenAIService {
        -api_key: str
        -model: str
        +parse_intent(raw_request) Intent
        +extract_quote(transcript, business_name) ExtractedQuote
        +generate_recommendation(intent, quotes) Recommendation
    }

    class AgentState {
        +request_id: str
        +intent: Intent
        +businesses: list~BusinessRecord~
        +call_results: list~CallResult~
        +quotes: list~ExtractedQuote~
        +ranked_quotes: list~ExtractedQuote~
        +recommendation: Recommendation
        +status: str
    }

    class LangGraphRunner {
        +build_graph() CompiledGraph
        +run(initial_state) AgentState
        +resume(request_id) AgentState
    }

    LangGraphRunner --> AgentState : operates on
    LangGraphRunner --> GoogleMapsService : uses
    LangGraphRunner --> VapiService : uses
    LangGraphRunner --> OpenAIService : uses
```

---

## 14. Testing Strategy

| Level | Scope | Approach |
|---|---|---|
| Unit | Each node function (`parse_request`, `extract_information`, etc.) | Mock service calls, assert returned dict shape against `AgentState` keys |
| Unit | `services/*.py` wrappers | Mock HTTP responses, test error handling for malformed/empty API responses |
| Integration | Full graph execution | Run `build_graph()` with stubbed services end-to-end, assert final `status: completed` and correct `ranked_quotes` ordering |
| Integration | Webhook flow | Simulate Vapi webhook payload, assert `resume_agent_workflow` triggers correctly and is idempotent on duplicate delivery |
| Contract | API endpoints | Use FastAPI `TestClient` against the schemas in Section 8, validate response shape matches contract exactly |
| Manual / Sandbox | Real Vapi + Google Places call | One real end-to-end test per environment before deployment, using sandboxed/test API keys where available |

---

*See `docs/HLD.md` for system-level architecture and `docs/API_CONTRACT.md` (OpenAPI spec, auto-generated by FastAPI at `/docs`) for the live, authoritative endpoint reference.*

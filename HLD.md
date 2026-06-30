# High-Level Design (HLD)
## AI-Powered Agentic Platform for Automated Local Service Discovery & Quotation

| | |
|---|---|
| **Author** | Vishal Parandwal |
| **Version** | 1.0 |
| **Status** | Draft |
| **Architecture Style** | Agentic Workflow (LangGraph) |
| **Last Updated** | 2026-06-30 |

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Solution Overview](#2-solution-overview)
3. [High-Level Architecture](#3-high-level-architecture)
4. [Agent Workflow](#4-agent-workflow)
5. [Component Diagram](#5-component-diagram)
6. [External Integrations](#6-external-integrations)
7. [Sequence Diagram](#7-sequence-diagram)
8. [Entity Relationship Diagram](#8-entity-relationship-diagram)
9. [Technology Stack](#9-technology-stack)
10. [LangGraph Node Responsibilities](#10-langgraph-node-responsibilities)
11. [Non-Functional Requirements](#11-non-functional-requirements)
12. [Deployment Architecture](#12-deployment-architecture)
13. [Security Architecture](#13-security-architecture)
14. [Design Decisions](#14-design-decisions)
15. [Future Roadmap](#15-future-roadmap)

---

## 1. Problem Statement

Businesses providing local services (gyms, furniture makers, pest control, car detailing, etc.) generally do not expose standardized pricing APIs. Customers must manually search, call each business, repeat the same questions, negotiate prices, and compare quotations.

The objective of this platform is to automate the entire procurement workflow using AI agents — from intent understanding through discovery, outreach, negotiation, and final recommendation.

---

## 2. Solution Overview

The platform accepts a natural language request from the user and autonomously performs the following tasks:

- Understands the user's requirements (service type, location, budget, preferences)
- Searches nearby businesses using Google Maps Places API
- Calls businesses through an AI Voice Agent (Vapi)
- Collects pricing and service details from call transcripts
- Negotiates when applicable, based on user-defined rules
- Compares quotations across all responding vendors
- Recommends the best vendor with justification

---

## 3. High-Level Architecture

```mermaid
graph TB
    USER([User])

    subgraph Frontend["Angular Frontend"]
        F1[Login]
        F2[Dashboard]
        F3[Service Request Form]
        F4[Quotation Comparison View]
    end

    subgraph Backend["FastAPI Backend"]
        B1[Authentication Layer]
        B2[Request Management]
        B3[LangGraph Runner]
        B4[Webhook Receiver]
    end

    subgraph Agent["LangGraph Coordinator Agent"]
        N1[Parse Request Node]
        N2[Search Businesses Node]
        N3[Voice Calling Node]
        N4[Extract Info Node]
        N5[Negotiation Node]
        N6[Compare Quotations Node]
        N7[Recommendation Node]
    end

    subgraph External["External Services"]
        E1[OpenAI Responses API]
        E2[Google Maps Places API]
        E3[Vapi Voice Platform]
    end

    DB[(PostgreSQL)]

    USER -->|Natural Language Request| Frontend
    Frontend -->|REST API / JWT| Backend
    Backend --> Agent
    Agent --> N1 --> N2 --> N3 --> N4 --> N5 --> N6 --> N7

    N1 -.-> E1
    N2 -.-> E2
    N3 -.-> E3
    N4 -.-> E1
    N5 -.-> E1
    N7 -.-> E1

    E3 -.->|Calls| BIZ([Local Businesses])
    Backend <--> DB

    style USER fill:#E6F1FB,stroke:#378ADD,color:#0C447C
    style Frontend fill:#EEEDFE,stroke:#7F77DD,color:#3C3489
    style Backend fill:#E1F5EE,stroke:#1D9E75,color:#085041
    style Agent fill:#FAECE7,stroke:#D85A30,color:#712B13
    style External fill:#FFF8E1,stroke:#C9A227,color:#6B5614
    style DB fill:#EAF3DE,stroke:#639922,color:#27500A
    style BIZ fill:#F5F5F5,stroke:#999,color:#333
```

---

## 4. Agent Workflow

```mermaid
flowchart TD
    START([START]) --> A[Parse User Requirement]
    A --> B[Search Nearby Businesses]
    B --> C[Store Business Information]
    C --> D[Initiate AI Voice Calls]
    D --> E[Collect Conversation Data]
    E --> F[Extract Structured Details]
    F --> G{Negotiation Required?}
    G -->|Yes| H[Negotiate Pricing]
    G -->|No| I[Compare Quotations]
    H --> I
    I --> J[Generate Recommendation]
    J --> K[Save to Database]
    K --> END([END])

    style START fill:#E6F1FB,stroke:#378ADD,color:#0C447C
    style END fill:#E6F1FB,stroke:#378ADD,color:#0C447C
    style G fill:#FFF8E1,stroke:#C9A227,color:#6B5614
    style H fill:#FAECE7,stroke:#D85A30,color:#712B13
    style J fill:#EAF3DE,stroke:#639922,color:#27500A
```

---

## 5. Component Diagram

```mermaid
graph TD
    FE[Angular Frontend] --> API[FastAPI Backend]
    API --> LG[LangGraph Runner]
    API --> DB[(PostgreSQL)]
    API --> AUTH[Authentication / JWT]

    subgraph LangGraph["LangGraph Nodes"]
        direction TB
        N1["1. Parse Request"]
        N2["2. Search Businesses"]
        N3["3. Call Businesses"]
        N4["4. Extract Information"]
        N5["5. Negotiate"]
        N6["6. Compare Quotations"]
        N7["7. Recommendation"]
        N1 --> N2 --> N3 --> N4 --> N5 --> N6 --> N7
    end

    LG --> LangGraph

    style FE fill:#EEEDFE,stroke:#7F77DD,color:#3C3489
    style API fill:#E1F5EE,stroke:#1D9E75,color:#085041
    style LangGraph fill:#FAECE7,stroke:#D85A30,color:#712B13
    style DB fill:#EAF3DE,stroke:#639922,color:#27500A
    style AUTH fill:#FFF8E1,stroke:#C9A227,color:#6B5614
```

---

## 6. External Integrations

```mermaid
graph LR
    GMP[Google Maps Places API]
    OAI[OpenAI Responses API]
    FAPI[FastAPI Layer]
    PG[(PostgreSQL)]
    VAPI[Vapi Voice Platform]
    BIZ([Local Business Phone])

    GMP <-->|business search| FAPI
    OAI <-->|parse / extract / recommend| FAPI
    FAPI <-->|persist state| PG
    FAPI <-->|trigger calls| VAPI
    VAPI -->|places call| BIZ
    BIZ -.->|transcript via webhook| VAPI
    VAPI -.->|webhook callback| FAPI

    style GMP fill:#E6F1FB,stroke:#378ADD,color:#0C447C
    style OAI fill:#EEEDFE,stroke:#7F77DD,color:#3C3489
    style FAPI fill:#E1F5EE,stroke:#1D9E75,color:#085041
    style PG fill:#EAF3DE,stroke:#639922,color:#27500A
    style VAPI fill:#FAECE7,stroke:#D85A30,color:#712B13
    style BIZ fill:#F5F5F5,stroke:#999,color:#333
```

---

## 7. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Angular as Angular Frontend
    participant FastAPI as FastAPI Backend
    participant LangGraph as LangGraph Agent
    participant Maps as Google Maps API
    participant Vapi as Vapi Voice Platform
    participant OpenAI as OpenAI API
    participant DB as PostgreSQL

    User->>Angular: Submit service request
    Angular->>FastAPI: POST /api/requests
    FastAPI->>LangGraph: Trigger agent workflow

    LangGraph->>OpenAI: Parse intent (service, location, budget)
    OpenAI-->>LangGraph: Structured intent JSON

    LangGraph->>Maps: Search businesses
    Maps-->>LangGraph: Business list (name, phone, rating)
    LangGraph->>DB: Persist business list

    loop For each business
        LangGraph->>Vapi: Initiate AI voice call
        Vapi->>Vapi: Call business, hold conversation
        Vapi-->>FastAPI: Webhook — call transcript
        FastAPI->>LangGraph: Forward transcript
        LangGraph->>OpenAI: Extract structured pricing data
        OpenAI-->>LangGraph: {price, hours, offer, notes}
    end

    LangGraph->>LangGraph: Negotiation check + compare quotations
    LangGraph->>OpenAI: Generate recommendation
    OpenAI-->>LangGraph: Best vendor + justification

    LangGraph->>DB: Save final result
    LangGraph-->>FastAPI: Workflow complete
    FastAPI-->>Angular: Return comparison + recommendation
    Angular-->>User: Display quotation comparison dashboard
```

---

## 8. Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ SERVICE_REQUESTS : creates
    SERVICE_REQUESTS ||--o{ BUSINESSES : discovers
    BUSINESSES ||--o{ CALLS : "receives"
    CALLS ||--|| QUOTES : produces
    SERVICE_REQUESTS ||--o{ QUOTES : aggregates
    SERVICE_REQUESTS ||--o| RECOMMENDATIONS : generates

    USERS {
        uuid id PK
        string email
        string hashed_password
        timestamp created_at
    }

    SERVICE_REQUESTS {
        uuid id PK
        uuid user_id FK
        string service_type
        string location
        numeric budget
        string status
        timestamp created_at
    }

    BUSINESSES {
        uuid id PK
        uuid request_id FK
        string name
        string phone
        string address
        float rating
        string google_place_id
    }

    CALLS {
        uuid id PK
        uuid business_id FK
        string vapi_call_id
        string status
        text transcript
        timestamp called_at
    }

    QUOTES {
        uuid id PK
        uuid call_id FK
        uuid request_id FK
        numeric price
        string hours
        string offer
        text notes
        float confidence_score
    }

    RECOMMENDATIONS {
        uuid id PK
        uuid request_id FK
        uuid recommended_business_id FK
        text justification
        timestamp created_at
    }
```

---

## 9. Technology Stack

| Layer | Technology | Rationale |
|---|---|---|
| Frontend | Angular | Existing team expertise; structured component model fits dashboard-heavy UI |
| Backend | FastAPI | Async-native, auto-generated OpenAPI docs, ideal for webhook-driven workflows |
| AI Model | OpenAI Responses API | Function calling for structured extraction and reasoning |
| Workflow Engine | LangGraph | Stateful, graph-based orchestration with built-in retry/branching support |
| Voice Platform | Vapi | Programmable AI voice agent with webhook-based transcript delivery |
| Business Discovery | Google Maps Places API | Authoritative source for business listings, phone numbers, ratings |
| Database | PostgreSQL | Relational integrity for users, requests, businesses, calls, quotes |
| Authentication | JWT | Stateless, scalable session handling |
| Containerization | Docker | Environment parity across dev/staging/prod |
| Cloud | AWS (future) | Target production environment; Railway for early-stage deployment |

---

## 10. LangGraph Node Responsibilities

| Node | Responsibility |
|---|---|
| Parse Request | Extract service type, location, budget, preferences from natural language |
| Search Businesses | Discover candidate businesses using Google Maps Places API |
| Store Results | Persist discovered businesses to PostgreSQL |
| Voice Calling | Contact each business using Vapi with a dynamic call script |
| Extract Information | Convert raw call transcripts into structured pricing JSON |
| Negotiation | Apply user-defined negotiation rules where applicable |
| Comparison | Rank quotations by price, rating, and fit to user constraints |
| Recommendation | Select and justify the best vendor |
| Save Result | Persist final recommendation and full audit trail |

---

## 11. Non-Functional Requirements

| Category | Requirement |
|---|---|
| Scalability | Modular node-based workflow; horizontal scaling of FastAPI workers |
| Availability | 99.9% target for core API; degraded mode if voice platform is down |
| Reliability | Automatic retry for failed nodes (e.g., no-answer calls, API timeouts) |
| Security | JWT-based auth, encrypted secrets at rest, TLS in transit |
| Performance | Async API processing; parallel business calls where rate limits allow |
| Logging | Structured workflow execution logs per request ID for traceability |
| Extensibility | New service categories addable without core architecture changes |

---

## 12. Deployment Architecture

```mermaid
graph TB
    subgraph Client
        BROWSER[User Browser]
    end

    subgraph CDN["CDN / Static Hosting"]
        ANG[Angular Build]
    end

    subgraph Cloud["AWS / Railway"]
        subgraph Compute
            API1[FastAPI Container 1]
            API2[FastAPI Container 2]
            LB[Load Balancer]
        end
        PGDB[(PostgreSQL - Managed)]
        SECRETS[Secrets Manager]
    end

    subgraph ThirdParty["Third-Party Services"]
        OAI2[OpenAI]
        GMAPS2[Google Maps]
        VAPI2[Vapi]
    end

    BROWSER --> ANG
    ANG --> LB
    LB --> API1
    LB --> API2
    API1 --> PGDB
    API2 --> PGDB
    API1 -.-> SECRETS
    API2 -.-> SECRETS
    API1 --> OAI2
    API1 --> GMAPS2
    API1 --> VAPI2

    style Client fill:#E6F1FB,stroke:#378ADD,color:#0C447C
    style CDN fill:#EEEDFE,stroke:#7F77DD,color:#3C3489
    style Cloud fill:#E1F5EE,stroke:#1D9E75,color:#085041
    style ThirdParty fill:#FAECE7,stroke:#D85A30,color:#712B13
```

---

## 13. Security Architecture

```mermaid
graph LR
    U[User] -->|HTTPS + credentials| LOGIN[Login Endpoint]
    LOGIN -->|validate| AUTHDB[(Users Table - hashed pwd)]
    LOGIN -->|issue| JWT[JWT Access Token]
    JWT -->|Authorization header| PROTECTED[Protected API Routes]
    PROTECTED -->|verify signature + expiry| MIDDLEWARE[Auth Middleware]
    MIDDLEWARE -->|authorized| HANDLER[Request Handler]

    SECRETS[(Secrets Manager)] -.->|inject at runtime| HANDLER
    HANDLER -->|encrypted at rest| DB[(PostgreSQL)]

    style U fill:#E6F1FB,stroke:#378ADD,color:#0C447C
    style JWT fill:#FFF8E1,stroke:#C9A227,color:#6B5614
    style SECRETS fill:#FAECE7,stroke:#D85A30,color:#712B13
    style DB fill:#EAF3DE,stroke:#639922,color:#27500A
```

Key controls:
- Passwords hashed with bcrypt/argon2, never stored in plaintext
- JWT short-lived access tokens + refresh token rotation
- All third-party API keys stored in a secrets manager, never in source control
- TLS enforced on all external traffic
- Webhook endpoints (Vapi callbacks) validated via signature verification

---

## 14. Design Decisions

| Decision | Alternative Considered | Reason for Choice |
|---|---|---|
| LangGraph for orchestration | Hand-rolled agent loop | Built-in state persistence, retries, and branching for production scale; hand-rolled loop recommended only for early prototyping |
| FastAPI over Django | Django REST Framework | Native async support critical for webhook-driven, I/O-heavy workflows |
| PostgreSQL over MongoDB | MongoDB | Strong relational integrity needed across users, requests, businesses, and quotes |
| Vapi for voice | Bland AI, Retell AI | Evaluate based on Indian number support and latency before final commitment |
| JWT over session cookies | Server-side sessions | Stateless auth scales better across multiple FastAPI containers |

---

## 15. Future Roadmap

```mermaid
flowchart LR
    MVP[MVP] --> V2[Version 2] --> V3[Version 3]

    MVP -.- M1[Single Service Category]
    MVP -.- M2[Google Maps Search]
    MVP -.- M3[AI Calling]
    MVP -.- M4[Quotation Comparison]

    V2 -.- V2a[Multiple Categories]
    V2 -.- V2b[Parallel Calling]
    V2 -.- V2c[Smart Negotiation]
    V2 -.- V2d[Human Approval Step]

    V3 -.- V3a[WhatsApp Integration]
    V3 -.- V3b[Email Automation]
    V3 -.- V3c[Calendar Booking]
    V3 -.- V3d[Analytics Dashboard]
    V3 -.- V3e[Vendor Portal]

    style MVP fill:#E6F1FB,stroke:#378ADD,color:#0C447C
    style V2 fill:#FFF8E1,stroke:#C9A227,color:#6B5614
    style V3 fill:#EAF3DE,stroke:#639922,color:#27500A
```

---

*This document is a living artifact and will be revised as the architecture evolves. See `docs/LLD.md` for low-level implementation details and `docs/API_CONTRACT.md` for endpoint specifications.*

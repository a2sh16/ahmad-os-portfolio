# Ahmad OS — System Architecture

> **Showcase Only.** This document describes the high-level architecture of Ahmad OS for portfolio purposes. Implementation details, database schemas, API routes, and business logic are not included.

*Last updated: May 12, 2025 — Ahmad AlBaba*

---

## System Overview

Ahmad OS is a **single-tenant, LLM-native personal operating system** built around a network of specialized AI agents (ALs). The architecture prioritizes data sovereignty, persistent intelligence, and cross-domain synthesis.

---

## High-Level System Diagram

```mermaid
graph TB
    subgraph CLIENT["Client Layer"]
        UI["React 19 SPA\n(Tailwind + shadcn/ui)"]
        TG["Telegram Bot\n(Voice + Text)"]
    end

    subgraph GATEWAY["API Gateway"]
        TRPC["tRPC Server\n(typed procedures)"]
        AUTH["OAuth 2.0\n(JWT sessions)"]
    end

    subgraph INTELLIGENCE["Intelligence Layer"]
        ROUTER["LLM Router\n(model selection)"]
        LRS["Living Reference Sheet\nEngine (LRS)"]
        MEM["Memory Pipeline\n(working → long-term)"]
        INTENT["Intent Detector\n(reminders, todos)"]
    end

    subgraph AL_NETWORK["AL Network (Agent Layer)"]
        ALFRED["Alfred\nFinancial Butler"]
        BUSINESS["Business AL\nEntity Manager"]
        DEEN["Deen AL\nFaith & Practice"]
        HEALTH["Health AL\nMedical & Wellness"]
        HOME["Home AL\nReal Estate"]
        TRAVEL["Travel AL\nTrips & Wires"]
        BRAIN["Brain AL\nCross-AL Oracle"]
    end

    subgraph DATA["Data Layer"]
        DB[("MySQL Database\n(Drizzle ORM)")]
        S3["S3 Object Storage\n(files + artifacts)"]
        VAULT["Encrypted Vault\n(credentials + IDs)"]
    end

    subgraph AUTOMATION["Automation Layer"]
        HEARTBEAT["Heartbeat Scheduler\n(periodic jobs)"]
        DIGEST["Morning Digest\nAgent"]
        MONITOR["Smart Monitor\n(alerts + triggers)"]
        PUSH["Push Notifications\n(VAPID + Telegram)"]
    end

    UI --> TRPC
    TG --> TRPC
    TRPC --> AUTH
    TRPC --> AL_NETWORK
    TRPC --> INTELLIGENCE

    AL_NETWORK --> ROUTER
    AL_NETWORK --> LRS
    AL_NETWORK --> MEM
    AL_NETWORK --> INTENT

    ROUTER --> INTELLIGENCE
    LRS --> S3
    LRS --> DB
    MEM --> DB

    AL_NETWORK --> DATA
    INTELLIGENCE --> DATA

    HEARTBEAT --> LRS
    HEARTBEAT --> DIGEST
    HEARTBEAT --> MONITOR
    MONITOR --> PUSH
    DIGEST --> PUSH
    INTENT --> DB
```

---

## Component Breakdown

### Client Layer

The frontend is a single-page React application with no server-side rendering. All AI interactions happen through typed tRPC mutations — there are no direct LLM calls from the browser. Authentication state is managed via a session cookie set by the OAuth callback.

### API Gateway

All traffic flows through a tRPC server running on Express. Procedures are typed end-to-end — the frontend and backend share the same TypeScript contract with no manual API client generation. Public procedures handle auth; protected procedures inject the authenticated user context.

### Intelligence Layer

The intelligence layer is the core innovation of Ahmad OS. It consists of four subsystems:

| Subsystem | Role |
|---|---|
| **LLM Router** | Selects the optimal model for each query based on complexity, domain, and cost. Supports primary model with GPT-4o, Claude, and Gemini as fallbacks. |
| **Living Reference Sheet (LRS) Engine** | Generates and caches a continuously-updated markdown knowledge document for each AL. Aggregates file vault catalog, working memory, long-term memory, and live data summaries. Regenerated event-driven (on upload, memory write, session end) and on a 30-minute heartbeat. |
| **Memory Pipeline** | Extracts structured facts from every conversation — identity facts, preferences, decisions, instructions. Merges into working memory, periodically consolidates into long-term memory. Survives across all sessions. |
| **Intent Detector** | Parses natural language for reminder and to-do creation intent. Fires asynchronously after every AL response, appending confirmation to the reply when triggered. |

### AL Network

Each AL is a specialized agent with its own:
- System prompt defining its domain expertise and personality
- Living Reference Sheet providing always-current context
- File vault with AI-powered document cataloging
- Session-based conversation history
- Persistent working and long-term memory

The **Brain AL** is a meta-agent that synthesizes context from all other ALs via a master reference sheet — enabling cross-domain queries like *"Given my current financial position, upcoming travel, and business obligations, what should I prioritize this month?"*

### Data Layer

All structured data lives in a MySQL-compatible database accessed exclusively through Drizzle ORM typed queries. Binary files (documents, images, audio) are stored in S3-compatible object storage. The vault is a separate encrypted store for credentials and sensitive identity data — it is never included in LLM context.

### Automation Layer

A heartbeat scheduler drives all background intelligence:

| Job | Frequency | Purpose |
|---|---|---|
| LRS Refresh | 30 minutes | Keeps all AL reference sheets current |
| Morning Digest | Daily 6 AM | Financial summary, prayer times, agenda, alerts |
| Smart Monitor | 15 minutes | Checks alert conditions, triggers notifications |
| Memory Consolidation | Session end | Promotes working memory to long-term |

---

## Data Flow: AL Chat Request

```mermaid
sequenceDiagram
    participant User
    participant UI as React UI
    participant tRPC as tRPC Server
    participant LRS as LRS Engine
    participant LLM as LLM Router
    participant DB as Database

    User->>UI: Send message to AL
    UI->>tRPC: al.chat mutation
    tRPC->>DB: Load conversation history
    tRPC->>LRS: getCachedLRS(alId)
    LRS-->>tRPC: Cached reference sheet
    tRPC->>DB: Load live data (accounts, properties, etc.)
    tRPC->>LLM: Invoke with system prompt + LRS + live data + history
    LLM-->>tRPC: AL response
    tRPC->>DB: Save message + update session
    tRPC-->>UI: Response + sessionId
    UI-->>User: Rendered response

    Note over tRPC,DB: Async: memory extraction + intent detection
```

---

## Data Flow: File Upload & Cataloging

```mermaid
sequenceDiagram
    participant User
    participant UI as React UI
    participant tRPC as tRPC Server
    participant S3 as S3 Storage
    participant LLM as LLM Router
    participant DB as Database
    participant LRS as LRS Engine

    User->>UI: Upload file to AL vault
    UI->>S3: Direct upload (presigned URL)
    UI->>tRPC: alFiles.registerFile
    tRPC->>DB: Insert file record
    tRPC-->>UI: File registered (immediate)

    Note over tRPC,LLM: Background analysis (async)
    tRPC->>S3: Fetch file bytes
    tRPC->>LLM: Analyze file (extract title, summary, key fields, tags)
    LLM-->>tRPC: Catalog JSON
    tRPC->>DB: Update file with catalogJson + analyzedAt
    tRPC->>LRS: generateLRS (event-driven refresh)
```

---

## Security Model

- **No client-side LLM calls** — all AI interactions are server-side; no API keys in the browser
- **Vault isolation** — encrypted credential store is never included in any LLM context window
- **Single-tenant** — no multi-user abstractions; the system is designed for one owner
- **Session-scoped auth** — JWT cookies with short expiry; OAuth 2.0 for identity
- **S3 presigned URLs** — files are never directly exposed; all access is time-limited and authenticated

---

*© 2025 Ahmad AlBaba. All rights reserved. This document is provided for portfolio and concept showcase purposes only.*

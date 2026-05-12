# Ahmad OS — Tech Stack & Rationale

*Why each technology was chosen, not how it was implemented.*

*Ahmad AlBaba — May 2025*

---

## Stack Summary

| Layer | Technology | Rationale |
|---|---|---|
| Frontend framework | React 19 | Concurrent rendering, stable ecosystem, component reuse across modules |
| Styling | Tailwind CSS 4 + shadcn/ui | Utility-first with a consistent design system; no CSS-in-JS overhead |
| Animation | Framer Motion | Declarative, production-quality micro-interactions without custom CSS |
| API layer | tRPC 11 | End-to-end type safety with zero code generation; procedures replace REST endpoints |
| Serialization | SuperJSON | Native Date, Map, Set, and BigInt support across the wire — no manual parsing |
| Backend runtime | Node.js + Express | Familiar, stable, and compatible with the full npm ecosystem |
| ORM | Drizzle | TypeScript-native, lightweight, and schema-first — migrations are SQL files you control |
| Database | MySQL (TiDB-compatible) | Relational integrity for financial data; TiDB compatibility for horizontal scale if needed |
| AI routing | Custom multi-model router | Intelligent model selection based on query type, cost, and capability — not locked to one provider |
| File storage | S3-compatible object storage | Decoupled from the database; presigned URLs for secure, time-limited access |
| Auth | OAuth 2.0 + JWT | Standard, auditable, and session-cookie-based — no localStorage token exposure |
| Realtime | Telegram Bot API | Always-on, cross-device, no app install required — the most reliable personal notification channel |
| Push notifications | Web Push (VAPID) | Browser-native push without a third-party service |
| Scheduling | Custom heartbeat system | Deterministic, auditable job scheduling without a separate queue infrastructure |
| Language | TypeScript (strict) | End-to-end type safety; catches entire classes of bugs at compile time |

---

## Key Design Decisions

### Why tRPC Instead of REST or GraphQL

REST requires manual API client maintenance and type duplication. GraphQL adds schema definition overhead and a resolver layer. tRPC eliminates both — procedures are defined once in TypeScript and consumed directly by the frontend with full type inference. For a single-developer, single-tenant system, this is the highest-leverage choice: zero boilerplate, zero drift between client and server types.

### Why a Custom LLM Router Instead of a Single Provider

Locking to one LLM provider creates fragility. Model capabilities change rapidly — what GPT-4o does best today may be surpassed by Claude or Gemini tomorrow. The custom router allows intelligent model selection per query type (vision tasks, document analysis, financial reasoning, general chat) and provides automatic fallback when a provider is unavailable. It also enables cost optimization by routing simpler queries to smaller, cheaper models.

### Why Drizzle Instead of Prisma

Prisma abstracts too much — its query engine is a separate binary, migrations are opaque, and the generated SQL is not always optimal for financial queries. Drizzle is a thin TypeScript layer over SQL. Migrations are plain `.sql` files you can read, audit, and apply manually. For a system managing financial data, auditability and control over the database layer are non-negotiable.

### Why Telegram for Realtime Instead of a Custom Mobile App

Building and maintaining a mobile app for a single-user system is disproportionate effort. Telegram provides a production-grade, cross-platform, always-on notification and interaction channel with a well-documented Bot API. The bot handles voice messages (transcribed via Whisper), text commands, and rich message formatting. It is the most reliable personal communication channel available without building custom infrastructure.

### Why a Heartbeat Scheduler Instead of a Job Queue

A job queue (Bull, BullMQ, Temporal) adds infrastructure complexity — a Redis instance, worker processes, dead-letter queues. For a single-tenant system with predictable job patterns (LRS refresh every 30 minutes, morning digest at 6 AM, monitor every 15 minutes), a deterministic heartbeat scheduler is simpler, more auditable, and requires no additional infrastructure. Jobs are TypeScript functions called on a schedule — nothing more.

### Why Single-Tenant Architecture

Multi-tenancy introduces complexity at every layer: row-level security, tenant isolation, data segregation, and permission systems. For a personal operating system, these abstractions add cost without benefit. Single-tenant design means every query, every memory extraction, and every LLM call is implicitly scoped to one owner. The system is simpler, faster, and easier to reason about.

---

## What Was Deliberately Excluded

| Technology | Why Excluded |
|---|---|
| Next.js / SSR | No SEO requirement; SSR adds deployment complexity for a private tool |
| GraphQL | Overhead without benefit for a typed tRPC system |
| Redis | Not needed for single-tenant job scheduling or session management |
| Docker / Kubernetes | Managed hosting handles infrastructure; container orchestration is disproportionate |
| Prisma | Too opaque for financial data; Drizzle gives more control |
| Supabase / Firebase | Third-party data hosting conflicts with the sovereignty principle |
| React Native | Telegram bot provides mobile access without a native app build |

---

*© 2025 Ahmad AlBaba. All rights reserved.*

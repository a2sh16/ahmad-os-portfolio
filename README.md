# Ahmad OS

> **A private, self-owned AI operating system for life management.**

[![Status](https://img.shields.io/badge/status-live-brightgreen)](https://albaba.manus.space)
[![Stack](https://img.shields.io/badge/stack-React%20%7C%20Node%20%7C%20tRPC%20%7C%20MySQL-blue)](#tech-stack)
[![AI](https://img.shields.io/badge/AI-multi--agent%20%7C%20LLM--native-purple)](#architecture)
[![License](https://img.shields.io/badge/license-Proprietary-red)](./LICENSE)
[![Built by](https://img.shields.io/badge/built%20by-Ahmad%20AlBaba-orange)](https://github.com/ahmadalbaba)

---

## What Is This?

Ahmad OS is a **personal AI operating system** — a fully private, self-hosted platform that replaces the fragmented stack of finance apps, note tools, document managers, and AI chat interfaces with a single unified system owned entirely by one person.

It is not a SaaS product. It is not a template. It is a bespoke operating system for a human life, built from scratch and designed to run indefinitely as a private, sovereign intelligence layer.

> *"Most people rent their AI. I built mine."*

---

## The Problem It Solves

Modern life generates an enormous amount of structured data — bank accounts, investments, properties, vehicles, contracts, insurance policies, business entities, health records, travel plans, and more. The tools available to manage this data are:

- **Fragmented** — a different app for every domain
- **Extractive** — your data trains their models
- **Shallow** — no cross-domain intelligence
- **Ephemeral** — no persistent memory or context

Ahmad OS solves all four by building a single, integrated, LLM-native system where every module shares context, every AI agent has persistent memory, and no data ever leaves the owner's control.

---

## Core Concept: The AL Network

The system is organized around **ALs** (AI Agents) — specialized intelligence units, each owning a domain of life:

| AL | Domain | Capability |
|---|---|---|
| **Alfred** | Personal financial butler | Net worth, investments, Zakat, tax, estate |
| **Business AL** | Business entities | Contracts, deals, invoices, entity management |
| **Deen AL** | Islamic faith & practice | Prayer times, Quran, Zakat calculations, halal guidance |
| **Health AL** | Medical & wellness | Expenses, records, insurance, HSA tracking |
| **Home AL** | Real estate & property | Maintenance, events, mortgage tracking |
| **Travel AL** | Trips & international | Wire transfers, visa, itinerary, currency |
| **Brain AL** | Cross-AL oracle | Synthesizes all ALs into unified life intelligence |

Each AL has:
- A **Living Reference Sheet (LRS)** — a continuously updated knowledge document aggregating its file vault, memory, and live data
- A **file vault** — structured document storage with AI-powered cataloging
- **Persistent memory** — working memory + long-term memory extracted from every conversation
- **Multi-model routing** — intelligently routes queries to the right LLM

---

## Key Features

**Financial Intelligence**
- Real-time net worth tracking across all accounts, properties, investments, and debts
- Sharia compliance monitoring (riba detection, Zakat calculation)
- Investment portfolio analysis with halal screening
- Estate planning and trust tracking

**Document Intelligence**
- AI-powered document cataloging — upload any file, the AL reads and summarizes it
- Natural language file organization — describe how you want files reorganized, the system executes it
- Cross-document query — ask questions that span multiple documents simultaneously

**Agent Memory**
- Every conversation extracts structured facts into persistent memory
- Identity facts, preferences, decisions, and instructions survive across sessions
- Memory is tiered: working memory → long-term memory → Living Reference Sheet

**Life Automation**
- Voice-activated via Telegram bot (two-way, always-on)
- Reminder and to-do creation from natural language
- Morning digest delivered daily with financial summary, prayer times, and agenda
- Smart monitoring with configurable alerts

**Vault**
- Encrypted storage for passwords, IDs, legal documents, and sensitive credentials
- Never exposed to any external AI model

---

## Architecture Overview

See [ARCHITECTURE.md](./ARCHITECTURE.md) for the full system diagram.

The system is built on a **tRPC-native, LLM-first architecture** where:
- All data contracts flow through typed procedures (no REST, no Axios)
- LLM calls are server-side only — no API keys in the browser
- The Living Reference Sheet (LRS) engine provides always-current context to every AL
- A heartbeat system keeps data fresh without user intervention

---

## Tech Stack

See [TECH_STACK.md](./TECH_STACK.md) for full stack details and rationale.

**Frontend:** React 19 · Tailwind CSS 4 · shadcn/ui · Framer Motion  
**Backend:** Node.js · Express · tRPC 11 · Drizzle ORM  
**Database:** MySQL (TiDB-compatible)  
**AI:** Multi-model routing (primary + GPT-4o + Claude + Gemini fallbacks)  
**Storage:** S3-compatible object storage  
**Realtime:** Telegram Bot API · Web Push (VAPID)  
**Auth:** OAuth 2.0 with JWT session cookies  

---

## Screenshots

> *Screenshots available in the [`/screenshots`](./screenshots/) directory. All personal data has been redacted.*

| Module | Preview |
|---|---|
| Dashboard | `screenshots/dashboard.png` |
| AL Workspace | `screenshots/al-workspace.png` |
| Financial Overview | `screenshots/financials.png` |
| Document Vault | `screenshots/vault.png` |
| Brain AL | `screenshots/brain-al.png` |

---

## Concept Brief

See [CONCEPT_BRIEF.md](./CONCEPT_BRIEF.md) for the full philosophy and design rationale.

---

## Status

Ahmad OS is **live and in daily use** as of May 2025. It is a private system — not available as a product, not open source, and not accepting external users.

---

## Prior Art Notice

This repository was created on **May 12, 2025** by Ahmad AlBaba. The architecture, AL framework, Living Reference Sheet engine, and memory pipeline described herein are original works. All rights reserved.

---

## License

**Proprietary — All Rights Reserved.**  
See [LICENSE](./LICENSE) for full terms.

---

## Contact

**Ahmad AlBaba** — Solutionist & Advisor  
Building AI systems at the intersection of personal sovereignty and intelligent automation.

> *This repository is a concept showcase. Source code is not available publicly.*

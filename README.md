# Syntrly

**AI-native email & calendar workspace** — connect Gmail and Outlook, talk to your data with **SuperAgent**, and let the assistant **act on your behalf** only when **you** confirm. Built for clarity, speed, and **security-first** engineering (CASA-minded design).

---

## Screenshots

| | |
|:--|:--|
| **Home** — entry to the product, value prop, and navigation. | <img width="2816" height="1344" alt="image" src="https://github.com/user-attachments/assets/fc5ae392-487b-4279-b3ff-a0bcff0dfeee" />|
| **Providers** — connect Gmail / Outlook (and more), manage linked accounts. | <img width="2822" height="1336" alt="image2" src="https://github.com/user-attachments/assets/0e9053b6-57bc-46e3-a16d-e89de3404e67" />|
| **Inbox + SuperAgent** — read mail alongside the assistant bubble. | <img width="2814" height="1346" alt="image3" src="https://github.com/user-attachments/assets/c6ceee8f-7c71-4ea6-8370-6c65d0abd81d" />|
| **SuperAgent — calendar Q&A** — query events and schedule context. | <img width="2824" height="1322" alt="image4" src="https://github.com/user-attachments/assets/69c72795-815f-47ef-b768-510cd40631f5" />|
| **SuperAgent — create calendar events** — natural language → proposed event. | <img width="2818" height="1344" alt="image6" src="https://github.com/user-attachments/assets/2e9f3fe1-7231-4a51-8228-1aec0f051a2f" />|
| **Human in the loop** — SuperAgent proposes an action; you **edit, confirm, or discard**. | <img width="2798" height="1336" alt="image5" src="https://github.com/user-attachments/assets/ee305884-dce1-4cef-ad94-3a522954499e" />|
| **Dashboard** — stats, next event, shortcut to **Today’s Overview**. | <img width="2812" height="1320" alt="image7" src="https://github.com/user-attachments/assets/f0dff309-f64e-49bd-8fa6-9b2bc4aaa6ef" />|

---

## What Syntrly Does

### SuperAgent — conversational AI that *knows* your workspace

- **RAG-powered answers** over your mail and calendar metadata (semantic search + LLM), scoped **per user** so data never crosses accounts.
- **Tool use (function calling)** — the model can call backend tools to fetch live email bodies, list events, summarize threads, and more—only through **authenticated, server-enforced** APIs.
- **Agentic workflows** — go beyond chat: draft emails, schedule meetings, and similar flows where the agent **plans**, **calls tools**, and surfaces a **confirmable** action.

### Productivity surface

- **Today’s Overview** — digest of what matters today across mail and calendar, with AI-assisted structure.
- **Dashboard** — at-a-glance stats, next event, and launch points (e.g. Today’s Overview).
- **AI rules** — user-defined signals (e.g. “important”) so insights and summaries match *your* priorities.
- **Stripe** — **Free** vs **Premium** tiers (higher limits, more connected accounts, deeper AI usage).

### Integrations

- **Gmail** & **Microsoft Outlook** (email + calendar flows, where implemented).
- **OAuth 2.0** sign-in and provider linking; tokens stored and refreshed **server-side** with encryption.

---

## Architecture (high level)

```mermaid
flowchart LR
  subgraph client [React SPA]
    UI[UI + Redux]
    SA[SuperAgent UI]
  end
  subgraph api [Django API]
    DRF[REST + JWT]
    WS[Channels WebSocket]
    SVC[Email / Calendar services]
  end
  subgraph ai [AI layer]
    GEM[Gemini LLM]
    EMB[Embeddings]
    RAG[RAG / vector search]
  end
  subgraph data [Data plane]
    PG[(PostgreSQL + pgvector)]
    RD[(Redis)]
  end
  UI --> DRF
  SA --> DRF
  DRF --> SVC
  DRF --> GEM
  SVC --> PG
  EMB --> RAG
  RAG --> PG
  WS --> RD
```

- **Frontend:** React + TypeScript, Redux Toolkit, Redux Persist (sensitive slices excluded where needed), Axios with interceptors (refresh queue, `withCredentials` for cookies).
- **Backend:** Django 4.x, **Django REST Framework**, **Simple JWT** (access + rotating refresh, blacklist), **Django Channels** + **Redis** for real-time notifications.
- **Database:** **PostgreSQL** with **pgvector** for embedding-backed semantic search.
- **Cache:** **Redis** (django-redis) for hot paths (e.g. connected accounts, embeddings, single-message fetch).
- **AI:** **Google Gemini** for chat, summarization, and batch embeddings; **RAG** ties retrieval to **per-user** rows—no cross-tenant leakage in prompts.
- **Deploy:** Docker / Docker Compose (dev & prod variants), optional **Google Secret Manager** for secrets, static frontend via Nginx in production.

---

## Security & CASA-Aligned Practices

Syntrly is engineered so a **Cloud Application Security Assessment (CASA)**-style review has clear answers—not security theater.

| Area | Approach |
|------|----------|
| **Authentication** | JWT access tokens; **HttpOnly / Secure / SameSite** refresh cookies; rotation + blacklist after rotation; logout clears cookies. |
| **Authorization** | APIs default to **authenticated** users; SuperAgent and mail/calendar tools validate **ownership** of accounts and resources server-side. |
| **Data isolation** | Prompts and tools are scoped to the **current user**; anti–prompt-injection rules in agent instructions. |
| **Data handling** | No long-term storage of **raw full email bodies** for embeddings; snippets/previews + on-demand API fetch for full content when needed. |
| **Transport** | HTTPS in production; HSTS and related hardening when `DEBUG=False`. |
| **Browser** | **Content Security Policy**, `X-Frame-Options: DENY`, XSS-oriented headers; sensitive HTML from mail sanitized (e.g. **DOMPurify**) before render. |
| **CSRF** | `CsrfViewMiddleware`; tight **CORS** + **CSRF_TRUSTED_ORIGINS**; Bearer-first API reduces classic CSRF surface. |
| **WebSockets** | Auth via **first message** with access token (not query strings); refresh + reconnect path on the client. |
| **Secrets** | Production-oriented flow: **Google Secret Manager** (and Docker secrets for DB bootstrap where used)—not shipping DB passwords in compose files for real deploys. |
| **Logging** | Structured logs with **user id / operation metadata**—not email bodies or secrets. |

*CASA compliance is an organizational certification; this README describes **technical controls** that align with typical Tier 2 expectations.*

---

## Agentic AI: tools, skills, RAG

- **Tools** — Backend functions the model can invoke (fetch inbox context, single email, calendar operations, confirmed sends/drafts, etc.). Each tool runs under **the same user session** as the HTTP/WebSocket request.
- **Skills / behaviors** — System instructions and guardrails define *how* the agent uses tools (e.g. confirm before send, never fabricate account ownership).
- **RAG** — Embeddings over **user-scoped** mail/calendar metadata support “Ask anything about my last week” without dumping whole mailstores into the model context.

Together, this is **agentic AI**: the LLM **plans**, **retrieves**, and **acts** through your APIs—not a single static prompt.

---

## Repository layout

```
frontend/        # React (TypeScript) SPA
backend/         # Django project (API, Channels, services)
docker-compose.yml
docker-compose.prod.yml
scripts/         # e.g. fetch DB password for Docker secrets from GCP
```

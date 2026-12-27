# Yafiz Ham

**AI Agent Orchestration, Automation & Growth Engineering Lead | Ex-Senior Full-Stack Engineer**

Jakarta, Indonesia · Only accepting remote positions

Hands-on technical lead and Ex-Senior Full-Stack Engineer who owns architecture, AI agent orchestration, growth and paid acquisition (Meta Ads and GTM outbound), and enterprise production operations end to end. Built and maintains **15+ production applications** and manages **14 dedicated production servers** across enterprise operations (**15,000+ monthly transactions, 2,500+ bookings, 800+ approval workflows**), working directly with management to turn business requirements into delivered systems. Built production systems before the AI hype; live-coding ready. Not a ticket-taker waiting on task lists or micromanaged KPIs—best utilized as an autonomous Technical Lead, Head of AI & Automation, or End-to-End Systems Owner given a business outcome to architect, build, and run. Now leads multi-agent orchestration, workflow automation, custom tool-calling agents, RAG, legacy ERP integrations, and automated growth pipelines that hold up in production.

**[LinkedIn](https://www.linkedin.com/in/yafizham-bb-b589051a9) · [Repositories](https://github.com/Ham144?tab=repositories) · [yafizham@pethalvoid.com](mailto:yafizham@pethalvoid.com)**

## Core skills

- **Leadership & Operations Ownership:** End-to-end system architecture, stakeholder & executive alignment, requirements translation with management, multi-app delivery across 15+ production applications, operations of 14 dedicated production servers, vendor & ERP integration governance, deployment & production support
- **AI Coding Agents:** Cursor (Grok Build), Claude Code, OpenAI Codex, Windsurf, Replit Agent
- **Multi-Agent Orchestration:** Grok Bot, Muse, Claude, ChatGPT, OpenClaw, Hermes, Dots, MCP (Model Context Protocol), custom tool-calling agents, guardrails & evaluation sets, structured outputs
- **Automation, Model APIs & Media AI:** n8n, OpenRouter, Alibaba Cloud Model Studio, OpenAI / Anthropic / Gemini APIs, RAG (Qdrant, pgvector), Langfuse, Deepgram, Runware, ElevenLabs
- **Growth, Paid Ads & GTM Engineering:** Meta Ads (campaign management, creative testing, B2C/B2B acquisition funnels), Meta Graph & Marketing API, Saleshandy, Zapmail (multi-domain rotation), Redis reply routing, automated content/video pipelines, WhatsApp & CRM lead capture
- **Backend & APIs:** TypeScript, Node.js, NestJS, Express.js, MERN (MongoDB, Express.js, React, Node.js), Python, FastAPI, Java, Spring Boot, REST APIs, WebSockets
- **Enterprise Integrations:** Microsoft Dynamics NAV (SOAP/NTLM), LDAP/Active Directory, Midtrans / payment gateways, WhatsApp, Telegram
- **Data & Infrastructure:** PostgreSQL, MongoDB, Redis, Prisma, Docker, Linux VPS (14 production servers), Nginx, GitHub Actions, Cloudflare
- **Frontend & Mobile:** React, Next.js, React Native (Expo), React Flow
- **Languages:** Indonesian (Native), English (Fluent)

## Experience

**PT Catur Sukses Internasional — Full-stack Developer** · Jakarta, Indonesia · 2024 – Present

- Built and maintained **15+ production applications** across logistics, sales, finance, and internal operations as the company's primary software engineer, owning each system end to end.
- Managed **14 dedicated production servers**, with separate server IPs/hosts for object storage, the reusable Microsoft Dynamics NAV SOAP/NTLM wrapper, the RAG chatbot, and the internal production applications.
- Worked directly with management and operational teams to identify business problems, translate operational requirements into software solutions, and continuously deliver new applications and features.
- Owned the engineering lifecycle, including requirements analysis, system architecture, database design, backend and frontend development, ERP integrations, deployment, and production support.
- Built and maintained a shared Microsoft Dynamics NAV integration platform reused across internal applications and external vendor integrations; designed multi-tenant systems and custom RBAC, and addressed warehouse scheduling and concurrency challenges using Redis and PostgreSQL.

**PT Horizon Pacific Group — Full-stack Developer** · Remote, Medan · 2022 – 2024

- Delivered production backend services in **Java and Spring Boot** alongside heavy **MERN-stack** web applications (**MongoDB, Express.js, React, Node.js, Next.js**) for private company systems (proprietary repositories, not publicly hosted on GitHub).

## AI engineering projects

### 1. [NexusCore — AI Agent & Copilot Platform](https://github.com/Ham144/NexusCore)
*Python, FastAPI, Pydantic, Qdrant, pgvector, PostgreSQL, MongoDB, SSE, OpenRouter, Alibaba Cloud Model Studio, Langfuse, LDAP*

- Exposed **15 internal applications** and **50+ APIs** through a framework-free tool-calling agent built from scratch, with separate public and internal-staff personas plus prompt-injection guardrails.
- Served **100 internal users** as an enterprise copilot using RAG over **250 documents** in Qdrant (with pgvector in the stack), prompt-to-SQL for PostgreSQL, and prompt-to-NoSQL for MongoDB; an e-commerce WordPress plugin is in development for end-user access.
- Kept Microsoft Dynamics NAV authoritative: LDAP/Active Directory login, live stock and pricing via HTTP tools rather than RAG, human confirmation required before writing sales-order drafts, usage tracking (model, tokens, tools, latency), OpenRouter + Alibaba Cloud Model Studio + OpenAI/Anthropic/Gemini model access, and Langfuse observability with evaluation sets.

### 2. Multi-Agent Operations, GTM Outbound & Paid Acquisition
*Grok Bot, Muse, Claude, ChatGPT, OpenClaw, Hermes, Dots, MCP, n8n, Saleshandy, Zapmail, Redis, Meta Ads, Meta Graph & Marketing API*

- Runs parallel multi-agent workflows across Grok Bot, Muse, Claude, ChatGPT, OpenClaw, Hermes, and Dots, connected via **MCP (Model Context Protocol)** and backed by a shared GitHub memory between Muse and ChatGPT to prevent duplicate outreach.
- Built GTM outbound infrastructure across **10 Zapmail inboxes** rotated in Saleshandy over separate domains, paired with n8n workflows and Redis reply routing for inbound responses.
- Runs Meta Ads campaign management and creative testing for B2C and B2B acquisition funnels, with Meta Graph & Marketing API automation and WhatsApp & CRM lead capture for incoming leads.
- Ships and maintains production systems using AI coding agents: **Cursor (Grok Build), Claude Code, OpenAI Codex, Windsurf, and Replit Agent**.

### 3. [Automated AI Content & Video Production Pipeline](https://rachel.pethalvoid.com/)
*n8n, OpenRouter, ElevenLabs, Deepgram, Runware, Remotion, AWS Lambda, Meta Graph API*

- Built an automated promo-video pipeline turning a website or Instagram URL into vertical video: structured, validated scene specs via OpenRouter LLMs, ElevenLabs voice-over (with Deepgram and Runware in the AI media toolchain), Remotion rendering on AWS Lambda with automatic VPS fallback, and an automated visual QC pass.
- Automated multi-channel distribution of approved videos through an n8n webhook to Instagram, Facebook (Meta Graph API), LinkedIn, and YouTube.

## Selected projects

### 1. [Enterprise ERP Integration Gateway & Central Auth Hub (Microsoft Dynamics NAV)](https://github.com/Ham144/ninth--sales-app-)
*Node.js, Express, MongoDB, Redis, SOAP/NTLM, node-cron, JWT, LDAP, TOTP, WhatsApp OTP, React 19 + Vite, Docker*

- Documented and shipped an API surface of **98 paths / 101 operations** (OpenAPI 3.0.3, Swagger UI + Postman), serving as the central hub for **16 company apps** with JWT, LDAP/Active Directory, TOTP, and WhatsApp OTP.
- Built a scoped X-API-key management portal with expiry and revocation for internal apps and external vendor integrations.
- Wrapped Microsoft Dynamics NAV SOAP/NTLM services with nightly SHA-256 hash batch sync of products, customers, and overdue receivables into MongoDB; Dockerized backend with live NAV sales-order status on demand.

### 2. [Distributed Warehouse Dock & Queue Management System](https://github.com/Ham144/warehouse-queue-management-system)
*NestJS, PostgreSQL, Redis, Next.js, WebSockets*

- Built multi-tenant booking and queue management across **12+ facilities**, handling approximately **2,500 bookings per month** with zero reported booking collisions.
- Implemented Redis distributed locks, Redis-backed WebSocket scaling, a live drag-and-drop dock board, LDAP authentication, and audit logging.

### 3. [Offline-First Multi-Tenant Mobile POS & ERP Invoicing](https://github.com/Ham144/super-pos-mobile)
*React Native (Expo), Express.js, MongoDB, Dynamics NAV, Midtrans*

- Built a multi-tenant mobile POS for **40+ outlets** and field representatives, handling approximately **15,000 transactions per month** with zero reported transaction loss.
- Implemented offline-first sync and reconciliation, Dynamics NAV SOAP/NTLM shipping and invoicing flows, thermal printing, Midtrans payment gateway, and custom RBAC.

### 4. [DAG-Based Multi-Tenant Approval Workflow Engine](https://approva-ai.hexadim.com/)
*Node.js, Express, MongoDB, Redis, LDAP, React Flow*

- Delivered a reusable multi-tenant approval layer handling **800+ workflows per month** across **5+ departments**.
- Implemented a DAG-based workflow resolver, React Flow visual graph editor, tenant isolation, Redis caching/rate limiting, and Telegram/email alerts.

### 5. [Geofenced Field Sales CRM & ERP Sync Platform](https://github.com/Ham144/field-sales-crm-sbit)
*React, Express.js, MongoDB, Leaflet, Dynamics NAV*

- Implemented geofenced visit and reporting workflows for **50+ sales representatives** and approximately **3,000 client visits per month**, with Dynamics NAV synchronization.

These figures describe systems in use at my current employer; linked repositories provide implementation details where public source is available.

### Product screenshots

| Distributed warehouse dock board | DAG approval workflow interface | Offline-first mobile POS checkout |
| :---: | :---: | :---: |
| <img src="assets/screenshots/wqms-realtime-drag-drop-area.webp" width="100%" alt="Distributed Warehouse Dock & Queue Management System real-time dock board" /> | <img src="assets/screenshots/approval-interactive-workflow.png" width="100%" alt="DAG-Based Multi-Tenant Approval Workflow Engine interface preview" /> | <img src="assets/screenshots/android-pos-small.png" width="100%" alt="Offline-First Multi-Tenant Mobile POS checkout screens" /> |

## System design

<details>
<summary><strong>DAG-Based Multi-Tenant Approval Workflow Engine</strong></summary>

```mermaid
graph TB
    subgraph Client_Studio["Frontend Studio (React 18 + Vite 5)"]
        Canvas["React Flow V11 Graph Canvas Editor"]
        SignatureCanvas["Digital Signature Capture Canvas"]
        ROIExporter["jsPDF ROI Statement Exporter"]
        Turnstile["Cloudflare Turnstile Captcha"]
    end

    subgraph Security_Gateway["Express API Gateway & Security"]
        ExpressRouter["Express.js API Router"]
        RedisMiddleware["Redis Caching & Rate Limit Middleware"]
        LDAP_Auth["Active Directory (LDAP SSO Adapter)"]
        SuperTenantGuard["Super-Tenant Domain Isolator"]
    end

    subgraph Workflow_Engine["DAG Workflow & Logic Resolver"]
        DAG_Resolver["DAG Graph State Resolver"]
        LogicMatcher["Logic & Threshold Evaluator"]
        DeptMatrix["Department Hierarchy Matrix"]
    end

    subgraph Integration_Storage["Storage & Notification Bus"]
        RedisStore[(Redis Cache & Rate Store)]
        MongoDB[(MongoDB Master Cluster)]
        TelegramBot["Telegram Bot Alert Dispatcher"]
        SMTPMail["SMTP Email Service"]
    end

    Canvas -->|Visual Graph Schema| ExpressRouter
    SignatureCanvas -->|Signed Canvas Bytes| ExpressRouter
    Turnstile -->|Validate Token| ExpressRouter
    ExpressRouter --> RedisMiddleware
    RedisMiddleware <-->|Check Cached Flows| RedisStore
    ExpressRouter -->|Authenticate Staff| LDAP_Auth
    LDAP_Auth --> SuperTenantGuard
    SuperTenantGuard --> DAG_Resolver
    DAG_Resolver --> LogicMatcher
    LogicMatcher --> DeptMatrix
    DeptMatrix <-->|Mongoose ODM| MongoDB
    DeptMatrix -->|Dispatch Approval Stage| TelegramBot
    DeptMatrix -->|Send Notification Email| SMTPMail
    ROIExporter -->|Export PDF Report| ClientUser[End User Download]
```

</details>

<details>
<summary><strong>Distributed Warehouse Dock & Queue Management System — real-time scheduling</strong></summary>

```mermaid
graph TB
    subgraph Client_App["Client Operations Layer"]
        DriverPortal["Driver Pre-Booking Portal (Next.js)"]
        GuardGantt["Live Drag-and-Drop Gantt Board"]
        GateMonitor["Real-Time Gate Display Screen"]
    end

    subgraph Gateway_Auth["NestJS Gateway & Security"]
        NestAPI["NestJS API Gateway"]
        WSGateway["WebSocket Gateway (RedisIoAdapter Cluster)"]
        LDAP["Active Directory LDAP Auth"]
    end

    subgraph Allocation_Engine["Queue & Scheduling Engine"]
        SlotPicker["Auto Efficient Slot Allocator"]
        LockManager["Redis Distributed Lock Manager"]
        BusyTime["Busy-Time Blackout Allocator"]
        ChatEngine["Real-Time Driver-Staff Messenger"]
    end

    subgraph Storage_Audit["Data & Audit Trail"]
        Redis[(Redis Queue & IoAdapter Store)]
        Postgres[(PostgreSQL Master DB)]
        AuditLog["MoveTrace Audit Logger"]
    end

    DriverPortal -->|Slot Booking Request| NestAPI
    GuardGantt -->|Drag & Drop Reposition| WSGateway
    NestAPI -->|Authenticate User| LDAP
    NestAPI --> SlotPicker
    SlotPicker --> BusyTime
    SlotPicker -->|Acquire Lock| LockManager
    LockManager -->|Atomic Lock| Redis
    SlotPicker -->|Persist Schedule| Postgres
    SlotPicker -->|Record Audit| AuditLog
    WSGateway <-->|Redis Pub/Sub Sync| Redis
    WSGateway <-->|Live Updates Broadcast| GuardGantt
    WSGateway <-->|Live Queue Status| GateMonitor
    ChatEngine <-->|Real-Time WebSockets| DriverPortal
```

</details>

<details>
<summary><strong>Offline-First Multi-Tenant Mobile POS & ERP Invoicing — ERP integration and offline/online flows</strong></summary>

```mermaid
graph TD
    Client[Expo 52 Mobile Client] <-->|REST / Sync APIs| Server[Express API Server]
    Client -->|TCP Socket| Printer[WiFi Thermal POS Printer]
    Server <-->|Mongoose| DB[(MongoDB Database)]
    Server -->|REST APIs| Midtrans[Midtrans Payment Gateway]
    Server <-->|SOAP / NTLM| NAV[(Microsoft Dynamics NAV ERP)]
    Web[Web Admin Dashboard] <-->|REST APIs| Server
    Server <-->|LDAP| AD[(Active Directory)]
    Server -->|Fonnte API| WA[WhatsApp Gateway]
```

```mermaid
sequenceDiagram
    participant K as Kasir (Mobile)
    participant AS as AsyncStorage
    participant API as Express API
    participant DB as MongoDB

    Note over K,AS: 1. Cold start / manual "Sync" tap
    K->>API: syncronizeOfflineMode()
    API->>DB: fetch inventories, diskon, promo, voucher, SPG
    API-->>K: paginated batches
    K->>AS: dump into local cache

    Note over K,AS: 2. Selling — fully offline capable
    K->>AS: create bill, apply promo/diskon locally
    K->>K: print thermal receipt (TCP)
    K->>AS: mark bill paid + decrement local qty

    Note over K,API: 3. Reconciliation (auto or manual)
    K->>API: POST /sinkronisasi/sync-offline-mode (queued bills)
    API->>DB: persist invoices, adjust inventory, stack-trace SKU
    API-->>K: confirm + refresh cache
```

```mermaid
sequenceDiagram
    participant K as Kasir (Mobile)
    participant API as Express API
    participant NAV as Dynamics NAV (SOAP)
    participant DB as MongoDB

    Note over K,API: Catalog & stock are live per screen
    K->>API: GET /inventories/getAllinventoriesMobile (partial)
    API->>NAV: GetInventoryByLocationMultiple
    NAV-->>API: qty per location
    API-->>K: enriched inventory page

    Note over K,NAV: Print bill = ship in NAV
    K->>API: POST /stateless/cetak-bill
    API->>NAV: SalesOrderAutoPostingShip
    NAV-->>API: shipment doc
    API->>DB: persist bill (shipped)
    API-->>K: OK → print customer receipt

    Note over K,NAV: Edit / remove line after bill
    K->>API: POST /stateless/edit-lines
    API->>NAV: GetSalesShipmentLines → WsUndoShipment
    API-->>K: re-print required

    Note over K,NAV: Pay
    K->>API: POST /stateless/bayar
    API->>NAV: WsPostInvoiceSO
    API->>DB: mark done, save nomorTransaksi
    K->>K: print kwitansi

    Note over K,NAV: Void (next day, etc.)
    K->>API: POST /stateless/void
    API->>NAV: GetSalesShipmentLines → WsUndoShipment (all)
```

```mermaid
flowchart LR
    subgraph Mobile["Mobile Client"]
        BH[BillHeader / Sync UI]
        LS[LibrariesScreen]
        BO[useBillOperations]
    end

    BH -- outlet.mode == offline --> SYNC[syncronizeOfflineMode]
    BH -- outlet.mode == stateless --> LIVE[Skip sync UI]

    LS -- offline --> DUMP[AsyncStorage inventories]
    LS -- stateless --> FETCH[GET /inventories/getAllinventoriesMobile]

    BO -- offline --> LOCAL[Local bill + queue]
    BO -- stateless --> ST[/api/v1/stateless/*/]

    SYNC --> API1[POST /sinkronisasi/sync-offline-mode]
    ST --> SOAP[SOAP → NAV ERP]
```

</details>

## How I work

I own architecture end to end and stay live-coding ready. I build production-grade multi-agent AI, automation, and growth systems without sacrificing reliability or system-of-record integrity—Dynamics NAV and other sources of truth stay authoritative while agents and workflows do the work around them. Best utilized as an autonomous Technical Lead, Head of AI & Automation, or End-to-End Systems Owner given a business outcome to architect, build, and run.

**Languages:** Indonesian (Native) · English (Fluent)

**Contact:** [yafizham@pethalvoid.com](mailto:yafizham@pethalvoid.com) · [LinkedIn](https://www.linkedin.com/in/yafizham-bb-b589051a9)

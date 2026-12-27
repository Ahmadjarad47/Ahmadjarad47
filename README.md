# Hi, I'm Ahmad Jarad 👋

**Freelance Full-Stack Developer** — .NET · Angular · Android (MAUI) · Real-time & Secure Systems
📍 Damascus, Syria · 🗣 Arabic · English · German

I build Arabic-first platforms end to end: the written spec, the architecture, the .NET API, the Angular client, real-time features, security, tests and the deployment. Today I'm building **Itqan** and **IPM** with **Raad**, two of the company's products that are also open source, and I deliver client systems for companies in Syria and the Gulf.

🌐 [**Interactive portfolio: walk through the real screens**](https://ahmadjarad47.github.io) · 📄 [**Download my CV**](docs/Ahmad_Jarad_CV.pdf) · 💼 [**Software Portfolio (PDF)**](docs/Ahmad_Jarad_Portfolio.pdf) · ▶️ [YouTube: Algorithm Bytes](https://youtube.com/@algorithmbytes) · ✉️ [ahmad222jarad@gmail.com](mailto:ahmad222jarad@gmail.com)

## 📊 In numbers (2026)

| | |
|---|---|
| **4,000+** automated tests | unit, integration on real PostgreSQL/Redis (Testcontainers), architecture rules, Playwright E2E |
| **1,500+** REST endpoints | across the platforms below, every one permission-keyed |
| **3** open-source platforms | Itqan, IPM (with Raad) and BydShare, plus RouterLens |
| **Live in production** | e-commerce in Kuwait, a medical lab CRM, telehealth, a network inventory system |

## 🛠 Tech Stack

![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET_10-512BD4?style=flat&logo=dotnet&logoColor=white)
![Angular](https://img.shields.io/badge/Angular_22-DD0031?style=flat&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Ubuntu-E95420?style=flat&logo=ubuntu&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-2088FF?style=flat&logo=githubactions&logoColor=white)
![.NET MAUI](https://img.shields.io/badge/.NET_MAUI-512BD4?style=flat&logo=dotnet&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat&logo=threedotjs&logoColor=white)

**Architecture:** Clean Architecture · DDD · CQRS (source-generated Mediator) · modular monolith · outbox · ETag/If-Match concurrency
**Real-time:** SignalR (Redis backplane) · Server-Sent Events · MQTT with mutual TLS · Telegram bots
**Security:** JWT + refresh-token rotation · default-deny RBAC + ABAC · TOTP 2FA · end-to-end payload encryption (RSA + AES-GCM) · hash-chained audit logs · HMAC webhooks · rate limiting · CSP/HSTS
**Testing:** xUnit · Testcontainers · NetArchTest · Vitest · Playwright · k6 load tests
**Desktop & devices:** .NET MAUI (MediaCodec, MediaProjection, AccessibilityService) · PySide6 / PyQt6 · OpenCV · Numba

## 🏗 With Raad: open-source products

Both platforms belong to **Raad** and are published under the MIT license. I build them full stack, module by module: spec → domain → storage → application → API, each module approved before code starts.

### ⭐ Itqan (إتقان): Manufacturing Planning Platform *(in active development)*
**Raad · open source** · [itqan-backend](https://github.com/Ahmadjarad47/itqan-backend) (.NET 10) · [itqan-web](https://github.com/Ahmadjarad47/itqan-web) (Angular 22) · MIT

**The idea.** A manufacturer building a complex product has to answer the same questions for thousands of parts: *what is it made of, what does it cost, do we make it or buy it, who supplies it, when is it produced, and is it in stock?* Usually those answers sit in separate spreadsheets that never agree. Itqan ("mastery and precision in craft") connects them all through one **product tree (BOM)**, **from product tree to finished product**.

| Stage | What I built |
|---|---|
| 🌳 **Engineer** | Unlimited-depth product tree per project with drill-down explorer and org-chart diagram; drawings, quality files and materials on every part; **in-browser 3D CAD viewer** (STEP, IGES, STL, 3MF) and DWG/DXF preview; tree cloning between projects. |
| 💰 **Cost** | Live bottom-up cost roll-up through the whole tree. |
| ⚖️ **Decide** | Mandatory **MAKE / BUY** decision per part, supported by multi-criteria scoring (MCDM). |
| 🛒 **Buy** | 10-stage purchasing workflow: requests, RFQs, quotes, supplier comparison, multi-supplier awards and receipt into the warehouse. |
| 🏭 **Make** | Production lines, stations and routing (setup and run times, consumables, quality and returns) with a filterable Gantt chart. |
| 📦 **Store** | Warehouses, requisitions, stock movements, FIFO costing and warehouse reports. |
| ✅ **Track** | Manager and employee task screens with chat, roles and permissions, and admin-defined custom fields on every entity. |

- **Backend:** .NET 10 minimal APIs · CQRS (source-generated Mediator) · EF Core + PostgreSQL 17 (schema per module) · Redis · SignalR · S3 (SeaweedFS) · OnlyOffice · ETag concurrency on `xmin` · jsonb audit log · Idempotency-Key · Arabic problem+json · Docker Compose + Caddy. **250+ endpoints**, **670+ tests** (410 integration tests on real PostgreSQL and Redis), k6 performance suite, 22 module specs.
- **Frontend:** Angular 22 (signals, zoneless) with Clean Architecture (domain / application / infrastructure ports), signal stores, light/dark design tokens, fully RTL. **300+ unit tests** and **77 Playwright E2E tests** against the real backend.

### ⭐ IPM: Internal Project Management Platform
**Raad · open source** · [ipm-backend](https://github.com/Ahmadjarad47/ipm-backend) (.NET 10) · [ipm-web](https://github.com/Ahmadjarad47/ipm-web) (Angular 22) · MIT

**The idea.** Organisations run projects across chat threads, spreadsheets and tools that each force a fixed process. IPM is one **single source of truth** for projects, tasks, owners and **approval decisions**. Every change records who made it, when, and who approved it, and the system never hard-codes a workflow or status name. It is an Arabic-first, self-hosted alternative in the spirit of OpenProject and Jira, built around governance and auditability.

| Area | What I built |
|---|---|
| 🧩 **Flexible work model** | Admin-defined work-item types with custom fields, parent/child hierarchy and cross-type dependencies; cycle detection; board, list and tree views; bulk edit; project templates. |
| 🔄 **Configurable workflows** | Statuses and transitions per type and per project, guarded by permissions, open dependencies and pending approvals. |
| ✅ **Hierarchical approvals engine** | Sequential multi-stage approvals chosen by rules; self-approval ban; delegation; admin override with a reason; sensitive edits go through approval and are applied atomically. |
| 🔐 **Dynamic permissions** | Around 45 permission keys at system and project scope, default-deny with explicit denies, privilege-escalation guards, JWT + refresh-token rotation, lockout and rate limiting. |
| 🔗 **Git integration** | GitHub, GitLab or Gitea; HMAC-signed webhooks with replay protection; commits and PRs mentioning `PROJ-123` link to the work item automatically. |
| 🧾 **Tamper-evident audit** | Hash-chained audit log that can be verified and exported, plus readable activity feeds on every entity. |
| 🔔 **Real-time notifications** | SignalR push in the browser, plus Telegram notifications through a transactional outbox worker with retries and rate limits. |
| 🗂 **Departments & files** | Department folder trees with S3 storage and short-lived signed download links. |

- **Backend:** .NET 10 · Clean Architecture · CQRS · EF Core + PostgreSQL 17 · Redis · SignalR · Serilog + Seq · Scalar/OpenAPI. **150+ endpoints**, **530+ tests**, 18 module specs traced back to a formal SRS (`IPM-SRS-001`).
- **Frontend:** Angular 22, standalone, signals, zoneless, `OnPush` everywhere; fully RTL, keyboard-accessible with contrast checks; **300+ tests**.

**Also at Raad:** top contributor to the company's modular **HR & ERP system** (ABP Framework, .NET 10, PostgreSQL, Angular 20 + Tailwind), where I built the hierarchical approval engine for hiring, transfers and contracts, the visual approval studio, the org chart, unified search and the real-time HR chat.

## 🏢 Client Projects

| Project | Role | Highlights |
|---|---|---|
| [Aljawhara Plus](https://aljawharaplus.com) · Kuwait | Full-Stack Developer (sole) | Live store: .NET 10 + PostgreSQL + Angular 20 SSR, ~200 endpoints; Sadad payment state machine with webhook verification and idempotent capture, stock and coupon reservations, outbox, invoice PDFs, monitoring dashboard; SQL Server → PostgreSQL migration; security assessment with every finding fixed; CI/CD to a VPS |
| [Syrian Medical CRM](https://syrian-medical.tech) · [code](https://github.com/Ahmadjarad47/CRM.Medical) | Backend Developer | Medical lab platform for doctors, patients, labs and insurers: 245 endpoints, typed SignalR hubs with an AsyncAPI contract, attribute-based access policies, FCM, OTP, CI/CD |
| [Psychofitry](https://psychofitry.com) | Full-Stack Developer | Telehealth for a psychology practice: booking, Agora/Zoom video sessions, PayPal, course library, support chat; 200+ endpoints |
| [Rawaq](https://riwaqku.com) · Kuwait | Full-Stack Developer (sole) | Platform for a door factory: three.js 3D door configurator on the public site and a full factory ERP behind it (quotes, BOM, inventory, production, quality, delivery, warranty QR); 260+ endpoints, 1,800+ tests |
| [Syria Open Store](https://syriaopenstore.com) · [code](https://github.com/Ahmadjarad47/Rezqa) | Full-Stack Developer | Classifieds marketplace with dynamic category fields, real-time messaging, Google sign-in, SEO-tuned Angular SSR |
| Network Inventory System | Full-Stack Developer | Live multi-branch network asset system: IP management, barcode stock-takes with separation of duties, append-only audit log, Playwright smoke tests against production |
| [Mazad Syria](https://syriamazad.com) | Full-Stack Developer | Marketplace built on the same platform, with paid VIP ads and a local payment gateway |
| [AOM Engineering](https://aom-engineering.de) | Contributor | DDD-based corporate platform with Redis performance work and hardened deployment |

## 📱 Open Source: Devices & Tools

### ⭐ BydShare: Phone-to-Car Screen Mirroring · Creator
[bydShare](https://github.com/Ahmadjarad47/bydShare) · [v0.1.0 release (APKs)](https://github.com/Ahmadjarad47/bydShare/releases/tag/v0.1.0) · MIT

Car head units such as BYD DiLink run Android, but their built-in browser is slow and mirroring apps lag. BydShare streams the phone's screen to the car screen over the phone's own hotspot, **with sound and touch control from the car screen**: hardware encoding on the phone, hardware decoding on the screen, one low-latency TCP link.

- .NET MAUI phone and screen apps (MediaProjection, MediaCodec H.264/HEVC, AccessibilityService input), an Angular 22 WebCodecs receiver and an ES5 fallback for old car browsers.
- Custom binary protocol shared by C# and TypeScript with byte-identical test vectors; adaptive bitrate; session takeover.
- **720 automated tests**; about 30 fps with ~50 ms of buffer on a real phone.

### RouterLens: MikroTik dashboard with safe controls
[routerlens](https://github.com/Ahmadjarad47/routerlens) · MIT

A local dashboard for MikroTik RouterOS v7: live topology, device presence history, traffic and alerts. Every change (block, speed limit, Wi-Fi, port forward, reboot) goes through preview → single-use plan → re-checked guards → confirmation → audit log. Node + SQLite + Angular 22, **~450 tests** against a simulated router.

## 🔐 Real-time & Secure Systems

Part of my work is for organisations that cannot be named, so these are described by their engineering only:

- **Real-time computer vision with hardware control:** a Python/C++ workstation processing 25 fps video, tracking targets and driving a pan/tilt unit over a microcontroller protocol. Ported the C++ detector line for line, cut a hot kernel from 60% to 23% of frame time with Numba, and benchmarked a bit-exact CUDA path before declining it on the numbers (whole pipeline 1.8 ms per frame). 2,000+ tests.
- **Multi-node information platform:** team backend for central, regional and branch offices; I wrote 77% of its 673 commits, including end-to-end payload encryption for REST and SignalR (RSA key exchange, AES-GCM envelopes, replay guard), TOTP 2FA and field-level database encryption.
- **Geospatial telemetry desktop app:** PySide6 client receiving live positions over MQTT with mutual TLS, computing pointing from terrain elevation data, and updating itself through signed, verified packages.
- **Graduation project (team of three):** a secure federated messaging system over a private VPN across two VPS servers: WireGuard tunnels, AES-256 / ChaCha20-Poly1305, digital signatures, replay protection and ClamAV-scanned file transfer.

## 🚀 Open-Source Repositories

| Repository | Description |
|---|---|
| ⭐ [itqan-backend](https://github.com/Ahmadjarad47/itqan-backend) | **Itqan API (Raad):** manufacturing planning: BOM tree, cost roll-up, make-or-buy (MCDM), 10-stage procurement, production routing, FIFO warehouses. .NET 10, CQRS, PostgreSQL, Redis, 670+ tests |
| ⭐ [itqan-web](https://github.com/Ahmadjarad47/itqan-web) | **Itqan web app (Raad):** Arabic-first RTL Angular 22 client with product-tree explorer, 3D CAD viewer, procurement tracker, Gantt production plan and warehouse screens |
| ⭐ [ipm-backend](https://github.com/Ahmadjarad47/ipm-backend) | **IPM API (Raad):** project management with configurable workflows, hierarchical approvals, dynamic permissions, Git integration and a tamper-evident audit log. .NET 10, 530+ tests |
| ⭐ [ipm-web](https://github.com/Ahmadjarad47/ipm-web) | **IPM web app (Raad):** Angular 22 RTL client: boards, work-item trees, approvals inbox, admin-configurable types, workflows and roles |
| ⭐ [bydShare](https://github.com/Ahmadjarad47/bydShare) | **BydShare:** mirror an Android phone to a car screen over the hotspot with low-latency hardware video, audio and touch. .NET MAUI, Angular 22, 720 tests |
| [routerlens](https://github.com/Ahmadjarad47/routerlens) | **RouterLens:** local MikroTik RouterOS v7 dashboard with audited, confirm-first controls. Node, SQLite, Angular 22 |
| [algobytes-architecture](https://github.com/Ahmadjarad47/algobytes-architecture) | .NET 10 + Angular platform core: OTP auth, RBAC + ABAC policies, JSONB custom fields, audit logs, health probes |
| [Aljawhara.NET](https://github.com/Ahmadjarad47/Aljawhara.NET) | E-commerce API on .NET 10 behind the live Aljawhara Plus store |

## 🎓 Education & Content

- Graduate of **Ittihad Private University**, Syria
- Courses at New Horizons: Advanced C++, JavaScript, ASP.NET Core (2022)
- Creator of **[Algorithm Bytes](https://youtube.com/@algorithmbytes)**: Arabic tutorials on .NET, Angular, algorithms, secure coding and cybersecurity fundamentals.

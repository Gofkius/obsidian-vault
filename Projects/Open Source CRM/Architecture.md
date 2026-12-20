# Architecture & Stack

> Locked-in Phase 1 technical architecture for the modular open-source ERP / CRM. Ties together [[Ideas]], [[Features]], [[Integrations & AI]], and [[Visual Design]].

**Repository Layout (Split Repos):**
- `erp-backend` — Java 21+ / Spring Boot modular monolith (own repo & Docker image).
- `erp-frontend` — Next.js / React / TypeScript web app (own repo & Docker image).
- **Shared Contract:** Spring Boot auto-generates an **OpenAPI 3** spec (`springdoc-openapi`); `erp-frontend` consumes it via generated TypeScript clients (`openapi-typescript` / Orval).

## Build Order Strategy

- **Phase A — Frontend Prototype First (`erp-frontend`):** Build and iterate on the real Next.js + React + TypeScript + Tailwind + shadcn/ui interface using local mock data behind clean typed service/repository interfaces until every module, view, role/department rule, and field satisfies all real needs.
- **Phase B — Data Model & Backend (`erp-backend`):** Once the frontend prototype stabilizes, derive the PostgreSQL **Flyway** schema, OpenAPI 3 contract, and Spring Boot + Spring Modulith backend directly from the finalized UI needs, then swap the frontend mock services for generated OpenAPI clients.

---

## 1. Backend (Locked In)

- **Language & Runtime:** **Java 21+** with **Virtual Threads** (`spring.threads.virtual.enabled=true`) for simple, high-concurrency I/O.
- **Framework:** **Spring Boot** + **Spring Modulith** (modular monolith — single deployable artifact with enforced module boundaries, per-workspace feature toggles, and a built-in **transactional event outbox** for reliable webhook/email delivery).
- **Security & Access Control:** **Spring Security** (`spring-boot-starter-oauth2-resource-server`) verifying asymmetric `RS256` JWTs from `AUTH_JWKS_URI` (`http://erp-frontend:3000/api/auth/jwks`). All ERP **RBAC, roles, `workspace_id`, and `department_id` scoping live in Spring Boot + PostgreSQL** — including active/disabled membership checks paired with short-lived JWTs so disabling an employee revokes access promptly. Because the backend depends only on standard JWKS, swapping identity providers later (custom Spring auth, Keycloak, Authentik, or Clerk) requires zero changes to ERP domain modules.
- **Migrations:** **Flyway** for versioned, repeatable PostgreSQL schema migrations.
- **API Contract:** `springdoc-openapi` auto-generates an OpenAPI spec to feed typed frontend clients (`openapi-typescript` / Orval).
- **AI & MCP:** **Spring AI** with provider adapters (OpenAI, Anthropic, Gemini, local Ollama/vLLM) and native MCP server/client support.
- **Money & Compliance:** Native `BigDecimal` across domain, persistence, and JSON serialization.
- **Data Access Layer *(to finalize during schema design)*:** Evaluate **Spring Data JDBC** or **jOOQ** (cleaner and more predictable for dynamic ERP filters/reports) vs. **JPA / Hibernate**.

---

## 2. Frontend (Locked In)

- **Framework:** **Next.js** (React + TypeScript), built with `output: "standalone"` for a lean Docker runtime image.
- **UI & Styling:** **Tailwind CSS** + **shadcn/ui** (aligned with our GitHub / Compass Minimal tokens in [[Visual Design]], Light & Dark mode from day one).
- **Data & Interaction Libraries:** **TanStack Query** (API caching & mutations), **TanStack Table** (dense ERP tables & inline filtering), **dnd-kit** (Kanban ticket & pipeline boards), and typed clients generated from Spring Boot's OpenAPI 3 spec.
- **Authentication (Locked In — 100% Self-Hosted):** **Better Auth (MIT)** running inside `erp-frontend`, backed by PostgreSQL (zero extra Docker containers, full LAN/Tailscale privacy). Provides audited email/password, 2FA/TOTP, Passkeys, rate limiting, and **Resend** verification/reset emails. Enable its built-in `jwt()` plugin (`RS256` + automatic key rotation) to expose `/api/auth/jwks` for Spring Boot. *Swappable later:* can migrate to custom Spring Security auth or enterprise OIDC/Clerk behind the same JWKS boundary.
- **Self-Hosted Docker `.env` Pattern:** Avoid baking customer URLs into build-time `NEXT_PUBLIC_*` environment variables. Proxy browser `/api/*` requests through Next.js rewrites/route handlers (or a reverse proxy such as Caddy/Nginx) to the internal `BACKEND_INTERNAL_URL` (`http://erp-backend:8080`) so self-hosters configure everything purely via `.env` **without rebuilding the frontend Docker image**.

---

## 3. Database

- **Engine:** Single **PostgreSQL 16** instance.
- **Schema Separation:** Keep **Better Auth** identity tables isolated in an `auth` schema (or cleanly prefixed tables) separate from Spring Boot / **Flyway** domain tables so migrations never collide.
- **Isolation Strategy:** Shared schema with `workspace_id` and `department_id` scoping on business entities — works identically for single-org self-hosted `docker-compose` installs and future multi-tenant SaaS.

---

## 4. Module Map (`Spring Modulith` Packages)

Each module registers its routes, permissions, dashboard widgets, and domain events through `core`, enabling onboarding selection and safe toggle-off without data loss (see [[Features]]):

| Package | Responsibility |
| :--- | :--- |
| `core` | Auth, RBAC, workspaces, departments, onboarding & module registry, audit log, transactional outbox |
| `crm` | Companies, contacts, leads, visual deal pipelines, proposals/quotes, unified client timeline |
| `projects` | Client & internal projects, Jira-lite tickets, sprints/backlogs, time tracking |
| `invoicing` | Quotes, invoices, recurring retainers, expenses, PDF generation, `TaxComplianceProvider` → `VerifactiProvider` |
| `employees` | Team directory, departments, internal cost vs. billable rates, timesheets, PTO *(toggleable off for solo users)* |
| `booking` | Availability rules, Google/Microsoft/CalDAV sync, public `/book` pages, auto-lead creation |
| `marketing` | CRM-native audiences, segments, campaigns, sequences → `EmailTransport` → **Resend** (default) + SMTP/SES fallback |
| `social` | Content calendar & approval queue emitting `social.publish` webhooks to **n8n** |

---

## 5. Phase 1 `docker-compose.yml` Stack

Estimated idle footprint: **~900 MB – 1.3 GB RAM** (runs comfortably on a 2–4 GB VPS or office LAN / Tailscale mini-PC).

| Service | Role | Notes |
| :--- | :--- | :--- |
| `erp-frontend` | Next.js standalone container (~80–150 MB idle) | React + TS UI, **Better Auth** (`/api/auth/jwks`), proxies `/api/*` to `BACKEND_INTERNAL_URL` |
| `erp-backend` | Spring Boot modular monolith (~250–400 MB idle) | Java 21+ API, **Spring Security JWKS resource server**, RBAC, outbox, Verifacti, Resend, AI/MCP |
| `postgres` | PostgreSQL 16 (~150 MB idle) | Primary ERP datastore + Flyway migrations |
| `n8n` | Automation & social workflows (~350–400 MB idle) | Native LinkedIn/X/YouTube nodes + Instagram Graph API & Comment-to-DM sub-workflows; connected strictly via **REST API + signed webhooks** |

**External Services (env / Settings configured):**
- **Resend** — default email delivery (transactional & marketing subdomains separated; SMTP / Amazon SES fallback).
- **Verifacti** — Spanish tax compliance behind `TaxComplianceProvider` (`vf_test_` sandbox for dev).
- **LLM Provider** — OpenAI / Anthropic / Gemini API keys, or local **Ollama / vLLM**.
- **Public Media Storage *(optional, for Instagram publishing)*** — S3 or Cloudflare R2 bucket so Meta servers can fetch publishable media over public HTTPS.

**Deferred to Phase 2+:**
- Optional `--profile social` companion (e.g., **Postiz** or lighter alternative) only if Phase 1 n8n social workflows need expansion. Keep any future AGPL companion strictly API-separated.

---

## 6. Open Decisions

- [ ] **Data access layer:** `jOOQ` vs. `Spring Data JDBC` vs. `JPA / Hibernate` *(deferred until Phase B — after the frontend prototype stabilizes)*
- [ ] **Repository license:** MIT / Apache 2.0 vs. AGPL-3.0 vs. Open Core
- [x] **Visual design direction:** Direction A — GitHub Primer / Linear Precision (locked in [[Visual Design]])

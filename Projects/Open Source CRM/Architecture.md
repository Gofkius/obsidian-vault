# Architecture & Stack

> Locked-in Phase 1 technical architecture for the modular open-source ERP / CRM. Ties together [[Ideas]], [[Features]], [[Integrations & AI]], and [[Visual Design]].

---

## 1. Backend (Locked In)

- **Language & Runtime:** **Java 21+** with **Virtual Threads** (`spring.threads.virtual.enabled=true`) for simple, high-concurrency I/O.
- **Framework:** **Spring Boot** + **Spring Modulith** (modular monolith — single deployable artifact with enforced module boundaries, per-workspace feature toggles, and a built-in **transactional event outbox** for reliable webhook/email delivery).
- **Security & Access Control:** **Spring Security** with RBAC + `workspace_id` and `department_id` scoping so roles/departments strictly govern visibility across API endpoints, views, and AI tool calls.
- **Migrations:** **Flyway** for versioned, repeatable PostgreSQL schema migrations.
- **API Contract:** `springdoc-openapi` auto-generates an OpenAPI spec to feed typed frontend clients (`openapi-typescript` / Orval).
- **AI & MCP:** **Spring AI** with provider adapters (OpenAI, Anthropic, Gemini, local Ollama/vLLM) and native MCP server/client support.
- **Money & Compliance:** Native `BigDecimal` across domain, persistence, and JSON serialization.
- **Data Access Layer *(to finalize during schema design)*:** Evaluate **Spring Data JDBC** or **jOOQ** (cleaner and more predictable for dynamic ERP filters/reports) vs. **JPA / Hibernate**.

---

## 2. Database

- **Engine:** Single **PostgreSQL 16** instance.
- **Isolation Strategy:** Shared schema with `workspace_id` and `department_id` scoping on business entities — works identically for single-org self-hosted `docker-compose` installs and future multi-tenant SaaS.

---

## 3. Module Map (`Spring Modulith` Packages)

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

## 4. Phase 1 `docker-compose.yml` Stack

Estimated idle footprint: **~800 MB – 1.2 GB RAM** (runs comfortably on a 2–4 GB VPS or office LAN / Tailscale mini-PC).

| Service | Role | Notes |
| :--- | :--- | :--- |
| `erp-app` | Spring Boot modular monolith (~250–400 MB idle) | Can also serve built static frontend assets or sit behind Caddy/Nginx |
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

## 5. Open Decisions

- [ ] **Frontend framework:** React / Next.js · Vue / Nuxt · Angular · Server-rendered HTMX / Thymeleaf
- [ ] **Data access layer:** `jOOQ` vs. `Spring Data JDBC` vs. `JPA / Hibernate`
- [ ] **Repository license:** MIT / Apache 2.0 vs. AGPL-3.0 vs. Open Core
- [ ] **Visual design direction:** Finalize direction A / B / C in [[Visual Design]] (pending approval to inspect [[Case Studies]] screenshots)

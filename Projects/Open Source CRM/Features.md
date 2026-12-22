# Features & Roadmap

> Living product scope for the modular open-source ERP / CRM. Linked from [[Ideas]], visually anchored by [[Visual Design]], and architecturally backed by [[Integrations & AI]].

---

## 1. Modularity & Adaptive Onboarding Architecture

Instead of forcing every company into one bloated interface, the platform adapts its active modules to the company's size and business type from day one.

### Onboarding Wizard
1. **Company size:** Solo / Freelancer · Small Team (2–15) · Growing SMB (15–100+) · Custom
2. **Primary model:** Software & Web Agency · Consulting / Services · Product / E-commerce · Custom
3. **Recommended starting kit (pre-selected, editable):**
   - **Freelancer:** Clients & Leads, Projects/Tasks, Invoicing, Call Booking (Employees, Departments, and Inventory hidden).
   - **Software & Web Design Agency:** Clients & Leads, Projects & Internal Tickets, Invoicing & Retainers, Employees & Team, Call Booking, Email Marketing, AI Copilot (Inventory off by default).
   - **Product / Retail SMB:** Adds Inventory & Stock, Purchasing & Vendors.

### Toggle Without Data Loss
- Every optional module can be enabled or disabled anytime under **Settings → Modules**.
- Disabling a module hides its navigation tabs, widgets, and automated triggers while **preserving all historical database records** so companies can pause or re-enable features cleanly as they evolve.
- Modules register their own routes, permissions, dashboard cards, and webhook/automation events through a shared module registry.

---

## 2. Core Platform Foundation (Always On)

These primitives underpin every module so the product scales smoothly from solo operator to multi-department company:

- **Workspace & Deployment Model:**
  - *Self-hosted (Docker Compose):* Single-organization deployment with env-configured credentials, full local data ownership, ideal for office LAN or Tailscale.
  - *Managed SaaS:* Multi-tenant workspace isolation on hosted infrastructure with managed backups and zero-ops setup.
- **RBAC + Department-Scoped Visibility:**
  - **Built-in roles:** Owner · Admin · Manager · Member · Contractor · Viewer (plus custom roles).
  - **Granular module & field permissions:** Restrict sensitive data by role (e.g., developers work on tickets without seeing client billing totals, contact PII, or invoice history).
  - **Department / Team scoping:** Projects, internal tickets, and sales pipelines can be scoped to specific departments (Engineering, Design, Sales, Finance, Operations) so users only see what belongs to their team.
- **Shared UX Infrastructure:** Global command palette (`Cmd+K` / `Ctrl+K`), unified notification inbox, audit log (who changed what and when), saved filtered views, REST API, and outbound/inbound webhooks.

---

## 3. Phase 1 — MVP for a Software Development & Web Design Company

Starting by dogfooding the platform for your own software development and web design company creates a tighter feedback loop than building abstract enterprise modules first: every workflow gets battle-tested daily.

### Clients & Leads CRM
- **Companies & Contacts:** Account records, multiple contacts per client, tags, notes, and custom fields.
- **Unified Lead Capture:** Embeddable website forms, public booking link submissions, REST API/webhook ingestion, and fast manual entry.
- **Visual Deal Pipeline:** Kanban & table pipeline (`New Lead → Discovery Call → Proposal Sent → Negotiation → Won / Lost`) with deal values and expected close dates.
- **Proposals / Quotes → Execution:** One-click conversion from an approved quote into a **Project** + **Deposit/First Invoice**.
- **Unified Client Timeline:** Chronological feed of calls booked, emails sent/received, notes, proposals, tickets (when permitted), and invoices.

### Projects & Internal Tickets (Jira-lite)
- **Client & Internal Projects:** Link projects to a client account or keep them purely internal (e.g., product roadmap, ops), scoped to departments.
- **Multiple Views:** Kanban board, dense list/table view, and simple Backlog / Sprint planning.
- **Issue Primitives:** Types (`Bug`, `Feature`, `Task`, `Chore`), priority levels, labels, assignees, due dates, subtasks/checklists, attachments, and threaded comments.
- **Time Tracking per Ticket:** Built-in timer or manual log, tagged billable vs. non-billable, feeding directly into invoicing and project profitability.
- **Lightweight Dev Linking:** Reference GitHub/GitLab PRs or commits directly on tickets without turning the ERP into a full Git host.

### Invoicing, Retainers & Tax Compliance
- **Billing Lifecycle:** Draft Quote → Accepted Quote → Invoice → Sent → Partially Paid / Paid / Overdue.
- **Recurring & Retainer Invoices:** Automated monthly/quarterly billing for hosting, maintenance plans, and ongoing dev retainers.
- **Time-to-Invoice Billing:** Pull approved billable time logs into draft invoices in one click.
- **Expenses & Project Margin:** Log contractor/tool/hosting expenses per project to compare billed revenue vs. internal cost.
- **PDF & Delivery:** Branded PDF generation and email delivery with payment instructions and reminder scheduling.
- **Pluggable Tax Compliance:** Adapter-based architecture starting with **Verifacti** for Spain (Veri*factu, TicketBAI, SII) — see [[Integrations & AI#2. Invoicing & Tax Compliance: Verifacti Architecture]].

### Employees & Team Operations *(toggleable off for solo users)*
- **Directory & Departments:** Team roster, org/department assignment, role & permission presets.
- **Rates & Margin:** Internal hourly cost vs. client billable rate (visible only to Owner/Finance roles).
- **Timesheets & Capacity:** Weekly timesheet summary, workload view across active projects, and simple PTO / time-off tracking.
- **Internal Onboarding Checklists:** Repeatable task templates when adding a new employee or contractor.

### Native Call Booking & Scheduling
- **Availability Rules:** Working hours, buffer times, minimum notice, and meeting duration presets.
- **Two-Way Calendar Sync:** Google Calendar, Microsoft 365, and CalDAV to prevent double-booking.
- **Public Booking Pages:** Branded routes like `/book/discovery` with custom intake questions.
- **Zero-Friction Lead Creation:** Bookings automatically create or update the Lead/Contact in the CRM, attach intake answers, advance pipeline stage, and generate a meeting link (Google Meet / Zoom / Jitsi).
- **Automated Reminders:** Confirmation, reschedule/cancel links, and pre-call email reminders.

### Email Marketing & Transactional Email
- **CRM-Native Audiences:** Dynamic contact lists & segments built directly on CRM filters (tags, deal stage, client status, newsletter opt-in) — no CSV exports or external CRM sync.
- **Campaign Composer:** Clean HTML template builder plus personal plain-text style (ideal for agency outreach and newsletters).
- **Broadcasts & Simple Sequences:** One-off newsletters plus lightweight automated drip flows (new lead welcome, post-discovery follow-up, invoice reminder).
- **Metrics & Compliance:** Open/click tracking, bounce handling, double opt-in support, and one-click unsubscribe headers.
- **BYO Transport:** Plug in Amazon SES, Resend, Postmark, or custom SMTP — see [[Integrations & AI#4. Email Marketing & Deliverability]].

### AI Copilot & Smart Automation
- **Permission-Aware Context:** The AI assistant *strictly inherits the logged-in user's RBAC and department scope* — it never leaks client billing or restricted project data.
- **High-Value Day-1 Use Cases:**
  - Summarize long client timelines and email threads.
  - Draft proposals, follow-up emails, and campaign copy from CRM context.
  - Convert discovery-call notes/transcripts into structured Jira-like tickets.
  - Natural-language workspace queries (e.g., overdue invoices, unbilled hours this month).
- **Model-Agnostic Backends:** Supports cloud APIs (OpenAI, Anthropic, Gemini) and local self-hosted inference (Ollama, vLLM) for strict privacy deployments.
- **Built-In Rule Engine:** Lightweight `trigger → condition → action` automations inside the ERP — see [[Integrations & AI#1. Composio vs. n8n & Automation Strategy]].

---

## 4. Phase 2 — Growth & Friction Reduction

- **Social Media Management:** Shared content calendar, AI-assisted post drafting and repurposing, scheduled publishing via official APIs (LinkedIn, Meta/Instagram, Bluesky, optional X), and social lead capture (saving DMs/comments into the CRM).
- **Client Portal *(optional module)*:** Branded external view where clients check milestone progress, submit approved requests, review deliverables, and pay/download invoices — completely isolated from internal tickets and team notes.
- **Contracts & E-Signatures:** Simple scope-of-work/contract approval tied directly to Deal Won and project kickoff triggers.

---

## 5. Phase 3 — Scaling to General SMB & Enterprise *(Optional Modules)*

Only activated when a company actually needs them:

- **Inventory & Stock Management:** SKUs, warehouses, stock adjustments, low-stock alerts.
- **Purchasing & Vendors:** Supplier records, purchase orders, bills, receiving.
- **Helpdesk / External Support Ticketing:** SLA timers, email-to-ticket routing, customer-facing knowledge base.
- **Asset Management:** Equipment/software license tracking assigned to employees.
- **Deeper HR & Recruiting:** Applicant pipeline, performance reviews, document vault.
- **Accounting Exports & Sync:** Structured exports for accountants and regional accounting integrations.
- **Enterprise Governance:** SSO/SAML, SCIM provisioning, advanced audit/retention policies, granular compliance controls.

---

## 6. Self-Hosted (Open Source) vs. Managed SaaS Split *(Draft)*

| Capability | Self-Hosted (Open Source) | Managed SaaS (Hosted by Us) |
| :--- | :--- | :--- |
| **Core ERP/CRM Modules** | Full modular core via single `docker-compose` | Full modular core, zero setup |
| **Data Ownership & Privacy** | 100% on user hardware / LAN / Tailscale | Hosted on our servers with automated backups |
| **AI / LLM Providers** | BYO API keys or local Ollama / vLLM | Managed optional AI credits or BYO keys |
| **Email Sending** | BYO SMTP / SES / Resend / Postmark | Managed sending domains, reputation, SPF/DKIM/DMARC |
| **OAuth Integrations** *(Google, Meta, LinkedIn)* | User configures own developer apps | Pre-verified OAuth apps — one-click connect |
| **Verifacti Compliance** | User plugs in own Verifacti API key | Managed multi-company onboarding & licensing |
| **Updates & Maintenance** | Manual `docker compose pull` | Automated updates, uptime monitoring, support |

> **Open Decision:** Select the licensing model for the core repo (permissive **MIT/Apache 2.0** vs. copyleft **AGPL-3.0** vs. **Open Core** with paid SaaS/enterprise modules). This decision should be locked in before publishing the repository.

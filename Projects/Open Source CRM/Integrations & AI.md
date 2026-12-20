# Integrations, Automation & AI Architecture

> Architectural and licensing analysis focused on **owning our product** with minimal external license dependencies, cleanly serving both single `docker-compose` self-hosters and Managed SaaS customers. Pairs with [[Features]] and [[Ideas]].

---

## 1. Composio vs. n8n & Automation Strategy

Because this ERP will be sold as both an open-source self-hosted product **and** a commercial Managed SaaS, third-party licensing matters just as much as developer experience.

### Side-by-Side Comparison

| Dimension | n8n | Composio |
| :--- | :--- | :--- |
| **License** | **Sustainable Use License (SUL)** — fair-code, source-available | Open SDKs, restrictive/source-available core engine |
| **OSI Open Source?** | No | No (core orchestration platform) |
| **Self-Host via Docker Compose?** | Yes (Community Edition) | SaaS-first; BYOC / private VPC / self-hosting gated behind Enterprise |
| **Legal to Embed in Commercial SaaS?** | **No** without a paid Embed / OEM license | **No** (not freely redistributable as your own backend) |
| **Multi-Tenant Customer Credentials?** | **Prohibited** under free SUL (requires Enterprise/Embed license) | Supported on paid SaaS plans, but vendor-hosted |
| **Cost Model** | Free for internal use; custom contract for SaaS/OEM | Free Hobby tier; Pro starts ~\$29/mo + metered tool-call overages; custom Enterprise |
| **Offline / LAN / Tailscale Privacy Fit** | Strong for internal single-org use | Weak for strict self-hosters (relies on Composio cloud) |
| **Primary Strength** | Visual node-based workflow builder & huge integration catalog (400–750+ nodes) | Managed OAuth vault & ready-made tool calling for AI agents |

### Bottom-Line Reality Check
- **n8n:** Great for **internal** company automation or deploying a separate instance for a single client on their own server. However, embedding n8n inside a commercial SaaS, white-labeling it, or passing your customers' API/OAuth credentials through a single multi-tenant n8n instance **violates the Sustainable Use License** unless you purchase an Embed/OEM or Enterprise agreement.
- **Composio:** Convenient for fast AI-agent prototyping in the cloud, but using Composio's hosted service introduces **ongoing metered costs** that compress SaaS margins and **breaks the LAN/self-hosted data-ownership promise** for open-source users. Self-hosting Composio requires an Enterprise deal.

### Drop-In Alternatives to n8n (Visual Workflow Automation)

| Tool | License | Docker Compose? | Integrations / Focus | SaaS / Multi-Tenant Caveat |
| :--- | :--- | :--- | :--- | :--- |
| **Activepieces CE** (`activepieces/activepieces`) | **MIT** (core + MCP server) | Yes | **770+ app pieces**, Zapier-style visual builder, built-in **MCP server** | **Important:** Official Embed SDK, white-labeling, and Platform Admin multi-tenancy live in `packages/ee/` (commercial Enterprise; Embed starts ~\$36,000/yr). Zero-license SaaS option: run isolated MIT CE instances per tenant (no `packages/ee/` code). |
| **Node-RED** (`node-red/node-red`) | **Apache 2.0** (OpenJS Foundation) | Yes | Huge community node catalog, programmatically embeddable in Node.js | Single-tenant runtime allowing arbitrary JS (`function` nodes) → **must** run **container-per-tenant** if end-users touch the editor; UI feels more industrial/IoT than modern SaaS. |
| **Sim** (`simstudioai/sim`) | **Apache 2.0** core (`apps/sim/ee` commercial) | Yes (`npx sim-setup`) | Modern visual AI-agent workflow builder | Stronger for AI-agent orchestration than general SMB Zapier triggers; enterprise governance in `ee/`. |
| **Langflow** (`langflow-ai/langflow`) | **MIT** | Yes | Visual AI pipeline & agent builder (Python) | Pure MIT, great for AI chains/RAG, not a general SMB SaaS app-connector replacement. |
| **Kestra** (`kestra-io/kestra`) | **Apache 2.0** | Yes | Event/scheduled backend workflows (YAML + DAG UI) | Built for engineering/ops pipelines rather than non-technical business users. |

**Skip / Watch Out For:**
- **n8n:** Sustainable Use License (SUL) prohibits SaaS embedding and multi-tenant customer credentials without an Embed/OEM or Enterprise license.
- **Windmill:** AGPL-3.0 (modifying & hosting as a SaaS triggers copyleft source-disclosure obligations).
- **Automatisch:** AGPL + EE dual licensing and effectively dormant / low maintenance.
- **Flowise:** Official repository sunsetted and archived in mid-2026.

### Drop-In Alternatives to Composio (OAuth Vault + Pre-Built Integrations + AI/MCP Tools)

| Tool | License | Docker Compose? | Integrations / Interfaces | SaaS / Multi-Tenant Caveat |
| :--- | :--- | :--- | :--- | :--- |
| **OpenConnector** (`oomol-lab/open-connector`) | **OpenConnector License** *(Modified Apache 2.0; ≤ v1.9.4 is unmodified Apache 2.0)* | Yes (`ghcr.io/oomol-lab/open-connector:latest`) | **1,700+ SaaS providers**, local encrypted credential store, **MCP (`/mcp`)**, REST (`/v1`), CLI, TS SDK (5,000+ stars) | Free to self-host, modify, and embed inside **your own** commercial SaaS (ERP/CRM). Only prohibits reselling OpenConnector *itself* as a standalone competing hosted connector service. |
| **Activepieces CE MCP** (`activepieces/activepieces`) | **MIT** | Yes | **770+ connected pieces** exposed natively as an **MCP Server** | Bundled inside the MIT Community Edition — lets one Docker service handle *both* visual workflows and AI agent tool calling. Same `packages/ee/` caveat applies for white-label Embed SDK. |
| **Nango** (`nango.dev`) | **Elastic License 2.0 (ELv2)** | Yes *(heavily stripped)* | OAuth + API proxy; cloud/enterprise adds syncs, tools & MCP | ELv2 allows embedding inside your own SaaS, **but** the free self-hosted Docker Compose edition strips out pre-built syncs, tools/MCP, webhooks/triggers, and managed OAuth apps — you only get basic **Auth + API Proxy**. Full self-hosted capabilities require a paid Enterprise BYOC / Self-Managed contract. |
| **Klavis AI** (`klavis-ai` / `strata-mcp`) | **Apache 2.0** (core MCP components) | Partial | MCP server/aggregator toolkit for AI agents | Open-core model: hosted credential/OAuth brokering leans on their cloud offering. |

**Skip / Watch Out For:**
- **ACI.dev (`aipotheosis-labs/aci`):** Apache 2.0 with 600+ tools, **but officially archived and read-only as of December 15, 2026** (no upstream updates or security patches).
- **Arcade (`arcade.dev`):** Open SDKs, closed/SaaS-first core platform (self-hosting/VPC gated behind Enterprise).
- **Supaglue:** Source-available (FSL-1.1) and oriented around CRM data sync rather than AI/MCP toolkits.

### Recommended Drop-In Stack Options (Zero Building From Scratch)

1. **Option A — All-in-One Single Drop-In (`Activepieces CE` only):**
   - Replaces *both* n8n (visual workflows) and Composio (770+ OAuth pieces + built-in MCP server) with **one MIT-licensed Docker service**.
   - *Self-Hosted:* Drop directly into `docker-compose.yml` — 100% MIT, zero fees.
   - *Managed SaaS:* Isolate one MIT CE instance/workspace per paid tenant (avoiding `packages/ee/`), or upgrade to Activepieces Embed (~\$36,000/yr) once SaaS MRR justifies seamless white-labeled iframe embedding on a shared cluster.
2. **Option B — Best Two-Container Drop-In (`OpenConnector` + `Activepieces CE` or `Node-RED`):**
   - Use **OpenConnector** (`ghcr.io/oomol-lab/open-connector:latest`, Modified Apache 2.0) as the drop-in OAuth vault + 1,700+ SaaS integrations + `/mcp` gateway powering the ERP's AI Copilot and native integrations across *both* self-hosted and Managed SaaS (zero Enterprise paywall).
   - Add **Activepieces CE (MIT)** (or **Node-RED (Apache 2.0)** with container-per-tenant isolation) only for customers who want a full drag-and-drop visual workflow canvas.
   - Keep **REST API + signed webhooks** on the ERP so power users who already own n8n can plug it in externally.

---

## 2. Invoicing & Tax Compliance: Verifacti Architecture

[Verifacti](https://www.verifacti.com/) is already proven in one of your custom client builds and is a strong foundation for Spanish regulatory compliance.

### What Verifacti Covers
- **Frameworks:** **Veri\*factu (RRSIF / anti-fraud)**, **TicketBAI** (Basque Country: Álava, Bizkaia, Gipuzkoa), **SII**, and ongoing preparation for B2B e-invoicing mandates.
- **Developer Experience:** Clean REST JSON API (no building raw government XML signing/chaining by hand); returns validation status, cryptographic fingerprints, and mandatory **QR code** payload.
- **Reduced Certificate Friction:** Verifacti operates as an official **AEAT Colaborador Social**, allowing taxpayers to authorize submission via a simple representation form instead of managing local `.p12` digital certificates on servers.
- **Testing & Vendor Support:** Free sandbox (`vf_test_` keys) plus vendor support/templates for the *Declaración Responsable* required of billing software producers in Spain.

### Adapter Pattern (`TaxComplianceProvider`)
Wrap Verifacti behind a clean provider interface so Spain compliance never hardcodes the rest of the ERP into one jurisdiction:

```text
Invoice Domain
  └── TaxComplianceProvider (interface: submit, cancel, getStatus, getQrPayload)
        ├── StandardNoOpProvider   (default for non-mandate regions)
        ├── VerifactiProvider      (Spain: Veri*factu, TicketBAI, SII)
        └── [Future Providers]     (e.g., Peppol, Factur-X, other EU e-invoicing)
```

### Self-Hosted vs. Managed SaaS Handling
- **Self-Hosted:** User adds their own Verifacti API key in Settings (or `.env`), keeping billing credentials strictly under their control.
- **Managed SaaS:** Use Verifacti's multi-company license management (or optional pass-through API key) to streamline onboarding for non-technical Spanish SMBs.

---

## 3. Call Booking Architecture (Avoiding Licensing Traps)

- **Watch Out for AGPL / Proprietary Shifts:** Newer versions of Cal.com moved to proprietary licensing, while older versions and community forks (`cal.diy`) use **AGPL-3.0**. Forking or modifying AGPL scheduling code inside a closed-source commercial SaaS triggers copyleft obligations requiring you to open-source the combined app. (Pure iframe/API consumption avoids copyleft, but adds UI friction, branding limits, or external hosting dependencies.)
- **Recommendation — Build a Focused Native Booking Module:**
  - Core scheduling math (availability windows, timezone conversion, conflict checks, buffer times, recurring slots) is compact enough to own completely in-house.
  - Integrate directly with **Google Calendar**, **Microsoft 365**, and **CalDAV** via our native OAuth vault.
  - Host public booking pages directly on the ERP (`/book/:user-or-team/:event-type`) so every booking automatically creates/updates the CRM Lead, logs intake answers, advances the deal stage, and triggers reminders — zero iframes, zero external licenses, single source of truth.

---

## 4. Email Marketing & Deliverability

- **Own the Audience & Campaign Logic:** Store lists, dynamic CRM segments, HTML/plain-text templates, sequences, opt-ins/unsubscribes, and engagement events directly inside the ERP database. That eliminates CSV syncing and keeps sales/marketing context unified.
- **Pluggable Transport Adapters (`EmailTransport`):**
  - *Self-Hosted:* Standard SMTP, Amazon SES, Resend, Postmark, or Mailgun via env/settings.
  - *Managed SaaS:* Managed multi-tenant sending infrastructure with automated **SPF / DKIM / DMARC** DNS verification, bounce/complaint suppression, and domain-reputation protection.

---

## 5. Social Media Management (Pragmatic Approach)

Because social APIs have strict platform policies, keep Phase 2 pragmatic:

- **Native Content Calendar & Scheduler:** Draft, review, AI-repurpose, and schedule posts directly inside the ERP using official platform APIs (**LinkedIn**, **Meta/Instagram**, **Bluesky**, and optional **X**).
- **OAuth App Review Reality (SaaS Differentiator):**
  - Meta and LinkedIn require verified developer apps and platform review to post on behalf of users.
  - *Self-hosted users* can enter their own developer app credentials or publish via webhook.
  - *Managed SaaS* can ship **pre-verified OAuth apps** for one-click connect — a natural convenience value-add that justifies hosted subscriptions.
- **X (Twitter) API Warning:** Paid API access tiers are restrictive and expensive; treat X as an optional BYO-key connector rather than a baseline dependency.
- **Social Lead Capture:** Let team members clip inbound DMs, comments, or profiles into CRM Leads quickly (and ingest official webhook events where platform APIs allow).

---

## 6. External Dependency Summary

| Capability | Approach | External License Risk |
| :--- | :--- | :--- |
| Visual Workflow Automation | **Activepieces CE (MIT)** or **Node-RED (Apache 2.0)** *(container-per-tenant on SaaS)* | None (avoid `packages/ee/` unless licensing Embed) |
| External Power Automation | REST API + webhooks *(BYO n8n / Make / Zapier)* | None |
| OAuth Vault & AI / MCP Tools | **OpenConnector (Modified Apache 2.0)** or **Activepieces CE MCP (MIT)** | Low — free inside your own SaaS (cannot resell as standalone iPaaS) |
| Spanish Tax Compliance | Verifacti API behind `TaxComplianceProvider` | Managed commercial API (clean boundary) |
| Call Booking | Native booking module + Google/MS/CalDAV sync | None (100% owned) |
| Email Marketing | Native CRM-linked engine + SMTP/SES/Resend adapter | None (100% owned) |
| Social Publishing | Native scheduler + official APIs (BYO app on self-host) | Platform API terms only |

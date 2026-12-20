# Integrations, Automation & AI Architecture

> Architectural and licensing analysis focused on **owning our product** with minimal external license dependencies, cleanly serving both single `docker-compose` self-hosters and Managed SaaS customers. Pairs with [[Features]] and [[Ideas]].

---

## 1. Composio vs. n8n & Automation Strategy

> **Current Stack Decision:** We are **sticking with self-hosted n8n** as our automation and AI-agent workflow engine (connected to the ERP via clean **REST API + Webhooks** so the ERP remains decoupled and legally clean if a Managed SaaS is ever added later). The comparison and drop-in tables below remain for architectural reference.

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
- **Primary Default Provider — [Resend](https://resend.com/):**
  - Clean REST API & SDKs, React Email template support, straightforward **SPF / DKIM / DMARC** domain verification, delivery/open/click/bounce webhooks, and MCP support.
  - **Pricing tiers to plan around:**
    - *Free:* 3,000 transactional emails/month (100/day, 3 domains) + up to 1,000 marketing contacts.
    - *Pro:* From ~\$20/mo for 50,000 transactional emails (10 domains, no daily cap).
    - *Scale:* From ~\$90/mo (up to 1,000 domains — useful if ever supporting multi-tenant customer sending domains).
    - *Marketing Broadcasts:* Billed separately by contact count (e.g., ~\$40/mo for 5,000 contacts).
- **Subdomain Separation:** Send **transactional mail** (invoices, password resets, booking confirmations) from one subdomain (e.g., `mail.yourdomain.com`) and **marketing broadcasts** from another (e.g., `news.yourdomain.com`) so a marketing bounce spike never hurts invoice deliverability.
- **Pluggable Fallback (`EmailTransport`):** Keep generic **SMTP** and **Amazon SES** supported alongside Resend so high-volume self-hosters are not locked into contact-tier pricing.

---

## 5. Social Media Workflows with n8n (Instagram & Multi-Platform)

### A. n8n Platform Support Matrix

| Platform | Built-in Native n8n Node? | How to Integrate in n8n | Key Notes / Caveats |
| :--- | :--- | :--- | :--- |
| **LinkedIn** | **Yes** | Native LinkedIn node | Personal profile or company page (URN) posts, images, articles |
| **X (Twitter)** | **Yes** | Native X node | Tweets, replies, DMs — requires own X Dev app; write access usually requires a paid API tier |
| **YouTube** | **Yes** | Native YouTube node | Video uploads & channel metadata |
| **Facebook** | **Partial** | Generic **Facebook Graph API** node | Construct edges/parameters manually for Pages, posts, and insights |
| **Instagram** | **No** | HTTP Request (Meta Graph API) or Postiz | Must use 3-step Container → Poll → Publish flow (see below) |
| **Threads** | **No** | HTTP Request (Threads API) or Postiz | REST API calls using Bearer/OAuth token |
| **TikTok** | **No** | HTTP Request (TikTok API), community node, or Postiz | OAuth app setup & video upload flow required |
| **Bluesky** | **No** | HTTP Request (AT Protocol API) or Postiz | Lightweight REST auth & posting |

### B. Instagram Outbound Publishing Workflow (Meta Graph API via n8n)
- **Prerequisites:** **Instagram Business Account** linked to a Facebook Page, Meta Developer App, and Page Access Token.
- **Strict 3-Step Asynchronous Flow (`Container → Wait/Poll → Publish`):**
  1. **Create Container (`POST /{ig-user-id}/media`):** Sends the media URL and caption. For **Carousels**, first create child containers (`is_carousel_item=true`, **capped at 10 items via API** even though the mobile app allows 20; all items auto-crop to the first item's aspect ratio), then create a parent container (`media_type=CAROUSEL`, `children=[...]`). *Note:* Pass `is_ai_generated=true` **only on the parent carousel container**, never on child items.
  2. **Poll Status (`GET /{container-id}?fields=status_code`):** Loop with an n8n **Wait node (5–10s)** until `status_code === "FINISHED"`. Required for Reels and Carousels; tight loops burn Business Use Case API rate limits.
  3. **Publish (`POST /{ig-user-id}/media_publish`):** Publishes using the `creation_id`.
- **Reels Specs & Rate Limits:**
  - `9:16` aspect ratio, **5–90 seconds**, MP4/MOV (H.264 or HEVC).
  - Rolling cap of **50–100 API-published posts per 24h** (check `GET /{ig-user-id}/content_publishing_limit`). Catch **Error Code 9** gracefully in an n8n error branch instead of retrying infinitely.
- **Self-Hosted / Tailscale Gotcha (Media Hosting):** Meta's servers download media directly from a **public HTTPS URL**. A LAN/Tailscale-only ERP cannot pass `localhost` or private IP links — store publishable media on a public/presigned **S3 or Cloudflare R2** bucket (or a dedicated public media proxy endpoint).

### C. Instagram Inbound Lead Capture Workflow (Comment-to-DM → ERP CRM)
- **Flow:**
  ```text
  Meta Webhook (comments / messages)
    → n8n Webhook Trigger (GET verify + POST events)
    → Loop Guard (ignore self-replies) & Keyword Filter (e.g., "INFO", "QUOTE")
    → Random Wait Node (5–15s anti-spam delay)
    → Optional AI Personalization (OpenAI / Gemini / Ollama)
    → Meta Graph API Auto-DM (with ERP Call Booking link) + Optional Public Reply
    → ERP REST API (POST /api/leads with deduplication)
  ```
- **Required Meta Permissions:** `instagram_basic`, `instagram_manage_comments`, `instagram_manage_messages`, `pages_show_list`, `pages_manage_engagement`.
- **Self-Hosted Webhook Gotcha:** Meta requires a **public HTTPS callback URL** for webhooks. Expose *only* the n8n webhook route via **Cloudflare Tunnel**, reverse proxy, or **Tailscale Funnel** while keeping the rest of the ERP private on LAN/Tailscale.

### D. Multi-Platform Publishing Decision (Phase 1 vs. Phase 2+)
- **Phase 1 Decision — Pure ERP + n8n *(Minimal Footprint)*:**
  - ERP emits a generic `social.publish` webhook to **n8n** (~300–400 MB idle RAM, already in the stack).
  - n8n fans out to native LinkedIn / YouTube / X nodes plus reusable HTTP Request sub-workflows for Instagram, Threads, and Bluesky, then posts live URLs and publish status back to the ERP. Zero extra containers.
- **Phase 2+ Option — Postiz (`AGPL-3.0`) Deferred:**
  - **Skipped for Phase 1** due to its heavy memory footprint (**~1.2–1.8 GB idle / 4–8 GB recommended RAM**, driven by mandatory Temporal + Next.js/NestJS + Postgres + Redis).
  - Re-evaluate lighter alternatives before Phase 2; if Postiz is adopted later, run it behind an optional Docker Compose `--profile social` flag (API-separated via `n8n-nodes-postiz` / REST API, keeping the ERP free of AGPL coupling).

---

## 6. External Dependency Summary

| Capability | Approach | External License Risk |
| :--- | :--- | :--- |
| Workflow Automation & AI Agents | **n8n (Self-Hosted via Docker Compose)** via REST API + Webhooks | None for self-hosted internal use (SUL; decouple if offering SaaS later) |
| Email Marketing & Transactional | Native CRM audiences + **Resend** (default) with SMTP / Amazon SES fallback | Managed commercial API (clean adapter boundary) |
| Social Publishing & Lead Capture | **Phase 1:** **n8n** only (native LinkedIn/X/YouTube + Meta Graph API workflows for Instagram Publishing & Comment-to-DM) via `social.publish` webhook · **Phase 2+:** Re-evaluate lighter options or optional **Postiz (AGPL-3.0)** `--profile social` | Platform API terms; keep any future Postiz API-separated |
| Spanish Tax Compliance | Verifacti API behind `TaxComplianceProvider` | Managed commercial API (clean boundary) |
| Call Booking | Native booking module + Google/MS/CalDAV sync | None (100% owned) |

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

### Recommended License-Clean Strategy (3 Tiers — Own Your Core)

1. **Tier 1 — Native Event & Rule Engine *(Build In-House)*:**
   - Emit domain events across every module (`lead.created`, `booking.confirmed`, `deal.won`, `ticket.moved`, `invoice.overdue`, `form.submitted`).
   - Provide a simple `Trigger → Condition → Action` rule builder directly inside Settings (e.g., *when Deal moves to Won → create Project from template + create draft Invoice + send welcome email*).
   - Covers ~80% of SMB automation needs with **zero external license fees**, instant RBAC enforcement, and zero extra containers in `docker-compose`.
2. **Tier 2 — Native OAuth Vault + MCP (Model Context Protocol) Layer *(Build In-House)*:**
   - Store encrypted per-workspace / per-user OAuth tokens directly inside our own Postgres database (works identically on LAN/Tailscale self-hosted installs and Managed SaaS).
   - Expose ERP actions (`create_ticket`, `search_clients`, `draft_invoice`, `log_time`, `schedule_call`) through a standard **MCP server / tool-calling layer** that respects the caller's RBAC permissions.
   - Support cloud LLM providers (OpenAI, Anthropic, Gemini) and local self-hosted models (Ollama, vLLM) via a unified provider adapter.
3. **Tier 3 — External Power-User & Future Visual Workflows *(No Lock-In)*:**
   - Ship rock-solid **REST API + signed webhooks** so technical users who already run n8n (or Make/Zapier) can connect *their own* instance without us embedding or licensing it.
   - If we later want a built-in visual Zapier-style builder inside the SaaS, evaluate **Activepieces Core (MIT)** for app-connector flows or **Temporal (MIT)** for durable code-based backend workflows — both use permissive licenses safe for commercial embedding.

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
| Internal Automation | Native event/rule engine + webhooks | None (100% owned) |
| External Power Automation | REST API + webhooks (BYO n8n) / future Activepieces Core | None (MIT if embedded later) |
| AI Tool Calling | Native OAuth vault + MCP server + LLM adapter | None (100% owned) |
| Spanish Tax Compliance | Verifacti API behind `TaxComplianceProvider` | Managed commercial API (clean boundary) |
| Call Booking | Native booking module + Google/MS/CalDAV sync | None (100% owned) |
| Email Marketing | Native CRM-linked engine + SMTP/SES/Resend adapter | None (100% owned) |
| Social Publishing | Native scheduler + official APIs (BYO app on self-host) | Platform API terms only |

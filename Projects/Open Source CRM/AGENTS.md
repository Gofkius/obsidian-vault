# Agents

## Workspace Boundary

This folder (`Open Source CRM`) lives inside the user's Obsidian vault.
- Keep all file reads, writes, searches, and commands strictly inside this folder.
- Never navigate upward (`cd ..`, parent-relative paths) or browse/search folders outside `Open Source CRM`.
- **Exception:** You may read a specific Obsidian-linked image or file outside this folder *only* when explicitly referenced from inside `Open Source CRM`, needed for the task, and **strictly approved by the user first**—nothing else.

## Purpose

Planning workspace for a custom open-source ERP / CRM platform offered in two models:
- **Self-hosted (Open Source):** Single `docker-compose` deployment with env-configured credentials and security, suitable for private/in-house networks (e.g., Tailscale or office LAN) and full data ownership.
- **Managed SaaS:** Hosted on our servers for non-technical users or teams that prefer not to self-host.

The product should scale smoothly from solo/self-employed operators up to SMBs (with enterprise as a long-term goal), with modular tools and role-based views.

## Project Notes

- `Ideas.md`: Thinking-out-loud journal on deployment, privacy, onboarding, and scaling.
- `Features.md`: Modular ERP/CRM scope, adaptive onboarding, agency-first MVP breakdown, RBAC/department visibility, and self-hosted vs. SaaS split.
- `Architecture.md`: Split-repo Java 21+ / Spring Boot + Spring Modulith backend, Next.js (React/TS) frontend, module map, PostgreSQL strategy, and Phase 1 `docker-compose.yml` stack.
- `Integrations & AI.md`: Licensing and architecture analysis (Composio vs. n8n, Verifacti compliance adapter, native booking, email marketing, social media, and MCP/AI strategy).
- `Visual Design.md`: Locked-in Direction A (GitHub Primer / Linear Precision), baseline Light/Dark tokens, UX patterns for modular/role-based views, and next design steps.
- `Case Studies.md`: Design references and UI inspiration.

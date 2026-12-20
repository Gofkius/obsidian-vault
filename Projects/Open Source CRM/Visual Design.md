# Visual Design

> Core thesis: We are looking to create a Github styled looking CRM that covers all basic business needs such as invoicing clients, organizing what you have to do, asigning tasks, managing clients, employees, projects and role based views.

This is a living design document that will grow more precise as we review references and build wireframes.

---

## Locked-In Design Decisions

- **Primary Visual Anchor:** **ClickUp** (workspace shell, issue tracker, status-grouped lists) + **Bonsai** (agency CRM deal pipeline cards & column totals) paired with GitHub hairline surfaces.
- **Theme Strategy:** **Light & Dark parity** (system default) with neutral surfaces and **one crisp accent color**.
- **Navigation Shell:** **Two-tier left navigation** (narrow far-left module icon rail that hides disabled/unauthorized modules + collapsible contextual sidebar for `Inbox`, `My Tasks`, and department-scoped `Spaces` with lock icons for private spaces), top global `Search ⌘K` + `Ask` AI trigger, multi-view project tabs (`List`, `Board`, `Table`, `Workload`, `Overview`), and **slide-over detail drawers**.

---

## 1. Design Thesis & References

- **Primary Tone:** Developer-grade clarity and speed inspired by **GitHub** (clean structure, crisp hairline borders, understated color reserved for status/meaning, great dark mode).
- **Case Study Reference:** Compass — Minimal CRM Design Kit (see [[Case Studies]]). Clean, minimal layouts with 10 light and 10 dark screens tailored for clients, projects, and tasks.
- **Screenshot Reference Status:** User approved reading the two screenshots linked in [[Case Studies]] (`Pasted image 20261129214612.png` and `Pasted image 20261129214636.png`); awaiting the user to paste them in chat or share their exact file paths so we stay strictly inside `Open Source CRM`.

### Selected Mobbin References

- **Issue Tracker & Workspace Shell:** [ClickUp](https://mobbin.com/screens/4a1e7597-03a3-473c-8cd8-011e6b5de0e6?utm_source=antigravity&utm_medium=ai-assistant&utm_source_platform=mcp) (saved in [[Case Studies]]).
- **CRM Deal Pipeline:** [Bonsai](https://mobbin.com/screens/33786fc1-3b41-4cf9-adbd-4ec3f78f3b4f?utm_source=antigravity&utm_medium=ai-assistant&utm_source_platform=mcp) (saved in [[Case Studies]]).
- **Invoices & Retainers:** [Midday](https://mobbin.com/screens/22066dfc-a5da-4f43-9967-d1e5e6c561ee?utm_source=antigravity&utm_medium=ai-assistant&utm_source_platform=mcp), [Airwallex](https://mobbin.com/screens/a9631224-f019-48dd-8439-677a71b9eb99?utm_source=antigravity&utm_medium=ai-assistant&utm_source_platform=mcp), and [Revolut Business](https://mobbin.com/screens/b3d8f9b8-5bbe-4abf-9b5a-d1f863bc2ade?utm_source=antigravity&utm_medium=ai-assistant&utm_source_platform=mcp) (saved in [[Case Studies]]).
- **Adaptive Workspace Onboarding:** [ClickUp](https://mobbin.com/flows/287696e0-06a1-47af-b6bb-2cc7768d357b?tab=screens&utm_source=antigravity&utm_medium=ai-assistant&utm_source_platform=mcp), [Coda](https://mobbin.com/flows/f1c442a9-d2f0-4954-98ac-1c38a979db65?tab=screens&utm_source=antigravity&utm_medium=ai-assistant&utm_source_platform=mcp), and [Notion](https://mobbin.com/flows/757b6888-6eaa-498d-9b18-c013c9a2ef4a?tab=screens&utm_source=antigravity&utm_medium=ai-assistant&utm_source_platform=mcp) (saved in [[Case Studies]]).

---

## 2. Visual Directions to Explore

### Direction A — GitHub Primer / Linear Precision *(Locked In)*
- **Feel:** Dense, technical, ultra-fast, tool-like.
- **Visual Cues:** `1px` hairline borders instead of heavy drop shadows, neutral layered surfaces, monospace styling for ticket IDs / invoice numbers / currency amounts / dates, compact table rows.
- **Interaction:** Keyboard-first (`Cmd+K` palette, quick shortcuts, inline status updates).
- **Trade-off:** Loved by developers and daily power users; can feel slightly intimidating to non-technical small business owners during onboarding.

### Direction B — Compass Minimal / Calm Workspace
- **Feel:** Airy, welcoming, modern SaaS dashboard.
- **Visual Cues:** Generous whitespace, softer card framing, muted pastel status pills, clean metric cards, balanced Light and Dark modes.
- **Interaction:** Guided empty states, clear primary CTAs, visual pipeline cards.
- **Trade-off:** Very approachable for freelancers and SMB owners; slightly less dense for managing 50+ engineering tickets at once.

### Direction C — Hybrid
Match visual density to the task instead of forcing one density everywhere:
- **Calm & Minimal (Compass-like):** Onboarding wizard, Owner dashboard, Client profiles, Invoice builder, Public call-booking pages, Email campaign previews.
- **Crisp & Dense (GitHub/Linear-like):** Jira-lite ticket boards, Issue lists, Time-log tables, Settings/RBAC matrices, Audit logs.
- **Shared Foundation:** Same typography, `1px` hairline border language, understated semantic status palette, and first-class Light/Dark themes across both modes.

---

## 3. Baseline Design Tokens (Tailwind + shadcn/ui)

- **Typography:**
  - **UI Sans:** `Inter` (with system UI fallback) for navigation, titles, labels, and body copy.
  - **Monospace Accent:** `JetBrains Mono` / `Geist Mono` (`tabular-nums`) for issue keys (`DEV-142`), invoice numbers (`INV-2026-046`), currency amounts, dates, and Verifacti hashes.
- **Geometry & Density:**
  - `1px` hairline borders instead of heavy drop shadows.
  - Border radius: `6px` (`rounded-md`) for cards, inputs, and controls; `5px` for `1px`-outlined status pills.
  - Spacing: compact `34–38px` table rows, `12–16px` card padding, tight vertical rhythm for scanning dense data quickly.
- **Surface & Border Tokens (Light & Dark Parity):**

| Token | Light Mode | Dark Mode |
| :--- | :--- | :--- |
| Canvas / Background | `#F6F8FA` | `#0D1117` |
| Sidebar | `#F0F2F5` | `#010409` |
| Surface / Card | `#FFFFFF` | `#161B22` |
| Border (hairline) | `#D0D7DE` | `#30363D` |
| Primary Text | `#111827` | `#E6EDF3` |
| Muted Text | `#57606A` | `#8B949E` |

- **Accent & Semantic Status Tokens:**
  - **Primary Accent:** `#2563EB` (Light) / `#3B82F6` (Dark) — reserved for primary actions, active nav state, links, and focus rings.
  - **Status Pills:** Subtle tinted background + `1px` semantic border for **Success** (Paid / Verified / Done), **Warning** (Sent / In Review / Proposal Sent), **Danger** (Overdue / High / Bug), **Info** (In Progress / Discovery Call), and **Dept Accent** (e.g., Design).
- **Keyboard-First Interactions:**
  - `Cmd+K` / `Ctrl+K` command palette for jumps and quick actions.
  - `Esc` closes drawers, modals, and palettes.
  - Inline edits for status, priority, assignee, and due dates directly from list/board views.

---

## 4. UX Patterns for Modularity & Role-Based Views

Because the product serves solo freelancers through multi-department SMBs (see [[Features]]), the UI itself must stay uncluttered:

1. **Adaptive Sidebar Navigation:**
   - Disabled modules and unauthorized tabs are **completely hidden**, never shown as locked or greyed-out clutter.
   - A solo freelancer sees ~4–5 clean tabs (Dashboard, Leads/Clients, Projects, Booking, Invoices).
   - A full agency sees additional sections (Tickets, Team, Email Marketing, Social, Automations) scoped to their role.
2. **Role-Based Home Views:**
   - **Owner / Admin:** Revenue & overdue invoices, active retainer value, deal pipeline snapshot, team utilization, upcoming calls.
   - **Developer / Designer:** Assigned tickets, active sprint board, due dates, quick time-tracker — *zero billing/client-PII noise*.
   - **Sales / Marketing:** New leads, booked discovery calls, follow-ups due, active email campaign stats.
3. **Consistent Core Primitives:**
   - **Slide-over detail drawers** for inspecting leads, tickets, or invoices without losing table/board context.
   - **Inline editing** for status, assignee, priority, and due dates.
   - **Saved filtered views** (personal & department-shared).
   - **Semantic Design Tokens:** CSS custom properties for Light & Dark themes from day one.

---

## 5. Next Design Steps

- [ ] Review the two approved screenshots in [[Case Studies]] *(once pasted in chat or exact paths shared)*.
- [x] Pick a primary visual direction (**Direction A — GitHub Primer / Linear Precision**).
- [x] Define baseline design tokens (font pair, monospace accent font, surface/border scale, semantic status colors, spacing scale).
- [x] Pull targeted Mobbin references for all 4 anchor screens:
  1. Adaptive Onboarding Wizard → Coda + ClickUp + Notion
  2. CRM Pipeline & Client Profile Drawer → Bonsai
  3. Project / Jira-lite Ticket Board & List (+ Shell) → ClickUp
  4. Invoice Builder & List (with Verifacti QR & status indicator) → Midday + Airwallex + Revolut Business
- [ ] Build v2 interactive prototype / wireframes reflecting the locked references above.

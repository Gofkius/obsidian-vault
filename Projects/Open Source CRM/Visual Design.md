# Visual Design

> Core thesis: We are looking to create a Github styled looking CRM that covers all basic business needs such as invoicing clients, organizing what you have to do, asigning tasks, managing clients, employees, projects and role based views.

This is a living design document that will grow more precise as we review references and build wireframes.

---

## Locked-In Design Decisions

- **Theme Strategy:** **Light & Dark parity** (system default) with neutral surfaces and **one crisp accent color**.
- **Navigation Shell:** **Collapsible left sidebar** (auto-hides disabled/unauthorized modules) + **`Cmd+K` / `Ctrl+K` command palette** + **slide-over detail drawers**.
- **Visual Direction:** Comparing interactive HTML demos of Directions **A**, **B**, and **C** before locking in the final direction.

---

## 1. Design Thesis & References

- **Primary Tone:** Developer-grade clarity and speed inspired by **GitHub** (clean structure, crisp hairline borders, understated color reserved for status/meaning, great dark mode).
- **Case Study Reference:** Compass — Minimal CRM Design Kit (see [[Case Studies]]). Clean, minimal layouts with 10 light and 10 dark screens tailored for clients, projects, and tasks.
- **Screenshot Reference Status:** User approved reading the two screenshots linked in [[Case Studies]] (`Pasted image 20261129214612.png` and `Pasted image 20261129214636.png`); awaiting the user to paste them in chat or share their exact file paths so we stay strictly inside `Open Source CRM`.

---

## 2. Visual Directions to Explore

### Direction A — GitHub Primer / Linear Precision
- **Feel:** Dense, technical, ultra-fast, tool-like.
- **Visual Cues:** `1px` hairline borders instead of heavy drop shadows, neutral layered surfaces, monospace styling for ticket IDs / invoice numbers / currency amounts / dates, compact table rows.
- **Interaction:** Keyboard-first (`Cmd+K` palette, quick shortcuts, inline status updates).
- **Trade-off:** Loved by developers and daily power users; can feel slightly intimidating to non-technical small business owners during onboarding.

### Direction B — Compass Minimal / Calm Workspace
- **Feel:** Airy, welcoming, modern SaaS dashboard.
- **Visual Cues:** Generous whitespace, softer card framing, muted pastel status pills, clean metric cards, balanced Light and Dark modes.
- **Interaction:** Guided empty states, clear primary CTAs, visual pipeline cards.
- **Trade-off:** Very approachable for freelancers and SMB owners; slightly less dense for managing 50+ engineering tickets at once.

### Direction C — Hybrid *(Recommended Starting Point)*
Match visual density to the task instead of forcing one density everywhere:
- **Calm & Minimal (Compass-like):** Onboarding wizard, Owner dashboard, Client profiles, Invoice builder, Public call-booking pages, Email campaign previews.
- **Crisp & Dense (GitHub/Linear-like):** Jira-lite ticket boards, Issue lists, Time-log tables, Settings/RBAC matrices, Audit logs.
- **Shared Foundation:** Same typography, `1px` hairline border language, understated semantic status palette, and first-class Light/Dark themes across both modes.

---

## 3. UX Patterns for Modularity & Role-Based Views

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

## 4. Next Design Steps

- [ ] Review the two approved screenshots in [[Case Studies]] *(once pasted in chat or exact paths shared)*.
- [ ] Pick a primary visual direction (**A**, **B**, or **C — Hybrid**) after reviewing the interactive HTML prototype.
- [ ] Define baseline design tokens (font pair, monospace accent font, surface/border scale, semantic status colors, spacing scale).
- [ ] Sketch/wireframe the 4 anchor screens:
  1. Adaptive Onboarding Wizard
  2. CRM Pipeline & Client Profile Drawer
  3. Project / Jira-lite Ticket Board & List
  4. Invoice Builder (with Verifacti QR & status indicator)

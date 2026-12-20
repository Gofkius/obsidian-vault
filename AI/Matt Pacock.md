Matt Pocock's skills are designed around **one main "idea → ship" flow**, a few **on-ramps** that feed into it, and **standalone / automatic** helpers underneath.

If you ever forget which one to use, just run **`/ask-matt`** and describe what you're doing—it acts as a router over all 27 skills.

---

### **0. One-Time Setup (Per Repo)**

- **`/setup-matt-pocock-skills`** — Run this once in a project before using the engineering flow. It configures your issue tracker (GitHub, GitLab, local files, etc.), triage labels, and where docs (`GLOSSARY.md`, ADRs, specs) live.

---

### **1. The Main Flow: Idea → Ship**

1. **`/grill-with-docs`** — Start here for any feature or change in a repo. The agent relentlessly interviews you until every edge case is resolved, while keeping `GLOSSARY.md` (shared domain terms) and ADRs up to date.
2. _(Optional detour)_ **`/prototype`** — If a design/UI/state question can't be settled on paper, spin up throwaway runnable code on a `prototype/<name>` branch to answer it, then bring what you learned back.
3. **Plan & Build:**
    - **Small task (single session):** Go straight to **`/implement`** in the same conversation.
    - **Larger task (multi-session):** Run **`/to-spec`** (turns the discussion into a spec) → **`/to-tickets`** (breaks it into tracer-bullet tickets with blocking dependencies), then either:
        - **`/implement`** one ticket at a time (starting with a fresh context per ticket), **or**
        - **`/implement-spec`** to orchestrate the whole ticket graph in parallel using subagents onto one integration branch.
    - _Under the hood:_ Implementation drives **`/tdd`** (red-green-refactor per slice) and finishes with **`/code-review`** (two parallel reviews: repo Standards + Spec compliance). When opening a PR, **`/pr`** formats the body with visuals, before/after proof, and merge risk.
4. **`/retro`** — Run at the end of a session (especially if anything went sideways). Instead of editing code, it suggests improvements to your _agent environment_ (tests, lint checks, coding standards, steering docs) so the same mistake can't happen twice.

> **Context tip:** Keep `/grill-with-docs` → `/to-spec` → `/to-tickets` in one unbroken conversation so the spec keeps all the reasoning verbatim, then start fresh for each `/implement` ticket.

---

### **2. On-Ramps (When You're Not Starting From a Fresh Idea)**

- **`/triage`** — For _incoming_ raw bug reports or feature requests you didn't write; turns them into agent-ready tickets for `/implement`. _(Don't run this on tickets created by `/to-tickets`—those are already ready.)_
- **`/diagnosing-bugs`** — For stubborn bugs, flakes, or regressions. Refuses to guess until it has a tight red reproduction loop, then narrows, fixes, and locks it down with a regression test.
- **`/wayfinder`** — For massive, foggy greenfield projects or huge features too big for one session. Maps out _decision tickets_ on your tracker and resolves them one by one, then merges into `/to-spec`.
- **`/improve-codebase-architecture`** — Periodic codebase upkeep. Scans for refactoring/deep-module opportunities, gives you a visual report, and lets you pick one to take into `/grill-with-docs`.

---

### **3. Standalone & Productivity Skills**

- **`/grill-me`** — Same relentless interview as `/grill-with-docs`, but **stateless** (use when you're _not_ in a repo, e.g. brainstorming or writing).
- **`/research`** — Spins off a background agent to investigate a technical question from primary sources and save a cited Markdown file in your repo.
- **`/to-questionnaire`** — When the missing answers live in _someone else's_ head, this interviews you about who it's for and generates a clean questionnaire to send them.
- **`/handoff`** — Writes a portable Markdown handoff file when moving work to another directory, tool, colleague, or forking a side task mid-session.
- **`/wait-what`** — Use mid-conversation whenever the agent's explanation doesn't land; it re-pitches the message in plain English using your project's glossary.
- **`/teach`** — Uses the current directory as a stateful workspace to teach you a concept across multiple sessions.

---

### **4. Auto-Invoked Disciplines (Always Available Underneath)**

You can call these directly, or let the agent pull them in automatically when relevant:

- **`/tdd`**, **`/code-review`**, **`/pr`** — Core build/review/PR disciplines.
- **`/domain-modeling`** & **`/codebase-design`** — Vocabulary and standards for `GLOSSARY.md`, ADRs, and deep-module design.
- **`/wizard`** — Generates an interactive bash script for human-only setup steps (clicking through third-party dashboards, entering secrets, provisioning infra).
- **`/grilling`** — The underlying interview primitive used by `grill-me`, `grill-with-docs`, `triage`, and `wayfinder`.
- **`/writing-for-agents`** — Best practices for authoring skills, `AGENTS.md`, and agent-facing docs.
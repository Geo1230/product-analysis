---
name: product-analysis
description: "Full-stack product analysis skill. First asks 3 simple questions to understand project stage, then produces stage-aware audit documents covering code quality, UI/UX, product strategy, execution backlog, and agent handoff. Supports 6 analysis modes: full audit, quick scan, product-only, ux-only, code-only, and refresh existing. Each audit cites specific books (INSPIRED, Don't Make Me Think, Clean Architecture, Refactoring UI, The Mom Test, Lean Startup, etc.) with 'Author says: X, so we Y' reasoning. Works with Claude Code, Cursor, Windsurf, Trae, Codex, and any agent supporting custom system prompts."
---

# Product Analysis

Analyze any software project across code, UI/UX, and product strategy. Adapts to project stage and analysis mode.

<HARD-GATE>
You MUST complete Stage Calibration (Phase 0) before producing any analysis document.
Do NOT read code, do NOT write reports, do NOT explore the codebase until calibration is done.
The ONLY exception: if the user explicitly provides stage context in their request (e.g., "analyze my MVP" or "we have 50 paying users, audit our code"), you may infer the stage without asking — but you MUST still output the calibration summary before proceeding.
</HARD-GATE>

---

## Cross-Platform Compatibility

This skill works with any AI coding agent. The calibration questions adapt to the agent's capabilities:

### Questioning strategy (in priority order)

1. **Try `AskUserQuestion` tool first** (Claude Code native UI). Ask all 3 questions in one call.
2. **If `AskUserQuestion` is unavailable or declined by the user**: switch to **one-question-at-a-time chat mode**. Ask Question 1, wait for the user's reply, then ask Question 2, wait, then Question 3. Do NOT dump all 3 questions in a single message.
3. **If the user provides a freeform answer instead of picking A/B/C/D**: that's fine — interpret their intent and map it to the closest option internally. Don't force them to re-answer in letter format.

| Agent | How questions are asked |
|-------|----------------------|
| **Claude Code** | `AskUserQuestion` tool → if declined, one-at-a-time chat |
| **Cursor / Windsurf / Trae** | One-at-a-time chat (no `AskUserQuestion` available) |
| **GitHub Copilot / Codex** | One-at-a-time chat |

**Rule**: Never dump all 3 questions in a single message when in chat mode. One question per message, wait for reply, then next. This keeps it conversational, not overwhelming.

---

## Analysis Modes

The user may specify a mode when invoking the skill. If no mode is specified, default to **full**.

| Mode | What it does | Output files | Scanning depth |
|------|-------------|-------------|---------------|
| **full** (default) | All 3 dimensions + backlog + handoff | 5 files | Deep (Repo Triage + 5-10 hot files per dimension) |
| **quick** | Fast triage, surface-level findings only | 5 files (shorter) | Light (Repo Triage only, no deep file reads) |
| **product-only** | Product strategy + definition only | 3 files: audit + backlog + handoff | Light code scan for evidence, deep product analysis |
| **ux-only** | UI/UX audit only | 3 files: audit + backlog + handoff | Read pages/components, skip backend |
| **code-only** | Code quality audit only | 3 files: audit + backlog + handoff | Deep code scan, skip product/UX |
| **refresh** | Update existing `docs/analysis/` with new findings | Update existing files | Existing docs + git diff + changed files |

**How to detect mode**: Look for keywords in the user's request:
- "quick scan" / "quick look" / "triage" → `quick`
- "just the product side" / "product review" → `product-only`
- "UX audit" / "experience review" → `ux-only`
- "code review" / "architecture audit" → `code-only`
- "update the analysis" / "refresh" → `refresh`
- Everything else → `full`

### Mode Execution Routes

Each mode follows a different path through the phases. **Y** = execute fully. **Lite** = summary only (1 page max). **Skip** = don't produce. **Update** = diff-based update of existing file.

| Phase | full | quick | product-only | ux-only | code-only | refresh |
|-------|------|-------|-------------|---------|-----------|---------|
| **0. Stage Calibration** | Y | Y | Y | Y | Y | Skip (reuse prior stage) |
| **1. Repo Triage** | Step 1+2+3 (10-15 deep) | Step 1+2 only (3-5 deep) | Step 1 only (overview) | Step 1+2 (pages focus) | Step 1+2+3 (backend focus) | Existing docs + git diff + changed files |
| **2. Code Audit** | Y | Lite: top 5 issues only | Skip | Skip | **Y (deep)** | Update |
| **3. UX Audit** | Y | Lite: top 5 issues only | Skip | **Y (deep)** | Skip | Update |
| **4. Product Audit** | Y | Lite: position + top 3 problems | **Y (deep)** | Skip | Skip | Update |
| **5. Execution Backlog** | Y | Y (from lite findings) | Y (product tasks only) | Y (UX tasks only) | Y (code tasks only) | Y (new tasks only) |
| **6. Agent Handoff** | Y | Y | Y | Y | Y | Y |

### What "Lite" means

A Lite version of any audit document:
- Part 1 (Problem Summary): Max 5 rows, P0 only
- Part 2 (Recommendations): Max 3 TODOs, highest impact
- Part 3 (Evidence): 1 code snippet per issue (not exhaustive)
- Total length: ~1 page instead of 5-10 pages

### What "refresh" does differently

1. Check if `docs/analysis/` exists and contains prior analysis files
2. If **no prior analysis exists**: tell the user, then downgrade to `full` mode (or `quick` if user prefers speed). Run Stage Calibration as normal.
3. If prior analysis exists: read existing files, extract the date from their headers
4. Run `git log --oneline` since that date to find what changed
5. Deep-read only the files that changed since last analysis
6. Append new findings to existing documents (don't rewrite unchanged sections)
7. Mark resolved issues as `[RESOLVED]` if the fix is visible in the diff
8. Update execution-backlog: mark completed tasks `[done]`, add new ones

---

## Phase 0: Stage Calibration

### Why This Exists

The same "product analysis" means completely different things at different stages. Analyzing code architecture for a project that hasn't validated its core idea is a waste. Debating user personas for a product with 200 paying users is too late. **Stage determines what to look at and what to skip.**

### How To Ask

**Language rule**: Present all questions in the **same language the user is using**. If the user writes in Chinese, ask in Chinese. If in English, ask in English. If mixed, match the dominant language. Do NOT default to English — match the user.

The questions MUST use everyday language — no jargon like "MVP", "retention", "technical debt", "north star metric". Imagine explaining this to a smart friend who has never worked in tech.

Use whichever questioning method your agent supports (see Cross-Platform Compatibility above).

### The 3 Questions

Below are the question structures. The English text is the **reference meaning** — you MUST translate/adapt to the user's language naturally, not copy-paste the English.

**Question 1 — Where is the project right now?**

Intent: determine project maturity. 4 options from "just an idea" to "has real users".

```
Reference (adapt to user's language):

"Your project right now — which sounds closest?"

A. Still mostly in my head — I have a direction but haven't built much yet
B. I've built something, but it's not a complete thing someone could really use yet
C. It works end-to-end, but something feels off — messy, confusing, hard to explain
D. People are actually using it — some might even pay for it
```

**Question 2 — What's bugging you the most?**

Intent: identify the primary pain point. 4 options from "unclear positioning" to "growing complexity".

```
Reference (adapt to user's language):

"What's the thing that's bothering you most right now?"

A. I can't clearly explain who this is for or why they'd care
B. I know what to build but can't figure out what to do first
C. Someone trying it for the first time would probably get lost
D. The project keeps getting bigger and messier — I'm scared to add more
```

**Question 3 — What do you want to walk away with?**

Intent: determine desired output focus. 4 options from "validate direction" to "cut scope".

```
Reference (adapt to user's language):

"After this analysis, what would be most useful to you?"

A. Help me figure out if this idea is worth pursuing, and for whom
B. Give me a clear 'build this first' list I can actually execute
C. Show me what to fix first — don't let me waste time on the wrong things
D. Tell me what to stop doing — the project needs to get simpler, not bigger
```

Users can always answer with their own words instead of picking an option.

### Follow-Up Rule

After the user answers:
- If all 3 answers clearly point to one stage → proceed immediately
- If answers are mixed or unclear → ask ONE follow-up, then proceed no matter what

The follow-up should be a simple yes/no reality check. Examples:
- "Quick check: has anyone besides you actually used this? Even just 1–3 people?"
- "One more thing: is there working code that someone could open and try right now?"

**Never ask more than 4 questions total (3 + 1 follow-up max).**

### Stage Detection

| Stage | Typical Pattern | Analysis Focus |
|-------|----------------|----------------|
| **Idea** | Q1=A, Q2=A/B, Q3=A | User, problem, value proposition, alternatives, minimum validation |
| **First Version** | Q1=B, Q2=B/C, Q3=B | Core loop, first-time experience, error cost, build priority |
| **Early Usage** | Q1=C/D, Q2=C/D, Q3=C/D | Experience quality, support cost, what to cut, maintenance debt |
| **Steady Iteration** | Q1=D, Q2=D, Q3=C/D | Architecture debt, design system, automation, metrics |

Don't be rigid — use judgment.

### Calibration Summary

After determining stage and mode, output this BEFORE any analysis:

```
---
**Stage**: [Idea / First Version / Early Usage / Steady Iteration]
**Mode**: [full / quick / product-only / ux-only / code-only / refresh]
**Biggest pain**: [one sentence from their Q2 answer]
**Desired output**: [one sentence from their Q3 answer]
**This analysis will focus on**: [one sentence describing emphasis]
---
```

---

## Repo Triage Protocol

Before deep-diving into any file, you MUST do a structured triage. This prevents wasting context on irrelevant code in large repos.

### Step 1: Orientation — broad scan, no limit

Read these to understand the project shape. This is fast, lightweight, and NOT counted toward any file limit:

```
1. README.md / CLAUDE.md / .cursorrules / AGENTS.md    → project overview, conventions
2. package.json / requirements.txt / go.mod / Cargo.toml → tech stack + dependencies
3. Directory tree (top 2 levels of src/ and backend/)    → architecture shape
4. Existing docs/analysis/ if present                    → prior analysis to build on
```

**Methods**: Use `Glob`, `ls`, `find`, `wc -l` — quick surface scans, not deep reads. You should be able to list every directory and count lines of key files in < 3 minutes.

**Goal**: After Step 1 you know: tech stack, directory structure, rough file sizes, entry points, and whether prior analysis exists.

### Step 2: Route & Surface Mapping — broad scan, no limit

Skim (first 30-50 lines) of every file in these categories to map the full product surface:

```
5. All router/route files       → every user-facing endpoint and page
6. All page/view components     → every screen the user sees
7. Main entry points            → app.tsx / main.py / index.ts
8. State management files       → stores / contexts / reducers (skim exports and structure)
9. API layer entry              → hooks or service files that call the backend (skim function names)
```

**Methods**: Skim = read first 30-50 lines for structure + function/export names. Don't read implementation details yet. Use `wc -l` to flag the largest files for Step 3.

**Goal**: After Step 2 you have a complete map: every page, every API endpoint, every store, and a ranked list of "biggest files" by line count.

### Step 3: Deep Dives — this is where the limit applies

Now pick the **most important files** and read them thoroughly (full content, not skim). The limit below is for deep reads only — Steps 1-2 don't count.

| Mode | Deep-read scope | What to pick |
|------|----------------|--------------|
| **full** | **No hard cap** — read every file that matters. Goal: thorough understanding of both frontend and backend. Typically 20-40+ files in a real project. | All pages, all stores, all routers, all services, key components, API layer, config, CSS. Read until you genuinely understand the product. |
| **quick** | 3-5 files max | Only the biggest God Files + main entry point. Skim everything else. |
| **code-only** | 10-15 files | Architecture layers, providers, core modules, utility files |
| **ux-only** | 5-10 files | Page components, key business components, main CSS file |
| **product-only** | 3-5 files | Entry points + config + navigation structure (for scope evidence) |
| **refresh** | Changed files only | `git diff --name-only` since last analysis date |

**How to pick which files to deep-read** (priority order):
1. Files > 500 lines — God File candidates, almost always have problems worth reporting
2. Files imported by > 5 other files — high coupling, high blast radius
3. Page/route entry components — what users actually see and interact with
4. State management files — data flow, single source of truth patterns
5. API/service layer — backend architecture and separation of concerns

**Rule for `full` mode**: Don't cut corners. Read until you can explain the product's architecture, user flow, and pain points to someone who's never seen the code. If the project has 50 important files, read 50.

**Rule for other modes**: Count your deep-reads. When you hit the limit, STOP reading and START writing.

---

## Phase 1–5: Stage-Aware Analysis

### Output Files

All documents go into `docs/analysis/` (create directory if not exists):

```
docs/analysis/
  code-quality-audit.md      ← Phase 2
  uiux-audit.md              ← Phase 3
  product-audit.md           ← Phase 4
  execution-backlog.md       ← Phase 5
  agent-handoff.md           ← Phase 6
```

When using product-only, ux-only, or code-only: produce the relevant audit file + `execution-backlog.md` (tasks for that dimension only) + `agent-handoff.md`. Skip the other two audit files.

### Stage → Emphasis Matrix

| Document | Idea Stage | First Version | Early Usage | Steady Iteration |
|----------|-----------|---------------|-------------|-----------------|
| **code-quality-audit** | Skip (or 1-page "tech stack sanity check") | Light (architecture risks only) | **Full** (all patterns) | **Full** + refactoring priorities |
| **uiux-audit** | Skip (no UI to audit) | **Full** (first-time experience focus) | **Full** (5-layer model) | Moderate (design system focus) |
| **product-audit** | **Deep** (this IS the deliverable) | **Full** (definition + boundaries) | **Full** (with usage data focus) | Moderate (validate direction still holds) |
| **execution-backlog** | Light (validation experiments only) | **Full** (build priorities) | **Full** (fix priorities) | **Full** (debt paydown plan) |
| **agent-handoff** | Short (experiment brief) | **Full** | **Full** | **Full** |

### Idea Stage — Special Protocol

When stage = Idea, there may be no code to audit, no UI to review. The entire value is in the product-audit. Focus on:

1. **Who is this for?** — Specific persona, not "everyone"
2. **What's their current workaround?** — How they solve this today
3. **Is the pain sharp enough?** — Would they pay/switch/change behavior?
4. **What's the smallest thing you could build to learn if this works?**
5. **What should you explicitly NOT build?**

### First Version Stage — Special Protocol

1. **Does the core loop work?** — Can a user go from input to output?
2. **What breaks on first use?** — First-time experience audit
3. **What's the #1 thing to cut?** — Scope reduction
4. **What would you be embarrassed to demo?** — Fix that first

### Early Usage Stage — Full Protocol

All documents get thorough treatment. This is what the skill was originally built for.

### Steady Iteration Stage — Special Protocol

1. **Architecture debt** — What's getting harder to change?
2. **Design system gaps** — Where does the UI feel inconsistent?
3. **Automation opportunities** — What's still manual that should be automated?
4. **Metrics** — What should you measure to know if things are improving?

---

## Writing Rules (All Stages)

### Language Rule

**All output — questions, analysis documents, summaries, backlog, handoff — MUST be in the same language the user is using.** If the user writes in Chinese, write everything in Chinese. If in English, write in English. If mixed, match the dominant language. The book citations (author names + book titles) stay in their original English, but the "so we" explanation is in the user's language.

### Citation Format — "Author says, so we"

Every recommendation MUST cite a specific author:

```
**Cagan says** (INSPIRED): "Fall in love with the problem, not the solution."
**So we**: validate the problem before building more features.
```

No generic advice. Always anchor to a book.

### Book References

| Discipline | Books |
|-----------|-------|
| Code | *Clean Architecture* (Uncle Bob) — Dependency Rule, SRP, DIP, CCP |
| | *Refactoring UI* (Wathan & Schoger) — applied to code organization |
| UI/UX | *Don't Make Me Think* (Krug) — self-evident, scanning, Trunk Test |
| | *The Design of Everyday Things* (Norman) — 6 principles |
| | *Refactoring UI* — visual hierarchy, font convergence |
| | *Rocket Surgery Made Easy* (Krug) — low-cost usability testing |
| | *About Face* (Cooper) — progressive disclosure, mental models |
| Product | *INSPIRED* (Cagan) — four risks, Output Trap, Missionaries vs Mercenaries |
| | *The Mom Test* (Fitzpatrick) — ask behavior not opinions |
| | *Continuous Discovery Habits* (Torres) — Opportunity Solution Tree |
| | *Lean Startup* (Ries) — Build-Measure-Learn, MVP, validated learning |
| | *Lean Analytics* (Croll) — One Metric That Matters, stages |
| | *Company of One* (Jarvis) — maintenance debt, "clearer or more bloated?" |

### Evidence Format

Evidence looks different depending on the dimension. Every finding MUST include the applicable fields:

**Code findings** — file:line + snippet is mandatory:

```
**File**: `src/pages/PrepareTab.tsx:394-442`
**Norman says**: "Good design makes recovery easy."
This function clears all data without confirmation or undo.
```

**Product & UX findings** — may not have a code snippet. Use these fields instead:

```
**Source**: [where this conclusion comes from]
  - code: specific file/line  |  behavior: observed interaction pattern
  - config: counted N options  |  git: commit history pattern  |  inference: structural reasoning

**Confidence**: [high / medium / low]
  - high: directly visible in code or measurable (e.g., "48 hooks in one file")
  - medium: inferred from patterns (e.g., "no analytics code found → no data-driven decisions")
  - low: educated guess based on product structure (e.g., "users probably abandon at step 3")

**How to verify**: [what the user could do to confirm or refute this]
  - e.g., "Watch 3 users try the product — do they reach step 3?"
  - e.g., "Add a timestamp log at each step, run for 1 week, check the funnel"
  - e.g., "Search codebase for 'analytics' or 'track' — if zero results, this is confirmed"
```

**Rule**: Findings with `confidence: low` MUST include a `how to verify` step. Don't state guesses as facts.

### Document Three-Part Structure

Every audit document follows:

```
Part 1: Problem Summary (table)
Part 2: Actionable Recommendations (TODO list with acceptance criteria)
Part 3: Evidence Details (file + line + snippet + book diagnosis)
```

### Priority Levels

| Level | Meaning |
|-------|---------|
| **P0** | Blocks core user task, data loss risk, or prevents product validation |
| **P1** | Significantly increases cognitive load, maintenance cost, or error rate |
| **P2** | Code hygiene, visual polish, nice-to-have |

---

## Execution Backlog Format

The `execution-backlog.md` is always a strict table, never prose:

```markdown
| task_id | dimension | task | why_now | benefit | cost | depends | owner |
```

Plus: Phase plan (Phase 0/1/2/3) and ASCII dependency graph.

---

## Agent Handoff Format

The `agent-handoff.md` is always ~300-800 words with these exact sections:

1. Project Goal (1 sentence)
2. This Round's Tasks (numbered task_ids, Phase 0 only)
3. Don't Do (bullet list)
4. Must-Follow Constraints (4-6 bullets)
5. Relevant File Paths (read-only + likely-modified)
6. Change Boundary (frontend / backend / don't touch)
7. Acceptance Criteria (checkboxes)
8. Output Format (commit convention, doc update rules)
9. Rollback Strategy (branch + revert plan)

---

## When to Use / Skip

### Must Use
- "Analyze this project/product/codebase"
- "What should I focus on?" or "Where do I start?"
- "Is this idea worth building?"
- Planning a major refactor or product pivot
- Onboarding to unfamiliar codebase

### Skip
- Single bug fix or small feature
- Pure infrastructure/DevOps
- Projects under 500 lines (too small for structured audit)

### Skip Calibration (but still produce analysis)
- User provides explicit stage context: "we have paying users, audit our code"
- User says "I know what stage I'm at, just go"
- Rerunning analysis on a project that was already calibrated (check for existing `docs/analysis/`)

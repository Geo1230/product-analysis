[English](./README.md) | [简体中文](./README.zh-CN.md)

# Product Analysis

> I'm a designer who started vibe coding. I loved the process — until my product started to mature and I got lost.
>
> I couldn't tell which features mattered and which were noise. Which flows could be simplified. Which ideas were real user needs versus just me scratching my own itch. Building solo, I kept bouncing between random tasks — a button here, a refactor there, a new feature that sounded cool — with no clear direction.
>
> So I tried something: I took a stack of books from product masters (Cagan, Ries, Fitzpatrick), UX legends (Norman, Krug, Cooper), and code architects (Uncle Bob, Wathan) — and asked Claude Code to analyze my product through their eyes.
>
> The results were humbling. Problems I'd been blind to for months became obvious when framed by people who'd spent decades thinking about this stuff. Standing on the shoulders of giants really works.
>
> I packaged this method into a skill so anyone can use it. If you're a one-person company, if you love vibe coding, if you're a product manager trying to see the forest for the trees — this might help. Questions, feedback, PRs all welcome.

---

An agent skill that audits your project across **code, UI/UX, and product strategy** — then gives you a prioritized task list, not a vague report.

It starts by asking 3 simple questions to understand where your project is. A half-formed idea gets a different analysis than a product with paying users.

## What This Does

Most "project analysis" tools only look at code. This one looks at **three dimensions**:

| Dimension | What it examines | Example finding |
|-----------|-----------------|-----------------|
| **Code** | Architecture, duplication, God Files, layer violations | "`useApi.ts` is 2218 lines with 48 hooks — split by domain" |
| **UI/UX** | Task flow, feedback, information overload, accessibility | "Users click a button and nothing visible happens — feedback goes to a hidden log panel" |
| **Product** | Who you serve, what to cut, what to build first, what not to build | "You have 12 config options users don't understand — the system should decide" |

Every recommendation cites a specific book with **"Author says: X. So we: Y."** reasoning — standing on the shoulders of Cagan, Norman, Krug, Uncle Bob, and 8 others.

## Stage-Aware

The skill adapts to your project's stage. Before any analysis, it asks 3 everyday-language questions (no jargon):

```
Q1: "Your project right now — which sounds closest?"
    A. Still mostly in my head
    B. Built something, but not complete yet
    C. Works end-to-end, but something feels off
    D. People are actually using it

Q2: "What's bugging you the most?"
Q3: "What do you want to walk away with?"
```

Then it adjusts:

| Stage | Analysis focus |
|-------|---------------|
| **Idea** | User, problem, value proposition, minimum experiment |
| **First Version** | Core loop, first-time experience, what to cut, build order |
| **Early Usage** | Experience quality, error recovery, maintenance debt |
| **Steady Iteration** | Architecture debt, design system, automation, metrics |

Same 5 output files every time, but the **depth shifts** to what matters at your stage.

## Analysis Modes

Two decisions shape every analysis: **how wide** (mode) and **what stage** (calibration). Together they determine what gets read, what gets written, and how deep each audit goes.

### First time analyzing this project?

| Mode | When to use | What it reads | What it writes |
|------|------------|--------------|---------------|
| **Full analysis** (default) | You want the complete picture — code, UX, and product | Reads everything that matters. No shortcuts. | 5 docs: 3 audits + task list + handoff |
| **Quick scan** | You want headlines, not a deep dive — 10 minutes | Skims structure, deep-reads only 3-5 biggest files | 5 short docs: top 5 issues per dimension |
| **Just product** | "Am I building the right thing? For the right person?" | Reads project overview + scope evidence only | Product audit + task list + handoff |
| **Just UX** | "Why does the experience feel off?" | Reads pages, components, CSS | UX audit + task list + handoff |
| **Just code** | "Why is this codebase getting harder to change?" | Reads architecture layers, services, stores | Code audit + task list + handoff |

### Already analyzed before?

| Mode | When to use | What it reads | What it writes |
|------|------------|--------------|---------------|
| **Update existing** | Code changed since last analysis, want an incremental refresh | Reads old analysis + git diff + changed files only | Updates existing docs, marks fixes as resolved |

Just say it naturally:

```
"analyze my project"           → full
"quick scan"                   → quick
"just look at the product side" → just product
"UX audit"                     → just UX
"code review"                  → just code
"update the analysis"          → update existing
```

## Output

5 documents in `docs/analysis/`:

```
docs/analysis/
  code-quality-audit.md      Code architecture + specific line-number evidence
  uiux-audit.md              5-layer UX model (task/info/interaction/visual/verification)
  product-audit.md           7-layer diagnosis + product definition ("constitution")
  execution-backlog.md       Unified task table with priority, cost, dependencies
  agent-handoff.md           300-word brief so the next agent can start immediately
```

Every document follows the same three-part structure:

```
Part 1: Problem Summary Table (scannable)
Part 2: Actionable TODOs (with acceptance criteria)
Part 3: Evidence Details (file:line + code snippet + book citation)
```

## The Book Stack

12 books, each providing a specific framework:

| Book | What it's used for |
|------|-------------------|
| *Clean Architecture* (Uncle Bob) | Dependency Rule, SRP, DIP — code structure |
| *Don't Make Me Think* (Krug) | Self-evident pages, reduce cognitive load |
| *The Design of Everyday Things* (Norman) | Feedback, constraints, error recovery |
| *Refactoring UI* (Wathan & Schoger) | Visual hierarchy, font/color convergence |
| *INSPIRED* (Cagan) | Product discovery, four risks, Output Trap |
| *The Mom Test* (Fitzpatrick) | Ask behavior not opinions, pain archaeology |
| *Lean Startup* (Ries) | MVP, Build-Measure-Learn, validate assumptions |
| *Lean Analytics* (Croll) | One Metric That Matters, growth stages |
| *Company of One* (Jarvis) | Maintenance debt, "clearer or more bloated?" |
| *About Face* (Cooper) | Progressive disclosure, mental models |
| *Rocket Surgery Made Easy* (Krug) | Low-cost usability testing |
| *Continuous Discovery Habits* (Torres) | Opportunity Solution Trees, weekly touchpoints |

## Installation

### Via Skills CLI (Recommended)

```bash
npx skills add holazhang/product-analysis
```

Then invoke with `/product-analysis` in Claude Code.

### Manual Installation

```bash
git clone https://github.com/holazhang/product-analysis.git ~/.claude/skills/product-analysis
```

Or just copy `SKILL.md` to `~/.claude/skills/product-analysis/SKILL.md`.

### Update

```bash
cd ~/.claude/skills/product-analysis && git pull
```

### Cross-Platform

This skill is a single `SKILL.md` file with no dependencies. No tool-specific APIs are hardcoded — it automatically adapts to whatever questioning mechanism your agent supports.

| Agent | Install path | How it asks questions |
|-------|-------------|---------------------|
| **Claude Code** | `~/.claude/skills/product-analysis/` | Native `AskUserQuestion` UI |
| **Cursor** | `~/.cursor/skills/product-analysis/` | Chat-based Q&A |
| **Windsurf** | `~/.agents/skills/product-analysis/` | Chat-based Q&A |
| **Trae** | `~/.agents/skills/product-analysis/` | Chat-based Q&A |
| **GitHub Copilot** | `~/.copilot/skills/product-analysis/` | Chat-based Q&A |
| **Codex CLI** | `~/.agents/skills/product-analysis/` | Chat-based Q&A |

## Usage

### Analyze a project

```
/product-analysis
```

The skill will ask 3 questions, determine your stage, then run the full analysis.

### Skip the questions

If you already know your stage:

```
/product-analysis

> "We have paying users, audit our codebase and UX"
```

The skill detects the stage from context and skips calibration.

### Re-run on a previously analyzed project

If `docs/analysis/` already exists, the skill will offer to update rather than recreate.

## How It's Different

| Feature | Architecture Blueprint | Data Analysis | Code Review | **Product Analysis** |
|---------|----------------------|---------------|-------------|---------------------|
| Code quality | Yes | No | Yes | **Yes** |
| UI/UX audit | No | No | No | **Yes** |
| Product strategy | No | No | No | **Yes** |
| Book-cited reasoning | No | No | No | **Yes** |
| Stage-aware | No | No | No | **Yes** |
| Execution backlog | No | No | No | **Yes** |
| Agent handoff doc | No | No | No | **Yes** |
| Asks before analyzing | No | No | No | **Yes** |
| Analysis modes | No | No | No | **Yes** (6 modes: full / quick / product / UX / code / update) |
| Large repo triage protocol | No | No | No | **Yes** |

Most analysis skills examine **one dimension**. This one examines **three** and ties them together into a single prioritized backlog.

## Philosophy

This skill was born from three beliefs:

1. **Analysis without action is a book report.** Every finding must end with a specific, executable task — file paths, acceptance criteria, estimated cost. Not "improve the UX".

2. **Context determines prescription.** Telling a pre-MVP founder to fix their CSS architecture is malpractice. Telling a scaling company to "find product-market fit" is insulting. The analysis must match the stage.

3. **Stand on shoulders, not on vibes.** "The button should be bigger" is an opinion. "**Norman says** feedback must be immediate and at the point of action, **so we** replace the hidden log panel with inline toast notifications" is a recommendation backed by 40 years of design research.

## Example Output

A real analysis of a 45,000-line AI animation platform produced:

- **18 code issues** (4 P0, 8 P1, 6 P2) across 6 areas
- **19 UX issues** across 5 layers with line-number evidence
- **Product definition** with explicit "I am / I am not / I serve / I don't serve" statements
- **26-task execution backlog** with dependency graph and 4-phase plan
- **Agent handoff** brief that let a new agent start Phase 0 in under 30 seconds

## Architecture

Single file, no dependencies:

```
SKILL.md (~340 lines)
  ├─ Cross-Platform Compatibility (adapts to any agent's Q&A method)
  ├─ Analysis Modes (full / quick / product-only / ux-only / code-only / refresh)
  ├─ Phase 0: Stage Calibration (<HARD-GATE>)
  │    └─ 3 questions → stage detection → calibration summary
  ├─ Repo Triage Protocol
  │    ├─ Step 1: Orientation (README → package.json → dir structure)
  │    ├─ Step 2: Route Mapping (endpoints → entry points → state)
  │    └─ Step 3: Hot File Deep Dives (mode-dependent file count limits)
  ├─ Phase 1-5: Stage-aware analysis with emphasis matrix
  ├─ Writing Rules (citation format, evidence format, priorities)
  └─ Output formats (backlog table, handoff template)
```

No scripts. No data files. No tool-specific API calls. Works anywhere.

## Credits

Created with Claude Code.

Methodology synthesized from 12 books on software architecture, product management, UX design, and lean entrepreneurship.

## License

MIT — Use it, modify it, share it, adapt it for your own methodology.

# Multi-Agent Architecture and Engineering System

A public reference for the multi-provider coding architecture and agent orchestration system I use to build, verify, and ship production software. It documents the skillset organization, multi-model coordination, quota governance policies, anti-overwrite UI safeguards, and deterministic release pipelines.

The live workstation configuration and restore bundle stay in a separate private repository. This public repository contains sanitized architecture documentation and reference verification scripts.

```text
                              +---------------------------------------+
                              |         User Task Intake & Scope      |
                              +---------------------------------------+
                                                  |
                                                  v
                              +---------------------------------------+
                              |        Workstation Coordinator        |
                              |   (Task-Bounded Threads & Worktrees)  |
                              +---------------------------------------+
                                     /            |            \
                                    /             |             \
                                   v              v              v
+------------------------------------+  +--------------------+  +------------------------------------+
|       Worker Pool (Balanced)       |  |  Standard Coding   |  |  Architecture (When Enabled) &     |
| Routine Code, Low Review & Cron    |  |   Model Pool       |  |   1-Slot Free Background Tier      |
+------------------------------------+  +--------------------+  +------------------------------------+
                                   \              |              /
                                    \             v             /
                                     +-------------------------+
                                     |  Frontier Review Pool   |
                                     | (Dedicated Review-Only  |
                                     |       Accounts)         |
                                     +-------------------------+
                                                  |
                                                  v
                              +---------------------------------------+
                              |    Deterministic Pre-Flight Gate      |
                              |   (test, lint, typecheck, build)      |
                              +---------------------------------------+
                                                  |
                                                  v
                              +---------------------------------------+
                              |      Blind Independent Review         |
                              |   (Max 2 Rounds, Early Exit)          |
                              +---------------------------------------+
                                                  |
                                                  v
                              +---------------------------------------+
                              |    Verifiable Release Receipt         |
                              |     (Frozen Git Commit Parity)        |
                              +---------------------------------------+
```

## System Pillars

### 1. [The Skillset Architecture](docs/skillset-architecture.md)
The system operates on **183** pinned modular engineering skills across 7 domain directories, with **52** core discoverable skills projected into provider startup catalogs and **131** on-demand reference skills. Modeled startup stays around `37.8–38.9 KB` (`~9.4K–9.7K` tokens) against a `60 KB` budget across every connected provider.

- **Frontend & Design Systems:** Design token parity, 4-state interactive previews (Loading, Populated, Empty, Error), Title Case in authored UI and headings (sentence case for body copy), color-blind-safe status cues, and shared HTML report kits rather than ad-hoc shells.
- **Anti-Overwrite UI Governance:** Before editing UI, styles, or copy, agents inspect recent Git history (`git log -n 5 -p -- <file>`), design preferences, and the product decision log. Visual and copy changes require paired before-and-after headless browser screenshots and explicit user sign-off.
- **Backend Architecture & Data Governance:** Strict decimal arithmetic for financial metrics and monetary values, presentation separation, and upstream data source masking.
- **Database & Cloud Infrastructure:** Schema contracts, optimistic concurrency control, edge runtimes (workers, durable state, queues), and query optimization.
- **Testing & Headless Verification:** Enforced headless browser runner without focus-stealing windows, deterministic unit/integration test suites, and regression checks that lock approved behavior.

### 2. [Multi-Provider Orchestration](docs/multi-provider-orchestration.md)
A workstation coordinator routes tasks across providers based on capability, cost class, and strict account boundaries:

- **Task-Bounded Thread Lifecycles:** Threads retire at milestone boundaries to prevent long-lived compaction loops and oversized context resends.
- **Role-Based Provider Matrix:**
  - **Routine Worker Pool:** Quota-balanced accounts handling routine implementation, lower-tier reviews, and active background automations.
  - **Dedicated Frontier Review Pool:** Separate review-only accounts reserved exclusively for independent high-risk reviews — never ordinary implementation, planning, research, or spillover.
  - **Standard Coding Pool:** General code generation, refactoring, and scoped engineering under quota-aware routing (constrained personal tier preserved from background automations).
  - **Architecture Pool:** Optional deep-reasoning tier for system-level planning and complex debugging when enabled.
  - **Public Free Fallback Pool:** Rate-tolerant background work, capped at **1 active run total** across all projects and threads, using each model's highest supported reasoning option.
  - **Optional Custom Endpoints:** OpenAI-compatible inference gateways integrate via dedicated launchers reading API keys strictly from user environment variables — never committed files.
- **Live Operations & Hygiene:**
  - **Hook-Enforced Runtime Discipline:** Active-thread messages require explicit mid-turn steering mode; multi-step work maintains a live native task list; completion checks ban unrequested one-off log dumps and markdown walkthrough sprawl in favor of concise chat summaries and rolling canonical records.
  - **Daily Health & Maintenance:** A scheduled non-model health job validates rule lint, skill pin hashes, outcome trends, provider wiring, and disk hygiene (pruning stale loose logs and idle caches) while syncing the separate private restore repo.

### 3. [Review and Release Pipeline](docs/review-and-release-pipeline.md)
All changes that produce deliverables pass through a formal verification pipeline:

- **Deterministic Pre-Flight Gate:** Local automated checks (`test`, `lint`, `typecheck`, `build`) must pass before a model reviewer is dispatched.
- **Blast-Radius Risk Tiers:**
  - **Low (Fast Path):** `<= 50` lines AND `<= 2` files, no High-risk category — one owner, scoped deterministic checks, zero independent review rounds.
  - **Medium:** Ordinary multi-file features up to 500 lines — targeted tests and 1 independent review (or authorized frontier self-verification).
  - **High:** Auth, credentials, payments, migrations, CI, security, financial math, or `> 500` lines (`> 1,000` must split) — full pipeline and 1–2 serial blind frontier review rounds.
- **Routine Documentation Override:** Routine edits to agent rules, workflows, templates, and docs use owner-verified scoped checks unless the user explicitly asks for a reviewer.
- **Reconciliation Ledger & Cap:** Every finding is fixed or refuted with evidence, capped at 2 rounds with immediate early exit on a clean Round 1.
- **Release Receipt:** Generates a verifiable release receipt (`release.json`) bound to the exact commit SHA before merging.

## Visual Flowchart

Open [the architecture diagram](architecture.mmd) to view the complete Mermaid flowchart detailing task intake, orchestration, verification, review, and release.

## Running the Release Checker & Usage Floor

The repository includes two runnable tools:
- **Release Checker** (`scripts/check_release.py`): validates release candidate commits against task scope and reviewer approvals.
- **Usage Floor** ([`usage-floor/`](usage-floor/README.md)): MIT-licensed quota supervisor that keeps a reserve on each AI subscription plan, parks agents before exhaustion, and resumes them after window reset.

```bash
# Verify release candidate against receipt
python scripts/check_release.py PATH_TO_WORKTREE PATH_TO_RECEIPT

# Run release checker tests
python -m unittest discover -s tests

# Install and test Usage Floor (included in this repo)
pip install -e ./usage-floor
pytest usage-floor/tests
```

## Repository Structure

```text
├── architecture.mmd                  # Full Mermaid architectural flowchart
├── README.md                         # Architecture overview and system pillars
├── docs/
│   ├── skillset-architecture.md      # 183-skill library (52 core / 131 on-demand) and dynamic routing
│   ├── multi-provider-orchestration.md # Role-based routing, quotas, and live ops
│   └── review-and-release-pipeline.md  # Pre-flight gates, risk tiers, UI sign-off, and 2-round cap
├── examples/
│   └── release.json                  # Sample verifiable release receipt
├── scripts/
│   └── check_release.py              # Reference release boundary verification script
├── tests/
│   └── test_check_release.py         # Unit tests for the release verification script
└── usage-floor/                      # Quota reserve supervisor package (src/, tests/, README)
```

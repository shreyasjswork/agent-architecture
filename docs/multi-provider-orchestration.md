# Multi-Provider Orchestration

This document outlines the orchestration framework, role-based provider allocation model, live operations discipline, and sustainable token governance across the engineering workstation.

## The Orchestration Layer

A workstation coordinator manages workspace environments, tool execution brokers, and agent thread lifecycles across multiple AI providers.

### 1. Task-Bounded Thread Lifecycle
- **The Problem:** Long-lived threads accumulate tool outputs, command results, and code diffs. Context grows toward 350K–450K tokens and repeatedly compacts only to rebuild, burning rolling 5-hour quotas on every turn.
- **The Solution:** Bound thread lifetimes to discrete tasks or milestones. Record a concise handoff and start a fresh thread for the next milestone so turns start lean (15K–30K tokens) instead of dragging hundreds of thousands of tokens of history.

### 2. Worktree Isolation
Independent tasks run in isolated Git worktrees on dedicated feature branches without mutating the primary working tree or colliding with concurrent work.

### 3. Asynchronous Queuing and Explicit Mid-Turn Steering
- Non-blocking execution lets completed child outputs and background notifications queue without polling loops.
- Messages directed at an **active** run must explicitly use mid-turn steering mode (enforced by hook); automatic delivery is restricted to idle targets and queueing to deliberately deferred work. Unexpectedly queued reports are promoted into the active run rather than duplicated.

### 4. Live Task List Tracking
Multi-step runs keep the native plan/to-do list updated with short Title Case labels before the first substantive action, on every state transition, and at least every 10 minutes during long work (hook-enforced). Before handoff, items reconcile against verified results; unfinished work stays open.

## Role-Based Provider Allocation Matrix

Unpinned work is resolved dynamically from the live provider catalog via an account-balancing router and coordinated by role, capability, and strict account boundaries:

| Pool Role | Model Tier | Purpose and Account Boundary |
| :--- | :--- | :--- |
| **Routine Worker Pool** | Mid-tier workhorse | Routine engineering, implementation, lower-tier reviews, and active background automations, balanced across dedicated worker accounts. |
| **Dedicated Frontier Review Pool** | Frontier reviewer | **Independent reviews exclusively.** Separate review-only accounts — never assigned to ordinary implementation, planning, research, retries, or worker spillover. |
| **Standard Coding Pool** | General coding & refactoring | Standard code generation, refactoring, and scoped engineering. Quota-constrained personal tier is kept clear of routine background automations. |
| **Architecture Pool** | Deep reasoning (optional) | System-level architectural planning and complex debugging when enabled (kept disabled when relying on active pools). |
| **Public Free Fallback Pool** | Catalog free-tier models | Rate-tolerant exploratory and background tasks. **Strictly 1 active run total** across all projects and threads, explicitly passing the model's highest supported reasoning option. |
| **Optional Custom Endpoints** | OpenAI-compatible gateways | Dedicated launcher loads API keys from user environment variables (never written to config files or committed). |

## Sustainable Token and Quota Governance

### 1. Bounded Orchestrator Concurrency (Max 1 to 2 Active Tasks)
Running many orchestrators simultaneously causes cascading fan-out, HTTP 429 rate-limit lockouts on shared quota pools, machine thrashing, and merge churn. Active orchestrators are capped at **1 to 2 simultaneous threads**; extra tasks wait in the request ledger.

### 2. Reasoning Effort Tiering and Minimum Floors
- Select effort by task complexity, honoring each model family's minimum floor before task tier:
  - **Lightweight worker models:** highest supported effort floor (`xhigh` or equivalent) for reliable scoped output.
  - **Balanced coding models:** `medium` minimum effort.
  - **Routine worker pool:** `medium` for scoped edits, `high` for complex work, reviews, and automations, `xhigh` for exceptional cases.
  - **Frontier reviewers:** `high` to `xhigh`.
  - **Free fallback models:** highest supported reasoning option in the live catalog.
- Read-only quota checks govern gating; agents never reset quotas or redeem credits. The bundled [`usage-floor/`](../usage-floor/README.md) supervisor is the single quota gate enforcing account reserves, parking active runs during grace windows, and resuming them at reset.

### 3. Reviewer Roster Tiering and Early Exit
- **Low Risk (Fast Path):** Scoped deterministic checks and author audit; zero LLM review rounds.
- **Medium Risk:** One independent review (or authorized frontier self-verification).
- **High Risk:** One or two serial blind frontier review rounds; Round 2 starts fresh on the post-Fix-1 candidate.
- **Strict Early Exit:** A clean Round 1 ends review immediately.

### 4. Deterministic Pre-Flight Gate
Local automated checks (`test`, `lint`, `typecheck`, `build`) must pass before any LLM reviewer is dispatched. Failing checks block review dispatch until fixed locally.

### 5. Lean Review Briefs and Minimal Logging
- Child workers and reviewers receive only `git diff --stat`, the scoped diff, target paths, and explicit acceptance criteria — never whole transcripts or policy dumps.
- One-off cleanup logs, per-run log/JSON summaries, and unrequested markdown walkthrough files are banned; outcomes stay in chat and rolling canonical records (health status, decision log, product decision log).

### 6. Preserve Active Runs and Thread Continuity
- Never spawn a replacement agent to retry a failed assignment; switch model in place (within authorized account boundaries) and resume only unfinished work.
- Never write provider configuration updates while turns are active in that provider.

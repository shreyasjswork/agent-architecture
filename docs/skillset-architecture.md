# Skillset Architecture

This document describes the organization, discovery mechanism, and execution lifecycle of the modular agent skillset library.

## Overview

The canonical library holds **183** pinned modular engineering skills across **7** domain directories, with **52** core discoverable skills projected into provider startup catalogs and **131** on-demand reference skills. Skills load dynamically when a task calls for them rather than inflating always-loaded system prompts.

Modeled startup instructions stay at approximately `37.8–38.9 KB` (`~9.4K–9.7K` tokens) against a `60 KB` budget across every connected provider.

```text
skills/
├── ai-agents/            # Agent workflows, skills vetting, and orchestration
├── backend/              # API patterns, data governance, and backend services
├── cloud-devops/         # Containers, edge runtimes, and infrastructure
├── frontend/             # Design systems, UI craft, motion, and responsive layouts
├── security/             # Security audits, static analysis, and dependency checks
├── testing-qa/           # Headless browser testing, regression checks, and debugging
└── workflows/            # Cross-provider procedures (plan, design, review, release)
```

## Domain Specialization

### 1. Frontend Engineering and Design Systems
- **Design Token Parity:** Maps visual values to semantic theme variables and design tokens rather than arbitrary literals.
- **4-State Interactive Previews:** Dynamic UI previews expose Loading, Populated, Empty, and Error states through an opt-in local preview toggle.
- **Typography & Casing Discipline:** Authored UI headings, navigation, labels, buttons, tooltips, and status text use Title Case directly (never faked with CSS); body copy and chat use sentence case.
- **Accessibility & Visual Continuity:** Color-blind-safe status cues (shape, icon, or break alongside color), square single-edge borders, keyboard navigation, and reduced-motion verification.
- **Shared Report Kits:** Editorial reports, product review hubs, and pre-tracker issue drafts render from approved shared templates rather than ad-hoc HTML shells; designer-facing issue drafts omit raw developer specs unless attributed as unverified notes.

### 2. Backend Architecture and Data Governance
- **High-Precision Calculations:** Decimal math is mandatory for monetary values and financial metrics; floating point arithmetic is forbidden for calculations.
- **Presentation Separation:** Aggregation, filtering, and transformations live in backend services; frontend stays strictly a presentation layer.
- **Upstream Data Masking:** Backend proxies strip upstream provider headers, internal identifiers, and third-party metadata before delivering payloads.

### 3. Database Engineering and Cloud Workflows
- **Schema Contracts & Concurrency:** Version-controlled migrations with rollback paths, optimistic concurrency control, partial indexes, and `EXPLAIN`-verified queries.
- **Asynchronous Pipelines:** Serverless workers, durable state, and queues with explicit retry policies, backpressure, and dead-letter handling.

### 4. Quality Assurance and Headless Browser Verification
- **Enforced Headless Automation:** Browser verification runs through an enforced headless browser runner without visible windows or focus stealing.
- **Prior-Intent Regression Locks:** Automated checks guard user-approved layouts and behaviors across refactors and merges.
- **Zero-Sprawl Reporting:** Verification outcomes stay in chat and rolling canonical records; one-off cleanup logs and unrequested markdown walkthrough files are disallowed.

## Dynamic Discovery and Routing

To keep startup context compact, skills follow a two-tier projection model:

1. **Core Discoverable Skills (52 Core):**
   - High-frequency skills indexed in a curated allowlist across 14 functional groups (workflow adapters, design craft, motion, design-to-code, frontend, architecture, backend, testing, review/quality, security, delivery, product workflows, response modes, and meta).
   - Descriptions include explicit trigger cues ("Use when...", "Activate for...") so models select the right skill from natural-language requests.
   - Provider discovery folders are links or thin adapters pointing to the single canonical library — never duplicate copies.

2. **On-Demand Reference Skills (131 Specialized):**
   - Deep procedural skills (such as specialized migrations, security sweeps, or platform integrations) loaded dynamically only when a workflow phase calls for them.

## Skill Frontmatter Contract and Integrity Verification

Each skill maintains a standardized `SKILL.md` document with YAML frontmatter:

```yaml
---
name: frontend-design
description: "Use when creating, modifying, or reviewing user-facing UI components. Enforces design token parity, 4-state component architecture, and responsive layouts."
---
```

Two deterministic checks guard library integrity:
- **Rules Linter:** Validates skill-name/folder parity, description trigger cues, duplicate sentences, referenced skill existence, and startup context budgets (`0` errors required).
- **Content Pin Verifier:** Verifies SHA-256 content pins for all **183** skills (`drift 0`) so unreviewed changes trigger a security re-scan before pins are updated.

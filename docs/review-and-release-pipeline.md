# Review and Release Pipeline

This document details the quality assurance, anti-overwrite UI safeguards, independent code review, and release verification pipeline that governs production changes.

## Core Principles

1. **Blast Radius Sets the Bar:** Risk category is evaluated first; size can only raise a tier, never lower it.
2. **Deterministic Checks Before Models:** Tests, lint, type checks, and builds gate changes before any model reviewer runs.
3. **Prior Intent Before Edits:** Approved UI, layout, and copy rules must be checked before editing and preserved across refactors and merges.
4. **Independent Discovery:** Initial code review is conducted blind against the frozen commit diff and requirements.
5. **Finite Review Budget:** Clean first rounds exit immediately; review caps at 2 rounds.
6. **Verifiable Audit Receipts:** Code merges with a verifiable release receipt bound to the frozen commit hash.

## 1. Blast-Radius Risk Tiers

| Risk Tier | Qualifying Criteria | Execution and Review Rules |
| :--- | :--- | :--- |
| **Low (Fast Path)** | Non-critical fixes, UI/copy, or single endpoint edits; **`<= 50` lines AND `<= 2` files**, no High-risk category. | One owner, scoped deterministic checks, zero independent review rounds. Rendered check if visible. |
| **Medium** | Ordinary product features, shared components, API consumers; `> 50` lines or `> 2` files (up to 500 lines). | Targeted tests and 1 independent review (or authorized frontier self-verification). |
| **High** | Auth, credentials, payments, schema migrations, CI, security, financial math, disclosure copy, cross-service contracts, or `> 500` lines (`> 1,000` must split). | Full pipeline, full regression suites, and 1–2 serial blind frontier review rounds. |

**Routine Documentation Override:** Changes to agent rules, workflows, templates, decision logs, or documentation use owner-run scoped checks; a reviewer subagent runs only when explicitly requested.

**Design Review Timing:** For UI and design work, formal review starts only after the user confirms iteration is complete and asks to prepare for freezing.

## 2. Prior-Intent and Anti-Overwrite UI Gate

To prevent refactors, merges, or symptom patches from silently reverting intentional user-approved design decisions:

1. **Inspect Prior Intent First:** Before editing UI, styles, spacing, responsive CSS, or authored copy, inspect `git log -n 5 -p -- <file>`, design preferences, and the product decision log. Capture baseline screenshots before editing.
2. **Separate Visual Changes:** Never bundle unapproved visual, layout, or copy edits into non-visual, data, or refactor PRs. If a fix conflicts with an approved layout or rule, surface the trade-off and ask first.
3. **Lock Approved Behavior in Tests:** During refactors, unification, and merges, audit changed or removed CSS rules and assertions against prior decisions so integration commits cannot lock in regressed defaults.
4. **Paired Browser Evidence & Sign-Off:** Every visual, spacing, layout, or copy change requires paired before-and-after headless browser screenshots using identical data, states, and affected desktop/mobile viewports, plus explicit user sign-off before publication or merge.
5. **UI Craft Rules:**
   - **Title Case:** Authored UI headings, navigation, labels, buttons, tooltips, validation, and status messages use Title Case (never faked via CSS); body copy and chat stay sentence case.
   - **4-State Interactive Previews:** Verify Loading, Populated, Empty, and Error via an opt-in local preview toggle (kept out of production).
   - **Color-Blind Status Cues:** Never encode status solely by color; pair with a distinct shape, icon, or break.
   - **Single-Edge Borders & Rounded Corners:** Keep single-edge borders square; when rounding a container that had a side accent border, remove that side border and use primary text color (or a full outline/fill).

## 3. The Deterministic Pre-Flight Gate

Before any review task is spawned:
1. Run local automated verification: unit/integration tests, linter and style checks, static type checking, and incremental build.
2. If any deterministic check fails, review dispatch aborts immediately until fixed locally.

### Commit Identity and Attribution

Repositories enroll in a local Git identity guard before commits. Pre-commit checks validate effective author and committer (including environment overrides) and reject AI co-author trailers or generated-by credits while preserving human credits.

### Test Evidence

For regressions, prove the correct behavior passes and a broken implementation fails at the intended assertion. Derive expected values from requirements or independent fixtures. For browser flows, exercise the real action and verify its rendered/persisted outcome. High-risk code uses scoped mutation checks where configured.

## 4. Blind Independent Review and Reconciliation

1. **Freeze the Candidate:** Commit on the feature branch for a stable SHA.
2. **Lean Brief Dispatch:** Send only the frozen Git range, `git diff --stat`, scoped diff, specialist lens, and acceptance criteria. Reviewers note that zero findings (`No blocking issues`) is a valid verdict.
3. **Reconciliation Ledger:** Every finding is **Accepted** (fixed and re-tested), **Rejected with Evidence**, or marked **Pre-existing** (documented, non-blocking if out of scope).
4. **Early Exit & Round 2 Cap:** Clean Round 1 exits immediately. A required Round 2 runs fresh with zero context from Round 1 against the post-Fix-1 candidate. Disagreements after Round 2 escalate to a human engineer.

## 5. Release Boundary and Receipt Verification

1. Record the candidate commit SHA, author/reviewer identities, and check outcomes in `release.json`.
2. Run `scripts/check_release.py` to confirm scope containment, no leaked files/secrets, and reviewer approval matching the exact commit SHA.
3. Merge, verify remote parity, deliver a concise executive summary in chat (no one-off log files or unrequested markdown reports), and retire the task-bounded thread.

## 6. Rebase Review Inheritance (Zero-Token Rebasing)

1. **Clean Rebase (`git range-diff` Empty):** Mathematically identical changes require zero model review; pass local tests and release.
2. **Disjoint Files:** If upstream commits touched completely disjoint files, local tests confirm integration with zero model tokens.
3. **Conflict-Only Delta Review:** Review only the isolated conflict-resolution delta with a lean brief rather than re-reviewing the entire PR.

## 7. Daily Health and Maintenance Loop

A scheduled non-model health job runs daily checks covering rule lint, skill pin verification, outcome trends, provider wiring, storage janitor pruning (idle caches and loose logs older than 7 days), and the separate private workstation backup. Periodic architecture review audits changed conversation deltas read-only, tracks verified escaped defects and confirmed repeats, and applies scoped rule improvements without editing product repositories or launching test agents.

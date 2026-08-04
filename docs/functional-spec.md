# Plumbline — Functional Specification & Roadmap

**Date:** 2026-07-30
**Companion docs:** `plumbline-plan.md` (strategy), `routing-algorithms/routing-algorithms.md` (routing algorithms), `design-plan.md` (technical design), `competitive-advantages.md` (market positioning)

This document is the requirements source of truth and implementation sequencer. Each functional requirement (FR) carries a priority:

| Priority | Meaning |
|---|---|
| **NOW** | Milestone 1–2: local enforcement + deterministic server. Roughly plan Phases 1–2. |
| **NEXT** | Milestone 3: LLM auditors, verification, routing v1. Roughly plan Phase 3 + near-term routing. |
| **LATER** | Milestone 4+: data-dependent and expansion features. Plan Phases 4–6 + upcoming routing. |

---

## 1. Actors

| Actor | Description |
|---|---|
| **Writing agent** | Coding agent (Claude Code primary; Codex/Cursor supported) on an employee machine. Minimal context; never sees standards prose. |
| **Developer** | Human employee. Sees violations + fix guidance only. |
| **Plumbline server** | Hosted FastAPI service (ECS, internal accounts). Owns standards, checks, auditors, ledger. |
| **Auditor agents** | Server-side LLM calls with routed rule contexts. |
| **Verifier agents** | Server-side LLM calls that adversarially check auditor findings before reporting. |
| **Admin (Michael)** | Full access: unscreened audit logs, prompt templates, index governance. |
| **CI** | GitHub Actions calling the REST API (deferred gate). |
| **Client org** | Consulting engagement target (later): adopts At Dawn corpus or has own corpus formalized. |

---

## 2. Functional requirements

### FR-1 Writer context (golden rules)

| ID | Requirement | Priority |
|---|---|---|
| FR-1.1 | Golden rules cheat sheet (~3KB, ~7 rules, positively framed, one example each) inlined in each product repo's `AGENTS.md` (cross-tool; `CLAUDE.md` references it) | **NOW** |
| FR-1.2 | `.standards/` symlink removed from all product repos; `adopt.sh` retired | **NOW** |
| FR-1.3 | Golden rules are a versioned artifact of the Plumbline repo, copied (not linked) into product repos | **NOW** |
| FR-1.4 | Golden rules revision cycle driven by measured effectiveness scores | **LATER** (needs FR-8 data) |

### FR-2 Local hooks

| ID | Requirement | Priority |
|---|---|---|
| FR-2.1 | PostToolUse format dispatch: route file edits to formatter by extension (ruff, biome, terraform fmt); extensible via dictionary | **NOW** |
| FR-2.2 | Commit gate: intercept `git commit`, send staged files to Plumbline API, block on critical violations, max 2 iterations then allow + flag | **NOW** (tests-only mode until server exists; upgraded per milestone) |
| FR-2.3 | Commit gate implemented as a **plain git pre-commit hook** (fires for any tool or human); Claude Code PreToolUse hook additionally surfaces the deviation report into agent context for self-fix | **NOW** |
| FR-2.4 | `/audit` on-demand slash command for mid-session checks | **NOW** |
| FR-2.5 | Hook distribution via managed settings / repo bootstrap so per-repo config can't silently drift | **NEXT** |

### FR-3 Deterministic validation

| ID | Requirement | Priority |
|---|---|---|
| FR-3.1 | `validate_code` engine: AST/regex/HCL checks with per-check fixture pairs (violating + compliant) | **NOW** |
| FR-3.2 | Check set 2a (PY-001, PY-002, DB-001, API-001, SEC-001), then 2b, then 2c per plan §Phase 2 | **NOW** |
| FR-3.3 | Response in `{data, meta, error}` envelope; violations carry check_id, severity, file, line, description, fix — never rule prose | **NOW** |
| FR-3.4 | Promotion pipeline: cluster confirmed LLM findings per rule; ≥90% single-signature rules become AST-check candidates; replay-validated against audit history before enforcement flag flips | **LATER** (needs FR-8 data) |
| FR-3.5 | `enforcement: toolchain` rule class: commodity-lint-covered rules indexed for coverage accounting, never executed by Plumbline; linter configs generatable from the index as an engagement deliverable | **NEXT** (index field at M2; config generation later) |
| FR-3.6 | Check-pack distribution: custom deterministic checks compiled from the index into a signed, versioned artifact executable in client CI (or the FR-11.4 container); findings post back to the ledger via CI reporter | **LATER** |

### FR-4 Guidance & checklists

| ID | Requirement | Priority |
|---|---|---|
| FR-4.1 | `get_guidance(task_type)`: curated corrective code patterns, no rule prose | **NOW** |
| FR-4.2 | `get_checklist(task_type)`: verification questions | **NOW** |
| FR-4.3 | Non-IP-sensitive guidance optionally mirrored to local path-scoped rules for latency (per-client decision) | **LATER** |

### FR-5 Rule index & routing

| ID | Requirement | Priority |
|---|---|---|
| FR-5.1 | `standards_index.json` v1: atomic rule records with tier, domain, technologies, severity, `enforcement` flag, activation patterns, `context_scope`, `audit_scope` + triggers | **NOW** (schema from day one, even before auditors exist) |
| FR-5.2 | Project technology manifests per product repo | **NOW** |
| FR-5.3 | Stage-1 activation: deterministic path→domain mapping | **NEXT** |
| FR-5.4 | Tiered composition (T1+T2+T3, graceful missing tiers) | **NEXT** |
| FR-5.5 | Budget-aware packing: severity × violation-rate × applicability scoring, packed to a per-model cap, primacy-ordered (critical first) | **NEXT** (cold-start scoring = severity only; cap is a provisional author-set constant until FR-5.6) |
| FR-5.6 | Attention budget measurement protocol per model; stored config; re-run on model upgrade | **LATER** (deferred — packing ships against a conservative provisional constant; the measured value replaces it without redesign, since the packer already treats the cap as opaque config) |
| FR-5.7 | Stage-2 content scout (small model flags additional domains + summarizes hunks) | **NEXT** (adopt only if routing harness shows recall gain) |
| FR-5.8 | Rule-level embedding retrieval (violation-exemplar vectors, metadata pre-filter, per-hunk kNN) | **LATER** |
| FR-5.9 | Per-domain applicability classifiers (shared across clients; frozen for isolated deployments) | **LATER** (needs FR-8 data) |

### FR-6 LLM auditors & verification

| ID | Requirement | Priority |
|---|---|---|
| FR-6.1 | Six auditor templates (Architecture, Secrets, Database, Language, Infrastructure, Testing): shared scaffolding + injected routed context + domain instructions extracted from anti-pattern sections | **NEXT** |
| FR-6.2 | Parallel invocation via Anthropic API; model configurable per deployment (default Sonnet-tier; Opus for premium engagements — a per-model packing cap is configured either way) | **NEXT** |
| FR-6.3 | **Verification pass**: each candidate finding adversarially checked (distinct verifier prompt: "attempt to refute against actual code behavior") before entering the deviation report; unverified findings dropped or downgraded | **NEXT** |
| FR-6.4 | `audit_code` combines deterministic + verified LLM findings into one deviation report (the structured violation list — the only artifact returned to clients); iteration tracking, cap at 2 | **NEXT** |
| FR-6.5 | Auditor prompt refinement loop from measured FP/FN rates | **LATER** (needs FR-8 data) |
| FR-6.6 | Pluggable inference backend, chosen at client purchase: `api` (server-side, provider-swappable; At Dawn-billed or client's own API key) or `session` (audit executes inside the client's own agent session on their CLI subscription — Agent Teams gate pattern; engine serves composed context and validates submitted findings via MCP). Headless CLI driving (`claude -p` etc.) is prohibited as a service backend. See design-plan §5.1 | `api`: **NEXT** · `session`: **LATER** |
| FR-6.7 | Code-context ladder for auditor prompts: hunk → enclosing scope → whole file → bidirectional symbol neighborhood (definitions **and** call sites) → precomputed repo facts; rung = max `context_scope` over packed rules; compliant exemplars injected for pattern consistency; assembly deterministic and cache-stable, never agentic exploration (design-plan §5.3) | C2–C3: **NEXT** (with FR-6.1) · C4–C5: **LATER** (adoption-gated on golden-suite gain) |
| FR-6.8 | Audit scope & triggers: every rule tagged `diff`/`repo`/`temporal` (design-plan §5.4); gate enforcement always retains the strongest diff-time projection (incl. incremental guards, e.g. no-new-clones); repo/temporal rules additionally run on a **sweep trigger** (merge-to-main or scheduled, via check pack/CI or server-side), findings entering the same ledger with `trigger=sweep`; changeset-granularity rules (spec/test-plan sync) warn at commit, block at merge | schema tags: **NOW** (with FR-5.1) · merge gate + sweep runner: **LATER** |

### FR-7 IP protection

| ID | Requirement | Priority |
|---|---|---|
| FR-7.1 | Standards repo cloned only server-side (git submodule of Plumbline repo) | **NOW** |
| FR-7.2 | **Server-side verbosity levels**, set per deployment — never a client request parameter. `terse` (rule_id, severity, file, line) · `standard` (+ description, fix) · `instructive` (+ compliant code example) · `full` (+ rule text, provenance, rationale). At Dawn internal deployments and all pre-production testing run at `full`; deployments serving a corpus the caller does not own are pinned at `instructive` or below. Level is a deployment config value, so no caller-supplied flag can raise it | **NOW** |
| FR-7.2a | Each level is a distinct pydantic response model (allowlist per level, design-plan §6.3), so an over-disclosing level is a type error rather than a filter bug; the level in force is recorded on every audit row | **NOW** |
| FR-7.3 | Fingerprint leak tests (distinctive phrase per document) run on every deployment, **parameterized per level** — levels at or below `instructive` must be fingerprint-clean; `full` is asserted unreachable in any deployment whose corpus the caller does not own | **NOW** |
| FR-7.4 | Full unscreened audit logging server-side; admin-only REST endpoint (separate key) | **NOW** |
| FR-7.5 | Adversarial prompt testing (writing agent attempts rule extraction) before each milestone gate | **NEXT** |

### FR-8 Violation ledger & feedback

| ID | Requirement | Priority |
|---|---|---|
| FR-8.1 | Ledger schema from first audit: rule_id, layer, file, commit, severity, iteration, fixed_on_retry, false_positive_flag, timestamp — **plus per-audit activation log** (which rules were in which context: the denominator) | **NOW** (logging starts at M2 even though consumers are later) |
| FR-8.2 | Human-review catch path: PR label / `/flag <rule_id>` forwarded by CI | **NEXT** |
| FR-8.3 | Violations-per-activation metrics; trailing-window rates feed packing scores | **LATER** |
| FR-8.4 | Golden-rule effectiveness scores; quarterly revision cycle | **LATER** |

### FR-9 Interfaces & portability

| ID | Requirement | Priority |
|---|---|---|
| FR-9.1 | MCP over SSE endpoint (Claude Code, Codex, Cursor, any MCP client) | **NOW** |
| FR-9.2 | REST API mirroring all tools (CI, git hooks, scripts) | **NOW** |
| FR-9.3 | Per-employee API keys via SSM; rotation per secrets-management.md; CI via OIDC | **NOW** |
| FR-9.4 | Auditor LLM provider swappable in one wrapper (`auditors/base.py`) | **NEXT** |
| FR-9.5 | CI gate as required PR check (own API, or parsing managed Code Review check runs if adopted) | **LATER** (decision gated on Phase-5 slip-through data) |

### FR-10 Testing & evaluation

| ID | Requirement | Priority |
|---|---|---|
| FR-10.1 | Deterministic check unit tests (fixture pairs) | **NOW** |
| FR-10.2 | Index consistency tests (every rule resolves; every template references valid domains; every pattern maps to a registered domain) | **NOW** |
| FR-10.3 | IP fingerprint integration tests | **NOW** |
| FR-10.4 | **Routing eval harness**: fixture diffs → expected activated rule sets; recall/precision, budget, and primacy assertions in CI; regression gate for index/scoring/budget/promotion changes | **NEXT** (skeleton at M2) |
| FR-10.5 | Auditor golden suite (2-of-3 catch threshold; run before template changes) — **stratified by scenario class** (S1 diff-local, S2 wrong-layer, S3 cross-file, S4 repo-state, S5 absence, FP fixtures) with per-class thresholds; unserved classes present as known-fails; **first run establishes the measured v1 baseline** (today's read-in-full reviewer on the same fixtures) per `migration-path.md` step 0 | **NEXT** (v1 baseline: **NOW** — it needs no Plumbline infrastructure) |
| FR-10.6 | Budget sweep protocol automated as a runnable eval | **LATER** (with FR-5.6) |
| FR-10.7 | Monthly manual full-pipeline walkthrough (5 task types) | **NEXT** |

### FR-11 Client deployment modes (consulting product)

| ID | Requirement | Priority |
|---|---|---|
| FR-11.1 | Multi-tenant server: per-client corpus namespace, manifests, ledger isolation | **LATER** |
| FR-11.2 | Author-for-client mode: At Dawn authors the client's corpus as the engagement, seeded from the At Dawn corpus/methodology; visibility (opaque vs legible) is a per-client governance choice | **LATER** |
| FR-11.3 | Convert-and-enforce mode: client's existing standards converted into Plumbline rule records (agent-drafted, consultant-reviewed); opacity optionally protects client IP from their contractors | **LATER** |
| FR-11.4 | Client-site deterministic-only container (signed, read-only) for code-can't-leave environments | **LATER** (design deferred per plan §7) |
| FR-11.5 | Corpus formalization methodology executed as the engagement playbook — the nine-stage process in `routing-algorithms/standards-conversion-methodology.md` (inventory → atomization → classification → tiering → enforcement tagging → exemplars → index sign-off → calibration → governance), hardened per engagement with its tooling ledger | **LATER** (methodology documented now; tooling built with first engagements) |

### FR-12 Agent Teams retrofit (standards v1 → v2)

At Dawn Agent Teams (`atd-agent-team`) is the primary consumer: the construction layer invokes this standards layer. Its current `.standards`/manifest/full-document mechanism is standards enforcement **v1**; these requirements retrofit it to invoke Plumbline (**v2**). See `product-overview.md` §8 for the seam-by-seam map.

| ID | Requirement | Priority |
|---|---|---|
| FR-12.1 | Builder workspace commits gated by the standard pre-commit hook (FR-2) calling `/v1/audit` | **NOW** (deterministic-only until M3) |
| FR-12.2 | Reviewer/auditor "Standards conformance" rubric rows backed by `audit_code` deviation report transcription; gate LLM retains semantic rows | **NEXT** |
| FR-12.3 | Builder per-role manifests replaced by golden rules + `get_guidance` contract in kickoff notes | **NEXT** |
| FR-12.4 | `standards-map resolve` / `.standards` symlink / `adopt.sh` retired in favor of project registration + service reachability check at kickoff | **NEXT** |
| FR-12.5 | Gate verdicts and deviation reports flow into the violation ledger; `atd-outcome` consumes deviation report evidence (one flywheel, captured once) | **NEXT** |
| FR-12.6 | Client-corpus engagements route through the same engine via FR-11.3; contractual no-external-service engagements use FR-11.4 container | **LATER** |

---

## 3. Roadmap

```mermaid
flowchart LR
    M1["M1 · Local enforcement — NOW, ~1 wk<br/>golden rules · hooks ·<br/>symlink removal · baseline"]
    M2["M2 · Deterministic server — NOW, ~2–3 wk<br/>validate_code · guidance · MCP+REST ·<br/>index & ledger schemas · IP tests"]
    M3["M3 · Auditors + verification — NEXT, ~2–4 wk<br/>routed contexts · verify pass ·<br/>measured budgets · routing harness"]
    M4["M4 · Rollout & measurement — LATER<br/>prod deploy · DawnStep ·<br/>governance · dashboards"]
    M5["M5 · Learning loop + advanced routing<br/>LATER, data-gated<br/>embeddings · promotions · classifiers"]
    M6["M6 · Client product<br/>LATER, engagement-gated<br/>multi-tenant · SaaS corpus · client-site"]
    M1 --> M2 --> M3 --> M4
    M4 --> M5
    M4 --> M6
    M2 -. "ledger accumulates from M2 —<br/>feeds M5" .-> M5
```

### Milestone 1 — Local enforcement (NOW, ~1 week)
FR-1.1–1.3, FR-2.1–2.4 (commit gate in tests-only mode)
**Exit:** CampusHQ runs with golden rules + hooks, symlink removed; baseline measurement (5 tasks) recorded.

### Milestone 2 — Deterministic server (NOW, ~2–3 weeks)
FR-3.1–3.3, FR-4.1–4.2, FR-5.1–5.2, FR-7.1–7.4, FR-8.1, FR-9.1–9.3, FR-10.1–10.3, FR-10.4 skeleton, FR-12.1 (Agent Teams builder commits through the gate, deterministic-only)
**Exit:** `plumbline-dev-ecs-api` live; commit gate calls `validate_code`; ledger recording from first audit; fingerprint tests green.
**Sequencing note:** the rule index schema (FR-5.1) and ledger (FR-8.1) land here — before any LLM auditor — because later phases consume their accumulated data.

### Milestone 3 — Auditors, verification, routing v1 (NEXT, ~2–4 weeks)
FR-5.3–5.5, FR-5.7, FR-6.1–6.4, FR-2.5, FR-7.5, FR-8.2, FR-9.4, FR-10.4–10.5, FR-10.7, FR-12.2–12.5 (Agent Teams gates, manifests, symlink retirement, ledger unification)
**Exit:** end-to-end commit → deterministic + routed auditors + verification → deviation report → fix loop, validated on 5 tasks; no leakage under adversarial testing at the deployment's configured level; provisional packing cap in config.

### Milestone 4 — Rollout & measurement (LATER, ongoing)
Prod deploy, DawnStep rollout, GOVERNANCE.md updates (plan Phase 4); metrics dashboards (plan Phase 5)

### Milestone 5 — Learning loop & advanced routing (LATER, data-gated)
FR-1.4, FR-3.4, FR-5.6, FR-5.8–5.9, FR-6.5, FR-8.3–8.4, FR-9.5 decision, FR-10.6

### Milestone 6 — Client product (LATER, engagement-gated)
FR-11.x, triggered by first external engagement

---

## 4. Non-functional requirements

| NFR | Target |
|---|---|
| Audit latency at commit | ≤ 30s p95 (deterministic-only ≤ 5s) |
| Cost per audit | < $1 cold on Opus-tier; < $0.40 cached (see competitive-advantages.md §3) |
| Auditor false-positive rate | < 5% per domain, measured |
| Standards leakage | Zero prose in any response from a deployment configured at or below `instructive` (fingerprint-tested per deploy, per level) |
| Availability | Server down ⇒ commit gate fails open with warning; golden rules + formatters still function |
| Attention budget | Per-auditor packed directive count ≤ the configured cap (provisional constant; measurement deferred to FR-5.6) |

---

## 5. Out of scope (this spec)

- Rewriting the 25 standards documents themselves (canonical, governed separately)
- Runtime/production compliance monitoring (this system is pre-merge)
- Non-code deliverable standards (docs, decks) — candidate future domain via the same tier mechanism

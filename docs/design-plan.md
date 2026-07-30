# Plumbline — Design Plan

**Date:** 2026-07-30
**Scope:** Technical design for the requirements in `functional-spec.md`. Strategy in `plumbline-plan.md`; routing algorithm detail in `routing-algorithms.md`.

---

## 1. System architecture

```mermaid
flowchart LR
    subgraph LOCAL["EMPLOYEE MACHINE"]
        WA["Writing agent<br/>Claude Code / Codex / Cursor<br/>golden rules in AGENTS.md (~3KB)"]
        GH["git pre-commit hook<br/>fires for any tool or human"]
        PTU["Claude Code PreToolUse hook<br/>surfaces deviation report into agent context"]
        FMT["PostToolUse format dispatch<br/>local only — never calls server"]
    end

    subgraph SRV["AT DAWN INFRA — plumbline-env-ecs-api, FastAPI on ECS Fargate<br/>internal AWS: 548470137722 dev / 380958218583 prod"]
        TOOLS["Tools<br/>validate_code · get_guidance<br/>get_checklist · audit_code"]
        subgraph PIPE["audit pipeline"]
            direction TB
            P1["1 · deterministic engine<br/>AST / regex / HCL"]
            P2["2 · router<br/>activate → compose → pack"]
            P3["3 · auditors<br/>parallel, Anthropic API"]
            P4["4 · verifiers<br/>adversarial refute pass"]
            P5["5 · deviation report assembly + strip"]
            P1 --> P2 --> P3 --> P4 --> P5
        end
        STD[("standards/ git submodule<br/>server-side ONLY")]
        IDX[("index/<br/>standards_index.json · manifests")]
        LED[("ledger — Postgres<br/>violations + activations")]
        LOG[("unscreened audit log<br/>CloudWatch + S3")]
        TOOLS --> PIPE
        P2 --- IDX
        P3 --- STD
        P5 --> LED
        P5 --> LOG
    end

    CI["CI — GitHub Actions<br/>OIDC role"]
    ADMIN["Admin (Michael)<br/>separate admin key"]

    WA -- "MCP / SSE" --> TOOLS
    GH -- REST --> TOOLS
    CI -- REST --> TOOLS
    ADMIN -- "REST /admin" --> LOG
```

Deployment, naming, networking, SSM paths follow existing At Dawn conventions (`{product}-{env}-*`; params under `/plumbline/{env}/...`). API keys: per-employee SSM SecureStrings; admin key separate; CI via OIDC role.

---

## 2. Repository structure

Extends plan §6; new modules marked ★.

```
at-dawn-plumbline/
├── server/
│   ├── main.py                  # FastAPI + MCP-over-SSE
│   ├── auth.py                  # employee / admin / OIDC
│   ├── admin.py                 # unscreened audit-log viewer (REST only)
│   ├── tools/                   # validate_code, get_guidance, get_checklist, audit_code
│   ├── rules/                   # deterministic checks by family (python_, database_, api_, security_, terraform_, typescript_)
│   ├── router/                ★ # activation.py (path prior + scout), compose.py (tier assembly),
│   │                            # pack.py (budget-aware packing), budgets.py (per-model config + sweep runner)
│   ├── auditors/
│   │   ├── base.py              # provider wrapper (swap point, FR-9.4)
│   │   ├── orchestrator.py      # parallel invocation, iteration cap
│   │   ├── verify.py          ★ # adversarial verification pass
│   │   └── templates/           # 6 domain templates + verifier template ★
│   ├── ledger/                ★ # models.py (violations, activations), ingest.py, metrics.py
│   ├── guidance/                # snippets.json
│   └── index/
│       ├── standards_index.json # rule records (schema §3.1)
│       └── project_manifests/
├── standards/                   # git submodule — never distributed
├── hooks/                     ★ # distributable: pre-commit (bash), format-dispatch.py, claude-code settings fragment
├── evals/                     ★ # routing_harness/ (fixture diffs + expected activations),
│                                # golden_suite/ (auditor catch-rate), budget_sweep/
└── tests/                       # unit + fixtures/{compliant,violating} + test_ip_protection.py
```

---

## 3. Data models

### 3.1 Rule record (`standards_index.json`)

```json
{
  "rule_id": "DB-TENANT-001",
  "tier": 2,
  "domain": "database",
  "technologies": ["postgresql"],
  "severity": "critical",
  "enforcement": "hybrid",            // deterministic | llm | hybrid | toolchain
                                       //   toolchain = covered by commodity lint config
                                       //   (ruff/eslint/etc.); indexed for coverage, never executed by Plumbline
  "always_load": true,                 // bypasses retrieval scoring (critical rules)
  "source": "postgresql.md#R3",       // server-side reference; NEVER serialized to clients
  "rule_text": "…",
  "violation_exemplars": ["…"],       // embedded for retrieval (LATER); authored with fixtures
  "code_examples": {"violating": "…", "compliant": "…"},
  "activation_patterns": ["db/**", "**/repositories/**"],
  "deterministic_check": "DB-001"      // present when enforcement != llm
}
```

Index consistency tests (FR-10.2) enforce referential integrity in CI.

### 3.2 Project manifest

```json
{ "project": "campushq",
  "technologies": { "language": ["python", "typescript"], "database": ["postgresql"],
                     "infrastructure": ["aws", "terraform"], "testing": ["pytest", "vitest"] } }
```

### 3.3 Violation ledger (Postgres)

```sql
CREATE TABLE audits (
  audit_id uuid PRIMARY KEY, project text, commit_sha text, trigger text,  -- commit|/audit|ci
  model_id text, created_at timestamptz
);
CREATE TABLE activations (            -- the denominator (FR-8.1)
  audit_id uuid REFERENCES audits, auditor text, rule_id text, packed_rank int
);
CREATE TABLE findings (
  finding_id uuid PRIMARY KEY, audit_id uuid REFERENCES audits,
  rule_id text, layer text,           -- deterministic|auditor|ci|human
  file text, line int, severity text, iteration int,
  verified boolean,                   -- survived the verification pass
  fixed_on_retry boolean, false_positive boolean DEFAULT false,
  created_at timestamptz
);
```

`violation_rate(rule) = findings(confirmed) / activations`, trailing window. Feeds packing (LATER) and golden-rule revision (LATER).

### 3.4 Deviation report (the client-bound response)

Per plan §C — envelope `{data, meta, error}`; violations carry `rule_id` (opaque), severity, file, line, description, fix; plus `auditors_invoked`, `pass`, `iteration`, `max_iterations`. **No `source`, no document names, no rationale.** Serializer is a strict allowlist (§6.3).

### 3.5 Budget config

```json
{ "attention_budgets": { "claude-sonnet-5": 70, "claude-opus-5": 90 },
  "measured_at": "2026-08-15", "protocol_version": 1 }
```

Values are outputs of the sweep protocol (`routing-algorithms.md` §2) — placeholders above; never shipped unmeasured.

---

## 4. Interfaces

### 4.1 MCP tools (SSE) and REST mirrors

| MCP tool | REST | Notes |
|---|---|---|
| `validate_code` | `POST /v1/validate` | deterministic only; fast path (≤5s) |
| `get_guidance` | `POST /v1/guidance` | task-type → corrective patterns |
| `get_checklist` | `POST /v1/checklist` | |
| `audit_code` | `POST /v1/audit` | full pipeline §5; used by commit hook and CI |
| — | `GET /admin/v1/audit-log/{request_id}` | admin key only; unscreened |

### 4.2 Hook contracts

- **git pre-commit** (portable, any tool/human): collect staged files → `POST /v1/audit` → exit non-zero on critical violations, print deviation report; iteration count passed via commit-attempt header; **fails open with a warning on server unreachability** (availability NFR).
- **Claude Code PreToolUse** (UX layer): detects `git commit` in Bash calls, renders the deviation report into agent context so the agent self-fixes; deterministic gate remains the git hook.
- **PostToolUse format dispatch**: local only, per plan Phase 1; never calls the server.

---

## 5. Core pipeline (audit_code)

```mermaid
flowchart TD
    A["staged files"] --> B["1 · deterministic engine<br/>run checks for rules with<br/>enforcement = deterministic or hybrid"]
    B --> C1

    subgraph R["2 · router"]
        direction TB
        C1["activate: path prior ∪ scout domains<br/>(scout is NEXT — gated on routing harness)"]
        C2["compose: T1 + T2 + T3 per auditor,<br/>filtered by manifest — graceful missing tiers"]
        C3["pack: always_load first, then score-ranked<br/>(severity × violation_rate × applicability)<br/>to budget cap, primacy-ordered;<br/>overflow → domain split"]
        C1 --> C2 --> C3
    end

    C3 --> D["3 · auditors — parallel Anthropic API calls<br/>per-call timeout; partial failure →<br/>completed domains + meta.warnings"]
    D --> E{"4 · verifier per candidate finding:<br/>attempt to refute against actual code —<br/>refuted?"}
    E -- "yes" --> E1["dropped<br/>logged verified = false"]
    E -- "no" --> F
    B -- "hybrid findings already deterministic-confirmed<br/>skip verification" --> F
    F["5 · assemble<br/>merge deterministic + verified findings;<br/>dedupe by rule_id, file, line;<br/>strip via allowlist serializer"]
    F --> G[("ledger rows:<br/>audits · activations · findings")]
    F --> H[("unscreened audit log")]
    F --> I["deviation report response"]
```

Iteration cap: server tracks attempts per (project, branch) — after 2 failing audits, allow + flag for admin review.

### 5.1 LLM invocation backends

Everything around the LLM call — routing, composition, packing, templates, parsing, verification logic, deviation report assembly, ledger writes — is deterministic code and backend-independent. Only inference is pluggable (`auditors/base.py`), and **the backend is a client purchase decision**:

| Backend | Mechanism | Billing |
|---|---|---|
| `api` | Server-side API calls (provider-swappable, FR-9.4); prompt-cached rule slices; measured budgets; parallel invocation | At Dawn-billed (hosted tier) **or** the client's own API key — chosen at purchase |
| `session` | The audit executes inside the **client's own agent session** — the Agent Teams gate pattern: a reviewer/auditor terminal the client runs on their CLI subscription calls MCP tools to fetch its composed, packed auditor context and to submit candidate findings for deterministic validation + verification | The client's existing CLI subscription |

**Headless CLI driving is vendor-policy-gated, and prohibited for Claude.** Driving `claude -p` programmatically as a service inference backend puppets a consumer subscription as an API substitute — off-limits. Other vendors' CLIs (Codex, Gemini) are neither assumed allowed nor assumed banned: a per-vendor adapter ships **only after a documented review of that vendor's terms confirms the usage**, and the review reference is recorded in the adapter. (A CLI billed against the client's own API key is economically just the `api` backend and is judged as such.) The `session` backend is different in kind regardless of vendor: the client's own interactive agent session does the auditing work (exactly as Agent Teams gate terminals already legitimately do), and Plumbline supplies context and validates output through the same public MCP contract as any other caller (decision 6.9).

`session`-backend notes: (a) composed rule context surfaces inside the client's session transcript — acceptable because the corpus at a client site is the client's own (product-overview §8); visibility beyond the session remains a per-client governance choice; (b) attention budgets are per *(backend, model)* and sweeps run through the same abstraction; (c) findings return through a submit tool and pass the same verification + allowlist serialization as `api`-backend findings; (d) ledger and activation logging are written by the engine, never trusted from the session.

### 5.2 Deterministic check placement — definition centralized, execution portable

Three classes of deterministic checking, with different relationships to Plumbline:

| Class | Examples | Defined in | Executed in | Touches Plumbline? |
|---|---|---|---|---|
| Commodity lint/format | ruff, eslint, biome, mypy, terraform fmt | The tool's public ruleset + repo config | Local hooks + client CI, as today | **Never at runtime.** Indexed as `enforcement: toolchain` for coverage accounting; the engagement may *generate* linter configs from the rule index as a consulting deliverable |
| Custom deterministic checks | tenant filters, envelope shape, client-specific AST/regex patterns | **The rule index — always.** Plumbline compiles rule records into executable checks | Server-side by default (`/v1/validate`, `/v1/audit`); *or* distributed as a **check pack** — a signed, versioned build artifact (CI step or FR-11.4 container) running in client CI before merge | **Always at definition/compile time**; execution location is a deployment choice. Client-side execution posts findings to the ledger via a CI reporter (or accumulates locally in disconnected mode) |
| LLM-judged rules | layering intent, transaction scope | The rule index | Plumbline pipeline only (`api` or `session` backend) | Always |

Rule of thumb: **if an off-the-shelf tool with a public ruleset can enforce it, it stays in the toolchain; if it is client-specific and mechanical, Plumbline is the factory and the check pack is the product; if it needs judgment, it is Plumbline pipeline only.** The single source of truth is never split: check packs and generated linter configs are build artifacts of the index, so a standard "moving" to CI is a compilation target, not a fork.

**Caching design:** auditor contexts must be byte-stable across retry iterations — packing is deterministic for a given (rule-set version, diff domains), and the standards slice is placed before the diff with a cache breakpoint after the slice, so iteration 2 reuses the cached rules prefix (cost model in `competitive-advantages.md` §3 depends on this).

---

## 6. Key design decisions

| # | Decision | Rationale |
|---|---|---|
| 6.1 | Ledger + index schemas land in M2, before auditors | Later phases (packing weights, promotion, classifiers, golden-rule revision) consume this data; every week without logging is lost training signal |
| 6.2 | Commit gate is a git hook; agent-side hooks are UX only | Model/tool-agnostic enforcement (FR-2.3); agents and humans hit the same gate |
| 6.3 | IP stripping via allowlist serializer, not blocklist filtering | A pydantic response model containing only permitted fields makes leakage a type error, not a filtering bug; fingerprint tests remain as belt-and-braces |
| 6.4 | Verification pass is a separate template + call, not an auditor instruction | Industry-validated FP control; refutation needs independence from the finder; findings deterministic-confirmed skip it (cost) |
| 6.5 | Auditor model is per-deployment config with per-model measured budgets | Sonnet-tier default for cost; Opus for premium engagements; budgets are measured, so tier swaps are config + sweep, not redesign |
| 6.6 | Scout and embeddings retrieval are adoption-gated on the routing harness | Each routing stage must demonstrate recall gain on the harness before joining the pipeline — no speculative complexity |
| 6.7 | Fail-open commit gate with warning | Server availability must not block all commits; golden rules + formatters still hold the floor; failures logged for admin |
| 6.8 | Multi-tenancy (FR-11) deferred but namespaced from the start | `project` on every table/manifest today becomes `client/project` later without migration pain |
| 6.9 | **Plumbline is a standalone service; Agent Teams is its first customer, not a privileged sibling.** Agent Teams retrofits (FR-12) exclusively through the public contracts (§4 tools, §4.2 hooks) — no private endpoints, no Agent-Teams-specific response fields, no Agent Teams concepts (roles, rubrics, verdicts) in server schemas, and no reverse dependency (the server never assumes callers have a PM/gate structure). Ledger attribution stays generic (`trigger`/caller channel, extensible values). | Preserves the standalone-product option at zero cost: any org's agents, hooks, or CI integrate exactly as Agent Teams does. If a retrofit need cannot be expressed through the public contract, that is a design-review trigger, not a case for a back channel |

---

## 7. Testing strategy (maps FR-10)

| Layer | Method | When |
|---|---|---|
| Deterministic checks | Fixture-pair unit tests | Every Plumbline-repo commit |
| Router (activate/compose/pack) | Unit tests + **routing eval harness** (recall/precision, budget, primacy) | Every change to index, scoring, budgets |
| IP protection | Fingerprint integration tests + allowlist serializer types | Every deploy |
| Auditors | Golden suite, 3 runs/case, 2-of-3 threshold | Weekly + before template changes |
| Verifiers | Seeded false-positive fixtures (verifier must refute them) | With golden suite |
| Budgets | Automated sweep protocol | Model upgrades + quarterly |
| End-to-end | Manual walkthrough, 5 task types | Milestone gates + monthly |

---

## 8. Open design questions

1. Scout model and cost target — decide after harness baseline (adopt only on measured recall gain)
2. Exemplar authoring: agent-drafted from anti-pattern sections with review, or manual during index build?
3. Iteration-count tracking keyed by branch vs. by diff-hash (rebases mutate branch state)
4. Ledger store: dedicated Postgres vs. shared RDS instance (`at-dawn-shared-db` pattern) — default shared per At Dawn convention unless load argues otherwise
5. Domain-split persistence: recompute per audit vs. persist in index once a domain chronically overflows
6. Fail-open windows: should CI (unlike local commits) fail closed?

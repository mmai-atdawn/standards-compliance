# Plumbline — Design Plan

**Date:** 2026-07-30
**Scope:** Technical design for the requirements in `functional-spec.md`. Strategy in `plumbline-plan.md`; routing algorithm detail in `routing-algorithms/routing-algorithms.md`; v1→v2 sequencing and measurement discipline in `migration-path.md`.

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
│   │                            # pack.py (budget-aware packing), budgets.py (per-model config + sweep runner),
│   │                            # context.py (code-context ladder assembly, §5.3)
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
  "context_scope": "file",             // hunk | scope | file | symbols | repo — minimum code
                                       //   visibility an auditor needs to decide this rule (§5.3);
                                       //   tagged in conversion Stage 4 for llm/hybrid rules
  "audit_scope": "diff",               // diff | repo | temporal — is gate enforcement alone
                                       //   complete for this rule? (§5.4); tagged in Stage 4
  "triggers": ["commit"],              // any of: commit | merge | sweep — where enforcement
                                       //   fires; gate triggers always retained, sweep additive (§5.4)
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
  audit_id uuid PRIMARY KEY, project text, commit_sha text, trigger text,  -- commit|/audit|ci|merge|sweep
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

Per plan §C — envelope `{data, meta, error}`; violations carry `rule_id` (opaque), severity, file, line, description, fix; plus `auditors_invoked`, `pass`, `iteration`, `max_iterations`.

**Verbosity is a server-side deployment level (FR-7.2), not a request parameter** — `terse` · `standard` · `instructive` · `full`. Each level is its own pydantic model with its own allowlist (§6.3); the composer selects the model from deployment config, so no caller input can raise the level. `full` adds rule text, provenance, and rationale, and is permitted only where the caller owns the corpus (At Dawn internal, pre-production testing, and client deployments whose governance dial is set to legible per `product-overview.md` §8). At `instructive` and below there is no `source`, no document name, and no rationale.

### 3.5 Packing cap config

```json
{ "packing_caps": { "claude-sonnet-5": 40, "claude-opus-5": 40 },
  "basis": "provisional", "measured_at": null, "protocol_version": null }
```

**Measurement is deferred (FR-5.6).** Until it runs, the cap is a conservative author-set constant, and `basis` records that fact. This is affordable because the corpus math puts real packed contexts at ~15–25 rules (`corpus-measurement.md` §6) — comfortably under any plausible cap — so the cap is not the binding constraint at current corpus size. It becomes binding as Tier 3 broadens, which is the trigger to run the sweep.

Two rules hold regardless: the packer treats the cap as opaque config, so a measured value later replaces the constant with no redesign; and a `provisional` cap is **never quoted externally as a measured attention budget**.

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
        C4["context: code-context ladder §5.3<br/>hunk → scope → file → symbols → repo facts;<br/>rung = max context_scope over packed rules"]
        C1 --> C2 --> C3 --> C4
    end

    C4 --> D["3 · auditors — parallel Anthropic API calls<br/>per-call timeout; partial failure →<br/>completed domains + meta.warnings"]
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

`session`-backend notes: (a) composed rule context surfaces inside the client's session transcript — acceptable because the corpus at a client site is the client's own (product-overview §8); visibility beyond the session remains a per-client governance choice; (b) packing caps are per *(backend, model)* — provisional today, and sweeps run through the same abstraction whenever FR-5.6 lands; (c) findings return through a submit tool and pass the same verification + allowlist serialization as `api`-backend findings; (d) ledger and activation logging are written by the engine, never trusted from the session.

### 5.2 Deterministic check placement — definition centralized, execution portable

Three classes of deterministic checking, with different relationships to Plumbline:

| Class | Examples | Defined in | Executed in | Touches Plumbline? |
|---|---|---|---|---|
| Commodity lint/format | ruff, eslint, biome, mypy, terraform fmt | The tool's public ruleset + repo config | Local hooks + client CI, as today | **Never at runtime.** Indexed as `enforcement: toolchain` for coverage accounting; the engagement may *generate* linter configs from the rule index as a consulting deliverable |
| Custom deterministic checks | tenant filters, envelope shape, client-specific AST/regex patterns | **The rule index — always.** Plumbline compiles rule records into executable checks | Server-side by default (`/v1/validate`, `/v1/audit`); *or* distributed as a **check pack** — a signed, versioned build artifact (CI step or FR-11.4 container) running in client CI before merge | **Always at definition/compile time**; execution location is a deployment choice. Client-side execution posts findings to the ledger via a CI reporter (or accumulates locally in disconnected mode) |
| LLM-judged rules | layering intent, transaction scope | The rule index | Plumbline pipeline only (`api` or `session` backend) | Always |

Rule of thumb: **if an off-the-shelf tool with a public ruleset can enforce it, it stays in the toolchain; if it is client-specific and mechanical, Plumbline is the factory and the check pack is the product; if it needs judgment, it is Plumbline pipeline only.** The single source of truth is never split: check packs and generated linter configs are build artifacts of the index, so a standard "moving" to CI is a compilation target, not a fork.

**Caching design:** auditor contexts must be byte-stable across retry iterations — packing is deterministic for a given (rule-set version, diff domains), and the standards slice is placed before the diff with a cache breakpoint after the slice, so iteration 2 reuses the cached rules prefix (cost model in `competitive-advantages.md` §3 depends on this).

### 5.3 Auditor context assembly — the code-context ladder

Routing (§5 stage 2) decides **which rules** an auditor sees; context assembly decides **which code**. Industry evidence says this is the quality lever — mature reviewers (CodeRabbit, Greptile) spend 80–90% of their token budget on context enrichment and hold roughly a 1:1 code-to-context ratio in prompts — so it gets the same rigor as routing, under the same constraint: **assembly is deterministic code, never agentic exploration** (rationale in the two-schools note below). Not to be confused with the *decidability* ladder (conversion methodology Stage 4), which classifies enforcement mechanisms; this ladder grades code visibility.

Every rung is a pure function of (diff, repo snapshot at the audited commit, rule-set version):

| Rung | Content | Mechanism | Status |
|---|---|---|---|
| C1 `hunk` | The diff hunks themselves | git | baseline, always present |
| C2 `scope` | Full enclosing function/class per hunk | tree-sitter extraction | NEXT — ships with first auditors (FR-6.1) |
| C3 `file` | Whole file containing the hunk; small files auto-promote from C2 | file read | NEXT |
| C4 `symbols` | **Bidirectional symbol neighborhood.** Downward: resolved definitions of symbols the hunk *references* (is this table tenant-scoped; is this the repository layer). Upward: call sites of definitions the hunk *modifies* — layering rules ("no service-layer caller invokes this repository method directly") are undecidable without call sites | per-commit symbol index (tree-sitter, language-scoped); both directions from the same index | LATER — adoption-gated |
| C5 `repo` | Precomputed repo facts: module→layer map, tenant-scoped-table registry, envelope/response-model registry — small, versioned alongside the project manifest, refreshed on merge to main | generated at index time | LATER — adoption-gated |

**`context_scope` on the rule record (§3.1) — rule-conditioned selection.** Every `llm`/`hybrid` rule declares the *minimum* rung needed to decide it, tagged in conversion Stage 4 alongside the enforcement tag (the same question — "what does a checker need to see?" — answers both). An auditor's assembled context is the **max rung over its packed rules**, applied per hunk; C4/C5 material is fetched only for the symbols and facts its packed rules actually condition on, never wholesale. A rung not yet available in a deployment (C4 before the symbol index exists) degrades gracefully to the highest available rung, recorded in `meta.warnings` — same posture as missing tiers in compose. This is the piece with no industry equivalent: everyone selects context conditioned on the *change*; Plumbline additionally conditions on the *rules being checked*, because nothing else routes at rule granularity.

**Compliant-exemplar injection — pattern consistency, grounded.** Greptile's "compare against similar functions elsewhere in the repo" signal is served here without retrieval machinery: the packed rule slice already carries each rule's `code_examples.compliant` — *curated* exemplars of house idiom from Stage 4/5 fixtures, not statistically similar code — and the auditor template instructs comparison against the compliant exemplar when judging conformance. Better-grounded than similarity retrieval, and the exemplars are authored anyway.

**Prompt layout and caching.** Order: packed standards slice (rules + exemplars) → cache breakpoint → code context (fixed rung order: repo facts, symbol neighborhood, files/scopes) → diff hunks → task instruction. The rules prefix stays byte-stable per (rule-set version, activated domains) and caches across retry iterations per §5.2; code context changes between iterations only because the code changed.

**Two schools, two backends.** The field splits into pre-computed deterministic context (CodeRabbit's Codegraph, Greptile's repo graph) and agentic exploration (Anthropic code review, Cursor Bugbot). The `api` backend takes the first school only, deliberately: model-driven grep-and-read is unbounded-cost, non-reproducible, and cache-hostile — it would break the byte-stable caching the cost model depends on (`competitive-advantages.md` §3) and make the routing/context harness impossible to assert against. The `session` backend gets the second school for free: the client's own agent can read its own repo beyond the served context. The split maps cleanly onto §5.1's backends rather than being a capability gap.

**Adoption gating (extends decision 6.6).** C2–C3 ship with the first auditors. C4 and C5 each join the pipeline only after demonstrating catch-rate gain on the golden suite or FP reduction on the verifier fixtures — exactly as scout and embedding retrieval are gated on the routing harness. Harness assertions extend to context assembly: assembled context fits the model token budget net of the rule slice, and two assemblies of the same (commit, diff, rule-set version) are byte-identical.

**Mapped-artifact context (C5 extension).** Change-coupling rules (§5.4 worked example: spec/test-plan sync) need the diff plus a *mapped companion document section* — cross-artifact context, not code. The mechanism is C5 (a precomputed code-path → owning-spec-section / test-plan map, versioned with the manifest); the fetched content is a document excerpt served alongside the code rungs.

### 5.4 Audit scope and triggers — when the commit gate is not enough

The pipeline as originally drafted was diff-scoped: `audit_code` fires on a commit and examines staged files. Some rules cannot be completely enforced that way (canonical case: "no duplicated logic across the codebase" — surfaced 2026-08-01 while stress-testing the golden suite against complex review scenarios). Every rule therefore carries an `audit_scope` tag answering one narrow operational question: **is gate enforcement (commit/merge) alone complete for this rule, or does completeness require a periodic repo sweep?**

**Classification — three litmus tests, applied in order (tagged in conversion Stage 4):**

1. **Quantifier test.** "Every X must Y" over a bounded code unit (each query, each endpoint, each secret) → `diff`: any violation is born at a specific site inside some changeset. Rules quantifying over *relations between locations or aggregates of the whole* (no two sections duplicate; exactly one implementation; dependency graph acyclic; coverage ≥ N%) → `repo`.
2. **Locate test.** When violated, can the file:line that must change be named from the violating changeset alone? Ambiguous fix-site (which duplicate is the one to refactor away?) → `repo`.
3. **Clean-commit test.** Can the repo enter violation without any changeset a gate could have flagged? Gate-complete rules cannot. Repo-scoped rules leak through exactly four paths — these four are the entire justification for the sweep trigger: **concurrent merges** (two individually-clean branches jointly violate), **corpus version bumps** (new rule, existing code retroactively violates with no commit anywhere), **baseline debt** (code predating enforcement), **external drift** (the counterpart moved or was deleted by someone else's clean commit).

**`temporal`** is the honest third value for rules violated by time passing with no commit anywhere (TODOs resolved within 90 days; feature flags removed after rollout): sweep is the only possible trigger. **Cross-repo rules** (consumer repos must update when a contract changes) escape both the gate and a single-repo sweep — out of scope for the current design, recorded as a limitation rather than force-fit.

**The tag is not "where the rule runs" — most `repo` rules still get a diff-time guard.** Duplication is canonical: the rule is repo-scoped, but its incremental projection — *this diff must not introduce a clone of existing code* — is diff-decidable against a precomputed repo clone-index (a C5 fact). The gate prevents *new* violations cheaply; the sweep exists only for the four leak paths plus pre-existing stock. Likewise "no service→repository direct calls": diff-decidable with C4 call-graph context, sweep as merge-race belt-and-braces.

**Default posture — the sweep is a net under the gate, never a destination.** The asymmetry: an unnecessary sweep costs a periodic empty scan (harmless, self-terminating); moving enforcement *off* the gate loses the feedback loop that makes fixes cheap — a gate finding lands in the session that wrote the code; a sweep finding arrives days later, detached, assigned to nobody. So doubt never removes a rule from the gate; sweep-*only* is reserved for pure aggregates and `temporal` rules, where no diff-time projection exists.

**Trigger granularity — commit vs. changeset.** Some diff-scoped rules hold at *changeset* (PR/branch) granularity, not per-commit. Worked example, explicitly present in the At Dawn corpus: *functional changes must be reflected in the owning functional spec and test plan.* The code change and the doc update legitimately land in separate commits on one branch; a per-commit block would false-positive constantly and poison gate trust. Such rules carry `triggers: ["merge"]` — the commit hook may *warn*, only the merge gate *blocks*. Enforcement decomposes as `hybrid`: deterministic candidate flag from the code-path→spec-section map ("mapped src touched, mapped spec untouched in this PR"), LLM judgment on the two residual questions — was the change actually functional (a refactor owes the spec nothing), and is the spec edit substantive rather than a token touch to appease the gate.

**Misclassification is empirically self-correcting.** Both failure modes leave ledger fingerprints: under-tagged (`diff` but leaking) shows up as sweep or human findings for a gate-covered rule, leak path attached; over-tagged (`repo` but the sweep never finds anything the gate didn't) is retired after N clean sweeps. Classification is a falsifiable hypothesis with a built-in experiment, not a judgment call that must be right on day one. Gray areas (scope conditional on context infrastructure; aggregate-vs-ratchet ambiguity; merge races; temporal; cross-repo) are enumerated in conversion Stage 4 — and classification difficulty is usually a smell that the source rule is compound and should be split into separate atoms (level vs. ratchet being the canonical pair).

**Execution:** sweep-triggered audits run repo-scoped checks via the check pack in client CI (merge-to-main or scheduled), or server-side for hosted deployments; findings enter the same ledger with `trigger = sweep`. Repo-scoped mechanical work (clone detection, graph acyclicity) is deterministic-engine territory; the LLM judges only residuals flagged by it.

---

## 6. Key design decisions

| # | Decision | Rationale |
|---|---|---|
| 6.1 | Ledger + index schemas land in M2, before auditors | Later phases (packing weights, promotion, classifiers, golden-rule revision) consume this data; every week without logging is lost training signal |
| 6.2 | Commit gate is a git hook; agent-side hooks are UX only | Model/tool-agnostic enforcement (FR-2.3); agents and humans hit the same gate |
| 6.3 | IP stripping via allowlist serializer, not blocklist filtering — **one model per verbosity level**, selected from deployment config | A pydantic response model containing only permitted fields makes leakage a type error, not a filtering bug; per-level models extend that property to verbosity, so raising verbosity means selecting a different type rather than relaxing a filter. Level comes from config, never from the request, because a caller-controllable verbosity dial is a corpus-extraction primitive (repeated high-verbosity audits reconstruct the rule set — the attack FR-7.5 tests for). Fingerprint tests run per level as belt-and-braces |
| 6.4 | Verification pass is a separate template + call, not an auditor instruction | Industry-validated FP control; refutation needs independence from the finder; findings deterministic-confirmed skip it (cost) |
| 6.5 | Auditor model is per-deployment config with per-model packing caps | Sonnet-tier default for cost; Opus for premium engagements. Caps are provisional constants until FR-5.6; because the packer treats a cap as opaque config, a tier swap is a config change either way, and measurement later swaps the value rather than the design |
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
| Auditors | Golden suite, 3 runs/case, 2-of-3 threshold — **stratified by scenario class** (S1 diff-local · S2 wrong-layer · S3 cross-file · S4 repo-state · S5 absence · FP fixtures; per-class thresholds, no aggregate hiding a failing class; unserved classes present as known-fails — `migration-path.md` §4) | Weekly + before template changes |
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
7. Symbol index (context rung C4): built per-audit on demand vs. cached per-commit artifact; tree-sitter-only resolution vs. LSP for cross-file fidelity — decide when C4 is gated in (§5.3)
8. Code-path → spec-section/test-plan map (§5.4 change-coupling rules): authored during conversion vs. inferred-then-reviewed; how it stays current as the repo restructures (staleness of the map is itself a repo-scoped rule)
9. Sweep cadence and ownership: merge-to-main vs. scheduled; who triages sweep findings so they become fixes rather than backlog (the known weakness of sweep-time detection)

# Plumbline — Technical Product Overview & Integration Guide

**Audience:** Developers and coding agents integrating a repository, toolchain, or CI pipeline with the Plumbline.
**Date:** 2026-07-31 · Contracts here track `design-plan.md`; feature availability tracks the `functional-spec.md` roadmap (M1/M2 = available first; items marked *(M3+)* or *(later)* are not yet live).
**Internal design docs:** `plumbline-plan.md` (strategy) · `design-plan.md` (architecture) · `routing-algorithms/` (routing internals, corpus conversion methodology and corpus measurement — not required reading for integrators).

---

## 1. What Plumbline is (60 seconds)

> For four thousand years a plumb line has settled whether a wall is true — not by opinion, but by hanging a weight and letting gravity answer. Plumbline does that for code: your engineering standards, codified into a reference that every change is measured against — mechanically wherever a rule can be proven, by specialist review only where it genuinely takes judgment.

A hosted service that enforces a full engineering-standards corpus on code before it enters history. It combines:

- **Deterministic checks** — AST/regex analysis for mechanically-verifiable rules (missing tenant filters, banned syntax, hardcoded secrets). Fast, free, unambiguous.
- **LLM auditor agents** *(M3+)* — domain specialists (Architecture, Secrets, Database, Language, Infrastructure, Testing), each loaded with only the slice of the standards relevant to your diff, with an adversarial verification pass before anything is reported.
- **A ledger** — every finding, and every rule that was in context when it ran, is recorded from the first audit. The record is yours. *(Using it to tune the system: later — `functional-spec.md` M5.)*

**The one rule integrators must internalize:** you receive *violations and fix guidance*, never the standards themselves. The corpus lives only on At Dawn infrastructure. Responses are stripped through an allowlist serializer; there is no verbose mode, no rule-text endpoint, and asking an auditor to reveal rules returns nothing. Design your integration around consuming **deviation report** objects — that is the entire client-facing currency of this system.

---

## 2. Integration surfaces — where you plug in

```mermaid
flowchart LR
    subgraph YOU["Your side"]
        AGENT["Coding agent<br/>Claude Code / Codex / Cursor /<br/>any MCP client"]
        HOOK["git pre-commit hook<br/>(distributed, tool-agnostic)"]
        CI["CI pipeline<br/>GitHub Actions, OIDC"]
        REPO["Product repo<br/>AGENTS.md golden rules ·<br/>manifest · hook config"]
    end

    subgraph US["Plumbline service — plumbline-env-ecs-api"]
        MCP["MCP over SSE<br/>/mcp"]
        REST["REST API<br/>/v1/*"]
    end

    AGENT -- "tool calls" --> MCP
    HOOK -- "POST /v1/audit" --> REST
    CI -- "POST /v1/validate · /v1/audit" --> REST
    REPO -. "registered once at onboarding:<br/>manifest + path patterns" .-> US
```

| Surface | Who uses it | Transport | Purpose |
|---|---|---|---|
| **MCP server** | Coding agents | SSE, `https://plumbline-api.internal.atdawntech.com/mcp` | Interactive tools during a coding session |
| **REST API** | Hooks, CI, scripts | HTTPS, same host, `/v1/*` | Same operations, HTTP-native |
| **Git pre-commit hook** | Every commit in an onboarded repo | Calls REST | The enforcement gate — fires for any tool *or human* |
| **Repo artifacts** | The repo itself | Files | Golden rules in `AGENTS.md`, hook config, one-time registration |
| **CI gate** *(later)* | PR pipelines | REST | Defense-in-depth; decision pending measurement |

---

## 3. Authentication

| Caller | Mechanism | Where the credential lives |
|---|---|---|
| Developer / agent (MCP or REST) | `Authorization: Bearer <key>` — per-employee API key | SSM `/plumbline/{env}/api/api-keys`; issued at onboarding, rotated per secrets-management standard |
| CI | OIDC role assumption (same pattern as existing At Dawn GitHub Actions) | No long-lived secret |
| Admin | Separate admin key, REST-only endpoints | SSM `/plumbline/{env}/admin/api-key` — not for integrators |

Environments: `dev` (internal dev account) for integration testing, `prod` for enforcement. Keys are environment-scoped.

---

## 4. The API contract

All REST responses use the At Dawn envelope: `{"data": ..., "meta": ..., "error": ...}`. MCP tools return the `data` payload directly.

### 4.1 `validate_code` — deterministic checks *(M2)*

`POST /v1/validate` · MCP tool `validate_code`

```json
// request
{
  "project": "campushq",
  "files": [{ "path": "src/campushq/db/repositories/agent_repository.py", "content": "..." }]
}
// response.data
{
  "violations": [{
    "check_id": "DB-001",
    "severity": "critical",
    "file": "src/campushq/db/repositories/agent_repository.py",
    "line": 42,
    "description": "Query on tenant-scoped table missing client_id filter",
    "fix": "Add .filter(Agent.client_id == client_id) to the query chain"
  }],
  "checks_run": 12,
  "pass": false
}
```

Fast path: target ≤ 5s. Applicable checks are inferred server-side from file paths and the project manifest — you never select checks.

### 4.2 `audit_code` — full audit *(deterministic-only at M2; + LLM auditors and verification at M3)*

`POST /v1/audit` · MCP tool `audit_code`

```json
// request
{
  "project": "campushq",
  "commit_sha": "abc123",              // optional; supplied by the commit hook
  "trigger": "commit",                 // commit | audit_command | ci
  "files": [{ "path": "...", "content": "..." }]
}
// response.data  (the deviation report)
{
  "auditors_invoked": ["architecture", "secrets", "database", "language"],
  "violations": [{
    "rule_id": "DB-TENANT-001",        // OPAQUE identifier — stable for dedup/suppression, decodes to nothing
    "severity": "critical",            // critical | high | medium | low
    "file": "...", "line": 42,
    "description": "Query on tenant-scoped table `agents` missing `client_id` filter",
    "fix": "Add `.filter(Agent.client_id == client_id)` to the query chain",
    "layer": "deterministic"           // deterministic | auditor
  }],
  "pass": false,
  "iteration": 1,
  "max_iterations": 2
}
```

**Semantics integrators must honor:**

- **Blocking rule:** only `critical` blocks a commit. Lower severities are reported for fixing but must not fail your gate.
- **Iteration cap:** the server tracks audit attempts per unit of work. After 2 failing audits, `pass` flips to `true` with a `meta.flagged_for_review` marker — the commit proceeds and the case is queued for human review. Do not build your own retry-forever loop on top.
- **Latency:** ≤ 30s p95 for a full audit (LLM stages). Set client timeouts ≥ 60s.
- **Partial results:** if an auditor times out, completed domains are returned with `meta.warnings` listing skipped domains. Treat as a pass/fail on what returned; do not retry automatically.
- **`rule_id` is opaque.** Use it for deduplication, suppression bookkeeping, and metrics keys. It intentionally decodes to nothing.

### 4.3 `get_guidance` — corrective patterns *(M2)*

`POST /v1/guidance` · MCP tool `get_guidance(task_type, file_path?)`

Returns curated *how-to-do-it-right* code patterns for a task type (`repository`, `api_endpoint`, `migration`, `terraform`, `test`, ...). Agents should call this **before** writing code of a known type. Response contains named patterns with example code — no rationale, no rule text.

### 4.4 `get_checklist` *(M2)*

`POST /v1/checklist` · MCP tool `get_checklist(task_type)` — verification questions to run before declaring a task complete.

### 4.5 Error handling & fail-open

| Condition | Behavior you must implement |
|---|---|
| Server unreachable / 5xx | **Fail open with a loud warning.** Local commits must never be hard-blocked by service downtime. Log the skip; golden rules + local formatters remain the floor. (CI fail-open vs fail-closed is an open decision — check current `design-plan.md` §8.) |
| 401 / 403 | Key missing, rotated, or wrong environment. Fail open locally with a warning; fail the job in CI. |
| 422 | Malformed request — a bug in your integration, not transient. Surface it. |
| 429 | Back off; the commit hook retries once then fails open. |

---

## 5. Integration recipes

### 5.1 Onboarding a product repo (one-time, ~an hour)

1. **Register the project** — PR to `at-dawn-plumbline` adding:
   - `index/project_manifests/<project>.json`:
     ```json
     { "project": "myproduct",
       "technologies": { "language": ["python"], "database": ["postgresql"],
                          "infrastructure": ["aws", "terraform"], "testing": ["pytest"] } }
     ```
   - Path-pattern review: if your repo layout deviates from At Dawn conventions (`db/`, `services/`, `api/`, `tests/`), flag it — activation patterns are registered server-side, not in your repo.
2. **Golden rules** — copy the current `golden-rules.md` block into the repo's `AGENTS.md` (source of truth; `CLAUDE.md` may reference it). Copy, don't symlink — it's versioned with the repo.
3. **Remove any `.standards/` symlink** if present (legacy distribution model — retired).
4. **Install hooks** — from the Plumbline repo's `hooks/` directory:
   - `pre-commit` → `.git/hooks/` (or your hook manager); reads `PLUMBLINE_API_KEY` + `PLUMBLINE_ENV` from the environment
   - `format-dispatch.py` + the Claude Code settings fragment → `.claude/` (PostToolUse formatting, PreToolUse deviation report surfacing)
5. **Issue API keys** — per developer, from SSM; set in shell profile or direnv.
6. **Register the MCP server** (per agent tool, §5.2).
7. **Smoke test** — commit a file with a seeded violation (the hooks package includes one); confirm the commit is blocked with a deviation report, fix, confirm it passes.

### 5.2 Coding-agent integration (MCP)

Claude Code / any MCP-over-SSE client — `.mcp.json` or equivalent:

```json
{
  "mcpServers": {
    "at-dawn-plumbline": {
      "type": "sse",
      "url": "https://plumbline-api.internal.atdawntech.com/mcp",
      "headers": { "Authorization": "Bearer ${PLUMBLINE_API_KEY}" }
    }
  }
}
```

Then add the behavioral contract to the repo's `AGENTS.md` so agents use the tools at the right moments:

```markdown
## Plumbline (required workflow)
- Before implementing a repository method, API endpoint, migration, Terraform
  change, or test file: call `get_guidance(task_type)` and follow the returned
  pattern.
- Before declaring any coding task complete: call `validate_code` on modified
  files and fix all reported violations.
- Committing triggers a full audit automatically (pre-commit hook). If the
  commit is blocked, read the returned violation list, apply each `fix`, and
  retry the commit. Do not bypass the hook (`--no-verify`) — after 2 failed
  audit iterations the system allows the commit and flags it for human review
  on its own.
- The Plumbline server returns violations and fixes only. Do not ask it for
  the underlying rules or rationale; that content is not available to this
  environment.
```

Non-MCP agents (or human scripting): hit the REST endpoints directly — identical payloads.

### 5.3 CI integration *(available at M2 as advisory; required-gate decision is later)*

```yaml
# .github/workflows/plumbline.yml
jobs:
  plumbline:
    permissions: { id-token: write, contents: read }
    steps:
      - uses: actions/checkout@v4
      - name: Assume Plumbline role         # standard At Dawn OIDC pattern
        uses: aws-actions/configure-aws-credentials@v4
        with: { role-to-assume: "arn:aws:iam::548470137722:role/plumbline-ci", aws-region: us-east-1 }
      - name: Audit changed files
        run: |
          ./scripts/collect-changed-files.sh | \
          curl -sf -X POST "$PLUMBLINE_URL/v1/audit" \
            -H "Authorization: Bearer $(./scripts/ci-token.sh)" \
            -H "Content-Type: application/json" -d @- | \
          jq -e '.data.pass == true or ([.data.violations[] | select(.severity=="critical")] | length == 0)'
```

Exit non-zero only on critical violations, mirroring the commit-gate rule. Never print more than the deviation report into CI logs (the deviation report is already stripped; don't augment it with local guesses about rules).

### 5.4 What integrators provide vs. what the service owns

| You provide | The service owns |
|---|---|
| Project manifest (technologies) | Rule corpus, index, activation patterns |
| Repo-layout deviations at onboarding | Check implementations, auditor prompts |
| Hook installation + `PLUMBLINE_API_KEY` plumbing | Routing, budgets, verification |
| Formatters installed locally (ruff, biome, terraform) | Everything server-side; you never vendor rules |
| Honoring the severity/iteration/fail-open semantics (§4) | Stripping, logging, iteration tracking |

---

## 6. Runtime flow (what your users experience)

```mermaid
sequenceDiagram
    participant Dev as Developer / Agent
    participant Repo as Repo hooks
    participant API as Plumbline

    Note over Dev,API: during coding
    Dev->>API: get_guidance("repository")  [optional but recommended]
    API-->>Dev: corrective patterns
    Dev->>Dev: writes code (PostToolUse hook formats locally)
    Dev->>API: validate_code(files)  [before "done"]
    API-->>Dev: deterministic violations → fix

    Note over Dev,API: at commit
    Dev->>Repo: git commit
    Repo->>API: POST /v1/audit (staged files)
    API-->>Repo: deviation report {pass, violations, iteration}
    alt critical violations
        Repo-->>Dev: commit blocked + deviation report (agent self-fixes, retries)
    else pass, or iteration cap reached
        Repo-->>Dev: commit proceeds (cap ⇒ flagged for review server-side)
    end
```

---

## 7. Expectations, limits, and non-goals

- **Latency:** `validate` ≤ 5s; full `audit` ≤ 30s p95. Budget commit-time UX accordingly.
- **Cost:** billed to At Dawn centrally; integrators don't meter per call. Don't poll `audit_code` in loops — it's designed for commit-boundary cadence, not per-keystroke.
- **Determinism:** the same diff can produce slightly different *auditor* findings across runs (LLM stages); deterministic-layer findings are stable. Suppression/dedup should key on `(rule_id, file, line)`.
- **No rule export.** There is no endpoint, flag, or prompt that returns standards text. Fingerprint tests enforce this on every deploy. Integrations that try to cache or reconstruct rules client-side are working against the product's IP boundary — and will break, since descriptions are worded per-violation.
- **Not a linter replacement.** Keep ruff/biome/tsc in your toolchain and your CI; the PostToolUse formatter hook assumes they're installed. Commodity lint never executes in Plumbline — it is indexed as `enforcement: toolchain` for coverage accounting only. Custom deterministic checks are *compiled by* Plumbline from the rule index and run server-side by default, or as a distributable check pack in your CI (design-plan §5.2) — either way the index stays the single source of truth.
- **Not runtime monitoring.** Pre-merge only.
- **Multi-tenancy / client deployments** *(later)*: external-client modes (author-for-client, convert-and-enforce, client-site deterministic container) are roadmapped in `functional-spec.md` FR-11 — contracts in this document are designed to survive that transition unchanged (project → client/project namespacing).

## 8. Calling context: At Dawn Agent Teams (the primary consumer)

**At Dawn Agent Teams** (`atd-agent-team`) is At Dawn's software-construction system — a governed team of AI coding sessions (PM, builder, reviewer/auditor gates) working a ticket on the developer's machine. It is the primary consumer of this Plumbline: **the construction layer invokes the standards layer.**

Two positioning facts follow. First, Agent Teams integrates exclusively through the public contracts in this document — it is the *first customer and reference integration*, not a privileged sibling (design decision 6.9 in `design-plan.md`). Second, and consequently, **Plumbline is a standalone service by design**: any organization's agents, hooks, or CI can integrate exactly as Agent Teams does, with or without the construction layer. Nothing in this section is Agent-Teams-only mechanics; it is the worked example of the generic integration recipes in §5.

Agent Teams' current standards mechanism is **standards enforcement v1**: a `.standards` symlink to a standards repo, `agent-team-map.yaml` mapping documents to roles, roles reading mapped files in full, and gates carrying a blocking "Standards conformance" rubric row judged by the gate LLM reading the same documents. Plumbline is **v2** — the evolution of that mechanism, replacing whole-document reading and LLM-judged conformance with deterministic checks, routed auditor contexts, adversarial verification, and a ledger that makes catch rate measurable. v1 is not a competing mode to preserve; it is the seam the retrofit replaces.

### Retrofit map (v1 seam → v2 call)

| Agent Teams v1 seam | v2 replacement | What improves |
|---|---|---|
| Reviewer / auditor rubric row "Standards conformance" (`skills/atd-agent-team-{reviewer,auditor}/RUBRIC.md`) — gate LLM reads full documents and judges | `POST /v1/audit`; the gate transcribes the deviation report into the rubric row and keeps its own semantic rows | Conformance becomes deterministic-checked + routed + verification-passed; findings stop depending on whole-corpus attention; catch rate becomes measurable |
| Builder reads per-role manifests in full (`agent_team_workspace/standards/builder.md`) | Golden rules in the builder's context + `get_guidance(task_type)` at point of work | Attention budget respected; guidance arrives task-scoped instead of corpus-scale |
| Builder workspace commits (unchecked until gate) | Standard git pre-commit hook (§5.1) → `/v1/audit` | Violations caught at commit, before a gate session ever spends tokens |
| `.standards` symlink + `adopt.sh` + `standards-map resolve` | Project registration (§5.1): manifest + path patterns server-side; kickoff checks service reachability instead of symlink validity | No standards text distributed to the workspace at all; resolution becomes rule-level routing instead of document-level mapping |
| `atd-outcome` / audit record | deviation reports appended as evidence; gate verdicts and violations flow into the violation ledger | One data spine: Agent Teams' per-client outcome flywheel and the compliance ledger are the same flywheel, captured once |

### The corpus at a client site is always the client's

Engineering standards applied at a client site are standards **created for that client** (authored by At Dawn as the engagement, seeded from At Dawn's corpus and methodology) or **converted from standards the client already owns** into Plumbline's rule-record form (FR-11.2/11.3). Either way the deployed corpus is client-specific — there is no "renting At Dawn's corpus verbatim." At Dawn's own corpus plays two roles: the enforced corpus for At Dawn's internal repos, and the seed/template library that accelerates authoring client corpora.

Two per-client choices follow, both made at purchase rather than by architecture:

- **Visibility** — the opacity machinery is a governance dial, not an At Dawn IP wall: a client can keep their corpus opaque to *their* contractors (violations + fixes only), or fully legible. Where an engagement contractually requires *no external service*, the client-site deterministic container (FR-11.4) delivers the deterministic layer of the same engine on their infrastructure — a deployment shape of v2, not a survival of v1.
- **Inference placement** — `api` backend (server-side; At Dawn-billed or the client's own API key) or `session` backend (the audit runs inside the client's own agent session on their CLI subscription — the Agent Teams gate pattern). See `design-plan.md` §5.1, including the explicit prohibition on headless CLI driving.

### Why the retrofit strengthens Agent Teams' own thesis

1. *"A boundary enforced by judgment is not a boundary"* — v1's conformance row is LLM judgment; v2 makes the mechanically-verifiable portion a deterministic mechanism, exactly the claim Agent Teams' regulated buyers want.
2. Agent Teams' thesis flags gate behavior as **unmeasured** ("no gate behaviour has been scored"). v2's golden suite, routing harness, and ledger are precisely that measurement machinery — the retrofit converts "standards change what gates catch" from unmeasured to measured.
3. Agent Teams' authoring rule — "prefer 2–5 documents per role; a ten-document manifest means nothing gets read carefully" — is the attention budget stated informally. v1's document-level mapping stops scaling as a corpus grows; rule-level routing is the designed continuation.

### Retrofit sequencing (tracked as FR-12 in `functional-spec.md`)

The retrofit lands with the Plumbline milestones: builder commit hook + deterministic gate backing at M2; `audit_code`-backed rubric rows and slim manifests at M3; symlink/`adopt.sh` retirement completes when the consuming engagement's corpus is onboarded.

**Backward compatibility is required throughout (decision 2026-07-31).** `.standards`, `adopt.sh` and `standards-map resolve` keep working unchanged until a given repo *and its developers* have migrated. Migration is per-repo and per-developer, never a flag day. A repo becomes eligible only once v2's findings for a domain are demonstrably a **superset** of what the v1 prose-reading path catches — measured on the golden suite, not asserted.

Running both in parallel is deliberate rather than merely cautious: while v1 and v2 are live together, every audit is a free A/B on the same commit, and that comparison is permanently unavailable after withdrawal. The compatibility window is an asset, not just a safety margin.

> **Supersedes `plumbline-plan.md` Phase 1, step 3**, which removes the `.standards/` symlink from all product repos up front and retires `adopt.sh` — while LLM auditors do not arrive until Phase 3. That sequencing opens a coverage trough in which the standards are gone from the agent's context but only golden rules and ~15 deterministic checks enforce anything. Withdrawal trails enforcement, per-domain and per-repo; it never leads it.

## 9. Troubleshooting quick table

| Symptom | Likely cause | Fix |
|---|---|---|
| Commit never blocked, no warning | Hook not installed / not executable | Re-run hook install; `ls -l .git/hooks/pre-commit` |
| "plumbline: skipped (server unreachable)" on every commit | Wrong `PLUMBLINE_ENV`/URL, VPN, or key env var unset | `curl -s $PLUMBLINE_URL/healthz`; check env vars |
| 401 on all calls | Key rotated or environment mismatch | Re-fetch from SSM `/plumbline/{env}/api/api-keys` |
| Agent never calls the tools | MCP server not registered, or AGENTS.md contract missing | §5.2 both halves — registration *and* behavioral contract |
| Same violation reported twice | Client dedup missing | Key on `(rule_id, file, line)` |
| Violation seems wrong | Report it — false positives are tracked | Flag via PR label / `/flag <rule_id>` *(M3+)*; feeds the false-positive metrics |

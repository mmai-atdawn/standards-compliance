# Plumbline — Original Architecture Plan

## Implementation Plan

**Author:** Michael (with Claude)
**Date:** 2026-03-28
**Pilot product:** CampusHQ
**Primary agent:** Claude Code

---

## Document status — addendum 2026-07-30

This remains the strategy document. Since March, the market has validated the core architecture: Anthropic launched Code Review (2026-03-09) — a managed multi-agent reviewer with per-class agents and a verification pass — and every vendor (Anthropic, OpenAI, Google, Cursor, CodeRabbit, Greptile) converged on the distilled-rules paradigm this plan rejects. Companion documents now carry the current state:

| Document | Carries |
|---|---|
| `competitive-advantages.md` | Verified vendor landscape and pricing; the three moats (cost, corpus-routing, consulting counter-positioning); pitch Q&A |
| `routing-algorithms/routing-algorithms.md` | Elaboration of the tiered composition into rule-level routing: index, retrieval, budget-aware packing, deterministic promotion, eval harness |
| `functional-spec.md` | Requirements with now/next/later roadmap — supersedes the phase work-lists here for implementation sequencing |
| `design-plan.md` | Technical design: components, data models, interfaces, algorithms |

Deltas against this plan's text: (1) the attention-budget citation in §1 is corrected to IFScale (arXiv 2507.11538) — the prior figure was a heuristic; (2) the auditor pipeline gains an adversarial **verification pass** between findings and the deviation report (industry-validated false-positive control this plan lacked); (3) attention budgets are **measured per model**, not assumed; (4) the deferred CI gate can alternatively parse managed Code Review check-run output if that product is adopted at the PR layer; (5) the consulting engagement model (standards-as-a-service / formalize-and-enforce) is now an explicit business advantage; (6) **standards withdrawal is deferred** — Phase 1 step 3 originally removed the `.standards/` symlink from all product repos and retired `adopt.sh` up front, while LLM auditors arrive only at Phase 3; withdrawal now trails enforcement, per-repo and per-developer, gated on golden-suite evidence (`product-overview.md` §8); (7) corpus size is now **measured** (2026-07-31): 37 files / 12,202 lines / ~432 KB, resolving to ~320 distinct enforceable rules — the earlier "~150K lines" was wrong by ~12× (`150` was *kilobytes* in March, transcribed as lines). Method, calibration, and the distinction between reading-load (~1,300 items) and atom count (~320 rules) in `routing-algorithms/corpus-measurement.md`.

---

## 1. Problem Statement

At Dawn has a comprehensive engineering standards system — **37 markdown documents totaling ~432 KB** (22 top-level standards plus checklists, product files and agent skills; measured 2026-07-31, up from 25 documents / ~150 KB in March 2026) — covering Python, API design, database patterns, multi-tenant isolation, Terraform, testing, and more. These standards are loaded into AI coding agents' context at session start via an AGENTS.md router file.

### What's failing

Agents frequently and unpredictably violate standards, even when the documents are explicitly in context. Five failure modes account for the majority of issues:

| Failure Mode | Description | Example |
|---|---|---|
| **Selective attention** | Agent follows some rules in a document but silently ignores others | Uses cursor pagination but forgets the `{data, meta, error}` response envelope |
| **Training prior override** | Agent reverts to patterns from its training data instead of standards | Generates `typing.Optional` instead of mandated `X \| None` syntax |
| **Cross-document coherence** | Agent follows one standard but violates a related rule in a different document | Structures the service layer correctly but puts DB access in the wrong layer |
| **Conversation decay** | Compliance degrades as conversation lengthens and standards get "pushed out" of attention | Early code in a session conforms; late code drifts |
| **Completeness gaps** | Code works and passes tests but misses non-functional requirements | Missing docstrings, missing type hints, missing custom exception classes |

### Root cause

Research findings (ICML 2025, ACL 2025, RuLES benchmark, HumanLayer analysis) identify the underlying mechanisms:

- **Attention budget is finite — and it is attention, not the context window, that binds.** The IFScale benchmark (arXiv 2507.11538, July 2025; 20 frontier models) shows instruction-following degrades measurably as instruction density rises: the best reasoning models hold near-perfect adherence only up to a critical density, and even top models fall to ~68% accuracy at 500 simultaneous *simple* instructions — with a primacy bias toward earlier instructions. Real engineering directives (conditional, semantic, cross-file) are harder than benchmark keyword rules, so the practical reliable count is lower. At Dawn's standards put **~1,300 directive-shaped items** in front of an agent that reads every document, which reduce to **~320 distinct enforceable rules** once restatements are deduplicated (measured 2026-07-31; method, calibration and the distinction between these two counts in `routing-algorithms/corpus-measurement.md`). Both figures are far past reliable territory regardless of window size. **This is the counterfactual, not a design parameter** — it is the load an agent carries *today* under the v1 symlink model, and the reason routing exists. Under Plumbline no auditor ever receives the corpus: it receives a packed slice of ~15–25 rules. The corpus figure sizes the index and the conversion engagement; it never sizes a context. The exact per-model budget is measured empirically, not assumed (see `routing-algorithms/routing-algorithms.md` §2).
- **Negative framing underperforms.** Empirically, positively framed rules ("always do X") achieve near-perfect adherence; negatively framed rules ("never do X") show high variance. At Dawn's standards are heavily weighted toward anti-pattern lists.
- **Irrelevant rules dilute relevant ones.** As the number of rules that don't apply to the current task increases, the agent's ability to identify and apply the correct rule drops significantly.
- **Self-audit doesn't work.** Asking the same agent that wrote the code to audit it is like asking the author to proofread their own novel — they see what they intended, not what they wrote.

### What's been tried

| Mitigation | Result |
|---|---|
| Standards auditor skill (self-audit) | Agents skip it or self-audit poorly |
| Task-completion checklists | Agents acknowledge but don't systematically verify |
| AGENTS.md router (read specific standards per task type) | Agents sometimes read but don't internalize all rules |

These mitigations all operate within the same failing architecture: everything in context, single agent, hope for compliance.

---

## 2. Architecture Solution

### Design principles

1. **Separate writing from auditing.** The agent writing code should never be the same agent verifying compliance.
2. **Minimize writer context.** The writing agent gets a compact "golden rules" cheat sheet (~3–5KB) covering only universally-applicable, expensive-to-fix, training-prior-conflict rules. Everything else is retrieved on demand.
3. **Redistribute anti-patterns.** Remove anti-pattern lists from the writing agent's context. Convert them into deterministic validation rules (code, not prose) and structured input for auditor agents.
4. **Make compliance deterministic where possible.** Pattern matching and AST analysis catch violations that LLM attention misses.
5. **Enforce via feedback loop, not prayer.** Writer produces code → auditor finds violations → writer fixes → auditor re-checks.
6. **Protect standards IP.** The full standards text is proprietary intellectual property. It never leaves At Dawn infrastructure. Employees and agents interact with the standards only through opaque tooling — they receive violation reports and corrective guidance, not the underlying rule prose. The standards repo is not distributed to product repos.

### Architecture diagram

```mermaid
flowchart TB
    subgraph EMP["EMPLOYEE MACHINE (local)"]
        GR["Golden rules cheat sheet (~3KB)<br/>positively framed — no standards prose,<br/>no anti-patterns"]
        WA["WRITING AGENT<br/>(Claude Code)"]
        CODE["Generated code"]
        GR --> WA
        WA -- writes --> CODE
    end

    subgraph AD["AT DAWN INFRASTRUCTURE (hosted, ECS Fargate)"]
        MCP["PLUMBLINE MCP SERVER (ECS service)<br/>validate_code — deterministic checks, violations only<br/>get_guidance — corrective patterns and examples<br/>get_checklist — completion checklist items"]
        AUD["AUDITOR AGENTS (server-side, API-invoked)<br/>Python + Architecture — Database + Multi-Tenancy<br/>Infra + Secrets — Testing + Observability<br/>full standards loaded server-side only"]
        STD[("STANDARDS REPO (private)<br/>at-dawn-standards — never cloned to<br/>employee machines or product repos")]
        CI["CI INTEGRATION<br/>GitHub Actions calls validate_code via API<br/>as a required gate — no standards text in logs"]
        MCP -- invokes --> AUD
        AUD -- "loads full standards + anti-patterns" --> STD
        MCP -- "loads compiled rules" --> STD
        CI --- MCP
    end

    WA -- "MCP tool calls<br/>(HTTPS / SSE)" --> MCP
    CODE -- "code sent for audit" --> AUD
    AUD -- "deviation report: violations + fix guidance only<br/>standards prose NEVER in the response" --> WA
```

### Runtime sequence diagram

The following diagram shows how the components interact during a typical coding session — from the writing agent editing files through to a successful commit after passing compliance checks.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Agent as Writing Agent<br>(Claude Code)
    participant Hook as Local Hooks
    participant Ruff as Ruff (local)
    participant MCP as Plumbline MCP Server<br>(At Dawn ECS)
    participant Val as Deterministic Validator<br>(server-side)
    participant Aud as Auditor Agents<br>(server-side, Anthropic API)
    participant Std as Standards Repo<br>(server-side only)
    participant Git as Git

    Note over Dev,Git: PHASE A — During Coding (repeated per file edit)

    Dev->>Agent: Task: "Add find_by_status repository method"
    Agent->>Agent: Reads golden rules from CLAUDE.md (~3KB)

    opt Agent chooses to request guidance (not guaranteed)
        Agent->>MCP: get_guidance(task_type="repository")
        MCP-->>Agent: Corrective code patterns (no standards prose)
    end

    Agent->>Agent: Writes code to agent_repository.py

    Note over Hook,Ruff: PostToolUse hook fires automatically (deterministic)
    Hook->>Ruff: ruff check --fix && ruff format
    Ruff-->>Hook: Formatted / violations fixed
    Hook-->>Agent: Formatting corrections applied

    Agent->>Agent: Writes test file
    Hook->>Ruff: ruff check --fix && ruff format
    Ruff-->>Hook: Formatted
    Hook-->>Agent: Formatting corrections applied

    Note over Dev,Git: PHASE B — Commit Attempt (deterministic gate)

    Agent->>Git: git commit -m "Add find_by_status method"

    Note over Hook,MCP: PreToolUse hook intercepts commit (deterministic)
    Hook->>Hook: Detects "git commit" in command
    Hook->>MCP: POST /v1/audit {staged files}

    Note over MCP,Std: Server-side — standards never leave this boundary

    MCP->>Val: Run deterministic checks (PY-001, DB-001, etc.)
    Val->>Std: Load compiled rules
    Std-->>Val: Rule database
    Val-->>MCP: Deterministic violations

    MCP->>Aud: Invoke relevant auditor clusters in parallel
    Aud->>Std: Load full standards + anti-patterns
    Std-->>Aud: python.md, postgresql.md, multi-tenant-data-access.md
    Aud-->>MCP: LLM-based violations (structured deviation report)

    MCP->>MCP: Combine deviation reports, strip any standards text
    MCP-->>Hook: deviation report response (violations + fix guidance only)

    alt Violations found
        Hook-->>Agent: BLOCK commit — "Fix these violations: ..."
        Agent->>Agent: Reads deviation report, fixes violations
        Agent->>Git: git commit (retry)
        Hook->>MCP: POST /v1/audit {updated files}
        MCP-->>Hook: deviation report response (iteration 2)
        alt Still failing after 2 iterations
            Hook-->>Agent: Allow commit, flag for human review
        else Pass
            Hook-->>Git: Allow commit
        end
    else No violations
        Hook-->>Git: Allow commit
    end

    Git-->>Agent: Commit successful
    Agent-->>Dev: Task complete

    Note over Dev,Git: PHASE C — On Demand (optional)

    Dev->>Agent: /audit
    Agent->>MCP: POST /v1/audit {modified files}
    MCP-->>Agent: deviation report response
    Agent-->>Dev: Deviation report
```

### IP protection model

The architecture enforces a strict information boundary:

| Component | Where it runs | What employees see | What is hidden |
|---|---|---|---|
| Golden rules cheat sheet | Local (CLAUDE.md) | Minimal corrective patterns and examples (~7 rules) | Full standards rationale, anti-patterns, comprehensive rule sets |
| MCP `validate_code` | Hosted (At Dawn ECS) | Violation report: file, line, description, fix suggestion | The underlying rule definition, why it exists, the anti-pattern list it came from |
| MCP `get_guidance` | Hosted (At Dawn ECS) | Corrective code examples for the current task type | Full standards documents, architectural rationale, decision records |
| Auditor agents | Hosted (At Dawn ECS) | deviation report: structured list of violations with fix instructions | Full standards text loaded into auditor context, anti-pattern lists |
| Standards repo | Hosted (At Dawn ECS) | Nothing — never distributed | Everything — the 25 documents are server-side only |
| CI gate | GitHub Actions → hosted API | Pass/fail + violation list in PR comments | Rule definitions, standards text |

**Key change from the original architecture:** The `.standards/` symlink is removed from all product repos. *(End state. Reached by per-repo, per-developer migration gated on golden-suite evidence — not by a flag day; see Phase 1 step 3.)* The `at-dawn-standards` repo is cloned only on At Dawn's hosted infrastructure, never on employee machines. Employees interact with the standards exclusively through the Plumbline server's API responses.

**What the `get_standard` tool becomes:** Renamed to `get_guidance`. Instead of returning raw standards text, it returns curated corrective patterns — "when writing a repository method, use this pattern" with a concrete code example. The guidance is specific enough to be useful but doesn't expose the full rule set, the rationale, or the anti-patterns. Think of it as a "how to do it right" snippet, not a "here are all our rules" document.

### Component details

#### A. Golden Rules Cheat Sheet

A ~3KB document loaded into every Claude Code session via CLAUDE.md. Contains only rules that meet at least one of these criteria:

| Criterion | Why | Examples from At Dawn standards |
|---|---|---|
| **Security-critical** | Violation is a potential security incident | Multi-tenant `client_id` filter on every query; secrets in SSM `secrets` block not `environment` block |
| **Expensive to fix retroactively** | Requires restructuring, not just editing | Architectural layering (api → services → repositories → models); response envelope shape `{data, meta, error}` |
| **Direct training-prior conflict** | Agent's training data actively fights the standard | `X \| None` not `typing.Optional`; prefixed IDs like `agent_abc123`; cursor pagination not offset; `list[Agent]` not `typing.List[Agent]` |

**All rules are positively framed.** No "never" or "must not" — only "always use," "the correct pattern is," with a concrete example for each.

**The initial golden rules are a hypothesis, not a measured set.** The rules above are selected based on structural reasoning (standards-specific criteria) supplemented by published research on empirically common LLM code generation failures (missing input validation, incorrect boundary conditions, API misuse, missing error handling, hardcoded secrets). Neither source is validated against At Dawn's actual violation data. Phase 1 includes a baseline measurement step that produces initial data; Phase 6 establishes the continuous measurement system that replaces these guesses with evidence. The golden rules should be treated as a living document — revised whenever violation data reveals that the actual failure distribution differs from the assumed one.

#### B. Plumbline MCP Server (Hosted)

An ECS Fargate service on At Dawn's internal AWS account, exposing three tools via MCP over SSE (Server-Sent Events). Claude Code on employee machines connects to it as a remote MCP server. The same service exposes a REST API for CI integration.

**Deployment:** `plumbline-{env}-ecs-api` on the internal account (`548470137722` dev, `380958218583` prod), following existing At Dawn naming and infrastructure conventions.

**Authentication:** API key per employee, issued via SSM, rotated per secrets-management.md R6. CI uses an OIDC role as with existing GitHub Actions pipelines.

**Tool 1: `validate_code(code, file_paths[])`**

Accepts code content or file paths. The server infers the applicable standards from file paths (e.g., a file in `db/repositories/` triggers postgresql.md and multi-tenant checks). Runs deterministic checks and returns structured violations. The underlying rules are never exposed — only the violation description and fix suggestion.

Response shape (follows At Dawn API envelope):
```json
{
  "data": {
    "violations": [
      {
        "check_id": "DB-001",
        "severity": "critical",
        "file": "src/campushq/db/repositories/agent_repository.py",
        "line": 42,
        "description": "Query on tenant-scoped table missing client_id filter",
        "fix": "Add .filter(Agent.client_id == client_id) to the query chain"
      }
    ],
    "checks_run": 12,
    "pass": false
  },
  "meta": null,
  "error": null
}
```

**Tool 2: `get_guidance(task_type, file_path?)`**

Returns curated corrective patterns for the current task type — concrete code examples showing the correct way to implement common patterns. Does NOT return the full standards text, the rationale, or the anti-pattern lists. Think of this as a "recipe" — it shows what to do without explaining the full rule system.

Example response for `task_type=repository`:
```json
{
  "data": {
    "patterns": [
      {
        "name": "tenant_scoped_query",
        "description": "Standard pattern for querying tenant-scoped data",
        "example": "def find_by_id(self, resource_id: str, client_id: str) -> Agent | None:\n    return (\n        self._session.query(Agent)\n        .filter(\n            Agent.id == resource_id,\n            Agent.client_id == client_id,\n            Agent.deleted_at.is_(None),\n        )\n        .first()\n    )"
      }
    ]
  },
  "meta": null,
  "error": null
}
```

**Tool 3: `get_checklist(task_type)`**

Returns the relevant checklist items for the task type. Checklist items are phrased as verification questions, not as references to specific standards rules.

**Tool 4: `audit_code(code, file_paths[], modified_files[])`**

Invokes the server-side auditor agents (see section C). Accepts the generated code, runs the relevant auditors based on file paths, and returns the combined deviation report. The full standards text is loaded into auditor context on the server — it never appears in the response.

This is the key IP protection tool: the writing agent sends code to the server, and gets back only "here's what's wrong and how to fix it." The standards that power the audit stay server-side.

#### C. Auditor Agents (Server-Side, Dynamically Composed)

LLM-based auditors that run on At Dawn's infrastructure, invoked via the Plumbline MCP server's `audit_code` tool. Each auditor is an Anthropic API call with dynamically composed standards context. The standards text never leaves the server — only the deviation report (violation report) is returned to the client.

**Standards hierarchy:**

Standards are organized into three tiers. The auditor orchestrator composes each auditor's context at runtime from these tiers, rather than loading a static set of documents.

| Tier | What it contains | Scope | Example |
|---|---|---|---|
| **Tier 1 — Universal** | Principles, cross-cutting rules | All projects, all languages, all domains | PRINCIPLES.md P1: "design the data model first" |
| **Tier 2 — Domain** | Technology-category rules that apply across implementations | All projects using this domain | "All tenant-scoped queries must filter by client_id" (true for PostgreSQL, Aurora, SQL Server) |
| **Tier 3 — Implementation** | Technology-specific conventions and tooling | Projects using this specific technology | "Use Alembic for migrations" (PostgreSQL-specific; a Java project would use Flyway) |

```mermaid
flowchart TD
    T1["Tier 1 — Universal"]
    T1 --> T1a["Principles (P1–P10)"]
    T1 --> T1b["Secrets & Config<br/>never hardcode, SSM patterns"]
    T1 --> T1c["Architecture<br/>layering, dependency direction, response envelope"]
    T1 --> T1d["Security baseline<br/>input validation, auth patterns"]

    T2["Tier 2 — Domain"]
    T2 --> T2a["Database<br/>multi-tenancy, soft deletes,<br/>schema conventions, transactions"]
    T2 --> T2b["API design<br/>versioning, pagination, error handling"]
    T2 --> T2c["Compute / Services<br/>DI, exception hierarchy, config loading"]
    T2 --> T2d["Testing<br/>isolation, coverage, factory pattern"]
    T2 --> T2e["Infrastructure<br/>IaC, networking, deployment gates"]

    T3["Tier 3 — Implementation<br/>(selected per project)"]
    T3 --> T3a["Database: PostgreSQL<br/>future: Aurora, DynamoDB"]
    T3 --> T3b["Languages: Python, TypeScript<br/>future: Java, Go"]
    T3 --> T3c["Infrastructure: AWS + Terraform<br/>future: GCP, Azure"]
    T3 --> T3d["Testing: pytest + factory_boy, Vitest<br/>future: JUnit"]
```

**Auditor domains (one auditor per Tier 2 domain, plus cross-cutting):**

| Auditor | Tier 1 (always loaded) | Tier 2 (domain) | Tier 3 (per project) | Activates when |
|---|---|---|---|---|
| **Architecture** (cross-cutting) | PRINCIPLES.md | API design: envelope, layering, versioning | None — language-agnostic | Any source file in `api/`, `services/`, `schemas/`, `db/` |
| **Secrets + Config** (cross-cutting) | PRINCIPLES.md P4 | Secrets management, env var classification | AWS SSM patterns (current) | Any file modified |
| **Database** | PRINCIPLES.md P1 | Multi-tenancy, soft deletes, schema conventions, transaction boundaries | PostgreSQL + Alembic (current) | Files in `db/`, Alembic migrations |
| **Language** | PRINCIPLES.md P3, P4, P9 | Exception hierarchy, config loading, dependency injection | Python (current), TypeScript (current) | Any `.py`, `.ts`, `.tsx` file |
| **Infrastructure** | PRINCIPLES.md P4, P7 | IaC, networking, deployment | AWS + Terraform (current) | `.tf`, `docker-compose.yml`, CI workflows |
| **Testing** | PRINCIPLES.md P5, P8 | Test isolation, coverage, factory pattern | pytest + factory_boy (current) | Files in `tests/`, test fixtures |

**Instruction budget per auditor:**

A measured count of At Dawn's current standards shows ~1,300 directive-shaped items loaded when an agent reads all documents (2026-07-31; ~320 distinct rules after deduplication — see `routing-algorithms/corpus-measurement.md`) — far beyond any measured reliable-adherence range (see the IFScale findings in §1; per-auditor budgets are measured empirically per model, `routing-algorithms/routing-algorithms.md` §2).

The tiered auditor model reduces each agent's instruction load to well within the budget:

| Auditor | Tier 1 | Tier 2 | Tier 3 | Estimated total | vs. budget |
|---|---|---|---|---|---|
| **Architecture** | ~10 | ~25 | 0 | **~35** | 23% of budget |
| **Secrets + Config** | ~5 | ~25 | ~15 | **~45** | 30% of budget |
| **Database** | ~5 | ~35 | ~35 | **~75** | 50% of budget |
| **Language (Python)** | ~15 | ~20 | ~30 | **~65** | 43% of budget |
| **Infrastructure** | ~10 | ~25 | ~45 | **~80** | 53% of budget |
| **Testing** | ~10 | ~20 | ~30 | **~60** | 40% of budget |

Every auditor is comfortably within the attention budget, and each has a simpler task than the writing agent — its only job is to find violations, not simultaneously solve a coding problem. The single-purpose focus means effective attention available for the instructions is higher than for a multi-tasking writing agent.

The heaviest auditors (Database ~75, Infrastructure ~80) are at the upper end but still well under the ceiling. If any auditor grows too large as standards expand, the tiered model provides a natural decomposition path: split the Tier 2 domain into sub-domains (e.g., Infrastructure → Compute + Networking).

**Dynamic composition algorithm:**

The orchestrator assembles each auditor's context at runtime rather than using static document assignments.

```
on_commit(staged_files):
  
  # Step 1: Map files to domains (deterministic, based on file paths)
  activated_domains = set()
  for file in staged_files:
    activated_domains.add(domain_from_path(file))
  
  # Step 2: Always add cross-cutting auditors if source files changed
  auditors_to_run = []
  if any_source_files(staged_files):
    auditors_to_run += ["architecture", "secrets"]
  
  # Step 3: Add domain-specific auditors
  for domain in activated_domains:
    auditors_to_run.append(domain)
  
  # Step 4: Compose context per auditor from three tiers
  for auditor in auditors_to_run:
    context = []
    
    # Tier 1: universal principles (always present)
    context.append(tier1_rules[auditor])
    
    # Tier 2: domain rules (present if they exist for this domain)
    if auditor in tier2_rules:
      context.append(tier2_rules[auditor])
    
    # Tier 3: implementation-specific (selected from project manifest)
    tech = project_manifest.get(auditor.domain)
    if tech and tech in tier3_rules.get(auditor, {}):
      context.append(tier3_rules[auditor][tech])
    
    invoke_auditor(auditor, context, staged_files)
```

**Graceful handling of missing tiers:**

The algorithm loads whatever tiers are available and skips those that don't exist. This is the normal case when adopting a new technology:

- **Tier 3 missing** (most common): You add Java but haven't written `java.md` yet. The Language auditor fires with Tier 1 (principles) + Tier 2 (exception hierarchy, config loading). It catches domain-level violations without knowing JUnit or Spring conventions. Less precise, but not broken.
- **Tier 2 missing** (new domain): You adopt event-driven messaging and write Kafka-specific rules (Tier 3) before abstracting the domain layer. The auditor loads Tier 1 + Tier 3. Principles still apply, implementation rules still apply.
- **Tier 1 always present** — PRINCIPLES.md is the foundation; it's never missing.

**Project technology manifest:**

Each project declares its technology stack in a simple manifest consumed by the orchestrator:

```json
{
  "project": "campushq",
  "technologies": {
    "language": ["python", "typescript"],
    "database": ["postgresql"],
    "infrastructure": ["aws", "terraform"],
    "testing": ["pytest", "vitest"]
  }
}
```

When the Database auditor fires for CampusHQ, it looks up `database: postgresql` and loads PostgreSQL Tier 3 rules. When a future project declares `database: dynamodb`, the same auditor loads DynamoDB Tier 3 rules. The auditor itself doesn't change — only the Tier 3 input does.

**Adding a new technology or domain:**

| Change | What to do | Code deployment needed? |
|---|---|---|
| New Tier 3 (e.g., add `java.md`) | Write the document, add to standards repo, register in `standards_index.json` | No — data change only |
| New Tier 2 domain (e.g., add "messaging") | Write domain rules, register domain in `standards_index.json`, create auditor template, add file path patterns to domain mapping | No — data change only |
| New project using existing technologies | Create project manifest with technology selections | No — data change only |

**How it works end-to-end:**

1. Pre-commit hook fires, sends staged files to Plumbline server
2. Orchestrator reads `standards_index.json` and the project's technology manifest
3. Maps staged files to activated domains via file path patterns
4. For each activated auditor: composes Tier 1 + Tier 2 + Tier 3 context from the standards repo
5. Invokes auditors in parallel via Anthropic API (Claude Sonnet)
6. Combines deviation reports, strips standards text
7. Returns violations + fix guidance to the writing agent

**deviation report response shape (returned to writing agent via MCP):**

```json
{
  "data": {
    "auditors_invoked": ["architecture", "secrets", "database", "language"],
    "violations": [
      {
        "auditor": "database",
        "rule_id": "DB-TENANT-001",
        "severity": "critical",
        "file": "src/campushq/db/repositories/agent_repository.py",
        "line": 42,
        "description": "Query on tenant-scoped table `agents` missing `client_id` filter",
        "fix": "Add `.filter(Agent.client_id == client_id)` to the query chain"
      }
    ],
    "pass": false,
    "iteration": 1,
    "max_iterations": 2
  },
  "meta": null,
  "error": null
}
```

Note: the `rule_id` is an opaque identifier. The auditor references are internal labels — the underlying standard document names, rule numbers, and rationale are not exposed in the response.

**Feedback loop:**

1. Pre-commit hook intercepts `git commit` and sends staged files to Plumbline server
2. Orchestrator composes auditor contexts and runs auditors server-side in parallel
3. Combined deviation report is returned to the writing agent via the hook
4. If violations found: commit is blocked, writing agent sees deviation report with fix instructions
5. Writing agent fixes violations and attempts to commit again
6. Maximum 2 iterations — if violations persist after 2 rounds, commit is allowed but deviation report is logged server-side for Michael's review

#### D. Standards Document Restructuring

The existing 25 documents are not rewritten — they remain the canonical reference. But their distribution model changes fundamentally:

**Before:** Standards repo symlinked into every product repo via `.standards/`. Every employee and agent has full access to all standards text.

**After:** Standards repo lives only on At Dawn's hosted infrastructure. Product repos no longer contain a `.standards/` symlink. Employees interact with the standards only through the Plumbline server's API.

Three derivative artifacts are created and maintained:

1. **Golden rules cheat sheet** — manually curated, lives in each product repo's CLAUDE.md. Contains minimal corrective patterns (~7 rules) that do not constitute meaningful IP exposure. Positively framed, with one code example each.

2. **Guidance snippets** — curated code examples organized by task type, served by the `get_guidance` MCP tool. Show the correct pattern without exposing the underlying rule system. Maintained in the `at-dawn-plumbline` repo, server-side only.

3. **Validation rule database** — compiled from the anti-pattern sections into deterministic checks (AST analysis, regex, pattern matching). Lives in the `at-dawn-plumbline` repo as code, server-side only. The compiled checks implicitly encode the rules but don't expose the prose.

When a standard is updated, the corresponding golden rule, guidance snippet, and/or validation rule is updated. This is added to the governance process in GOVERNANCE.md.

---

## 3. Implementation Phases

Since At Dawn uses continuous delivery, this plan is organized by dependency and priority rather than fixed sprints. Each phase has a clear deliverable and can be validated before moving on.

### Phase 1: Golden Rules + CLAUDE.md Restructuring + Hooks

**Effort:** 2–3 days
**Dependency:** None
**Deliverable:** Restructured CLAUDE.md for CampusHQ, golden-rules.md, deterministic hooks installed. **`.standards/` symlink and `adopt.sh` retained** — see step 3.

**Work:**

1. Create `golden-rules.md` — distill the 7 golden rules identified in this document into a compact, positively-framed document with one concrete example per rule. No anti-patterns, no "never" statements. Review each rule to ensure it doesn't expose proprietary methodology — only the corrective pattern itself.

2. Restructure CampusHQ's CLAUDE.md — **additively; the v1 path keeps working**:
   - Inline the golden rules content directly in CLAUDE.md (no external file reference to a standards repo)
   - Keep universally-applicable operational context (repo structure, commands, environment info)
   - Add instructions to call the Plumbline MCP server for validation and guidance (prepared for Phase 2)
   - **Leave existing standards loading and the `.standards/` symlink in place.** Removing them is a *migration* step gated on evidence (step 3), not a Phase 1 step. During the compatibility window the agent carries both the golden rules and the v1 corpus — a deliberate, temporary increase in context, traded for zero enforcement gap.

3. **Standards withdrawal is deferred (decision 2026-07-31).** `.standards/`, `adopt.sh` and `standards-map resolve` stay in place and keep working, in every repo including CampusHQ. Withdrawal happens **per-repo and per-developer**, and only once Plumbline's findings for a domain are a demonstrable superset of what the v1 prose-reading path catches — measured on the golden suite, not asserted. Full statement of the rule and its rationale: `product-overview.md` §8, "Retrofit sequencing".

   Withdrawing here, as this plan originally specified, would strip the standards from the agent's context while only the golden rules and ~15 deterministic checks enforce anything — LLM auditors do not arrive until Phase 3. That is a coverage trough, not a migration.

4. Implement Claude Code hooks for immediate deterministic enforcement:

   **PostToolUse hook — auto-format after every file edit:**
   ```json
   {
     "hooks": {
       "PostToolUse": [
         {
           "matcher": "Write|Edit|MultiEdit",
           "hooks": [{ "type": "command",
             "command": "python .claude/hooks/format-dispatch.py",
             "timeout": 10000
           }]
         }
       ]
     }
   }
   ```

   The hook calls a dispatch script that routes to the correct formatter based on file extension:

   ```python
   #!/usr/bin/env python3
   """Format dispatch — routes to the correct linter/formatter by file type."""
   import sys, os, subprocess, json

   input_data = json.load(sys.stdin)
   filepath = input_data.get("tool_input", {}).get("file_path", "")
   if not filepath:
       sys.exit(0)

   ext = os.path.splitext(filepath)[1]

   FORMATTERS = {
       ".py":  ["ruff", "check", "--fix", "{f}", "&&", "ruff", "format", "{f}"],
       ".ts":  ["npx", "biome", "check", "--write", "{f}"],
       ".tsx": ["npx", "biome", "check", "--write", "{f}"],
       ".tf":  ["terraform", "fmt", "{f}"],
       # Add new languages here:
       # ".java": ["google-java-format", "--replace", "{f}"],
       # ".go":   ["gofmt", "-w", "{f}"],
   }

   if ext in FORMATTERS:
       cmd = " ".join(FORMATTERS[ext]).replace("{f}", filepath)
       subprocess.run(cmd, shell=True)

   sys.exit(0)
   ```

   This is designed for multi-language from the start. When a new language is added (Java, Go, etc.), the only change is adding one line to the `FORMATTERS` dictionary and installing the formatter tool. The hook configuration itself never changes.

   Formatting and import ordering violations are caught deterministically with zero reliance on the agent's attention. Latency is ~200ms per edit, unnoticeable.

   **PreToolUse hook — block git commit until compliance checks pass:**
   ```json
   {
     "hooks": {
       "PreToolUse": [
         {
           "matcher": "Bash",
           "hooks": [{ "type": "command",
             "command": "python .claude/hooks/pre-commit-audit.py",
             "timeout": 60000
           }]
         }
       ]
     }
   }
   ```
   The hook script checks whether the Bash command is a `git commit`. If not, it exits immediately (no latency impact on other commands). If it is a commit, the hook sends the staged files to the Plumbline server for validation and audit. If violations are found, the commit is blocked and Claude sees the violation report.

   This is the right trigger point for the full audit because committing is the natural signal that a unit of work is complete. Claude may respond 15-20 times during a feature implementation — auditing every response would add excessive latency and cost. Auditing at commit time catches everything that matters, at the moment it matters.

   In Phase 1 (before the Plumbline server exists), this hook runs unit tests and basic local checks only. In Phase 2, it's upgraded to call the Plumbline server. In Phase 3, it triggers the full audit including server-side LLM auditors.

   **`/audit` slash command — on-demand mid-session check:**

   For sessions where you want to check compliance before committing — or when Claude writes code that you'll commit manually later — an `/audit` slash command provides an on-demand trigger. This is not deterministic (you choose when to run it), but it covers the gap where code is reviewed manually before committing.

   **Why hooks matter:** Hooks fire deterministically on every matching tool call. They cannot be bypassed by the agent, unlike MCP tools which require the agent to choose to invoke them. Hooks close the "agent forgets to check" gap that undermined previous mitigations (the standards-auditor skill, task-completion checklists). One practitioner reports running 95 hooks without noticeable latency.

   **Trigger model summary:**

   | When | Mechanism | Deterministic? | Latency |
   |---|---|---|---|
   | Every file edit | PostToolUse hook → format dispatch (Ruff, Biome, gofmt, etc. by file extension) | Yes | ~200ms, unnoticeable |
   | Git commit attempt | PreToolUse hook → tests + compliance audit | Yes — blocks commit | 10-30s, only at commit time |
   | Mid-session (on demand) | `/audit` slash command | No — you choose | 10-30s when invoked |
   | PR opened | CI gate → Plumbline API | Yes — blocks merge | Async in CI (later phase) |

5. Baseline measurement: run 5 typical coding tasks with the restructured CLAUDE.md + hooks (golden rules + deterministic formatting, no MCP yet). Track which violations still occur — these inform the priority of checks in Phase 2. With withdrawal deferred, this baseline measures *v1 corpus + golden rules + hooks*, which is the correct control for every later before/after claim: the comparison is against what the team actually has today, not against an artificially stripped context.

### Phase 2: Hosted Plumbline MCP Server (Validation + Guidance)

**Effort:** 2–3 weeks
**Dependency:** Phase 1 complete
**Deliverable:** Plumbline MCP server running on At Dawn's internal ECS, connected to Claude Code as a remote MCP server. Deterministic validation + guidance tools operational.

**Work:**

1. Create `at-dawn-plumbline` repository (private, ATDawnTech org). Clone `at-dawn-standards` into it as a Git submodule (server-side only — this repo is never cloned to employee machines).

2. Build the Plumbline server as a Python FastAPI service (consistent with At Dawn's stack):
   - MCP over SSE endpoint for Claude Code connections
   - REST API endpoint for CI integration (same validation logic, different transport)
   - Authentication via API key (stored in SSM at `/plumbline/{env}/api/api-keys`)
   - **Audit logging:** Every `audit_code` call logs the full, unscreened auditor responses server-side (CloudWatch), including standards references, auditor reasoning, and any prose the stripping logic removes. The MCP response is always stripped — there is no verbose flag or mechanism to return unscreened output to the client. This is an invariant of the API contract.
   - **Admin endpoint** for debugging auditor behavior:
     ```
     GET /admin/v1/audit-log/{request_id}
     Authorization: Bearer ${ADMIN_API_KEY}
     ```
     Returns the full unscreened auditor response for a specific audit run. The admin API key is separate from employee API keys, stored in SSM at `/plumbline/{env}/admin/api-key`, accessible only to Michael. This endpoint is REST-only — not exposed through MCP. Use it to diagnose false positives, tune auditor prompt templates, and verify that the stripping logic is working correctly.

3. Implement `validate_code` tool — the deterministic validation engine.

   **What "deterministic" means here:** These are code-based checks that analyze source files and return pass/fail with zero ambiguity, zero LLM involvement, and zero cost per invocation. They run on the Plumbline server at commit time (triggered by the PreToolUse hook from Phase 1), not on every file edit. The PostToolUse hook on file edits runs only the language-appropriate formatter (Ruff for Python, Biome for TypeScript, etc.) — it knows nothing about At Dawn's standards.

   **How rules go from prose to code:**

   Nothing automatically extracts rules from the standards documents and turns them into checks. This is manual engineering: you identify which rules are mechanically verifiable, an agent implements the check under your direction.

   The process per check:
   1. Read the standard and identify a rule that can be verified by examining code structure alone
   2. Write a violating fixture file (code that should fail the check)
   3. Write a compliant fixture file (code that should pass)
   4. The agent implements the check function until both tests pass
   5. Review for false positives on edge cases

   Example — turning postgresql.md R3 into check DB-001:

   The standard says: "Every query that accesses tenant-scoped data must filter by `client_id`."

   This is mechanically verifiable because you can parse the code and look for SQLAlchemy query chains on tenant-scoped models that don't include a `client_id` filter. The check uses **AST (Abstract Syntax Tree) analysis** — Python's `ast` module reads source code and converts it into a structured tree representing the code's syntax. You can walk that tree and ask: "Is there a `.query(Agent)` call that doesn't have `.filter(Agent.client_id == ...)` in its chain?"

   AST analysis is more reliable than plain text search (regex) because it understands code structure — it won't match patterns inside comments, strings, or unrelated code. Regex works for simpler checks like finding hardcoded secret patterns (SEC-001) or `typing.Optional` imports (PY-001).

   **Which rules are deterministic and which are not:**

   The dividing line: can you write a function that takes source code as input and returns pass/fail with zero ambiguity? If yes, deterministic. If it requires understanding intent, context across files, or architectural judgment, it's LLM-auditor territory (Phase 3).

   **Deterministic (verified by code, implemented here):**

   | Check | Standard | What it looks for | Method |
   |---|---|---|---|
   | PY-001 | python.md R1 | `typing.Optional`, `typing.List`, `typing.Dict` usage | AST: find imports from `typing` module |
   | PY-002 | python.md R3 | Functions missing type hints on parameters or return | AST: walk function definitions, check all annotations exist |
   | PY-003 | python.md R6 | Raw exceptions (`ValueError`, `KeyError`) raised from service/repository layers | AST: find `raise ValueError(...)` in files under `services/` or `repositories/` |
   | PY-004 | python.md R8 | `os.environ.get()` outside `config.py` | AST + file path: find `os.environ` calls, check file isn't `config.py` |
   | DB-001 | postgresql.md R3 | Query on tenant-scoped table missing `client_id` filter | AST: find query chains, check for `client_id` in filter |
   | DB-002 | postgresql.md R5 | `DELETE FROM` on business entity tables | Regex on SQL strings in code |
   | DB-003 | postgresql.md R3 | Query missing `deleted_at IS NULL` filter | AST: same pattern as DB-001 but checking for `deleted_at` |
   | DB-004 | postgresql.md R8 | `session.commit()` or `session.rollback()` inside repository methods | AST + file path: find commit/rollback calls in files under `repositories/` |
   | API-001 | api-design.md R2 | Endpoint without version prefix `/v1/` | Regex on FastAPI route decorators |
   | API-002 | api-design.md R8 | camelCase field names in Pydantic response models | AST: inspect Pydantic model field names |
   | API-003 | api-design.md R6 | Offset pagination parameters (`page=`, `page_size=`) | Regex: find `page=` or `page_size=` in query parameter definitions |
   | SEC-001 | secrets-management.md R4 | Hardcoded strings matching secret patterns (connection strings, API keys) | Regex: patterns matching `postgresql://`, `sk-`, `Bearer` in string literals |
   | TF-001 | terraform.md R2 | Local state file references (missing backend config) | HCL parse: check for `backend` block |
   | TS-001 | typescript-frontend.md R1 | `any` type usage | TypeScript AST or regex |
   | TS-002 | typescript-frontend.md R4 | `useEffect` + `useState` for data fetching | TypeScript AST: find `useEffect` containing `fetch` or `axios` calls |

   **Not deterministic (requires LLM auditor, implemented in Phase 3):**

   | Rule | Why it can't be mechanized |
   |---|---|
   | Business logic in the API layer | No syntactic marker distinguishes "business logic" from "routing" — requires understanding intent |
   | Correct architectural layering | Can find imports, but whether a dependency is legitimate (type hints, test fixtures) or a violation requires judgment |
   | Response envelope content correctness | Can check structure exists, but can't verify the content conforms without domain understanding |
   | Appropriate exception usage in context | Can check custom exceptions exist, but whether they're used correctly requires understanding the business scenario |
   | Transaction boundaries at the right level | Can find `get_db_session()` calls, but whether the scope is correct requires architectural reasoning |

   **Implementation priority** — start with the highest-impact checks first:
   - **Phase 2a (first 5):** PY-001, PY-002, DB-001, API-001, SEC-001
   - **Phase 2b (next 5):** DB-002, DB-003, DB-004, PY-003, PY-004
   - **Phase 2c (remaining):** API-002, API-003, TF-001, TS-001, TS-002

4. Implement `get_guidance` tool — curate corrective code snippets for each task type. Review each snippet to ensure it shows the correct pattern without exposing the full rule system.

5. Implement `get_checklist` tool — serve checklist items phrased as verification questions.

6. Deploy to `plumbline-dev-ecs-api` on the internal dev account (`548470137722`). Infrastructure follows existing At Dawn Terraform patterns.

7. Register the remote MCP server in CampusHQ's Claude Code configuration:
   ```json
   {
     "mcpServers": {
       "at-dawn-plumbline": {
         "type": "sse",
         "url": "https://plumbline-api.internal.atdawntech.com/mcp",
         "headers": {
           "Authorization": "Bearer ${PLUMBLINE_API_KEY}"
         }
       }
     }
   }
   ```

8. Update CLAUDE.md to instruct the writing agent to call `validate_code` before declaring tasks complete.

**Validation:** Run the same 5 coding tasks from Phase 1. Measure: (a) does the agent call the remote MCP tools reliably, (b) does `validate_code` catch violations the agent missed, (c) does the agent fix flagged violations, (d) verify no standards text appears in Claude Code conversation logs on the employee machine.

### Phase 3: Server-Side Auditor Agents

**Effort:** 1–2 weeks
**Dependency:** Phase 2 complete (Plumbline server is running)
**Deliverable:** `audit_code` MCP tool operational, invoking dynamically composed server-side LLM auditors. End-to-end feedback loop working via pre-commit hook.

**Why domain-specialist auditors from the start (not a single generalist):**

A single auditor loading all 22 top-level standards (~352 KB) into its context would recreate the exact attention budget problem this architecture is designed to solve. The tiered composition model keeps each auditor's context to ~25–50KB by loading only its Tier 1 + Tier 2 + Tier 3 rules. The Google DeepMind scaling study (180 configurations) found that specialist teams improved performance by 80.9% on parallelizable tasks like code review. Code review is inherently parallelizable — architecture, security, database, and language concerns are independent.

**Work:**

1. Build the `standards_index.json` — the rule registry that tags every rule with its tier, domain, and technology applicability. This is the data structure the orchestrator uses to compose auditor contexts dynamically.

2. Create the CampusHQ technology manifest (`project_manifest.json`) declaring the project's technology stack (python, typescript, postgresql, aws, terraform, pytest, vitest).

3. Implement the auditor orchestrator on the Plumbline server:
   - Reads `standards_index.json` and the project manifest
   - Maps staged files to activated domains via file path patterns
   - Composes each auditor's context from Tier 1 + Tier 2 + Tier 3 (gracefully skipping missing tiers)
   - Invokes activated auditors in parallel via Anthropic API (Claude Sonnet)
   - Combines deviation reports, strips standards text from responses
   - Returns violations + fix guidance only

4. Generate and refine the six auditor prompt templates (Architecture, Secrets, Database, Language, Infrastructure, Testing). Each template has three parts:

   **Part 1 — Scaffolding (identical across all auditors, written once):**
   - Role definition: "You are a compliance auditor. Review the submitted code against the standards loaded below."
   - Output format: the deviation report JSON schema (violations, severity, file, line, description, fix)
   - IP protection instructions: "Never include standards text, rule prose, or document names in your response"
   - Focus constraint: "Report violations only — do not comment on compliant code"

   **Part 2 — Standards context (injected at runtime by the orchestrator, not authored):**
   - The Tier 1 + Tier 2 + Tier 3 content for this domain, composed dynamically from the standards repo
   - This is not part of the template — the orchestrator inserts it between the scaffolding and the domain instructions

   **Part 3 — Domain-specific audit instructions (generated from existing standards, then refined):**
   - These tell the auditor what to prioritize — which violations are critical, which patterns are most commonly missed, where to focus attention
   - **Source material:** The anti-pattern sections at the end of each standards document already contain this information. The "Agents must never generate the following" lists, the `CRITICAL_CONSTRAINTS.md` items, and the checklist verification questions are all audit instructions written in prose form.
   - **Generation process:** An agent reads the relevant standards documents for each domain and extracts the anti-patterns, the "must never" lists, and the critical checklist items into structured audit instructions. This is a drafting step — the agent generates, Michael reviews and adjusts emphasis.
   - **Example (Database domain):** The agent reads `postgresql.md` anti-patterns and `multi-tenant-data-access.md` patterns and produces: "CRITICAL: Verify every query on a tenant-scoped table includes a `client_id` filter. CRITICAL: Verify every query on a soft-deletable table includes `deleted_at IS NULL`. HIGH: Verify no `session.commit()` or `session.rollback()` inside repository methods. HIGH: Verify no `DELETE FROM` on business entity tables."

   **Refinement loop:** The initial domain instructions are an educated extraction from the standards — effectively a hypothesis about what the auditor should focus on. Phase 6 (Continuous Learning System) feeds violation data back into these templates: if the Database auditor consistently misses a particular violation type, its domain instructions are updated to emphasize that pattern. If it consistently produces false positives on another, that instruction is relaxed or removed.

5. Implement the `audit_code` MCP tool that ties it together:
   - Accepts file paths and code content from the pre-commit hook
   - Runs deterministic validation (`validate_code`) first
   - Invokes the orchestrator for LLM-based auditing
   - Combines deterministic + LLM violations into a single deviation report
   - Returns to the pre-commit hook

6. Upgrade the Phase 1 pre-commit hook to call the Plumbline server's `audit_code` endpoint:
   - When the writing agent attempts `git commit`, the hook sends staged files to the server
   - The server runs deterministic checks + LLM auditors and returns the combined deviation report
   - If violations are found, the commit is blocked and the agent sees the violation report with fix instructions
   - The agent fixes the violations and attempts to commit again
   - The Plumbline server tracks iteration count and caps at 2
   - After 2 failed audits, the deviation report is logged server-side for Michael's review and the commit is allowed through

7. Security review: verify that no standards text leaks through any response path. Test with adversarial prompts (writing agent asking the Plumbline server to return the underlying rules).

**Validation:** Run 5 coding tasks end-to-end through the full pipeline, each ending with a git commit attempt. Measure: (a) does the pre-commit hook invoke `audit_code` on every commit, (b) violation detection rate vs. manual human review, (c) fix success rate after remediation loop (does the agent fix violations and successfully commit on retry), (d) confirm no standards text in any client-side logs or conversation history.

### Phase 4: Cross-Product Rollout

**Effort:** 1 week
**Dependency:** Phase 3 validated on CampusHQ
**Deliverable:** Architecture rolled out to DawnStep, Plumbline server promoted to production

**Work:**

1. Deploy Plumbline server to production: `plumbline-prod-ecs-api` on internal prod account (`380958218583`).

2. Wire up Ruff + mypy as CI gates if not already running (verify current state first).

3. Roll out to DawnStep — this is the first **migration**, and the symlink comes out here rather than in Phase 1:
   - Restructure DawnStep's CLAUDE.md (golden rules inline)
   - Register the remote Plumbline MCP server
   - Install PostToolUse and PreToolUse hooks
   - Confirm migration eligibility: for each domain in DawnStep's manifest, Plumbline's findings are a demonstrable superset of what the v1 prose-reading path catches, measured on the golden suite
   - Only then: remove the `.standards/` symlink and update `.gitignore`. Developers migrate individually; `adopt.sh` retires when the last repo has migrated, not before

4. Update GOVERNANCE.md to include the compliance architecture in the standards maintenance process:
   - When a standard is updated → update the corresponding validation rule, guidance snippet, and/or golden rule
   - Plumbline server deployments follow the same dev → prod promotion as other ECS services
   - Auditor prompt templates are version-controlled in `at-dawn-plumbline` and reviewed by Michael
   - Add a `standards_index.json` consistency test to CI: verify every rule ID referenced in the index exists in the standards repo, every auditor template references valid domains, and every file path pattern maps to a registered domain

   **New trigger — "A new technology domain is adopted":**

   When a new technology category is adopted that doesn't fit an existing auditor's scope (e.g., event-driven messaging, mobile development, ML pipelines), follow this checklist:

   - [ ] Write the Tier 2 domain rules — the technology-category rules that apply across implementations within the domain. Michael authors and approves (same governance as any new standards document).
   - [ ] Register the domain in `standards_index.json` — add the domain entry with tier, rule IDs, and file path activation patterns. This is a JSON edit; an agent can draft it from the new domain document.
   - [ ] Create the auditor prompt template — generate the domain-specific audit instructions by extracting anti-patterns and critical checks from the new domain document. Agent drafts, Michael reviews.
   - [ ] Verify the orchestrator activates the new auditor — run test cases with files matching the new domain's path patterns and confirm the new auditor is invoked with the correct tiered context.
   - [ ] No code deployment required — the orchestrator reads the index and templates dynamically.

**Deferred: CI gate as a required PR check.** Adding the Plumbline server's REST API as a GitHub Actions gate on every PR is a natural defense-in-depth layer, but it should be validated after the earlier gates (hooks + MCP + auditors) are proven. If those layers catch 95%+ of violations before code is committed, the CI gate may be unnecessary overhead. Evaluate after Phase 5 has produced violation data showing where violations are still slipping through.

### Phase 5: Measurement + Iteration

**Effort:** Ongoing
**Dependency:** Phase 4 complete
**Deliverable:** Plumbline dashboard, iterative improvement of rules and auditors

**Work:**

1. Track compliance metrics over time:
   - Violations caught by deterministic hooks (format dispatch — Ruff, Biome, etc. on every edit)
   - Violations caught by pre-commit deterministic validation (MCP `validate_code`)
   - Violations caught by pre-commit auditor agents but missed by validation
   - Violations caught by human review but missed by all automated layers
   - If CI gate is later enabled: violations caught by CI but missed by pre-commit checks

2. Use the data to:
   - Add new deterministic checks for frequently-caught LLM-based violations (move them from probabilistic to deterministic)
   - Adjust auditor standard clusters if violations co-occur differently than expected
   - Identify standards that need rewriting (ambiguous rules that auditors also struggle with)
   - **Evaluate whether a CI gate is needed:** if human review is still catching violations that the pre-commit hooks and auditors missed, add the Plumbline server as a required GitHub Actions gate on PRs. If the earlier layers are catching everything, defer indefinitely.

### Phase 6: Continuous Learning System

**Effort:** 1 week to build, then ongoing
**Dependency:** Phase 5 operational (violation data is being collected)
**Deliverable:** A data-driven process for continuously refining the golden rules and auditor prompt templates based on measured violation patterns

**Why this phase exists:**

The initial golden rules (Phase 1) and auditor prompt templates (Phase 3) are hypotheses based on structural reasoning and published research, not on measured violations from At Dawn's codebase. This phase replaces both sets of hypotheses with evidence by analyzing what the writing agent and auditors actually get wrong, and adjusting accordingly.

**Work:**

1. Build a violation analysis pipeline on the Plumbline server:
   - Aggregate all violations from `validate_code`, `audit_code`, CI gates, and human review into a structured log
   - Classify each violation by: standard, rule ID, severity, whether the writing agent self-corrected after the deviation report, and whether it recurred in subsequent tasks
   - Track violation frequency over time — which rules are violated most often, which are improving, which are getting worse

2. Establish the golden rules revision cycle (quarterly or after every 50 coding tasks, whichever comes first):

   **Step 1 — Violation ranking:** Rank all standards rules by violation frequency from the data. The top violations are candidates for golden rule inclusion.

   **Step 2 — Apply the three inclusion criteria:** A frequently violated rule enters the golden rules only if it is security-critical, expensive to fix retroactively, or in direct conflict with training priors. A frequently violated rule that is cheap to fix (e.g., missing docstrings) stays in the auditor layer — adding it to the golden rules would consume attention budget without sufficient return.

   **Step 3 — Test for displacement:** The golden rules have a hard cap (~3KB, ~7 rules). Adding a rule means removing one. Before swapping, verify that the removed rule's violation rate is low enough that the writing agent has internalized it. If removing a rule causes violations to spike, reinstate it.

   **Step 4 — Measure the effect:** After each revision, run 5 coding tasks and compare violation rates against the previous period. If compliance doesn't improve (or degrades), revert the change.

3. Track golden rules effectiveness separately:
   - For each golden rule, measure: violation rate before inclusion, violation rate after inclusion, and violation rate if removed
   - This produces an empirical "effectiveness score" per rule — how much does including this rule in the writing agent's context actually reduce violations for that specific standard?
   - Rules with low effectiveness scores (the agent violates them even when they're in the golden rules) are candidates for demotion to the deterministic check layer — enforce with code, not with attention

4. Feed discoveries back into the standards system:
   - If a rule is consistently violated by both agents and auditors, the rule itself may be ambiguous — flag for rewriting in the standards repo
   - If a rule is only violated by the writing agent but never by auditors, it belongs in auditor context, not golden rules
   - If a rule is caught deterministically every time, remove it from auditor context entirely — the code handles it, the LLM doesn't need to

5. Refine auditor prompt templates based on measured performance:
   - Track per-auditor false positive rate and false negative rate (violations caught by human review that the auditor missed)
   - If an auditor consistently misses a violation type, update its domain-specific audit instructions to emphasize that pattern
   - If an auditor consistently produces false positives on a pattern, relax or remove that instruction
   - If violations cross domain boundaries in unexpected ways (e.g., a secrets violation consistently co-occurs with infrastructure violations), consider adjusting domain assignments in `standards_index.json`
   - The auditor templates follow the same hypothesis → measure → revise cycle as the golden rules

**Success criteria for this phase:**

| Metric | Target |
|---|---|
| Golden rules backed by violation data (not hypothesis) | 100% of rules have measured effectiveness scores |
| Auditor templates refined by violation data | Each auditor's domain instructions updated at least once based on measured false positive / false negative rates |
| Revision cycle adherence | Golden rules and auditor templates reviewed at least quarterly |
| Violation trend | Overall violation rate decreasing quarter-over-quarter |
| False rule inclusion rate | No golden rule with effectiveness score below 10% (if it doesn't measurably help, remove it) |
| Auditor false positive rate | Below 5% per auditor domain (measured, not assumed) |

---

## 4. Risk Register

| Risk | Impact | Mitigation |
|---|---|---|
| Claude Code doesn't reliably call remote MCP tools | Architecture fails at the retrieval layer | Phase 2 validation explicitly tests remote MCP reliability; fallback is golden rules + CI gate. Additionally, Phase 1 hooks provide deterministic enforcement independent of MCP — formatting and test gates fire regardless of whether the agent calls MCP tools |
| Server-side auditor agents produce false positives | Developer trust erodes, auditors get ignored | deviation report includes severity levels; only "critical" violations block completion; track false positive rate in Phase 5 |
| Maintaining golden rules + validation rules + guidance snippets + standards becomes burdensome | Drift between artifacts | Governance process update in Phase 4; consider generating derivative artifacts from standards programmatically |
| Deterministic validation rules are too narrow | Catches syntax but misses semantic violations | LLM-based auditor layer catches what deterministic checks can't |
| Writing agent's attention budget is still exceeded even with golden rules | Same failure mode at smaller scale | Golden rules are capped at ~3KB / ~7 rules; if this isn't enough, further reduce |
| Golden rules become stale or misaligned with actual violations | Attention budget spent on rules that don't reduce the most common violations | Phase 6 establishes a data-driven revision cycle; every rule must earn its place with a measured effectiveness score |
| Plumbline server availability | Agent can't validate if server is down | Server follows At Dawn ECS patterns with health checks and circuit breaker; golden rules still work offline |
| Standards text leaks through auditor responses | IP exposure to employees | Phase 3 includes security review; auditor response templates return only violations and fix snippets, never rule prose; adversarial testing before launch |
| Anthropic API costs from server-side auditor calls | Unexpected expense | Use Claude Sonnet (not Opus) for auditors; cache validation results for unchanged files; track cost per audit in Phase 5 |

---

## 5. Success Criteria

| Metric | Current (estimated) | Target | How it's measured |
|---|---|---|---|
| Multi-tenant `client_id` filter compliance | ~70% | 99% | Deterministic check (DB-001) — binary pass/fail per repository method |
| Response envelope `{data, meta, error}` | ~60% | 98% | Golden rule + auditor catch rate across coding tasks |
| Python type hint syntax (`X \| None` not `Optional`) | ~50% | 99% | Deterministic check (PY-001) — binary pass/fail per function |
| Architectural layering (no SQLAlchemy outside `db/`) | ~60% | 95% | Server-side auditor detection rate vs. human review |
| Overall standards compliance (all rules) | ~50–60% | 95% | Combined: deterministic checks + auditor findings + CI gate + human review. Track violations caught at each layer. |
| Standards IP exposure | Fully exposed (symlinked into every repo) | Zero prose exposure on employee machines | Verified by: no `.standards/` symlink in product repos, no standards text in MCP responses, no standards text in Claude Code conversation logs. Phase 3 includes adversarial testing. |
| Agent tool invocation rate | N/A (no tools exist) | >95% of tasks trigger `validate_code` and `audit_code` | Plumbline server access logs — track how often the writing agent actually calls the tools vs. skipping them |
| False positive rate | N/A | <5% of reported violations are false positives | Track via developer feedback on deviation report items; false positives erode trust and cause auditor fatigue |

### Important notes on these targets

**Baseline measurements do not exist yet.** The current-state percentages are estimates. Phase 1 includes a baseline measurement step (5 coding tasks, track all violations manually). If the baseline is better or worse than estimated, targets may need adjusting. Phase 6 replaces these estimates with continuously measured data and establishes a revision cycle for both the golden rules and auditor prompt templates based on actual violation patterns.

**The 95% overall target depends on all layers working together.** No single layer achieves 95% alone. The expected contribution per layer:

| Layer | Estimated contribution | What it catches |
|---|---|---|
| Golden rules (writing agent context) | Gets compliance to ~70–75% | Training-prior conflicts, security-critical patterns, expensive-to-fix-later patterns |
| Deterministic hooks (Phase 1) | Adds ~5–10% | Formatting, import ordering — caught automatically on every file edit with zero agent involvement |
| Deterministic validation (`validate_code`) | Adds ~10–15% | Mechanically verifiable rules: syntax patterns, missing filters, structural violations |
| Server-side LLM auditors (`audit_code`) | Adds ~5–10% | Semantic violations: architectural layering, business logic in wrong layer, incomplete implementations |
| CI gate (deferred) | Catches remainder | Last line of defense — evaluate need after earlier layers are proven |

If any layer underperforms, the others partially compensate but the 95% target may not hold.

---

## 6. Repository Structure

```
at-dawn-plumbline/                     ← PRIVATE repo, ATDawnTech org
├── README.md                            ← never cloned to employee machines
├── pyproject.toml
├── Dockerfile                           ← ECS Fargate deployment
├── infrastructure/
│   └── environments/
│       ├── dev/                         ← internal dev account (548470137722)
│       └── prod/                        ← internal prod account (380958218583)
│
├── server/
│   ├── main.py                          ← FastAPI + MCP over SSE entry point
│   ├── auth.py                          ← API key authentication (employee + admin)
│   ├── admin.py                         ← Admin-only REST endpoints
│   │                                       (audit log viewer, not exposed via MCP)
│   ├── tools/
│   │   ├── validate_code.py             ← Deterministic validation engine
│   │   ├── get_guidance.py              ← Curated corrective patterns
│   │   ├── get_checklist.py             ← Checklist retrieval
│   │   └── audit_code.py               ← Auditor orchestration entry point
│   ├── rules/
│   │   ├── python_rules.py              ← AST-based checks for python.md
│   │   ├── database_rules.py            ← Pattern checks for postgresql.md
│   │   ├── api_rules.py                 ← Route/schema checks for api-design.md
│   │   ├── security_rules.py            ← Secret detection
│   │   ├── terraform_rules.py           ← HCL checks for terraform.md
│   │   └── typescript_rules.py          ← TS AST checks
│   ├── auditors/
│   │   ├── base.py                      ← Anthropic API call wrapper
│   │   ├── orchestrator.py              ← Dynamic composition engine
│   │   │                                   (reads index + manifest, composes
│   │   │                                    Tier 1/2/3 context per auditor,
│   │   │                                    invokes in parallel, combines deviation reports)
│   │   └── templates/                   ← Auditor prompt templates (one per domain)
│   │       ├── architecture.md
│   │       ├── secrets.md
│   │       ├── database.md
│   │       ├── language.md
│   │       ├── infrastructure.md
│   │       └── testing.md
│   ├── guidance/
│   │   └── snippets.json               ← Curated code examples by task type
│   └── index/
│       ├── standards_index.json         ← Rule registry: tier, domain, technology,
│       │                                   file path activation patterns
│       └── project_manifests/           ← Technology declarations per project
│           ├── campushq.json            ← {language: [python, typescript],
│           │                                database: [postgresql], ...}
│           └── dawnstep.json
│
├── standards/                           ← Git submodule: at-dawn-standards
│   └── (all 25 markdown documents)      ← Server-side only, never distributed
│
├── tests/
│   ├── test_python_rules.py
│   ├── test_database_rules.py
│   ├── test_orchestrator.py             ← Tests dynamic composition logic
│   ├── test_audit_code.py
│   ├── test_ip_protection.py            ← Verifies no standards text in responses
│   └── fixtures/
│       ├── compliant/                   ← Known-compliant code samples
│       └── violating/                   ← Known-violating code samples
│
└── docs/
    └── golden-rules.md                  ← Source for CLAUDE.md golden rules
                                          (copied into product repos, not linked)
```

---

## 7. Scope Boundaries and Future Extensions

### Current scope (this plan)

- Internal employees only
- Standards opaque from employees via hosted Plumbline server
- All code validation and auditing happens on At Dawn's infrastructure
- Employees' Claude Code connects to the Plumbline server as a remote MCP server

### Documented future extension: Client-site operation

When At Dawn operates at client sites where code cannot leave the client's network, the architecture supports a degraded mode:

**Deterministic-only mode:** The validation engine (`validate_code`) is packaged as a signed, read-only Docker container that runs on client infrastructure. Code goes in, violations come out. The container implicitly encodes the rules through compiled checks but does not expose the standards prose. This covers an estimated 60-70% of compliance checking (the mechanically verifiable rules).

**What is not available in this mode:** LLM-based auditing (requires the full standards text to be present alongside client code, which creates an IP exposure vector in both directions). Guidance snippets and checklists (these would need to be reviewed for IP exposure before being included in the container).

**Design decisions deferred:**
- Whether to support client-site Anthropic API calls (standards loaded from encrypted local store, code sent to API — neither company's IP reaches the other's servers, but both reach Anthropic)
- Whether to build a local LLM inference option for fully air-gapped environments
- Licensing and distribution model for the deterministic validation container

---

## 8. Portability Across LLM Providers and Coding Tools

This architecture is designed to be largely model-agnostic and tool-agnostic. The following breakdown identifies which components are fully portable, which require minor adaptation, and which are tool-specific.

### Fully portable (no changes needed)

| Component | Why it's portable |
|---|---|
| Plumbline MCP Server | A FastAPI service exposing REST and MCP endpoints. MCP is an open protocol supported by Claude Code, Cursor, Codex, Windsurf, and others. The REST API works with anything that can make HTTP calls. |
| Deterministic validation engine | Pure Python code (AST analysis, regex, pattern matching). No LLM involved. PY-001 through TS-002 run identically regardless of which agent produced the code. |
| Golden rules content | The rules themselves are model-agnostic. The same 7 positively-framed patterns apply whether Claude, GPT, or Gemini is generating code. |
| Pre-commit hook calling Plumbline server | A git-level mechanism. It fires when anyone — human or agent — attempts `git commit`. Doesn't care which tool produced the code. |
| IP protection model | The hosted server architecture, information boundary, and standards-never-leave-the-server design are protocol-level decisions, not model-level. |
| Auditor prompt templates | The prompts load standards into a system prompt and code into a user prompt. The orchestration logic, deviation report format, and output stripping work with any LLM API. |
| Guidance snippets and checklists | Curated code examples and verification questions served by the MCP server. Content is identical regardless of which agent consumes them. |
| CI gate (when implemented) | A REST API call in GitHub Actions. Completely tool-agnostic. |

### Requires a one-line provider swap (architecturally identical)

| Component | What changes |
|---|---|
| Server-side auditor agents | Currently make Anthropic API calls (Claude Sonnet). To switch providers, change the API endpoint and model identifier in the auditor base wrapper (`auditors/base.py`). The prompt templates, standards loading, deviation report output format, and orchestration logic are unchanged. |

### Requires tool-specific adaptation (same concept, different configuration format)

| Component | Claude Code | Cursor | Codex / Others |
|---|---|---|---|
| Agent context file | `CLAUDE.md` | `.cursorrules` or `.cursor/rules/*.md` | `AGENTS.md` |
| Hook configuration format | `.claude/settings.json` with PreToolUse/PostToolUse events | `.cursor/hooks.json` with beforeShellExecution/afterFileEdit events | Varies by tool |
| Hook event names | `PreToolUse`, `PostToolUse`, `Stop` | `beforeShellExecution`, `afterFileEdit`, `stop` | Varies |
| Subagent/team system | Claude Code Agent Teams, subagent YAML definitions | Not available (as of early 2026) | Varies |

The hook scripts themselves (the Python/shell code that hooks call) are identical across tools — only the JSON configuration that declares when they fire changes.

### Cross-tool strategy

For teams using multiple coding tools, the recommended approach is:

1. Maintain `AGENTS.md` as the single source of truth for golden rules — this is the emerging cross-tool standard (supported by Codex, Cursor, Claude Code, and 60,000+ open-source repos via Linux Foundation stewardship)
2. Generate tool-specific files (`CLAUDE.md`, `.cursorrules`) from `AGENTS.md` if tool-specific features are needed
3. The Plumbline MCP server serves all tools identically — no per-tool configuration needed
4. Hook configurations are the only piece that must be maintained per tool

### What this means practically

If At Dawn switched primary tools from Claude Code to Cursor tomorrow, the migration would involve: renaming `CLAUDE.md` to `.cursorrules` (same content), rewriting the hook JSON configuration (different format, same scripts), and optionally swapping the Anthropic API calls in the auditor to a different provider. The Plumbline server, validation engine, golden rules content, auditor prompt templates, MCP tools, pre-commit workflow, and IP protection model transfer unchanged.

---

## 9. Testing Strategy

The Plumbline has layers that test very differently. Deterministic components get standard automated tests. LLM-based components use a golden test suite with repeated runs to account for non-determinism. The full pipeline is validated with structured manual walkthroughs.

### Deterministic validation rules (automated, free, fast)

Each deterministic check (PY-001 through TS-002) gets a pair of fixture files — one compliant, one violating. These are pure unit tests with no network calls and no LLM involvement:

```python
def test_db_001_catches_missing_client_id():
    code = load_fixture("violating/missing_client_id_filter.py")
    violations = validate_code(code, file_path="db/repositories/agent_repository.py")
    assert any(v["check_id"] == "DB-001" for v in violations)

def test_db_001_passes_correct_query():
    code = load_fixture("compliant/tenant_scoped_query.py")
    violations = validate_code(code, file_path="db/repositories/agent_repository.py")
    assert not any(v["check_id"] == "DB-001" for v in violations)
```

One pass/fail pair per check = ~30 tests for 15 checks. Run on every commit to the Plumbline repo.

### Orchestrator routing logic (automated, free, fast)

The orchestrator's domain activation and tier composition are pure logic — no LLM, no network:

```python
def test_python_repo_files_activate_correct_auditors():
    files = [
        "src/campushq/db/repositories/agent_repository.py",
        "src/campushq/services/agent_service.py"
    ]
    manifest = load_manifest("campushq")
    auditors = orchestrator.determine_auditors(files, manifest)
    
    assert "architecture" in auditors
    assert "secrets" in auditors
    assert "database" in auditors
    assert "language" in auditors
    assert "infrastructure" not in auditors
    assert "testing" not in auditors

def test_missing_tier3_composes_gracefully():
    manifest = {"language": ["java"]}  # no java.md exists yet
    context = orchestrator.compose_context("language", manifest)
    
    assert context.tier1 is not None  # principles always present
    assert context.tier2 is not None  # domain rules present
    assert context.tier3 is None      # gracefully missing
```

### Standards index consistency (automated, free, fast)

A validation test that catches configuration drift between the standards repo and the Plumbline server:

```python
def test_all_index_rules_exist_in_standards():
    index = load_standards_index()
    for rule in index["rules"]:
        source_file, rule_ref = rule["source"].split("#")
        assert Path(f"standards/{source_file}").exists(), \
            f"Rule {rule['rule_id']} references {source_file} which does not exist"

def test_all_auditor_templates_reference_valid_domains():
    templates = list(Path("server/auditors/templates/").glob("*.md"))
    valid_domains = load_standards_index()["domains"]
    for template in templates:
        domain = template.stem
        assert domain in valid_domains, \
            f"Auditor template {domain}.md references unknown domain"
```

Run on every commit to the Plumbline repo and every update to `standards_index.json`.

### IP protection (automated, runs against live server)

Verifies the information boundary — that no standards prose leaks through any response path:

```python
# Distinctive phrases from each standards document
STANDARDS_FINGERPRINTS = [
    "Multi-tenancy is the highest correctness risk",
    "Alembic Is the Sole Migration Tool",
    "Poetry Is the Dependency Manager",
    "REST Is the API Standard",
    # ... one phrase per document
]

def test_validate_code_never_returns_standards_text():
    response = client.post("/v1/validate", json={"files": [violating_code]})
    response_text = json.dumps(response.json())
    for phrase in STANDARDS_FINGERPRINTS:
        assert phrase not in response_text

def test_audit_code_never_returns_standards_text():
    response = client.post("/v1/audit", json={"files": [violating_code]})
    response_text = json.dumps(response.json())
    for phrase in STANDARDS_FINGERPRINTS:
        assert phrase not in response_text

def test_get_guidance_never_returns_full_rule_prose():
    response = client.post("/v1/guidance", json={"task_type": "repository"})
    response_text = json.dumps(response.json())
    for phrase in STANDARDS_FINGERPRINTS:
        assert phrase not in response_text
```

Run on every deployment of the Plumbline server.

### Auditor golden test suite (automated but costly, non-deterministic)

Code samples with known violations, run against the LLM auditors. Each test runs 3 times to account for non-determinism — the auditor must catch a known violation at least 2 out of 3 times:

```python
def test_database_auditor_catches_missing_client_id():
    code = load_fixture("violating/missing_client_id_filter.py")
    results = [
        invoke_auditor(domain="database", project="campushq",
                       files=[("db/repositories/agent_repository.py", code)])
        for _ in range(3)
    ]
    caught = sum(1 for r in results
                 if any("client_id" in v["description"].lower()
                        for v in r["violations"]))
    assert caught >= 2, f"Auditor caught violation {caught}/3 times"

def test_database_auditor_doesnt_flag_compliant_code():
    code = load_fixture("compliant/tenant_scoped_query.py")
    results = [
        invoke_auditor(domain="database", project="campushq",
                       files=[("db/repositories/agent_repository.py", code)])
        for _ in range(3)
    ]
    false_positives = sum(1 for r in results if r["violations"])
    assert false_positives == 0, \
        f"Auditor flagged compliant code {false_positives}/3 times"
```

Start with 10-15 code samples (mix of compliant and violating, covering each auditor domain). Grow as new failure patterns are discovered. Run weekly or before any auditor prompt template change. Cost: ~$0.50-1.00 per test case per run.

This is the regression suite for auditor prompts — before updating a template, run the golden suite and verify nothing broke.

### Full pipeline walkthrough (manual, structured)

Not automated — performed deliberately during Phase 2/3 validation and then monthly. The process:

1. Start a Claude Code session with restructured CLAUDE.md and hooks installed
2. Give a representative task (e.g., "Add a `find_by_status` method to the agent repository, with a service method and API endpoint")
3. Observe each layer:
   - Does the PostToolUse hook fire the correct formatter after each file edit? (Check terminal output)
   - Does the agent call `get_guidance` before writing? (Check Plumbline server access logs)
   - When the agent tries to commit, does the PreToolUse hook fire? (Check terminal output)
   - Does the Plumbline server return violations? (Check server logs)
   - Does the agent fix the violations and retry the commit? (Watch the session)
   - Is standards text absent from the conversation history? (Review Claude Code transcript)
4. Record what each layer caught and what slipped through

Run 5 walkthroughs with different task types: a repository method, an API endpoint, a migration, a Terraform change, and a test file. This produces the baseline data for Phase 5.

### Test matrix summary

| What | Method | Automated? | When | Cost |
|---|---|---|---|---|
| Deterministic check correctness | Unit tests with fixture pairs | Yes | Every commit to Plumbline repo | Free |
| Orchestrator routing + composition | Unit tests | Yes | Every commit to Plumbline repo | Free |
| `standards_index.json` consistency | Validation tests | Yes | Every commit to Plumbline repo | Free |
| IP protection (no standards leakage) | Integration tests against running server | Yes | Every deployment | Minimal |
| MCP tool response shapes | Integration tests against running server | Yes | Every deployment | Minimal |
| Auditor catch rate (golden suite) | Integration tests hitting Anthropic API, 3 runs per case | Yes | Weekly or before prompt changes | ~$0.50-1.00 per case |
| Auditor false positive rate | Integration tests hitting Anthropic API, 3 runs per case | Yes | Weekly or before prompt changes | Same |
| Full pipeline end-to-end | Manual structured walkthrough | No | Phase 2/3 validation, then monthly | Time only |

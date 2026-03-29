# At Dawn — Standards Compliance Architecture

## Implementation Plan

**Author:** Michael (with Claude)
**Date:** 2026-03-28
**Pilot product:** CampusHQ
**Primary agent:** Claude Code

---

## 1. Problem Statement

At Dawn has a comprehensive engineering standards system — 25 markdown documents totaling ~150KB — covering Python, API design, database patterns, multi-tenant isolation, Terraform, testing, and more. These standards are loaded into AI coding agents' context at session start via an AGENTS.md router file.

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

- **Attention budget is finite.** Frontier thinking models can reliably follow ~150–200 instructions. Claude Code's system prompt consumes ~50. At Dawn's standards contain 500+ individual rules. The budget is exceeded 3–4× before the agent starts working.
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

```
┌─ EMPLOYEE MACHINE (local) ──────────────────────────────────┐
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                   WRITING AGENT                         │ │
│  │                 (Claude Code)                           │ │
│  │                                                         │ │
│  │  Context:                                               │ │
│  │  ┌──────────────────┐                                   │ │
│  │  │ Golden Rules      │  ← Minimal, positively framed,   │ │
│  │  │ (~3KB, no full    │    does not expose full standards │ │
│  │  │  standards prose) │    prose or anti-patterns         │ │
│  │  └──────────────────┘                                   │ │
│  │         │                                               │ │
│  │         │ writes code         MCP tool calls            │ │
│  │         ▼                    (over network)             │ │
│  └─────────┼──────────────────────┼────────────────────────┘ │
│            │                      │                          │
│  ┌─────────┴────────────┐        │                          │
│  │   Generated Code     │        │                          │
│  └─────────┬────────────┘        │                          │
│            │                     │                          │
└────────────┼─────────────────────┼──────────────────────────┘
             │                     │
             │                     │ HTTPS / MCP over SSE
             │                     │
┌────────────┼─────────────────────┼──────────────────────────┐
│  AT DAWN INFRASTRUCTURE (hosted, ECS Fargate)               │
│            │                     │                          │
│            │            ┌────────┴──────────────────────┐   │
│            │            │   MCP COMPLIANCE SERVER       │   │
│            │            │   (ECS service)               │   │
│            │            │                               │   │
│            │            │  Tools:                       │   │
│            │            │  • validate_code(code, files) │   │
│            │            │    → deterministic checks     │   │
│            │            │    → returns violations only  │   │
│            │            │    (rules not exposed)        │   │
│            │            │                               │   │
│            │            │  • get_guidance(task_type)     │   │
│            │            │    → returns corrective       │   │
│            │            │    patterns and examples       │   │
│            │            │    (not full standards text)   │   │
│            │            │                               │   │
│            │            │  • get_checklist(task_type)    │   │
│            │            │    → returns completion        │   │
│            │            │    checklist items             │   │
│            │            │                               │   │
│            │            └────────┬──────────────────────┘   │
│            │                     │                          │
│            │ code sent           │ invokes                  │
│            │ for audit           │                          │
│            ▼                     ▼                          │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              AUDITOR AGENTS                         │    │
│  │         (server-side, API-invoked)                  │    │
│  │                                                     │    │
│  │  ┌───────────────────┐  ┌─────────────────────────┐ │    │
│  │  │ Python +           │  │ Database +              │ │    │
│  │  │ Architecture       │  │ Multi-Tenancy           │ │    │
│  │  │                    │  │                         │ │    │
│  │  │ Full standards     │  │ Full standards loaded   │ │    │
│  │  │ loaded server-side │  │ server-side (never      │ │    │
│  │  │ (never sent to     │  │ sent to client)         │ │    │
│  │  │ client)            │  │                         │ │    │
│  │  └───────────────────┘  └─────────────────────────┘ │    │
│  │  ┌───────────────────┐  ┌─────────────────────────┐ │    │
│  │  │ Infra + Secrets    │  │ Testing +               │ │    │
│  │  │                    │  │ Observability            │ │    │
│  │  └───────────────────┘  └─────────────────────────┘ │    │
│  │                                                     │    │
│  │  Output: NCL (violations + fix guidance only)       │    │
│  │  → Returned to writing agent for remediation        │    │
│  │  → Standards prose NEVER in the response            │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  STANDARDS REPO (private, server-side only)         │    │
│  │  at-dawn-standards/ — never cloned to employee      │    │
│  │  machines or product repos                          │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  CI INTEGRATION                                     │    │
│  │  GitHub Actions calls validate_code via API         │    │
│  │  as a required gate — same checks, no standards     │    │
│  │  text in CI logs                                    │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Runtime sequence diagram

The following diagram shows how the components interact during a typical coding session — from the writing agent editing files through to a successful commit after passing compliance checks.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Agent as Writing Agent<br>(Claude Code)
    participant Hook as Local Hooks
    participant Ruff as Ruff (local)
    participant MCP as MCP Compliance Server<br>(At Dawn ECS)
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
    Aud-->>MCP: LLM-based violations (structured NCL)

    MCP->>MCP: Combine NCLs, strip any standards text
    MCP-->>Hook: NCL response (violations + fix guidance only)

    alt Violations found
        Hook-->>Agent: BLOCK commit — "Fix these violations: ..."
        Agent->>Agent: Reads NCL, fixes violations
        Agent->>Git: git commit (retry)
        Hook->>MCP: POST /v1/audit {updated files}
        MCP-->>Hook: NCL response (iteration 2)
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
    MCP-->>Agent: NCL response
    Agent-->>Dev: Compliance report
```

### IP protection model

The architecture enforces a strict information boundary:

| Component | Where it runs | What employees see | What is hidden |
|---|---|---|---|
| Golden rules cheat sheet | Local (CLAUDE.md) | Minimal corrective patterns and examples (~7 rules) | Full standards rationale, anti-patterns, comprehensive rule sets |
| MCP `validate_code` | Hosted (At Dawn ECS) | Violation report: file, line, description, fix suggestion | The underlying rule definition, why it exists, the anti-pattern list it came from |
| MCP `get_guidance` | Hosted (At Dawn ECS) | Corrective code examples for the current task type | Full standards documents, architectural rationale, decision records |
| Auditor agents | Hosted (At Dawn ECS) | NCL: structured list of violations with fix instructions | Full standards text loaded into auditor context, anti-pattern lists |
| Standards repo | Hosted (At Dawn ECS) | Nothing — never distributed | Everything — the 25 documents are server-side only |
| CI gate | GitHub Actions → hosted API | Pass/fail + violation list in PR comments | Rule definitions, standards text |

**Key change from the original architecture:** The `.standards/` symlink is removed from all product repos. The `at-dawn-standards` repo is cloned only on At Dawn's hosted infrastructure, never on employee machines. Employees interact with the standards exclusively through the compliance server's API responses.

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

#### B. MCP Compliance Server (Hosted)

An ECS Fargate service on At Dawn's internal AWS account, exposing three tools via MCP over SSE (Server-Sent Events). Claude Code on employee machines connects to it as a remote MCP server. The same service exposes a REST API for CI integration.

**Deployment:** `compliance-{env}-ecs-api` on the internal account (`548470137722` dev, `380958218583` prod), following existing At Dawn naming and infrastructure conventions.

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

Invokes the server-side auditor agents (see section C). Accepts the generated code, runs the relevant auditors based on file paths, and returns the combined NCL. The full standards text is loaded into auditor context on the server — it never appears in the response.

This is the key IP protection tool: the writing agent sends code to the server, and gets back only "here's what's wrong and how to fix it." The standards that power the audit stay server-side.

**Tool 2: `validate_code(code, standard_ids[])`**

Accepts a code string or file path and a list of standard rules to check. Runs deterministic checks and returns structured violations.

Deterministic checks to implement (prioritized by frequency of violation):

| Check ID | Standard | What it catches | Method |
|---|---|---|---|
| `PY-001` | python.md R1 | `typing.Optional`, `typing.List`, `typing.Dict` usage | AST / regex |
| `PY-002` | python.md R3 | Functions missing type hints on parameters or return | AST |
| `PY-003` | python.md R6 | Raw Python exceptions (`ValueError`, `KeyError`) raised from service/repository layers | AST |
| `PY-004` | python.md R8 | `os.environ.get()` outside `config.py` | AST / regex |
| `DB-001` | postgresql.md R3 | Query on tenant-scoped table missing `client_id` filter | AST pattern match |
| `DB-002` | postgresql.md R5 | `DELETE FROM` on business entity tables | SQL regex |
| `DB-003` | postgresql.md R3 | Query missing `deleted_at IS NULL` filter | AST pattern match |
| `DB-004` | postgresql.md R8 | `session.commit()` or `session.rollback()` inside repository methods | AST |
| `API-001` | api-design.md R2 | Endpoint without version prefix `/v1/` | Route regex |
| `API-002` | api-design.md R8 | camelCase field names in Pydantic response models | AST |
| `API-003` | api-design.md R6 | Offset pagination parameters (`page=`, `page_size=`) | regex |
| `SEC-001` | secrets-management.md R4 | Hardcoded strings matching secret patterns (connection strings, API keys) | regex |
| `TF-001` | terraform.md R2 | Local state file references (missing backend config) | HCL parse |
| `TS-001` | typescript-frontend.md R1 | `any` type usage | TS AST |
| `TS-002` | typescript-frontend.md R4 | `useEffect` + `useState` for data fetching | TS AST |

**Tool 3: `get_checklist(task_type)`**

Returns the relevant checklist from `checklists/` for the task type. Used by the writing agent before handoff to auditors.

#### C. Auditor Agents (Server-Side)

LLM-based auditors that run on At Dawn's infrastructure, invoked via the MCP compliance server's `audit_code` tool. Each auditor is an Anthropic API call with the relevant standards loaded as system context. The standards text never leaves the server — only the NCL (violation report) is returned to the client.

**Four auditor clusters:**

| Auditor | Standards loaded (server-side) | Activates when |
|---|---|---|
| **Python + Architecture** | python.md, api-design.md, security.md | Any `.py` file modified in `api/`, `services/`, `schemas/`, `exceptions.py` |
| **Database + Multi-Tenancy** | postgresql.md, multi-tenant-data-access.md | Any `.py` file modified in `db/`, any Alembic migration |
| **Infrastructure + Secrets** | terraform.md, aws-infrastructure.md, secrets-management.md, environment-variables.md, shared-networking.md | Any `.tf` file, any `docker-compose.yml`, any CI workflow |
| **Testing + Observability** | testing.md, observability.md | Any file in `tests/`, any test fixture or factory |

**How it works:**

1. Writing agent calls `audit_code` via MCP, sending the modified code files
2. The compliance server determines which auditors to invoke based on file paths
3. Each auditor receives: the code files + the full standards for its cluster (loaded from the server-side standards repo) + the NCL output format spec
4. Each auditor is an Anthropic API call (Claude Sonnet for cost efficiency) with standards in the system prompt and code in the user prompt
5. Auditors run in parallel
6. The server combines NCLs and returns only the violations + fix guidance to the writing agent
7. The writing agent fixes violations and re-submits (max 2 iterations)

**NCL response shape (returned to writing agent via MCP):**

```json
{
  "data": {
    "auditors_invoked": ["python-architecture", "database-multitenancy"],
    "violations": [
      {
        "auditor": "database-multitenancy",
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

1. Writing agent calls `audit_code` via MCP after completing the task
2. Auditors run server-side in parallel
3. Combined NCL is returned to the writing agent
4. Writing agent fixes all violations using the `fix` guidance in the NCL
5. Writing agent calls `audit_code` again on the modified files
6. Maximum 2 iterations — if violations persist after 2 rounds, the NCL is flagged for human review

#### D. Standards Document Restructuring

The existing 25 documents are not rewritten — they remain the canonical reference. But their distribution model changes fundamentally:

**Before:** Standards repo symlinked into every product repo via `.standards/`. Every employee and agent has full access to all standards text.

**After:** Standards repo lives only on At Dawn's hosted infrastructure. Product repos no longer contain a `.standards/` symlink. Employees interact with the standards only through the compliance server's API.

Three derivative artifacts are created and maintained:

1. **Golden rules cheat sheet** — manually curated, lives in each product repo's CLAUDE.md. Contains minimal corrective patterns (~7 rules) that do not constitute meaningful IP exposure. Positively framed, with one code example each.

2. **Guidance snippets** — curated code examples organized by task type, served by the `get_guidance` MCP tool. Show the correct pattern without exposing the underlying rule system. Maintained in the `at-dawn-compliance` repo, server-side only.

3. **Validation rule database** — compiled from the anti-pattern sections into deterministic checks (AST analysis, regex, pattern matching). Lives in the `at-dawn-compliance` repo as code, server-side only. The compiled checks implicitly encode the rules but don't expose the prose.

When a standard is updated, the corresponding golden rule, guidance snippet, and/or validation rule is updated. This is added to the governance process in GOVERNANCE.md.

---

## 3. Implementation Phases

Since At Dawn uses continuous delivery, this plan is organized by dependency and priority rather than fixed sprints. Each phase has a clear deliverable and can be validated before moving on.

### Phase 1: Golden Rules + CLAUDE.md Restructuring + Standards Withdrawal + Hooks

**Effort:** 2–3 days
**Dependency:** None
**Deliverable:** Restructured CLAUDE.md for CampusHQ, golden-rules.md, `.standards/` symlink removed, deterministic hooks installed

**Work:**

1. Create `golden-rules.md` — distill the 7 golden rules identified in this document into a compact, positively-framed document with one concrete example per rule. No anti-patterns, no "never" statements. Review each rule to ensure it doesn't expose proprietary methodology — only the corrective pattern itself.

2. Restructure CampusHQ's CLAUDE.md:
   - Remove all direct loading of full standards documents
   - Remove the `.standards/` symlink from the repo
   - Inline the golden rules content directly in CLAUDE.md (no external file reference to a standards repo)
   - Keep only universally-applicable operational context (repo structure, commands, environment info)
   - Add instructions to call the MCP compliance server for validation and guidance (prepared for Phase 2)

3. Remove the `.standards/` symlink from all product repos. Update `.gitignore` accordingly. The `adopt.sh` script is retired.

4. Implement Claude Code hooks for immediate deterministic enforcement:

   **PostToolUse hook — auto-format after every file edit:**
   ```json
   {
     "hooks": {
       "PostToolUse": [
         {
           "matcher": "Write|Edit|MultiEdit",
           "hooks": [{ "type": "command",
             "command": "ruff check --fix $FILEPATH && ruff format $FILEPATH",
             "timeout": 10000
           }]
         }
       ]
     }
   }
   ```
   This runs Ruff automatically after every file write — the agent cannot skip or forget it. Formatting and import ordering violations are caught deterministically with zero reliance on the agent's attention. Latency is ~200ms per edit, unnoticeable.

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
   The hook script checks whether the Bash command is a `git commit`. If not, it exits immediately (no latency impact on other commands). If it is a commit, the hook sends the staged files to the compliance server for validation and audit. If violations are found, the commit is blocked and Claude sees the violation report.

   This is the right trigger point for the full audit because committing is the natural signal that a unit of work is complete. Claude may respond 15-20 times during a feature implementation — auditing every response would add excessive latency and cost. Auditing at commit time catches everything that matters, at the moment it matters.

   In Phase 1 (before the compliance server exists), this hook runs unit tests and basic local checks only. In Phase 2, it's upgraded to call the compliance server. In Phase 3, it triggers the full audit including server-side LLM auditors.

   **`/audit` slash command — on-demand mid-session check:**

   For sessions where you want to check compliance before committing — or when Claude writes code that you'll commit manually later — an `/audit` slash command provides an on-demand trigger. This is not deterministic (you choose when to run it), but it covers the gap where code is reviewed manually before committing.

   **Why hooks matter:** Hooks fire deterministically on every matching tool call. They cannot be bypassed by the agent, unlike MCP tools which require the agent to choose to invoke them. Hooks close the "agent forgets to check" gap that undermined previous mitigations (the standards-auditor skill, task-completion checklists). One practitioner reports running 95 hooks without noticeable latency.

   **Trigger model summary:**

   | When | Mechanism | Deterministic? | Latency |
   |---|---|---|---|
   | Every file edit | PostToolUse hook → Ruff | Yes | ~200ms, unnoticeable |
   | Git commit attempt | PreToolUse hook → tests + compliance audit | Yes — blocks commit | 10-30s, only at commit time |
   | Mid-session (on demand) | `/audit` slash command | No — you choose | 10-30s when invoked |
   | PR opened | CI gate → compliance API | Yes — blocks merge | Async in CI (later phase) |

5. Baseline measurement: run 5 typical coding tasks with the restructured CLAUDE.md + hooks (golden rules + deterministic formatting, no MCP yet). Track which violations still occur — these inform the priority of checks in Phase 2.

### Phase 2: Hosted MCP Compliance Server (Validation + Guidance)

**Effort:** 2–3 weeks
**Dependency:** Phase 1 complete
**Deliverable:** MCP compliance server running on At Dawn's internal ECS, connected to Claude Code as a remote MCP server. Deterministic validation + guidance tools operational.

**Work:**

1. Create `at-dawn-compliance` repository (private, ATDawnTech org). Clone `at-dawn-standards` into it as a Git submodule (server-side only — this repo is never cloned to employee machines).

2. Build the compliance server as a Python FastAPI service (consistent with At Dawn's stack):
   - MCP over SSE endpoint for Claude Code connections
   - REST API endpoint for CI integration (same validation logic, different transport)
   - Authentication via API key (stored in SSM at `/compliance/{env}/api/api-keys`)

3. Implement `validate_code` tool — start with the top-priority deterministic checks:
   - **Phase 2a (first 5 checks):** PY-001, PY-002, DB-001, API-001, SEC-001
   - **Phase 2b (next 5 checks):** DB-002, DB-003, DB-004, PY-003, PY-004
   - **Phase 2c (remaining):** API-002, API-003, TF-001, TS-001, TS-002

4. Implement `get_guidance` tool — curate corrective code snippets for each task type. Review each snippet to ensure it shows the correct pattern without exposing the full rule system.

5. Implement `get_checklist` tool — serve checklist items phrased as verification questions.

6. Deploy to `compliance-dev-ecs-api` on the internal dev account (`548470137722`). Infrastructure follows existing At Dawn Terraform patterns.

7. Register the remote MCP server in CampusHQ's Claude Code configuration:
   ```json
   {
     "mcpServers": {
       "at-dawn-compliance": {
         "type": "sse",
         "url": "https://compliance-api.internal.atdawntech.com/mcp",
         "headers": {
           "Authorization": "Bearer ${COMPLIANCE_API_KEY}"
         }
       }
     }
   }
   ```

8. Update CLAUDE.md to instruct the writing agent to call `validate_code` before declaring tasks complete.

**Validation:** Run the same 5 coding tasks from Phase 1. Measure: (a) does the agent call the remote MCP tools reliably, (b) does `validate_code` catch violations the agent missed, (c) does the agent fix flagged violations, (d) verify no standards text appears in Claude Code conversation logs on the employee machine.

### Phase 3: Server-Side Auditor Agents

**Effort:** 1–2 weeks
**Dependency:** Phase 2 complete (compliance server is running)
**Deliverable:** `audit_code` MCP tool operational, invoking server-side LLM auditors with full standards context. End-to-end feedback loop working.

**Why specialists from the start (not a single generalist first):**

A single auditor loading all 25 standards (~150KB) into its context would recreate the exact attention budget problem this architecture is designed to solve. The auditor would exhibit the same selective attention failures as the writing agent — missing violations because it can't attend to 500+ rules simultaneously. Specialist auditors each load only 2–5 related documents (~20–40KB), staying well within the reliable attention range.

The Google DeepMind scaling study (180 configurations) found that specialist teams improved performance by 80.9% on parallelizable tasks like code review, where security, architecture, and style are independent concerns. Your standards have natural cluster boundaries that align with this research. Building a generalist first would mean running with degraded compliance until you split, and throwing away prompt engineering work that doesn't transfer to specialists.

The risk of shipping specialists from the start — that the feedback loop mechanics might not work — is mitigated by validating the plumbing with minimal prompt engineering first, then refining auditor prompts iteratively based on false positive and false negative rates.

**Work:**

1. Implement the four auditor clusters as Anthropic API call templates on the compliance server. Each auditor is a function that:
   - Loads the relevant standards from the server-side `at-dawn-standards` repo into the system prompt
   - Loads the anti-pattern lists for its cluster (this is where they belong — in the auditor context, not the writer context)
   - Receives the submitted code files as the user prompt
   - Returns a structured NCL

2. Implement the `audit_code` MCP tool on the compliance server:
   - Accepts file paths and code content from the writing agent
   - Determines which auditors to invoke based on file paths
   - Runs deterministic validation (`validate_code`) first
   - Runs relevant LLM auditors in parallel via Anthropic API
   - Combines deterministic violations + LLM audit findings into a single NCL
   - Strips any standards text from auditor responses before returning to the client
   - Returns only: violations, fix guidance, pass/fail status

3. Implement the feedback loop via the pre-commit hook (from Phase 1):
   - Upgrade the Phase 1 pre-commit hook to call the compliance server's `audit_code` endpoint
   - When the writing agent attempts `git commit`, the hook sends staged files to the server
   - The server runs deterministic checks + LLM auditors and returns the combined NCL
   - If violations are found, the commit is blocked and Claude sees the violation report with fix instructions
   - Claude fixes the violations and attempts to commit again
   - The compliance server tracks iteration count and caps at 2
   - After 2 failed audits, the NCL is logged server-side for Michael's review and the commit is allowed through (to avoid blocking work indefinitely)

   This replaces the earlier approach of relying on CLAUDE.md instructions to call `audit_code` — the pre-commit hook makes auditing deterministic rather than optional.

4. Security review: verify that no standards text leaks through any response path. Test with adversarial prompts (writing agent asking the compliance server to return the underlying rules).

**Validation:** Run 5 coding tasks end-to-end through the full pipeline, each ending with a git commit attempt. Measure: (a) does the pre-commit hook invoke `audit_code` on every commit, (b) violation detection rate vs. manual human review, (c) fix success rate after remediation loop (does Claude fix violations and successfully commit on retry), (d) confirm no standards text in any client-side logs or conversation history.

### Phase 4: Cross-Product Rollout

**Effort:** 1 week
**Dependency:** Phase 3 validated on CampusHQ
**Deliverable:** Architecture rolled out to DawnStep, compliance server promoted to production

**Work:**

1. Deploy compliance server to production: `compliance-prod-ecs-api` on internal prod account (`380958218583`).

2. Wire up Ruff + mypy as CI gates if not already running (verify current state first).

3. Roll out to DawnStep:
   - Restructure DawnStep's CLAUDE.md (golden rules inline, no `.standards/` symlink)
   - Register the remote MCP compliance server
   - Install PostToolUse and PreToolUse hooks
   - Remove `.standards/` symlink

4. Update GOVERNANCE.md to include the compliance architecture in the standards maintenance process:
   - When a standard is updated → update the corresponding validation rule, guidance snippet, and/or golden rule
   - Compliance server deployments follow the same dev → prod promotion as other ECS services
   - Auditor prompt templates are version-controlled in `at-dawn-compliance` and reviewed by Michael

**Deferred: CI gate as a required PR check.** Adding the compliance server's REST API as a GitHub Actions gate on every PR is a natural defense-in-depth layer, but it should be validated after the earlier gates (hooks + MCP + auditors) are proven. If those layers catch 95%+ of violations before code is committed, the CI gate may be unnecessary overhead. Evaluate after Phase 5 has produced violation data showing where violations are still slipping through.

### Phase 5: Measurement + Iteration

**Effort:** Ongoing
**Dependency:** Phase 4 complete
**Deliverable:** Compliance dashboard, iterative improvement of rules and auditors

**Work:**

1. Track compliance metrics over time:
   - Violations caught by deterministic hooks (Ruff auto-format on every edit)
   - Violations caught by pre-commit deterministic validation (MCP `validate_code`)
   - Violations caught by pre-commit auditor agents but missed by validation
   - Violations caught by human review but missed by all automated layers
   - If CI gate is later enabled: violations caught by CI but missed by pre-commit checks

2. Use the data to:
   - Add new deterministic checks for frequently-caught LLM-based violations (move them from probabilistic to deterministic)
   - Adjust auditor standard clusters if violations co-occur differently than expected
   - Identify standards that need rewriting (ambiguous rules that auditors also struggle with)
   - **Evaluate whether a CI gate is needed:** if human review is still catching violations that the pre-commit hooks and auditors missed, add the compliance server as a required GitHub Actions gate on PRs. If the earlier layers are catching everything, defer indefinitely.

### Phase 6: Golden Rules Learning System

**Effort:** 1 week to build, then ongoing
**Dependency:** Phase 5 operational (violation data is being collected)
**Deliverable:** A data-driven process for continuously refining the golden rules based on measured violation patterns

**Why this phase exists:**

The initial golden rules (Phase 1) are a hypothesis based on structural reasoning and published research, not on measured violations from At Dawn's codebase. This phase replaces the hypothesis with evidence by analyzing what the writing agent actually gets wrong, and adjusting the golden rules accordingly.

**Work:**

1. Build a violation analysis pipeline on the compliance server:
   - Aggregate all violations from `validate_code`, `audit_code`, CI gates, and human review into a structured log
   - Classify each violation by: standard, rule ID, severity, whether the writing agent self-corrected after the NCL, and whether it recurred in subsequent tasks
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

**Success criteria for this phase:**

| Metric | Target |
|---|---|
| Golden rules backed by violation data (not hypothesis) | 100% of rules have measured effectiveness scores |
| Revision cycle adherence | Golden rules reviewed at least quarterly |
| Violation trend | Overall violation rate decreasing quarter-over-quarter |
| False rule inclusion rate | No golden rule with effectiveness score below 10% (if it doesn't measurably help, remove it) |

---

## 4. Risk Register

| Risk | Impact | Mitigation |
|---|---|---|
| Claude Code doesn't reliably call remote MCP tools | Architecture fails at the retrieval layer | Phase 2 validation explicitly tests remote MCP reliability; fallback is golden rules + CI gate. Additionally, Phase 1 hooks provide deterministic enforcement independent of MCP — formatting and test gates fire regardless of whether the agent calls MCP tools |
| Server-side auditor agents produce false positives | Developer trust erodes, auditors get ignored | NCL includes severity levels; only "critical" violations block completion; track false positive rate in Phase 5 |
| Maintaining golden rules + validation rules + guidance snippets + standards becomes burdensome | Drift between artifacts | Governance process update in Phase 4; consider generating derivative artifacts from standards programmatically |
| Deterministic validation rules are too narrow | Catches syntax but misses semantic violations | LLM-based auditor layer catches what deterministic checks can't |
| Writing agent's attention budget is still exceeded even with golden rules | Same failure mode at smaller scale | Golden rules are capped at ~3KB / ~7 rules; if this isn't enough, further reduce |
| Golden rules become stale or misaligned with actual violations | Attention budget spent on rules that don't reduce the most common violations | Phase 6 establishes a data-driven revision cycle; every rule must earn its place with a measured effectiveness score |
| Compliance server availability | Agent can't validate if server is down | Server follows At Dawn ECS patterns with health checks and circuit breaker; golden rules still work offline |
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
| Agent tool invocation rate | N/A (no tools exist) | >95% of tasks trigger `validate_code` and `audit_code` | Compliance server access logs — track how often the writing agent actually calls the tools vs. skipping them |
| False positive rate | N/A | <5% of reported violations are false positives | Track via developer feedback on NCL items; false positives erode trust and cause auditor fatigue |

### Important notes on these targets

**Baseline measurements do not exist yet.** The current-state percentages are estimates. Phase 1 includes a baseline measurement step (5 coding tasks, track all violations manually). If the baseline is better or worse than estimated, targets may need adjusting. Phase 6 replaces these estimates with continuously measured data and establishes a revision cycle for the golden rules based on actual violation patterns.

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
at-dawn-compliance/                     ← PRIVATE repo, ATDawnTech org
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
│   ├── auth.py                          ← API key authentication
│   ├── tools/
│   │   ├── validate_code.py             ← Deterministic validation engine
│   │   ├── get_guidance.py              ← Curated corrective patterns
│   │   ├── get_checklist.py             ← Checklist retrieval
│   │   └── audit_code.py               ← Server-side auditor orchestration
│   ├── rules/
│   │   ├── python_rules.py              ← AST-based checks for python.md
│   │   ├── database_rules.py            ← Pattern checks for postgresql.md
│   │   ├── api_rules.py                 ← Route/schema checks for api-design.md
│   │   ├── security_rules.py            ← Secret detection
│   │   ├── terraform_rules.py           ← HCL checks for terraform.md
│   │   └── typescript_rules.py          ← TS AST checks
│   ├── auditors/
│   │   ├── base.py                      ← Anthropic API call wrapper
│   │   ├── python_architecture.py       ← Auditor: python.md + api-design.md + security.md
│   │   ├── database_multitenancy.py     ← Auditor: postgresql.md + multi-tenant
│   │   ├── infrastructure_secrets.py    ← Auditor: terraform + aws + secrets + env vars
│   │   └── testing_observability.py     ← Auditor: testing.md + observability.md
│   ├── guidance/
│   │   └── snippets.json               ← Curated code examples by task type
│   └── index/
│       └── standards_index.json         ← Task-type → rule/auditor mapping
│
├── standards/                           ← Git submodule: at-dawn-standards
│   └── (all 25 markdown documents)      ← Server-side only, never distributed
│
├── tests/
│   ├── test_python_rules.py
│   ├── test_database_rules.py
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
- Standards opaque from employees via hosted compliance server
- All code validation and auditing happens on At Dawn's infrastructure
- Employees' Claude Code connects to the compliance server as a remote MCP server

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
| MCP Compliance Server | A FastAPI service exposing REST and MCP endpoints. MCP is an open protocol supported by Claude Code, Cursor, Codex, Windsurf, and others. The REST API works with anything that can make HTTP calls. |
| Deterministic validation engine | Pure Python code (AST analysis, regex, pattern matching). No LLM involved. PY-001 through TS-002 run identically regardless of which agent produced the code. |
| Golden rules content | The rules themselves are model-agnostic. The same 7 positively-framed patterns apply whether Claude, GPT, or Gemini is generating code. |
| Pre-commit hook calling compliance server | A git-level mechanism. It fires when anyone — human or agent — attempts `git commit`. Doesn't care which tool produced the code. |
| IP protection model | The hosted server architecture, information boundary, and standards-never-leave-the-server design are protocol-level decisions, not model-level. |
| Auditor prompt templates | The prompts load standards into a system prompt and code into a user prompt. The orchestration logic, NCL format, and output stripping work with any LLM API. |
| Guidance snippets and checklists | Curated code examples and verification questions served by the MCP server. Content is identical regardless of which agent consumes them. |
| CI gate (when implemented) | A REST API call in GitHub Actions. Completely tool-agnostic. |

### Requires a one-line provider swap (architecturally identical)

| Component | What changes |
|---|---|
| Server-side auditor agents | Currently make Anthropic API calls (Claude Sonnet). To switch providers, change the API endpoint and model identifier in the auditor base wrapper (`auditors/base.py`). The prompt templates, standards loading, NCL output format, and orchestration logic are unchanged. |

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
3. The MCP compliance server serves all tools identically — no per-tool configuration needed
4. Hook configurations are the only piece that must be maintained per tool

### What this means practically

If At Dawn switched primary tools from Claude Code to Cursor tomorrow, the migration would involve: renaming `CLAUDE.md` to `.cursorrules` (same content), rewriting the hook JSON configuration (different format, same scripts), and optionally swapping the Anthropic API calls in the auditor to a different provider. The compliance server, validation engine, golden rules content, auditor prompt templates, MCP tools, pre-commit workflow, and IP protection model transfer unchanged.

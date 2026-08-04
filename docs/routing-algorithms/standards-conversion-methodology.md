# Plumbline — Standards Conversion Methodology

Prose standards → Plumbline-consumable rule corpus.

**Status:** v0 — the methodology as designed, before its first full execution. Each engagement hardens it (FR-11.5); treat stage acceptance criteria as the stable part and effort estimates as unknown until measured.
**What this is:** the end-to-end process behind the claim in `competitive-advantages.md` §5.6 — "shaping client standards into Plumbline-consumable form is proprietary methodology with proprietary tooling." This document *is* that methodology. The client owns the output corpus; this process and its tooling are At Dawn IP.
**Working pattern throughout:** *agent drafts, consultant decides* — LLM extraction and drafting, deterministically validated, human-adjudicated. The agent never decides what a client's standard means.

```mermaid
flowchart LR
    S0["0 · Inventory<br/>& triage"] --> S1["1 · Rule<br/>atomization"]
    S1 --> S2["2 · Normative<br/>classification"]
    S2 --> S3["3 · Tier &<br/>domain assignment"]
    S3 --> S4["4 · Enforcement<br/>tagging"]
    S4 --> S5["5 · Exemplar &<br/>guidance authoring"]
    S5 --> S6["6 · Index build<br/>& client sign-off"]
    S6 --> S7["7 · Calibration"]
    S7 --> S8["8 · Governance<br/>installation"]
    S6 -. "coverage gaps re-open" .-> S1
    S7 -. "misrouted/misjudged rules re-open" .-> S3
```

---

## Stage 0 — Corpus inventory & triage

**Input:** whatever the client has. Standards documents, wiki pages, ADRs, README conventions, lint/CI configs, PR templates — and two sources clients never think of as standards: **PR review comment history** (their real, enforced standards, as opposed to their written ones) and **senior-engineer interviews** (the tribal layer).

**Work:** catalogue every source with `owner`, `last-touched`, `authority` (canonical / advisory / stale / contradicted). Where written standards and PR-comment history disagree, that's a finding for the client, not a judgment call for us.

**Client decision gate:** which sources are *in force*. Aspirational documents are marked as such — formalizing a standard nobody follows produces a gate the client will disable within a month.

**Output:** source manifest with authority levels. **Acceptance:** every source the client considers normative is listed; every listed source has an owner.

## Stage 1 — Rule atomization

**Work:** decompose prose into atomic rule candidates — one record per testable directive. Atomization rules:

- One subject, one verifiable predicate per atom. Compound sentences split.
- Context, rationale, and history are *not* atoms — they attach to atoms as `rationale` metadata (server-side only), never as rules.
- Restatements across documents deduplicate to one atom with multiple provenance references.
- Every atom carries provenance: `source_doc#section`.
- **Contradictions are surfaced, never resolved silently.** A conflict register goes to the client for adjudication — in practice this is one of the highest-value consulting moments: most organizations discover their standards disagree with themselves.

**Tooling:** extraction agent with the atomization ruleset; deterministic duplicate detector (embedding similarity over candidate atoms); conflict detector.

**Acceptance per atom:** (a) it is a directive, not context; (b) it is *decidable* — a competent reviewer shown code could answer pass/fail; (c) provenance resolves. Atoms failing (b) go back to the client: "what would violating this look like?" — if no one can say, it is not a standard yet.

## Stage 2 — Normative classification

Per atom: **severity** (critical = security / tenant isolation / data loss / irreversibility; high = expensive-to-fix-retroactively; medium/low = correctness and hygiene), **positive reframing** (rewrite "never X" as "always Y with example" — positively framed rules measurably outperform for writer-context use; the negative form is retained server-side for auditor instructions), and **applicability conditions** (technology, layer, file class — the predicates Stage 4 and routing will consume).

**Acceptance:** severity assigned by the consultant (never the agent) for every `critical`; every condition is machine-evaluable or explicitly marked judgment-only.

## Stage 3 — Tier & domain assignment

**The tier test:** would this rule survive the client changing database / language / cloud? Survives everything → Tier 1. Survives implementation swaps within a domain → Tier 2. Bound to a specific technology → Tier 3.

Assign each atom a **domain** (which auditor owns it: architecture, secrets, database, language, infrastructure, testing — or a new client-specific domain, which triggers the new-domain checklist from the plan's governance section) and **activation patterns** (path globs as the routing stage-1 prior).

**Acceptance:** every atom has exactly one domain; per-domain atom counts are compared against the configured packing cap *now* (provisional constant while FR-5.6 is deferred) — a domain already over cap at formalization time is split before calibration, not after it fails.

## Stage 4 — Enforcement tagging

Walk the decidability ladder, top to bottom, per atom:

1. **`toolchain`** — a public linter rule covers it → map to the tool + rule ID; the client's linter config becomes a generated artifact of the index (FR-3.5). Never executed by Plumbline.
2. **`deterministic`** — a function of source code returns pass/fail with zero ambiguity → spec the check (AST / regex / file-topology), and author the **fixture pair** (violating + compliant) *in this stage*; the fixtures are the check's acceptance test and Stage 5's raw material.
3. **`hybrid`** — mechanical pre-filter exists but residual judgment remains → both a check spec and auditor instructions.
4. **`llm`** — requires intent, cross-file, or architectural judgment → auditor instructions only.

For every `hybrid`/`llm` atom, also tag **`context_scope`** — the minimum code visibility an auditor needs to decide it (`hunk` · `scope` · `file` · `symbols` · `repo`; the code-context ladder, design-plan §5.3). The decidability walk already surfaces the answer: whatever evidence made the atom non-mechanical (enclosing intent, cross-file references, call-site dependence, repo-wide facts) names the rung. Tag conservatively low — a too-high scope inflates every audit that packs the rule; escalate only when calibration (Stage 7) shows misses.

Every atom additionally gets an **`audit_scope`** tag (`diff` · `repo` · `temporal`, design-plan §5.4) — is gate enforcement alone complete, or does completeness require a periodic sweep? Three litmus tests, in order:

1. **Quantifier** — "every X must Y" over a bounded code unit → `diff`; relations between locations or whole-repo aggregates (no duplicates, single source of truth, acyclic graph, coverage level) → `repo`.
2. **Locate** — can the fix-site file:line be named from the violating changeset alone? Ambiguous (which duplicate gets refactored?) → `repo`.
3. **Clean-commit** — can the repo enter violation with no flaggable changeset? The four leak paths that force a sweep: concurrent merges, corpus version bumps, baseline debt, external drift. Violations created purely by time passing (TODO age, flag lifetimes) → `temporal`.

Tagging discipline: the consultant's temptation is to over-tag `repo` because it feels safer — the discipline is the opposite. **The sweep is a net under the gate, never a destination**: every atom keeps its strongest diff-time projection on the gate (full check, incremental guard like "no *new* clones", or warn-at-commit/block-at-merge for changeset-granularity rules such as spec/test-plan sync); sweep-only is reserved for pure aggregates and `temporal` atoms. Known gray-area families — scope conditional on context infrastructure (call-graph rules before C4 exists), aggregate-vs-ratchet ambiguity, merge races on uniqueness rules, temporal, cross-repo — get the belt-and-braces tag (`diff` + sweep), and the ledger self-corrects: sweep findings for a gate-covered rule expose under-tagging; N consecutive empty sweeps retire an over-tag. When classification is genuinely hard, suspect a **compound atom** and send it back to Stage 1 for splitting (coverage *level* vs. coverage *ratchet* is the canonical pair).

**Acceptance:** every atom tagged; every `deterministic`/`hybrid` atom has its fixture pair; every `hybrid`/`llm` atom has a `context_scope`; every atom has an `audit_scope` + trigger set, with sweep-only atoms individually justified; tag distribution reported to the client (the % of their corpus that becomes machine-enforced is a headline engagement metric).

## Stage 5 — Exemplar & guidance authoring

Per atom, generate then review: **violation exemplars** (2–4 short descriptions of what violating code looks like — the retrieval embedding surface, `routing-algorithms.md` §1), **code examples** (violating + compliant — reuse Stage 4 fixtures where they exist; the compliant example is also injected into auditor prompts as the pattern-consistency exemplar per design-plan §5.3, so it must read as canonical house idiom, not merely pass the check), **guidance snippets** (task-type-keyed "do it this way" patterns for `get_guidance`), and **golden-rule candidates** — atoms passing any of the three golden criteria (security-critical / expensive-to-fix / training-prior-conflict), capped at ~7 for the writer cheat sheet, the rest explicitly rejected with reasons recorded.

**Acceptance:** every `llm`/`hybrid` atom has exemplars (they power routing); golden-rule set fits the size cap; a second consultant spot-reviews a sample of exemplars for "would this retrieve on real violating code?"

## Stage 6 — Index construction & client sign-off

**Work:** compile all atoms into `standards_index.json` (schema: `design-plan.md` §3.1); run the index consistency tests; produce the **coverage report** — every section of every in-force source maps to ≥1 rule *or* is explicitly marked non-normative (rationale, history, examples). Unmapped normative text is a Stage 1 re-open, not a footnote.

**Client decision gate:** the index review. The index *is* the enforcement contract — the client signs off on what will be enforced, at what severity, by what mechanism, with what visibility (the opacity dial is set here per `product-overview.md` §8).

**Output:** signed-off index + generated artifacts (check specs, fixtures, linter configs, golden rules, guidance snippets).

## Stage 7 — Calibration

Now the corpus meets the machine: implement and validate deterministic checks against their fixtures; seed the **golden suite** (violating/compliant samples per domain, 2-of-3 catch threshold); build **routing-harness fixtures** (seeded diffs → expected activations); run the **baseline measurement** (5 representative tasks on the client's repos) — the number the engagement's before/after story is told against.

**Acceptance:** all deterministic checks green on fixtures; golden suite passing; baseline recorded. (Attention-budget sweeps are deferred — `routing-algorithms.md` §2; the engagement uses the provisional packing cap.)

## Stage 8 — Governance installation

Install the change process in the client's organization: standard changes → rule-record change → derivative artifacts regenerate (check packs, linter configs, golden rules); revision cadence (quarterly or per-50-tasks); ledger review ritual (who looks at flagged commits and false-positive reports); named roles (who may change severities, who adjudicates conflicts). Without this stage the corpus is a snapshot that starts rotting immediately — this is what converts the engagement from a project into a subscription.

---

## The proprietary tooling ledger

The methodology is executable by hand; the tooling is what makes it repeatable and fast. Each engagement should harden at least one item:

| Tool | Stage | Status |
|---|---|---|
| Extraction agent + atomization ruleset prompts | 1 | to build |
| Duplicate + conflict detectors (deterministic) | 1 | to build |
| Decidability-ladder classifier assist (suggests enforcement tag, consultant decides) | 4 | to build |
| Fixture-pair generator (agent-drafted from atom + exemplars) | 4–5 | to build |
| Exemplar drafting agent (from anti-pattern prose) | 5 | to build (open question in `routing-algorithms.md`) |
| Coverage accounting (source-section ↔ rule mapping report) | 6 | to build |
| Index consistency tests | 6 | specified (FR-10.2) |
| Golden suite / routing harness | 7 | specified (FR-10.4–10.5) |
| Budget sweep runner | 7 | deferred (FR-10.6 → LATER) |
| Linter-config generator from `toolchain` atoms | 6 | roadmapped (FR-3.5) |

## QA metrics for the methodology itself

- **Atom acceptance rate** (candidates surviving consultant review) — measures extraction-prompt quality
- **Inter-reviewer agreement** on tier, enforcement, and audit-scope tags (sampled) — measures whether the classification tests are objective enough to be called methodology
- **Coverage %** of normative source text mapped to rules
- **Machine-enforcement %** (`toolchain` + `deterministic` share) — the headline efficiency claim
- **Post-calibration golden-suite pass rate** and baseline-vs-target violation delta

## Known unknowns (resolve during first engagement)

1. Throughput: atoms per consultant-day at each stage — needed to price engagements
2. Whether Stage 1 extraction works acceptably on *very* poor corpora (pure tribal knowledge, near-zero documents) or whether that engagement shape needs an interview-first variant
3. How much of Stage 4's decidability tagging the classifier assist can safely pre-decide
4. Whether client sign-off (Stage 6) needs a rendered human-readable index view (likely yes — a JSON review is not a contract review)

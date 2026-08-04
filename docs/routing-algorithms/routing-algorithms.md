# Plumbline — Standards Routing Algorithms

**Purpose:** Engineering companion to docs/plumbline-plan.md and docs/competitive-advantages.md. Captures the routing-algorithm roadmap — the mechanisms that keep the full standards corpus enforceable without exceeding auditor attention budgets. This is the part of the system identified as the durable technical moat; sharpen here.

**Status legend:** `[PLAN]` already specified in the Plumbline plan · `[NEAR]` next increment · `[UPCOMING]` requires accumulated violation data first

---

## 0. Architecture recap: five-stage routing

Vendor products route by *address* (static glob → rules file). We route by *meaning*, in stages:

```mermaid
flowchart LR
    S1["1 · Path prior — PLAN<br/>deterministic file-path → domain map;<br/>this alone is what vendors ship<br/>as their entire algorithm"]
    S2["2 · Content scout — NEAR<br/>small model reads the diff, flags extra<br/>domains, summarizes hunks; catches<br/>violations in the wrong layer"]
    S3["3 · Rule-level retrieval +<br/>budget-aware packing — NEAR<br/>contexts from individual rules,<br/>not whole documents (§1–§3)"]
    S4["4 · Deterministic ejection —<br/>PLAN, ongoing<br/>mechanical rules leave the<br/>LLM path entirely (§5)"]
    S5["5 · Feedback re-weighting —<br/>UPCOMING<br/>violation data tunes activation<br/>scores and packing weights (§4)"]
    S1 --> S2 --> S3 --> S4 --> S5
    S5 -. "violations-per-activation<br/>flow back into scoring" .-> S3
```

1. **Path prior** `[PLAN]` — deterministic file-path → domain map (cheap, predictable first stage; this alone is what vendors ship as their entire algorithm)
2. **Content scout** `[NEAR]` — small/fast model reads the diff, flags additional applicable domains and summarizes hunks (catches violations located in the "wrong" layer, which path routing is structurally blind to)
3. **Rule-level retrieval + budget-aware packing** `[NEAR]` — assemble each auditor's context from individual rules, not whole documents (§1–§3)
4. **Deterministic ejection** `[PLAN→ongoing]` — mechanically-verifiable rules leave the LLM path entirely (§5)
5. **Feedback re-weighting** `[UPCOMING]` — violation data tunes activation scores and packing weights (§4)

---

## 1. Rule-level index (embedding + metadata) `[NEAR]`

The routing unit is an atomic rule record, not a document:

```json
{
  "rule_id": "DB-TENANT-001",
  "tier": 2,
  "domain": "database",
  "technologies": ["postgresql"],
  "severity": "critical",
  "enforcement": "hybrid",
  "rule_text": "Every query on a tenant-scoped table must filter by client_id",
  "violation_exemplars": [
    "a SQLAlchemy query chain on a tenant-scoped model with no client_id in its filters",
    "raw SQL selecting from a tenant-scoped table without a client_id predicate"
  ],
  "code_examples": { "violating": "…", "compliant": "…" }
}
```

**Embed the violation exemplars and violating-code snippets — not the rule prose.** Rule prose and diff content occupy different vocabularies; "must filter by client_id" is not near a SQLAlchemy chain in embedding space, but a description/example of violating code is. Each rule carries several vectors. The fixture pairs authored for deterministic checks are reused as exemplars.

**Query path (per diff hunk):**
1. Metadata pre-filter: project manifest eliminates wrong-technology Tier 3 rules; (path prior ∪ scout domains) eliminates wrong-domain rules
2. Embed the hunk + a one-line scout summary of what it does
3. kNN against surviving rules' exemplar vectors; rule score = best-matching exemplar
4. Top-k per hunk, union across hunks, dedupe

**Guards and scale:**
- Retrieval serves the *long tail only*. Critical rules (tenancy, secrets, envelope) are always loaded for their domain — never subject to a similarity score.
- ~600–2,000 rules × few vectors = trivially small. In-process numpy or pgvector. CI re-builds the index on any standards-repo change (add to the existing standards_index consistency tests).

---

## 2. Attention budget: measured, not derived `[UPCOMING — deferred]`

**Deferred as of 2026-08-01 (FR-5.6/FR-10.6 → LATER).** Packing ships against a conservative provisional constant (`design-plan.md` §3.5). The rationale for deferral: at ~320 atoms, real packed contexts land at ~15–25 rules, far below any plausible knee, so the cap is not yet the binding constraint — and the protocol below has known weaknesses (see §2.1) that a first execution would not resolve cheaply. Revisit when Tier 3 breadth pushes per-domain counts toward the cap.

The budget is model-specific and empirical. There is no formula; there is a protocol:

1. Fixture files with seeded violations of in-context rules, mixed with distractor rules that don't apply
2. Sweep context size N ∈ {25, 50, 75, 100, 150, 200} directives, several trials per N
3. Plot catch-rate and false-positive rate vs N
4. **Budget = the knee**: largest N with catch-rate ≥ 95% of the N=25 baseline and FP rate < 5%

This is the IFScale methodology (arXiv 2507.11538) applied to our corpus on our model. Expect our knee below IFScale's published numbers — our directives are conditional/semantic, harder than benchmark keyword rules. Cost: a few dollars per sweep.

- Store as `packing_caps[model_id]` in orchestrator config; the packer treats it as a hard cap
- Re-measure on every auditor-model upgrade (same trigger as the golden-suite rerun) and quarterly
- Measure with packing order fixed (critical-first) — ordering affects the curve (primacy bias)
- Overflow at packing time triggers the plan's domain-split path automatically (sub-domain auditors), not manually

### 2.1 Known weaknesses of the protocol — resolve before trusting a measured number

1. **Seeded violations are more salient than real ones**, so the sweep likely *overestimates* usable capacity. The error is in the unsafe direction. Mitigate by drawing fixtures from real confirmed findings in the ledger once it has volume.
2. **The knee criterion is relative to an unvalidated baseline.** "≥95% of the N=25 baseline" is only meaningful if N=25 is near-ceiling; record the *absolute* catch-rate at N=25 and abort the sweep if it is low.
3. **A single scalar is probably the wrong abstraction.** Capacity plausibly varies with diff size and rule kind — a cross-file architectural rule costs more attention than a lexical one. Count is a usable v1 heuristic, not a model of the phenomenon.
4. **Statistical power.** A binary catch outcome over a few trials per N gives wide intervals; report the curve with confidence intervals rather than a point, and pack to the knee minus a margin.

Until these are addressed, the golden suite and routing harness — which measure *outcomes* — are the real safety net; the cap is a guardrail on a proxy.

---

## 3. Budget-aware packing `[NEAR]`

Per activated auditor:

```
score(rule) = severity_weight × violation_rate × applicability_score
pack rules by descending score until attention_budget[model] reached
order packed rules critical-first (primacy bias: earlier instructions are followed better)
overflow → split domain into sub-auditors
```

- `severity_weight`: from the rule record
- `violation_rate`: from the violation ledger (§4); cold-start fallback = severity + author judgment
- `applicability_score`: retrieval score (§1); always-load rules bypass scoring

---

## 4. Violation ledger — the data source for frequency weighting `[PLAN Phase 5/6]`

"Historical violation frequency" is our own exhaust, structured. Every finding from every layer becomes a row:

```
rule_id | layer (deterministic | auditor | ci | human) | file | commit
| severity | iteration | fixed_on_retry | false_positive_flag | timestamp
```

- Sources: `validate_code` hits, `audit_code` deviation reports (already logged unscreened server-side per Phase 2), CI gate results, and human-review catches via a lightweight path (PR label or `/flag <rule_id>` comment forwarded by CI)
- **Metric is violations per activation, not raw counts** — so the orchestrator must also log which rules were in which auditor's context per audit (the denominator). It composes the context anyway; logging it is free.
- Trailing-window rate feeds packing scores (§3) and golden-rule revision (plan Phase 6)
- Cold start: weeks. Until then, severity-only weighting.
- This table is client-unavailable to every competitor — it is what makes the routing advantage compound rather than merely replicable.

---

## 5. Deterministic ejection — which rules leave the LLM path `[PLAN→ongoing]`

**Definitional test:** a function can take source code and return pass/fail with zero ambiguity — no intent, no judgment. Three deterministic shapes:

| Shape | Examples |
|---|---|
| Lexical / regex | secret patterns, banned imports (`typing.Optional`), offset-pagination params |
| AST-structural | query chain missing `client_id` filter, `session.commit()` in repository layer, missing type hints, camelCase Pydantic fields |
| File-topology | endpoint without `/v1/` prefix, model change with no accompanying migration in the changeset |

**How a rule is known to be deterministic:**
1. **Author-time tagging** — every rule in the index carries `enforcement: deterministic | llm | hybrid`, assigned at indexing. Catches the obvious ~60–70%.
2. **Data-driven promotion** — cluster confirmed LLM findings per rule_id. When one syntactic signature explains ≥90% of a rule's true positives → promotion candidate. Agent drafts the AST check → validated against fixture pairs → **replayed against historical findings** (possible because full audit logs are stored) to compare recall/precision with the auditor before trusting it → flip the enforcement flag, remove from auditor contexts.
3. **Hybrid mode** for partial coverage: deterministic check first, LLM residual with a prompt narrowed to the uncovered cases.

Every promotion shrinks the routed LLM rule set → routing quality improves as the corpus grows (the inverse of distillation-based competitors).

---

## 6. Applicability classifiers `[UPCOMING — needs §4 data]`

Small classifiers predicting "does rule R apply to hunk H" — sharper than embeddings for conditional rules ("*when* a table is tenant-scoped, *then*…"). Training data = the violation ledger + activation logs.

**Shared per-domain, not per-client.** Applicability is a property of (rule, code), not the client; the corpus is At Dawn's; pooled logs across projects give training volume no per-client model would reach. Client variation enters via the technology manifest (Tier 3 filtering), where it belongs.

Per-client only when:
- **Contractual data isolation** (client-site mode, plan §7): ship the frozen shared classifier; never train on client code
- **Measured precision divergence**: a client's idioms drop the shared model's numbers → thin per-client calibration/adapter on the shared base, not a from-scratch model

Sequencing: embeddings retrieval (§1) is the near-term mechanism; classifiers later augment or replace it for conditional rules.

---

## 7. Routing eval harness `[NEAR — build as a test harness]`

Fourth automated tier in the testing strategy (alongside deterministic-check tests, orchestrator routing tests, and the auditor golden suite):

- Fixture diffs with known-applicable rule sets
- Assertions: every rule that should activate reaches an auditor's context; within budget; in primacy order; nothing wrong-technology leaks past the manifest filter
- Routing recall/precision as CI checks, run on every change to the index, retrieval scoring, packing weights, or budget constants
- Doubles as the regression gate for: budget re-measurements (§2), deterministic promotions (§5), retrieval/scoring changes (§1, §3)

```python
def test_tenant_rule_activates_for_service_layer_query():
    # DB rules must reach an auditor even when the query is in the "wrong" layer
    diff = load_fixture("diffs/query_in_service_layer.diff")
    contexts = orchestrator.compose_all(diff, manifest("campushq"))
    assert "DB-TENANT-001" in packed_rules(contexts)

def test_packing_respects_budget_and_primacy():
    contexts = orchestrator.compose_all(large_diff, manifest("campushq"))
    for ctx in contexts:
        assert len(ctx.rules) <= ATTENTION_BUDGET[ctx.model]
        assert is_sorted_critical_first(ctx.rules)
```

---

## Open questions

- Scout model choice and cost target (Haiku-tier, ~$0.01/audit?) — measure scout recall on the routing harness before adopting
- Exemplar authoring burden: can exemplars be auto-drafted from each rule's anti-pattern section, human-reviewed like auditor templates?
- Budget interaction with prompt caching: packing must be deterministic per (diff-domain, rule-set version) so auditor contexts stay cache-stable across retry iterations
- When a domain splits (§2 overflow), does the split persist in the index or recompute per audit?

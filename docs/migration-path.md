# Plumbline — V1 → V2 Migration Path

**Date:** 2026-08-01
**Scope:** The committed, measurable sequencing from standards enforcement **v1** (Agent Teams' `.standards`/manifest/read-in-full mechanism) to **v2** (Plumbline). Companion to `design-plan.md` (technical design), `functional-spec.md` (FR-12 retrofit requirements), and `plumbline-plan.md` §3 (implementation phases). This document exists to answer one governance question: **how do we avoid migrating onto steps whose improvement over v1 cannot be proven?**

---

## 1. Why migrate at all — v1 is already failing, observably

V1's enforcement mechanism is: each role reads its resolved standards manifest **in full** at session start, and a reviewer scores a blocking "Standards conformance" rubric row at gate time. At the current corpus size (37 files / 12,202 lines / ~320 enforceable rules, `routing-algorithms/corpus-measurement.md`) this fails in practice — observed directly by Michael (2026-08-01): after a heavy coding session, a standards compliance check must be **manually prompted**, and even the prompted check **misses standards**. That is expected behavior, not misconfiguration, for three structural reasons:

1. **Reading is not retention.** Standards read at session start are tens of thousands of tokens back by the time the code exists to check — or gone entirely if compaction ran. Instruction-following degrades with directive count and distance (IFScale, arXiv 2507.11538) in *fresh* context; decay across a long session is strictly worse.
2. **There is no trigger.** V1's enforcement moment is a rubric row inside a team session. In a solo session, nothing fires — a human must remember to be the commit hook.
3. **The prompted check is one unrouted pass.** A single model must implicitly decide which of ~320 rules apply, hold them all, and sweep the diff in one shot — an unmeasured, unrouted, unverified version of the entire v2 pipeline.

Consequence: the v1 baseline (step 0) is expected to quantify a deficit that is currently only felt. No later step may be compared against an *assumed* v1 quality — only against the measured one.

---

## 2. Migration principles

1. **The golden suite is the constant yardstick.** A fixed, stratified set of seeded-violation fixture diffs (§4) is built *first* and run unchanged at every step. Every step is a before/after on the same test. A holdout split is never used for tuning.
2. **One change live at a time.** Each step alters exactly one mechanism, with a named metric and a named rollback.
3. **Parallel until substitution.** Steps 0–2 and 4 are strictly parallel to v1 (observation, indexing, shadow reporting, CI harnesses — deleting them would change nobody's workflow). Step 3 is additive-but-live: new enforcement in territory v1 never covered, with v1 untouched. The first step that *substitutes* anything v1 does is step 5, and it runs as an A/B, not a cutover.
4. **Steps 0–3 are justified standalone.** They are no-regret regardless of whether the v2 bet (routed atoms beating read-in-full) ever pays off. Committing to this plan means committing to steps 0–3; step 5 is a measured experiment we are free to lose; steps 7–10 are options exercised on evidence.
5. **Front-load the falsifiable claims.** The two riskiest bets — "mechanical checks are FP-free enough to block" (step 3) and "routed atoms beat read-in-full" (step 5) — each get a dedicated, reversible, single-variable test.

---

## 3. The steps

| # | Step (plan phase) | What changes | What Agent Teams still does | Measurement — gate to advance | Rollback |
|---|---|---|---|---|---|
| 0 | **Build the yardstick** (Phase 1 §5, extended to reviewer side) | Nothing in the product. Author the stratified golden suite (§4); run **today's** reviewer/auditor against it 3× per case | Everything — this only observes | **V1 baseline**: catch rate, FP rate, tokens, wall time per review — per scenario class. Gate: baseline recorded; holdout split reserved | n/a |
| 1 | **Atomize the corpus** (conversion Stages 0–6) | `standards_index.json` exists: ~320 atoms with severity, enforcement, `context_scope`, `audit_scope`, fixtures, exemplars. Consumed by nothing | Reads whole documents, exactly as today | Deterministic only: index consistency tests; coverage accounting (every normative sentence → atom or recorded rejection); every det/hybrid fixture pair passes | Delete the index |
| 2 | **Deterministic checks, shadow mode** (Phase 2) | Checks compiled from det/hybrid atoms run at commit + CI, **report-only**. Ledger logging starts (findings + which checks ran) | Reviewer still the only gate | Golden suite mechanical classes caught ≈100%, FP ≈0 over 2–4 weeks of real commits; count real violations shadow catches that the v1 reviewer missed on the same commits | Turn the hook off |
| 3 | **Deterministic gate goes blocking** (critical checks) | Commits with critical mechanical violations blocked; 2-iteration cap. Closes v1's largest gap: binds humans, solo sessions, CI — everything outside a team session | Reviewer role, manifests, rubric untouched | False-block rate ≈0; iteration counts sane; violations-reaching-review trending down in ledger | Flip to report-only |
| 4 | **Routing harness** (no LLM, no product change) | Path-prior routing (activate→compose→pack) exists as pure code, tested against fixture diffs with known-applicable rule sets | Everything | Routing recall/precision ≥ target on harness (recall ≥ 0.95 on critical rules); packing deterministic, budget-respecting | n/a — nothing shipped |
| 5 | **The crux A/B: reviewer consumes routed atoms** (Phase 3, `session` backend) | Reviewer terminal fetches packed atoms via MCP instead of reading manifests in full. Same rubric, verdict, gate — **only the context source changes**. Both arms run on the golden suite; optionally alternate per-PR in real work | Full team functionality — a one-flag change inside the reviewer skill | Atom-context vs doc-context on the same yardstick: catch rate ≥ v1 baseline, FP ≤ baseline, lower tokens/review — **per scenario class, no aggregate hiding a failing class** | One flag back to read-in-full `Standards_Contract` |
| 6 | **Verification pass** (FR-6.3) | Adversarial verifier screens candidate findings | All of the above | Seeded FP fixtures refuted; FP rate drops **without** catch-rate loss | Config toggle |
| 7 | **Writer-side swap** (FR-12.3) | Builder stops read-in-full; golden-rules sheet (~3KB) + `get_guidance` on demand | Builder role, kickoff, gates intact | Ledger: violations-arriving-at-gate per commit must not rise vs step-3 baseline | Restore builder manifest contract |
| 8 | **Corpus withdrawal — v1 ends** (plan §Phase 1 step 3, deferred form; FR-12.4) | `.standards` symlink removed per-repo, per-developer | Everything — now fully on v2 rails | Advances only on steps 5+7 evidence; no new measurement of its own (removes redundancy, adds nothing) | Re-link the symlink |
| 9 | **Data-driven layers** (Phases 5–6: violation-rate packing, scout, embeddings, C4/C5 context rungs, promotion, golden-rule revision) | Added **one at a time**, each gated on its own harness/golden-suite gain (design-plan 6.6, §5.3) | Everything | Each feature: measured recall or catch-rate gain on the class it claims to serve, or it doesn't ship. Promotions replay-validated | Per-feature config |
| 10 | **Product-only layer** (`api` backend, verbosity levels, multi-tenancy) | Nothing Agent Teams touches | Everything | Not measured against Agent Teams — exists for external corpora; deferred until a paying one exists | n/a |

**Shortcut on step 3:** the blocking gate does not require full corpus atomization — only the mechanical subset (Phase 2a/b/c check sets, ~15 checks) spec'd with fixture pairs. Full atomization proceeds in parallel; nothing consumes `llm`-tagged atoms until step 5.

---

## 4. Golden suite stratification

A suite of single-hunk seeded violations would validate the pipeline while never testing the scenarios that motivated v2. The suite is stratified by scenario class, because each class exercises a different pipeline stage — and **a class the pipeline cannot serve yet exists in the suite as a known-fail, never omitted**:

| Class | Example | What it tests | Stage that must answer it |
|---|---|---|---|
| S1 diff-local | tenant filter missing in the edited query | auditor + packed rules | steps 2–5 |
| S2 wrong-layer | DB violation in a service-layer file | routing beyond path prior | scout (step 9, gated) |
| S3 cross-file | changed repository method now called directly from a route handler | bidirectional symbol context (C4) | design-plan §5.3 rung C4 |
| S4 repo-state | duplicated logic across the codebase; migration without matching test | repo-scoped analysis (`audit_scope: repo`, design-plan §5.4) | sweep trigger + hybrid decomposition |
| S5 absence | no test written; no error handling added | "what's missing" detection | auditor templates + checklists |
| FP | compliant code that pattern-matches a violation; pure refactor with no spec touch | verification pass | step 6 |

Per-class pass thresholds; a pipeline stage earns its complexity only by moving the class it claims to serve (C4 must move S3, scout must move S2, the clone-scan hybrid must move S4). Worked fixture trio for change-coupling rules (spec/test-plan sync, design-plan §5.4): functional change with no spec touch (**must flag**), pure refactor with no spec touch (**must not flag**), functional change with a cosmetic spec touch (**must still flag** — the appeasement case).

**S4 decomposition principle:** repo-state scenarios are not LLM-auditor jobs wholesale. "Do near-duplicate sections exist" is near-mechanical (token-based clone detection, deterministic, repo-wide); the LLM judges only the residual ("is this duplication refactor-worthy, into what"). Asking a reviewer model to *notice* duplication across a codebase it cannot see is the v1 failure mode restated.

---

## 5. Why this discipline is itself IP

The sellable engagement is not only the converted corpus — it is the **provable migration**: baseline-first measurement, stratified scenario classes with per-class gates, single-variable substitutions with rollbacks, and ledger-driven self-correction of classification decisions (design-plan §5.4). Any client moving from "agents read our standards docs" to enforced compliance faces exactly this sequence; this document, executed once internally with Agent Teams as first customer, becomes the playbook. It belongs with the conversion methodology (`routing-algorithms/standards-conversion-methodology.md`) in the proprietary-methodology tier: reproducible, evidence-gated, and client-legible without disclosing the corpus.

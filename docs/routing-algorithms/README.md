# Routing & Corpus Conversion

The two halves of Plumbline's declared technical moat, kept together because they are one system read from two ends.

**Routing** is the runtime problem: get the right handful of rules from a ~320-rule corpus (`corpus-measurement.md`) into the right auditor's context without exceeding a measured attention budget. **Conversion** is the supply problem: produce a corpus whose records are shaped so routing can work at all.

They are not independent. The violation exemplars authored in conversion Stage 5 *are* the embedding surface routing retrieves against (`routing-algorithms.md` §1) — so retrieval quality is bounded above by the quality of the most labour-intensive stage of the consulting engagement. Likewise, atomization granularity chosen in Stage 1 determines how many budget slots a rule consumes in packing (§3), and the fixture pairs authored in Stage 4 are reused as both check acceptance tests and retrieval exemplars.

| Document | What it covers | Audience |
|---|---|---|
| `routing-algorithms.md` | Five-stage routing, rule-level index, attention-budget protocol, budget-aware packing, violation ledger, deterministic promotion, applicability classifiers, eval harness | Internal — engineering |
| `standards-conversion-methodology.md` | The nine-stage engagement that turns a client's prose, wiki pages, PR history and tribal knowledge into a signed rule index | Internal — consulting delivery |
| `corpus-measurement.md` | Canonical corpus size and atom-count estimate, with reproducible method. Other docs cite this rather than carrying their own figures | Internal — cite before quoting externally |
| `conversion-process.html` | Buyer-facing visual of the conversion engagement — the nine stages regrouped into four movements, decidability ladder, client decision gates | **External — sales collateral** |

## Reading order

Start with `standards-conversion-methodology.md` for how a corpus comes into existence, then `routing-algorithms.md` for what the system does with it at audit time.

`conversion-process.html` is a self-contained page (no external requests, renders in light and dark). It deliberately carries **no effort or duration estimates** — per the methodology's own status note, those are unknown until measured on the first engagement, and putting speculative numbers in front of a buyer creates a commitment nobody has validated.

## Open threads

Discussed but not yet folded into the methodology — decide before the first engagement:

1. **Retrospective mining** — treat the client's fix commits as a labelled violation dataset. A fix commit's pre-image is violating code, its post-image is compliant code, and the review comment that triggered it names the rule. Would supply Stage 4 fixtures and Stage 5 exemplars in the client's own idiom rather than authored guesses, and would seed `violation_rate` priors for packing (§3) at conversion time instead of waiting weeks for the ledger to fill (§4). Works only where commit and review hygiene are good.
2. **Legacy debt ratchet** — nothing in Stages 0–8 handles the existing codebase failing the newly signed corpus, which is the normal condition rather than a failure. Without a rule that activates against new and changed code only, plus a debt register with owners, the gate gets disabled in month one — the same failure mode Stage 0 already anticipates for aspirational documents.
3. **Atomization granularity test** — a companion to the decidability test: *would a reviewer ever pass one half and fail the other?* If not, it stays one atom. Absent this, the pressure runs toward over-atomization, because splitting always looks more rigorous while silently consuming attention budget.
4. **Engagement shapes** — Convert (good docs, rare), Excavate (thin docs but strong practice — PR history and interviews dominate), Author (neither; seed from the At Dawn corpus). Excavate is probably the most common and is what current Stage 1 is least equipped for, since it assumes text to extract from.
5. **Paid corpus assessment** — sell Stages 0–1 as a separate fixed-fee engagement. Atom count is unknowable until Stage 1 runs, so the main engagement cannot be priced until part of it is done; the assessment resolves that and the conflict register justifies its fee on its own.

## Deferred — the learning loop (decision 2026-07-31)

**The feedback/learning system is explicitly a later feature. Basics first.** This matches the priorities already in `functional-spec.md` (FR-1.4, FR-3.4, FR-8.3, FR-8.4 all **LATER**; milestone M5 data-gated). Recorded here so the analysis isn't re-derived when it comes up.

**The one thing that stays NOW:** ledger capture (FR-8.1) — findings plus the per-audit activation log. It has no consumers until M5 and learns nothing, but it cannot be backfilled, and the orchestrator already holds the data it writes. Every slice's definition of done should include "the ledger records findings and activations for this domain's rules." Capture now, consume later.

**Deferred for later design:**

6. **Five feedback loops, not one** — they run on different cadences with different owners, and conflating them is why the process reads as vague: (1) *capture*, per audit, automatic; (2) *rate recomputation*, continuous, automatic, feeds packing; (3) *false-positive triage*, weekly, human; (4) *revision cycle*, quarterly or per-50-tasks, human — the Phase 6 procedure; (5) *deterministic promotion*, data-triggered, semi-automatic. Only loop 2 learns without a meeting. No document currently names an owner for any of them.
7. **False negatives have no reliable input path** — FR-8.2's PR label / `/flag <rule_id>` requires a human to bother, every time. An empty path yields an *unmeasurable* FN rate, not a good one, and the system looks perfect exactly where it is blind. Fix without a button: mine merged PRs for a reviewer comment that caused a fix Plumbline didn't flag (same machinery as open thread 1, run forward instead of backward). Note also that FP rate has a target (<5%) while FN rate has none, in any document.
8. **Two ways the ledger learns the wrong thing** — *survivorship*: a rule enforced deterministically never appears as an auditor finding, so its rate trends to zero and it would rank last if ever demoted back; rates must be computed per-layer, not globally. *Feedback lock-in*: `score = severity × violation_rate × applicability` means a low-scoring rule gets packed less, so it gets fewer activations, so its rate gets noisier and lower — rich-get-richer, and a rule packed zero times has an undefined rate forever. Needs an **exploration floor** (minimum activation quota, or periodically packing low-score rules regardless). This is a one-line guard on a formula that is itself LATER, but it should land with the formula, not after months of skewed data.
9. **FP triage belongs with the first auditor, not with the learning loop** — the first LLM auditor is the first false positive, and eroding developer trust is the top item in the plan's risk register. The *mechanism* is already in the schema (`false_positive` column); what is deferred is the cadence and the owner, not the ability to record one.
10. **Design plan has no return path** — §3.3 gives the ledger a schema and line 141 gives a formula, but §5 designs only the forward path (diff → deviation report). Nothing designs how accumulated data becomes a changed index, a retuned prompt, or a promoted check: no component, no trigger, no gate before the enforcement flag flips. That section needs writing before M5, not before M2.

11. **Deep-audit sampling — the only way to measure what we miss.** The ledger cannot reveal false negatives: a violation nobody catches produces no row, so the metrics look best exactly where coverage is worst. Promotion inherits this — it operates only on the *caught* distribution and is structurally incapable of addressing never-caught violations. The measurable fix is a periodic **gold-standard audit**: take a sample of code, run it deliberately over-budget with every applicable rule loaded, slow and expensive, a few times a year, and diff the result against what routine auditing caught on the same code. That delta is the false-negative estimate, and unlike FR-8.2 it does not depend on anyone filing a report. Not currently in any document. It is also the only defensible basis for ever claiming we catch what others miss — until it has run, that claim should not be made (see `competitive-advantages.md` §5 caveat).

12. **Shadow sampling to detect silent narrowing.** A promoted check is built from violations already seen, so it quietly becomes the *de facto* definition of the rule — and once the rule is ejected from the LLM path, the mechanism that could have found a novel violation shape is gone. This failure is self-concealing: the metrics improve because nothing is being caught, not because nothing is wrong. Guard: keep routing a promoted rule to its auditor on a small fraction of eligible diffs and compare against the check. Persistent auditor-only findings mean the ≥90% signature assumption has decayed and the rule returns to `hybrid`. Costs a few percent of audits.

13. **Is promotion global or per-client?** The ≥90% single-signature threshold is measured against one codebase's idioms. A rule promotable at CampusHQ may not be promotable at a client whose team writes queries differently — which would make `enforcement` a per-deployment property, while the rule record in `design-plan.md` §3.1 currently treats it as a property of the rule itself. Unresolved, and it interacts with check-pack distribution (FR-3.6), since a check pack compiled from the index would carry a promotion decision that may not hold at the site it runs on.

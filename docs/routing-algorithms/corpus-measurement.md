# Plumbline — Corpus Measurement

**Canonical source for At Dawn corpus size and estimated atom count.** Other documents cite this file rather than carrying their own figures; earlier numbers in `plumbline-plan.md` and `competitive-advantages.md` are superseded by it.

**Measured:** 2026-07-31 against `~/code/at-dawn-standards` @ `main`
**Status:** corpus size is *measured*; atom count is *estimated* from a single hand-atomized calibration file. The estimate becomes a measurement when Slice 1 completes Stage 1 on a real domain.

---

## 1. Method

Reproducible from the standards repo root. Re-run before quoting any figure externally.

```bash
# corpus size
find . -maxdepth 1 -name "*.md" | xargs wc -l          # top-level standards
find . -name "*.md" | xargs wc -l                       # whole repo
find . -name "*.md" | xargs cat | wc -c                 # bytes

# rule structure — At Dawn standards use an "## R<n>" section convention
find . -maxdepth 1 -name "*.md" | xargs grep -hE '^#{2,3} R[0-9]+' | wc -l

# restatement surfaces (these do NOT yield atoms — see §4)
find . -maxdepth 1 -name "*.md" | xargs awk '/^#{2,3}.*[Aa]nti-[Pp]attern/{f=1;next} /^#{1,3} /{f=0} f&&/^[[:space:]]*[-*] /{c++} END{print c}'
find checklists products -name "*.md" | xargs grep -hE '^[[:space:]]*[-*] \[ \]' | wc -l
```

## 2. Results

| Measure | Value |
|---|---|
| Top-level standards | 22 files · 10,226 lines · ~352 KB |
| Whole repo (incl. `checklists/`, `products/`, `templates/`, `.agents/skills/`) | 37 files · 12,202 lines · ~432 KB |
| Words (top-level) | ~46,000 |
| **`R`-sections** | **133** across 15 files |
| Bullets total / carrying normative modals | 818 / 153 |
| Anti-pattern bullets | 176 |
| Checklist checkboxes | 192 |
| Table rows | 432 |

Seven top-level files carry no `R`-sections. Four of them are normative and need separate treatment at Stage 1: `multi-tenant-data-access.md` (781 lines, prose + code, no bullets), `PRINCIPLES.md` (277), `ai-driven-development-sop.md` (244, largely process), `AGENTS.md` (252, largely agent operating instruction). The remainder (`README.md`, `GEMINI.md`, `task-completion-checklist.md`) are navigational or restatement.

## 3. Calibration

`secrets-management.md` was atomized by hand as the worked example (see `standards-conversion-methodology.md` Stage 1):

| | |
|---|---|
| Input | 7 `R`-sections · 379 lines |
| Output | **14 atoms** |
| Ratio | **2.0 atoms per `R`-section** · one atom per ~27 lines |

Enforcement spread of those 14: 1 `toolchain`, 8 `deterministic`, 3 `hybrid`, 1 `llm`, 1 not code-decidable. Secrets is unusually mechanical; do not generalize the 64% mechanical share to the whole corpus.

**Caveat:** one calibration file, chosen because it is dense with absolute prohibitions (`R4` alone yielded six atoms). Advisory-heavy standards (`ui-development.md`, `observability.md`) will run below 2.0. This is the estimate's largest source of error and the reason for the ±15% band below.

## 4. Atom estimate — ~320 (range 280–370)

| Source | Basis | Atoms |
|---|---|---|
| 15 `R`-structured standards | 133 `R` × 1.8–2.2 | 240–295 |
| 4 non-`R` normative files | line-based, high out-of-band share | 40–75 |
| Anti-pattern summaries (176 bullets) | restatements → dedupe | **~0** |
| Checklists (192 checkboxes) | restatements → dedupe | **~0** |
| **Total** | | **280–370, central ~320** |

Anti-pattern sections and checklists contribute **provenance references and `violation_exemplars` raw material, not rules**. Every one of the 9 bullets in `secrets-management.md`'s "Anti-Patterns — Summary" restates `R1`, `R3`, `R4` or `R5`. This is the direct answer to the exemplar-authoring open question in `routing-algorithms.md` §7: the anti-pattern sections already exist and are written in exactly the register retrieval needs.

## 5. Two counts, both correct — do not conflate them

The corpus has **two legitimate sizes**, and quoting the wrong one for the wrong claim is the easiest mistake to make here.

| | **Reading load** | **Atom count** |
|---|---|---|
| What it counts | Directive-shaped items an agent sees if it loads every document | Distinct enforceable rules after Stage 1 dedup |
| Value | **~1,300** (133 `R` + 818 bullets + 176 anti-pattern + 192 checkboxes) | **~320** |
| March 2026 equivalent | 955 (quoted as "600+") | not measured |
| Use it for | The attention-budget argument — restatements still consume attention, so they belong in this number | Index sizing, routing, per-domain budgets, engagement pricing |

The plan's "600+ directives loaded when an agent reads all documents" (§3) is therefore **not an error** — it is the reading-load count, and it is the correct number for that sentence. It has simply grown: the same measure is ~1,300 today.

What *is* an error is using either number for the other's purpose. The index does not contain 1,300 records, and an agent reading the standards is not exposed to only 320 directives.

### Genuinely superseded

| Old claim | Where | Correction |
|---|---|---|
| "~150K lines" | `competitive-advantages.md` (7 places) | Wrong by ~12×. The `150` was **kilobytes** measured March 2026, transcribed as lines. Actual: 12,202 lines / ~432 KB. |
| "600+ individual **rules**" | `plumbline-plan.md` §1 | Wrong word, right number. ~1,300 *items* are read; they reduce to ~320 distinct *rules*. Both figures exceed any measured budget, so the argument is unchanged — but "rules" implies the index count, which is ~320. |

Real growth since March 2026: ~150 KB → ~352 KB in the top-level standards (2.3×), while `R`-sections went 119 → 133 (1.12×). **The corpus is deepening — more examples, more rationale — considerably faster than it is broadening.** That is favourable for atom count and unfavourable for anyone reading it end to end, which is precisely the case for routing.

## 6. Implications

**~320 is a corpus statistic, never a context statistic.** No auditor is ever loaded with the corpus — a real packed context is ~15–25 rules (see "Routing is comfortable at this scale", below). The corpus figure exists to (a) size the counterfactual that justifies routing, (b) size the index and predict domain splits, and (c) price the conversion engagement. If a document uses it to describe what an agent receives, that document is wrong.

**The attention-budget argument survives the smaller number.** It never rested on corpus bytes — `competitive-advantages.md` §"The constraint is attention" already concedes the corpus fits a 1M window. It rests on simultaneous *conditional* directive count, and ~320 conditional, cross-file directives is still far past IFScale's knee (best models ~68% at 500 *simple* keyword instructions). Quote 320; it is defensible and reproducible.

**Routing is comfortable at this scale.** ~320 atoms over ~8–10 domains ≈ 35 per domain; strip an assumed ~45% mechanical share and ~19 LLM-routed rules remain per domain. A typical diff activates one to three domains, so real auditor contexts land at ~15–25 rules plus always-load criticals — inside any plausible measured budget. Confirms the sizing note in `routing-algorithms.md` §1: at 320 rules × a few vectors, in-process numpy suffices; pgvector is not yet required.

**First domain-split candidates** (Stage 3 compares per-domain counts to budgets at formalization time, before calibration):

1. **Frontend** — `typescript-frontend.md` (13 `R`) + `ui-development.md` (11 `R`) = 24 `R` ≈ 48 atoms
2. **Backend/API** — `python.md` (11 `R`) + `api-design.md` (9 `R`) = 20 `R` ≈ 40 atoms

**Tier 3 grows fastest** long-term, since technology-bound rules multiply with stack breadth across 50+ repos. Atom count is not the scaling risk; Tier 3 breadth is.

## 7. Re-measure when

- Before quoting any corpus figure externally (§1 commands, ~30 seconds)
- At the start of each conversion slice — Stage 1 replaces this file's estimate with measured atom counts per domain, and the delta between estimate and actual is the throughput datum needed to price engagements (methodology known unknown #1)
- Quarterly, alongside the attention-budget re-measurement (`routing-algorithms.md` §2)

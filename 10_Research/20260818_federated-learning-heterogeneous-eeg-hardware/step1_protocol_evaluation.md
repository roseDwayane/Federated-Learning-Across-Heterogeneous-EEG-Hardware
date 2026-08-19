---
session_id: "20260818"
topic: "Hardware-agnostic federated learning across heterogeneous-channel EEG devices via orthogonally-constrained client-private spatial projection"
date: "2026-08-18"
stage: "planning/evaluate-protocol"
verdict: "APPROVED WITH NOTES"
evaluator_role: "independent-expert (simulated)"
---

# Protocol Evaluation / 協議評估

> Topic / 研究主題: Hardware-Agnostic Federated Aggregation for heterogeneous-channel EEG
> Protocol evaluated / 受評協議: `step1_protocol.md`
> Verdict / 裁定: **APPROVED WITH NOTES**
> Date / 日期: 2026-08-18
> Evaluated pre-search / 搜尋前評估: yes (`current_step: 1`) — this is a genuine prospective gate, not a retrospective audit.

## Summary / 摘要

The protocol is internally coherent on all three Kitchenham consistency checks: the search axes derive from the research questions, the extraction fields will answer them, and the synthesis plan matches both the data those fields will produce and the frozen PRISMA 2020 reporting standard. The per-RQ framework split (PICOC for RQ1/RQ3, PCC for RQ2) is correctly reflected in §2 and correctly honored by §6/§7 — RQ2 is not asked to supply a comparator it never asserted, while §5 still specifies a design-matched appraisal instrument, so the scope judgement does not leak into an appraisal exemption.

One genuine recall hole was found and is the only substantive finding: **RQ3's Comparison slot names `median, trimmed mean, Krum` as robust-aggregation baselines, but none of those terms appears in any of the five search axes or five queries** — while §6's `aggregation_rule` codebook explicitly enumerates them as an extractable category. The protocol therefore plans to extract a category its search cannot reliably surface. This is `improvable` (a one-line edit to axis A4 or Q5), not `blocking`, and does not corrupt RQ1 or RQ2. Searching may proceed, but the fix is cheap and should be applied first.

/ 繁體中文：本協議通過 Kitchenham 三項一致性檢查——搜尋軸源自研究問題、抽取欄位能回答問題、綜整計畫同時符合資料形態與已凍結的 PRISMA 2020 規範。RQ 分層框架（RQ1/RQ3 用 PICOC、RQ2 用 PCC）在 §2 正確呈現，且 §6/§7 確實尊重 RQ2 的 `comparison_required: no`，同時 §5 仍保有與研究設計相符的評讀工具，故此範圍判斷未外溢成評讀豁免。唯一實質發現是召回缺口：**RQ3 的對照組列出 median、trimmed mean、Krum，但這些詞未出現在任何搜尋軸或查詢字串中**，而 §6 的 `aggregation_rule` 編碼表卻明列此類別——協議計畫抽取一個其搜尋策略無法穩定找到的類別。此屬 `improvable`（修一行即可），非 `blocking`。

## Check 1 — Search ⟵ Questions / 搜尋字串 ⟵ 研究問題

**Axis structure verdict / 軸結構裁定: orthogonal-Boolean ✓** — §3 carries five OR-clustered axes (A1–A5) composed with `AND`, and every query has both a `boolean_query` and a `flat_query`. This is not a flat-keyword-bag defect. Deviation D2 correctly records that P1 supplied flat strings only and that the axis decomposition was added at P2 **without changing any query's intent** — so P1's plan is not invalidated and no rebuild is owed.

| RQ | Covered by search string(s) | Verdict |
|----|-----------------------------|---------|
| **RQ1** (PICOC — projection vs homogenising preprocessing) | Q1 = A1 ∧ A2 ∧ A3, exactly the RQ's Population/Intervention/Context concepts; Q2 catches the terminology variants (`model-heterogeneous`, `feature space heterogeneity`, `vertical FL`) | **covered** |
| **RQ2** (PCC — inventory of alignment mechanisms) | Q3 = A4 **deliberately un-AND-ed with A3**; Q5 = A1 ∧ A4 | **covered** |
| **RQ3** (PICOC — reliability-weighted aggregation) | Q5's aggregation cluster (`"aggregation weighting" OR "robust aggregation" OR …`) covers the Intervention arm; **the named comparators are not covered** | **partial** |

**Evidence and reasoning / 證據與理由:**

- **RQ2's un-AND-ing is correct, not a scope leak.** §3 records Q3's strategy as *"mechanism — A4 alone, un-AND-ed with A3 (RQ2's reach into non-EEG venues)"*. Under the ordinary orthogonality rule this would look like a missing axis, but RQ2's Context slot is explicitly *"any domain … **deliberately domain-agnostic**, because the same problem is named differently across communities and the EEG literature alone will not surface it."* AND-ing A3 onto Q3 would enforce a constraint the RQ specifically disclaims. The search matches the question.
- **No scope creep.** Every axis traces to a question concept. A5 (rigor/outcome) is marked *optional, for Q4* and serves RQ1's grounding requirement (I4) rather than introducing a new concept.
- **The Outcome slot's omission is justified and correctly recorded.** §3's `Dropped from search` states outcome terms are not AND-ed because they are inconsistently reported in titles/abstracts, and become a §4 screening criterion instead. This is the correct disposition — the *anchor* concepts (Intervention/Population) are all searched; only the non-searchable slot was dropped.
- **FINDING F1 — the robust-aggregation recall hole.** RQ3 §2 lists `robust-aggregation baselines (median, trimmed mean, Krum)`. A `grep` across all five axes and all five queries returns **zero** occurrences of `Krum`, `Byzantine`, or `trimmed`. Q5's `boolean_query` requires the literal phrase `"robust aggregation"` — the canonical papers in this line (Blanchard et al.'s Krum; Yin et al.'s trimmed-mean/median) are titled and abstracted around *Byzantine robustness*, not that phrase, so they would not match. Meanwhile §6's `aggregation_rule` field enumerates `robust (median/trimmed/Krum)` as a category to be extracted. **A protocol should not plan to extract what it has not planned to find.**
- **Unreachable-venue handling is exemplary and needs no action.** D4 pre-declares IEEE/Scopus/WoS as unreachable *before* searching, with four concrete compensating measures (dual query forms, snowball enriched 8→12 weighted toward IEEE-published anchors, arXiv-version substitution with venue recorded, unretrievable-but-known items logged not dropped). Kitchenham's requirement is that no single source finds all studies and that gaps be disclosed — this is disclosure plus compensation, made in advance.

## Check 2 — Extraction ⟶ Questions / 抽取欄位 ⟶ 研究問題

| RQ | Fed by extraction field(s) | Verdict |
|----|----------------------------|---------|
| **RQ1** | `population_dataset`, `heterogeneity_type`, `method_summary`, `baselines_compared`, `outcome_metrics`, `reported_result`, `handles_low_channel_case` | **answerable** |
| **RQ2** | `alignment_mechanism` (categorical + `other:<proposed>` escape), `heterogeneity_type` | **answerable** |
| **RQ3** | `aggregation_rule`, `baselines_compared`, `outcome_metrics`, `reported_result` | **answerable** |

**Evidence and reasoning / 證據與理由:**

- **Working backwards from each RQ, the needed evidence exists as a field.** RQ1 asks whether the constrained projection beats homogenising preprocessing — answering it needs the comparators actually run (`baselines_compared`), the metric (`outcome_metrics`), and the headline numbers (`reported_result`, specified as *"free-text + numbers … so C5 can compare rather than paraphrase"*). RQ3 needs the same plus the rule itself (`aggregation_rule`). Both are present.
- **`comparison_required: no` on RQ2 is correctly honored.** RQ2's `evidence_target` is `corpus-level-presence` — it inventories what exists. §6 feeds it a categorical `alignment_mechanism` field rather than a comparator field, which is the right shape. **Per Check 2's rule, the absence of a comparator field for RQ2 is NOT flagged as a defect** — demanding one would require a comparison the review never asserted. Critically, this scope judgement has not leaked into an appraisal exemption: §5's Methodological-Quality checklist still applies a six-marker instrument to every included study regardless of which RQ it serves.
- **No orphaned fields.** All 15 §6 fields serve either an RQ, §5 quality weighting (`quality_score`, `quality_markers_met`, `study_design`), identity (`citation_key`, `year`, `venue`, `doi_or_arxiv`), or the declared manuscript handoff (`relation_to_manuscript`). No extraction overhead without analytic payoff.
- **Drift resistance is adequate.** The two fields carrying the most interpretive load are constrained to enumerated codes (`heterogeneity_type`, `alignment_mechanism`, `aggregation_rule`) with an `other:<proposed>` escape hatch, rather than left free-text. For a single reviewer across ~40–70 papers this is the right defence against category drift.
- **NOTE F2 — `handles_low_channel_case` is under-specified at the boundary.** The field is `yes/no/partial` and §7 correctly identifies it as *"the review's sharpest discriminator."* But the protocol does not define what earns `partial` — e.g. a paper handling $C_k < d$ only via zero-padding, or only in a simulation rather than on real low-channel hardware. Since the RQ1 gap claim rests on this column, the tie-break rule should be fixed before extraction, not improvised at paper 30.

## Check 3 — Synthesis ⟶ Questions / 綜整計畫 ⟶ 研究問題

**Synthesis plan verdict: appropriate / 適切**

- **Method fits the data.** §7 declares descriptive/narrative synthesis with structured tables and states that **no quantitative pooling is intended**, giving the reason: included studies differ in datasets, channel configurations, backbones, and split protocols to a degree that makes a pooled effect size meaningless. This matches Kitchenham's own observation that SE/computational SLRs are qualitative in nature and meta-analysis is usually infeasible. The protocol pre-empts the mis-scoring risk explicitly: *"R3 should not score this review down for the absence of a meta-analysis it explicitly declined."* That is the correct place to say it — before results.
- **The synthesis answers rather than summarizes.** The central object is a comparison table keyed on `heterogeneity_type` × `alignment_mechanism` × `handles_low_channel_case`, with the stated logic that *"the gap claim in RQ1 stands or falls on whether any cell combines genuine input-dimension heterogeneity with a structural alignment guarantee **and** a working low-channel case."* This is a falsifiable test of the review's own thesis, not a study-by-study recap — and empty cells are kept visible as gap evidence rather than dropped, which is what makes the negative result auditable.
- **Consistent with the frozen reporting standard.** `reporting_standard: PRISMA 2020` and the synthesis plan agree: PRISMA governs the flow/counts (produced by the `rsrch-C-flow` side-step from C1→C3 counts) and the 27-item checklist, neither of which requires pooling. No mismatch between §7 and §0.
- **The per-RQ evidence-target split is carried into synthesis correctly.** §7 states a low-quality study may still be cited for existence-of-approach (RQ2's `corpus-level-presence`) while being excluded from outcome comparisons (RQ1/RQ3's `study-level-outcome`). This is exactly why §0 records evidence targets per RQ, and it is the right way to let a weak paper inform an inventory without contaminating an effect claim.
- **Theme count is proportionate.** Six expected themes for a 40–70 paper corpus, explicitly marked *"to be confirmed, not forced, by what C1–C4 actually return"* — the correct hedge for a pre-search plan.

## Check 4 — Prospective DARE Questions / 前瞻品質問題

| Adapted DARE question | Protocol § | Pass? |
|-----------------------|-----------|-------|
| Will the inclusion/exclusion criteria be described and appropriate? | §4 | **yes** — I1–I4 with an explicit "I1 AND at least one of I2–I4" rule; E1–E6 with E1 correctly identified as the highest-volume exclusion (non-IID papers); the pre-2016 foundational-anchor exception is stated rather than left implicit |
| Is the planned search likely to cover all relevant studies? | §3 | **yes, with the F1 caveat** — 4 sources × 5 strategies × 2 query forms + 12 enriched snowball seeds + 16 known items; the IEEE/Scopus/WoS gap is disclosed and compensated in advance. F1's comparator hole is the one identified shortfall |
| Does the protocol require quality/validity assessment of included studies? | §5 | **yes** — a six-marker methodological checklist (baselines, ablations, statistics, reproducibility, benchmark rigour, claim discipline) with 1–5 anchors, adapted to CS/ML rather than borrowed from clinical-trial appraisal, and applied to every included study |
| Will the extracted data be adequate to describe the studies? | §6 | **yes** — 15 fields covering identity, population, mechanism, comparators, outcomes with numbers, quality, and manuscript routing |

## Check 5 — Completeness & Freeze Hygiene / 完整性檢查

- **All ten components (§0–§9) present and filled.** No `(待補)` / `TBD` / `TODO` placeholders — a scan for brace-templates returns only LaTeX math (`$W_k \in \mathbb{R}^{d \times C_k}$`) and legitimate code references (`\cite{}`, `\bibitem{}`), not unfilled template slots.
- **Thresholds are concrete numbers, not vague.** §5 fixes weights (0.50 / 0.30 / 0.20), the composite formula, and cut-offs (≥3.50 include · 3.00–3.49 borderline · <3.00 exclude). §3 fixes a target yield (40–70) and a three-part completion criterion. Downstream C2/C3 read these as authoritative and will not have to improvise.
- **§8 deviation log is present and correctly pre-filled, not empty.** The five rows (D1–D5) all record *protocol-construction* decisions made at P2 — a reconstructed P1 assessment, the axis decomposition, the per-rq mode, the unreachable-venue declaration, and the known-item import. This is the right use of the log: each is a documented departure from the pipeline's default assumptions, recorded before the search rather than discovered after it. The log is not "dirty" for being non-empty.
- **Registration decision is concrete and correctly timed.** §9 selects OSF over PROSPERO with a substantive reason (PROSPERO's scope is health-outcome research on human participants; this review's outcome is ML decoding accuracy, so PROSPERO would likely reject it), sets timing to *before* C1, and specifies the fallback Methods wording if the user skips registration. This is a well-reasoned deviation from the systematic-review default rather than an oversight.

## Check 5b — Authority Completeness & P1-Inheritance Hygiene / 權威欄位與 P1 繼承檢查

- **`pipeline_mode: "composite-screen"` is present in the frontmatter** and agrees with the §0 frozen decisions: `scale_target: standard` (not survey-grade) and `review_type: systematic` (not conceptual). Internally consistent — no mode contradiction.
- **`question_framework_mode: "per-rq"` is coherent with §2.** Each RQ carries its own frame and its own slots: RQ1 PICOC, RQ2 PCC, RQ3 PICOC. The frontmatter's `question_framework: "PICOC"` correctly names the dominant frame while §2 holds the per-question detail, exactly as the `_framework_note` specifies. Not a `single`-claiming protocol with mixed frames.
- **`evidence_target` / `comparison_required` present and honored** — recorded per RQ in §0 and §2 (RQ1/RQ3 `study-level-outcome`/`yes`; RQ2 `corpus-level-presence`/`no`), and respected by §6/§7 without waiving §5 appraisal. Logged here so `rsrch-R3-evaluate`'s DARE Q3 judges this review against what it actually claims.
- **P1 `unresolved_questions`: none existed to answer.** P1 wrote no `review_design_assessment` block at all. §0 does not paper over this — it records the absence explicitly, derives `candidate_purpose` as `estimate-or-compare` from the RQ semantics, attributes the genre/scale to the user's conductor-checkpoint decision, and logs the reconstruction as D1. **This is the correct handling**: the reconstruction is traceable to a stated input rather than appearing ex nihilo. No unexamined assumption is buried.
- **`scope_boundedness` unprobed but not load-bearing.** No probe was run (P1 wrote no assessment). However §3's completion criterion does not rest on the evidence base being bounded — it rests on query×source exhaustion plus a snowball round surfacing nothing new, which is self-terminating regardless of corpus size. The protocol additionally treats a yield materially below 40 as a §8-loggable finding rather than a licence to relax criteria. **No blocking finding**; the risk this check exists to catch is structurally absent here.
- **Framework override ⇒ search-plan validity.** P2 did not override a P1 framework proposal — P1 recorded a PICO-shaped block and P2 promoted it to PICOC (adding Context) and split RQ2 to PCC. Per the invalidation rule, adding Context is a slot addition, not a core-concept change, and RQ2's PCC split *widened* rather than redefined its concepts. §3's axes were decomposed (D2) with intent preserved. **No rebuild owed**; carried-over intent is legitimate here.

*(Check 6 — Survey-grade soundness: **not applicable**, `pipeline_mode: composite-screen`. Skipped.)*

## Findings & Required Actions / 發現與所需行動

1. **[NOTE — `improvable`]** **F1: RQ3's named robust-aggregation comparators are unsearchable.** `median`, `trimmed mean`, and `Krum` appear in RQ3's Comparison slot (§2) and in `aggregation_rule`'s codebook (§6), but in **no axis and no query** (§3). Q5's `boolean_query` requires the literal phrase `"robust aggregation"`, which the canonical Byzantine-robustness papers do not use in their titles/abstracts.
   → **Fix target**: P2 §3. **Effort**: one edit — extend axis **A4** (or Q5's cluster) with `OR Krum OR "Byzantine-robust" OR "trimmed mean" OR "coordinate-wise median"`. Log as a §8 deviation row (D6).
   → *Not blocking*: RQ3's *Intervention* arm (reliability-weighted aggregation) is covered, and the 12-seed snowball plus `baselines_compared` extraction would likely surface these papers as cited comparators anyway. But relying on the snowball to repair a known query gap is weaker than fixing the query.

2. **[NOTE — `improvable`]** **F2: `handles_low_channel_case` lacks a boundary rule.** The `yes/no/partial` field is the discriminator the RQ1 gap claim rests on (§7), but `partial` is undefined — a paper handling $C_k < d$ only by zero-padding, or only in simulation rather than on real low-channel hardware, has no assigned code.
   → **Fix target**: P2 §6. **Effort**: one edit — add 2–3 tie-break rules (e.g. *"`partial` = handles $C_k < d$ only via padding/interpolation, or only in simulation; `yes` requires a native mechanism evaluated on real low-channel recordings"*). Log as §8 (D7).
   → *Not blocking for the search* (it affects extraction, which is C4 — there is time), but fixing it now costs one line and prevents mid-extraction drift on the review's most load-bearing column.

3. **[NOTE — no action required]** **F3: single-reviewer screening is correctly disclosed, not hidden.** §4's selection procedure states Cohen's κ is unavailable, names the Checkpoint-2 human adjudication as the substituting control, and requires R3 to disclose *"single-rater screening; inter-rater agreement not assessed"* as a limitation. This is the honest handling; recorded here so R3 does not re-flag it as an undisclosed weakness.

**No blocking findings.** The protocol coherently maps questions → search → extraction → synthesis, and the two notes are single-line edits rather than re-designs. Neither routes to P1.

---

> **Planning gate decision / 規劃關卡裁定**
>
> **APPROVED WITH NOTES** → `protocol_evaluated: true` is set; the user may proceed to `rsrch-C1-identify` (the search).
> **Recommended (not required)** before searching: apply F1 and F2 via a quick `rsrch-P2-develop-protocol` touch-up and log them as §8 rows D6/D7. F1 in particular is cheapest to fix now — after the search has run, a query gap can only be repaired by re-running the search or by accepting the limitation in the deviation log.
>
> 裁定為「通過並附註記」。可直接進入 `rsrch-C1-identify` 搜尋階段；但建議先花一分鐘修補 F1（RQ3 對照組詞彙缺漏）與 F2（`partial` 邊界規則），並在 §8 補上 D6/D7 兩列。F1 尤其宜現在修——搜尋跑完後，查詢缺口只能靠重跑搜尋或在偏差紀錄中承認限制來處理。

---

Files / 檔案: `step1_protocol_evaluation.md`
Next step / 下一步: `rsrch-C1-identify` (approved) — optionally preceded by a `rsrch-P2-develop-protocol` touch-up for F1/F2

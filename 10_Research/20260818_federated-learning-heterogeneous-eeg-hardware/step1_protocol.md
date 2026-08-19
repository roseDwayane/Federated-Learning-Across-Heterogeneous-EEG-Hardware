---
session_id: "20260818"
topic: "Hardware-agnostic federated learning across heterogeneous-channel EEG devices via orthogonally-constrained client-private spatial projection"
date: "2026-08-18"
protocol_status: "frozen"
pipeline_mode: "composite-screen"
_pipeline_mode_note: "THE authoritative mode field. Every downstream C/R stage branches on this — they must not read P1's requested_scale / requested_genre."
review_type: "systematic"
question_framework_mode: "per-rq"
question_framework: "PICOC"
_framework_note: "question_framework applies when mode=single or custom. When mode=per-rq, the per-question frames live in §2 and this names the dominant one."
reporting_standard: "PRISMA"
scale_target: "standard"
survey_archetype: "none"
---

# Review Protocol / 審查協議

> Topic / 研究主題: Hardware-Agnostic Federated Aggregation for heterogeneous-channel EEG（跨異質通道 EEG 硬體的硬體無關聯邦聚合）
> Frozen / 凍結日期: 2026-08-18
> **Kitchenham Planning gate — methods fixed before search begins.**
> **Kitchenham 規劃階段關卡 —— 搜尋開始前先固定方法。**

## 0. Review Type, Framework & Reporting Standard / 文體、框架與報告規範

**P1 candidates (what was inherited) / P1 候選（繼承自）:**
- **Candidate review family / 候選審查家族**: *absent* — `step0_session_config.json` carries **no `review_design_assessment` block** (the session predates it, or P1 exited before writing it). P1 delivered a PICO + 5 queries only.
- **Purpose / 目的**: not recorded by P1 → **derived here** as `estimate-or-compare` (the RQs ask whether a proposed mechanism works and how it compares to named alternatives).
- **Requested genre / scale / 使用者交付選擇**: not recorded by P1 → **supplied by the user at the conductor checkpoint (2026-08-18)**: evidence-synthesis genre, `standard` scale, scoped to support the existing manuscript `main.tex`.
- **P1 unresolved questions / P1 待解問題**: none were recorded. The *structural* gap — a missing assessment block — is itself the finding, and is answered in full by the frozen decisions below. No question is left dangling; §8 row D1 logs the reconstruction.

**Frozen decisions (the authority) / 凍結決策（權威）:**
- **Pipeline mode / 管線模式**: `composite-screen` — **every downstream C/R stage branches on this field**
- **Review type / 文體**: **systematic** — Step A of `framework_decision.md` §2 lands on type #1: the question is focused and criteria-driven ("does this mechanism work, and how does it compare?"), with named comparators, intending a synthesised answer. Step B (Munn) confirms: none of the six scoping indications fire — the field's boundaries are already clear (the manuscript names its competitors precisely), and the review is not a precursor to a later SR. The systematic indication does fire: the question is about **feasibility and effectiveness** of an approach. / 屬系統性回顧：問題聚焦、有明確對照組、目標是綜整出結論，而非描繪尚未清楚的領域邊界。
- **Question framework / 問題框架**: **PICOC** (dominant; per-RQ frames in §2) — the researcher **applies** an intervention against named comparators and measures outcomes, so this is PICO-family, *not* PECO (channel count is a property of the recording hardware the method must accommodate, not an exposure whose effect is being observed). **Context is promoted to a first-class slot** because deployment hardware materially changes applicability: a 3-channel consumer headset is not a smaller 128-channel cap but a genuinely lower-rank observation of the same cortical sources — the manuscript's own central claim. That is exactly Kitchenham's PICOC criterion, and P1's `setting` slot is Context under another name. / 採 PICOC：研究者主動施加介入並與具名對照比較（故屬 PICO 家族而非 PECO）；而硬體部署情境會實質改變方法適用性，故 Context 升為獨立欄位。
- **Reporting standard / 報告規範**: **PRISMA 2020** — Step D maps systematic → PRISMA 2020 (flow diagram + 27-item checklist). The flow figure is produced by the `rsrch-C-flow` side-step from the C1→C3 counts. This is a genuine completeness claim, not a borrowed figure: the search is intended to be exhaustive within the declared sources. / 系統性回顧對應 PRISMA 2020，且此處為真正的完整性宣稱，而非借用式流程圖。
- **Scale target / 規模目標**: **standard** — target 40–70 papers identified. The review's job is to ground and defend one manuscript, not to map a field at CSUR scale.
- **Survey archetype / 綜述原型**: none (not a survey-grade run).
- **Question-framework mode / 框架模式**: **per-rq** — see §2. RQ1 and RQ3 are PICOC effect questions; RQ2 is a **PCC inventory question** (what alignment/coordination mechanisms exist, used where), which would be distorted by force-filling I/C/O slots. Freezing them separately is what keeps RQ2's search broad enough to reach the vertical-FL and Riemannian-optimization literatures that use none of this review's vocabulary.
- **Evidence target / 宣稱單位**: **mixed** — RQ1/RQ3 are `study-level-outcome`; RQ2 is `corpus-level-presence` (see §2).
- **Comparison required / 需要對照**: **conditional** — `yes` for RQ1 and RQ3 (both assert a comparative claim); **`no` for RQ2**, which inventories what exists. P3/R3 must not demand a comparator for RQ2. This does **not** waive appraisal: every included study is still assessed in §5 with an instrument matched to its actual design.
- **Evidence source / 證據來源**: **mixed** — fresh search (C1's 5 queries) **plus** an imported known-item seed set of 16 references already in `main.tex`'s bibliography (see §3).
- **Framework provenance / 框架出處**: Layer 1, offline — `references/framework_decision.md` walked in full (§2 Grant & Booth 2009 typology → §3 Munn et al. 2018 SR-vs-scoping tree → §4 type→framework map → §5 EQUATOR-sourced type→guideline map). No Layer-2 WebFetch was needed; every decision is covered by the frozen reference. Cite `grant2009typology`, `munn2018scoping`, `kitchenham2007slr` (PICOC), `page2021prisma` in the manuscript Methods.
> These are the authority for the whole pipeline. Every downstream stage reads them **from here** — never from P1's `review_design_assessment`, which in this session does not exist.

## 1. Background / 背景

Brain–computer interface research is simultaneously data-starved and privacy-constrained: deep decoders need pooled multi-subject data to generalise, but EEG is among the most sensitive biometrics collectable. Federated learning (FL) resolves the privacy half of that tension while inheriting a hidden assumption from its mobile/IoT origins — that every client trains an identical model on identically-shaped input. EEG breaks this immediately: clinical systems record 64–128 channels, prosumer headsets 16–32, consumer wearables as few as 3–4. FedAvg and its successors require structural homogeneity, so federated BCI networks remain confined to single-device ecosystems.

Two features distinguish this from the generic "heterogeneous FL" problem studied in systems venues, and both determine what this review must cover. First, the heterogeneity is **not a compute-budget proxy**: a 3-channel headset is a genuinely lower-rank projection of the same cortical sources, not a smaller version of a 128-channel cap — so compression-based approaches (pruning, quantization, sub-networks) have nothing to compress from on the consumer side. Second, the failure mode of naive aggregation is not merely accuracy loss but **representational collapse** of the shared latent space: an unconstrained local input layer can rotate, scale, or permute its output arbitrarily while still minimising local loss, silently corrupting other clients' contributions.

This review exists to establish, on an auditable evidence base, whether that gap is genuinely open — and to supply the citation backbone for the manuscript at `main.tex`, whose Related Work currently names its competitors in prose but contains **zero inline citations against 16 bibliography entries with empty citation keys**. Three coverage areas are known-thin in that draft and are deliberately targeted here: orthogonality/Stiefel-manifold constraints used as a *federated coordination* mechanism rather than a training regulariser; the vertical-FL and feature-space-heterogeneity literature that solves a structurally identical problem in non-EEG vocabulary; and FL-for-EEG/BCI work beyond the single SAFE citation.

/ 繁體中文：BCI 研究同時受制於資料飢渴與隱私限制。FL 解決隱私問題，卻繼承了「所有 client 輸入維度相同」的隱含假設，而 EEG 硬體（臨床 64–128 通道、專業級 16–32、消費級 3–4）直接違反此假設。本問題與系統領域的一般「異質 FL」有兩點根本差異：其一，異質性並非算力預算的代理變數——3 通道頭戴裝置是同一皮質源的低秩觀測，而非 128 通道帽的縮小版，因此壓縮式方法在消費端無物可壓；其二，樸素聚合的失效模式不只是準確率下降，而是共享潛在空間的**表徵崩潰**。本回顧的任務是以可稽核的證據基礎確認此缺口是否真的開放，並為 `main.tex` 補上引用骨幹——該稿目前有 16 筆參考文獻但引用鍵全為空、內文零引用。

## 2. Research Questions / 研究問題

*(each RQ shows the slots of ITS OWN framework — never force-fill P-I-C-O)*

- **RQ1 (primary)**: In federated networks of EEG clients with mismatched electrode counts, does a client-private orthogonally-constrained spatial projection into a shared latent dimension achieve better task decoding than homogenising preprocessing (zero-padding, channel-intersection) or structure-homogeneous federated aggregation?
  - Framework: **PICOC**
  - Slots:
    - **P**opulation: federated networks of EEG/BCI clients performing motor imagery at mismatched channel counts (clinical 64–128 · prosumer 16–32 · consumer 3–4); MOABB-loaded benchmarks (PhysioNet eegmmidb, GrosseWentrup2009, BNCI2014_001, BNCI2014_004)
    - **I**ntervention: client-private spatial projection $W_k \in \mathbb{R}^{d \times C_k}$ into $d$ virtual channels, never uploaded; orthogonality penalty with direction set by $\mathrm{sign}(C_k - d)$, normalised by $m_k=\min(d,C_k)$; only the shared backbone $\theta$ federated
    - **C**omparison: FedAvg / FedProx; structure-homogeneous FL; zero-padding; channel-intersection; local-only per-site training; centralized pooled-data upper bound; unconstrained (non-orthogonal) projection; stock EEGNet
    - **O**utcome: binary left/right MI accuracy per hardware tier (especially the load-bearing 3-electrode site); convergence; communication cost
    - **C**ontext: cross-device federation spanning genuinely different recording hardware — the deployment condition that makes the comparison meaningful rather than a nuisance variable
  - Evidence target: **study-level-outcome** · Comparison required: **yes**

- **RQ2**: What mechanisms have been proposed to keep independently-trained, client-specific input layers geometrically compatible with a jointly-trained shared representation, and in what settings have they been applied?
  - Framework: **PCC** *(an inventory question — PICO's I/C/O slots would distort it and depress recall)*
  - Slots:
    - **P**opulation: federated / distributed / multi-view learning systems whose clients differ in **input feature space**, not merely in data distribution or compute budget
    - **C**oncept: mechanisms for latent-space alignment and coordination — orthogonality / Stiefel-manifold / Riemannian constraints, personalization-layer splits (private encoder + shared backbone), vertical FL and feature-space-heterogeneity methods, knowledge distillation, domain-adversarial and MMD alignment, Procrustes/gauge-fixing
    - **C**ontext: any domain (EEG, wearable sensing, multi-view learning, general FL) — **deliberately domain-agnostic**, because the same problem is named differently across communities and the EEG literature alone will not surface it
  - Evidence target: **corpus-level-presence** · Comparison required: **no** *(P3/R3 must not demand a comparator this RQ never asserts)*

- **RQ3**: Does hardware-fidelity-aware weighting of client updates at the server preserve global representation quality better than uniform or purely data-volume-proportional aggregation as the share of low-channel-count clients grows?
  - Framework: **PICOC**
  - Slots:
    - **P**opulation: as RQ1, with varying proportions of low-fidelity clients
    - **I**ntervention: reliability-weighted aggregation $r_k \propto \frac{n_k}{\sum_j n_j}\cdot\frac{\log(1+C_k)}{\log(1+C_{\max})}$ with median norm-clipping
    - **C**omparison: uniform averaging; $n_k$-proportional FedAvg weighting; robust-aggregation baselines (median, trimmed mean, Krum)
    - **O**utcome: global accuracy and its degradation curve as low-fidelity client share rises; representational alignment (CKA where paired probe data exists; domain-discriminator AUC / MMD where it does not)
    - **C**ontext: server-side aggregation under heterogeneous client reliability
  - Evidence target: **study-level-outcome** · Comparison required: **yes**

> **`comparison_required: no` on RQ2** tells `rsrch-P3-evaluate` and `rsrch-R3-evaluate` not to demand a comparator this review never asserted for that question. It does **not** waive appraisal — included studies are still assessed in §5 with an instrument matched to each study's actual design.

## 3. Search Strategy / 搜尋策略

**Sources / 資料來源**:

| Source | Rationale |
|---|---|
| **Semantic Scholar** | broad CS/ML coverage incl. preprints; citation graph powers snowballing |
| **OpenAlex** | widest open index; recovers DOIs and venue metadata the others miss |
| **arXiv** | where FL and ML methods papers appear first — load-bearing in a field moving this fast (the SAFE comparator is arXiv-only) |
| **PubMed** | the clinical/neuro index the CS-leaning sources under-cover; needed for the EEG/BCI half of RQ1 and RQ2 |


**Unreachable-venue flag / 無法觸及的資料庫（重要召回風險）**: **IEEE Xplore, Scopus, and Web of Science are not reachable** by this pipeline's tooling (no API keys). This is the single biggest recall risk in this protocol, and it bites unusually hard here: IEEE Xplore is the primary venue for *both* halves of this topic — EEG/BCI (TNSRE, TBME, EMBC) and federated-systems work (INFOCOM, IoT-J). **Compensating measures, pre-declared:** (a) every query is run in both `boolean_query` and `flat_query` form to maximise recall from the sources we do have; (b) the snowball seed set is enriched to ≥12 seeds (below) rather than the usual 8, weighted toward IEEE-published anchors, so IEEE-indexed work is reached through the citation graph instead of the index; (c) arXiv preprint versions of IEEE-published papers are treated as legitimate retrievals of the same work, with the published venue recorded during C1 metadata recovery; (d) any paper known by title but unretrievable is logged rather than silently dropped.

**Search axes / 搜尋概念軸** (orthogonal; OR within an axis, AND across axes):

| Axis / 軸                                                        | OR-cluster (synonyms / variants)                                                                                                                                                                                                                                                   |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **A1 Federation**                                               | `"federated learning" OR "federated averaging" OR FedAvg OR "distributed learning" OR "collaborative learning" OR "privacy-preserving learning"`                                                                                                                                   |
| **A2 Structural heterogeneity**                                 | `"heterogeneous clients" OR "model-heterogeneous" OR "architecture-heterogeneous" OR "system heterogeneity" OR "input dimension" OR "feature space heterogeneity" OR "vertical federated learning" OR "channel mismatch" OR "montage mismatch" OR "cross-device"`                  |
| **A3 Signal / population**                                      | `EEG OR electroencephalogra* OR "brain-computer interface" OR BCI OR "motor imagery" OR biosignal OR neurophysiolog* OR "wearable sensor"`                                                                                                                                         |
| **A4 Alignment mechanism**                                      | `orthogonal* OR "Stiefel manifold" OR Riemannian OR "spatial filter" OR "common spatial patterns" OR CSP OR "representation alignment" OR "latent space alignment" OR "personalization layer" OR "shared backbone" OR "private encoder" OR "knowledge distillation" OR Procrustes` |
| **A6 Robust aggregation** *(added at P3 review — deviation D6)* | `"robust aggregation" OR "aggregation weighting" OR Krum OR "Byzantine-robust" OR Byzantine OR "trimmed mean" OR "coordinate-wise median" OR "geometric median" OR "norm clipping"`                                                                                                |
| **A5 Rigor / outcome** *(optional, for Q4)*                     | `benchmark OR MOABB OR "cross-dataset" OR ablation OR "representational similarity" OR CKA OR "centered kernel alignment" OR MMD`                                                                                                                                                  |

**Dropped from search / 排除於搜尋字串**: the **Outcome** slot (accuracy, CKA, convergence) is deliberately **not** an AND-ed axis — outcome terms are inconsistently reported in titles/abstracts and AND-ing them collapses recall. Outcome becomes a **screening criterion** in §4 instead. Likewise the specific **Comparison** baselines (FedAvg, HeteroFL, …) are not AND-ed as a required axis; they appear as known-item seeds (below) and as screening signals.

**Queries / 查詢** — the 5 strategies frozen by P1 in `step1_search_queries.md`, here restated as Boolean compositions of the axes. P1 recorded only flat strings (this session predates the structured-axis upgrade); the axis decomposition is added here and logged in §8 (row D2). `boolean_query` → PubMed; `flat_query` → OpenAlex / Semantic Scholar / arXiv.

| ID | Strategy (axis operation) | boolean_query | flat_query |
|----|---------------------------|---------------|------------|
| Q1 | primary — A1 AND A2 AND A3 | `(A1) AND (A2) AND (A3)` | `federated learning EEG heterogeneous channels cross-device brain-computer interface motor imagery privacy-preserving decoding` |
| Q2 | terminology swap — A1 AND A2, biosignal-loosened A3 | `("model-heterogeneous federated learning" OR "architecture-heterogeneous federated learning" OR "system heterogeneity") AND ("input dimension" OR "feature space heterogeneity" OR "vertical federated learning") AND (EEG OR biosignal OR physiological)` | same, unquoted |
| Q3 | mechanism — A4 alone, un-AND-ed with A3 *(RQ2's reach into non-EEG venues)* | `("Stiefel manifold" OR "orthogonality constraint") AND ("neural network" OR "deep learning") AND (alignment OR collapse OR Procrustes OR gauge)` | `Stiefel manifold orthogonality constraint neural network optimization Riemannian representational collapse latent space alignment orthogonal Procrustes rotation gauge` |
| Q4 | methodology — A3 AND A5 | `(EEG OR "brain-computer interface") AND ("common spatial patterns" OR Riemannian OR "spherical spline" OR montage) AND (MOABB OR "cross-dataset" OR EEGNet OR benchmark)` | `EEG spatial filtering common spatial patterns Riemannian geometry cross-dataset transfer MOABB benchmark EEGNet compact convolutional network electrode montage interpolation spherical spline` |
| Q5 | cross-disciplinary — A1 AND (A4 ∪ A6), A3 loosened to wearables | `(A1) AND (A6 OR "partial model sharing" OR "multi-view learning" OR "shared backbone")` | `heterogeneous client aggregation weighting robust federated averaging Krum Byzantine trimmed mean coordinate-wise median knowledge distillation partial model sharing multi-view learning shared backbone private encoder wearable sensor fusion` |

**Supplementary / 補充策略**:
- **Known-item seed set (imported)**: the 16 references already in `main.tex`'s bibliography are treated as known items to be retrieved with full metadata and stable citation keys in C1 — McMahan (FedAvg), Li (FedProx), Diao (HeteroFL), Arivazhagan (FedPer), Liang (LG-FedAvg), Bansal (orthogonality regularization), Kornblith (CKA), Nguyen, Song, Ganin (DANN), Gretton (MMD), Lawhern (EEGNet), Schirrmeister, Jayaram (MOABB), Grosse-Wentrup (CSP), SAFE. **These are inputs to the search, not results of it** — they enter the PRISMA flow under "records identified via other methods", never inflating the database-search count.
- **Snowball / 滾雪球**: ≥12 seeds (enriched from the usual 8 to compensate for the missing IEEE/Scopus/WoS indices), deliberately chosen to span all three RQs and to include both the **contrast flagships** (HeteroFL, FedPer, LG-FedAvg — the closest architectural relatives) and the **ceiling flagships** (McMahan, Lawhern, Jayaram — the field-defining anchors). One backward round (references-of) plus one forward round (cited-by) from each seed.
- **Verification task, pre-declared**: the **SAFE** entry (`arXiv:2601.05789`, 2026) carries **no listed authors** in the draft bibliography yet is load-bearing as the manuscript's closest competitor. C1 must confirm the record exists as described and recover its authors/venue. If it cannot be verified, that is a finding to report at Checkpoint 2 — **not** a silent drop, and the manuscript's positioning claim against it must then be re-worded.
- **Hand-search**: not planned as a separate pass; the enriched snowball plus arXiv listing coverage substitutes.
- **Grey literature**: preprints (arXiv) are in scope and expected to matter here; no other grey sources planned.

**Completion criterion / 完成準則**: the search is done when (a) all 5 query strategies have been run against all 4 sources in both Boolean and flat form, (b) all 16 known items are retrieved-or-logged-as-unretrievable, and (c) one full snowball round from the ≥12 seeds surfaces **no new in-scope paper**. Target yield 40–70 unique records after deduplication; a yield materially below 40 signals the IEEE gap is biting harder than the compensating measures cover, and is itself a §8-loggable finding rather than a reason to relax criteria.

## 4. Study Selection Criteria / 研究選擇標準

### Inclusion / 納入條件
A record is eligible if it satisfies **I1** and at least one of **I2–I4**:
- **I1 (peer-reviewed or preprint, retrievable, English)** — published in a peer-reviewed venue or as a preprint with a stable identifier; full text or at minimum a complete abstract retrievable.
- **I2 (RQ1/RQ3 — federated method under structural heterogeneity)** — proposes or evaluates a federated/distributed/collaborative learning method where clients differ in **model architecture or input dimensionality**, reporting at least one quantitative task outcome.
- **I3 (RQ2 — alignment mechanism)** — proposes, analyses, or applies a mechanism for keeping client-specific or independently-trained representations geometrically compatible with a shared representation (orthogonality/Stiefel/Riemannian constraints, personalization-layer splits, vertical FL, distillation, adversarial/MMD alignment, Procrustes). **Domain-agnostic** — non-EEG work is explicitly eligible here.
- **I4 (domain grounding)** — EEG/BCI decoding work that supplies the population, benchmarking harness, backbone architecture, spatial-filtering baseline, or evaluation metric this review's comparisons depend on (e.g. EEGNet, MOABB, CSP, CKA).

**Timeframe**: 2016–2026, weighted toward 2020–2026. Pre-2016 records are eligible **only** as foundational anchors under I4 (e.g. CSP, Grosse-Wentrup 2008) — a deliberate exception so the review is not cut off from the methods it builds on.

### Exclusion / 排除條件
- **E1** — heterogeneity is purely **statistical/non-IID or compute-budget** with no structural/input-dimension mismatch, *and* the paper contributes nothing to RQ2's mechanism inventory. (This is the highest-volume exclusion: most "heterogeneous FL" hits are non-IID papers.)
- **E2** — no empirical evaluation and no formal/analytical contribution (pure opinion, editorial, or blog-style writeup).
- **E3** — EEG work with no federated, distributed, cross-device, or cross-dataset dimension **and** no bearing on I4 grounding.
- **E4** — duplicate or superseded report of the same work (keep the fullest version; prefer the published over the preprint, recording both identifiers).
- **E5** — full text and abstract both unavailable after C1's retrieval attempts (logged, with the identifier retained, never silently dropped).
- **E6** — non-English with no English abstract *(justified narrowly: the pipeline's screening and extraction operate in English; this is a stated limitation, not a quality judgement)*.

### Selection procedure / 選擇程序
1. **Title/abstract pass** — apply I1–I4 and E1–E6 to every deduplicated record; score on the §5 rubric.
2. **Full-text pass** — applied in C4 to the shortlist; a paper failing an inclusion criterion on full text is moved to excluded **with the reason logged**, and that move is a §8 deviation row if it changes a reported count.
3. **Borderline escalation** — any record with composite **3.00–3.49** goes to **Checkpoint 2 (邊緣打撈)** for human adjudication rather than being auto-dropped. Manually included papers are marked `"manually_included": true` in `step3_shortlist.json`, preserving the audit trail.
4. **Single-reviewer note** — this review is screened by one reviewer, so Cohen's κ is unavailable. The Checkpoint-2 human adjudication is the substituting control, and R3 must disclose "single-rater screening; inter-rater agreement not assessed" as a limitation.

## 5. Quality-Assessment Rubric / 品質評估準則

**Axes & weights / 軸與權重**: Relevance 0.50 · Methodological Quality 0.30 · Recency/Impact 0.20
**Composite / 綜合分數**: `composite = rel×0.50 + qual×0.30 + rec×0.20`
**Thresholds / 門檻**: Include ≥ 3.50 · Borderline 3.00–3.49 (→ Checkpoint 2) · Exclude < 3.00

> Note: C2's selection composite (above) and C3's quality assessment are **distinct steps**. C2 asks "is this in the review?"; C3 asks "how much can we trust it?" The Methodological-Quality anchors below are the instrument C3 applies to the shortlist, adapted to CS/ML per Kitchenham's guidance that a rubric should be proportionate to the field — reproducibility and benchmark rigour matter here, clinical-trial design does not.

**Relevance (1–5)** — 5: directly addresses federated learning under input-dimension heterogeneity, ideally in EEG/BCI · 4: addresses structural heterogeneity or an alignment mechanism transferable to it · 3: adjacent (non-IID FL with a mechanism of interest; EEG cross-dataset transfer without federation) · 2: supplies only background or a single baseline · 1: off-target.

**Methodological Quality (1–5)** — assessed against these markers, an item-based checklist rather than a single impression:

| Marker | What earns credit |
|---|---|
| Baselines | compares against ≥2 named, correctly-configured baselines |
| Ablations | isolates the contribution of the claimed mechanism |
| Statistics | reports variance across seeds/subjects/folds; significance testing where claims warrant |
| Reproducibility | code and/or data available; hyperparameters specified |
| Benchmark rigour | standard datasets/splits (e.g. MOABB); no test-set leakage; subject-wise splits where subjects matter |
| Claim discipline | conclusions are supported by the reported evidence and scope |
Anchors — 5: strong on ≥5 markers · 4: strong on 3–4 · 3: meets 2, with no fatal flaw · 2: meets ≤1, or a serious confound is unaddressed · 1: claims unsupported by the reported evidence.

**Recency/Impact (1–5)** — 5: 2024–2026, or older with field-defining influence · 4: 2022–2023 · 3: 2020–2021 · 2: 2017–2019 · 1: pre-2017. **Foundational-anchor override**: a pre-2017 work included under I4 (CSP, EEGNet-precursors) is scored on influence rather than date, so the recency axis cannot mechanically exclude the field's own foundations. Any use of this override is recorded per-paper.

**Use of the score**: the composite gates inclusion and weights the C5 synthesis. A paper is **never** dropped silently on score alone — every exclusion carries a logged reason, and borderline cases go to a human at Checkpoint 2.

## 6. Data-Extraction Fields / 資料擷取欄位

Applied per paper in C4. Fields are fixed here so extraction is comparable across papers and so the synthesis can actually answer §2's RQs.

| Field | Type | Answers |
|---|---|---|
| `citation_key` | id | — (stable key from C1; this is what `main.tex` will `\cite{}`) |
| `year`, `venue`, `doi_or_arxiv` | id | — |
| `population_dataset` | free-text | RQ1 — what data/clients (datasets, #clients, channel counts per client) |
| `heterogeneity_type` | categorical | RQ1/RQ2 — `input-dimension` / `architecture` / `compute-budget` / `statistical-non-IID` / `none`. **The field that separates genuine structural work from the non-IID majority (E1).** |
| `method_summary` | free-text one-liner | RQ1/RQ3 — what the paper proposes |
| `alignment_mechanism` | categorical + free-text | RQ2 — `orthogonality/Stiefel` / `personalization-split` / `vertical-FL` / `distillation` / `adversarial-MMD` / `Procrustes-gauge` / `none` / `other:<proposed>` |
| `aggregation_rule` | categorical + free-text | RQ3 — `FedAvg-uniform` / `n_k-proportional` / `reliability-weighted` / `robust (median/trimmed/Krum)` / `other` |
| `baselines_compared` | list | RQ1/RQ3 — the comparators actually run |
| `outcome_metrics` | list | RQ1/RQ3 — accuracy, CKA, MMD, AUC, communication cost, … |
| `reported_result` | free-text + numbers | RQ1/RQ3 — the headline result **with its numbers**, so C5 can compare rather than paraphrase |
| `handles_low_channel_case` | yes/no/partial *(boundary rules below)* | RQ1 — does it work when $C_k < d$? The load-bearing consumer-tier case, and the review's sharpest discriminator |
| `study_design` | categorical | §5 — empirical / theoretical / benchmark / survey |
| `quality_score`, `quality_markers_met` | numeric + list | §5 — C3 output, carried forward to weight synthesis |
| `relation_to_manuscript` | categorical | `baseline-to-beat` / `related-mechanism` / `grounding-infrastructure` / `closest-competitor` / `background` — **the field that makes this review directly actionable for `main.tex`**, routing each paper to where it belongs in the Related Work |
| `reviewer_notes` | free-text | anything the fixed fields would lose |

**Boundary rules for `handles_low_channel_case` / `partial` 的判定規則** *(added at P3 review — deviation D7)*. This column carries the RQ1 gap claim (§7), so its boundary is fixed here rather than improvised mid-extraction:
- **`yes`** — a *native* mechanism accepts $C_k < d$ (no fabricated channels), **and** it is evaluated on real low-channel recordings from actual hardware.
- **`partial`** — any one of: (a) $C_k < d$ handled only by zero-padding, interpolation, or upsampling to a common montage; (b) a native mechanism evaluated **only in simulation** (channels subsampled from a high-density recording rather than recorded on low-channel hardware); (c) the method admits $C_k < d$ in principle but reports no result for that tier.
- **`no`** — the method requires $C_k \geq d$, or requires a fixed common channel set.
- Ties break **toward the weaker code** (`partial` over `yes`, `no` over `partial`); the deciding clause is recorded in `reviewer_notes`. A single reviewer's optimism is the drift this rule exists to resist.

## 7. Synthesis Plan / 綜合計畫

**Descriptive (narrative) synthesis with structured tables** — per Kitchenham, SE/CS reviews are qualitative in nature and meta-analysis is usually infeasible because reporting protocols vary too much. **No quantitative pooling is intended**, and that is a deliberate decision, not an omission: the included studies differ in datasets, channel configurations, backbones, and split protocols to a degree that makes a pooled effect size meaningless. R3 should not score this review down for the absence of a meta-analysis it explicitly declined.

**Grouping**: studies are grouped into 4–6 themes derived from the RQs — expected shape (to be confirmed, not forced, by what C1–C4 actually return): (1) FL under the homogeneity assumption and its optimization successors; (2) architecture-heterogeneous FL for systems reasons, and why compression-based approaches do not transfer; (3) personalization-layer / split-network designs (private front + shared body); (4) alignment and anti-collapse mechanisms, orthogonality among them; (5) FL applied to EEG/BCI and how it currently resolves channel mismatch; (6) grounding infrastructure (benchmarks, backbones, spatial filters, similarity metrics).

**Heterogeneity surfacing**: a comparison table keyed on `heterogeneity_type` × `alignment_mechanism` × `handles_low_channel_case`. This table is the review's central evidentiary object — the gap claim in RQ1 stands or falls on whether any cell combines genuine input-dimension heterogeneity with a structural alignment guarantee **and** a working low-channel case. Empty cells are kept visible as gap evidence rather than dropped.

**Quality weighting**: §5 quality scores weight how much interpretive load each study carries; a low-quality study may still be cited for existence-of-approach (RQ2's `corpus-level-presence` target) while being excluded from outcome comparisons (RQ1/RQ3's `study-level-outcome` target). This split is why §0 records evidence targets per RQ.

**Manuscript handoff**: synthesis output is organised so `relation_to_manuscript` maps each paper onto a Related Work paragraph in `main.tex`, and so R2 can emit `references.bib` with the keys that replace the 16 empty `\bibitem{}` entries.

## 8. Protocol Deviation Log / 協議偏差紀錄

> Any change to criteria, queries, or fields after this point gets one row here.
> 此後對標準、查詢或欄位的任何變更，皆於此處記錄一列。

| Date | What changed | Why | Affected step |
|------|--------------|-----|---------------|
| 2026-08-18 | **D1** — `review_design_assessment` reconstructed at P2 | P1 wrote no assessment block. Purpose (`estimate-or-compare`) derived from the RQ semantics; genre/scale supplied by the user at the conductor checkpoint. Recorded so §0's authority decision is traceable to an input rather than appearing ex nihilo. | P2 §0 |
| 2026-08-18 | **D2** — search axes decomposed at P2 | P1 recorded flat query strings only (session predates the structured-axis upgrade). The 5 strategies are preserved verbatim as `flat_query`; the A1–A5 axis decomposition and Boolean forms are added here for reproducibility. No query's *intent* changed, so P1's plan is not invalidated. | P2 §3 |
| 2026-08-18 | **D3** — `question_framework_mode: per-rq` adopted | RQ2 is an inventory question whose recall would be depressed by PICO's I/C/O slots; freezing it as PCC keeps its search broad enough to reach non-EEG literatures. RQ1/RQ3 remain PICOC. | P2 §0, §2 |
| 2026-08-18 | **D4** — IEEE/Scopus/WoS declared unreachable; compensating measures pre-declared | Tooling has no API access to the primary venue family for *both* halves of this topic. Snowball seed set enriched 8→12; dual Boolean/flat query forms; arXiv-version substitution with venue recorded. Declared before searching so the limitation is a known constraint, not a post-hoc excuse. | P2 §3; C1 |
| 2026-08-18 | **D5** — 16 known items imported as seeds | `main.tex` already cites (in prose) 16 works with empty citation keys. They enter as "identified via other methods" in the PRISMA flow, never inflating database-search counts. | P2 §3; C1 |
| 2026-08-18 | **D6** — axis **A6 (robust aggregation)** added; Q5 recomposed to use it | P3 finding F1: RQ3's Comparison slot named `median / trimmed mean / Krum` and §6's `aggregation_rule` codebook enumerated them, but no axis or query contained those terms — Q5's Boolean form required the literal phrase `"robust aggregation"`, which the canonical Byzantine-robustness papers do not use. The protocol planned to extract a category its search could not find. Applied **before** C1 ran. | P2 §3 (from P3 F1) |
| 2026-08-18 | **D7** — boundary rules fixed for `handles_low_channel_case` | P3 finding F2: the `partial` code was undefined on the column the RQ1 gap claim rests on. Three-way rules added with an explicit tie-break toward the weaker code, to resist single-reviewer drift across ~40–70 papers. Applied before extraction. | P2 §6 (from P3 F2) |
| 2026-08-18 | **D8** — external registration declined | User decision at Checkpoint 1: no OSF registration. The internal freeze stands as provenance (this protocol was written and evaluated before C1). §9 updated; the manuscript Methods must state "protocol frozen before screening; not externally registered" and must not imply more. | P2 §9 |
| 2026-08-19 | **D9** — C2 composite reduced from 3 axes to 2 (`rel×0.70 + rec×0.30`); Methodological-Quality axis removed from selection | The pipeline split Kitchenham §6.2 (selection) from §6.3 (quality assessment) into `rsrch-C2-select` and `rsrch-C3-quality`. §5's frozen composite `rel×0.50 + qual×0.30 + rec×0.20` predates that split and would score quality twice — once as a hidden selection axis here, once authoritatively in C3. The protocol's own §5 note already states the Methodological-Quality anchors are "the instrument **C3** applies to the shortlist", so removing the axis from C2 follows the protocol's stated intent rather than contradicting it. Thresholds unchanged (include ≥3.50 · borderline 3.00–3.49 · exclude <3.00); relevance and recency anchors unchanged and applied verbatim. No paper is excluded on rigour at C2 — rigour-based removal happens only via an explicit §4 exclusion criterion (E2) or at C3. | C2 §5 |

## 9. Protocol Registration / 協議註冊

- **Registry / 註冊平台**: **OSF Registries** (osf.io/registries) — recommended, optional.
- **Rationale / 理由**: this is a `systematic` review by type, for which PROSPERO is the usual target — **but PROSPERO's scope is health-related outcomes research on human participants**, and this review's outcome is machine-learning decoding accuracy across hardware tiers, not a health outcome. PROSPERO would very likely reject it as out of scope. OSF accepts any discipline and delivers the same thing that matters: a third-party timestamp predating the search, which is what makes "we pre-declared these criteria" defensible when the manuscript's Methods claims it. / 依文體屬系統性回顧，一般應註冊 PROSPERO；但 PROSPERO 僅收人類健康結果研究，本回顧的結果變項是機器學習解碼準確率，預期會被判定超出範圍，故改用不限學科的 OSF。
- **Timing / 時機**: **before `rsrch-C1-identify` runs.** Registering after the search has returned results forfeits the entire point. If the user chooses to skip registration, the internal freeze (this file, written before C1) still stands as provenance — and the Methods section must then state "protocol frozen before screening; not externally registered" rather than implying more.
- **Registration ID / URL**: **none — external registration declined** (user decision at Checkpoint 1, 2026-08-18; logged as §8 D8).
- **Consequence for the manuscript / 對稿件的影響**: the internal freeze still stands as provenance — this protocol was written **and independently evaluated** (`step1_protocol_evaluation.md`) before any search ran, and both files predate `step2_raw_papers.json`. The Methods section must therefore state **"protocol frozen before screening; not externally registered"** and must **not** claim or imply third-party registration. / Methods 須寫明「協議於篩選前凍結，未經外部註冊」，不得暗示已第三方註冊。

---

> **Checkpoint 1: 協議核准 / Evaluate Protocol**
> Review the frozen protocol above before any searching begins.
> - Is the review type / framework / reporting standard the right fit? / 文體、框架、報告規範是否合適？
> - Is the registration target (§9) right and timed correctly? / 註冊平台與時機是否正確？
> - Are the inclusion/exclusion criteria right and applicable? / 納入排除標準是否正確可用？
> - Is the quality rubric appropriate for this field? / 品質準則是否適合本領域？
> - Do the extraction fields and synthesis plan actually answer the RQs? / 擷取欄位與綜合計畫能否回答研究問題？
>
> Once frozen, run `/rsrch-P3-evaluate` to formally evaluate the protocol (Checkpoint 1); when it returns APPROVED, proceed to `/rsrch-C1-identify`. Any later change must be logged in §8.

---
session_id: "20260818"
topic: "Hardware-agnostic federated learning across heterogeneous-channel EEG devices via orthogonally-constrained client-private spatial projection"
date: "2026-08-19"
step: 2
pipeline_mode: "composite-screen"
review_type: "systematic"
---

# Search Summary / 搜尋摘要

> Topic / 研究主題: Hardware-agnostic federated learning across heterogeneous-channel EEG devices via orthogonally-constrained client-private spatial projection
> Sources / 資料來源: Semantic Scholar, OpenAlex, arXiv, PubMed (+ known-item import from `main.tex`)
> Date / 搜尋日期: 2026-08-19

## Results / 搜尋結果

| Query | Strategy / 策略 | Unique / 唯一 |
|-------|----------|--------|
| Q1 | Core terms + Population / 核心詞 + 母體 | 126 |
| Q2 | Synonyms + Alternative terminology / 同義詞 + 替代術語 | 120 |
| Q3 | Mechanism + Theoretical basis / 機制 + 理論基礎 | 108 |
| Q4 | Methodology + Study design / 方法學 + 研究設計 | 117 |
| Q5 | Cross-disciplinary + Adjacent fields / 跨領域 + 鄰近領域 | 129 |
| Snowball | Backward refs from 16 seeds / 16 顆種子的反向引用 | 96 |
| Known items | Imported from `main.tex` bibliography / 由 `main.tex` 匯入 | 16 |
| **Total / 總計** | | **682** |

Raw records before dedup / 去重前原始紀錄: 682  
After dedup / 去重後: 586  
DOI coverage / DOI 覆蓋率: 426/682 (62%)  
Abstract coverage / 摘要覆蓋率: 614/682  
Multi-source records (overlap) / 多來源重疊紀錄: 12  
Internal citation edges / 內部引用邊: 149

### Records per source / 各來源紀錄數

| Source | Records |
|---|---|
| arxiv | 341 |
| openalex | 161 |
| semantic_scholar | 98 |
| pubmed | 80 |
| known_item_main_tex | 16 |

## Hub Papers / 核心文獻

Papers cited by >=3 others *within this collection* / 在本集合內被 >=3 篇引用者：

1. **McMahanEtAl2017** — "Communication-Efficient Learning of Deep Networks from Decentralized Data" (McMahan, 2017) — in_degree: 7
2. **LiEtAl2020a** — "Federated Optimization in Heterogeneous Networks" (Li, 2020) — in_degree: 6
3. **LiEtAl2019b** — "Federated Learning: Challenges, Methods, and Future Directions" (Li, 2019) — in_degree: 6
4. **CaldasEtAl2018b** — "LEAF: A Benchmark for Federated Settings" (Caldas, 2018) — in_degree: 4
5. **ZhaoEtAl2018** — "Federated Learning with Non-IID Data" (Zhao, 2018) — in_degree: 4
6. **KairouzEtAl2020** — "Advances and Open Problems in Federated Learning" (Kairouz, 2020) — in_degree: 3

這些節點是聯邦學習的奠基文獻（FedAvg、FedProx）與異質性綜述，構成本回顧引用網路的骨幹。

## Citation Clusters / 引用聚類

- **fl_heterogeneity** (230 papers) — Federated learning under client heterogeneity: model-heterogeneous FL, vertical FL / feature-space heterogeneity, personalization layers, knowledge distillation. The RQ2 core.
  - 中文：聯邦學習下的 client 異質性：model-heterogeneous FL、vertical FL／特徵空間異質性、personalization layers、知識蒸餾。RQ2 的核心。
- **eeg_decoding_transfer** (138 papers) — EEG/BCI decoding, spatial filtering (CSP), montage handling and cross-dataset transfer. Grounds the experimental design and physically-anchored initialization.
  - 中文：EEG/BCI 解碼、空間濾波（CSP）、電極配置處理與跨資料集遷移。為實驗設計與物理錨定初始化打底。
- **orthogonality_manifold** (117 papers) — Orthogonality constraints, Stiefel/Riemannian manifold optimization, Procrustes alignment. The mechanism axis behind Aim 2.
  - 中文：正交約束、Stiefel／Riemannian 流形最佳化、Procrustes 對齊。Aim 2 背後的機制軸。
- **other_adjacent** (76 papers) — Adjacent-field records retrieved by broad queries; expected heavy attrition at C2 screening.
  - 中文：廣義查詢帶回的鄰近領域紀錄；預期在 C2 篩選時大量淘汰。
- **fl_eeg_bci** (55 papers) — The direct intersection: federated learning applied to EEG/BCI. The RQ1 evidence base.
  - 中文：直接交集：聯邦學習應用於 EEG/BCI。RQ1 的證據基礎。
- **fl_general** (32 papers) — General federated learning foundations and surveys not specific to heterogeneity.
  - 中文：一般性聯邦學習基礎與綜述，非專門處理異質性。
- **fl_robust_privacy** (28 papers) — Robust and privacy-preserving aggregation: Byzantine robustness, secure aggregation, differential privacy, norm clipping.
  - 中文：穩健與隱私保護聚合：Byzantine 穩健性、secure aggregation、差分隱私、norm clipping。
- **representation_similarity** (6 papers) — Representation-similarity measurement (CKA, SVCCA, MMD) used to detect representational collapse.
  - 中文：表徵相似度量測（CKA、SVCCA、MMD），用於偵測表徵崩潰。

## Verification Tasks / 預先宣告的查證任務

### SAFE — RESOLVED / 已解決

RESOLVED - arXiv:2601.05789 confirmed to exist as described. Authors recovered (draft bibliography listed none): Tianwang Jia, Xiaoqing Chen, Dongrui Wu (submitted 2026-01-09). The manuscript's positioning claim against SAFE stands.

繁中：協議 §3 預先宣告的查證任務已完成。`main.tex` 書目中該筆無作者，現已確認論文存在且補回作者（Tianwang Jia、Xiaoqing Chen、Dongrui Wu，2026-01-09 投稿），manuscript 對 SAFE 的定位論述成立。

### FedSPDnet — NEW CRITICAL FIND / 新發現的關鍵論文

NEW CRITICAL FIND (not in main.tex) - arXiv:2604.22494, Pautrel, Bouchard, Mian & Ginolhac (2026). Federated aggregation over Stiefel-constrained parameters (ProjAvg/RLAvg), explicitly noting Euclidean averaging violates orthogonality; validated on EEG motor imagery against federated EEGNet. This is the manuscript's nearest methodological neighbour and must be addressed in Related Work.

繁中：**這是本次搜尋最重要的發現，且不在 `main.tex` 書目中。** FedSPDnet（arXiv:2604.22494, 2026）在 Stiefel 約束參數上做聯邦聚合，明確指出「歐氏平均會破壞正交性」，並在 EEG motor imagery 基準上對比 federated EEGNet。這正好落在本研究 Q1×Q3 的交集，是 manuscript 方法上最接近的鄰居，Related Work 必須處理它，novelty 論述也需相應調整。

## Recall Caveats / 召回率警訊

- IEEE Xplore, Scopus and Web of Science were NOT reachable (no API keys) - the protocol's pre-declared single largest recall risk. Compensating measures applied: dual-form queries, enriched 16-seed snowball (protocol required >=12), arXiv preprints of IEEE-published work accepted as legitimate retrievals.
- Semantic Scholar returned HTTP 429 persistently across the run; 5 planned SS queries (s1-s5) could not be executed. Compensated by heavier arXiv/PubMed/OpenAlex querying and the enriched snowball, which is citation-bound rather than index-bound.
- Long concatenated 'flat' queries under-return on arXiv (its API ANDs all terms). Replaced with 14 short arXiv queries, which carried the bulk of the yield.
- OpenAlex relevance ranking is loose on this topic: query o2 ('orthogonal Procrustes representation alignment') drifted into cross-lingual NLP and neuroimaging hyperalignment; only 3 on-topic records were retained from it rather than importing 22 false hits.

繁中摘要：IEEE Xplore / Scopus / Web of Science 無法連線（無 API key），這是協議事前指認的最大召回風險，對本題尤其嚴重——EEG/BCI（TNSRE、TBME、EMBC）與聯邦系統（INFOCOM、IoT-J）兩邊的主場都在 IEEE。已依協議執行補償措施：雙形式查詢、將 snowball 種子由 8 顆增至 16 顆（協議要求 >=12）、接受 IEEE 已發表論文的 arXiv 版本為合法檢索結果。此外 Semantic Scholar 全程 429 限流，5 條 SS 查詢未能執行，改以 arXiv/PubMed/OpenAlex 加重查詢與 snowball 補償（snowball 受引用網路而非索引限制，正是此情境下的正確補償管道）。

## Yield Assessment / 產量評估

The protocol set a target of 40-70 unique records; the search returned **682**, roughly ten times the floor. This is not over-collection to be trimmed arbitrarily — it reflects that the review spans three literatures that share almost no vocabulary (federated systems, EEG/BCI decoding, and Riemannian/Stiefel optimization), and the protocol deliberately loosened Q3 and Q5 to reach the non-EEG venues where RQ2's alignment mechanisms live. The three RQ-critical clusters are all well populated: 55 papers at the direct FL x EEG intersection (RQ1), 230 on FL heterogeneity/alignment (RQ2), and 117 on orthogonality/manifold methods (RQ2 mechanism). The three coverage areas the protocol flagged as known-thin in the draft manuscript are now all covered. Expect heavy, legitimate attrition at C2 screening, particularly in `other_adjacent` and the looser OpenAlex batches.

繁中：協議設定目標 40–70 筆，實際取得 **682** 筆，約為下限的十倍。這並非應被任意刪減的過度蒐集，而是反映本回顧橫跨三個幾乎不共用詞彙的文獻群（聯邦系統、EEG/BCI 解碼、Riemannian/Stiefel 最佳化），且協議刻意放寬 Q3 與 Q5 以觸及 RQ2 對齊機制所在的非 EEG 場域。三個 RQ 關鍵聚類均有充分覆蓋，且草稿中三個已知薄弱的覆蓋區（正交性作為聯邦協調機制、vertical FL／特徵空間異質性、SAFE 以外的 FL-for-EEG）現已補齊。C2 篩選時預期會有大量且合理的淘汰，尤以 `other_adjacent` 與較寬鬆的 OpenAlex 批次為主。

---

Files / 檔案: `step2_raw_papers.json`, `step2_references_apa.md`, `step2_citation_keys.md`, `step2_references.bib`  
Next step / 下一步: `/rsrch-C2-select`
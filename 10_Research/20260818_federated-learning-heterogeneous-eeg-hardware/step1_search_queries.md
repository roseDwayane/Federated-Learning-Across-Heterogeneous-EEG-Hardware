---
session_id: "20260818"
topic: "Hardware-agnostic federated learning across heterogeneous-channel EEG devices via orthogonally-constrained client-private spatial projection"
date: "2026-08-18"
---

# Search Queries / 搜尋策略

> Topic / 研究主題: Hardware-Agnostic Federated Aggregation for heterogeneous-channel EEG（跨異質通道 EEG 硬體的硬體無關聯邦聚合）
> Generated / 產生日期: 2026-08-18

## PICO Framework

本主題屬工程／機器學習領域，PICO 依 skill 規範放寬臨床框架：Population = 聯邦網路中的裝置與資料集，Intervention = 所提出的方法，Comparison = baseline 演算法，Outcome = 可量測指標。

| Component | English | 繁體中文 |
|-----------|---------|---------|
| **P** Population | Federated networks of EEG/BCI clients recording the same motor-imagery task at mismatched electrode counts and montages (clinical 64–128ch, prosumer 16–32ch, consumer wearables 3–4ch); MOABB-loaded benchmarks: PhysioNet eegmmidb, GrosseWentrup2009, BNCI2014_001, BNCI2014_004 | 執行同一運動想像任務、但電極數與佈局不一致的 EEG／BCI（腦機介面）client 所組成的聯邦網路（臨床 64–128 通道、專業級 16–32、消費級穿戴 3–4）；經 MOABB 載入的基準資料集：PhysioNet eegmmidb、GrosseWentrup2009、BNCI2014_001、BNCI2014_004 |
| **I** Intervention | Hardware-Agnostic Federated Aggregation — client-private spatial projection $W_k \in \mathbb{R}^{d \times C_k}$ mapping $C_k$ physical channels to $d=8$ virtual channels (never uploaded; only backbone $\theta$ federated); orthogonality penalty with direction set by $\mathrm{sign}(C_k - d)$ (row-orthogonal under compression, column-orthogonal under expansion), normalized by $m_k = \min(d, C_k)$; reliability-weighted aggregation $r_k \propto \frac{n_k}{\sum n_j}\cdot\frac{\log(1+C_k)}{\log(1+C_{\max})}$ with median norm-clipping; physically-anchored init of $W_k$ from spherical-spline electrode interpolation | Hardware-Agnostic Federated Aggregation（硬體無關聯邦聚合）——client 私有空間投影 $W_k$ 把 $C_k$ 個實體通道映射為 $d=8$ 個虛擬通道（永不上傳，只有 backbone $\theta$ 參與聯邦）；正交懲罰方向依 $\mathrm{sign}(C_k - d)$ 決定（壓縮時列正交、擴張時行正交），並除以 $m_k = \min(d, C_k)$ 正規化；可靠度加權聚合搭配 median norm-clipping；$W_k$ 以球面樣條電極插值做物理錨定初始化 |
| **C** Comparison | FedAvg and structure-homogeneous FL; zero-padding and channel-intersection preprocessing; local-only per-site training; centralized pooled-data upper bound; unconstrained (non-orthogonal) projection; compression-based heterogeneous FL (pruning, quantization, sub-networks); knowledge-distillation and personalized FL; stock EEGNet | FedAvg 與結構同質 FL；zero-padding 與通道取交集前處理；各站點僅本地訓練；集中式資料池上界；未加約束（非正交）的投影層；壓縮式異質 FL（剪枝、量化、子網路）；知識蒸餾與個人化 FL；原始 EEGNet |
| **O** Outcome | Binary left/right motor-imagery accuracy per hardware tier (esp. the load-bearing 3-electrode site); representational collapse via CKA on paired probe data; orthogonality residual and the $d - C_k$ constant loss floor under a mis-signed constraint (regression test); sensitivity to $d$; residual $SO(d)$ gauge misalignment ($d(d-1)/2$ parameters); convergence and communication cost; attack-surface reduction, DP/secure-aggregation compatibility (no DP guarantee claimed) | 各硬體層級的二元左右手運動想像準確率（特別是承重的 3 電極站點）；以 CKA 在配對 probe 資料上量測表徵崩潰；正交殘差與約束方向用錯時的 $d - C_k$ 常數 loss 下限（作為 regression test）；對虛擬通道維度 $d$ 的敏感度；殘餘 $SO(d)$ gauge 失準（$d(d-1)/2$ 個自由參數）；收斂性與通訊成本；攻擊面縮減、與差分隱私／secure aggregation 的相容性（不宣稱 DP 保證） |
| Setting | Exp 1 controlled attribution (single dataset, simulated 64/32/16/4 tiers, 32 clients); Exp 2 external validity (four real devices incl. 3-electrode consumer layout); Exp 3 aggregation ablation on synthetic infrastructure. Unified preprocessing: 4–38 Hz, 128 Hz resample, 0.5–3.5 s post-cue | Exp 1 受控歸因（單一資料集、模擬 64/32/16/4 四層級、32 個 client）；Exp 2 外部效度（四種真實硬體，含 3 電極消費級佈局）；Exp 3 聚合規則消融（跑在合成基礎設施上）。統一前處理：4–38 Hz 濾波、降採樣至 128 Hz、取 cue 後 0.5–3.5 秒 |
| Timeframe | 2016–2026, weighted toward 2020–2026 | 2016–2026，偏重 2020–2026 |

## Queries

### Q1: Core Terms + Population
**Query:** `federated learning EEG heterogeneous channels cross-device brain-computer interface motor imagery privacy-preserving decoding`
**Rationale / 策略說明:** Direct hit on the exact problem statement — federated BCI where clients differ in electrode count. Establishes whether the gap is genuinely open. / 直擊核心問題——client 電極數不同的聯邦式 BCI，並確認這個缺口是否真的還開著。

### Q2: Synonyms + Alternative Terminology
**Query:** `("model-heterogeneous federated learning" OR "architecture-heterogeneous federated learning" OR "system heterogeneity") AND ("input dimension" OR "feature space heterogeneity" OR "vertical federated learning") AND (EEG OR biosignal OR physiological)`
**Rationale / 策略說明:** The same problem is named differently across communities — "model-heterogeneous FL" in systems venues, "feature-space heterogeneity" in data-mining venues. Catches work solving this without EEG vocabulary. / 同一問題在不同社群名稱不同；捕捉不使用 EEG 詞彙卻解決同一問題的研究。

### Q3: Mechanism + Theoretical Basis
**Query:** `Stiefel manifold orthogonality constraint neural network optimization Riemannian representational collapse latent space alignment orthogonal Procrustes rotation gauge`
**Rationale / 策略說明:** Targets the mathematics behind Aim 2 — why orthogonality is structural rather than regularizing, and the residual $SO(d)$ ambiguity orthogonality alone cannot fix. / 鎖定 Aim 2 的數學機制——正交性為何是結構性保證，以及它無法消除的殘餘 $SO(d)$ 旋轉模糊。

### Q4: Methodology + Study Design
**Query:** `EEG spatial filtering common spatial patterns Riemannian geometry cross-dataset transfer MOABB benchmark EEGNet compact convolutional network electrode montage interpolation spherical spline`
**Rationale / 策略說明:** Grounds the experimental design and physically-anchored initialization in the established EEG spatial-filter and cross-dataset benchmarking literature. / 為實驗設計與物理錨定初始化打底，對照既有 EEG 空間濾波與跨資料集基準文獻。

### Q5: Cross-Disciplinary
**Query:** `heterogeneous client aggregation weighting robust federated averaging knowledge distillation partial model sharing multi-view learning shared backbone private encoder wearable sensor fusion`
**Rationale / 策略說明:** Deliberately broad — pulls aggregation-weighting and split-network ideas from multi-view learning, wearable sensing, and robust FL, which may supply both baselines and transferable theory. / 刻意放寬——從多視角學習、穿戴式感測與 robust FL 拉取聚合加權與分割網路想法，可同時提供 baseline 與可移植理論。

---

> **Checkpoint 1: 初始定向核准**
> Please review the PICO framework and search queries above.
> - Are the PICO components accurate? / PICO 各元素是否正確？
> - Any missing keywords or synonyms? / 有遺漏的關鍵字或同義詞嗎？
> - Any off-target dimensions to remove? / 有需要移除的偏離維度嗎？
>
> When ready, greenlight to proceed to `/research-search`.

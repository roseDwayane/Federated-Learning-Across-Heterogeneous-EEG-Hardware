---
session_id: "20260818"
topic: "Hardware-agnostic federated learning across heterogeneous-channel EEG devices via orthogonally-constrained client-private spatial projection"
date: "2026-08-19"
step: 3
pipeline_mode: "composite-screen"
review_type: "systematic"
threshold: 3.5
weights: "relevance=0.70, recency_impact=0.30"
protocol_deviation: "D9 — quality axis removed from C2 composite (moved to C3)"
---

# Screening Results / 篩選結果

> Papers screened / 篩選論文數: 682
> Threshold / 門檻: composite >= 3.50 · borderline 3.00–3.49 · exclude < 3.00
> Composite / 綜合分數: `relevance x 0.70 + recency_impact x 0.30`
> Note: the Methodological-Quality axis frozen in protocol §5 is **not** applied here — it is `rsrch-C3-quality`'s instrument, applied to this shortlist. Logged as deviation **D9**.
> 註：協議 §5 凍結的方法學品質軸不在此處套用，該軸屬 C3 的工具（於本 shortlist 上執行），已記為偏差 D9。

## Screening Criteria / 篩選標準 (frozen at protocol §4)

### Inclusion / 納入條件 — I1 required + at least one of I2–I4

- **I1** — peer-reviewed or preprint with stable identifier, English, abstract retrievable / 同儕審查或具穩定識別碼之預印本、英文、可取得摘要
- **I2** — federated/distributed learning where clients differ in **model architecture or input dimensionality**, with >=1 quantitative outcome / 客戶端在模型架構或輸入維度上不同的聯邦式學習，並報告量化結果
- **I3** — a mechanism keeping client-specific representations geometrically compatible with a shared representation (orthogonality/Stiefel/Riemannian, personalization-layer splits, vertical FL, distillation, adversarial/MMD alignment, Procrustes). **Domain-agnostic — non-EEG explicitly eligible** / 使客戶端表徵與共享表徵幾何相容的機制；領域不限，非 EEG 研究亦合格
- **I4** — EEG/BCI work supplying the population, benchmarking harness, backbone, spatial-filtering baseline, or evaluation metric this review depends on / 提供本回顧所依賴之母體、基準框架、骨幹網路、空間濾波基線或評估指標的 EEG/BCI 研究

### Exclusion / 排除條件

- **E1** — heterogeneity is purely statistical/non-IID or compute-budget, with no structural mismatch **and** no RQ2 mechanism contribution / 異質性純屬統計或算力預算，無結構性不匹配且不貢獻 RQ2 機制清單
- **E2** — no empirical evaluation and no formal/analytical contribution / 無實證評估亦無形式化分析貢獻
- **E3** — EEG work with no federated/distributed/cross-device/cross-dataset dimension **and** no I4 grounding role / 無聯邦、分散式或跨裝置面向，且不具 I4 基礎作用的 EEG 研究
- **E5** — abstract and full text both unavailable / 摘要與全文皆無法取得
- **E6** — non-English with no English abstract / 非英文且無英文摘要

## Summary / 摘要

| Category / 分類 | Count / 數量 | Percentage / 百分比 |
|---|---|---|
| **Included / 納入** | **256** | **37%** |
| Borderline / 邊緣 | 2 | 0% |
| Excluded / 排除 | 424 | 62% |
| **Total / 總計** | **682** | 100% |

Of the 256 included, **61** were rescued by human adjudication at Checkpoint 2 (marked **[CP2]**), and 195 passed on composite alone.
納入的 256 篇中，**61** 篇為 Checkpoint 2 人工打撈（標記 [CP2]），其餘 195 篇依綜合分數自動納入。

### By governing criterion / 依主導判準

| Criterion | Count |
|---|---|
| E1 | 157 |
| E2 | 53 |
| E3 | 80 |
| E5 | 27 |
| I2 | 102 |
| I3 | 175 |
| I4 | 88 |

## Tier 1: Core — FL under structural heterogeneity & orthogonality mechanisms / 核心：結構異質性下的聯邦學習與正交性機制

> 27 papers · composite 4.5–5.00 · **[CP2]** = manually included at Checkpoint 2

| Citation Key | Title | Authors | Year | Rel | Rec | **Composite** | Crit | Rationale |
|---|---|---|---|---|---|---|---|---|
| `MaRuotsalo2026` | Adapting frozen foundation models for montage-agnostic high-resolution EEG eve | Ma & Ruotsalo | 2026 | 5 | 5 | **5.00** | I4 | montage-agnostic EEG via coordinate-interpolated channel embeddings across unseen montages |
| `YuEtAl2026` | Beyond Rigid Alignment: Graph Federated Learning via Dual Manifold Calibration | Yu et al. | 2026 | 5 | 5 | **5.00** | I3 | dual manifold calibration replacing rigid global-linear alignment in graph FL |
| `SongEtAl2025` | Distributed Retraction-Free and Communication-Efficient Optimization on the St | Song et al. | 2025 | 5 | 5 | **5.00** | I3 | distributed retraction-free Stiefel manifold optimization with communication compression |
| `Opsahl2026` | Domain Adaptation for Super Resolution in Consumer EEG Products | Opsahl | 2026 | 5 | 5 | **5.00** | I4 | EEG channel super-resolution for low-density consumer devices; channel-count mismatch remedy |
| `LawhernEtAl2018` | EEGNet: a compact convolutional neural network for EEG-based brain-computer in | Lawhern et al. | 2018 | 5 | 5 | **5.00** | I4 | EEGNet, the shared federated backbone of the proposed method |
| `PautrelEtAl2026` | FedSPDnet: Geometry-Aware Federated Deep Learning with SPDnet | Pautrel et al. | 2026 | 5 | 5 | **5.00** | I3 | Stiefel-constrained federated aggregation preserving orthogonality; EEG motor imagery benchmarks |
| `WuEtAl2026a` | From Coordinate Matching to Structural Alignment: Rethinking Prototype Alignme | Wu et al. | 2026 | 5 | 5 | **5.00** | I3 | structural prototype alignment for clients differing in model architecture |
| `YeEtAl2023` | Heterogeneous Federated Learning: State-of-the-art and Research Challenges | Ye et al. | 2023 | 5 | 5 | **5.00** | I2 | heterogeneous FL survey covering model-architecture heterogeneity solutions, core RQ2 inventory |
| `ZhangEtAl2025a` | Hypernetworks for Model-Heterogeneous Personalized Federated Learning | Zhang et al. | 2025 | 5 | 5 | **5.00** | I2 | server hypernetwork generating parameters for clients with heterogeneous model architectures |
| `LopesEtAl2026` | Learning aligned EEG representations with subject-specific encoders | Lopes et al. | 2026 | 5 | 5 | **5.00** | I2 | subject-specific encoders plus shared classifier align EEG representations; direct analogue |
| `LiEtAl2025b` | One Model for All: Universal Pre-training for EEG based Emotion Recognition ac | Li et al. | 2025 | 5 | 5 | **5.00** | I3 | unified channel schema unifying 62ch and 32ch EEG datasets |
| `Xu2024` | SCFNet:A Transferable IIIC EEG Classification Network | Xu | 2024 | 5 | 5 | **5.00** | I3 | single-channel extractor fusion enabling transfer across differing channel counts |
| `DAcuntoEtAl2026` | Sheaf-Based Federated Representation Learning | D'Acunto et al. | 2026 | 5 | 5 | **5.00** | I3 | sheaf restriction maps with orthogonal transformations aligning differing latent dimensionalities |
| `LiuEtAl2025b` | Spatial Distillation based Distribution Alignment (SDDA) for Cross-Headset EEG | Liu et al. | 2025 | 5 | 5 | **5.00** | I4 | cross-headset EEG with differing electrode counts, spatial distillation alignment |
| `TibermacineEtAlnd` | Stiefel-SPD Manifold Graph Convolution for End-to-End EEG Learning. | Tibermacine et al. | n.d. | 5 | 5 | **5.00** | I4 | Stiefel-SPD manifold projection reducing EEG channel dimension, core method precedent |
| `WeiEtAl2025` | The 'Sandwich' meta-framework for architecture agnostic deep privacy-preservin | Wei et al. | 2025 | 5 | 5 | **5.00** | I2 | architecture-agnostic federated meta-framework wrapping heterogeneous EEG datasets and networks |
| `SetayeshEtAl2026` | Toward Enhancing Representation Learning in Federated Multi-Task Settings | Setayesh et al. | 2026 | 5 | 5 | **5.00** | I3 | shared representation space instead of shared parameters across incongruent client models |
| `LiuEtAl2024e` | Vertical Federated Learning: Concepts, Advances, and Challenges | Liu et al. | 2024 | 5 | 5 | **5.00** | I3 | vertical FL survey: parties hold different feature dimensions, core RQ2 |
| `LiuEtAl2023a` | Aggregating Intrinsic Information to Enhance BCI Performance through Federated | Liu et al. | 2023 | 5 | 4 | **4.70** | I2 | FLEEG federates BCI datasets with disparate device formats and channels |
| `MakhijaEtAl2022` | Architecture Agnostic Federated Learning for Neural Networks | Makhija et al. | 2022 | 5 | 4 | **4.70** | I2 | FedHeNN architecture-agnostic FL aligning latent representations across differing client architectures |
| `MoriEtAl2022` | Continual Horizontal Federated Learning for Heterogeneous Data | Mori et al. | 2022 | 5 | 4 | **4.70** | I2 | horizontal FL with heterogeneous feature spaces exploiting client-specific unshared features |
| `HongEtAl2022` | Efficient Split-Mix Federated Learning for On-Demand and In-Situ Customization | Hong et al. | 2022 | 5 | 4 | **4.70** | I2 | Split-Mix FL assembles heterogeneous-width submodels for clients with differing hardware |
| `HangEtAl2023` | FedEEG: Federated EEG Decoding Via inter-Subject Structure Matching | Hang et al. | 2023 | 5 | 4 | **4.70** | I2 | FedEEG federated EEG decoding via inter-subject structure matching of feature centers |
| `MadniEtAl2023` | Federated Learning for Data and Model Heterogeneity in Medical Imaging | Madni et al. | 2023 | 5 | 4 | **4.70** | I2 | FL addressing both model and data heterogeneity with customized local architectures |
| `DiaoEtAl2021` | HeteroFL: Computation and Communication Efficient Federated Learning for Heter | Diao et al. | 2021 | 5 | 4 | **4.70** | I2 | HeteroFL trains clients with different model widths under one global model |
| `HuangEtAl2017` | Orthogonal Weight Normalization: Solution to Optimization over Multiple Depend | Huang et al. | 2017 | 5 | 4 | **4.70** | I3 | orthogonal weight normalization over rectangular Stiefel manifolds in deep nets |
| `RakotomamonjyEtAl2023` | Personalised Federated Learning On Heterogeneous Feature Spaces | Rakotomamonjy et al. | 2023 | 5 | 4 | **4.70** | I2 | FLIC maps heterogeneous client feature spaces to common space via local embeddings |

## Tier 2: Strong Supporting — alignment mechanisms & federated EEG / 強支持：對齊機制與聯邦式 EEG

> 72 papers · composite 4.0–4.5 · **[CP2]** = manually included at Checkpoint 2

| Citation Key | Title | Authors | Year | Rel | Rec | **Composite** | Crit | Rationale |
|---|---|---|---|---|---|---|---|---|
| `CollinsEtAl2021` | Exploiting Shared Representations for Personalized Federated Learning | Collins et al. | 2021 | 5 | 3 | **4.40** | I3 | FedRep shares representation with client-private heads; core personalization-split anchor |
| `ArivazhaganEtAl2019` | Federated Learning with Personalization Layers | Arivazhagan et al. | 2019 | 5 | 3 | **4.40** | I3 | FedPer base plus personalization layers, canonical partial-model-sharing baseline |
| `YuEtAl2020` | Heterogeneous Federated Learning | Yu et al. | 2020 | 5 | 3 | **4.40** | I2 | structure-information alignment across collaborative models with unmatched parameters |
| `SaeedEtAl2020b` | Learning From Heterogeneous Eeg Signals with Differentiable Channel Reordering | Saeed et al. | 2020 | 5 | 3 | **4.40** | I2 | CHARM learns latent channel-reordering matrix across headsets with varying channel counts |
| `LiangEtAl2020` | Think Locally, Act Globally: Federated Learning with Local and Global Represen | Liang et al. | 2020 | 5 | 3 | **4.40** | I3 | LG-FedAvg: compact local representations plus global model, core RQ2 mechanism |
| `AfoninKarimireddy2021` | Towards Model Agnostic Federated Learning Using Knowledge Distillation | Afonin & Karimireddy | 2021 | 5 | 3 | **4.40** | I2 | model-agnostic FL via distillation with theory for architecture heterogeneity |
| `ZhengXie2025` | A Dynamic Stiefel Graph Neural Network for Efficient Spatio-Temporal Time Seri | Zheng & Xie | 2025 | 4 | 5 | **4.30** | I3 | Stiefel-constrained graph spectral transform inside a deep forecasting network |
| `KairouzEtAl2020` | Advances and Open Problems in Federated Learning | Kairouz et al. | 2020 | 4 | 5 | **4.30** | I2 | foundational FL monograph enumerating system and model heterogeneity open problems |
| `GuptaEtAl2026` | Amortizing Federated Adaptation: Hypernetwork Driven LoRA for Personalized Fou | Gupta et al. | 2026 | 4 | 5 | **4.30** | I3 | LoRA aggregation bias from independently averaging low-rank factors; product-space aggregation |
| `XieEtAl2026` | BESplit: Bias-Compensated Split Federated Learning with Evidential Aggregation | Xie et al. | 2026 | 4 | 5 | **4.30** | I3 | split federated learning partitioning model between client and server; evidential aggregation |
| `LiaoEtAl2024` | CLDTA: Contrastive Learning based on Diagonal Transformer Autoencoder for Cros | Liao et al. | 2024 | 4 | 5 | **4.30** | I3 | contrastive autoencoder accommodating diverse EEG dataset channel formats |
| `McMahanEtAl2017` | Communication-Efficient Learning of Deep Networks from Decentralized Data | McMahan et al. | 2017 | 4 | 5 | **4.30** | I2 | FedAvg foundational federated aggregation rule; RQ3 aggregation baseline |
| `SalmeronArevalo2024` | Concurrent vertical and horizontal federated learning with fuzzy cognitive map | Salmeron & Arévalo | 2024 | 4 | 5 | **4.30** | I2 | concurrent vertical and horizontal FL handling differing participant feature spaces |
| `LiEtAl2026b` | DeepFusion: Accelerating MoE Training via Federated Knowledge Distillation fro | Li et al. | 2026 | 4 | 5 | **4.30** | I2 | federated distillation fusing heterogeneous on-device model architectures |
| `BerardiniEtAl2026` | Distribution Alignment for One-Shot Federated Learning via Optimal Transport | Berardini et al. | 2026 | 4 | 5 | **4.30** | I3 | optimal-transport geometric harmonization of misaligned client feature representations |
| `GaninEtAl2016` | Domain-Adversarial Training of Neural Networks | Ganin et al. | 2016 | 4 | 5 | **4.30** | I3 | DANN adversarial feature alignment; canonical representation-compatibility mechanism anchor |
| `ZhouEtAl2025b` | FedFask: Fast Sketching Distributed PCA for Large-Scale Federated Data | Zhou et al. | 2025 | 4 | 5 | **4.30** | I3 | federated PCA aligning eigenspaces via Procrustes on Stiefel manifold |
| `QiuEtAlnd` | FedKDC: Consensus-Driven Knowledge Distillation for Personalized Federated Lea | Qiu et al. | n.d. | 4 | 5 | **4.30** | I2 | federated EEG with model heterogeneity across institutions via clustered distillation |
| `LouEtAl2025` | FedL2T: Personalized Federated Learning with Two-Teacher Distillation for Seiz | Lou et al. | 2025 | 4 | 5 | **4.30** | I3 | personalized FL with two-teacher distillation under heterogeneous clients |
| `ZhouEtAl2025c` | FedSA: A Unified Representation Learning via Semantic Anchors for Prototype-ba | Zhou et al. | 2025 | 4 | 5 | **4.30** | I3 | semantic anchors align prototypes across model-heterogeneous clients |
| `BaykaraEtAl2025` | Federated Learning for Epileptic Seizure Prediction Across Heterogeneous EEG D | Baykara et al. | 2025 | 4 | 5 | **4.30** | I2 | federated seizure prediction across datasets with differing recording configurations |
| `BreitholtzEtAl2025` | Federated Learning with Heterogeneous and Private Label Sets | Breitholtz et al. | 2025 | 4 | 5 | **4.30** | I2 | federated learning with heterogeneous private label sets, output-dimension mismatch |
| `YangEtAl2019b` | Federated Machine Learning | Yang et al. | 2019 | 4 | 5 | **4.30** | I3 | defines vertical federated learning and federated transfer learning; RQ2 taxonomy anchor |
| `JiaEtAl2024` | Federated Motor Imagery Classification for Privacy-Preserving Brain-Computer I | Jia et al. | 2024 | 4 | 5 | **4.30** | I4 | federated EEG motor imagery, local BN personalization across clients |
| `LiEtAl2020a` | Federated Optimization in Heterogeneous Networks | Li et al. | 2020 | 4 | 5 | **4.30** | I2 | FedProx heterogeneous federated optimization with variable local work; core FL anchor |
| `MEtAl2026` | Graph convolutional network-based harmonization of EEG for cross-dataset trans | M et al. | 2026 | 4 | 5 | **4.30** | I4 | GCN harmonizes heterogeneous EEG montages to common electrode set |
| `ZhengEtAl2025` | HFedCKD: Toward Robust Heterogeneous Federated Learning via Data-free Knowledg | Zheng et al. | 2025 | 4 | 5 | **4.30** | I2 | system-heterogeneous FL with flexible client architectures via data-free distillation |
| `WeiEtAlnd` | Improving Generalization in Federated Learning for Steady-State Visual Evoked  | Wei et al. | n.d. | 4 | 5 | **4.30** | I2 | federated SSVEP with data-free distillation transferring global features across clients |
| `NguyenEtAl2025` | Learning Reconfigurable Representations for Multimodal Federated Learning with | Nguyen et al. | 2025 | 4 | 5 | **4.30** | I2 | clients observe different modality subsets; locally adaptive reconfigurable representations |
| `CaoEtAl2026b` | NeuroPath: Practically Adopting Motor Imagery Decoding through EEG Signals | Cao et al. | 2026 | 4 | 5 | **4.30** | I4 | unified MI decoding across varying electrode number and placement configurations |
| `LeeEtAl2025b` | Optimized Weight Initialization on the Stiefel Manifold for Deep ReLU Neural N | Lee et al. | 2025 | 4 | 5 | **4.30** | I3 | orthogonal initialization solved on Stiefel manifold for deep ReLU nets |
| `LiangTay2026` | Representation-Aligned Multi-Scale Personalization for Federated Learning | Liang & Tay | 2026 | 4 | 5 | **4.30** | I2 | client-specific model generation from descriptors under resource-driven structural diversity |
| `Wu2025` | Revisiting Euclidean alignment for transfer learning in EEG-based brain–comput | Wu | 2025 | 4 | 5 | **4.30** | I4 | Euclidean alignment baseline for EEG transfer, key alignment comparator |
| `HeskebeckEtAl2026` | Rotation-based metric on the Riemannian manifold of SPD matrices with applicat | Heskebeck et al. | 2026 | 4 | 5 | **4.30** | I3 | rotation metric on SPD manifold analysing Riemannian Procrustes transfer limitations |
| `GuetschelEtAl2024` | S-JEPA: towards seamless cross-dataset transfer through dynamic spatial attent | Guetschel et al. | 2024 | 4 | 5 | **4.30** | I4 | cross-dataset EEG transfer via dynamic spatial attention over electrodes |
| `JiaEtAl2026a` | SAFE: Secure and Accurate Federated Learning for Privacy-Preserving Brain-Comp | Jia et al. | 2026 | 4 | 5 | **4.30** | I2 | federated BCI with local batch normalization handling cross-subject shift |
| `AristimunhaEtAl2026` | SPD Learn: A Geometric Deep Learning Python Library for Neural Decoding Throug | Aristimunha et al. | 2026 | 4 | 5 | **4.30** | I4 | SPD/Stiefel geometric deep-learning library for neural decoding; EEG tooling grounding |
| `KornblithEtAl2019` | Similarity of Neural Network Representations Revisited | Kornblith et al. | 2019 | 4 | 5 | **4.30** | I3 | CKA representation similarity; the review's geometric-compatibility measurement instrument |
| `ShangEtAl2026` | Spiking Personalized Federated Learning for Brain-Computer Interface-Enabled I | Shang et al. | 2026 | 4 | 5 | **4.30** | I2 | personalized federated learning on BCI brain signals across neurodiverse users |
| `ChevallierEtAl2024` | The largest EEG-based BCI reproducibility study for open science: the MOABB be | Chevallier et al. | 2024 | 4 | 5 | **4.30** | I4 | MOABB reproducibility benchmark; the review's EEG evaluation harness anchor |
| `JiaEtAl2026b` | This Looks Distinctly Like That: Grounding Interpretable Recognition in Stiefe | Jia et al. | 2026 | 4 | 5 | **4.30** | I3 | Stiefel orthonormal prototypes prevent representational collapse; directly parallels W_k rationale |
| `AhmedEtAl2026` | Transfer learning for EEG-based BCIs: a comparative evaluation and optimizatio | Ahmed et al. | 2026 | 4 | 5 | **4.30** | I3 | compares Riemannian Procrustes, Euclidean and CORAL alignment into common representation space |
| `LiWang2019` | FedMD: Heterogenous Federated Learning via Model Distillation | Li & Wang | 2019 | 5 | 2 | **4.10** | I2 | FedMD: federated learning where each client designs its own architecture |
| `GaoEtAl2019a` | HHHFL: Hierarchical Heterogeneous Horizontal Federated Learning for Electroenc | Gao et al. | 2019 | 5 | 2 | **4.10** | I2 | hierarchical heterogeneous federated EEG across differing datasets/channel setups |
| `GaoEtAl2019b` | Privacy-preserving Heterogeneous Federated Transfer Learning | Gao et al. | 2019 | 5 | 2 | **4.10** | I2 | federated transfer learning bridging parties with heterogeneous feature spaces privately |
| `GrettonEtAl2012` | A Kernel Two-Sample Test | Gretton et al. | 2012 | 4 | 4 | **4.00** | I3 | MMD kernel two-sample test underpinning distribution-alignment losses; foundational anchor |
| `GuntupalliEtAl2016` | A Model of Representational Spaces in Human Cortex | Guntupalli et al. | 2016 | 4 | 4 | **4.00** | I3 | shared representational space model across idiosyncratic cortical topographies, alignment foundation |
| `GaoEtAl2022` | A Survey on Heterogeneous Federated Learning | Gao et al. | 2022 | 4 | 4 | **4.00** | I2 | heterogeneous FL survey covering data-space, statistical, and model heterogeneity taxonomy |
| `WangLiu2022` | A Variance-Reduced Stochastic Gradient Tracking Algorithm for Decentralized Op | Wang & Liu | 2022 | 4 | 4 | **4.00** | I3 | decentralized optimization under orthogonality constraints, directly relevant to distributed Stiefel |
| `CaiEtAl2022a` | Accelerating Vertical Federated Learning | Cai et al. | 2022 | 4 | 4 | **4.00** | I3 | vertical FL over distributed feature partitions, communication acceleration |
| `BansalEtAl2018` | Can We Gain More from Orthogonality Regularizations in Training Deep CNNs? | Bansal et al. | 2018 | 4 | 4 | **4.00** | I3 | canonical orthogonality-regularization study for deep CNNs; ki anchor for constraint |
| `WuEtAl2023a` | Decentralized Riemannian Algorithm for Nonconvex Minimax Problems | Wu et al. | 2023 | 4 | 4 | **4.00** | I3 | decentralized Riemannian optimization with Stiefel orthogonal weights; distributed plus manifold |
| `SchirrmeisterEtAl2017` | Deep learning with convolutional neural networks for EEG decoding and visualiz | Schirrmeister et al. | 2017 | 4 | 4 | **4.00** | I4 | Deep ConvNets EEG decoding, foundational backbone/baseline for the review |
| `HanEtAl2023` | FedAL: Black-Box Federated Knowledge Distillation Enabled by Adversarial Learn | Han et al. | 2023 | 4 | 4 | **4.00** | I2 | black-box federated distillation across clients with different model architectures |
| `ZhouEtAl2022a` | FedFA: Federated Learning With Feature Anchors to Align Features and Classifie | Zhou et al. | 2022 | 4 | 4 | **4.00** | I3 | FedFA feature anchors align client feature spaces and classifiers across clients |
| `YeEtAl2022` | FedFM: Anchor-Based Feature Matching for Data Heterogeneity in Federated Learn | Ye et al. | 2022 | 4 | 4 | **4.00** | I3 | FedFM matches client features to shared category anchors; explicit feature-space alignment |
| `WeiFaisal2022` | Federated deep transfer learning for EEG decoding using multiple BCI tasks | Wei & Faisal | 2022 | 4 | 4 | **4.00** | I2 | federated deep transfer EEG across multiple BCI tasks and sources |
| `BuChang2022` | Feedback Gradient Descent: Efficient and Stable Optimization with Orthogonalit | Bu & Chang | 2022 | 4 | 4 | **4.00** | I3 | efficient stable Stiefel-manifold orthogonality optimization for deep networks |
| `XieEtAl2022` | Improving Privacy-Preserving Vertical Federated Learning by Efficient Communic | Xie et al. | 2022 | 4 | 4 | **4.00** | I2 | multi-head vertical FL separating each client's feature contribution |
| `MoraEtAl2022` | Knowledge Distillation for Federated Learning: a Practical Guide | Mora et al. | 2022 | 4 | 4 | **4.00** | I3 | KD-for-FL review, distillation relaxes model-homogeneity constraint across clients |
| `JayaramBarachant2018` | MOABB: trustworthy algorithm benchmarking for BCIs | Jayaram & Barachant | 2018 | 4 | 4 | **4.00** | I4 | MOABB benchmarking harness the review's evaluation depends on |
| `ZhaoEtAl2023` | Medical Federated Model with Mixture of Personalized and Sharing Components | Zhao et al. | 2023 | 4 | 4 | **4.00** | I3 | medical FL mixing personalized and shared components, personalization-layer split |
| `ChenEtAl2022a` | MetaFed: Federated Learning among Federations with Cyclic Knowledge Distillati | Chen et al. | 2022 | 4 | 4 | **4.00** | I3 | cyclic knowledge distillation across federations without central server |
| `ZhangEtAl2022a` | Multi-Source Decentralized Transfer for Privacy-Preserving BCIs | Zhang et al. | 2022 | 4 | 4 | **4.00** | I2 | multi-source decentralized transfer for BCIs sharing only per-subject model parameters |
| `Grosse-WentrupBuss2008` | Multiclass Common Spatial Patterns and Information Theoretic Feature Extractio | Grosse-Wentrup & Buss | 2008 | 4 | 4 | **4.00** | I4 | multiclass CSP spatial filtering, foundational EEG projection baseline |
| `XuEtAl2023` | Personalized Federated Learning with Feature Alignment and Classifier Collabor | Xu et al. | 2023 | 4 | 4 | **4.00** | I3 | shared representation with per-client classifier head plus local-global feature alignment |
| `WuEtAl2022b` | Practical Vertical Federated Learning with Unsupervised Representation Learnin | Wu et al. | 2022 | 4 | 4 | **4.00** | I3 | vertical FL, parties hold disjoint feature dimensions, unsupervised representation |
| `CaiEtAl2022b` | Secure Forward Aggregation for Vertical Federated Neural Networks | Cai et al. | 2022 | 4 | 4 | **4.00** | I3 | SplitNN secure forward aggregation of transformed per-party representations |
| `BakasEtAl2022` | Team Cogitat at NeurIPS 2021: Benchmarks for EEG Transfer Learning Competition | Bakas et al. | 2022 | 4 | 4 | **4.00** | I4 | winning EEG transfer benchmark aligning layer-wise feature distributions across datasets and devices |
| `LiEtAl2022f` | VFed-SSD: Towards Practical Vertical Federated Advertising | Li et al. | 2022 | 4 | 4 | **4.00** | I3 | vertical FL split distillation across parties holding different feature spaces |
| `WuEtAl2023c` | VertiBench: Advancing Feature Distribution Diversity in Vertical Federated Lea | Wu et al. | 2023 | 4 | 4 | **4.00** | I2 | VertiBench benchmark for feature-partition diversity in vertical FL |
| `ConneauEtAl2017` | Word Translation Without Parallel Data | Conneau et al. | 2017 | 4 | 4 | **4.00** | I3 | orthogonal Procrustes alignment of independently-trained embedding spaces without parallel data |

## Tier 3: Contextual — EEG grounding, adjacent FL, benchmarks / 脈絡：EEG 基礎、鄰近聯邦學習、基準

> 96 papers · composite 3.5–4.0 · **[CP2]** = manually included at Checkpoint 2

| Citation Key | Title | Authors | Year | Rel | Rec | **Composite** | Crit | Rationale |
|---|---|---|---|---|---|---|---|---|
| `XiaEtAl2021` | A Vertical Federated Learning Framework for Horizontally Partitioned Labels | Xia et al. | 2021 | 4 | 3 | **3.70** | I2 | vertical FL where parties hold partial labels and disjoint features |
| `KostasEtAl2021` | BENDR: Using Transformers and a Contrastive Self-Supervised Learning Task to L | Kostas et al. | 2021 | 4 | 3 | **3.70** | I4 | BENDR self-supervised EEG pretraining across massive heterogeneous recording setups |
| `HertrichEtAl2020` | Convolutional Proximal Neural Networks and Plug-and-Play Algorithms | Hertrich et al. | 2020 | 4 | 3 | **3.70** | I3 | Stiefel-manifold stochastic gradient training of orthogonal convolutional layers |
| `XuEtAl2020` | Cross-Dataset Variability Problem in EEG Decoding With Deep Learning | Xu et al. | 2020 | 4 | 3 | **3.70** | I4 | cross-dataset MI variability across eight datasets; heterogeneous-montage generalization evidence |
| `KuangEtAl2021` | Cross-subject And Cross-device Wearable EEG Emotion Recognition Using Frontal  | Kuang et al. | 2021 | 4 | 3 | **3.70** | I4 | cross-device wearable frontal EEG emotion recognition; explicit hardware-mismatch evaluation |
| `HuEtAl2021` | Cross-subject federated transfer learning with quanvolutional layer for Motor  | Hu et al. | 2021 | 4 | 3 | **3.70** | I2 | cross-subject federated transfer for MI with Riemannian spatial encoder-decoder |
| `ZhuEtAl2021a` | Data-Free Knowledge Distillation for Heterogeneous Federated Learning | Zhu et al. | 2021 | 4 | 3 | **3.70** | I3 | data-free distillation aggregating knowledge from heterogeneous users, RQ2 mechanism |
| `OhEtAl2021` | FedBABU: Towards Enhanced Representation for Federated Image Classification | Oh et al. | 2021 | 4 | 3 | **3.70** | I3 | FedBABU decouples body and head; personalization-layer split for shared representation |
| `LiEtAl2021a` | FedBN: Federated Learning on Non-IID Features via Local Batch Normalization | Li et al. | 2021 | 4 | 3 | **3.70** | I3 | FedBN keeps batch-norm layers local; canonical partial-model-sharing feature-shift mechanism |
| `SinghalEtAl2021` | Federated Reconstruction: Partially Local Federated Learning | Singhal et al. | 2021 | 4 | 3 | **3.70** | I3 | partially local FL keeping client-specific parameters never communicated, like private W_k |
| `JuEtAl2020` | Federated Transfer Learning for EEG Signal Classification | Ju et al. | 2020 | 4 | 3 | **3.70** | I4 | federated transfer learning for EEG with covariance-domain adaptation alignment |
| `ZhangEtAl2020c` | Federated Unsupervised Representation Learning | Zhang et al. | 2020 | 4 | 3 | **3.70** | I3 | FedCA aligns misaligned client representation spaces via dictionary and alignment module |
| `ZhuEtAl2021c` | From federated learning to federated neural architecture search: a survey | Zhu et al. | 2021 | 4 | 3 | **3.70** | I2 | federated neural architecture search survey, clients with differing model architectures |
| `HeEtAl2020` | Group Knowledge Transfer: Federated Learning of Large CNNs at the Edge | He et al. | 2020 | 4 | 3 | **3.70** | I2 | FedGKT splits small edge CNNs from large server model, architecture heterogeneity |
| `YangEtAl2020a` | Heterogeneous Data-Aware Federated Learning | Yang et al. | 2020 | 4 | 3 | **3.70** | I3 | aggregates generic layers while keeping client-specific task layers local |
| `HaxbyEtAl2020` | Hyperalignment: Modeling shared information encoded in idiosyncratic cortical  | Haxby et al. | 2020 | 4 | 3 | **3.70** | I3 | hyperalignment: Procrustes mapping of idiosyncratic topographies into shared space |
| `FengYu2020` | Multi-Participant Multi-Class Vertical Federated Learning | Feng & Yu | 2020 | 4 | 3 | **3.70** | I2 | multi-participant vertical FL via multi-view learning across differing feature spaces |
| `ZhangEtAl2021e` | Parameterized Knowledge Transfer for Personalized Federated Learning | Zhang et al. | 2021 | 4 | 3 | **3.70** | I2 | KT-pFL knowledge transfer supports clients with different model structures and sizes |
| `ShamsianEtAl2021` | Personalized Federated Learning using Hypernetworks | Shamsian et al. | 2021 | 4 | 3 | **3.70** | I2 | hypernetwork generates per-client models, decoupling client architecture from shared parameters |
| `RomaniniEtAl2021` | PyVertical: A Vertical Federated Learning Framework for Multi-headed SplitNN | Romanini et al. | 2021 | 4 | 3 | **3.70** | I2 | split neural network with per-owner heads over vertically partitioned features |
| `AndreuxEtAl2020` | Siloed Federated Learning for Multi-Centric Histopathology Datasets | Andreux et al. | 2020 | 4 | 3 | **3.70** | I3 | local batch-norm statistics keep center-specific models within shared federated architecture |
| `TanEtAl2021` | Towards Personalized Federated Learning | Tan et al. | 2021 | 4 | 3 | **3.70** | I3 | personalized FL survey cataloguing personalization-layer splits and architecture strategies |
| `ChenEtAl2020` | VAFL: a Method of Vertical Asynchronous Federated Learning | Chen et al. | 2020 | 4 | 3 | **3.70** | I2 | vertical FL with per-client local embeddings of disjoint feature sets |
| `SarafrazEtAl2024` | <i>Notice of Removal March 3, 2026:</i> Domain Adaptation and Generalization o | Sarafraz et al. | 2024 | 3 | 5 | **3.60** | I3 | domain adaptation and generalization survey for brain data, alignment mechanism inventory |
| `LiangEtAl2023` | A Comprehensive Survey on Test-Time Adaptation under Distribution Shifts | Liang et al. | 2023 | 3 | 5 | **3.60** | I3 | test-time adaptation survey covering feature-alignment under distribution shift |
| `MubaroqEtAl2026` | A Multi-Specialist Stacking Decoder of Cognitive Workload and a Decomposition  | Mubaroq et al. | 2026 | 3 | 5 | **3.60** | I4 | EEG cross-dataset transfer limits decomposition, no federation |
| `TiepSon2024` | A Riemannian gradient descent method for optimization on the indefinite Stiefe | Tiep & Son | 2024 | 3 | 5 | **3.60** | I3 | Riemannian gradient descent on indefinite Stiefel manifold, optimization machinery |
| `GuendouziEtAl2023` | A systematic review of federated learning: Challenges, aggregation methods, an | Guendouzi et al. | 2023 | 3 | 5 | **3.60** | I2 | systematic review of FL aggregation methods, informs RQ3 comparison |
| `ChenDelorme2025` | Adaptive Split-MMD Training for Small-Sample Cross-Dataset P300 EEG Classifica | Chen & Delorme | 2025 | 3 | 5 | **3.60** | I3 | MMD alignment plus split-BN for cross-dataset P300 with shared electrodes |
| `Darvishi-BayaziEtAl2023` | Amplifying Pathological Detection in EEG Signaling Pathways through Cross-Data | Darvishi-Bayazi et al. | 2023 | 3 | 5 | **3.60** | I4 | EEG cross-dataset transfer supplying pathology benchmark, no federation |
| `ChenEtAl2023a` | An Efficient Group Federated Learning Framework for Large-Scale EEG-Based Driv | Chen et al. | 2023 | 3 | 5 | **3.60** | I2 | group-hierarchical federated EEG drowsiness detection, aggregation structure informs RQ3 |
| `ImtiazKhan2026` | An Enhanced Source-Free Unsupervised Domain Adaptation Framework for Cross-Dat | Imtiaz & Khan | 2026 | 3 | 5 | **3.60** | I3 | source-free domain adaptation across EEG emotion datasets, privacy-motivated |
| `LiEtAl2023a` | An Experimental Study of Byzantine-Robust Aggregation Schemes in Federated Lea | Li et al. | 2023 | 3 | 5 | **3.60** | I2 | empirical comparison of robust FL aggregation rules, informs RQ3 |
| `ZhuangGuo2026` | Attention-Enhanced U-Net for Sensor-Efficient High-Density EEG Reconstruction  | Zhuang & Guo | 2026 | 3 | 5 | **3.60** | I4 | reconstructs high-density EEG from low-channel inputs; channel-count mismatch handling |
| `ArafatEtAl2025` | Beyond Static Knowledge Messengers: Towards Adaptive, Fair, and Scalable Feder | Arafat et al. | 2025 | 3 | 5 | **3.60** | I3 | adaptive knowledge distillation with influence-weighted aggregation across heterogeneous institutions |
| `LiEtAl2026a` | Boundary-aware Prototype-driven Adversarial Alignment for Cross-Corpus EEG Emo | Li et al. | 2026 | 3 | 5 | **3.60** | I3 | prototype-driven adversarial alignment across EEG corpora with device inconsistencies |
| `Cajaraville-AboyEtAl2024` | Byzantine-Robust Aggregation for Securing Decentralized Federated Learning | Cajaraville-Aboy et al. | 2024 | 3 | 5 | **3.60** | I2 | decentralized FL aggregation rule comparison, relevant to RQ3 weighting |
| `ParsaEtAl2025` | Byzantine-Robust Federated Learning with Learnable Aggregation Weights | Parsa et al. | 2025 | 3 | 5 | **3.60** | I2 | learnable aggregation weights; directly informs reliability-weighted aggregation comparison |
| `Casado-DiezEtAl2026` | Closing the Alignment-Maturity Gap in Federated Prototype Learning | Casado-Diez et al. | 2026 | 3 | 5 | **3.60** | I3 | federated prototype alignment pressure analysis on shared embedding space |
| `Park2026` | Cortex-anchored sensor-space harmonics for event-related EEG. | Park | 2026 | 3 | 5 | **3.60** | I4 | cortex-anchored sensor-space basis; montage-independent EEG representation |
| `PhamTran2026` | Cross-Subject Intracranial EEG Reconstruction from Scalp Recordings Using Mult | Pham & Tran | 2026 | 3 | 5 | **3.60** | I3 | cross-subject mapping between scalp and intracranial electrode spaces |
| `ShaoEtAl2026` | DARE-EEG: A Foundation Model for Mining Dual-Aligned Representation of EEG | Shao et al. | 2026 | 3 | 5 | **3.60** | I3 | dual-aligned representation enforcing consistent latent subspace across masked views |
| `ChenEtAl2025a` | Data alignment based adversarial defense benchmark for EEG-based BCIs | Chen et al. | 2025 | 3 | 5 | **3.60** | I4 | data-alignment defense benchmark for EEG BCIs; Euclidean alignment evaluation harness |
| `KollodEtAl2023` | Deep comparisons of Neural Networks from the EEGNet family | Köllőd et al. | 2023 | 3 | 5 | **3.60** | I4 | EEGNet-family benchmarking across multi-subject open datasets, evaluation harness |
| `Yoshihara2026` | Different Layers, Different Manifolds: Module-Wise Weight-Space Geometry in Tr | Yoshihara | 2026 | 3 | 5 | **3.60** | I3 | module-wise Stiefel vs DGram manifold constraints in transformer weight space |
| `ShuaiEtAl2024` | Distributionally Robust Alignment for Medical Federated Vision-Language Pre-tr | Shuai et al. | 2024 | 3 | 5 | **3.60** | I3 | federated distributionally robust cross-modal alignment for medical vision-language |
| `NguyenEtAl2021` | Do Wide and Deep Networks Learn the Same Things? Uncovering How Neural Network | Nguyen et al. | 2021 | 3 | 5 | **3.60** | I3 | CKA analysis of how representations vary with architecture width and depth |
| `KhandayEtAl2026` | Does EEG Foundation Models Transfer to Speech? A Benchmark on Overt and Imagin | Khanday et al. | 2026 | 3 | 5 | **3.60** | I4 | benchmarks EEG foundation models across corpora and montages for speech decoding |
| `QinEtAl2023` | Driver Drowsiness EEG Detection Based on Tree Federated Learning and Interpret | Qin et al. | 2023 | 3 | 5 | **3.60** | I2 | tree-structured federated aggregation for EEG drowsiness across clients, RQ3 relevant |
| `AndrikopoulosMehrkanoon2026` | EEG-MFTNet: An Enhanced EEGNet Architecture with Multi-Scale Temporal Convolut | Andrikopoulos & Mehrkanoon | 2026 | 3 | 5 | **3.60** | I4 | EEGNet-derived backbone for cross-session motor imagery; supplies backbone grounding |
| `ZhangEtAl2026a` | EEG-PRIME: Prototype-Aligned Representation Learning with Multi-Level Conditio | Zhang et al. | 2026 | 3 | 5 | **3.60** | I3 | prototype-aligned cross-dataset EEG foundation model with dataset conditioning |
| `KaraiskouEtAl2025` | EEG-based meditation decoding: tackling subject variability with spatial and t | Karaiskou et al. | 2025 | 3 | 5 | **3.60** | I3 | spatial and spectral Riemannian alignment across subjects without retraining |
| `LiEtAl2025a` | EPFL-REMNet: Efficient Personalized Federated Digital Twin Towards 6G Heteroge | Li et al. | 2025 | 3 | 5 | **3.60** | I3 | shared backbone plus lightweight personalized head; partial-model-sharing split |
| `KhanamEtAl2026` | Evaluating multi-level membership inference risk in federated EEG learning. | Khanam et al. | 2026 | 3 | 5 | **3.60** | I4 | membership inference risk in federated EEG motor imagery, privacy evaluation |
| `WangEtAl2025a` | Event-Driven Online Vertical Federated Learning | Wang et al. | 2025 | 3 | 5 | **3.60** | I2 | online vertical FL with clients holding non-intersecting feature sets |
| `CaiEtAl2024` | FCNCP: A Coupled Nonnegative CANDECOMP/PARAFAC Decomposition Based on Federate | Cai et al. | 2024 | 3 | 5 | **3.60** | I3 | federated coupled tensor decomposition imposing coupling constraints across servers |
| `LiaoEtAl2025` | FORLA: Federated Object-centric Representation Learning with Slot Attention | Liao et al. | 2025 | 3 | 5 | **3.60** | I3 | shared adapter and slot attention aligning features across heterogeneous client datasets |
| `PanEtAl2024` | FedCache 2.0: Federated Edge Learning with Knowledge Caching and Dataset Disti | Pan et al. | 2024 | 3 | 5 | **3.60** | I2 | knowledge-cache federated edge learning supporting heterogeneous user-adaptive models |
| `LiBidkhori2025` | FedGTEA: Federated Class-Incremental Learning with Gaussian Task Embedding and | Li & Bidkhori | 2025 | 3 | 5 | **3.60** | I3 | Wasserstein task-embedding alignment in federated class-incremental learning |
| `HuEtAl2025b` | FedTopo: Topology-Informed Representation Alignment in Federated Learning unde | Hu et al. | 2025 | 3 | 5 | **3.60** | I3 | topological alignment loss for coherent cross-client representations |
| `MoEtAl2026` | Federated Deep Learning for Privacy-Preserving Cardiovascular Disease Risk Pre | Mo et al. | 2026 | 3 | 5 | **3.60** | I2 | federated cohorts differing in size, population, and outcome definitions |
| `MujtabaEtAl2025` | Federated Distillation on Edge Devices: Efficient Client-Side Filtering for No | Mujtaba et al. | 2025 | 3 | 5 | **3.60** | I3 | federated distillation permits model-heterogeneous clients via logit exchange |
| `SysoykovaEtAl2025` | Federated Few-Shot Learning for Epileptic Seizure Detection Under Privacy Cons | Sysoykova et al. | 2025 | 3 | 5 | **3.60** | I2 | federated few-shot personalized seizure detection across institutions |
| `ProtaniEtAl2024` | Federated GNNs for EEG-Based Stroke Assessment | Protani et al. | 2024 | 3 | 5 | **3.60** | I2 | federated GNNs on EEG across institutions for stroke severity |
| `PfeifferEtAl2023` | Federated Learning for Computationally Constrained Heterogeneous Devices: A Su | Pfeiffer et al. | 2023 | 3 | 5 | **3.60** | I2 | survey of FL under device compute constraints, includes model-heterogeneous approaches |
| `LiEtAl2019b` | Federated Learning: Challenges, Methods, and Future Directions | Li et al. | 2019 | 3 | 5 | **3.60** | I2 | canonical FL challenges survey framing systems and statistical heterogeneity |
| `JihenEtAl2026` | Filter bank CSP with Riemannian weighting for disability-centric motor imagery | Jihen et al. | 2026 | 3 | 5 | **3.60** | I4 | filter-bank CSP with Riemannian weighting, supplies spatial-filtering baseline |
| `PratiharSankar2025` | Integrative Federated Learning Framework for Multimodal Parkinson’s Disease Bi | Pratihar & Sankar | 2025 | 3 | 5 | **3.60** | I2 | federated fusion of heterogeneous multimodal biomarkers across differing client input modalities |
| `GnassounouEtAl2025` | Leveraging Generic Time Series Foundation Models for EEG Classification | Gnassounou et al. | 2025 | 3 | 5 | **3.60** | I4 | generic time-series foundation model transferred across heterogeneous EEG tasks |
| `LuoEtAl2024` | M3D: Manifold-based Domain Adaptation with Dynamic Distribution for Non-Deep T | Luo et al. | 2024 | 3 | 5 | **3.60** | I3 | manifold feature transformation with dynamic distribution alignment for EEG |
| `WengEtAl2026` | Masked Generative-Contrastive Representation Learning for Cross-Dataset EEG-Ba | Weng et al. | 2026 | 3 | 5 | **3.60** | I3 | SSL handling varying channel configurations for cross-dataset EEG transfer |
| `MiaoEtAl2026` | Meta-Learning Enhanced Multi-Source Domain Adaptation for zero-calibration mot | Miao et al. | 2026 | 3 | 5 | **3.60** | I4 | multi-source domain adaptation cross-dataset MI EEG, no federation |
| `JiangEtAl2026` | Mirror Descent on Riemannian Manifolds | Jiang et al. | 2026 | 3 | 5 | **3.60** | I3 | Riemannian mirror descent with Stiefel specialization; optimizer for constrained projections |
| `BianEtAl2024` | On-device Learning of EEGNet-based Network For Wearable Motor Imagery Brain-Co | Bian et al. | 2024 | 3 | 5 | **3.60** | I4 | on-device EEGNet adaptation to unregistered users, wearable BCI grounding |
| `PratiharSankarnd` | Optimized EEG and fMRI Biomarker Fusion Using Federated Learning for Parkinson | Pratihar & Sankar | n.d. | 3 | 5 | **3.60** | I2 | federated fusion of EEG and fMRI clients with differing input modalities |
| `Sagayaraju2026` | Overcoming the BCI Calibration Bottleneck: A Clinically-Grounded Architecture  | Sagayaraju | 2026 | 3 | 5 | **3.60** | I4 | Riemannian Euclidean alignment plus EEGNet on MOABB; alignment and harness grounding |
| `ChenEtAl2024b` | PAT: Privacy-Preserving Adversarial Transfer for Accurate, Robust and Privacy- | Chen et al. | 2024 | 3 | 5 | **3.60** | I3 | adversarial transfer plus data alignment for privacy-preserving EEG decoding |
| `JingEtAl2025` | PTSM: Physiology-aware and Task-invariant Spatio-temporal Modeling for Cross-S | Jing et al. | 2025 | 3 | 5 | **3.60** | I3 | dual-branch personalized/shared spatio-temporal masks, personalization-split analogue |
| `ChungEtAl2024` | Parseval Regularization for Continual Reinforcement Learning | Chung et al. | 2024 | 3 | 5 | **3.60** | I3 | Parseval orthogonality of weights preserves plasticity across sequential tasks |
| `ZhangEtAl2025b` | PathFL: Multi-Alignment Federated Learning for Pathology Image Segmentation | Zhang et al. | 2025 | 3 | 5 | **3.60** | I3 | multi-level image/feature/model alignment across centers with differing scanning equipment |
| `UmairEtAl2025` | Privacy-preserving dementia classification from EEG via hybrid-fusion EEGNetv4 | Umair et al. | 2025 | 3 | 5 | **3.60** | I4 | federated EEGNetv4 dementia classification, supplies EEGNet federated baseline |
| `ChybowskiEtAl2025` | PySeizure: A single machine learning classifier framework to detect seizures i | Chybowski et al. | 2025 | 3 | 5 | **3.60** | I4 | single classifier across datasets with differing electrode configurations |
| `MannaR2025` | Quantum Circuit Design using Complex valued Neural Network in Stiefel Manifold | Manna & R | 2025 | 3 | 5 | **3.60** | I3 | Stiefel manifold optimization preserving unitarity in complex neural network |
| `JinEtAl2026` | RUNet: A Zero-Calibration Framework for Cross-Domain EEG Decoding via Riemanni | Jin et al. | 2026 | 3 | 5 | **3.60** | I3 | Riemannian plus unsupervised representation learning for zero-calibration cross-domain EEG |
| `WuEtAl2026b` | RefProtoFL: Communication-Efficient Federated Learning via External-Referenced | Wu et al. | 2026 | 3 | 5 | **3.60** | I3 | external-referenced prototype alignment for cross-client representation consistency |
| `Wu2026` | Riemannian manifold dynamic attention fusion network for motor imagery EEG dec | Wu | 2026 | 3 | 5 | **3.60** | I4 | Riemannian manifold attention fusion for motor imagery, geometric EEG representation |
| `ChengEtAl2026` | SPD-DANN: An SPD manifold unsupervised domain adaptation method for cross subj | Cheng et al. | 2026 | 3 | 5 | **3.60** | I3 | SPD manifold adversarial domain adaptation aligning cross-subject EEG representations |
| `TallalEtAl2026` | STDA-Net: Spectrogram-Based Domain Adaptation for cross-dataset Sleep Stage Cl | Tallal et al. | 2026 | 3 | 5 | **3.60** | I3 | domain adaptation across sleep datasets varying in channel montages |
| `RajabiToorani2026` | Secure Aggregation for Privacy-Preserving Federated Learning on Clinical EEG D | Rajabi & Toorani | 2026 | 3 | 5 | **3.60** | I2 | federated clinical EEG secure aggregation across silos, aggregation-rule evidence |
| `AbbasihafshejaniEtAl2024` | Spiking Neural Networks in Vertical Federated Learning: Performance Trade-offs | Abbasihafshejani et al. | 2024 | 3 | 5 | **3.60** | I2 | spiking network architectures in vertical FL with differing client feature sets |
| `MaEtAl2026` | TRACE: Temporal Routing with Autoregressive Cross-channel Experts for EEG Repr | Ma et al. | 2026 | 3 | 5 | **3.60** | I3 | cross-channel expert routing for transferable multi-channel EEG representations |
| `TangEtAl2024` | Tailored Federated Learning: Leveraging Direction Regulation & Knowledge Disti | Tang et al. | 2024 | 3 | 5 | **3.60** | I3 | federated distillation plus direction regulation under task heterogeneity |
| `OcaranzaEtAl2025` | Traditional Machine Learning Outperforms EEGNet for Consumer-Grade EEG Emotion | Ocaranza et al. | 2025 | 3 | 5 | **3.60** | I4 | consumer-grade EEG cross-dataset validation with EEGNet, differing channel counts |
| `WangEtAl2025b` | Vertical Federated Continual Learning via Evolving Prototype Knowledge | Wang et al. | 2025 | 3 | 5 | **3.60** | I3 | evolving prototype knowledge transfer in vertical federated continual learning |
| `QiLind` | [A time-frequency transform and Riemannian manifold-based domain adaptation me | Qi & Li | n.d. | 3 | 5 | **3.60** | I3 | Riemannian manifold domain adaptation in source space for cross-subject MI |
| `LiuEtAl2025a` | mixEEG: Enhancing EEG Federated Learning for Cross-subject EEG Classification  | Liu et al. | 2025 | 3 | 5 | **3.60** | I2 | federated EEG cross-subject mixup; non-IID focus not structural |

## Tier 4: Checkpoint-2 rescues — mechanism inventory & canonical baselines / 人工打撈：機制清單與經典基線

> 61 papers · composite 3.0–3.5 · **[CP2]** = manually included at Checkpoint 2

| Citation Key | Title | Authors | Year | Rel | Rec | **Composite** | Crit | Rationale |
|---|---|---|---|---|---|---|---|---|
| `JeongEtAl2018` **[CP2]** | Communication-Efficient On-Device Machine Learning: Federated Distillation and | Jeong et al. | 2018 | 4 | 2 | **3.40** | I2 | RQ2 mechanism: federated distillation permitting heterogeneous client models |
| `MorcosEtAl2018` **[CP2]** | Insights on representational similarity in neural networks with canonical corr | Morcos et al. | 2018 | 4 | 2 | **3.40** | I3 | RQ2 measurement: projection-weighted CCA comparing independently trained representations — sibling to CKA |
| `HeWu2018` **[CP2]** | Transfer Learning for Brain–Computer Interfaces: A Euclidean Space Data Alignm | He & Wu | 2018 | 4 | 2 | **3.40** | I4 | I4 baseline: Euclidean Alignment — the canonical cross-subject EEG alignment method the review must compare against |
| `JayaramEtAl2015` **[CP2]** | Transfer Learning in Brain-Computer Interfaces | Jayaram et al. | 2015 | 4 | 2 | **3.40** | I4 | I4 baseline: canonical BCI transfer-learning framework |
| `SuEtAl2022` **[CP2]** | A Convex Relaxation Approach for Learning the Robust Koopman Operator | Su et al. | 2022 | 3 | 4 | **3.30** | I3 | RQ2 mechanism: orthogonal Procrustes on the Stiefel manifold — the exact machinery of Aim 2 |
| `YangEtAl2023` **[CP2]** | A Survey on Vertical Federated Learning: From a Layered Perspective | Yang et al. | 2023 | 3 | 4 | **3.30** | I2 | RQ2 inventory: layered survey of vertical FL feature-partition heterogeneity |
| `MaEtAl2022` **[CP2]** | A large EEG dataset for studying cross-session variability in motor imagery br | Ma et al. | 2022 | 3 | 4 | **3.30** | I4 | I4: large open multi-day MI dataset supplying cross-session population |
| `EngemannEtAl2022` **[CP2]** | A reusable benchmark of brain-age prediction from M/EEG resting-state signals | Engemann et al. | 2022 | 3 | 4 | **3.30** | I4 | I4: M/EEG benchmark handling multi-site heterogeneous channel setups |
| `MatsudaEtAl2022` **[CP2]** | An Empirical Study of Personalized Federated Learning | Matsuda et al. | 2022 | 3 | 4 | **3.30** | I2 | Benchmark: empirical comparison of personalized FL under unified settings |
| `FarniaEtAl2022` **[CP2]** | An Optimal Transport Approach to Personalized Federated Learning | Farnia et al. | 2022 | 3 | 4 | **3.30** | I3 | RQ2 mechanism: optimal-transport maps pushing client data to a common distribution |
| `CuiEtAl2023` **[CP2]** | Benchmarking EEG-based Cross-dataset Driver Drowsiness Recognition with Deep T | Cui et al. | 2023 | 3 | 4 | **3.30** | I4 | I4: cross-dataset EEG benchmark with joint adaptation across recording setups |
| `KiaEtAl2022` **[CP2]** | Closing the life-cycle of normative modeling using federated hierarchical Baye | Kia et al. | 2022 | 3 | 4 | **3.30** | I2 | RQ2 analogue: federated hierarchical Bayesian handling multi-site acquisition variability |
| `ZhouEtAl2023` **[CP2]** | EEG-based Emotion Style Transfer Network for Cross-dataset Emotion Recognition | Zhou et al. | 2023 | 3 | 4 | **3.30** | I3 | I4: style-transfer representation alignment across EEG datasets |
| `QiuEtAl2023` **[CP2]** | Efficient Vertical Federated Learning with Secure Aggregation | Qiu et al. | 2023 | 3 | 4 | **3.30** | I2 | RQ2: vertical FL with secure aggregation over feature-partitioned clients |
| `AlimardaniEtAl2023` **[CP2]** | End-to-End Deep Transfer Learning for Calibration-free Motor Imagery Brain Com | Alimardani et al. | 2023 | 3 | 4 | **3.30** | I4 | I4 baseline: calibration-free subject-independent MI-BCI transfer |
| `BethgeEtAl2022` **[CP2]** | Exploiting Multiple EEG Data Domains with Adversarial Learning | Bethge et al. | 2022 | 3 | 4 | **3.30** | I3 | I4: adversarial alignment across EEG equipment/setup domains — cross-hardware relevance |
| `CollinsEtAl2022` **[CP2]** | FedAvg with Fine Tuning: Local Updates Lead to Representation Learning | Collins et al. | 2022 | 3 | 4 | **3.30** | I3 | RQ2 theory: FedAvg local updates shown to learn a shared representation |
| `LiEtAl2022b` **[CP2]** | FedDKD: Federated Learning with Decentralized Knowledge Distillation | Li et al. | 2022 | 3 | 4 | **3.30** | I3 | RQ2 mechanism: FedDKD aligns in function space rather than weight space |
| `TamirisaEtAl2023` **[CP2]** | FedSelect: Customized Selection of Parameters for Fine-Tuning during Personali | Tamirisa et al. | 2023 | 3 | 4 | **3.30** | I3 | RQ2 mechanism: FedSelect client-specific subnetwork selection, local/global parameter split |
| `LiEtAl2022d` **[CP2]** | FedTP: Federated Learning by Transformer Personalization | Li et al. | 2022 | 3 | 4 | **3.30** | I3 | RQ2 mechanism: FedTP keeps personalized attention local — partial-sharing split |
| `HanEtAl2022` **[CP2]** | FedX: Unsupervised Federated Learning with Cross Knowledge Distillation | Han et al. | 2022 | 3 | 4 | **3.30** | I3 | RQ2 mechanism: FedX two-sided cross-distillation for unbiased federated representations |
| `ZhangEtAl2023a` **[CP2]** | Federated Domain Generalization with Generalization Adjustment | Zhang et al. | 2023 | 3 | 4 | **3.30** | I3 | RQ2 mechanism: federated domain generalization with variance reduction across client shift |
| `ChengEtAl2022` **[CP2]** | Federated Learning-Based Localization with Heterogeneous Fingerprint Database | Cheng et al. | 2022 | 3 | 4 | **3.30** | I2 | RQ1: FL where clients differ in feature space (heterogeneous fingerprint databases) |
| `ShysheyaEtAl2022` **[CP2]** | FiT: Parameter Efficient Few-shot Transfer Learning for Personalized and Feder | Shysheya et al. | 2022 | 3 | 4 | **3.30** | I3 | RQ2 mechanism: frozen backbone + FiLM adapters, partial-sharing federated personalization |
| `Brantner2023` **[CP2]** | Generalizing Adam to Manifolds for Efficiently Training Transformers | Brantner | 2023 | 3 | 4 | **3.30** | I3 | RQ2 mechanism: manifold Adam covering Stiefel — training orthogonality-constrained layers |
| `JiangEtAl2022a` **[CP2]** | HarmoFL: Harmonizing Local and Global Drifts in Federated Learning on Heteroge | Jiang et al. | 2022 | 3 | 4 | **3.30** | I3 | RQ2 analogue: HarmoFL harmonizes drift from scanner feature heterogeneity |
| `JiangEtAl2022b` **[CP2]** | IOP-FL: Inside-Outside Personalization for Federated Medical Image Segmentatio | Jiang et al. | 2022 | 3 | 4 | **3.30** | I3 | RQ2 analogue: IOP-FL personalization across differing scanners |
| `AblinEtAl2023` **[CP2]** | Infeasible Deterministic, Stochastic, and Variance-Reduction Algorithms for Op | Ablin et al. | 2023 | 3 | 4 | **3.30** | I3 | RQ2 mechanism: landing algorithms for infeasible orthogonality-constrained optimization |
| `CaldasEtAl2018b` **[CP2]** | LEAF: A Benchmark for Federated Settings | Caldas et al. | 2018 | 3 | 4 | **3.30** | I2 | HUB (in_deg 4): LEAF federated benchmark — evaluation harness for heterogeneous client settings |
| `WangEtAl2022` **[CP2]** | Learning Decoupling Features Through Orthogonality Regularization | Wang et al. | 2022 | 3 | 4 | **3.30** | I3 | RQ2 mechanism: orthogonality regularization decoupling shared vs task-specific features |
| `ZhangWu2023` **[CP2]** | Lightweight Source-Free Transfer for Privacy-Preserving Motor Imagery Classifi | Zhang & Wu | 2023 | 3 | 4 | **3.30** | I2 | I4: source-free privacy-preserving cross-subject MI transfer |
| `WuEtAl2022a` **[CP2]** | Motley: Benchmarking Heterogeneity and Personalization in Federated Learning | Wu et al. | 2022 | 3 | 4 | **3.30** | I2 | Benchmark: Motley compares personalization across heterogeneous federated datasets |
| `MiaoEtAl2022` **[CP2]** | Priming Cross-Session Motor Imagery Classification with A Universal Deep Domai | Miao et al. | 2022 | 3 | 4 | **3.30** | I4 | I4: Siamese domain adaptation aligning cross-session EEG |
| `ZhangEtAl2023b` **[CP2]** | Reputation-Based Federated Learning Defense to Mitigate Threats in EEG Signal  | Zhang et al. | 2023 | 3 | 4 | **3.30** | I2 | RQ3: reputation-weighted federated aggregation, evaluated on EEG |
| `GuetschelTangermann2023` **[CP2]** | Transfer Learning between Motor Imagery Datasets using Deep Learning -- Valida | Guetschel & Tangermann | 2023 | 3 | 4 | **3.30** | I4 | I4: cross-dataset transfer across 12 MI datasets — donor/receiver analysis |
| `KhanEtAl2022` **[CP2]** | Vertical Federated Learning: A Structured Literature Review | Khan et al. | 2022 | 3 | 4 | **3.30** | I2 | RQ2 inventory: structured review of vertical FL over partitioned feature spaces |
| `LiEtAl2022e` **[CP2]** | Vertical Semi-Federated Learning for Efficient Online Advertising | Li et al. | 2022 | 3 | 4 | **3.30** | I3 | RQ2: semi-vertical FL imitating absent-party features |
| `DengEtAl2020` **[CP2]** | Adaptive Personalized Federated Learning | Deng et al. | 2020 | 3 | 3 | **3.00** | I3 | RQ2 mechanism: adaptive mixing of local and global models with bounds |
| `WangEtAl2020` **[CP2]** | An Accurate EEGNet-based Motor-Imagery Brain-Computer Interface for Low-Power  | Wang et al. | 2020 | 3 | 3 | **3.00** | I4 | I4: EEGNet backbone on edge hardware with channel selection — low-channel deployment |
| `ZancanaroEtAl2021` **[CP2]** | CNN-based Approaches For Cross-Subject Classification in Motor Imagery: From T | Zancanaro et al. | 2021 | 3 | 3 | **3.00** | I4 | I4 baseline: cross-subject MI CNN benchmarking |
| `LikhosherstovEtAl2020` **[CP2]** | CWY Parametrization: a Solution for Parallelized Optimization of Orthogonal an | Likhosherstov et al. | 2020 | 3 | 3 | **3.00** | I3 | RQ2 mechanism: CWY parametrization of Stiefel matrices, practical orthogonality enforcement |
| `LiangChen2021` **[CP2]** | DVFL: A Vertical Federated Learning Method for Dynamic Data | Liang & Chen | 2021 | 3 | 3 | **3.00** | I2 | RQ2: DVFL adapts to dynamically changing feature parties |
| `ChenEtAl2021` **[CP2]** | FedHealth 2: Weighted Federated Transfer Learning via Batch Normalization for  | Chen et al. | 2021 | 3 | 3 | **3.00** | I3 | RQ2 mechanism: FedHealth 2 batch-norm personalization under domain shift |
| `WuEtAl2021` **[CP2]** | FedKD: Communication Efficient Federated Learning via Knowledge Distillation | Wu et al. | 2021 | 3 | 3 | **3.00** | I3 | RQ2 mechanism: FedKD mutual distillation across differing client models |
| `SeoEtAl2020` **[CP2]** | Federated Knowledge Distillation | Seo et al. | 2020 | 3 | 3 | **3.00** | I3 | RQ2 mechanism: federated distillation exchanging outputs, architecture-agnostic — a direct alternative to the proposed projection |
| `ZhangEtAl2021b` **[CP2]** | Federated Learning for Non-IID Data via Unified Feature Learning and Optimizat | Zhang et al. | 2021 | 3 | 3 | **3.00** | I3 | RQ2 mechanism: unified feature learning reducing cross-client feature divergence |
| `ZhangEtAl2021c` **[CP2]** | Federated Learning with Domain Generalization | Zhang et al. | 2021 | 3 | 3 | **3.00** | I3 | RQ2 mechanism: federated adversarial domain generalization aligning client domains |
| `BeutelEtAl2020` **[CP2]** | Flower: A Friendly Federated Learning Research Framework | Beutel et al. | 2020 | 3 | 3 | **3.00** | I2 | Infrastructure: Flower supports heterogeneous edge devices — the FL experiment harness |
| `ChouEtAl2021` **[CP2]** | GRP-FED: Addressing Client Imbalance in Federated Learning via Global-Regulari | Chou et al. | 2021 | 3 | 3 | **3.00** | I3 | RQ2 mechanism: adversarial discriminator regularizing global-local feature alignment |
| `WeiEtAl2021` **[CP2]** | Inter-subject Deep Transfer Learning for Motor Imagery EEG Decoding | Wei et al. | 2021 | 3 | 3 | **3.00** | I4 | I4: inter-subject deep transfer addressing negative transfer in MI decoding |
| `LiEtAl2020b` **[CP2]** | LotteryFL: Personalized and Communication-Efficient Federated Learning with Lo | Li et al. | 2020 | 3 | 3 | **3.00** | I2 | RQ1: LotteryFL per-client subnetworks — differing effective model structures |
| `LiEtAl2021b` **[CP2]** | Model-Contrastive Federated Learning | Li et al. | 2021 | 3 | 3 | **3.00** | I3 | RQ2 mechanism: MOON contrasts local/global representations to correct client drift |
| `LuoEtAl2021` **[CP2]** | No Fear of Heterogeneity: Classifier Calibration for Federated Learning with N | Luo et al. | 2021 | 3 | 3 | **3.00** | I3 | RQ2 mechanism: classifier-vs-feature split isolating layer-wise heterogeneity effects |
| `ZhangEtAl2021d` **[CP2]** | Non-Gradient Manifold Neural Network | Zhang et al. | 2021 | 3 | 3 | **3.00** | I3 | RQ2 mechanism: manifold neural network unifying Stiefel constraint with classifier learning |
| `ChenChao2021` **[CP2]** | On Bridging Generic and Personalized Federated Learning for Image Classificati | Chen & Chao | 2021 | 3 | 3 | **3.00** | I3 | RQ2 mechanism: decoupled dual prediction heads bridging generic and personalized FL |
| `GrimbergEtAl2021` **[CP2]** | Optimal Model Averaging: Towards Personalized Collaborative Learning | Grimberg et al. | 2021 | 3 | 3 | **3.00** | I2 | RQ3: theory of optimal weighted model averaging in collaborative learning |
| `JingchaoEtAl2021` **[CP2]** | Second-Order Component Analysis for Fault Detection | Jingchao et al. | 2021 | 3 | 3 | **3.00** | I3 | RQ2 mechanism: orthogonality-constrained autoencoder preventing representational redundancy |
| `KostasRudzicz2020` **[CP2]** | Thinker invariance: enabling deep neural networks for BCI across more people | Kostas & Rudzicz | 2020 | 3 | 3 | **3.00** | I4 | I4 baseline: TIDNet subject-invariant deep backbone |
| `WuEtAl2020` **[CP2]** | Transfer learning for motor imagery based brain-computer interfaces: A tutoria | Wu et al. | 2020 | 3 | 3 | **3.00** | I4 | I4: MI-BCI transfer-learning tutorial covering spatial filtering and alignment |
| `ToldoEtAl2020` **[CP2]** | Unsupervised Domain Adaptation in Semantic Segmentation via Orthogonal and Clu | Toldo et al. | 2020 | 3 | 3 | **3.00** | I3 | RQ2 mechanism: orthogonal clustered embeddings aligning source-target feature spaces |
| `BeaussartEtAl2021` **[CP2]** | WAFFLE: Weighted Averaging for Personalized Federated Learning | Beaussart et al. | 2021 | 3 | 3 | **3.00** | I2 | RQ3: WAFFLE weights client contributions by update distance |

---

## Borderline Papers / 邊緣論文 (composite 3.00–3.49)

> **⛳ Checkpoint 2: 邊緣打撈**
>
> These scored close to the threshold and may contain relevant work the scoring missed — especially cross-disciplinary papers using non-standard terminology.
> 這些論文分數接近門檻，可能包含評分遺漏的相關研究——特別是使用非標準術語的跨領域論文。
>
> Tell me which to include (by citation key) and I will add them to the shortlist.
> 請告訴我要納入哪些（用 citation key），我會加入精選清單。

| Citation Key | Title | Year | Rel | Rec | **Composite** | Crit | Rationale | Hub? |
|---|---|---|---|---|---|---|---|---|
| `LiuEtAl2022a` | Deep Unsupervised Domain Adaptation: A Review of Recent Advances and Persp | 2022 | 3 | 4 | **3.30** | I3 | unsupervised domain adaptation review covering adversarial and MMD feature alignment | — |
| `WangEtAl2021` | Generalizing to Unseen Domains: A Survey on Domain Generalization | 2021 | 3 | 3 | **3.00** | I3 | domain generalization survey covering feature-alignment mechanisms transferable to shared representations | — |

---

## Hub Paper Status / 核心引用論文狀態

| Citation Key | Title | In-Degree | Cluster | Status | Composite | Note |
|---|---|---|---|---|---|---|
| `McMahanEtAl2017` | Communication-Efficient Learning of Deep Networks from D | 7 | other_adjacent | included | 4.30 | Hub paper: cited by 7 papers in this collection |
| `LiEtAl2020a` | Federated Optimization in Heterogeneous Networks | 6 | fl_heterogeneity | included | 4.30 | Hub paper: cited by 6 papers in this collection |
| `LiEtAl2019b` | Federated Learning: Challenges, Methods, and Future Dire | 6 | fl_heterogeneity | included | 3.60 | Hub paper: cited by 6 papers in this collection |
| `CaldasEtAl2018b` | LEAF: A Benchmark for Federated Settings | 4 | fl_heterogeneity | included | 3.30 | Hub paper: cited by 4 papers in this collection |
| `ZhaoEtAl2018` | Federated Learning with Non-IID Data | 4 | fl_heterogeneity | excluded | 3.30 | Hub excluded despite structural importance: E1: canonical non-IID FL weight-divergence study; statistical heterogeneity only, no alignment mechanism |
| `KairouzEtAl2020` | Advances and Open Problems in Federated Learning | 3 | fl_general | included | 4.30 | Hub paper: cited by 3 papers in this collection |

---

## Excluded Papers / 排除論文

> 424 papers. Every exclusion carries a specific logged reason — none dropped silently.
> 每一筆排除皆附具體理由，無任何靜默捨棄。

| Citation Key | Title | Year | Rel | Rec | Composite | Exclusion Reason / 排除原因 |
|---|---|---|---|---|---|---|
| `FengEtAl2022` | Semi-Supervised Federated Heterogeneous Transfer Learning | 2022 | 5 | 4 | 4.70 | E5: abstract missing; federated heterogeneous transfer across differing client feature spaces |
| `HuangEtAl2024b` | Riemannian Federated Learning via Averaging Gradient Stream | 2024 | 4 | 5 | 4.30 | E5: abstract missing; Riemannian federated learning via averaging gradient stream |
| `ZhangEtAl2024` | Nonconvex Federated Learning on Compact Smooth Submanifolds With H | 2024 | 4 | 5 | 4.30 | E5: abstract missing; federated optimization on compact smooth submanifolds under heterogeneity |
| `LiMa2022` | Federated Learning on Riemannian Manifolds | 2022 | 4 | 4 | 4.00 | E5: abstract missing; federated learning formulated on Riemannian manifolds |
| `RahmanEtAl2026` | Pattern Recognition Tasks with Personalized Federated Learning | 2026 | 3 | 5 | 3.60 | E1: generic personalized FL for pattern recognition, no compatibility mechanism |
| `LimEtAl2025` | NeuroFed-LightTCN: Federated Lightweight Temporal Convolutional Ne | 2025 | 3 | 5 | 3.60 | E1: federated seizure detection with lightweight TCN, no structural heterogeneity |
| `YasinEtAl2025` | Cognitively Inspired Federated Learning Framework for Interpretabl | 2025 | 3 | 5 | 3.60 | E1: personalized federated EEG depression prediction, interpretability not structural heterogeneity |
| `SunEtAl2024b` | Retraction-Free Decentralized Non-convex Optimization with Orthogo | 2024 | 3 | 5 | 3.60 | E5: abstract missing; decentralized orthogonality-constrained optimization, retraction-free |
| `HuangEtAl2024a` | Federated Learning on Riemannian Manifolds with Differential Priva | 2024 | 3 | 5 | 3.60 | E5: abstract missing; differentially private federated learning on Riemannian manifolds |
| `IsakssonEtAl2022` | Adaptive Expert Models for Personalization in Federated Learning | 2022 | 3 | 4 | 3.30 | E1: mixture-of-experts personalization for non-IID clients, no structural mismatch |
| `ZhaoEtAl2018` | Federated Learning with Non-IID Data | 2018 | 3 | 4 | 3.30 | E1: canonical non-IID FL weight-divergence study; statistical heterogeneity only, no alignment mechanism |
| `ZhuEtAl2021b` | Federated Learning on Non-IID Data: A Survey | 2021 | 3 | 3 | 3.00 | E1: non-IID FL survey covering horizontal and vertical settings; statistical focus |
| `LiEtAl2023b` | BRFL: A Blockchain-based Byzantine-Robust Federated Learning Model | 2023 | 2 | 5 | 2.90 | E1: blockchain Byzantine FL, no structural heterogeneity or alignment mechanism |
| `ShangEtAl2024` | Integrating Brain-Computer Interface and Neuromorphic Computing fo | 2024 | 2 | 5 | 2.90 | E1: BCI digital twin framework, device heterogeneity mentioned not mechanistically addressed |
| `AktarEtAl2025` | Balancing Interpretability and Performance in Motor Imagery EEG Cl | 2025 | 2 | 5 | 2.90 | I4: EEGNet vs FBCSP baseline comparison, supplies spatial-filtering baseline |
| `GorgolewskiEtAl2016` | The brain imaging data structure, a format for organizing and desc | 2016 | 2 | 5 | 2.90 | I4: BIDS neuroimaging data standard, foundational for cross-site harmonization |
| `YurdemEtAl2024` | Federated learning: Overview, strategies, applications, tools and  | 2024 | 2 | 5 | 2.90 | E1: broad FL overview survey, no representation-compatibility mechanism |
| `ChatoRegentova2023` | Survey of Transfer Learning Approaches in the Machine Learning of  | 2023 | 2 | 5 | 2.90 | E1: transfer learning survey for digital health sensing, background only |
| `SunMou2023` | Survey on the research direction of EEG-based signal processing | 2023 | 2 | 5 | 2.90 | E3: EEG processing survey covering channel selection, background only |
| `MadathilEtAl2025` | Revolutionizing healthcare data analytics with federated learning: | 2025 | 2 | 5 | 2.90 | E1: healthcare FL survey, mentions heterogeneity without structural alignment mechanism |
| `GuEtAl2023` | Beyond Supervised Learning for Pervasive Healthcare | 2023 | 2 | 5 | 2.90 | E1: beyond-supervised healthcare learning review, heterogeneity discussed generically |
| `LiuEtAl2024c` | Design and implementation of a scalable and high-throughput EEG ac | 2024 | 2 | 5 | 2.90 | I4: scalable FPGA EEG acquisition hardware, grounds device-level channel variability |
| `GanEtAl2025` | Mixture of Experts (MoE): A Big Data Perspective | 2025 | 2 | 5 | 2.90 | E1: mixture-of-experts review, modular routing but no client-representation alignment |
| `Mutlu2025` | Artificial Intelligence in Electroencephalography: A Comprehensive | 2025 | 2 | 5 | 2.90 | E3: broad AI-for-EEG survey, background context only |
| `LeeEtAl2025a` | A Comprehensive Review of Biosignal Foundation Models | 2025 | 2 | 5 | 2.90 | E3: biosignal foundation model survey, background on cross-dataset backbones |
| `RK2026` | Seizure detection using hierarchical temporal trend integration an | 2026 | 2 | 5 | 2.90 | E1: self-supervised seizure detection with shared backbone, no structural heterogeneity |
| `AbinayaDinakaran2026` | Adaptive multimodal learning for driver cognitive state monitoring | 2026 | 2 | 5 | 2.90 | E1: federated multimodal driver-state monitoring, personalization without geometric alignment |
| `ArulmuruganEtAl2026` | Federated learning-enabled privacy-preserving framework for seizur | 2026 | 2 | 5 | 2.90 | E1: federated EEG-ECG seizure forecasting, no structural or alignment mechanism |
| `KhanEtAl2025a` | An epilepsy prediction and management system based on federated le | 2025 | 2 | 5 | 2.90 | E1: federated epilepsy prediction with feature selection, no structural heterogeneity |
| `KhanEtAl2025b` | MultiEpilepsyNet: An EEG and MRI data based multimodal seizure det | 2025 | 2 | 5 | 2.90 | E1: federated multimodal seizure detection, modality fusion without geometric alignment |
| `AbijithEtAl2025` | Federated deep learning model for epilepsy seizure detection using | 2025 | 2 | 5 | 2.90 | E1: federated transformer seizure detection with encryption, no structural heterogeneity |
| `JabbarEtAl2025` | Mamba-fusion for privacy-preserving disease prediction. | 2025 | 2 | 5 | 2.90 | E1: hierarchical federated multimodal fusion, modality heterogeneity without geometric alignment |
| `GuptaEtAl2023` | Cross-Silo, Privacy-Preserving, and Lightweight Federated Multimod | 2023 | 2 | 5 | 2.90 | E1: federated multimodal depression identification, no structural heterogeneity mechanism |
| `SaemaldahrIlyas2023` | Patient-Specific Preictal Pattern-Aware Epileptic Seizure Predicti | 2023 | 2 | 5 | 2.90 | E1: patient-specific federated seizure prediction, personalization without representation alignment |
| `SunWu2023` | A Scalable and Transferable Federated Learning System for Classify | 2023 | 2 | 5 | 2.90 | E1: transferable federated healthcare sensor classification, distribution shift not structural mismatch |
| `ChaddadEtAl2023` | Electroencephalography Signal Processing: A Comprehensive Review a | 2023 | 2 | 5 | 2.90 | E3: EEG signal processing review, background on preprocessing and features |
| `LiuEtAl2024b` | CrowdTransfer: Enabling Crowd Knowledge Transfer in AIoT Community | 2024 | 2 | 5 | 2.90 | E1: crowd knowledge transfer in AIoT, transfer without geometric compatibility mechanism |
| `HallajiEtAl2024` | Decentralized Federated Learning: A Survey on Security and Privacy | 2024 | 2 | 5 | 2.90 | E1: decentralized FL security survey, aggregation topology but no alignment mechanism |
| `HaridharanEtAl2026` | Cognitive load gating system in motor imagery BCIs: a dual-task EE | 2026 | 2 | 5 | 2.90 | I4: motor imagery BCI with entropy-based reliability estimation, informs reliability weighting |
| `Sato2026` | Unveiling subject-specific causal latency in motor imagery: a phys | 2026 | 2 | 5 | 2.90 | I4: Riemannian tangent space fusion for interpretable MI BCI, single-site |
| `SongEtAl2026` | Riemannian Geometry for Noise-Robust Covariance Network Analysis o | 2026 | 2 | 5 | 2.90 | E3: Riemannian covariance analysis of schizophrenia EEG, clinical not federated |
| `DorterlerEtAl2026` | A dynamic subject-invariant fragment mixing strategy to suppress s | 2026 | 2 | 5 | 2.90 | I4: channel-reweighting EEG model for imagined speech, subject-variability suppression baseline |
| `WangEtAl2026a` | A Band-Aware Riemannian Network with Domain Adaptation for Motor I | 2026 | 2 | 5 | 2.90 | I4: band-aware Riemannian network with domain adaptation for MI decoding |
| `ZhaoEtAl2026` | RMETNet: A cross-subject motor imagery EEG signal classification m | 2026 | 2 | 5 | 2.90 | I4: cross-subject MI model fusing Riemannian geometry features, no federation |
| `CaoEtAl2026a` | Geo-Mamba: Geometry-informed state-space learning of functional br | 2026 | 2 | 5 | 2.90 | I3: Riemannian-manifold state-space model for SPD functional connectivity, geometry-aware architecture |
| `EyvazpourEtAl2025` | A general model based on Riemannian manifold for stable decoding m | 2025 | 2 | 5 | 2.90 | I3: Riemannian covariance projection enabling cross-session transfer for ECoG decoding |
| `CuevaEtAlnd` | Quantifying Inter- and Intra-Subject Variability of Sensorimotor D | n.d. | 2 | 5 | 2.90 | E3: MI-BCI variability quantification, no federation or alignment mechanism |
| `MuksimovaEtAl2026` | Unified Temporal-Spectral-Spatial Modeling for Robust and Generali | 2026 | 2 | 5 | 2.90 | E3: MI decoding architecture, no federation or channel heterogeneity |
| `GangoluKadambari2026` | LEGEND: Lorentzian electro-modal graph encoder for neural decoding | 2026 | 2 | 5 | 2.90 | E3: hyperbolic tri-modal SCI decoding, no federation or montage alignment |
| `UengsawapakEtAlnd` | EEG-based dataset explicitly targets the transitions between sitti | n.d. | 2 | 5 | 2.90 | I4: sit-to-stand EEG dataset benchmarked with EEGNet baseline |
| `MargaretEtAl2026` | On the prediction models for brain signal-based emotion recognitio | 2026 | 2 | 5 | 2.90 | E3: emotion recognition subject-independent gap, EEGNet used as baseline |
| `XuYu2026a` | Entropy-Based Dual-Teacher Distillation for Efficient Motor Imager | 2026 | 2 | 5 | 2.90 | I3: distillation for MI EEG, teacher-student but no structural heterogeneity |
| `WangEtAl2026b` | A Lightweight Dual-Attention Neural Network for Robust and Efficie | 2026 | 2 | 5 | 2.90 | I4: EEGNet backbone extension, cross-dataset scenario baseline |
| `XuYu2026b` | Maximizing Single-Feature Separability for Improving Transfer Lear | 2026 | 2 | 5 | 2.90 | I4: transfer-learning regularization for MI EEG within dataset |
| `SalfiEtAl2026` | The Potential of Ensemble-Based Automated Sleep Staging on Single- | 2026 | 2 | 5 | 2.90 | I4: wearable single-channel sleep staging vs PSG; hardware montage mismatch |
| `KorkmazTepe2025` | EEG-based motor execution classification of upper and lower extrem | 2025 | 2 | 5 | 2.90 | I4: CSP baseline for motor execution classification |
| `MishraEtAl2025` | Msst-eegnet: multi-scale spatio-temporal feature extraction using  | 2025 | 2 | 5 | 2.90 | I4: EEGNet-derived multi-scale MI backbone variant |
| `WeiLiu2024` | Trustworthy Distributed AI Systems: Robustness, Privacy, and Gover | 2024 | 2 | 5 | 2.90 | E2: distributed AI robustness/privacy survey, no abstract, no alignment mechanism |
| `ZhangEtAl2025e` | Robust Federated Learning With Contrastive Learning and Meta-Learn | 2025 | 2 | 5 | 2.90 | E1: robust FL via contrastive/meta-learning, non-IID only |
| `BussolanEtAl2025` | Personalized Mental State Evaluation in Human-Robot Interaction us | 2025 | 2 | 5 | 2.90 | E1: federated multimodal stress monitoring, personalization only, no structural mismatch |
| `LiEtAl2024` | PL-DCP: A Pairwise Learning framework with Domain and Class Protot | 2024 | 2 | 5 | 2.90 | I3: domain and class prototype pairwise learning for EEG emotion transfer |
| `ZhouEtAl2026` | MSBraM: A Multi-scale Self-supervised Brain Foundation Model for H | 2026 | 2 | 5 | 2.90 | I4: EEG foundation model pretraining, no federation or channel-count mismatch |
| `OtsukaEtAl2025` | Delayed Momentum Aggregation: Communication-efficient Byzantine-ro | 2025 | 2 | 5 | 2.90 | E1: Byzantine-robust momentum aggregation, partial participation, no structural heterogeneity |
| `XiaEtAl2025` | Beyond Trade-offs: A Unified Framework for Privacy, Robustness, an | 2025 | 2 | 5 | 2.90 | E1: DP plus robust aggregation with JL compression, no client structure mismatch |
| `BenjaminEtAl2024` | FedSECA: Sign Election and Coordinate-wise Aggregation of Gradient | 2024 | 2 | 5 | 2.90 | E1: sign-election coordinate-wise robust aggregator, non-IID only |
| `ZhangEtAl2025d` | Rethinking Byzantine Robustness in Federated Recommendation from S | 2025 | 2 | 5 | 2.90 | E1: federated recommendation sparse aggregation robustness, off-domain |
| `LanEtAl2025` | One-Bit Model Aggregation for Differentially Private and Byzantine | 2025 | 2 | 5 | 2.90 | E1: one-bit personalized FL aggregation, statistical heterogeneity only |
| `DasSen2026` | Dynamic Meta-Layer Aggregation for Byzantine-Robust Federated Lear | 2026 | 2 | 5 | 2.90 | E1: meta-learned adaptive aggregation against poisoning, no structural mismatch |
| `KritharakisEtAl2025` | FedGreed: A Byzantine-Robust Loss-Based Aggregation Method for Fed | 2025 | 2 | 5 | 2.90 | I2: loss-based greedy client selection aggregation, reliability-weighting comparator |
| `XiaoEtAl2026` | Divergence-Based Adaptive Aggregation for Byzantine Robust Federat | 2026 | 2 | 5 | 2.90 | I2: divergence-based adaptive aggregation calibrating client drift under heterogeneity |
| `FangEtAl2025` | Do We Really Need to Design New Byzantine-robust Aggregation Rules | 2025 | 2 | 5 | 2.90 | I2: comparative analysis of Byzantine-robust aggregation rules, RQ3 background |
| `WangEtAl2026c` | Enhanced Byzantine-Robust Federated Learning Via Truncated-Quadrat | 2026 | 2 | 5 | 2.90 | E1: truncated-quadratic robust aggregator under data heterogeneity only |
| `BoroujeniEtAl2024` | Personalized Federated Learning of Probabilistic Models: A PAC-Bay | 2024 | 2 | 5 | 2.90 | E1: PAC-Bayesian personalized FL, no representation-compatibility mechanism |
| `YuEtAl2024` | Understanding the Statistical Accuracy-Communication Trade-off in  | 2024 | 2 | 5 | 2.90 | E1: minimax theory of personalization-communication trade-off, statistical only |
| `PalEtAl2024` | Federated Learning with Uncertainty and Personalization via Effici | 2024 | 2 | 5 | 2.90 | E1: Bayesian second-order personalized FL, no representation compatibility mechanism |
| `ChenEtAl2024c` | Personalized Additive Modeling for Multi-level Federated Learning | 2024 | 2 | 5 | 2.90 | E1: multi-level additive personalization for non-IID clients only |
| `WangEtAl2024b` | Towards Personalized Federated Learning via Comprehensive Knowledg | 2024 | 2 | 5 | 2.90 | E1: personalized FL distillation against forgetting, non-IID only |
| `HuEtAl2025a` | A Novel Algorithm for Personalized Federated Learning: Knowledge D | 2025 | 2 | 5 | 2.90 | E1: personalized distillation for non-IID clients, no structural mismatch |
| `GholamiEtAl2026` | FedSIR: Spectral Client Identification and Relabeling for Federate | 2026 | 2 | 5 | 2.90 | I3: spectral consistency of client feature subspaces used for noisy-client identification |
| `XuEtAl2025b` | SFedKD: Sequential Federated Learning with Discrepancy-Aware Multi | 2025 | 2 | 5 | 2.90 | E1: sequential FL multi-teacher distillation against forgetting, non-IID only |
| `Ma2025` | Tackling Data Heterogeneity in Federated Learning through Knowledg | 2025 | 2 | 5 | 2.90 | E1: distillation with inequitable aggregation for label/quantity skew |
| `WangEtAl2024a` | FedCCRL: Federated Domain Generalization with Cross-Client Represe | 2024 | 2 | 5 | 2.90 | I3: cross-client representation learning for federated domain generalization |
| `LiuEtAl2024d` | Personalized Federated Learning for Spatio-Temporal Forecasting: A | 2024 | 2 | 5 | 2.90 | E1: personalized spatio-temporal FL contrastive alignment, statistical heterogeneity |
| `GoksuPugeault2025` | FedQuad: Federated Stochastic Quadruplet Learning to Mitigate Data | 2025 | 2 | 5 | 2.90 | E1: quadruplet loss shaping client representations under statistical heterogeneity |
| `NemethEtAl2025` | FedDiverse: Tackling Data Heterogeneity in Federated Learning with | 2025 | 2 | 5 | 2.90 | E1: diversity-driven client selection characterizing statistical data heterogeneity |
| `YashwanthEtAl2026` | Federated Learning by Utility-Constrained Stochastic Aggregation f | 2026 | 2 | 5 | 2.90 | I2: utility-constrained stochastic aggregation under client heterogeneity, RQ3 comparator |
| `AliEtAl2024` | Comparative Evaluation of Clustered Federated Learning Methods | 2024 | 2 | 5 | 2.90 | E1: comparative evaluation of clustered FL under non-IID distributions |
| `DaiEtAl2024` | Buffer-based Gradient Projection for Continual Federated Learning | 2024 | 2 | 5 | 2.90 | I3: gradient projection subspace constraint for continual federated learning |
| `Arafat2025` | Semantic-Constrained Federated Aggregation: Convergence Theory and | 2025 | 2 | 5 | 2.90 | I2: constraint-based federated aggregation with convergence theory, RQ3 background |
| `GuEtAl2024` | Towards Privacy-Guaranteed Label Unlearning in Vertical Federated  | 2024 | 2 | 5 | 2.90 | I3: representation-level manifold mixup for label unlearning in vertical FL |
| `LaskurainEtAl2025` | Privacy-Preserving Feature Valuation in Vertical Federated Learnin | 2025 | 2 | 5 | 2.90 | I2: feature valuation across vertical FL parties, contribution weighting relevance |
| `ZhangEtAl2026d` | Novel Product Manifold Modeling and Orthogonality-Constrained Neur | 2026 | 2 | 5 | 2.90 | I3: Stiefel-constrained neural solver for inverse eigenvalue problems; optimization only |
| `PrehnJung2026` | Physics-constrained neural networks for surrogate modeling of loss | 2026 | 2 | 5 | 2.90 | I3: hard Stiefel projection via differentiable symmetric orthogonalization in physics surrogate |
| `HyEtAl2024` | Learning to Solve Multiresolution Matrix Factorization by Manifold | 2024 | 2 | 5 | 2.90 | I3: Stiefel manifold optimization for multiresolution matrix factorization; distant application |
| `CheemaSugiyama2024` | StiefelGen: A Simple, Model Agnostic Approach for Time Series Data | 2024 | 2 | 5 | 2.90 | I3: Stiefel-manifold time-series augmentation; geometry used for augmentation not alignment |
| `Iiduka2026` | Muon Converges under Heavy-Tailed Noise: Nonconvex Hölder-Smooth E | 2026 | 2 | 5 | 2.90 | I3: Muon convergence analysis under heavy-tailed noise; Stiefel-projected updates theory |
| `SunEtAl2024a` | Local Linear Convergence of Infeasible Optimization with Orthogona | 2024 | 2 | 5 | 2.90 | I3: linear convergence of retraction-free orthogonality-constrained optimization; theory only |
| `JoundiEtAl2025` | Stochastic Orthogonal Regularization for deep projective priors | 2025 | 2 | 5 | 2.90 | I3: stochastic orthogonal regularization for learned projection operators in inverse problems |
| `ChenEtAl2026` | Decoupled Orthogonal Dynamics: Regularization for Deep Network Opt | 2026 | 2 | 5 | 2.90 | I3: decoupled radial-tangential orthogonal dynamics regularizer for deep optimizers |
| `KarkehabadiEtAl2026` | SaliencyDecor: Enhancing Neural Network Interpretability through F | 2026 | 2 | 5 | 2.90 | I3: feature decorrelation reshapes representation geometry for saliency interpretability |
| `HanEtAl2025` | Efficient Optimization with Orthogonality Constraint: a Randomized | 2025 | 2 | 5 | 2.90 | E5: abstract missing; randomized Riemannian submanifold orthogonality optimization method |
| `ZhuEtAl2026` | Primal-Dual Methods for Nonsmooth Nonconvex Optimization with Orth | 2026 | 2 | 5 | 2.90 | E5: abstract missing; primal-dual nonsmooth optimization under orthogonality constraints |
| `Yuan2024` | ADMM for Nonsmooth Composite Optimization under Orthogonality Cons | 2024 | 2 | 5 | 2.90 | E5: abstract missing; ADMM for orthogonality-constrained composite optimization |
| `TabealhojehEtAl2024` | FORML: A Riemannian Hessian-free Method for Meta-learning on Stief | 2024 | 2 | 5 | 2.90 | E5: abstract missing; Hessian-free meta-learning on Stiefel manifolds |
| `GoEtAl2024` | FingerNet: EEG Decoding of A Fine Motor Imagery with Finger-tappin | 2024 | 2 | 5 | 2.90 | E3: fine finger-tapping MI decoding network; single-dataset, no federation or heterogeneity |
| `KimEtAl2025` | Meta-cognitive Multi-scale Hierarchical Reasoning for Motor Imager | 2025 | 2 | 5 | 2.90 | E3: hierarchical meta-cognitive MI decoding with reliability estimation; single-site, no federation |
| `SiinoEtAl2025` | Investigating the Impact of Rational Dilated Wavelet Transform on  | 2025 | 2 | 5 | 2.90 | I4: paired RDWT evaluation across EEGNet-family backbones on MOABB-style benchmarks |
| `MehtaEtAl2024` | Can EEG resting state data benefit data-driven approaches for moto | 2024 | 2 | 5 | 2.90 | I4: EEGNet plus connectivity features for user-generalized MI decoding |
| `RajpuraEtAl2024` | Quantifying Spatial Domain Explanations in BCI using Earth Mover's | 2024 | 2 | 5 | 2.90 | I4: spatial-domain explanation metric comparing Riemannian and deep MI models |
| `RoyEtAl2025` | Covariance Density Neural Networks | 2025 | 2 | 5 | 2.90 | I3: covariance density matrix as graph shift operator; covariance-geometry representation learning |
| `LinSun2026` | PRISM: A Geometric Risk Bound that Decomposes Drift into Scale, Sh | 2026 | 2 | 5 | 2.90 | I3: geometric risk bound decomposing representational drift into scale and shape |
| `AminifarEtAl2024` | Privacy-Preserving Edge Federated Learning for Intelligent Mobile- | 2024 | 2 | 5 | 2.90 | E1: privacy-preserving edge FL for mobile health; no structural heterogeneity mechanism |
| `ChenEtAl2024a` | Alignment-Based Adversarial Training (ABAT) for Improving the Robu | 2024 | 2 | 5 | 2.90 | I4: alignment-based adversarial training for EEG BCIs; EEG data-alignment mechanism |
| `HasannasabEtAl2019` | Parseval Proximal Neural Networks | 2019 | 3 | 2 | 2.70 | I3: tight-frame orthogonality constraints in proximal neural network layers |
| `GuoEtAl2019` | Adaptive Transform Domain Image Super-resolution Via Orthogonally  | 2019 | 3 | 2 | 2.70 | I3: orthogonal regularization of deep transform-domain networks, super-resolution application |
| `ChenEtAl2019` | FedHealth: A Federated Transfer Learning Framework for Wearable He | 2019 | 3 | 2 | 2.70 | I3: federated transfer learning with personalization layers for wearable devices |
| `NguyenEtAl2019` | A neural network based on SPD manifold learning for skeleton-based | 2019 | 3 | 2 | 2.70 | I3: Stiefel-manifold SPD layer for gesture recognition; geometric constraint precedent |
| `SuteuGuo2019` | Regularizing Deep Multi-Task Networks using Orthogonal Gradients | 2019 | 3 | 2 | 2.70 | I3: orthogonal gradients decouple shared multi-task representations; shared-space interference mechanism |
| `JiaEtAl2019` | Orthogonal Deep Neural Networks | 2019 | 3 | 2 | 2.70 | I3: orthogonal deep nets with isometry-based generalization bounds; theory for orthogonal layers |
| `GuhaEtAl2019` | One-Shot Federated Learning | 2019 | 3 | 2 | 2.70 | I2: one-shot federated learning via ensemble knowledge aggregation; alternative aggregation rule |
| `SahuEtAl2018` | On the Convergence of Federated Optimization in Heterogeneous Netw | 2018 | 3 | 2 | 2.70 | E5: abstract missing; convergence analysis of federated optimization under heterogeneity |
| `CaldasEtAl2018a` | Expanding the Reach of Federated Learning by Reducing Client Resou | 2018 | 3 | 2 | 2.70 | I2: federated dropout trains clients on smaller submodels; architectural-capacity heterogeneity |
| `TsaiEtAl2018` | Learning Factorized Multimodal Representations | 2018 | 3 | 2 | 2.70 | I3: factorized multimodal representations robust to missing modalities; input-dimension mismatch analogue |
| `BashivanEtAl2015` | Learning Representations from EEG with Deep Recurrent-Convolutiona | 2015 | 3 | 2 | 2.70 | I4: topology-preserving EEG image representation invariant to inter-subject differences; montage-aware encoding |
| `JiangEtAl2019` | Improving Federated Learning Personalization via Model Agnostic Me | 2019 | 3 | 2 | 2.70 | I3: MAML-style personalization of federated global model; adaptation not representation alignment |
| `ApicellaEtAl2022` | Toward cross-subject and cross-session generalization in EEG-based | 2022 | 2 | 4 | 2.60 | E3: emotion recognition generalization review, no federated or structural heterogeneity |
| `EkEtAl2022` | Federated Self-Supervised Learning in Heterogeneous Settings: Limi | 2022 | 2 | 4 | 2.60 | E1: federated self-supervised HAR baseline under non-IID, no alignment |
| `Rasti-MeymandiEtAl2022` | Graph Federated Learning for CIoT Devices in Smart Home Applicatio | 2022 | 2 | 4 | 2.60 | E1: graph-filter aggregation for smart-home IoT, statistical/system heterogeneity only |
| `AbdellatifEtAl2022` | Communication-efficient hierarchical federated learning for IoT he | 2022 | 2 | 4 | 2.60 | E1: hierarchical FL for IoT imbalanced data, statistical heterogeneity only |
| `MercierEtAl2022` | Advances in human intracranial electroencephalography research, gu | 2022 | 2 | 4 | 2.60 | E3: intracranial EEG practices with individually tailored electrode sampling, not federated |
| `NandiXhafa2022` | A federated learning method for real-time emotion state classifica | 2022 | 2 | 4 | 2.60 | E1: federated multimodal emotion streaming, no channel or architecture heterogeneity |
| `BaghersalimiEtAl2022` | Personalized Real-Time Federated Learning for Epileptic Seizure De | 2022 | 2 | 4 | 2.60 | E1: personalized federated seizure detection on wearables, no alignment mechanism |
| `HuEtAl2022` | Membership Inference Attacks on Machine Learning: A Survey | 2022 | 2 | 4 | 2.60 | E1: membership inference attack survey, privacy not representation alignment |
| `RiegerEtAl2022` | DeepSight: Mitigating Backdoor Attacks in Federated Learning Throu | 2022 | 2 | 4 | 2.60 | E1: backdoor defense via model inspection, aggregation filtering not alignment |
| `WenEtAl2022` | A survey on federated learning: challenges and applications | 2022 | 2 | 4 | 2.60 | E1: generic FL challenges survey, no structural heterogeneity mechanism |
| `LiuEtAl2022b` | Threats, attacks and defenses to federated learning: issues, taxon | 2022 | 2 | 4 | 2.60 | E1: FL attack and defense taxonomy, security not structural heterogeneity |
| `JoshiEtAl2022` | Federated Learning for Healthcare Domain - Pipeline, Applications  | 2022 | 2 | 4 | 2.60 | E1: healthcare FL pipeline survey, no representation-compatibility mechanism |
| `KottantharayilEtAlnd` | Single-Channel EEG-Based Epileptic Seizure Prediction Using Common | n.d. | 2 | 4 | 2.60 | I4: CSP-based channel selection for single-channel seizure prediction |
| `PulverEtAl2023` | EEG-based Cognitive Load Classification using Feature Masked Autoe | 2023 | 2 | 4 | 2.60 | I4: masked autoencoding transfer between EEG emotion and cognitive load |
| `XueqiEtAl2022` | Node-wise Domain Adaptation Based on Transferable Attention for Re | 2022 | 2 | 4 | 2.60 | I3: node-wise transferable attention domain adaptation over EEG channel graph |
| `DemirEtAl2022` | EEG-NeXt: A Modernized ConvNet for The Classification of Cognitive | 2022 | 2 | 4 | 2.60 | I3: Euclidean alignment of EEG trials across subjects before ConvNeXt transfer |
| `TaoEtAl2023` | Byzantine-Robust Clustered Federated Learning | 2023 | 2 | 4 | 2.60 | E1: clustered Byzantine FL, distribution clusters not structural heterogeneity |
| `BaoEtAl2022` | BOBA: Byzantine-Robust Federated Learning with Label Skewness | 2022 | 2 | 4 | 2.60 | E1: robust aggregation under label skewness, statistical heterogeneity only |
| `ZhangEtAl2022b` | Personalized Federated Learning via Variational Bayesian Inference | 2022 | 2 | 4 | 2.60 | E1: variational Bayesian personalized FL, statistical heterogeneity only |
| `DingEtAl2022` | Federated Learning Challenges and Opportunities: An Outlook | 2022 | 2 | 4 | 2.60 | E2: outlook paper on FL directions, no empirical or formal contribution |
| `WuEtAl2023b` | Personalized Federated Learning under Mixture of Distributions | 2023 | 2 | 4 | 2.60 | E1: Gaussian mixture personalized FL under covariate shift, statistical |
| `ToghaniEtAl2022` | PersA-FL: Personalized Asynchronous Federated Learning | 2022 | 2 | 4 | 2.60 | E1: asynchronous personalized FL optimization, no structural heterogeneity |
| `BergouEtAl2022` | Personalized Federated Learning with Communication Compression | 2022 | 2 | 4 | 2.60 | E1: personalized FL with compression on heterogeneous devices, compute heterogeneity |
| `JeongKountouris2023` | Personalized Decentralized Federated Learning with Knowledge Disti | 2023 | 2 | 4 | 2.60 | E1: decentralized personalized FL distillation, statistical similarity only |
| `ZhouEtAl2022b` | Handling Data Heterogeneity in Federated Learning via Knowledge Di | 2022 | 2 | 4 | 2.60 | E1: global-local knowledge fusion mitigating client drift, statistical heterogeneity |
| `NguyenEtAl2022` | Label driven Knowledge Distillation for Federated Learning with no | 2022 | 2 | 4 | 2.60 | E1: label-driven distillation in hierarchical FL for non-IID IoT |
| `KimEtAl2023` | FedFN: Feature Normalization for Alleviating Data Heterogeneity Pr | 2023 | 2 | 4 | 2.60 | E1: feature normalization fixing representation degradation under non-IID FL |
| `KumarEtAl2022` | Towards More Efficient Data Valuation in Healthcare Federated Lear | 2022 | 2 | 4 | 2.60 | I2: Shapley-based client contribution valuation informing reliability weighting |
| `GuptaEtAl2022` | FL Games: A Federated Learning Framework for Distribution Shifts | 2022 | 2 | 4 | 2.60 | E1: game-theoretic invariant feature learning under client distribution shift |
| `LiEtAl2023c` | FedCompass: Efficient Cross-Silo Federated Learning on Heterogeneo | 2023 | 2 | 4 | 2.60 | E1: compute-heterogeneity-aware scheduler for cross-silo FL, budget heterogeneity |
| `SiomosPasserat-Palmbach2023` | Contribution Evaluation in Federated Learning: Examining Current A | 2023 | 2 | 4 | 2.60 | I2: review of client contribution evaluation methods, informs reliability weighting |
| `StripelisEtAl2022` | Towards Sparsified Federated Neuroimaging Models via Weight Prunin | 2022 | 2 | 4 | 2.60 | I2: federated neuroimaging with weight pruning, model-size heterogeneity across clients |
| `FanEtAl2022` | Fair and efficient contribution valuation for vertical federated l | 2022 | 2 | 4 | 2.60 | I2: Shapley contribution valuation across vertical FL feature owners |
| `RanbadugeDing2022` | Differentially Private Vertical Federated Learning | 2022 | 2 | 4 | 2.60 | I2: differentially private vertical FL over vertically partitioned organizational data |
| `LiuEtAl2023b` | Symplectic Structure-Aware Hamiltonian (Graph) Embeddings | 2023 | 2 | 4 | 2.60 | I3: symplectic Stiefel Riemannian optimization inside Hamiltonian graph neural networks |
| `JeffaresEtAl2023` | TANGOS: Regularizing Tabular Neural Networks through Gradient Orth | 2023 | 2 | 4 | 2.60 | I3: gradient orthogonalization regularizer for tabular nets; latent-unit specialization mechanism |
| `SongEtAl2012` | Feature Selection via Dependence Maximization | 2012 | 2 | 4 | 2.60 | I3: HSIC dependence maximization underpinning CKA alignment criterion; foundational anchor |
| `BonawitzEtAl2016` | Practical Secure Aggregation for Federated Learning on User-Held D | 2016 | 2 | 4 | 2.60 | I2: secure aggregation protocol for federated updates; server-side aggregation background |
| `QiEtAl2023` | FedSampling: A Better Sampling Strategy for Federated Learning | 2023 | 2 | 4 | 2.60 | E1: data-uniform client sampling strategy; data-size heterogeneity, no alignment mechanism |
| `AntunesEtAl2022` | Federated Learning for Healthcare: Systematic Review and Architect | 2022 | 2 | 4 | 2.60 | E1: healthcare FL systematic review and architecture; no structural-heterogeneity mechanism |
| `BarachantCongedo2014` | A Plug&Play P300 BCI Using Information Geometry | 2014 | 3 | 1 | 2.40 | I4: Riemannian information-geometry P300 classifier generalizing across sessions and subjects |
| `BarachantEtAl2013` | Classification of covariance matrices using a Riemannian-based ker | 2013 | 3 | 1 | 2.40 | I4: Riemannian covariance-matrix kernel for BCI; foundational geometric EEG baseline |
| `OzayOkatani2016` | Optimization on Submanifolds of Convolution Kernels in CNNs | 2016 | 3 | 1 | 2.40 | I3: geometric optimization of CNN kernels on submanifolds including sphere and Stiefel |
| `GuJin2012` | Heterogeneous classifier ensembles for EEG-based motor imaginary d | 2012 | 3 | 1 | 2.40 | E5: abstract missing; heterogeneous classifier ensembles for motor imagery EEG |
| `PresottoEtAl2021` | Personalized Semi-Supervised Federated Learning for Human Activity | 2021 | 2 | 3 | 2.30 | E1: semi-supervised federated HAR, label scarcity not structural mismatch |
| `SaeedEtAl2020a` | Federated Self-Supervised Learning of Multi-Sensor Representations | 2020 | 2 | 3 | 2.30 | E1: federated self-supervised multi-sensor representations, no structural alignment mechanism |
| `PillutlaEtAl2021` | Federated Learning with Superquantile Aggregation for Heterogeneou | 2021 | 2 | 3 | 2.30 | E1: superquantile aggregation for statistical heterogeneity only, informs RQ3 weakly |
| `JacquierEtAl2020` | Non-Intrusive Reduced-Order Modeling Using Uncertainty-Aware Deep  | 2020 | 2 | 3 | 2.30 | E1: POD reduced-order flood modeling, orthogonal decomposition but no FL |
| `LuchnikovEtAl2020` | QGOpt: Riemannian optimization for quantum technologies | 2020 | 2 | 3 | 2.30 | I3: Riemannian optimization toolbox for quantum tasks, generic manifold machinery |
| `SchneiderEtAl2020` | Q-EEGNet: an Energy-Efficient 8-bit Quantized Parallel EEGNet Impl | 2020 | 2 | 3 | 2.30 | I4: quantized EEGNet edge implementation, backbone efficiency grounding only |
| `YeEtAl2020` | EdgeFed: Optimized Federated Learning Based on Edge Computing | 2020 | 2 | 3 | 2.30 | E1: edge-offloaded FedAvg splitting computation, compute-budget heterogeneity only |
| `RahmanEtAl2021` | Challenges, Applications and Design Aspects of Federated Learning: | 2021 | 2 | 3 | 2.30 | E1: generic FL challenges survey, no structural heterogeneity mechanism |
| `JeongEtAl2020` | Multimodal signal dataset for 11 intuitive movement tasks from sin | 2020 | 2 | 3 | 2.30 | I4: multimodal BCI dataset for movement tasks, supplies evaluation population |
| `BouacidaMohapatra2021` | Vulnerabilities in Federated Learning | 2021 | 2 | 3 | 2.30 | E1: FL vulnerabilities survey, security not structural heterogeneity |
| `QiEtAl2021` | Federated reinforcement learning: techniques, applications, and op | 2021 | 2 | 3 | 2.30 | E1: federated reinforcement learning survey, no representation-compatibility mechanism |
| `PfitznerEtAl2021` | Federated Learning in a Medical Context: A Systematic Literature R | 2021 | 2 | 3 | 2.30 | E1: medical FL systematic review, no structural heterogeneity mechanism |
| `SongEtAl2021` | Common Spatial Generative Adversarial Networks based EEG Data Augm | 2021 | 2 | 3 | 2.30 | I4: common-spatial GAN augmentation for cross-subject BCI |
| `PengEtAl2020` | Byzantine-Robust Variance-Reduced Federated Learning over Distribu | 2020 | 2 | 3 | 2.30 | E1: variance-reduced Byzantine-robust FL over non-IID data |
| `HeEtAl2021` | FedCV: A Federated Learning Framework for Diverse Computer Vision  | 2021 | 2 | 3 | 2.30 | I2: federated CV benchmark across diverse tasks and model architectures |
| `SturlusonEtAl2021` | FedRAD: Federated Robust Adaptive Distillation | 2021 | 2 | 3 | 2.30 | I3: robust adaptive distillation aggregation under non-IID clients |
| `LeeEtAl2021` | Preservation of the Global Knowledge by Not-True Distillation in F | 2021 | 2 | 3 | 2.30 | E1: not-true distillation against forgetting under data heterogeneity |
| `LeeEtAl2020` | Edge Bias in Federated Learning and its Solution by Buffered Knowl | 2020 | 2 | 3 | 2.30 | I3: buffered distillation mitigating edge bias among heterogeneous teacher models |
| `RiegerEtAl2020` | Client Adaptation improves Federated Learning with Simulated Non-I | 2020 | 2 | 3 | 2.30 | I3: client-specific conditioning layers adapting shared model, personalization split |
| `SunEtAl2021` | Defending against Reconstruction Attack in Vertical Federated Lear | 2021 | 2 | 3 | 2.30 | I2: adversarial defense against input reconstruction in vertical FL |
| `LiuEtAl2020` | Asymmetrical Vertical Federated Learning | 2020 | 2 | 3 | 2.30 | I2: asymmetrical vertical FL protecting sample IDs during alignment |
| `ToninEtAl2021` | Unsupervised Energy-based Out-of-distribution Detection using Stie | 2021 | 2 | 3 | 2.30 | I3: Stiefel-restricted kernel machine for OOD detection; peripheral application |
| `HuangGao2020` | Gradient Descent Ascent for Minimax Problems on Riemannian Manifol | 2020 | 2 | 3 | 2.30 | I3: Riemannian minimax gradient descent ascent theory; background optimization machinery |
| `YangEtAl2020b` | Learning Low-rank Deep Neural Networks via Singular Vector Orthogo | 2020 | 2 | 3 | 2.30 | I3: singular-vector orthogonality regularization for low-rank DNN compression |
| `ZhangEtAl2020d` | Self-Orthogonality Module: A Network Architecture Plug-in for Lear | 2020 | 2 | 3 | 2.30 | I3: self-orthogonality plug-in module ablating orthogonality regularization gains in CNNs |
| `ChoiEtAl2020` | Role of Orthogonality Constraints in Improving Properties of Deep  | 2020 | 2 | 3 | 2.30 | I3: orthogonality constraints reduce feature redundancy in image classification networks |
| `LarrazabalEtAl2021` | Orthogonal Ensemble Networks for Biomedical Image Segmentation | 2021 | 2 | 3 | 2.30 | I3: orthogonality constraints enforce diversity across ensemble members' representations |
| `LeimkuhlerEtAl2020` | Constraint-Based Regularization of Neural Networks | 2020 | 2 | 3 | 2.30 | I3: constraint-based training preserving weight orthogonality within Langevin framework |
| `BriaEtAl2021` | Sinc-based convolutional neural networks for EEG-BCI-based motor i | 2021 | 2 | 3 | 2.30 | I4: Sinc-based compact CNN for MI-BCI; lightweight EEGNet-family backbone baseline |
| `HerscheEtAl2020` | Binarization Methods for Motor-Imagery Brain-Computer Interface Cl | 2020 | 2 | 3 | 2.30 | E3: binarized MI-BCI classifiers for constrained devices; compute-budget not structural heterogeneity |
| `ParkEtAl2021` | Communication-efficient and distributed learning over wireless net | 2021 | 2 | 3 | 2.30 | E1: wireless distributed learning survey; communication efficiency, no structural alignment mechanism |
| `DissanayakeEtAl2021` | Geometric Deep Learning for Subject Independent Epileptic Seizure  | 2021 | 2 | 3 | 2.30 | E3: Riemannian geometric deep learning for subject-independent seizure prediction; not federated |
| `SupratakGuo2020` | TinySleepNet: An Efficient Deep Learning Model for Sleep Stage Sco | 2020 | 2 | 3 | 2.30 | I4: single-channel sleep staging model; minimal-montage EEG backbone reference point |
| `ZhangEtAl2020b` | Epilepsy Seizure Prediction on EEG Using Common Spatial Pattern an | 2020 | 2 | 3 | 2.30 | I4: CSP spatial filtering plus CNN for seizure prediction; CSP baseline grounding |
| `AltschulerEtAl2021` | Averaging on the Bures-Wasserstein manifold: dimension-free conver | 2021 | 2 | 3 | 2.30 | I3: Bures-Wasserstein barycenter averaging; manifold aggregation analogue for covariance-space models |
| `HanzelyEtAl2021` | Personalized Federated Learning: A Unified Framework and Universal | 2021 | 2 | 3 | 2.30 | E1: unified optimization theory for personalized FL; no representation-compatibility mechanism |
| `AngelouEtAl2020` | Asymmetric Private Set Intersection with Applications to Contact T | 2020 | 2 | 3 | 2.30 | I3: private set intersection enabling vertical federated learning entity alignment |
| `HanzelyEtAl2020` | Lower Bounds and Optimal Algorithms for Personalized Federated Lea | 2020 | 2 | 3 | 2.30 | E1: lower bounds for personalized FL optimization; theory without alignment mechanism |
| `LvEtAl2020` | Advanced Machine-Learning Methods for Brain-Computer Interfacing | 2020 | 2 | 3 | 2.30 | I4: improved CSP plus transfer learning for BCI classification; spatial-filter baseline |
| `MansourEtAl2020` | Three Approaches for Personalization with Applications to Federate | 2020 | 2 | 3 | 2.30 | E1: learning-theoretic personalization via clustering and interpolation; no representation-geometry mechanism |
| `ZhangEtAl2020a` | Application of Transfer Learning in EEG Decoding Based on Brain-Co | 2020 | 2 | 3 | 2.30 | I4: review of transfer learning in EEG decoding; background on distribution alignment |
| `SidharthEtAl2023` | Emotion Detection from EEG using Transfer Learning | 2023 | 1 | 5 | 2.20 | E3: EEG emotion classification via ResNet transfer, no distributed dimension |
| `LiuEtAl2024a` | BadSampler: Harnessing the Power of Catastrophic Forgetting to Poi | 2024 | 1 | 5 | 2.20 | E1: poisoning attack on Byzantine-robust FL, no representation alignment |
| `WijethilakeEtAl2025` | FedCLF -- Towards Efficient Participant Selection for Federated Le | 2025 | 1 | 5 | 2.20 | E1: IoV participant selection under non-IID, no structural mechanism |
| `ThapaEtAl2025` | EEG-based AI-BCI Wheelchair Advancement: Transformer-Based Learnin | 2025 | 1 | 5 | 2.20 | E3: BCI wheelchair transformer application, no federation or channel heterogeneity |
| `KhareEtAl2023` | Emotion recognition and artificial intelligence: A systematic revi | 2023 | 1 | 5 | 2.20 | E3: emotion recognition AI review, no federated or structural heterogeneity |
| `LinLi2023` | Review of Studies on Emotion Recognition and Judgment Based on Phy | 2023 | 1 | 5 | 2.20 | E3: physiological emotion recognition review, no federated or grounding role |
| `RahmanEtAl2024` | Internet of medical things and blockchain-enabled patient-centric  | 2024 | 1 | 5 | 2.20 | E2: blockchain SDN remote patient monitoring, unrelated to FL heterogeneity |
| `NamEtAl2025` | Multimodal Large Language Models in Medical Imaging: Current State | 2025 | 1 | 5 | 2.20 | E2: multimodal LLMs in radiology review, no FL heterogeneity mechanism |
| `ChiarionEtAl2023` | Connectivity Analysis in EEG Data: A Tutorial Review of the State  | 2023 | 1 | 5 | 2.20 | E3: EEG connectivity analysis tutorial, no federated dimension |
| `BhattEtAl2023` | Machine learning for cognitive behavioral analysis: datasets, meth | 2023 | 1 | 5 | 2.20 | E3: cognitive behavior ML datasets review, no structural heterogeneity |
| `OnciulEtAl2025` | Artificial Intelligence and Neuroscience: Transformative Synergies | 2025 | 1 | 5 | 2.20 | E2: AI-neuroscience convergence review, no mechanism or evaluation |
| `DamsgaardEtAl2024` | Adaptive approximate computing in edge AI and IoT applications: A  | 2024 | 1 | 5 | 2.20 | E1: approximate computing edge AI review, compute-budget concerns only |
| `SajnoEtAl2023` | Machine learning in biosignals processing for mental health: A nar | 2023 | 1 | 5 | 2.20 | E3: biosignal ML for mental health narrative review, no federation |
| `GkintoniEtAl2025` | Neurotechnological Approaches to Cognitive Rehabilitation in Mild  | 2025 | 1 | 5 | 2.20 | E3: MCI cognitive rehabilitation neurotechnology review, no federation or grounding |
| `YaoEtAl2025` | Applications of Artificial Intelligence in Neurological Voice Diso | 2025 | 1 | 5 | 2.20 | E2: AI for neurological voice disorders review, unrelated modality |
| `MunteanuEtAl2025` | Biosignals and Motion-Derived Outcomes in Balneotherapy and Physic | 2025 | 1 | 5 | 2.20 | E2: biosignals in rehabilitation medicine review, off-target |
| `GongEtAl2025` | AI reshaping life sciences: intelligent transformation, applicatio | 2025 | 1 | 5 | 2.20 | E2: broad AI-in-life-sciences review, no mechanism contribution |
| `UsmanEtAl2025` | Neuroengineering Frontiers: A Selective Review of Neural Interface | 2025 | 1 | 5 | 2.20 | E2: neural interface review for neurodegenerative disease, no FL mechanism |
| `LuEtAl2025` | Research Progress in Multi-Domain and Cross-Domain AI Management a | 2025 | 1 | 5 | 2.20 | E2: vehicle domain-control AI review, off-target |
| `KaurEtAl2025` | Switching on Smart Care: The Ascendancy of Wireless Technologies i | 2025 | 1 | 5 | 2.20 | E2: wearable health-sensing materials review, no learning mechanism |
| `KY2026` | A Scoping Review of Machine Learning and Deep Learning Methods for | 2026 | 1 | 5 | 2.20 | E3: autism ML diagnosis scoping review, no federated dimension |
| `PrabakaranKannadasan2026` | ViBioChain: a blockchain-enabled architecture for privacy-preservi | 2026 | 1 | 5 | 2.20 | E1: blockchain genomic federation, trust-weighted aggregation but no representation alignment |
| `UrfyMir2026` | A Decade of Artificial Intelligence in Stroke Care (2015-2025): Tr | 2026 | 1 | 5 | 2.20 | E2: AI in stroke care narrative review, off-target |
| `RasoolEtAl2026` | Challenges in translating AI-driven ASD/ADHD diagnosis: A methodol | 2026 | 1 | 5 | 2.20 | E3: ASD/ADHD diagnosis methodology review, no federation |
| `JosephsonEtAl2025` | A call for ethical, equitable, and effective artificial intelligen | 2025 | 1 | 5 | 2.20 | E2: epilepsy AI ethics roadmap, mentions federated learning only |
| `OthmanAli2025` | Quantum-entangled neuro-symbolic swarm federation for privacy-pres | 2025 | 1 | 5 | 2.20 | E1: quantum-privacy IoMT federation, no representation compatibility mechanism |
| `ShenEtAl2025` | Multimodal quantitative analysis guides precise preoperative local | 2025 | 1 | 5 | 2.20 | E3: epilepsy preoperative localization review, no federated dimension |
| `MouradEtAl2025` | Machine and deep learning methods for epileptic seizure recognitio | 2025 | 1 | 5 | 2.20 | E3: seizure recognition ML systematic review, no federated or grounding role |
| `ChengodenEtAl2023` | Metaverse for Healthcare: A Survey on Potential Applications, Chal | 2023 | 1 | 5 | 2.20 | E2: metaverse healthcare survey, no FL heterogeneity content |
| `MershaEtAl2024` | Explainable artificial intelligence: A survey of needs, techniques | 2024 | 1 | 5 | 2.20 | E2: explainable AI survey, unrelated to FL structural heterogeneity |
| `HalkiopoulosEtAl2025` | Advances in Neuroimaging and Deep Learning for Emotion Detection:  | 2025 | 1 | 5 | 2.20 | E3: neuroimaging emotion detection review, no federation or grounding |
| `AmuntsEtAl2024` | The coming decade of digital brain research: A vision for neurosci | 2024 | 1 | 5 | 2.20 | E2: digital brain research vision paper, no empirical or mechanism contribution |
| `FidasLyras2023` | A Review of EEG-Based User Authentication: Trends and Future Resea | 2023 | 1 | 5 | 2.20 | E3: EEG user authentication review, no distributed learning dimension |
| `SalviEtAl2025` | Stage-Wise IoT Solutions for Alzheimer’s Disease: A Systematic Rev | 2025 | 1 | 5 | 2.20 | E3: IoT solutions for Alzheimer's care review, no FL mechanism |
| `AlqudahMoussavi2025` | Bridging Signal Intelligence and Clinical Insight: A Comprehensive | 2025 | 1 | 5 | 2.20 | E3: biomedical signal feature engineering review, no federated content |
| `VelagaEtAl2025` | Edge AI for Smart Cities: Foundations, Challenges, and Opportuniti | 2025 | 1 | 5 | 2.20 | E1: edge AI smart cities survey, no structural heterogeneity mechanism |
| `ChenEtAl2023b` | Networking Architecture and Key Supporting Technologies for Human  | 2023 | 1 | 5 | 2.20 | E1: human digital twin networking survey, off-target keyword overlap |
| `WuEtAl2025` | Neural networks for epilepsy detection and prediction with EEG sig | 2025 | 1 | 5 | 2.20 | E3: epilepsy neural network detection review, no federated dimension |
| `BecerraEtAl2025` | EEG-Based Biometric Identification and Emotion Recognition: An Ove | 2025 | 1 | 5 | 2.20 | E3: EEG biometrics and emotion overview, no distributed learning |
| `ChmielEtAl2025` | Neural Correlates of Huntington’s Disease Based on Electroencephal | 2025 | 1 | 5 | 2.20 | E3: Huntington's EEG mechanistic review, no FL or grounding role |
| `ZhangEtAl2026c` | Multimodal Classification Algorithms for Emotional Stress Analysis | 2026 | 1 | 5 | 2.20 | E3: ECG-centered multimodal stress classification review, off-target |
| `YuanEtAl2025` | Artificial Intelligence for Bone: Theory, Methods, and Application | 2025 | 1 | 5 | 2.20 | E2: AI for bone research review, entirely off-target |
| `AdouniEtAl2026` | Multimodal data integration for early autism detection and LLM-dri | 2026 | 1 | 5 | 2.20 | E3: autism multimodal detection and LLM intervention review, no FL mechanism |
| `BiswasWang2023` | Autonomous Vehicles Enabled by the Integration of IoT, Edge Intell | 2023 | 1 | 5 | 2.20 | E2: autonomous vehicle IoT blockchain review, no FL mechanism |
| `AouediEtAl2024` | A Survey on Intelligent Internet of Things: Applications, Security | 2024 | 1 | 5 | 2.20 | E1: intelligent IoT security survey, keyword overlap only |
| `KhanEtAl2023` | A Systematic Review of Disaster Management Systems: Approaches, Ch | 2023 | 1 | 5 | 2.20 | E2: disaster management systems review, off-target |
| `KheddarEtAl2024` | Automatic speech recognition using advanced deep learning approach | 2024 | 1 | 5 | 2.20 | E2: speech recognition deep learning survey, no FL heterogeneity |
| `YounesiEtAl2024` | A Comprehensive Survey of Convolutions in Deep Learning: Applicati | 2024 | 1 | 5 | 2.20 | E2: convolution types survey, background on architectures only |
| `XueEtAl2024` | A Survey of Beam Management for mmWave and THz Communications Towa | 2024 | 1 | 5 | 2.20 | E2: mmWave beam management survey, no learning heterogeneity |
| `CuiEtAl2025` | Overview of AI and communication for 6G network: fundamentals, cha | 2025 | 1 | 5 | 2.20 | E2: AI for 6G networks overview, off-target |
| `IslamEtAl2024` | Generative Adversarial Networks (GANs) in Medical Imaging: Advance | 2024 | 1 | 5 | 2.20 | E2: GANs in medical imaging review, no FL heterogeneity content |
| `GargiuloEtAl2026` | Executive Function Assessment Through Wireless EEG and Gait Monito | 2026 | 1 | 5 | 2.20 | E3: wireless EEG gait dual-task cognitive study, no federated dimension |
| `LaiEtAl2026` | Covariance-based analysis of spindle-band EEG during declarative a | 2026 | 1 | 5 | 2.20 | E3: sleep spindle covariance analysis of odor cueing, no FL |
| `PatelEtAl2026` | Stability and neurophysiological validity of graph connectivity fe | 2026 | 1 | 5 | 2.20 | E3: graph connectivity feature stability in ALS motor imagery, no FL |
| `VelutEtAl2026` | Neurophysiological screening of individual variability for robust  | 2026 | 1 | 5 | 2.20 | E3: c-VEP inter-user variability screening, no federated or alignment mechanism |
| `DarcotEtAl2026` | Objective assessment of familiarity in music using imagery and EEG | 2026 | 1 | 5 | 2.20 | E3: EEG musical familiarity classification, no distributed dimension |
| `SilvaEtAl2026` | A lower-limb motor imagery BCI using virtual reality and novel cal | 2026 | 1 | 5 | 2.20 | E3: VR lower-limb MI BCI calibration in stroke patients, no FL |
| `MlinaricEtAl2026` | EEG-based classification of alzheimer's disease and frontotemporal | 2026 | 1 | 5 | 2.20 | E3: dementia classification from EEG connectivity, clinical application without federation |
| `SunEtAl2026` | Decoding motor imagery related to major mimetic muscles from elect | 2026 | 1 | 5 | 2.20 | E3: facial motor imagery decoding feasibility study only |
| `MiltiadousEtAl2026` | The AHEPA EEG benchmark: setting the standard for machine learning | 2026 | 1 | 5 | 2.20 | E3: dementia EEG benchmark scoping review, not federated |
| `JanEtAl2026` | Discrete wavelet transform-driven optimized deep learning-based fr | 2026 | 1 | 5 | 2.20 | E3: dyslexia EEG detection pipeline, no federated or alignment content |
| `WangEtAlnd` | FourierMask: Explain EEG-Based End-to-End Deep Learning Models in  | n.d. | 1 | 5 | 2.20 | E3: frequency-domain explainability for EEG models, no federation |
| `PuppalaEtAl2025` | A Comprehensive Survey of Federated Learning for Edge AI: Recent T | 2025 | 1 | 5 | 2.20 | E1: edge-AI federated learning survey without structural heterogeneity mechanism |
| `Unknown2025` | Federated Learning and Privacy-Preserving AI | 2025 | 1 | 5 | 2.20 | E2: generic privacy-preserving FL overview, no abstract or evaluation |
| `YangEtAl2026` | Poisoning-based Link Inference Attacks Against Federated Graph Neu | 2026 | 1 | 5 | 2.20 | E1: federated graph attack paper, unrelated to representation alignment |
| `BodonhelyiEtAl2026` | Automatic Mind Wandering Detection in Educational Settings: A Syst | 2026 | 1 | 5 | 2.20 | E3: mind-wandering multimodal benchmark review, no federation or alignment |
| `RahmatiRahmati2026` | Byzantine-Robust Federated Learning Framework with Post-Quantum Se | 2026 | 1 | 5 | 2.20 | E1: IoT threat-intelligence FL with post-quantum aggregation, off-target |
| `NathKasyap2026` | CQSA: Byzantine-robust Clustered Quantum Secure Aggregation in Fed | 2026 | 1 | 5 | 2.20 | E1: quantum secure aggregation protocol, no representation alignment |
| `ZhangEtAl2025c` | Practical Framework for Privacy-Preserving and Byzantine-robust Fe | 2025 | 1 | 5 | 2.20 | E1: privacy plus Byzantine defense framework, no alignment mechanism |
| `XingEtAl2024` | No Vandalism: Privacy-Preserving and Byzantine-Robust Federated Le | 2024 | 1 | 5 | 2.20 | E1: poisoning filter with privacy protection, unrelated to structural heterogeneity |
| `FanEtAl2025` | ByzSFL: Achieving Byzantine-Robust Secure Federated Learning with  | 2025 | 1 | 5 | 2.20 | E1: zero-knowledge-proof secure aggregation, no representation compatibility content |
| `KasyapEtAl2026` | PRoVeFL: Private Robust and Verifiable Aggregation in Federated Le | 2026 | 1 | 5 | 2.20 | E1: verifiable private aggregation protocol, cryptographic focus only |
| `XuEtAl2025a` | Nesterov-Accelerated Robust Federated Learning Over Byzantine Adve | 2025 | 1 | 5 | 2.20 | E1: Nesterov-accelerated Byzantine-resilient FL, optimization-only contribution |
| `Deshmukh2024` | Byzantine-Robust Federated Learning: An Overview With Focus on Dev | 2024 | 1 | 5 | 2.20 | E1: taxonomy and Sybil attacks on secure aggregation protocols |
| `DiazGarcia2026` | Privacy Preserving Machine Learning Workflow: from Anonymization t | 2026 | 1 | 5 | 2.20 | E1: privacy workflow with DP budgets for tabular federated data |
| `WuEtAl2024` | Cooperative Edge Caching Based on Elastic Federated and Multi-Agen | 2024 | 1 | 5 | 2.20 | E1: edge caching with federated RL, off-target application |
| `PirmaniEtAl2026` | Development and Design of FLKit: A Structured Onboarding Toolkit f | 2026 | 1 | 5 | 2.20 | E2: onboarding toolkit for federated health projects, no evaluation or mechanism |
| `FangEtAl2024` | ACTION: Augmentation and Computation Toolbox for Brain Network Ana | 2024 | 1 | 5 | 2.20 | E3: fMRI augmentation toolbox, not EEG, not federated |
| `CoxEtAl2024` | Parameterizing Federated Continual Learning for Reproducible Resea | 2024 | 1 | 5 | 2.20 | E1: reproducibility framework for federated continual learning experiments |
| `LeglerEtAl2024` | Seamless Integration: Sampling Strategies in Federated Learning Sy | 2024 | 1 | 5 | 2.20 | E1: client sampling and onboarding strategies, no alignment mechanism |
| `SenEtAl2025` | Overcoming Challenges of Partial Client Participation in Federated | 2025 | 1 | 5 | 2.20 | E1: survey of partial client participation, no structural heterogeneity content |
| `Lu2026` | SRFed: Mitigating Poisoning Attacks in Privacy-Preserving Federate | 2026 | 1 | 5 | 2.20 | E1: poisoning defense with privacy preservation under non-IID data |
| `LongEtAl2025` | FedPhD: Federated Pruning with Hierarchical Learning of Diffusion  | 2025 | 1 | 5 | 2.20 | E1: federated pruning of diffusion models, communication and data heterogeneity |
| `HayashitaniEtAl2024` | Survey of Privacy Threats and Countermeasures in Federated Learnin | 2024 | 1 | 5 | 2.20 | E1: privacy threat survey across FL types, no alignment mechanism |
| `VigourouxEtAl2025` | Deep Sturm--Liouville: From Sample-Based to 1D Regularization with | 2025 | 1 | 5 | 2.20 | E1: learnable orthogonal basis functions for 1D regularization; no shared-representation alignment |
| `ChenEtAl2025b` | Entropic Regularization in the Deep Linear Network | 2025 | 1 | 5 | 2.20 | E1: entropic regularization of deep linear network equilibria; pure analysis, no alignment |
| `YangEtAl2025` | A space-decoupling framework for optimization on bounded-rank matr | 2025 | 1 | 5 | 2.20 | E5: abstract missing; bounded-rank matrix optimization with orthogonally invariant constraints |
| `ZhangEtAl2026b` | Improved Penalty Function Approaches for Optimization Problems wit | 2026 | 1 | 5 | 2.20 | E5: abstract missing; penalty function approaches for general orthogonality problems |
| `JensenZimmermann2024` | Riemannian optimization on the symplectic Stiefel manifold using s | 2024 | 1 | 5 | 2.20 | E5: abstract missing; second-order symplectic Stiefel manifold optimization |
| `GoyensFeppon2026` | The Riemannian Landing Method: From projected gradient flows to SQ | 2026 | 1 | 5 | 2.20 | E5: abstract missing; Riemannian landing method linking projected gradient flows to SQP |
| `Leplat2025` | Constrained Optimization via Constraint-Induced Geometry: Implicit | 2025 | 1 | 5 | 2.20 | E5: abstract missing; constraint-induced geometry for implicit feasible dynamics |
| `LiEtAl2026c` | Riemannian Manifold Optimization for Advanced Wireless Communicati | 2026 | 1 | 5 | 2.20 | E5: abstract missing; Riemannian manifold optimization survey for wireless communications |
| `ParashivaEtAl2025` | Subject Specific Deep Learning Model for Motor Imagery Direction D | 2025 | 1 | 5 | 2.20 | E3: subject-specific MI direction decoding for stroke rehab; no federation |
| `LiuEtAl2026` | Temporal Out-of-Distribution Detection for Asynchronous Motor Imag | 2026 | 1 | 5 | 2.20 | E3: temporal out-of-distribution detection for asynchronous MI-BCI; no distributed dimension |
| `KimEtAl2024` | Neurophysiological Analysis in Motor and Sensory Cortices for Impr | 2024 | 1 | 5 | 2.20 | E3: neurophysiological topography analysis of motor/sensory cortices; no federation or grounding |
| `MoldoveanuEtAl2026` | Generative Augmentation for EEG Motor Imagery Classification: A Cl | 2026 | 1 | 5 | 2.20 | E3: class-conditional VAE augmentation for MI EEG; single-dataset, no heterogeneity |
| `CruzEtAl2025` | Optimizing BCI Rehabilitation Protocols for Stroke: Exploring Task | 2025 | 1 | 5 | 2.20 | E3: clinical stroke BCI rehabilitation protocol design; no distributed or alignment component |
| `HanEtAl2024` | Feature Selection via Dynamic Graph-based Attention Block in MI-ba | 2024 | 1 | 5 | 2.20 | E3: dynamic graph attention feature selection for MI EEG; no federation |
| `ZhouEtAl2025a` | Feasibility of Embodied Dynamics Based Bayesian Learning for Conti | 2025 | 1 | 5 | 2.20 | E3: Bayesian continuous pursuit control for assistive wheelchair BCI; no federation |
| `BabiloniEtAl2019` | International Federation of Clinical Neurophysiology (IFCN) – EEG  | 2019 | 2 | 2 | 2.00 | I4: IFCN montage and recording standards, grounds electrode-configuration heterogeneity |
| `FangEtAl2019` | Local Model Poisoning Attacks to Byzantine-Robust Federated Learni | 2019 | 2 | 2 | 2.00 | E1: local model poisoning attacks on robust aggregators, influential but off-axis |
| `Munoz-GonzalezEtAl2019` | Byzantine-Robust Federated Machine Learning through Adaptive Model | 2019 | 2 | 2 | 2.00 | I2: adaptive federated averaging weighting client update quality, reliability-weighting precursor |
| `YangEtAl2019c` | Parallel Distributed Logistic Regression for Vertical Federated Le | 2019 | 2 | 2 | 2.00 | I2: vertical FL logistic regression across disjoint feature partitions |
| `YangEtAl2019a` | A Quasi-Newton Method Based Vertical Federated Learning Framework  | 2019 | 2 | 2 | 2.00 | I2: quasi-Newton vertical FL logistic regression over disjoint features |
| `WuEtAl2019` | Deep Kernel Learning for Clustering | 2019 | 2 | 2 | 2.00 | I3: Stiefel-manifold gradient optimization for deep spectral clustering embeddings |
| `GuoEtAl2018` | Orthogonally Regularized Deep Networks For Image Super-resolution | 2018 | 2 | 2 | 2.00 | I3: orthogonality regularization in super-resolution CNNs; single baseline for constraint |
| `NilssonEtAl2018` | A Performance Evaluation of Federated Learning Algorithms | 2018 | 2 | 2 | 2.00 | I2: benchmark comparison of federated aggregation algorithms; RQ3 empirical baseline |
| `KarimiEtAl2017` | Detection of Movement Related Cortical Potentials from EEG Using C | 2017 | 2 | 2 | 2.00 | I4: constrained ICA spatial filter compared against standard BCI spatial filters |
| `SturmEtAl2016` | Interpretable Deep Neural Networks for Single-Trial EEG Classifica | 2016 | 2 | 2 | 2.00 | I4: interpretable deep nets for single-trial EEG; EEGNet-era backbone precursor |
| `ShamloEtAl2015` | The PREP pipeline: standardized preprocessing for large-scale EEG  | 2015 | 2 | 2 | 2.00 | I4: PREP standardized EEG preprocessing including referencing and channel interpolation |
| `LiEtAl2019a` | FedDANE: A Federated Newton-Type Method | 2019 | 2 | 2 | 2.00 | E1: FedDANE Newton-type federated optimizer; statistical heterogeneity, no structural mechanism |
| `WangEtAl2018` | Adaptive Federated Learning in Resource Constrained Edge Computing | 2018 | 2 | 2 | 2.00 | E1: adaptive local-update control under edge resource budgets; no structural heterogeneity |
| `Unknown2019` | Federated Optimization in Heterogeneous Networks Bounded dissimila | 2019 | 2 | 2 | 2.00 | E5: fragment of FedProx bounded-dissimilarity assumption; no standalone retrievable abstract |
| `Ammad-ud-dinEtAl2019` | Federated Collaborative Filtering for Privacy-Preserving Personali | 2019 | 2 | 2 | 2.00 | E5: abstract missing; federated collaborative filtering for private recommendation |
| `OgundokunEtAl2022` | A Review on Federated Learning and Machine Learning Approaches: Ca | 2022 | 1 | 4 | 1.90 | E1: FL and blockchain categorization review, no alignment mechanism |
| `AmuntsEtAl2022` | Linking Brain Structure, Activity, and Cognitive Function through  | 2022 | 1 | 4 | 1.90 | E3: brain structure-function computational modeling perspective, no FL dimension |
| `MerkEtAl2022` | Electrocorticography is superior to subthalamic local field potent | 2022 | 1 | 4 | 1.90 | E3: ECoG vs LFP movement decoding in Parkinson's, no federation |
| `KlugEtAl2022` | The BeMoBIL Pipeline for automated analyses of multimodal mobile b | 2022 | 1 | 4 | 1.90 | E3: mobile brain-body imaging analysis pipeline, no distributed learning |
| `CampaniniEtAl2022` | Fundamental Concepts of Bipolar and High-Density Surface EMG Under | 2022 | 1 | 4 | 1.90 | E3: surface EMG electrode-grid tutorial, different modality, no learning |
| `SongEtAl2022` | Networking Systems of AI: On the Convergence of Computing and Comm | 2022 | 1 | 4 | 1.90 | E1: AI-networking convergence survey, distributed AI mentioned without alignment mechanism |
| `HuynhTheEtAl2022` | Artificial Intelligence for the Metaverse: A Survey | 2022 | 1 | 4 | 1.90 | E1: AI for metaverse survey, off-target keyword overlap only |
| `BernalEtAl2022` | When Brain-Computer Interfaces Meet the Metaverse: Landscape, Demo | 2022 | 1 | 4 | 1.90 | E3: BCI-metaverse applicability review, no federated heterogeneity mechanism |
| `Unknown2022` | 2022 Index IEEE Transactions on Neural Networks and Learning Syste | 2022 | 1 | 4 | 1.90 | E2: journal volume index, not a study |
| `DongEtAl2022` | Graph Neural Networks in IoT: A Survey | 2022 | 1 | 4 | 1.90 | E1: graph neural networks for IoT survey, no FL alignment mechanism |
| `AkbarEtAl2022` | 6G Survey on Challenges, Requirements, Applications, Key Enabling  | 2022 | 1 | 4 | 1.90 | E1: 6G networks survey, only tangential AI integration |
| `LiEtAl2022g` | When Internet of Things meets Metaverse: Convergence of Physical a | 2022 | 1 | 4 | 1.90 | E1: IoT-metaverse convergence survey, off-target |
| `VermesanEtAl2022` | Internet of Things Strategic Research Roadmap | 2022 | 1 | 4 | 1.90 | E2: IoT strategic roadmap, no learning content |
| `HuaEtAl2022` | Edge Computing with Artificial Intelligence: A Machine Learning Pe | 2022 | 1 | 4 | 1.90 | E1: edge computing ML perspective survey, compute heterogeneity only |
| `AgrawalEtAl2022` | Federated Learning for intrusion detection system: Concepts, chall | 2022 | 1 | 4 | 1.90 | E1: FL for intrusion detection review, no structural heterogeneity mechanism |
| `SyedEtAl2022` | Zero Trust Architecture (ZTA): A Comprehensive Survey | 2022 | 1 | 4 | 1.90 | E2: zero trust architecture survey, security not FL heterogeneity |
| `MahadevkarEtAl2022` | A Review on Machine Learning Styles in Computer Vision—Techniques  | 2022 | 1 | 4 | 1.90 | E2: computer vision learning styles review, entirely off-target |
| `ShayganEtAl2022` | Traffic prediction using artificial intelligence: Review of recent | 2022 | 1 | 4 | 1.90 | E2: traffic prediction AI review, off-target |
| `SongKangnd` | A Multi-Band Self-Attention Network for Motor Imagery Classificati | n.d. | 1 | 4 | 1.90 | E3: multi-band self-attention MI classifier, no federation or alignment |
| `JadbabaieEtAl2022` | Byzantine-Robust Federated Linear Bandits | 2022 | 1 | 4 | 1.90 | E1: federated linear bandits with geometric-median robust aggregation |
| `AlfarraEtAl2022` | Certified Robustness in Federated Learning | 2022 | 1 | 4 | 1.90 | E1: certified adversarial robustness in federated training, no alignment mechanism |
| `ChenVikalo2022` | Federated Learning in Non-IID Settings Aided by Differentially Pri | 2022 | 1 | 4 | 1.90 | E1: DP synthetic means sharing for non-IID FL, no structural mismatch |
| `AguilarDailisan2022` | Deep-learned orthogonal basis patterns for fast, noise-robust sing | 2022 | 1 | 4 | 1.90 | E1: orthogonality regularizer for single-pixel imaging basis patterns; optics application |
| `KeramatiEtAl2023` | ConR: Contrastive Regularizer for Deep Imbalanced Regression | 2023 | 1 | 4 | 1.90 | E1: contrastive regularizer for imbalanced regression; no structural heterogeneity |
| `FengWu2023` | A block Lanczos method for large-scale quadratic minimization prob | 2023 | 1 | 4 | 1.90 | E5: abstract missing; block Lanczos for orthogonality-constrained quadratic minimization |
| `LiEtAl2022a` | A Riemannian ADMM | 2022 | 1 | 4 | 1.90 | E5: abstract missing; Riemannian ADMM optimization algorithm |
| `GramackiGramacki2022` | A deep learning framework for epileptic seizure detection based on | 2022 | 1 | 4 | 1.90 | E3: neonatal seizure detection deep model; clinical EEG, not federated, no grounding |
| `ChenEtAl2022b` | The Fundamental Price of Secure Aggregation in Differentially Priv | 2022 | 1 | 4 | 1.90 | E1: communication cost of secure aggregation under differential privacy; no structural heterogeneity |
| `MengEtAl2023` | Adversarial robustness benchmark for EEG-based brain-computer inte | 2023 | 1 | 4 | 1.90 | E5: abstract missing; adversarial robustness benchmark for EEG BCIs |
| `LiEtAl2022c` | Federated Adversarial Learning: A Framework with Convergence Analy | 2022 | 1 | 4 | 1.90 | E1: federated adversarial training convergence analysis; robustness focus, no alignment mechanism |
| `RodriguezEtAl2016` | Regularizing CNNs with Locally Constrained Decorrelations | 2016 | 2 | 1 | 1.70 | I3: OrthoReg locally constrained feature decorrelation; early orthogonality regularization baseline |
| `ManorGeva2015` | Convolutional Neural Network for Multi-Category Rapid Serial Visua | 2015 | 2 | 1 | 1.70 | I4: CNN for RSVP single-trial EEG classification; early deep EEG backbone precursor |
| `JiangEtAl2020` | Federated Learning in Smart City Sensing: Challenges and Opportuni | 2020 | 1 | 3 | 1.60 | E1: smart-city federated sensing survey, no structural heterogeneity mechanism |
| `KoutrasEtAl2020` | Security in IoMT Communications: A Survey | 2020 | 1 | 3 | 1.60 | E2: IoMT communication security survey, unrelated to FL alignment |
| `JolfaeiEtAl2021` | A Survey on Blockchain-Based IoMT Systems: Towards Scalability | 2021 | 1 | 3 | 1.60 | E2: blockchain IoMT scalability survey, unrelated to representation alignment |
| `RossiniEtAl2020` | Early diagnosis of Alzheimer’s disease: the role of biomarkers inc | 2020 | 1 | 3 | 1.60 | E3: Alzheimer EEG biomarker expert report, no federated or grounding role |
| `KucyiEtAl2020` | Electrophysiological dynamics of antagonistic brain networks refle | 2020 | 1 | 3 | 1.60 | E3: intracranial network dynamics of attention, no learning contribution |
| `LemarechalEtAl2021` | A brain atlas of axonal and synaptic delays based on modelling of  | 2021 | 1 | 3 | 1.60 | E3: cortico-cortical evoked potential delay atlas, no FL relevance |
| `RodriguesEtAl2021` | EPOS: EEG Processing Open-Source Scripts | 2021 | 1 | 3 | 1.60 | E3: EEG preprocessing scripts for standardization, no federated or backbone role |
| `ReiserEtAl2020` | Cognitive‐motor interference in the wild: Assessing the effects of | 2020 | 1 | 3 | 1.60 | E3: mobile EEG dual-task cognitive study, no FL or grounding |
| `DesjardinsEtAl2020` | EEG Integrated Platform Lossless (EEG-IP-L) pre-processing pipelin | 2020 | 1 | 3 | 1.60 | E3: EEG preprocessing quality pipeline, not federated nor backbone |
| `SperlEtAl2020` | Learning dynamics of electrophysiological brain signals during hum | 2020 | 1 | 3 | 1.60 | E3: EEG fear conditioning dynamics study, unrelated to FL |
| `ShindeEtAl2021` | Effects of tDCS dose and electrode montage on regional cerebral bl | 2021 | 1 | 3 | 1.60 | E3: tDCS dose and montage effects on blood flow, stimulation study |
| `LibertoEtAl2020` | Neural representation of linguistic feature hierarchy reflects sec | 2020 | 1 | 3 | 1.60 | E3: EEG linguistic feature encoding and proficiency, no FL |
| `MartinekEtAl2021` | Advanced Bioelectrical Signal Processing Methods: Past, Present an | 2021 | 1 | 3 | 1.60 | E3: brain signal processing methods review, no FL relevance |
| `Ray2021` | A review on TinyML: State-of-the-art and prospects | 2021 | 1 | 3 | 1.60 | E1: TinyML review, resource constraints not input-dimension heterogeneity |
| `FerragEtAl2021` | Federated Deep Learning for Cyber Security in the Internet of Thin | 2021 | 1 | 3 | 1.60 | E1: federated deep learning for IoT cybersecurity, no alignment mechanism |
| `NaumanEtAl2020` | Multimedia Internet of Things: A Comprehensive Survey | 2020 | 1 | 3 | 1.60 | E2: multimedia IoT architecture survey, off-target |
| `BrundageEtAl2020` | Toward Trustworthy AI Development: Mechanisms for Supporting Verif | 2020 | 1 | 3 | 1.60 | E2: trustworthy AI verifiable claims report, policy not method |
| `JacobidesEtAl2021` | The Evolutionary Dynamics of the Artificial Intelligence Ecosystem | 2021 | 1 | 3 | 1.60 | E2: AI ecosystem economic analysis, entirely off-target |
| `NativiEtAl2021` | Digital Ecosystems for Developing Digital Twins of the Earth: The  | 2021 | 1 | 3 | 1.60 | E2: digital ecosystems for Earth digital twins, no learning mechanism |
| `UsluEtAl2020` | Analysis of factors affecting IoT-based smart hospital design | 2020 | 1 | 3 | 1.60 | E2: IoT smart hospital design factors, no learning content |
| `KodheliEtAl2020` | Satellite Communications in the New Space Era: A Survey and Future | 2020 | 1 | 3 | 1.60 | E2: satellite communications survey, entirely off-target |
| `AlbreemEtAl2021` | Green Internet of Things (GIoT): Applications, Practices, Awarenes | 2021 | 1 | 3 | 1.60 | E2: green IoT applications review, no learning mechanism |
| `FengEtAl2020` | Smart grid encounters edge computing: opportunities and applicatio | 2020 | 1 | 3 | 1.60 | E2: smart grid edge computing review, no FL alignment |
| `NguyenEtAl2020` | Enabling AI in Future Wireless Networks: A Data Life Cycle Perspec | 2020 | 1 | 3 | 1.60 | E1: wireless AI data life cycle survey, keyword overlap only |
| `Menon2021` | Multi-Objective Federated Optimization for Decentralized AI-Driven | 2021 | 1 | 3 | 1.60 | E1: multi-objective federated optimization, no structural mismatch or alignment |
| `ZhaoEtAl2021` | FedCom: A Byzantine-Robust Local Model Aggregation Rule Using Data | 2021 | 1 | 3 | 1.60 | E1: data-commitment robust aggregation rule, no structural heterogeneity |
| `BriggsEtAl2020` | A Review of Privacy-preserving Federated Learning for the Internet | 2020 | 1 | 3 | 1.60 | E1: IoT privacy-preserving FL review, no structural heterogeneity |
| `YangEtAl2021` | Practical and Secure Federated Recommendation with Personalized Ma | 2021 | 1 | 3 | 1.60 | E1: federated recommendation masking for privacy, no representation alignment |
| `KanaparthyEtAl2021` | F3: Fair and Federated Face Attribute Classification with Heteroge | 2021 | 1 | 3 | 1.60 | E1: fairness in federated face attribute classification under non-IID data |
| `ZhangEtAl2021a` | Aegis: A Trusted, Automatic and Accurate Verification Framework fo | 2021 | 1 | 3 | 1.60 | E1: security verification framework for vertical FL jobs, no learning mechanism |
| `JinEtAl2021` | CAFE: Catastrophic Data Leakage in Vertical Federated Learning | 2021 | 1 | 3 | 1.60 | E1: gradient-based data leakage attack in vertical FL, security only |
| `HattFeuerriegel2021` | Estimating Average Treatment Effects via Orthogonal Regularization | 2021 | 1 | 3 | 1.60 | E1: orthogonality as causal-inference unconfoundedness constraint; unrelated to representation geometry |
| `DettiEtAl2020` | EEG Synchronization Analysis for Seizure Prediction: A Study on Da | 2020 | 1 | 3 | 1.60 | E3: EEG synchronization seizure-prediction database study; no federated or grounding role |
| `MoEtAl2021` | PPFL: privacy-preserving federated learning with trusted execution | 2021 | 1 | 3 | 1.60 | E1: trusted execution environments for private FL; systems privacy, no alignment mechanism |
| `HamotskyiEtAl2017` | Automatized Generation of Alphabets of Symbols | 2017 | 1 | 2 | 1.30 | E2: symbol alphabet generation framework, unrelated to FL or EEG |
| `SethiSarangi2017` | Internet of Things: Architectures, Protocols, and Applications | 2017 | 1 | 2 | 1.30 | E1: IoT architectures survey, no federated or alignment content |
| `WangPreininger2019` | AI in Health: State of the Art, Challenges, and Future Directions | 2019 | 1 | 2 | 1.30 | E2: broad AI-in-health survey, only mentions techniques generically |
| `BanguiEtAl2018` | Moving to the Edge-Cloud-of-Things: Recent Advances and Future Res | 2018 | 1 | 2 | 1.30 | E2: edge-cloud-of-things research directions, no FL mechanism |
| `GedeonEtAl2019` | What the Fog? Edge Computing Revisited: Promises, Applications and | 2019 | 1 | 2 | 1.30 | E2: edge computing promises and challenges review, off-target |
| `AbreuEtAl2019` | A comparative analysis of simulators for the Cloud to Fog continuu | 2019 | 1 | 2 | 1.30 | E2: cloud-fog simulator comparison, no learning content |
| `ArtoniEtAl2017` | Unidirectional brain to muscle connectivity reveals motor cortex c | 2017 | 1 | 2 | 1.30 | E3: corticomuscular connectivity during walking, no distributed learning |
| `KetzEtAl2018` | Closed-Loop Slow-Wave tACS Improves Sleep-Dependent Long-Term Memo | 2018 | 1 | 2 | 1.30 | E3: closed-loop tACS sleep memory study, unrelated to FL |
| `MakarovEtAl2017` | Virtual Human Models for Electromagnetic Studies and Their Applica | 2017 | 1 | 2 | 1.30 | E2: virtual human electromagnetic model review, off-target |
| `DickinsonEtAl2018` | Interhemispheric alpha-band hypoconnectivity in children with auti | 2018 | 1 | 2 | 1.30 | E3: autism alpha-band connectivity study, no federated dimension |
| `HongVarghese2019a` | Resource Management in Fog/Edge Computing | 2019 | 1 | 2 | 1.30 | E2: fog/edge resource management review, no learning mechanism |
| `BittencourtEtAl2018` | The Internet of Things, Fog and Cloud continuum: Integration and c | 2018 | 1 | 2 | 1.30 | E2: IoT-fog-cloud integration challenges, off-target |
| `BuyyaEtAl2018` | A Manifesto for Future Generation Cloud Computing | 2018 | 1 | 2 | 1.30 | E2: cloud computing manifesto, no empirical or mechanism content |
| `LiuEtAl2019a` | A Survey on Secure Data Analytics in Edge Computing | 2019 | 1 | 2 | 1.30 | E2: secure edge analytics survey, unrelated to FL alignment |
| `AliEtAl2018` | Applications of Blockchains in the Internet of Things: A Comprehen | 2018 | 1 | 2 | 1.30 | E2: blockchain for IoT survey, no learning mechanism |
| `PorambageEtAl2018` | Survey on Multi-Access Edge Computing for Internet of Things Reali | 2018 | 1 | 2 | 1.30 | E2: multi-access edge computing survey, off-target |
| `SchaafEtAl2019` | Enhancing Decision Tree based Interpretation of Deep Neural Networ | 2019 | 1 | 2 | 1.30 | E1: L1-orthogonal regularization for decision-tree interpretability; no alignment or heterogeneity |
| `AyyoubzadehWu2019` | Filter Bank Regularization of Convolutional Neural Networks | 2019 | 1 | 2 | 1.30 | E1: structured filter-bank kernel regularization; alternative to orthogonality, no alignment role |
| `YinEtAl2018` | BinaryRelax: A Relaxation Approach For Training Deep Neural Networ | 2018 | 1 | 2 | 1.30 | E1: weight quantization relaxation; no orthogonality or representation alignment |
| `ZhuEtAl2018` | Stop memorizing: A data-dependent regularization framework for int | 2018 | 1 | 2 | 1.30 | E1: data-dependent geometric regularization against memorization; no cross-client alignment |
| `HuEtAl2018` | Structured Quasi-Newton Methods for Optimization with Orthogonalit | 2018 | 1 | 2 | 1.30 | E5: abstract missing; quasi-Newton methods for orthogonality-constrained optimization |
| `WeberSra2017` | Riemannian Optimization via Frank-Wolfe Methods | 2017 | 1 | 2 | 1.30 | E5: abstract missing; Riemannian Frank-Wolfe optimization theory |
| `LiuEtAl2017` | Dimensionality Reduction on Grassmannian via Riemannian Optimizati | 2017 | 1 | 2 | 1.30 | E5: abstract missing; Grassmannian dimensionality reduction via Riemannian optimization |
| `LiuEtAl2019b` | Dual-functional Radar-Communication Waveform Design under Constant | 2019 | 1 | 2 | 1.30 | E5: abstract missing; radar-communication waveform design under orthogonality constraints |
| `HongVarghese2019b` | Resource Management in Fog/Edge Computing: A Survey on Architectur | 2019 | 1 | 2 | 1.30 | E1: fog/edge resource management survey; infrastructure heterogeneity, no representation alignment |
| `NishioYonetani2018` | Client Selection for Federated Learning with Heterogeneous Resourc | 2018 | 1 | 2 | 1.30 | E1: client selection under resource constraints; compute heterogeneity, no representation mechanism |
| `HuangEtAl2018b` | LoAdaBoost: Loss-based AdaBoost federated machine learning with re | 2018 | 1 | 2 | 1.30 | E1: loss-based boosting FL on ICU data; non-IID only, no alignment mechanism |
| `HuangEtAl2018a` | LoAdaBoost: Loss-Based AdaBoost Federated Machine Learning on medi | 2018 | 1 | 2 | 1.30 | E1: duplicate LoAdaBoost federated boosting on medical data; non-IID only |
| `WangEtAl2019` | Federated Evaluation of On-device Personalization | 2019 | 1 | 2 | 1.30 | E1: evaluation methodology for on-device personalization; no structural heterogeneity mechanism |
| `LimEtAl2019` | Federated Learning in Mobile Edge Networks: A Comprehensive Survey | 2019 | 1 | 2 | 1.30 | E1: mobile edge FL survey; communication and resources, no alignment mechanism |
| `HardEtAl2018` | Federated Learning for Mobile Keyboard Prediction | 2018 | 1 | 2 | 1.30 | E1: FedAvg applied to keyboard next-word prediction; deployment case, no heterogeneity mechanism |
| `DAngeloEtAl2016` | Modeling the Cerebellar Microcircuit: New Strategies for a Long-St | 2016 | 1 | 1 | 1.00 | E3: cerebellar microcircuit modeling review, no learning or FL relevance |
| `ZhouEtAl2016` | A Fully Automated Trial Selection Method for Optimization of Motor | 2016 | 1 | 1 | 1.00 | E3: ICA-based trial selection for MI-BCI; single-site, no federation or grounding |
| `YiEtAl2014` | Evaluation of EEG Oscillatory Patterns and Cognitive Process durin | 2014 | 1 | 1 | 1.00 | E3: EEG oscillatory patterns during compound limb motor imagery; neurophysiology only |

---

Files / 檔案: `step3_screening_results.md`, `step3_shortlist.json`  
Next step / 下一步: `/rsrch-C3-quality` (study quality assessment on the shortlist) → `/rsrch-C-flow` (PRISMA diagram) → `/rsrch-C4-extract`
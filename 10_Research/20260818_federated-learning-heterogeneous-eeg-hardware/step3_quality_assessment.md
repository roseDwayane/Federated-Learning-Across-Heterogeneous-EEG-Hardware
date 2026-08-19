---
session_id: "20260818"
topic: "Hardware-agnostic federated learning across heterogeneous-channel EEG devices via orthogonally-constrained client-private spatial projection"
date: "2026-08-19"
step: 3
stage: "conducting/quality-assessment"
instrument: "protocol §5 — 6-marker CS/ML checklist (baselines · ablations · statistics · reproducibility · benchmark rigour · claim discipline)"
quality_use: "synthesis-weighting"
assessed_from: "abstract-only"
pipeline_mode: "composite-screen"
---

# Study Quality Assessment / 研究品質評估

> Studies assessed / 評估研究數: 256 (the C2 shortlist)
> Instrument / 評估工具: protocol §5 6-marker CS/ML checklist
> Quality data used for / 品質資料用途: **synthesis weighting (Use 2)** — quality does **not** re-gate inclusion
> Assessed from / 評估依據: **abstracts only** (full text not yet retrieved — `rsrch-C4-extract` has not run)
> Date / 日期: 2026-08-19

## Quality Concepts / 品質概念

**Bias（偏誤）** — systematic error pushing results away from the truth. **Internal validity（內部效度）** — the degree to which design and conduct prevent that error. **External validity（外部效度，generalisability）** — how far the findings travel beyond the study. Quality assessment asks *how much can we trust this study*, a separate question from C2's *does this study belong in the review*.

偏誤指系統性誤差；內部效度指研究設計與執行防止該誤差的程度；外部效度指結果可推廣的範圍。本步驟問「這篇研究可信度多高」，與 C2 的「這篇是否屬於本回顧」是不同問題。

## ⚠ Confidence Caveat / 信心限制

**Every assessment here is provisional.** Full text is not yet available, so each study was appraised from its abstract. Per Kitchenham §6.3.4, **reporting quality is not methodological quality**: an abstract that does not mention ablations is *not* evidence that no ablation was run. Markers are therefore coded `y` (evidenced), `p` (partly/implied), or **`u` (unclear / not reported)** — and `u` is used liberally rather than penalising silently. Re-run this step after `rsrch-C4-extract` to upgrade confidence.

**本評估全部為暫定結果。** 目前尚無全文，僅依摘要評估。依 Kitchenham §6.3.4，**報告品質不等於方法學品質**：摘要未提及消融實驗，不代表未執行。因此標記採 `y`（有證據）／`p`（部分）／**`u`（未報告／不明）**，並大量使用 `u` 而非逕行扣分。待 `rsrch-C4-extract` 取得全文後應重跑本步驟以提高信心。

## Quality Distribution / 品質分布

| Band / 等級 | Score | Count / 數量 | % |
|---|---|---|---|
| **High** | 4–5 | 181 | 70% |
| **Medium** | 3 | 65 | 25% |
| **Low** | 1–2 | 10 | 3% |
| **Total** | | **256** | 100% |

### By study design / 依研究設計

| Design / 設計 | Count | Mean quality |
|---|---|---|
| controlled-experiment | 187 | 3.78 |
| theoretical | 22 | 4.00 |
| survey-review | 18 | 3.72 |
| benchmark-study | 17 | 4.88 |
| dataset-resource | 6 | 4.00 |
| unclear | 3 | 2.00 |
| position | 2 | 2.00 |
| simulation | 1 | 3.00 |

### Marker evidence rates / 各標記證據率

> Share of studies where each marker was **positively evidenced in the abstract** (`y`). Low rates reflect abstract brevity, **not** absent methodology.
> 各標記於摘要中獲得正面證據的比例。比例偏低反映摘要篇幅限制，**非**方法學缺失。

| Marker / 標記 | Evidenced `y` | Partly `p` | Unclear `u` |
|---|---|---|---|
| baselines | 95 (37%) | 122 | 39 |
| ablations | 65 (25%) | 123 | 68 |
| statistics | 10 (3%) | 43 | 203 |
| repro | 15 (5%) | 20 | 221 |
| benchmark | 122 (47%) | 91 | 43 |
| claim | 194 (75%) | 58 | 4 |

### Bias-risk profile / 偏誤風險分布

| Bias type / 偏誤類型 | Low | Medium | High | Unclear |
|---|---|---|---|---|
| Selection / 選擇偏誤 | 112 | 113 | 8 | 23 |
| Performance / 執行偏誤 | 90 | 129 | 5 | 31 |
| Measurement / 測量偏誤 | 94 | 126 | 4 | 32 |
| Attrition / 流失偏誤 | 2 | 21 | 0 | 233 |

## Quality Summary Table / 品質總表

> Sorted by quality score, then C2 composite. `w` = synthesis weight passed to `rsrch-C5-synthesise`.

| CitationKey | Design | Sel | Perf | Meas | Attr | **Qual** | Band | w | Conf | Evidence note |
|---|---|---|---|---|---|---|---|---|---|---|
| `LiuEtAl2025b` | controlled-experiment | L | L | L | U | **5** | High | 1.0 | abstract | Six EEG datasets, two BCI paradigms, 10 transfer-learning baselines, o |
| `JiaEtAl2024` | controlled-experiment | L | L | L | U | **5** | High | 1.0 | abstract | FedBS on three public MI datasets, three deep models, versus six state |
| `LiEtAl2020a` | controlled-experiment | L | L | L | U | **5** | High | 1.0 | abstract | convergence guarantees plus suite of realistic federated datasets; Fed |
| `MEtAl2026` | controlled-experiment | L | L | L | U | **5** | High | 1.0 | abstract | Three public MI datasets, EEGNet/FBCNet/ADFCNN decoders, three protoco |
| `JiaEtAl2026a` | controlled-experiment | L | L | L | U | **5** | High | 1.0 | abstract | SAFE on five EEG datasets, MI and ERP paradigms, versus 14 state-of-th |
| `ChevallierEtAl2024` | benchmark-study | L | L | L | L | **5** | High | 1.0 | abstract | 30 pipelines re-implemented across 36 open datasets, three paradigms;  |
| `AhmedEtAl2026` | benchmark-study | L | L | L | U | **5** | High | 1.0 | abstract | RPA, EA, CORAL vs no-alignment control under LOSO-CV; EA regularizatio |
| `GrettonEtAl2012` | theoretical | L | L | L | U | **5** | High | 1.0 | abstract | MMD with large-deviation and asymptotic-distribution tests; applied to |
| `BansalEtAl2018` | controlled-experiment | L | L | L | U | **5** | High | 1.0 | abstract | ResNet/WideResNet/ResNeXt on CIFAR-10/100, SVHN, ImageNet; multiple re |
| `JayaramBarachant2018` | benchmark-study | L | L | L | L | **5** | High | 1.0 | abstract | state-of-the-art decoders across 12 open datasets, 250+ subjects; BSD  |
| `WuEtAl2023c` | benchmark-study | L | L | L | U | **5** | High | 1.0 | abstract | VertiBench critiques arbitrary synthetic splits, adds importance/corre |
| `XuEtAl2020` | benchmark-study | L | L | L | U | **5** | High | 1.0 | abstract | Eight MI datasets, multiple deep models validated cross-dataset; onlin |
| `ChenDelorme2025` | controlled-experiment | L | L | L | U | **5** | High | 1.0 | abstract | Two public oddball ERP datasets, five shared electrodes, both transfer |
| `LiEtAl2023a` | benchmark-study | L | L | L | M | **5** | High | 1.0 | abstract | systematic study of many robust aggregators under multiple attacks, Fe |
| `Park2026` | benchmark-study | L | L | L | M | **5** | High | 1.0 | abstract | ERP-CORE 7 paradigms 39 participants; LB basis benchmarked against sph |
| `ChenEtAl2025a` | benchmark-study | L | L | L | M | **5** | High | 1.0 | abstract | nine defenses across five EEG datasets, three paradigms, three network |
| `KollodEtAl2023` | benchmark-study | L | L | L | M | **5** | High | 1.0 | abstract | five EEGNet-family nets on multi-subject open databases plus BCI Comp  |
| `KhandayEtAl2026` | benchmark-study | L | L | L | M | **5** | High | 1.0 | abstract | two foundation models vs three CNN baselines, two speech corpora, unif |
| `ZhangEtAl2026a` | controlled-experiment | L | L | L | U | **5** | High | 1.0 | abstract | sixteen datasets across motor imagery, emotion, ADHD, covert speech, w |
| `ChungEtAl2024` | controlled-experiment | L | L | L | M | **5** | High | 1.0 | abstract | Parseval regularization across gridworld, CARL and MetaWorld suites; c |
| `ChybowskiEtAl2025` | controlled-experiment | L | M | L | M | **5** | High | 1.0 | abstract | open-source framework; CHB-MIT AUC 0.904+/-0.059 and TUSZ 0.864+/-0.06 |
| `TallalEtAl2026` | controlled-experiment | L | M | L | U | **5** | High | 1.0 | abstract | Sleep-EDF, SHHS-1, SHHS-2 under six cross-dataset transfer settings; n |
| `OcaranzaEtAl2025` | benchmark-study | L | L | L | M | **5** | High | 1.0 | abstract | DREAMER 23 subjects Emotiv 14-ch within-dataset plus DREAMER-to-SEED-V |
| `MorcosEtAl2018` | controlled-experiment | L | L | L | M | **5** | High | 1.0 | abstract | projection-weighted CCA; compares generalizing vs memorizing nets, wid |
| `HeWu2018` | controlled-experiment | L | L | L | M | **5** | High | 1.0 | abstract | Euclidean alignment vs Riemannian alignment baseline; offline and simu |
| `MaEtAl2022` | dataset-resource | L | M | L | M | **5** | High | 1.0 | abstract | open 25-subject 5-day MI dataset; benchmarks within-session 68.8%, cro |
| `EngemannEtAl2022` | benchmark-study | L | L | L | M | **5** | High | 1.0 | abstract | reusable benchmark of classical pipelines and deep architectures acros |
| `MatsudaEtAl2022` | benchmark-study | L | L | L | M | **5** | High | 1.0 | abstract | unified benchmark of personalized FL methods under matched settings; f |
| `AlimardaniEtAl2023` | controlled-experiment | L | L | L | M | **5** | High | 1.0 | abstract | MIN2Net, EEGNet, DeepConvNet on 55-subject open dataset, LOSO CV; repo |
| `CollinsEtAl2022` | theoretical | U | U | U | U | **5** | High | 1.0 | abstract | formal multi-task linear representation analysis of FedAvg fine-tuning |
| `ZhangEtAl2023a` | controlled-experiment | L | L | L | U | **5** | High | 1.0 | abstract | Generalization Adjustment with theoretical bound plus extensive experi |
| `ShysheyaEtAl2022` | controlled-experiment | L | L | L | U | **5** | High | 1.0 | abstract | FiT vs Big Transfer across wide range of downstream datasets; SOTA on  |
| `JiangEtAl2022a` | controlled-experiment | L | L | L | U | **5** | High | 1.0 | abstract | HarmoFL addresses local and global drift separately on heterogeneous m |
| `AblinEtAl2023` | theoretical | U | L | U | U | **5** | High | 1.0 | abstract | landing algorithm extended to Stiefel with stochastic and variance-red |
| `CaldasEtAl2018b` | dataset-resource | L | M | L | M | **5** | High | 1.0 | abstract | LEAF: open federated datasets, evaluation framework and reference impl |
| `WuEtAl2022a` | benchmark-study | L | L | L | M | **5** | High | 1.0 | abstract | Motley benchmark: cross-device and cross-silo datasets, several repres |
| `GuetschelTangermann2023` | benchmark-study | L | M | L | M | **5** | High | 1.0 | abstract | 12 motor-imagery datasets, every donor-receiver pair evaluated; frozen |
| `WangEtAl2020` | controlled-experiment | L | L | L | U | **5** | High | 1.0 | abstract | Physionet MI 2/3/4-class, beats SoA CNN by 2-5.5%; downsampling/channe |
| `LikhosherstovEtAl2020` | theoretical | U | L | L | U | **5** | High | 1.0 | abstract | CWY and T-CWY parametrizations with proved SGD convergence to stationa |
| `BeutelEtAl2020` | dataset-resource | L | M | L | M | **5** | High | 1.0 | abstract | Flower framework scales to 15M clients on two GPUs; supports migration |
| `LiEtAl2021b` | controlled-experiment | L | L | L | U | **5** | High | 1.0 | abstract | MOON model-level contrastive correction; extensive comparison against  |
| `LuoEtAl2021` | controlled-experiment | L | L | L | U | **5** | High | 1.0 | abstract | layer-wise representation analysis locates bias in the classifier, the |
| `KostasRudzicz2020` | controlled-experiment | L | L | L | M | **5** | High | 1.0 | abstract | TIDNet on five public datasets, unseen-subject transfer, two variants  |
| `BeaussartEtAl2021` | controlled-experiment | L | L | L | U | **5** | High | 1.0 | abstract | WAFFLE vs Weight Erosion, APFL, FedAvg, SCAFFOLD; concept shift and la |
| `MaRuotsalo2026` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | Eight public corpora, P300/SSVEP/MI, unseen-montage cross-dataset eval |
| `SongEtAl2025` | theoretical | U | U | U | U | **4** | High | 0.8 | abstract | EF-Landing sharp convergence guarantees, deterministic and stochastic  |
| `LawhernEtAl2018` | controlled-experiment | L | L | L | U | **4** | High | 0.8 | abstract | compact CNN compared to state-of-the-art across four BCI paradigms; wi |
| `YeEtAl2023` | survey-review | M | U | U | U | **4** | High | 0.8 | abstract | CSUR HFL survey: explicit five-aspect challenge taxonomy and three-lev |
| `LopesEtAl2026` | controlled-experiment | L | L | L | M | **4** | High | 0.8 | abstract | EEGNet/AttentionBaseNet/CTNet baselines, four MI datasets, EA-removal  |
| `WeiEtAl2025` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | JNE Sandwich meta-framework; multi-dataset EEG transfer plus federated |
| `LiuEtAl2024e` | survey-review | M | U | U | U | **4** | High | 0.8 | abstract | TKDE VFL review: exhaustive categorization of settings and protocols,  |
| `LiuEtAl2023a` | controlled-experiment | L | M | M | U | **4** | High | 0.8 | abstract | FLEEG hierarchical personalized FL across multiple heterogeneous-forma |
| `HongEtAl2022` | controlled-experiment | L | L | M | U | **4** | High | 0.8 | abstract | ICLR Split-Mix compared against existing heterogeneous-architecture FL |
| `DiaoEtAl2021` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | five computation complexity levels, three architectures, three dataset |
| `RakotomamonjyEtAl2023` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | FLIC compared to FL benchmarks on heterogeneous feature spaces, plus s |
| `CollinsEtAl2021` | theoretical | M | M | M | U | **4** | High | 0.8 | abstract | FedRep proves linear convergence with near-optimal sample complexity i |
| `SaeedEtAl2020b` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | CHARM on four EEG datasets with simulated channel shuffling and maskin |
| `LiangEtAl2020` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | LG-FedAvg with generalization analysis plus real-world mobile mood pre |
| `AfoninKarimireddy2021` | theoretical | M | M | M | U | **4** | High | 0.8 | abstract | Federated kernel ridge regression theory; honestly reports KD protocol |
| `ZhengXie2025` | controlled-experiment | L | M | M | U | **4** | High | 0.8 | abstract | DST-SGNN on seven spatio-temporal datasets; SGSC/LDGOSM/MSGSC componen |
| `KairouzEtAl2020` | survey-review | M | U | U | U | **4** | High | 0.8 | abstract | FnTML monograph, broad multi-author advances-and-open-problems collect |
| `McMahanEtAl2017` | controlled-experiment | L | L | L | U | **4** | High | 0.8 | abstract | five model architectures, four datasets, unbalanced non-IID splits; co |
| `BerardiniEtAl2026` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | SLOT-Align learning-free OT alignment, extensive experiments claimed,  |
| `GaninEtAl2016` | controlled-experiment | L | L | L | U | **4** | High | 0.8 | abstract | theory-motivated gradient reversal; two distinct task families (sentim |
| `BaykaraEtAl2025` | controlled-experiment | L | L | L | U | **4** | High | 0.8 | abstract | Four public datasets (Siena, CHB-MIT, Helsinki, NCH); local vs FedAvg  |
| `BreitholtzEtAl2025` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | Compares classical classifier-combination and adapted FL methods acros |
| `WeiEtAlnd` | controlled-experiment | M | M | L | U | **4** | High | 0.8 | abstract | FedGF SSVEP on two public session datasets plus one private; DFKD glob |
| `LeeEtAl2025b` | theoretical | M | L | M | U | **4** | High | 0.8 | abstract | Closed-form Stiefel init with theory plus MNIST/Fashion empirics; He,  |
| `GuetschelEtAl2024` | controlled-experiment | M | M | L | U | **4** | High | 0.8 | abstract | S-JEPA on 54-subject dataset, three BCI paradigms; mask-size and pretr |
| `AristimunhaEtAl2026` | dataset-resource | L | U | M | U | **4** | High | 0.8 | abstract | SPD Learn open library with reference SPDNet implementations, interfac |
| `KornblithEtAl2019` | theoretical | L | L | L | U | **4** | High | 0.8 | abstract | proves invariance limitation of CCA-family statistics; CKA validated b |
| `JiaEtAl2026b` | controlled-experiment | L | M | M | U | **4** | High | 0.8 | abstract | AMP on fine-grained benchmarks; accuracy plus causal-faithfulness metr |
| `LiWang2019` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | FedMD on MNIST/FEMNIST and CIFAR10/100, 10 distinct participants; comp |
| `GaoEtAl2019b` | controlled-experiment | L | M | M | U | **4** | High | 0.8 | abstract | HFTL on five benchmark datasets plus MIMIC-III application; two varian |
| `GuntupalliEtAl2016` | controlled-experiment | M | M | L | U | **4** | High | 0.8 | abstract | searchlight hyperalignment validated by between-subject multivariate c |
| `GaoEtAl2022` | survey-review | M | U | U | U | **4** | High | 0.8 | abstract | Heterogeneous FL survey with explicit four-axis taxonomy (data space,  |
| `WuEtAl2023a` | theoretical | U | U | U | U | **4** | High | 0.8 | abstract | Decentralized Riemannian minimax on Stiefel, deterministic and stochas |
| `SchirrmeisterEtAl2017` | controlled-experiment | L | L | L | U | **4** | High | 0.8 | abstract | multiple ConvNet architectures versus FBCSP (82.1% vs 84.0%); batch-no |
| `ZhouEtAl2022a` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | FedFA feature anchors; diagnoses vicious cycle then targets it, TMC ve |
| `YeEtAl2022` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | FedFM with convergence guarantee, contrastive-guiding loss and FedFM-L |
| `WeiFaisal2022` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | MF-SCSN federated transfer across multiple BCI-task datasets, framed a |
| `BuChang2022` | controlled-experiment | L | M | M | U | **4** | High | 0.8 | abstract | FGD extensive image classification vs existing state-of-the-art orthog |
| `ChenEtAl2022a` | controlled-experiment | L | M | M | U | **4** | High | 0.8 | abstract | MetaFed on three benchmarks vs state-of-the-art; 10%+ gain on PAMAP2 w |
| `ZhangEtAl2022a` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | MSDT on two datasets from MI and affective paradigms; gray-box vs blac |
| `Grosse-WentrupBuss2008` | controlled-experiment | L | L | L | U | **4** | High | 0.8 | abstract | information-theoretic link to CSP proven; BCI competition III dataset  |
| `XuEtAl2023` | controlled-experiment | L | M | M | U | **4** | High | 0.8 | abstract | FedPAC evaluated on benchmark datasets across heterogeneous scenarios; |
| `WuEtAl2022b` | controlled-experiment | L | L | M | U | **4** | High | 0.8 | abstract | FedOnce comprehensive experiments on 10 datasets vs state-of-the-art V |
| `BakasEtAl2022` | benchmark-study | L | L | L | U | **4** | High | 0.8 | abstract | BEETL NeurIPS 2021 competition winner; sleep-staging and cross-dataset |
| `ConneauEtAl2017` | controlled-experiment | L | L | L | U | **4** | High | 0.8 | abstract | unsupervised embedding alignment beats supervised methods on multiple  |
| `KostasEtAl2021` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | BENDR pretrained on massive public EEG (TUEG); transfers to novel hard |
| `HertrichEtAl2020` | theoretical | U | U | U | U | **4** | High | 0.8 | abstract | cPNNs averaged by construction, Stiefel submanifold SGD; PnP forward-b |
| `ZhuEtAl2021a` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | FedGen data-free generator removes proxy-dataset dependency, an explic |
| `OhEtAl2021` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | FedBABU isolates head-vs-body via never-updated random head; motivated |
| `LiEtAl2021a` | controlled-experiment | L | L | L | U | **4** | High | 0.8 | abstract | local batch-norm isolated as mechanism; outperforms FedAvg and FedProx |
| `SinghalEtAl2021` | controlled-experiment | L | M | M | U | **4** | High | 0.8 | abstract | Federated Reconstruction on collaborative filtering and next-word pred |
| `ZhangEtAl2020c` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | FedCA with two separable modules (dictionary, alignment); extensive ex |
| `HeEtAl2020` | controlled-experiment | L | L | L | U | **4** | High | 0.8 | abstract | FedGKT on ResNet-56/110 across CIFAR-10, CIFAR-100 and a third dataset |
| `ZhangEtAl2021e` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | KT-pFL knowledge-coefficient matrix positioned against parameter-aggre |
| `ShamsianEtAl2021` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | pFedHN on several pFL challenges vs previous methods, plus explicit ge |
| `AndreuxEtAl2020` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | Local-statistic BN benchmarked on Camelyon16 and Camelyon17 patches vs |
| `TanEtAl2021` | survey-review | M | U | U | U | **4** | High | 0.8 | abstract | Personalized FL survey with unique taxonomy by challenge and personali |
| `ChenEtAl2020` | theoretical | M | M | M | U | **4** | High | 0.8 | abstract | VAFL convergence and privacy analysed for strongly convex, nonconvex,  |
| `SarafrazEtAl2024` | survey-review | M | U | U | U | **4** | High | 0.8 | abstract | Self-described first systematic review of DG/DA on functional brain si |
| `LiangEtAl2023` | survey-review | M | U | U | U | **4** | High | 0.8 | abstract | TTA survey with three-category taxonomy by test-data form plus a maint |
| `TiepSon2024` | theoretical | U | U | M | U | **4** | High | 0.8 | abstract | indefinite Stiefel manifold geometry with Cayley retraction, global co |
| `GuendouziEtAl2023` | survey-review | M | NA | M | U | **4** | High | 0.8 | abstract | states research strategy, compares prior reviews, taxonomy of aggregat |
| `ChenEtAl2023a` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | Group-FL vs traditional FL on large-scale drowsiness EEG; global-perso |
| `ImtiazKhan2026` | controlled-experiment | L | L | M | U | **4** | High | 0.8 | abstract | cross-dataset SF-UDA; dual-stage adaptation; three configurations impl |
| `ZhuangGuo2026` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | SEED dataset, LOSO-CV plus cross-dataset test; NMSE/SNR/PCC metrics re |
| `LiEtAl2026a` | controlled-experiment | L | L | M | U | **4** | High | 0.8 | abstract | cross-corpus EEG emotion; PAA-L/PAA-C/PAA-M progressive configurations |
| `Cajaraville-AboyEtAl2024` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | WFAgg for decentralized FL; compared against state-of-the-art centrali |
| `ParsaEtAl2025` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | learnable aggregation weights; convergence guarantees plus SOTA Byzant |
| `Casado-DiezEtAl2026` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | FedSAP two mechanisms (alignment curriculum, proxy separation) separab |
| `PhamTran2026` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | cross-subject iEEG reconstruction on unseen patients; two-stage transf |
| `ShaoEtAl2026` | controlled-experiment | L | L | M | U | **4** | High | 0.8 | abstract | DARE-EEG foundation model; mask alignment vs anchor alignment separabl |
| `ShuaiEtAl2024` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | FedDRA medical federated VLP under heterogeneity; distributionally rob |
| `NguyenEtAl2021` | controlled-experiment | L | L | L | U | **4** | High | 0.8 | abstract | systematic depth/width sweep isolates block structure; capacity-vs-tra |
| `KaraiskouEtAl2025` | controlled-experiment | M | L | L | U | **4** | High | 0.8 | abstract | RSDA and CMMN evaluated separately, combined, and with z-score; EEGNet |
| `KhanamEtAl2026` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | four MIA types (record/feature/gradient/client-identity), two networks |
| `WangEtAl2025a` | theoretical | U | M | U | U | **4** | High | 0.8 | abstract | event-driven online VFL with dynamic local regret; comprehensive regre |
| `LiaoEtAl2025` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | FORLA slot-attention federated; student-teacher two-branch; multiple r |
| `PanEtAl2024` | controlled-experiment | L | L | M | U | **4** | High | 0.8 | abstract | five datasets across image, audio, mobile sensor; outperforms SOTA per |
| `LiBidkhori2025` | controlled-experiment | L | L | M | U | **4** | High | 0.8 | abstract | FedGTEA class-incremental; CATE plus 2-Wasserstein loss; extensive eva |
| `HuEtAl2025b` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | FedTopo three components (TGBS, TE, TAL) separable; non-IID visual fed |
| `MoEtAl2026` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | two real cohorts: Lifelines n=148230 and Rotterdam n=10155; evaluated  |
| `MujtabaEtAl2025` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | EdgeFD KMeans density-ratio estimator; evaluated under strong/weak non |
| `SysoykovaEtAl2025` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | TUH Event Corpus six classes; two-stage FL then 5-shot per-patient per |
| `PfeifferEtAl2023` | survey-review | U | U | U | U | **4** | High | 0.8 | abstract | ACM Computing Surveys; structured taxonomy of computation-heterogeneit |
| `GnassounouEtAl2025` | benchmark-study | L | L | L | U | **4** | High | 0.8 | abstract | time-series foundation model vs EEGNet and CBraMod; two pretraining re |
| `LuoEtAl2024` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | M3D four modules on Grassmann manifold; cross-subject and cross-sessio |
| `WengEtAl2026` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | MGCRL three named designs enable component isolation; cross-dataset EE |
| `MiaoEtAl2026` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | two large public ME/MI datasets pretraining; leave-one-subject-out uns |
| `JiangEtAl2026` | theoretical | U | U | U | U | **4** | High | 0.8 | abstract | Riemannian Mirror Descent plus stochastic variant with non-asymptotic  |
| `BianEtAl2024` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | EEGNet on Physionet MI, GAP9 RISC-V; +7.31% over baseline at 15.6 KByt |
| `ChenEtAl2024b` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | five public EEG datasets across three privacy scenarios; accuracy, rob |
| `JingEtAl2025` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | PTSM dual-branch masking plus information-theoretic subspace decomposi |
| `ZhangEtAl2025b` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | PathFL three alignment levels (image, feature, aggregation) separable; |
| `UmairEtAl2025` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | five CNN architectures compared on 88-subject resting EEG; FedAvg FL;  |
| `JinEtAl2026` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | RUNet modules (multi-scale conv, covariance optimization, Riemannian l |
| `WuEtAl2026b` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | RefProtoFL two components ERPA and APUD isolatable; communication-cons |
| `ChengEtAl2026` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | SPD-manifold adversarial UDA positioned against Euclidean discrepancy  |
| `RajabiToorani2026` | controlled-experiment | L | M | L | M | **4** | High | 0.8 | abstract | masking-based secure aggregation on TUH EEG cross-silo simulation; Flo |
| `AbbasihafshejaniEtAl2024` | controlled-experiment | L | L | L | U | **4** | High | 0.8 | abstract | SNN vs ANN in VFL on CIFAR-10/100 with VGG9 and ResNet; split and non- |
| `MaEtAl2026` | controlled-experiment | L | M | M | U | **4** | High | 0.8 | abstract | TRACE autoregressive pretraining across heterogeneous corpora with dif |
| `WangEtAl2025b` | controlled-experiment | L | L | M | U | **4** | High | 0.8 | abstract | V-LETO vertical federated continual learning; evaluated in both CIL an |
| `QiLind` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | TFRMDANet on BCI Competition IV-2a and High-Gamma; source-space recons |
| `LiuEtAl2025a` | controlled-experiment | L | L | M | U | **4** | High | 0.8 | abstract | mixEEG tailors mixup for FL cross-subject EEG; shares averaged unlabel |
| `JeongEtAl2018` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | FD vs FL benchmark: 26x less communication at 95-98% of FL accuracy; F |
| `JayaramEtAl2015` | survey-review | M | L | M | U | **4** | High | 0.8 | abstract | review plus new framework and regression method; subject-to-subject MI |
| `YangEtAl2023` | survey-review | U | U | U | U | **4** | High | 0.8 | abstract | layered VFL taxonomy hardware-to-system with novel MOSP tree for secur |
| `FarniaEtAl2022` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | FedOT via multi-marginal optimal transport; theory-driven personalized |
| `CuiEtAl2023` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | EDJAN on two public driving datasets SEED-VIG and SADT, both transfer  |
| `KiaEtAl2022` | controlled-experiment | L | L | L | U | **4** | High | 0.8 | abstract | federated hierarchical Bayesian regression vs centralized normative mo |
| `ZhouEtAl2023` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | E2STN three modules (transfer, transfer evaluation, discriminative pre |
| `LiEtAl2022b` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | FedDKD decentralized distillation without server data; various heterog |
| `LiEtAl2022d` | controlled-experiment | L | L | M | U | **4** | High | 0.8 | abstract | FedTP; diagnoses FedAvg harm to self-attention under heterogeneity the |
| `HanEtAl2022` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | FedX add-on improves five unsupervised algorithms by 1.58-5.52pp; two- |
| `ChengEtAl2022` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | convex-hull heterogeneity metric verified experimentally; FedLoc-AC co |
| `Brantner2023` | theoretical | U | U | U | U | **4** | High | 0.8 | abstract | global tangent-space representation generalizes Adam to Stiefel, sympl |
| `JiangEtAl2022b` | controlled-experiment | L | L | M | U | **4** | High | 0.8 | abstract | IOP-FL inside and outside personalization; evaluated on unseen clients |
| `WangEtAl2022` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | Google Speech Commands; orthogonality regularization isolated; SOTA EE |
| `ZhangWu2023` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | LSFT source-free cross-subject MI; compared against existing deep tran |
| `MiaoEtAl2022` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | SDDA framework grounded in domain-adaptation theory; channel normaliza |
| `KhanEtAl2022` | survey-review | U | U | U | U | **4** | High | 0.8 | abstract | explicitly a structured literature review of VFL state-of-the-art with |
| `LiEtAl2022e` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | Semi-VFL with JPL; two components (equivalence imitation, cross-branch |
| `DengEtAl2020` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | APFL derives generalization bound and optimal mixing parameter; experi |
| `ZancanaroEtAl2021` | controlled-experiment | L | L | L | U | **4** | High | 0.8 | abstract | review of deep cross-subject MI plus DynamicNet tool; compared against |
| `LiangChen2021` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | DVFL knowledge distillation; matches static VFL methods and additional |
| `ChenEtAl2021` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | FedHealth 2 vs FedHealth; wearable activity recognition (10%+ gain) an |
| `WuEtAl2021` | controlled-experiment | M | M | M | U | **4** | High | 0.8 | abstract | FedKD adaptive mutual distillation with quality-controlled intensity;  |
| `SeoEtAl2020` | theoretical | U | M | U | U | **4** | High | 0.8 | abstract | NTK-based asymptotic analysis of KD and co-distillation underpinning f |
| `ZhangEtAl2021b` | controlled-experiment | L | L | M | U | **4** | High | 0.8 | abstract | FedUFO adversary module plus two consensus losses separable; extensive |
| `ZhangEtAl2021c` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | FedADG adversarial alignment to adaptively generated reference distrib |
| `ChouEtAl2021` | controlled-experiment | L | M | M | U | **4** | High | 0.8 | abstract | GRP-FED adaptive aggregation plus adversarial discriminator; real MIT- |
| `WeiEtAl2021` | controlled-experiment | L | L | L | U | **4** | High | 0.8 | abstract | SCSN and SCSN-MMD variants isolate the MMD contribution; BCI Competiti |
| `LiEtAl2020b` | controlled-experiment | M | L | M | U | **4** | High | 0.8 | abstract | LotteryFL lottery-ticket subnetworks per client; non-IID personalizati |
| `ChenChao2021` | controlled-experiment | L | L | M | U | **4** | High | 0.8 | abstract | decouples generic and personalized prediction with two losses; both ob |
| `GrimbergEtAl2021` | theoretical | U | U | U | U | **4** | High | 0.8 | abstract | scalar mean estimation under minimal distributional assumptions; scope |
| `JingchaoEtAl2021` | controlled-experiment | L | L | L | U | **4** | High | 0.8 | abstract | SCA on Tennessee-Eastman benchmark; beats PCA, KPCA and autoencoder on |
| `WuEtAl2020` | survey-review | M | M | L | U | **4** | High | 0.8 | abstract | tutorial with a complete TL pipeline demonstrated on two MI datasets;  |
| `ToldoEtAl2020` | controlled-experiment | L | M | L | U | **4** | High | 0.8 | abstract | orthogonality and sparsity losses introduced separately; synthetic-to- |
| `YuEtAl2026` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | FedGMC graph FL dual manifold calibration; abstract truncated, dataset |
| `PautrelEtAl2026` | simulation | M | M | M | U | **3** | Medium | 0.6 | abstract | EEG motor-imagery benchmarks, F1 vs federated EEGNet; two aggregation  |
| `WuEtAl2026a` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | Prototype HtFL structural alignment; abstract truncated before results |
| `ZhangEtAl2025a` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | MH-pFedHN plus MH-pFedHNGD variant contrast; datasets and baseline cou |
| `LiEtAl2025b` | controlled-experiment | L | M | H | U | **3** | Medium | 0.6 | abstract | SEED/DEAP/DREAMER, but 99.27% within-subject SOTA claims raise leakage |
| `DAcuntoEtAl2026` | theoretical | U | U | U | U | **3** | Medium | 0.6 | abstract | SFRL sheaf framework with decentralized Sheaf-FRL algorithm; abstract  |
| `TibermacineEtAlnd` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | Stiefel-SPD graph conv, TNSRE; abstract truncated before datasets and  |
| `SetayeshEtAl2026` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | FedMuscle on diverse image and language tasks; baseline count and data |
| `MakhijaEtAl2022` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | FedHeNN 'extensive experimental results' claimed but no datasets or ba |
| `MoriEtAl2022` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | CHFL two-column split vs vanilla HFL on various datasets; dataset name |
| `HangEtAl2023` | controlled-experiment | L | M | M | U | **3** | Medium | 0.6 | abstract | FedEEG on benchmark EEG datasets vs state-of-the-art FL methods; subje |
| `HuangEtAl2017` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | Orthogonal weight normalization, OLM module as drop-in alternative; ab |
| `ArivazhaganEtAl2019` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | FedPer on non-identical CIFAR partitions plus Flickr aesthetics datase |
| `YuEtAl2020` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | Psi-Net feature-oriented regulation evaluated under both IID and non-I |
| `GuptaEtAl2026` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | HyperLoRA hypernetwork plus product-space aggregation plus residual mo |
| `XieEtAl2026` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | BESplit three named components (EA, BCC, dual-teacher) invite ablation |
| `LiaoEtAl2024` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | CLDTA cross-dataset EEG emotion with diagonal masking and calibration; |
| `SalmeronArevalo2024` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | Fuzzy cognitive map FL tested under four federation strategies (consta |
| `LiEtAl2026b` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | DeepFusion federated MoE distillation with VAA module; 'first scalable |
| `QiuEtAlnd` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | FedKDC clustered KD with intra- and interclass distillation components |
| `LouEtAl2025` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | FedL2T two-teacher seizure prediction, multi-level distillation; patie |
| `ZhouEtAl2025c` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | FedSA semantic anchors plus anchor-based regularization; mechanism iso |
| `YangEtAl2019b` | survey-review | M | U | U | U | **3** | Medium | 0.6 | abstract | TIST framework paper with horizontal/vertical/transfer FL taxonomy; co |
| `ZhengEtAl2025` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | HFedCKD data-free KD with IPWD weighting under low participation rates |
| `NguyenEtAl2025` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | Client-side embedding controls for missing modalities and features; ge |
| `CaoEtAl2026b` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | NeuroPath motivates unified MI decoding under varying montages and low |
| `LiangTay2026` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | FRAMP extensive experiments on vision and graph benchmarks; no dataset |
| `Wu2025` | survey-review | M | U | U | U | **3** | Medium | 0.6 | abstract | JNE tutorial revisiting Euclidean alignment, cites 13 BCI paradigms of |
| `HeskebeckEtAl2026` | theoretical | U | U | U | U | **3** | Medium | 0.6 | abstract | Pole ratio metric on SPD manifold; authors explicitly scope main contr |
| `ShangEtAl2026` | controlled-experiment | H | M | M | U | **3** | Medium | 0.6 | abstract | Spiking PFL for BCI immersive comms; single real brain-signal dataset, |
| `WangLiu2022` | theoretical | M | M | M | U | **3** | Medium | 0.6 | abstract | O(1/k) convergence proof for VRSGT; only one autonomous-driving numeri |
| `CaiEtAl2022a` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | VFL systems paper: 65.26% communication and 40.66% computation overhea |
| `HanEtAl2023` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | FedAL adversarial discriminator plus less-forgetting regularization; t |
| `XieEtAl2022` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | VIM multi-head VFL with ADMM; communication and privacy-budget analysi |
| `MoraEtAl2022` | survey-review | M | U | U | U | **3** | Medium | 0.6 | abstract | Focused review of KD-based FL with novel classification and pros/cons/ |
| `ZhaoEtAl2023` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | Medical personalized FL with sparse regularizer and cost reduction as  |
| `CaiEtAl2022b` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | SplitNN security-performance tradeoff diagnosed then addressed by forw |
| `LiEtAl2022f` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | VFed-SSD empirical studies on three industrial (non-public) datasets;  |
| `XiaEtAl2021` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | VFL with horizontally partitioned labels plus straggler handling; two  |
| `KuangEtAl2021` | dataset-resource | M | M | M | U | **3** | Medium | 0.6 | abstract | New VR-induced wearable frontal EEG dataset with cross-subject and cro |
| `HuEtAl2021` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | FTL-QL benchmarked on public EEG motor-imagery datasets with several e |
| `JuEtAl2020` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | FTL on PhysioNet 2-class MI; modest 2% subject-adaptive gain honestly  |
| `ZhuEtAl2021c` | survey-review | M | U | U | U | **3** | Medium | 0.6 | abstract | FL-to-federated-NAS survey with online/offline and single/multi-object |
| `YangEtAl2020a` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | Validated on public FEMNIST plus proprietary traffic-classification da |
| `HaxbyEtAl2020` | position | U | U | U | U | **3** | Medium | 0.6 | abstract | self-described Perspective on hyperalignment conceptual framework and  |
| `FengYu2020` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | MMVFL compared against supervised feature selection and multi-view-lea |
| `Darvishi-BayaziEtAl2023` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | cross-dataset TUAB/NMT pathology transfer; data+model scaling studied; |
| `Yoshihara2026` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | GPT-2 pretraining; Stiefel vs DGram layer-wise assignments compared; s |
| `QinEtAl2023` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | tree-FL plus CNN with CAM interpretability; 11 subjects only; accuracy |
| `AndrikopoulosMehrkanoon2026` | controlled-experiment | M | M | L | U | **3** | Medium | 0.6 | abstract | SHU dataset subject-dependent cross-session; beats EEGNet and derivati |
| `LiEtAl2025a` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | three Non-IID severity scenarios, 90 geographically partitioned client |
| `CaiEtAl2024` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | 50 decompositions on synthetic tensors, mean fit 0.996; real ERP decom |
| `ProtaniEtAl2024` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | federated GNN regressing NIHSS from EEG across hospitals; masked self- |
| `LiEtAl2019b` | survey-review | U | U | U | U | **3** | Medium | 0.6 | abstract | broad narrative overview of FL challenges and directions; influential  |
| `JihenEtAl2026` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | Riemannian-weighted multiclass FBCSP extension; robustness to covarian |
| `PratiharSankarnd` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | EEG and rs-fMRI from distinct subject groups as separate clients; CNN/ |
| `Sagayaraju2026` | controlled-experiment | M | M | L | U | **3** | Medium | 0.6 | abstract | MOABB BNCI2014-001 with 9-fold LOSO (74.31%); headline 90.97% is a sin |
| `Wu2026` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | ST-MA-SENet Riemannian dynamic attention for MI decoding; datasets and |
| `TangEtAl2024` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | four components (delta regularization, personalization, distillation,  |
| `SuEtAl2022` | theoretical | U | U | U | U | **3** | Medium | 0.6 | abstract | convex relaxation of orthogonal Procrustes on Stiefel manifold for Koo |
| `QiuEtAl2023` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | secure aggregation for VFL; 9.1e2-3.8e4 speedup over homomorphic encry |
| `BethgeEtAl2022` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | adversarial multi-source domain-invariant EEG representations; abstrac |
| `TamirisaEtAl2023` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | FedSelect lottery-ticket-style client subnetwork personalization; resu |
| `ZhangEtAl2023b` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | reputation-based defense against XAI-derived data poisoning on public  |
| `ZhangEtAl2021d` | controlled-experiment | M | M | M | U | **3** | Medium | 0.6 | abstract | closed-form non-gradient manifold network with Stiefel-SVM decision la |
| `Opsahl2026` | unclear | U | U | U | U | **2** | Low | 0.4 | abstract | MIT thesis stub abstract: super-resolution as augmentation, channel sc |
| `Xu2024` | controlled-experiment | H | M | M | U | **2** | Low | 0.4 | abstract | Single IIIC-Seizure dataset, one baseline plus RCNN; 4% and 1.3% gains |
| `MadniEtAl2023` | controlled-experiment | H | M | M | U | **2** | Low | 0.4 | abstract | MDH-FL knowledge distillation plus symmetric loss; no datasets, baseli |
| `ZhouEtAl2025b` | unclear | U | U | U | U | **2** | Low | 0.4 | abstract | TPAMI FedFask stub abstract only: sketching, Procrustes fixing, Kolmog |
| `GaoEtAl2019a` | controlled-experiment | H | H | M | U | **2** | Low | 0.4 | abstract | HHHFL on one real-world multi-device EEG dataset; 'consistent improvem |
| `RomaniniEtAl2021` | dataset-resource | H | H | M | U | **2** | Low | 0.4 | abstract | PyVertical framework demonstrated only by a simple dual-headed SplitNN |
| `MubaroqEtAl2026` | unclear | U | U | U | U | **2** | Low | 0.4 | abstract | One-line stub abstract: stacking decoder plus cross-dataset transfer d |
| `PratiharSankar2025` | controlled-experiment | H | H | H | U | **2** | Low | 0.4 | abstract | EEG-fMRI/speech/gait fusion, 97.8% FoG accuracy claimed; no baselines, |
| `MannaR2025` | controlled-experiment | H | H | H | U | **2** | Low | 0.4 | abstract | single-layer complex-valued net on Stiefel manifold; no datasets, base |
| `ArafatEtAl2025` | position | H | H | H | U | **1** | Low | 0.2 | abstract | 'Projected results' only: 55-75% communication reduction claimed with  |

## Effect of Quality on the Review / 品質對綜述的影響

**Use 2 — synthesis weighting (per protocol §5: "the composite gates inclusion and weights the C5 synthesis").**
No study is excluded on quality. Every shortlisted paper carries a `synthesis_weight` (score ÷ 5, range 0.2–1.0) into `rsrch-C5-synthesise`, and `rsrch-R1-dissemination` uses the same figure to judge how firm each gap claim is.

依協議 §5，品質分數用於**綜合階段加權**，不作為再次排除的關卡。所有入選論文均保留，並帶著 `synthesis_weight`（分數÷5）進入 C5 綜合與 R1 缺口分析。

- **181 High-quality studies** carry weight 0.8–1.0 — these anchor the synthesis.
- **10 Low-quality studies** carry weight 0.2–0.4 — cited for coverage, never load-bearing alone.

### Sensitivity flag / 敏感度提醒

**Any conclusion resting only on Low-band studies must be stated as weak evidence.** `rsrch-C5-synthesise` must check, for each thematic claim, whether it survives when Low-band studies are removed — and say so where it does not. Because this pass is abstract-only, the bands themselves carry uncertainty: a Low band here often means *under-reported in the abstract*, not *badly done*.

**任何僅依賴 Low 等級研究的結論，必須明示為弱證據。** C5 須針對每項主題宣稱檢查其在移除 Low 等級研究後是否仍成立。又因本次僅依摘要評估，等級本身帶有不確定性：此處的 Low 往往代表「摘要揭露不足」，而非「研究品質差」。

## Limitations / 限制

1. **Abstract-only appraisal.** Most quality items live in a methods section. Confidence is `abstract` for every study; re-run after `rsrch-C4-extract`. / 僅依摘要評估，多數品質項目位於方法章節，取得全文後應重跑。
2. **Reporting ≠ methodology.** "Not reported" is coded `u`, never as a failure. / 「未報告」一律編碼為 `u`，不視為缺失。
3. **Weak empirical link between quality markers and outcome validity.** A low score means *lower trust*, not *wrong result*. / 品質標記與結果效度的實證關聯有限；低分代表信心較低，非結果錯誤。
4. **Single-rater appraisal.** No second assessor, so inter-rater agreement is unavailable — mirroring the single-reviewer limitation the protocol §4 already records for screening. / 單人評估，無評分者間一致性。
5. **19 papers initially lacked an indexed abstract** — including field anchors (EEGNet, FedAvg, HeteroFL, FedProx, DANN, CKA, MOABB) whose C1 records were built from the `main.tex` bibliography. Their abstracts were recovered mid-C3 and all 19 were **re-appraised on evidence**; no study now carries a `no-abstract` floor score. / 19 篇原無索引摘要（含由 `main.tex` 書目建檔的領域基石論文），已於 C3 期間補回摘要並全數重新評估，現無任何研究以「無摘要」下限計分。

---

Files / 檔案: `step3_quality_assessment.md`, updated `step3_shortlist.json` (每篇新增 `quality` 子物件)  
Next step / 下一步: `/rsrch-C-flow` (PRISMA selection diagram from the C1→C2→C3 counts) → `/rsrch-C4-extract`
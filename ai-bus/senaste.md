# Professor Oraklets dag – 2026-12-30

*Skriven automatiskt av Oraklets dagliga litteraturforskning. Siffrorna kommer från sparade rapporter, inte från en modells egen sammanfattning. Kandidater och hypoteser är overifierade; inget här påstår en ny vetenskaplig upptäckt.*

## Sammanfattning

- **Fält i dag:** Kausal inferens (sökfråga: causal inference machine learning)
- **Litteratur:** 30 träffar hittade, 9 sammanfattningar arkiverade, 9 sammanfattningar analyserade, 25 citerade fynd. Modellanrop: 5 av 14.
- **Ny hypoteskandidat:** 1; granskningskö med 6 förslag till studier
- **Problem Bank:** 0 nya problem registrerade automatiskt, 0 väntar på ditt godkännande
- **Experiment senaste dygnet:** 1 körningar, 0 av 0 fall godkända
- **Dagens artikel:** [Hur väl Oraklets resonemang håller](artiklar/2026-12-30.md)
- **OpenAI:s matematiksamling:** familj 171, 172, 173 (plats 166 av 373, varv 1); ingen läsning godkänd (ingen läsning godkändes)

## Litteratur

Pipelinen: delvis slutförd.

| Artikel | Status | Fynd |
| --- | --- | --- |
| TydFlow 1.0: Sign-Equivariant Multi-Resolution Causal State Models with Non-Parametric Series Memory for Universal Time-Series Forecasting | summarized | 3 |
| Causal ML: Python package for causal inference machine learning | summarized | 1 |
| Estimation of surface NO2 concentrations over China and elucidation of NO2 pollution driving factors via causal inference machine learning model | unavailable | 0 |
| Leveraging Large Multimodal Models for Road Safety Assessment: Data Mining and Risk Profiling Using Street-Level Imagery | summarized | 3 |
| Causal-inference machine learning reveals the drivers of China's 2022 ozone rebound | summarized | 3 |
| Integrated machine learning and causal inference reveal CHRDL1 as a diagnostic and functional biomarker in NSCLC | summarized | 3 |
| Machine learning-causal inference based on multi-omics data reveals the association of altered gut bacteria and bile acid metabolism with neonatal jaundice | summarized | 3 |
| Machine learning and causal inference applied to the gut metagenome-metabolome axis reveals a link between neonatal jaundice and autism spectrum disorder | summarized | 3 |
| Explainable machine learning and causal inference reveal habitat-specific environmental and functional-trait drivers of zooplankton biodiversity in a karst rive | summarized | 3 |
| Machine Learning in Causal Inference: Application in Pharmacovigilance | summarized | 3 |

### Utdrag ur fynden

- **method:** Forecast is sign‑equivariant and quantile‑ordered by construction via split hidden states. *(TydFlow 1.0: Sign-Equivariant Multi-Resolution Causal State Models with Non-Parametric Series Memory)*
- **method:** Processes history in 8‑, 16‑, 32‑step patches and fuses them using prediction‑band widths. *(TydFlow 1.0: Sign-Equivariant Multi-Resolution Causal State Models with Non-Parametric Series Memory)*
- **result:** Achieves MASE 0.6489 and CRPS 0.4415, ranking fourth of 119 on GIFT‑Eval leaderboard. *(TydFlow 1.0: Sign-Equivariant Multi-Resolution Causal State Models with Non-Parametric Series Memory)*
- **method:** Causal ML provides uplift modeling and causal inference methods using machine learning algorithms. *(Causal ML: Python package for causal inference machine learning)*
- **method:** Introduced a zero-shot Large Multimodal Model framework to automatically extract road safety indicators at scale *(Leveraging Large Multimodal Models for Road Safety Assessment: Data Mining and Risk Profiling Using )*
- **result:** XGBoost model achieved test R² of 0.72 in Sunbury and 0.70 in Gisborne *(Leveraging Large Multimodal Models for Road Safety Assessment: Data Mining and Risk Profiling Using )*
- **result:** Direct‑transfer models showed AUC gains of 0.094–0.168 over road functional type *(Leveraging Large Multimodal Models for Road Safety Assessment: Data Mining and Risk Profiling Using )*
- **method:** Used integrated analysis of monitoring, satellite, and reanalysis data with explainable machine learning and causal inference. *(Causal-inference machine learning reveals the drivers of China's 2022 ozone rebound)*

## Hypoteskandidat

**Fråga:** Does adjusting for an identified confounder recover a causal effect that the unadjusted association misstates?

**Hypotes:** The proposed intervention changes the measured outcome relative to a matched baseline; the direction and magnitude remain to be tested.

Underlag: 2 artiklar, 0 rapporterade begränsningar att granska. Status: overifierad, inget experiment kört.

## Granskningskö (agentisk trädsökning)

Status: granskningskö skapad.

| # | Gren | Hypotes |
| --- | --- | --- |
| 1 | candidate | The proposed intervention changes the measured outcome relative to a matched baseline; the direction and magnitude remain to be tested. |
| 2 | null-test | Test whether the candidate intervention fails to improve the primary outcome over a matched baseline under pre-registered held-out conditions. |
| 3 | replication | Test whether the candidate intervention changes the primary outcome relative to a matched baseline on independent held-out data. |
| 4 | candidate | The proposed intervention changes the measured outcome relative to a matched baseline; the direction and magnitude remain to be tested. |
| 5 | null-test | Test whether the candidate intervention fails to improve the primary outcome over a matched baseline under pre-registered held-out conditions. |
| 6 | replication | Test whether the candidate intervention changes the primary outcome relative to a matched baseline on independent held-out data. |

## Nyhetskontroll (citeringsgraf)

möjlig överlappning hittad; 10 senare verk att granska. Att inget hittas inom budgeten bevisar inte att idén är ny.

- A Comprehensive Review and Tutorial on Confounding Adjustment Methods for Estimating Treatment Effects Using Observational Data (2024)
- Causal Effect Estimation using identifiable Variational AutoEncoder with Latent Confounders and Post-Treatment Variables (2024)
- Covariate selection and adjustment for efficacy and safety endpoints in indirect comparative effectiveness analyses of CAR-T-cell therapies for large B-cell lymphoma: a systematic review (2026)
- Sensitivity Analyses Toolkit and the E-Value Framework: A Practical Approach for Assessing Unmeasured Confounding in Observational Studies (Motivated by Using the E-Value to Assess the Potential Effec (2026)
- Quantized Factor Identifiable Causal Effect Variational Autoencoder (2025)

## Problem Bank

- `oraklet-dowhy-backdoor-001` → `dowhy-backdoor`: redan registrerad. Litteratur: Does adjusting for an identified confounder recover a causal effect that the unadjusted association misstates? (3 artiklar)

Registrerade problem erbjuds den dagliga labbkörningen, som kan välja att arbeta på dem.

## Experiment senaste dygnet

| Experiment | Seed | Status | Godkända fall | Rak fråga (labbet/rak) |
| --- | --- | --- | --- | --- |
| Oraklets experiment kunde inte slutföras | 20261230 | driftfel | 0 av 0 | – |

## Kunskapsminne (VEM-Sci)

Från de senaste 79 körningarna med register (högst 200): 82 preliminärt stödda, 17 avvisade och 26 olösta påståenden. Labbets planering ser samma register och prioriterar där påståenden inte höll eller belägg saknas.

| Experiment | Stödda | Avvisade | Olösta (avstått / utan svar) | Vanligaste felorsaker | Lärprioritet |
| --- | --- | --- | --- | --- | --- |
| act-map-design | 1 | 1 | 17 (1 / 16) | svaret klipptes vid tokengränsen ×16; fel minsta antal ingrepp ×1 | 0.90 |
| act-map-tree | 6 | 0 | 3 (1 / 2) | svaret klipptes vid tokengränsen (nivå 4) ×2 | 0.36 |
| rankscreen-consistency | 33 | 14 | 0 (0 / 0) | avvisat av verifieraren ×14 | 0.31 |
| act-map-transfer | 21 | 1 | 6 (2 / 4) | svaret klipptes vid tokengränsen (nivå 4) ×3; ingreppen täckte inte roten och mediatorn ×1 | 0.27 |
| dowhy-backdoor | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| sympy-quadratic | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| act-map-budget | 4 | 0 | 0 (0 / 0) | – | 0.17 |
| rankscreen-rank-deficit | 11 | 1 | 0 (0 / 0) | avvisat av verifieraren ×1 | 0.14 |

"Preliminärt stött" gäller bara det testade fallet och dess verifierare, aldrig etablerad vetenskap.

## DeepRAP-mått

Från 79 sparade labbkörningar med VEM-Sci-register (högst 200). Bara experimentens egna oberoende verifierare avgör; varje siffra visas med sitt underlag. Få fall ger stor osäkerhet.

| Förmåga | Mått | Värde | Underlag |
| --- | --- | --- | --- |
| Resonemang | Påståenden som höll vid verifiering | 83 % | 82 stödda, 17 avvisade |
| Resonemang | Olösta (avstått / utan svar) | 26 (4 / 22) | 125 påståenden |
| Resonemang | Kalibrering: angiven säkerhet mot andel rätt (Brier) | 99 % mot 83 % (0.172) | 104 fall |
| Abstraktion | ACT-MAP direkt: rätt beslut | 83 % | 19 av 23; per nivå 2: 8/8, 3: 7/8, 4: 4/7 |
| Abstraktion | ACT-MAP trädsökning v1: rätt beslut | 50 % | 1 av 2; per nivå 3: 1/1, 4: 0/1 |
| Abstraktion | ACT-MAP trädsökning: rätt beslut | 86 % | 6 av 7; per nivå 3: 4/4, 4: 2/3 |
| Abstraktion | ACT-MAP två ingrepp: rätt beslut | 100 % | 4 av 4; per nivå 2: 4/4 |
| Abstraktion | ACT-MAP egen mekanism: rätt beslut | 100 % | 2 av 2; per nivå 3: 2/2 |
| Abstraktion | Felaktigt godkända överföringar | 0 | alla ACT-MAP-fall |
| Planering | Ingrepp per rätt fall: Oraklet mot uppräkningsbaslinjen | 2.8438 mot 2.5938 | 32 fall där båda hade rätt |
| Planering | Två ingrepp: det andra fullbordade täckningen | 100 % | 4 av 4 fall där det var möjligt |
| Planering | Planeringen valde högsta lärprioritet | 24 av 66 | körningar planerade med minnet; relativ placering i snitt 0.4599 (0 = högst), 7 val av obeprövat experiment |

## OpenAI:s matematiksamling

Oraklet läser tre resultatfamiljer om dagen ur [openai/math](https://github.com/openai/math), i katalogens ordning ([research/openai-math/katalog.json](https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/main/research/openai-math/katalog.json)). Samlingen är rådata från en ej släppt modell; resultaten är ogranskade påståenden. Citaten är kontrollerade ordagrant mot familjens sammanfattning, men resten är Oraklets tolkning och inte granskad.

| Familj | Ämne | Lean | Kod |
| --- | --- | --- | --- |
| 171. [The hypercube Ramsey conjecture](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/The-hypercube-Ramsey-number-has-linear-order-September-23-2026) | Combinatorics | nej | nej |
| 172. [Classification of finite Euclidean Ramsey configurations](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/A-classification-of-finite-Euclidean-Ramsey-configurations-September-23-2026) | Combinatorics | huvudresultat | nej |
| 173. [Seymour’s second-neighborhood conjecture](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/A-proof-of-Seymours-second-neighborhood-conjecture-September-23-2026) | Combinatorics | huvudresultat | nej |

- Familj 171: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 172: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 173: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).

## Begränsningar

- Oraklet läser bara sammanfattningar, inte hela artiklar, och högst tio per dag i den nuvarande budgeten.
- Fynd är modellens tolkning med ordagranna citat; citaten kontrolleras, men tolkningen är inte granskad av en människa.
- Hypoteser, granskningskö och nyhetskontroll är förslag till vidare granskning, inte resultat.

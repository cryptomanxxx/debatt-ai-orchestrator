# Professor Oraklets dag – 2026-12-20

*Skriven automatiskt av Oraklets dagliga litteraturforskning. Siffrorna kommer från sparade rapporter, inte från en modells egen sammanfattning. Kandidater och hypoteser är overifierade; inget här påstår en ny vetenskaplig upptäckt.*

## Sammanfattning

- **Fält i dag:** Kausal inferens (sökfråga: causal inference machine learning)
- **Litteratur:** 30 träffar hittade, 9 sammanfattningar arkiverade, 9 sammanfattningar analyserade, 23 citerade fynd. Modellanrop: 5 av 14.
- **Ny hypoteskandidat:** 1; granskningskö med 6 förslag till studier
- **Problem Bank:** 0 nya problem registrerade automatiskt, 0 väntar på ditt godkännande
- **Experiment senaste dygnet:** 1 körningar, 0 av 0 fall godkända
- **Dagens artikel:** [Hur väl Oraklets resonemang håller](artiklar/2026-12-20.md)
- **OpenAI:s matematiksamling:** familj 140, 141, 142 (plats 136 av 373, varv 1); ingen läsning godkänd (ingen läsning godkändes)

## Litteratur

Pipelinen: delvis slutförd.

| Artikel | Status | Fynd |
| --- | --- | --- |
| Causal ML: Python package for causal inference machine learning | summarized | 1 |
| Estimation of surface NO2 concentrations over China and elucidation of NO2 pollution driving factors via causal inference machine learning model | unavailable | 0 |
| Prior Beliefs about Causal Structure: On the Consequences of Assuming Exchangeability | summarized | 3 |
| TickSSM 3: Nested Multi-Horizon Order-Flow Forecasting with Fused Continuous-Time Scans | summarized | 3 |
| Causal-inference machine learning reveals the drivers of China's 2022 ozone rebound | summarized | 3 |
| Integrated machine learning and causal inference reveal CHRDL1 as a diagnostic and functional biomarker in NSCLC | summarized | 3 |
| Machine learning-causal inference based on multi-omics data reveals the association of altered gut bacteria and bile acid metabolism with neonatal jaundice | summarized | 3 |
| Machine Learning in Causal Inference: Application in Pharmacovigilance | summarized | 3 |
| Machine learning and causal inference applied to the gut metagenome-metabolome axis reveals a link between neonatal jaundice and autism spectrum disorder | summarized | 3 |
| Recent Developments in Causal Inference and Machine Learning | summarized | 1 |

### Utdrag ur fynden

- **method:** Causal ML provides uplift modeling and causal inference methods using machine learning algorithms. *(Causal ML: Python package for causal inference machine learning)*
- **method:** The agent models uncertainty over causal structure using an exchangeable probability distribution over DAGs. *(Prior Beliefs about Causal Structure: On the Consequences of Assuming Exchangeability)*
- **result:** Exchangeability restricts the causal structures that can receive positive probability, even with a full‑support prior. *(Prior Beliefs about Causal Structure: On the Consequences of Assuming Exchangeability)*
- **result:** Adding finitely many measured variables does not change the directed or bidirected edges among the originally measured variables (with probability one). *(Prior Beliefs about Causal Structure: On the Consequences of Assuming Exchangeability)*
- **method:** TickSSM 3 adds a 16‑dimensional causal microstructure stream with a fused Triton zero‑order‑hold scan and a nested decision head that forecasts volatility, trade count, return, order‑flow imbalance, and jump probability. *(TickSSM 3: Nested Multi-Horizon Order-Flow Forecasting with Fused Continuous-Time Scans)*
- **result:** The zero‑shot head outperforms baselines on order‑flow imbalance forecasts at multiple horizons and on several return, trade‑count, and jump targets. *(TickSSM 3: Nested Multi-Horizon Order-Flow Forecasting with Fused Continuous-Time Scans)*
- **limitation:** Prior TickSSM v2 required a separate downstream probe for each horizon. *(TickSSM 3: Nested Multi-Horizon Order-Flow Forecasting with Fused Continuous-Time Scans)*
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
| rankscreen-consistency | 20261220 | driftfel | 0 av 0 | – |

## Kunskapsminne (VEM-Sci)

Från de senaste 69 körningarna med register (högst 200): 75 preliminärt stödda, 15 avvisade och 24 olösta påståenden. Labbets planering ser samma register och prioriterar där påståenden inte höll eller belägg saknas.

| Experiment | Stödda | Avvisade | Olösta (avstått / utan svar) | Vanligaste felorsaker | Lärprioritet |
| --- | --- | --- | --- | --- | --- |
| act-map-design | 1 | 1 | 15 (1 / 14) | svaret klipptes vid tokengränsen ×14; fel minsta antal ingrepp ×1 | 0.89 |
| act-map-tree | 6 | 0 | 3 (1 / 2) | svaret klipptes vid tokengränsen (nivå 4) ×2 | 0.36 |
| rankscreen-consistency | 31 | 13 | 0 (0 / 0) | avvisat av verifieraren ×13 | 0.30 |
| act-map-transfer | 18 | 1 | 6 (2 / 4) | svaret klipptes vid tokengränsen (nivå 4) ×3; ingreppen täckte inte roten och mediatorn ×1 | 0.30 |
| dowhy-backdoor | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| sympy-quadratic | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| act-map-budget | 4 | 0 | 0 (0 / 0) | – | 0.17 |
| rankscreen-rank-deficit | 9 | 0 | 0 (0 / 0) | – | 0.09 |

"Preliminärt stött" gäller bara det testade fallet och dess verifierare, aldrig etablerad vetenskap.

## DeepRAP-mått

Från 69 sparade labbkörningar med VEM-Sci-register (högst 200). Bara experimentens egna oberoende verifierare avgör; varje siffra visas med sitt underlag. Få fall ger stor osäkerhet.

| Förmåga | Mått | Värde | Underlag |
| --- | --- | --- | --- |
| Resonemang | Påståenden som höll vid verifiering | 83 % | 75 stödda, 15 avvisade |
| Resonemang | Olösta (avstått / utan svar) | 24 (4 / 20) | 114 påståenden |
| Resonemang | Kalibrering: angiven säkerhet mot andel rätt (Brier) | 99 % mot 83 % (0.1673) | 95 fall |
| Abstraktion | ACT-MAP direkt: rätt beslut | 80 % | 16 av 20; per nivå 2: 7/7, 3: 6/7, 4: 3/6 |
| Abstraktion | ACT-MAP trädsökning v1: rätt beslut | 50 % | 1 av 2; per nivå 3: 1/1, 4: 0/1 |
| Abstraktion | ACT-MAP trädsökning: rätt beslut | 86 % | 6 av 7; per nivå 3: 4/4, 4: 2/3 |
| Abstraktion | ACT-MAP två ingrepp: rätt beslut | 100 % | 4 av 4; per nivå 2: 4/4 |
| Abstraktion | ACT-MAP egen mekanism: rätt beslut | 100 % | 2 av 2; per nivå 3: 2/2 |
| Abstraktion | Felaktigt godkända överföringar | 0 | alla ACT-MAP-fall |
| Planering | Ingrepp per rätt fall: Oraklet mot uppräkningsbaslinjen | 2.8621 mot 2.6207 | 29 fall där båda hade rätt |
| Planering | Två ingrepp: det andra fullbordade täckningen | 100 % | 4 av 4 fall där det var möjligt |
| Planering | Planeringen valde högsta lärprioritet | 22 av 58 | körningar planerade med minnet; relativ placering i snitt 0.4554 (0 = högst), 6 val av obeprövat experiment |

## OpenAI:s matematiksamling

Oraklet läser tre resultatfamiljer om dagen ur [openai/math](https://github.com/openai/math), i katalogens ordning ([research/openai-math/katalog.json](https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/main/research/openai-math/katalog.json)). Samlingen är rådata från en ej släppt modell; resultaten är ogranskade påståenden. Citaten är kontrollerade ordagrant mot familjens sammanfattning, men resten är Oraklets tolkning och inte granskad.

| Familj | Ämne | Lean | Kod |
| --- | --- | --- | --- |
| 140. [Memory–sample lower bounds for noiseless Gaussian regression](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Localization-costs-and-information-growth-for-exact-Gaussian-observations-September-27-2026) | Theoretical computer science | huvudresultat | nej |
| 141. [Existential–universal real sentences in the counting hierarchy](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Existential-universal-real-sentences-in-the-counting-hierarchy-October-4-2026) | Theoretical computer science | nej | nej |
| 142. [Deterministic polynomial factorization over prime fields](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Deterministic-Polynomial-Factorization-over-Prime-Fields-October-4-2026) | Theoretical computer science | nej | nej |

- Familj 140: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 141: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 142: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).

## Begränsningar

- Oraklet läser bara sammanfattningar, inte hela artiklar, och högst tio per dag i den nuvarande budgeten.
- Fynd är modellens tolkning med ordagranna citat; citaten kontrolleras, men tolkningen är inte granskad av en människa.
- Hypoteser, granskningskö och nyhetskontroll är förslag till vidare granskning, inte resultat.

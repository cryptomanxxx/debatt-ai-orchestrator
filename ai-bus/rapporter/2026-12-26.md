# Professor Oraklets dag – 2026-12-26

*Skriven automatiskt av Oraklets dagliga litteraturforskning. Siffrorna kommer från sparade rapporter, inte från en modells egen sammanfattning. Kandidater och hypoteser är overifierade; inget här påstår en ny vetenskaplig upptäckt.*

## Sammanfattning

- **Fält i dag:** Kausal inferens (sökfråga: causal inference machine learning)
- **Litteratur:** 30 träffar hittade, 9 sammanfattningar arkiverade, 4 sammanfattningar analyserade, 10 citerade fynd. Modellanrop: 6 av 14.
- **Ny hypoteskandidat:** 1; granskningskö med 3 förslag till studier
- **Problem Bank:** 0 nya problem registrerade automatiskt, 0 väntar på ditt godkännande
- **Experiment senaste dygnet:** 1 körningar, 2 av 3 fall godkända
- **Dagens artikel:** ingen i dag (texten hänvisade till underlag som inte finns; tidigare utkast avvisades: texten överdrev vad verifieringen visar, ordet "bevis"; texten hänvisade till underlag som inte finns)
- **OpenAI:s matematiksamling:** familj 158, 159, 160 (plats 154 av 373, varv 1); ingen läsning godkänd (ingen läsning godkändes)

## Litteratur

Pipelinen: delvis slutförd.

| Artikel | Status | Fynd |
| --- | --- | --- |
| Text-assisted conformal causal inference for randomized trials with missing outcomes | summarized | 3 |
| Causal ML: Python package for causal inference machine learning | summarized | 1 |
| Estimation of surface NO2 concentrations over China and elucidation of NO2 pollution driving factors via causal inference machine learning model | unavailable | 0 |
| Causal-inference machine learning reveals the drivers of China's 2022 ozone rebound | summarized | 3 |
| Applied Statistics and Machine Learning for Social Science Research | insufficient\_evidence | 0 |
| Adjusting for Confounders with Text: Challenges and an Empirical Evaluation Framework for Causal Inference | summarized | 3 |

### Utdrag ur fynden

- **method:** Developed a conformal causal inference framework that uses text covariates to build prediction intervals for individual treatment effects in randomized trials with missing outcomes. *(Text-assisted conformal causal inference for randomized trials with missing outcomes)*
- **method:** Proposed two algorithms: one for individuals with observed treatment and outcome data, and another for individuals with only baseline covariates. *(Text-assisted conformal causal inference for randomized trials with missing outcomes)*
- **result:** Simulation studies show that adding text improves coverage when predicting outcome missingness and shortens prediction sets when providing prognostic information, especially in larger trials. *(Text-assisted conformal causal inference for randomized trials with missing outcomes)*
- **method:** Causal ML provides uplift modeling and causal inference methods using machine learning algorithms. *(Causal ML: Python package for causal inference machine learning)*
- **method:** Used integrated analysis of monitoring, satellite, and reanalysis data with explainable machine learning and causal inference. *(Causal-inference machine learning reveals the drivers of China's 2022 ozone rebound)*
- **result:** Elevated temperature and solar radiation explained 57% of the ozone increase. *(Causal-inference machine learning reveals the drivers of China's 2022 ozone rebound)*
- **limitation:** Chemical transport models are computationally intensive, and machine learning struggles with confounding and causality. *(Causal-inference machine learning reveals the drivers of China's 2022 ozone rebound)*
- **method:** Proposes an empirical evaluation framework consisting of five real‑world tasks for causal inference with text. *(Adjusting for Confounders with Text: Challenges and an Empirical Evaluation Framework for Causal Inf)*

## Hypoteskandidat

**Fråga:** Does adjusting for an identified confounder recover a causal effect that the unadjusted association misstates?

**Hypotes:** The proposed intervention changes the measured outcome relative to a matched baseline; the direction and magnitude remain to be tested.

Underlag: 3 artiklar, 0 rapporterade begränsningar att granska. Status: overifierad, inget experiment kört.

## Granskningskö (agentisk trädsökning)

Status: granskningskö skapad.

| # | Gren | Hypotes |
| --- | --- | --- |
| 1 | candidate | The proposed intervention changes the measured outcome relative to a matched baseline; the direction and magnitude remain to be tested. |
| 2 | null-test | Test whether the candidate intervention fails to improve the primary outcome over a matched baseline under pre-registered held-out conditions. |
| 3 | replication | Test whether the candidate intervention changes the primary outcome relative to a matched baseline on independent held-out data. |

## Nyhetskontroll (citeringsgraf)

möjlig överlappning hittad; 10 senare verk att granska. Att inget hittas inom budgeten bevisar inte att idén är ny.

- A Comprehensive Review and Tutorial on Confounding Adjustment Methods for Estimating Treatment Effects Using Observational Data (2024)
- Causal Effect Estimation using identifiable Variational AutoEncoder with Latent Confounders and Post-Treatment Variables (2024)
- Covariate selection and adjustment for efficacy and safety endpoints in indirect comparative effectiveness analyses of CAR-T-cell therapies for large B-cell lymphoma: a systematic review (2026)
- Sensitivity Analyses Toolkit and the E-Value Framework: A Practical Approach for Assessing Unmeasured Confounding in Observational Studies (Motivated by Using the E-Value to Assess the Potential Effec (2026)
- Quantized Factor Identifiable Causal Effect Variational Autoencoder (2025)

## Problem Bank

- `oraklet-dowhy-backdoor-001` → `dowhy-backdoor`: redan registrerad. Litteratur: Does adjusting for an identified confounder recover a causal effect that the unadjusted association misstates? (1 artiklar)

Registrerade problem erbjuds den dagliga labbkörningen, som kan välja att arbeta på dem.

## Experiment senaste dygnet

| Experiment | Seed | Status | Godkända fall | Rak fråga (labbet/rak) |
| --- | --- | --- | --- | --- |
| rankscreen-consistency | 20261227 | failed | 2 av 3 | – |

## Kunskapsminne (VEM-Sci)

Från de senaste 75 körningarna med register (högst 200): 82 preliminärt stödda, 17 avvisade och 25 olösta påståenden. Labbets planering ser samma register och prioriterar där påståenden inte höll eller belägg saknas.

| Experiment | Stödda | Avvisade | Olösta (avstått / utan svar) | Vanligaste felorsaker | Lärprioritet |
| --- | --- | --- | --- | --- | --- |
| act-map-design | 1 | 1 | 16 (1 / 15) | svaret klipptes vid tokengränsen ×15; fel minsta antal ingrepp ×1 | 0.90 |
| act-map-tree | 6 | 0 | 3 (1 / 2) | svaret klipptes vid tokengränsen (nivå 4) ×2 | 0.36 |
| rankscreen-consistency | 33 | 14 | 0 (0 / 0) | avvisat av verifieraren ×14 | 0.31 |
| act-map-transfer | 21 | 1 | 6 (2 / 4) | svaret klipptes vid tokengränsen (nivå 4) ×3; ingreppen täckte inte roten och mediatorn ×1 | 0.27 |
| dowhy-backdoor | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| sympy-quadratic | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| act-map-budget | 4 | 0 | 0 (0 / 0) | – | 0.17 |
| rankscreen-rank-deficit | 11 | 1 | 0 (0 / 0) | avvisat av verifieraren ×1 | 0.14 |

"Preliminärt stött" gäller bara det testade fallet och dess verifierare, aldrig etablerad vetenskap.

## DeepRAP-mått

Från 75 sparade labbkörningar med VEM-Sci-register (högst 200). Bara experimentens egna oberoende verifierare avgör; varje siffra visas med sitt underlag. Få fall ger stor osäkerhet.

| Förmåga | Mått | Värde | Underlag |
| --- | --- | --- | --- |
| Resonemang | Påståenden som höll vid verifiering | 83 % | 82 stödda, 17 avvisade |
| Resonemang | Olösta (avstått / utan svar) | 25 (4 / 21) | 124 påståenden |
| Resonemang | Kalibrering: angiven säkerhet mot andel rätt (Brier) | 99 % mot 83 % (0.172) | 104 fall |
| Abstraktion | ACT-MAP direkt: rätt beslut | 83 % | 19 av 23; per nivå 2: 8/8, 3: 7/8, 4: 4/7 |
| Abstraktion | ACT-MAP trädsökning v1: rätt beslut | 50 % | 1 av 2; per nivå 3: 1/1, 4: 0/1 |
| Abstraktion | ACT-MAP trädsökning: rätt beslut | 86 % | 6 av 7; per nivå 3: 4/4, 4: 2/3 |
| Abstraktion | ACT-MAP två ingrepp: rätt beslut | 100 % | 4 av 4; per nivå 2: 4/4 |
| Abstraktion | ACT-MAP egen mekanism: rätt beslut | 100 % | 2 av 2; per nivå 3: 2/2 |
| Abstraktion | Felaktigt godkända överföringar | 0 | alla ACT-MAP-fall |
| Planering | Ingrepp per rätt fall: Oraklet mot uppräkningsbaslinjen | 2.8438 mot 2.5938 | 32 fall där båda hade rätt |
| Planering | Två ingrepp: det andra fullbordade täckningen | 100 % | 4 av 4 fall där det var möjligt |
| Planering | Planeringen valde högsta lärprioritet | 23 av 63 | körningar planerade med minnet; relativ placering i snitt 0.4697 (0 = högst), 6 val av obeprövat experiment |

## OpenAI:s matematiksamling

Oraklet läser tre resultatfamiljer om dagen ur [openai/math](https://github.com/openai/math), i katalogens ordning ([research/openai-math/katalog.json](https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/main/research/openai-math/katalog.json)). Samlingen är rådata från en ej släppt modell; resultaten är ogranskade påståenden. Citaten är kontrollerade ordagrant mot familjens sammanfattning, men resten är Oraklets tolkning och inte granskad.

| Familj | Ämne | Lean | Kod |
| --- | --- | --- | --- |
| 158. [The Euclidean plane cannot be colored with five colors](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/The-Euclidean-plane-is-not-five-colorable-September-23-2026) | Combinatorics | huvudresultat | nej |
| 159. [Erdős’s reciprocal-sum conjecture and quasipolynomial Szemerédi bounds](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Quasipolynomial-Bounds-for-Arithmetic-Progressions-September-23-2026) | Combinatorics | delvis | nej |
| 160. [Superexponential van der Waerden numbers](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Quantitative-Superexponential-Bounds-for-van-der-Waerden-Numbers-September-23-2026) | Combinatorics | huvudresultat | nej |

- Familj 158: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 159: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 160: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).

## Begränsningar

- Oraklet läser bara sammanfattningar, inte hela artiklar, och högst tio per dag i den nuvarande budgeten.
- Fynd är modellens tolkning med ordagranna citat; citaten kontrolleras, men tolkningen är inte granskad av en människa.
- Hypoteser, granskningskö och nyhetskontroll är förslag till vidare granskning, inte resultat.

# Professor Oraklets dag – 2026-12-10

*Skriven automatiskt av Oraklets dagliga litteraturforskning. Siffrorna kommer från sparade rapporter, inte från en modells egen sammanfattning. Kandidater och hypoteser är overifierade; inget här påstår en ny vetenskaplig upptäckt.*

## Sammanfattning

- **Fält i dag:** Kausal inferens (sökfråga: causal inference machine learning)
- **Litteratur:** 30 träffar hittade, 8 sammanfattningar arkiverade, 9 sammanfattningar analyserade, 22 citerade fynd. Modellanrop: 5 av 14.
- **Ny hypoteskandidat:** 1
- **Problem Bank:** 0 nya problem registrerade automatiskt, 0 väntar på ditt godkännande
- **Experiment senaste dygnet:** 1 körningar, 0 av 1 fall godkända
- **Dagens artikel:** [Hur väl Oraklets resonemang håller](artiklar/2026-12-10.md)
- **OpenAI:s matematiksamling:** familj 109, 110, 111 (plats 106 av 373, varv 1); ingen läsning godkänd (ingen läsning godkändes)

## Litteratur

Pipelinen: delvis slutförd.

| Artikel | Status | Fynd |
| --- | --- | --- |
| TS-ICL v2: A Continuous Time Series Foundation Model for Forecasting, Imputation and Classification | summarized | 2 |
| Causal ML: Python package for causal inference machine learning | summarized | 1 |
| Estimation of surface NO2 concentrations over China and elucidation of NO2 pollution driving factors via causal inference machine learning model | unavailable | 0 |
| The Block Boundary Curse: How Block Diffusion Language Models Bring Back the Reversal Curse | summarized | 3 |
| Causal-inference machine learning reveals the drivers of China's 2022 ozone rebound | summarized | 3 |
| Integrated machine learning and causal inference reveal CHRDL1 as a diagnostic and functional biomarker in NSCLC | summarized | 3 |
| Machine learning-causal inference based on multi-omics data reveals the association of altered gut bacteria and bile acid metabolism with neonatal jaundice | summarized | 3 |
| Machine Learning in Causal Inference: Application in Pharmacovigilance | summarized | 3 |
| Machine learning and causal inference applied to the gut metagenome-metabolome axis reveals a link between neonatal jaundice and autism spectrum disorder | summarized | 3 |
| Recent Developments in Causal Inference and Machine Learning | summarized | 1 |

### Utdrag ur fynden

- **method:** TS-ICL v2 uses a simplified channel‑independent encoder and a regressor attending across time and variates, trained with a larger synthetic prior and a new causal covariate generator. *(TS-ICL v2: A Continuous Time Series Foundation Model for Forecasting, Imputation and Classification)*
- **result:** TS-ICL v2 sets a new state‑of‑the‑art for zero‑shot imputation. *(TS-ICL v2: A Continuous Time Series Foundation Model for Forecasting, Imputation and Classification)*
- **method:** Causal ML provides uplift modeling and causal inference methods using machine learning algorithms. *(Causal ML: Python package for causal inference machine learning)*
- **method:** Introduces FoldBlock, a fine‑tuning approach that mixes unchanged documents with single‑stream reverse views and folds shuffled later sentences before a heavily masked target block. *(The Block Boundary Curse: How Block Diffusion Language Models Bring Back the Reversal Curse)*
- **result:** Cross‑block reversal accuracy collapses, dropping from 68‑82% within a block to at most 0.8% when facts span blocks. *(The Block Boundary Curse: How Block Diffusion Language Models Bring Back the Reversal Curse)*
- **result:** FoldBlock substantially improves reverse recall on six benchmarks, raising it from 0.8‑5.3% to 55.7‑63.1% and surpassing native‑mask baselines while preserving forward recall. *(The Block Boundary Curse: How Block Diffusion Language Models Bring Back the Reversal Curse)*
- **method:** Used integrated analysis of monitoring, satellite, and reanalysis data with explainable machine learning and causal inference. *(Causal-inference machine learning reveals the drivers of China's 2022 ozone rebound)*
- **result:** Elevated temperature and solar radiation explained 57% of the ozone increase. *(Causal-inference machine learning reveals the drivers of China's 2022 ozone rebound)*

## Hypoteskandidat

**Fråga:** Does adjusting for an identified confounder recover a causal effect that the unadjusted association misstates?

**Hypotes:** The proposed intervention changes the measured outcome relative to a matched baseline; the direction and magnitude remain to be tested.

Underlag: 2 artiklar, 0 rapporterade begränsningar att granska. Status: overifierad, inget experiment kört.

## Granskningskö (agentisk trädsökning)

Status: kräver verifiering.

## Nyhetskontroll (citeringsgraf)

möjlig överlappning hittad; 10 senare verk att granska. Att inget hittas inom budgeten bevisar inte att idén är ny.

- A Comprehensive Review and Tutorial on Confounding Adjustment Methods for Estimating Treatment Effects Using Observational Data (2024)
- Causal Effect Estimation using identifiable Variational AutoEncoder with Latent Confounders and Post-Treatment Variables (2024)
- Covariate selection and adjustment for efficacy and safety endpoints in indirect comparative effectiveness analyses of CAR-T-cell therapies for large B-cell lymphoma: a systematic review (2026)
- Quantized Factor Identifiable Causal Effect Variational Autoencoder (2025)
- TLRNet: Estimating Individual Treatment Effect based on Local Information and Single Learner Structure (2026)

## Problem Bank

- `oraklet-dowhy-backdoor-001` → `dowhy-backdoor`: redan registrerad. Litteratur: Does adjusting for an identified confounder recover a causal effect that the unadjusted association misstates? (3 artiklar)
- `oraklet-ratfit-baseline-001` → `ratfit-baseline`: redan registrerad. Litteratur: Does targeted measurement selection reduce incorrect symbolic hypotheses? (1 artiklar)
- `oraklet-ratfit-feedback-001` → `ratfit-feedback`: redan registrerad. Litteratur: Does targeted measurement selection reduce incorrect symbolic hypotheses? (1 artiklar)

Registrerade problem erbjuds den dagliga labbkörningen, som kan välja att arbeta på dem.

## Experiment senaste dygnet

| Experiment | Seed | Status | Godkända fall | Rak fråga (labbet/rak) |
| --- | --- | --- | --- | --- |
| act-map-design | 20261209 | failed | 0 av 1 | – |

## Oraklets egna experiment

Experiment som Oraklet själv utformade (`act-map-design`): en egen orsaksmekanism som deklarativ specifikation, en förregistrerad förutsägelse om dess identifierbarhet, och undersökningen när labbet gömt mekanismen i okända system. Förutsägelsen avgörs av labbets uppräkning, undersökningen av evidensgrinden; inget av det är Oraklets eget omdöme.

### act-map-design, seed 20261209

Ingen giltig mekanism (spec:truncated); inget påstående prövades.

## Kunskapsminne (VEM-Sci)

Från de senaste 58 körningarna med register (högst 200): 64 preliminärt stödda, 14 avvisade och 19 olösta påståenden. Labbets planering ser samma register och prioriterar där påståenden inte höll eller belägg saknas.

| Experiment | Stödda | Avvisade | Olösta (avstått / utan svar) | Vanligaste felorsaker | Lärprioritet |
| --- | --- | --- | --- | --- | --- |
| act-map-design | 1 | 1 | 11 (1 / 10) | svaret klipptes vid tokengränsen ×10; fel minsta antal ingrepp ×1 | 0.87 |
| act-map-tree | 4 | 0 | 3 (1 / 2) | svaret klipptes vid tokengränsen (nivå 4) ×2 | 0.44 |
| rankscreen-consistency | 29 | 12 | 0 (0 / 0) | avvisat av verifieraren ×12 | 0.30 |
| act-map-transfer | 16 | 1 | 5 (2 / 3) | svaret klipptes vid tokengränsen (nivå 4) ×2; ingreppen täckte inte roten och mediatorn ×1 | 0.29 |
| act-map-budget | 2 | 0 | 0 (0 / 0) | – | 0.25 |
| dowhy-backdoor | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| sympy-quadratic | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| rankscreen-rank-deficit | 6 | 0 | 0 (0 / 0) | – | 0.13 |

"Preliminärt stött" gäller bara det testade fallet och dess verifierare, aldrig etablerad vetenskap.

## DeepRAP-mått

Från 58 sparade labbkörningar med VEM-Sci-register (högst 200). Bara experimentens egna oberoende verifierare avgör; varje siffra visas med sitt underlag. Få fall ger stor osäkerhet.

| Förmåga | Mått | Värde | Underlag |
| --- | --- | --- | --- |
| Resonemang | Påståenden som höll vid verifiering | 82 % | 64 stödda, 14 avvisade |
| Resonemang | Olösta (avstått / utan svar) | 19 (4 / 15) | 97 påståenden |
| Resonemang | Kalibrering: angiven säkerhet mot andel rätt (Brier) | 99 % mot 82 % (0.1794) | 83 fall |
| Abstraktion | ACT-MAP direkt: rätt beslut | 82 % | 14 av 17; per nivå 2: 6/6, 3: 5/6, 4: 3/5 |
| Abstraktion | ACT-MAP trädsökning v1: rätt beslut | 50 % | 1 av 2; per nivå 3: 1/1, 4: 0/1 |
| Abstraktion | ACT-MAP trädsökning: rätt beslut | 80 % | 4 av 5; per nivå 3: 3/3, 4: 1/2 |
| Abstraktion | ACT-MAP två ingrepp: rätt beslut | 100 % | 2 av 2; per nivå 2: 2/2 |
| Abstraktion | ACT-MAP egen mekanism: rätt beslut | 100 % | 2 av 2; per nivå 3: 2/2 |
| Abstraktion | Felaktigt godkända överföringar | 0 | alla ACT-MAP-fall |
| Planering | Ingrepp per rätt fall: Oraklet mot uppräkningsbaslinjen | 2.913 mot 2.6522 | 23 fall där båda hade rätt |
| Planering | Två ingrepp: det andra fullbordade täckningen | 100 % | 2 av 2 fall där det var möjligt |
| Planering | Planeringen valde högsta lärprioritet | 18 av 47 | körningar planerade med minnet; relativ placering i snitt 0.4481 (0 = högst), 6 val av obeprövat experiment |

## OpenAI:s matematiksamling

Oraklet läser tre resultatfamiljer om dagen ur [openai/math](https://github.com/openai/math), i katalogens ordning ([research/openai-math/katalog.json](https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/main/research/openai-math/katalog.json)). Samlingen är rådata från en ej släppt modell; resultaten är ogranskade påståenden. Citaten är kontrollerade ordagrant mot familjens sammanfattning, men resten är Oraklets tolkning och inte granskad.

| Familj | Ämne | Lean | Kod |
| --- | --- | --- | --- |
| 109. [Integer multiplication below $\`n\\log n\`$](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Integer-multiplication-below-n-log-n-September-23-2026) | Theoretical computer science | nej | nej |
| 110. [Optimal-order randomized k-server on arbitrary metrics](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Squared-logarithmic-randomized-k-server-on-arbitrary-metrics-September-24-2026) | Theoretical computer science | delvis | nej |
| 111. [One-sample matroid prophet inequalities against an almighty adversary](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/One-Sample-Suffices-for-Matroid-Prophet-Inequalities-against-an-Almighty-Adversary-September-23-2026) | Theoretical computer science | delvis | nej |

- Familj 109: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 110: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 111: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).

## Begränsningar

- Oraklet läser bara sammanfattningar, inte hela artiklar, och högst tio per dag i den nuvarande budgeten.
- Fynd är modellens tolkning med ordagranna citat; citaten kontrolleras, men tolkningen är inte granskad av en människa.
- Hypoteser, granskningskö och nyhetskontroll är förslag till vidare granskning, inte resultat.

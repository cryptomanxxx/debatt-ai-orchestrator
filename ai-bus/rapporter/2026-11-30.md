# Professor Oraklets dag – 2026-11-30

*Skriven automatiskt av Oraklets dagliga litteraturforskning. Siffrorna kommer från sparade rapporter, inte från en modells egen sammanfattning. Kandidater och hypoteser är overifierade; inget här påstår en ny vetenskaplig upptäckt.*

## Sammanfattning

- **Fält i dag:** Kausal inferens (sökfråga: causal inference machine learning)
- **Litteratur:** 20 träffar hittade, 10 sammanfattningar arkiverade, 10 sammanfattningar analyserade, 27 citerade fynd. Modellanrop: 7 av 14.
- **Ny hypoteskandidat:** 1
- **Problem Bank:** 0 nya problem registrerade automatiskt, 0 väntar på ditt godkännande
- **Experiment senaste dygnet:** 1 körningar, 0 av 0 fall godkända
- **Dagens artikel:** ingen i dag (texten hänvisade till underlag som inte finns; tidigare utkast avvisades: texten hänvisade till underlag som inte finns; svaret saknade avsnitt)
- **OpenAI:s matematiksamling:** familj 079, 080, 081 (plats 76 av 373, varv 1); ingen läsning godkänd (ingen läsning godkändes)

## Litteratur

Pipelinen: delvis slutförd.

| Artikel | Status | Fynd |
| --- | --- | --- |
| Parallel-Parallel Speculative Decoding | summarized | 3 |
| Causal ML: Python package for causal inference machine learning | summarized | 1 |
| A Masked Future Is Not a Hidden Future: Keeping MXFP8 Attention Causal | summarized | 2 |
| Causal-inference machine learning reveals the drivers of China's 2022 ozone rebound | summarized | 3 |
| Sequential Cross Mapping for Dynamical Causal Inference and Critical Early Warning | summarized | 3 |
| Integrated machine learning and causal inference reveal CHRDL1 as a diagnostic and functional biomarker in NSCLC | summarized | 3 |
| Machine learning-causal inference based on multi-omics data reveals the association of altered gut bacteria and bile acid metabolism with neonatal jaundice | summarized | 3 |
| Machine Learning in Causal Inference: Application in Pharmacovigilance | summarized | 3 |
| Machine learning and causal inference applied to the gut metagenome-metabolome axis reveals a link between neonatal jaundice and autism spectrum disorder | summarized | 3 |
| Explainable machine learning and causal inference reveal habitat-specific environmental and functional-trait drivers of zooplankton biodiversity in a karst rive | summarized | 3 |

### Utdrag ur fynden

- **method:** Introduces PaPaSpec decoding that runs a multi‑layer latent‑conditioned parallel drafter concurrently with verification to hide drafting latency. *(Parallel-Parallel Speculative Decoding)*
- **result:** PaPaSpec speeds up autoregressive generation by 3.44‑5.98× on average (19‑31% faster than DFlash and 9‑18% faster than D‑PACE) across seven benchmarks. *(Parallel-Parallel Speculative Decoding)*
- **limitation:** Prior latent‑conditioning approaches require sequential drafting and verification, making drafting latency a critical bottleneck. *(Parallel-Parallel Speculative Decoding)*
- **method:** Causal ML provides uplift modeling and causal inference methods using machine learning algorithms. *(Causal ML: Python package for causal inference machine learning)*
- **result:** Reduces full-sequence vs prefix token disagreement from 0.416% to 0.021% on Qwen3-4B-Base 32K context. *(A Masked Future Is Not a Hidden Future: Keeping MXFP8 Attention Causal)*
- **limitation:** Sharing quantization scales across tokens can break causality. *(A Masked Future Is Not a Hidden Future: Keeping MXFP8 Attention Causal)*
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

Registrerade problem erbjuds den dagliga labbkörningen, som kan välja att arbeta på dem.

## Experiment senaste dygnet

| Experiment | Seed | Status | Godkända fall | Rak fråga (labbet/rak) |
| --- | --- | --- | --- | --- |
| act-map-design | 20261130 | driftfel | 0 av 0 | – |

## Kunskapsminne (VEM-Sci)

Från de senaste 50 körningarna med register (högst 200): 56 preliminärt stödda, 14 avvisade och 14 olösta påståenden. Labbets planering ser samma register och prioriterar där påståenden inte höll eller belägg saknas.

| Experiment | Stödda | Avvisade | Olösta (avstått / utan svar) | Vanligaste felorsaker | Lärprioritet |
| --- | --- | --- | --- | --- | --- |
| act-map-design | 1 | 1 | 7 (1 / 6) | svaret klipptes vid tokengränsen ×6; fel minsta antal ingrepp ×1 | 0.82 |
| act-map-tree | 4 | 0 | 3 (1 / 2) | svaret klipptes vid tokengränsen (nivå 4) ×2 | 0.44 |
| rankscreen-consistency | 23 | 12 | 0 (0 / 0) | avvisat av verifieraren ×12 | 0.35 |
| act-map-transfer | 14 | 1 | 4 (2 / 2) | ingreppen täckte inte roten och mediatorn ×1; interventions angav inte en egen målvariabel för vart och ett av de tre ingreppen (nivå 3) ×1 | 0.29 |
| act-map-budget | 2 | 0 | 0 (0 / 0) | – | 0.25 |
| dowhy-backdoor | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| sympy-quadratic | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| rankscreen-rank-deficit | 6 | 0 | 0 (0 / 0) | – | 0.13 |

"Preliminärt stött" gäller bara det testade fallet och dess verifierare, aldrig etablerad vetenskap.

## DeepRAP-mått

Från 50 sparade labbkörningar med VEM-Sci-register (högst 200). Bara experimentens egna oberoende verifierare avgör; varje siffra visas med sitt underlag. Få fall ger stor osäkerhet.

| Förmåga | Mått | Värde | Underlag |
| --- | --- | --- | --- |
| Resonemang | Påståenden som höll vid verifiering | 80 % | 56 stödda, 14 avvisade |
| Resonemang | Olösta (avstått / utan svar) | 14 (4 / 10) | 84 påståenden |
| Resonemang | Kalibrering: angiven säkerhet mot andel rätt (Brier) | 99 % mot 80 % (0.1985) | 75 fall |
| Abstraktion | ACT-MAP direkt: rätt beslut | 86 % | 12 av 14; per nivå 2: 5/5, 3: 4/5, 4: 3/4 |
| Abstraktion | ACT-MAP trädsökning v1: rätt beslut | 50 % | 1 av 2; per nivå 3: 1/1, 4: 0/1 |
| Abstraktion | ACT-MAP trädsökning: rätt beslut | 80 % | 4 av 5; per nivå 3: 3/3, 4: 1/2 |
| Abstraktion | ACT-MAP två ingrepp: rätt beslut | 100 % | 2 av 2; per nivå 2: 2/2 |
| Abstraktion | ACT-MAP egen mekanism: rätt beslut | 100 % | 2 av 2; per nivå 3: 2/2 |
| Abstraktion | Felaktigt godkända överföringar | 0 | alla ACT-MAP-fall |
| Planering | Ingrepp per rätt fall: Oraklet mot uppräkningsbaslinjen | 2.9048 mot 2.7143 | 21 fall där båda hade rätt |
| Planering | Två ingrepp: det andra fullbordade täckningen | 100 % | 2 av 2 fall där det var möjligt |
| Planering | Planeringen valde högsta lärprioritet | 14 av 39 | körningar planerade med minnet; relativ placering i snitt 0.4661 (0 = högst), 6 val av obeprövat experiment |

## OpenAI:s matematiksamling

Oraklet läser tre resultatfamiljer om dagen ur [openai/math](https://github.com/openai/math), i katalogens ordning ([research/openai-math/katalog.json](https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/main/research/openai-math/katalog.json)). Samlingen är rådata från en ej släppt modell; resultaten är ogranskade påståenden. Citaten är kontrollerade ordagrant mot familjens sammanfattning, men resten är Oraklets tolkning och inte granskad.

| Familj | Ämne | Lean | Kod |
| --- | --- | --- | --- |
| 079. [Local smoothing for the Euclidean wave equation](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Critical-local-smoothing-for-the-three-dimensional-wave-equation-September-24-2026) | Real and complex analysis | huvudresultat | nej |
| 080. [The exact Sobolev endpoint for Schrödinger convergence](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Endpoint-convergence-for-the-planar-Schrodinger-equation-September-24-2026) | Real and complex analysis | nej | nej |
| 081. [Riesz transforms and rectifiability in higher codimension](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Riesz-transforms-and-uniform-rectifiability-in-higher-codimension-September-24-2026) | Real and complex analysis | huvudresultat | nej |

- Familj 079: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 080: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 081: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).

## Begränsningar

- Oraklet läser bara sammanfattningar, inte hela artiklar, och högst tio per dag i den nuvarande budgeten.
- Fynd är modellens tolkning med ordagranna citat; citaten kontrolleras, men tolkningen är inte granskad av en människa.
- Hypoteser, granskningskö och nyhetskontroll är förslag till vidare granskning, inte resultat.

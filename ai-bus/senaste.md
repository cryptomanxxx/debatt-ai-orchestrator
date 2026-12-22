# Professor Oraklets dag – 2026-12-22

*Skriven automatiskt av Oraklets dagliga litteraturforskning. Siffrorna kommer från sparade rapporter, inte från en modells egen sammanfattning. Kandidater och hypoteser är overifierade; inget här påstår en ny vetenskaplig upptäckt.*

## Sammanfattning

- **Fält i dag:** Kausal inferens (sökfråga: causal inference machine learning)
- **Litteratur:** 20 träffar hittade, 10 sammanfattningar arkiverade, 10 sammanfattningar analyserade, 26 citerade fynd. Modellanrop: 6 av 14.
- **Ny hypoteskandidat:** 1; granskningskö med 6 förslag till studier
- **Problem Bank:** 0 nya problem registrerade automatiskt, 0 väntar på ditt godkännande
- **Experiment senaste dygnet:** 1 körningar, 0 av 1 fall godkända
- **Dagens artikel:** [Hur väl Oraklets resonemang håller](artiklar/2026-12-22.md)
- **OpenAI:s matematiksamling:** familj 146, 147, 148 (plats 142 av 373, varv 1); 2 av 3 läsningar godkända

## Litteratur

Pipelinen: delvis slutförd.

| Artikel | Status | Fynd |
| --- | --- | --- |
| Causal ML: Python package for causal inference machine learning | summarized | 1 |
| Task Identity Lives in a Subspace: Parameter-Free Routing and Geometry-Managed Expert Allocation for Continual Learning of Language Models | summarized | 3 |
| Behavior-Aware Task-State Conditioning for Robust Cross-Session Neural Decoding | summarized | 3 |
| Causal-inference machine learning reveals the drivers of China's 2022 ozone rebound | summarized | 3 |
| Causal inference for ship speed-fuel elasticity: Engine rpm as an instrumental variable and counterfactual audit of fuel models | summarized | 3 |
| Integrated machine learning and causal inference reveal CHRDL1 as a diagnostic and functional biomarker in NSCLC | summarized | 3 |
| Machine learning-causal inference based on multi-omics data reveals the association of altered gut bacteria and bile acid metabolism with neonatal jaundice | summarized | 3 |
| Machine Learning in Causal Inference: Application in Pharmacovigilance | summarized | 3 |
| Machine learning and causal inference applied to the gut metagenome-metabolome axis reveals a link between neonatal jaundice and autism spectrum disorder | summarized | 3 |
| Recent Developments in Causal Inference and Machine Learning | summarized | 1 |

### Utdrag ur fynden

- **method:** Causal ML provides uplift modeling and causal inference methods using machine learning algorithms. *(Causal ML: Python package for causal inference machine learning)*
- **method:** Each task occupies a low‑rank subspace in the frozen model’s hidden states, providing a strong task identifier. *(Task Identity Lives in a Subspace: Parameter-Free Routing and Geometry-Managed Expert Allocation for)*
- **method:** Test inputs are routed to the task whose subspace best fits, using a router with no trained parameters. *(Task Identity Lives in a Subspace: Parameter-Free Routing and Geometry-Managed Expert Allocation for)*
- **result:** The router selects the correct expert for 98.3% of inputs and achieves 82.3% average accuracy with only 0.2 points of forgetting. *(Task Identity Lives in a Subspace: Parameter-Free Routing and Geometry-Managed Expert Allocation for)*
- **method:** Introduces a Behavior-Aware Task-State (BAT) Encoder that creates a compact trial-state representation preserving task-space semantics. *(Behavior-Aware Task-State Conditioning for Robust Cross-Session Neural Decoding)*
- **result:** Neural BAT attains the highest mean performance on single-session benchmarks and strong held-out performance versus alignment and pretraining baselines, with a favorable performance‑parameter trade‑off. *(Behavior-Aware Task-State Conditioning for Robust Cross-Session Neural Decoding)*
- **result:** The BAT Encoder, used as a plug‑in, improves held-out performance across all backbone‑subject combinations and complements neural‑data pretraining. *(Behavior-Aware Task-State Conditioning for Robust Cross-Session Neural Decoding)*
- **method:** Used integrated analysis of monitoring, satellite, and reanalysis data with explainable machine learning and causal inference. *(Causal-inference machine learning reveals the drivers of China's 2022 ozone rebound)*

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
| act-map-design | 20261222 | failed | 0 av 1 | – |

## Oraklets egna experiment

Experiment som Oraklet själv utformade (`act-map-design`): en egen orsaksmekanism som deklarativ specifikation, en förregistrerad förutsägelse om dess identifierbarhet, och undersökningen när labbet gömt mekanismen i okända system. Förutsägelsen avgörs av labbets uppräkning, undersökningen av evidensgrinden; inget av det är Oraklets eget omdöme.

### act-map-design, seed 20261222

Ingen giltig mekanism (spec:truncated); inget påstående prövades.

## Kunskapsminne (VEM-Sci)

Från de senaste 71 körningarna med register (högst 200): 75 preliminärt stödda, 15 avvisade och 25 olösta påståenden. Labbets planering ser samma register och prioriterar där påståenden inte höll eller belägg saknas.

| Experiment | Stödda | Avvisade | Olösta (avstått / utan svar) | Vanligaste felorsaker | Lärprioritet |
| --- | --- | --- | --- | --- | --- |
| act-map-design | 1 | 1 | 16 (1 / 15) | svaret klipptes vid tokengränsen ×15; fel minsta antal ingrepp ×1 | 0.90 |
| act-map-tree | 6 | 0 | 3 (1 / 2) | svaret klipptes vid tokengränsen (nivå 4) ×2 | 0.36 |
| rankscreen-consistency | 31 | 13 | 0 (0 / 0) | avvisat av verifieraren ×13 | 0.30 |
| act-map-transfer | 18 | 1 | 6 (2 / 4) | svaret klipptes vid tokengränsen (nivå 4) ×3; ingreppen täckte inte roten och mediatorn ×1 | 0.30 |
| dowhy-backdoor | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| sympy-quadratic | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| act-map-budget | 4 | 0 | 0 (0 / 0) | – | 0.17 |
| rankscreen-rank-deficit | 9 | 0 | 0 (0 / 0) | – | 0.09 |

"Preliminärt stött" gäller bara det testade fallet och dess verifierare, aldrig etablerad vetenskap.

## DeepRAP-mått

Från 71 sparade labbkörningar med VEM-Sci-register (högst 200). Bara experimentens egna oberoende verifierare avgör; varje siffra visas med sitt underlag. Få fall ger stor osäkerhet.

| Förmåga | Mått | Värde | Underlag |
| --- | --- | --- | --- |
| Resonemang | Påståenden som höll vid verifiering | 83 % | 75 stödda, 15 avvisade |
| Resonemang | Olösta (avstått / utan svar) | 25 (4 / 21) | 115 påståenden |
| Resonemang | Kalibrering: angiven säkerhet mot andel rätt (Brier) | 99 % mot 83 % (0.1673) | 95 fall |
| Abstraktion | ACT-MAP direkt: rätt beslut | 80 % | 16 av 20; per nivå 2: 7/7, 3: 6/7, 4: 3/6 |
| Abstraktion | ACT-MAP trädsökning v1: rätt beslut | 50 % | 1 av 2; per nivå 3: 1/1, 4: 0/1 |
| Abstraktion | ACT-MAP trädsökning: rätt beslut | 86 % | 6 av 7; per nivå 3: 4/4, 4: 2/3 |
| Abstraktion | ACT-MAP två ingrepp: rätt beslut | 100 % | 4 av 4; per nivå 2: 4/4 |
| Abstraktion | ACT-MAP egen mekanism: rätt beslut | 100 % | 2 av 2; per nivå 3: 2/2 |
| Abstraktion | Felaktigt godkända överföringar | 0 | alla ACT-MAP-fall |
| Planering | Ingrepp per rätt fall: Oraklet mot uppräkningsbaslinjen | 2.8621 mot 2.6207 | 29 fall där båda hade rätt |
| Planering | Två ingrepp: det andra fullbordade täckningen | 100 % | 4 av 4 fall där det var möjligt |
| Planering | Planeringen valde högsta lärprioritet | 23 av 59 | körningar planerade med minnet; relativ placering i snitt 0.4477 (0 = högst), 6 val av obeprövat experiment |

## OpenAI:s matematiksamling

Oraklet läser tre resultatfamiljer om dagen ur [openai/math](https://github.com/openai/math), i katalogens ordning ([research/openai-math/katalog.json](https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/main/research/openai-math/katalog.json)). Samlingen är rådata från en ej släppt modell; resultaten är ogranskade påståenden. Citaten är kontrollerade ordagrant mot familjens sammanfattning, men resten är Oraklets tolkning och inte granskad.

| Familj | Ämne | Lean | Kod |
| --- | --- | --- | --- |
| 146. [Positive metric entropy for the standard map](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Positive-Metric-Entropy-for-the-Standard-Map-at-Large-Parameters-September-23-2026) | Dynamical systems and ergodic theory | delvis | nej |
| 147. [The near-boundary Birkhoff conjecture](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Continuous-Phase-Foliations-Create-Analytic-Caustic-Collars-September-24-2026) | Dynamical systems and ergodic theory | nej | nej |
| 148. [The entropy-rate dimension formula for self-similar measures](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/The-entropy-rate-dimension-formula-for-self-similar-measures-on-the-line-September-24-2026) | Dynamical systems and ergodic theory | huvudresultat | nej |

### 146. Positive metric entropy for the standard map

- **Citat:** "has positive metric entropy with respect to area for every sufficiently large positive parameter"
- **Metod:** Kombination av analytisk perturbationsteori, mätteoretiska entropiberäkningar och hyperbolisk dynamik‑analys för standardkartan.
- **Öppen fråga:** Gäller positiv metrisk entropi för alla parametrar, eller kan man bestämma det exakta tröskelvärdet där entropin blir positiv?
- **Labbförslag:** Simulera standardkartan i Python för olika parametrar, beräkna Lyapunov‑exponenter och uppskatta metrisk entropi för att verifiera tröskelvärdet numeriskt.

### 147. The near-boundary Birkhoff conjecture

- **Citat:** "Such a billiard is an ellipse whenever a full grazing annulus is continuously foliated by individually invariant essential curves"
- **Metod:** Differentiellgeometrisk analys av invariantkurvor kombinerad med KAM‑teori för konvexa biljardbanor.
- **Öppen fråga:** Kan liknande folieringskriterier ge en klassificering av icke‑konvexa eller högdimensionella biljardsystem?
- **Labbförslag:** Implementera en Poincaré‑sektion i Python för en närliggande ellipsform, visualisera invarianta kurvor och testa om en full grazing‑annulus kan konstrueras.

- Familj 148: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).

## Begränsningar

- Oraklet läser bara sammanfattningar, inte hela artiklar, och högst tio per dag i den nuvarande budgeten.
- Fynd är modellens tolkning med ordagranna citat; citaten kontrolleras, men tolkningen är inte granskad av en människa.
- Hypoteser, granskningskö och nyhetskontroll är förslag till vidare granskning, inte resultat.

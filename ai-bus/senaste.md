# Professor Oraklets dag – 2026-12-16

*Skriven automatiskt av Oraklets dagliga litteraturforskning. Siffrorna kommer från sparade rapporter, inte från en modells egen sammanfattning. Kandidater och hypoteser är overifierade; inget här påstår en ny vetenskaplig upptäckt.*

## Sammanfattning

- **Fält i dag:** Kausal inferens (sökfråga: causal inference machine learning)
- **Litteratur:** 30 träffar hittade, 9 sammanfattningar arkiverade, 4 sammanfattningar analyserade, 10 citerade fynd. Modellanrop: 4 av 14.
- **Ny hypoteskandidat:** 1; granskningskö med 6 förslag till studier
- **Problem Bank:** 0 nya problem registrerade automatiskt, 0 väntar på ditt godkännande
- **Experiment senaste dygnet:** 2 körningar, 2 av 3 fall godkända
- **Dagens artikel:** [Vad kunskapsminnet har avgjort](artiklar/2026-12-16.md)
- **OpenAI:s matematiksamling:** familj 128, 129, 130 (plats 124 av 373, varv 1); 2 av 3 läsningar godkända
- **Driftfel:** novelty (se nedan)

## Litteratur

Pipelinen: inga tillräckligt relevanta uppföljningsträffar.

| Artikel | Status | Fynd |
| --- | --- | --- |
| Causal ML: Python package for causal inference machine learning | summarized | 1 |
| Estimation of surface NO2 concentrations over China and elucidation of NO2 pollution driving factors via causal inference machine learning model | unavailable | 0 |
| Causal Discovery with Metadata-Informed Latent Types | summarized | 3 |
| Deep Latent State Propagation for Autoregressive Transformers | summarized | 3 |
| Causal-inference machine learning reveals the drivers of China's 2022 ozone rebound | summarized | 3 |

### Utdrag ur fynden

- **method:** Causal ML provides uplift modeling and causal inference methods using machine learning algorithms. *(Causal ML: Python package for causal inference machine learning)*
- **method:** A Bayesian causal discovery framework (t‑DiBS) that jointly learns variable types, graph structure, and metadata representations using a fully differentiable approach. *(Causal Discovery with Metadata-Informed Latent Types)*
- **result:** The approach achieves improved performance compared to standard causal discovery methods on synthetic and pseudo‑real datasets. *(Causal Discovery with Metadata-Informed Latent Types)*
- **result:** Under certain structured assumptions, incorporating metadata with latent typing enhances identifiability beyond traditional limits. *(Causal Discovery with Metadata-Informed Latent Types)*
- **method:** Introduce DLSP, an autoregressive Transformer that propagates a continuous latent state between tokens. *(Deep Latent State Propagation for Autoregressive Transformers)*
- **result:** DLSP reduces pretraining perplexity by 10.5–12.4% and boosts 125M zero-shot accuracy by up to 1.28 percentage points. *(Deep Latent State Propagation for Autoregressive Transformers)*
- **limitation:** Carrying continuous latent states introduces an alignment‑monitoring risk. *(Deep Latent State Propagation for Autoregressive Transformers)*
- **method:** Used integrated analysis of monitoring, satellite, and reanalysis data with explainable machine learning and causal inference. *(Causal-inference machine learning reveals the drivers of China's 2022 ozone rebound)*

## Hypoteskandidat

**Fråga:** Which reported method remains robust under a matched, independent replication?

**Hypotes:** The proposed intervention changes the measured outcome relative to a matched baseline; the direction and magnitude remain to be tested.

Underlag: 1 artiklar, 1 rapporterade begränsningar att granska. Status: overifierad, inget experiment kört.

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

Nyhetskontrollen misslyckades (no\_openalex\_seed).

## Problem Bank

- `oraklet-dowhy-backdoor-001` → `dowhy-backdoor`: redan registrerad. Litteratur: Does adjusting for an identified confounder recover a causal effect that the unadjusted association misstates? (3 artiklar)

Registrerade problem erbjuds den dagliga labbkörningen, som kan välja att arbeta på dem.

## Experiment senaste dygnet

| Experiment | Seed | Status | Godkända fall | Rak fråga (labbet/rak) |
| --- | --- | --- | --- | --- |
| act-map-tree | 20261217 | passed | 2 av 2 | – |
| act-map-design | 20261216 | failed | 0 av 1 | – |

## Oraklets egna experiment

Experiment som Oraklet själv utformade (`act-map-design`): en egen orsaksmekanism som deklarativ specifikation, en förregistrerad förutsägelse om dess identifierbarhet, och undersökningen när labbet gömt mekanismen i okända system. Förutsägelsen avgörs av labbets uppräkning, undersökningen av evidensgrinden; inget av det är Oraklets eget omdöme.

### act-map-design, seed 20261216

Ingen giltig mekanism (spec:truncated); inget påstående prövades.

## Kunskapsminne (VEM-Sci)

Från de senaste 65 körningarna med register (högst 200): 71 preliminärt stödda, 14 avvisade och 24 olösta påståenden. Labbets planering ser samma register och prioriterar där påståenden inte höll eller belägg saknas.

| Experiment | Stödda | Avvisade | Olösta (avstått / utan svar) | Vanligaste felorsaker | Lärprioritet |
| --- | --- | --- | --- | --- | --- |
| act-map-design | 1 | 1 | 15 (1 / 14) | svaret klipptes vid tokengränsen ×14; fel minsta antal ingrepp ×1 | 0.89 |
| act-map-tree | 6 | 0 | 3 (1 / 2) | svaret klipptes vid tokengränsen (nivå 4) ×2 | 0.36 |
| rankscreen-consistency | 29 | 12 | 0 (0 / 0) | avvisat av verifieraren ×12 | 0.30 |
| act-map-transfer | 18 | 1 | 6 (2 / 4) | svaret klipptes vid tokengränsen (nivå 4) ×3; ingreppen täckte inte roten och mediatorn ×1 | 0.30 |
| act-map-budget | 2 | 0 | 0 (0 / 0) | – | 0.25 |
| dowhy-backdoor | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| sympy-quadratic | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| rankscreen-rank-deficit | 9 | 0 | 0 (0 / 0) | – | 0.09 |

"Preliminärt stött" gäller bara det testade fallet och dess verifierare, aldrig etablerad vetenskap.

## DeepRAP-mått

Från 65 sparade labbkörningar med VEM-Sci-register (högst 200). Bara experimentens egna oberoende verifierare avgör; varje siffra visas med sitt underlag. Få fall ger stor osäkerhet.

| Förmåga | Mått | Värde | Underlag |
| --- | --- | --- | --- |
| Resonemang | Påståenden som höll vid verifiering | 84 % | 71 stödda, 14 avvisade |
| Resonemang | Olösta (avstått / utan svar) | 24 (4 / 20) | 109 påståenden |
| Resonemang | Kalibrering: angiven säkerhet mot andel rätt (Brier) | 99 % mot 83 % (0.1654) | 90 fall |
| Abstraktion | ACT-MAP direkt: rätt beslut | 80 % | 16 av 20; per nivå 2: 7/7, 3: 6/7, 4: 3/6 |
| Abstraktion | ACT-MAP trädsökning v1: rätt beslut | 50 % | 1 av 2; per nivå 3: 1/1, 4: 0/1 |
| Abstraktion | ACT-MAP trädsökning: rätt beslut | 86 % | 6 av 7; per nivå 3: 4/4, 4: 2/3 |
| Abstraktion | ACT-MAP två ingrepp: rätt beslut | 100 % | 2 av 2; per nivå 2: 2/2 |
| Abstraktion | ACT-MAP egen mekanism: rätt beslut | 100 % | 2 av 2; per nivå 3: 2/2 |
| Abstraktion | Felaktigt godkända överföringar | 0 | alla ACT-MAP-fall |
| Planering | Ingrepp per rätt fall: Oraklet mot uppräkningsbaslinjen | 2.9259 mot 2.6667 | 27 fall där båda hade rätt |
| Planering | Två ingrepp: det andra fullbordade täckningen | 100 % | 2 av 2 fall där det var möjligt |
| Planering | Planeringen valde högsta lärprioritet | 22 av 54 | körningar planerade med minnet; relativ placering i snitt 0.4346 (0 = högst), 6 val av obeprövat experiment |

## OpenAI:s matematiksamling

Oraklet läser tre resultatfamiljer om dagen ur [openai/math](https://github.com/openai/math), i katalogens ordning ([research/openai-math/katalog.json](https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/main/research/openai-math/katalog.json)). Samlingen är rådata från en ej släppt modell; resultaten är ogranskade påståenden. Citaten är kontrollerade ordagrant mot familjens sammanfattning, men resten är Oraklets tolkning och inte granskad.

| Familj | Ämne | Lean | Kod |
| --- | --- | --- | --- |
| 128. [A factor-two approximation for shortest common superstring](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/A-Polynomial-Time-2-Approximation-for-Shortest-Common-Superstring-September-24-2026) | Theoretical computer science | huvudresultat | nej |
| 129. [Exponential state costs for two-way automata](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/An-exponential-state-lower-bound-for-two-way-nondeterministic-complementation-September-25-2026) | Theoretical computer science | huvudresultat | nej |
| 130. [Exact Fourier transforms below $\`n\\log n\`$](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/An-explicit-power-saving-for-the-exact-discrete-Fourier-transform-September-25-2026) | Theoretical computer science | huvudresultat | nej |

### 128. A factor-two approximation for shortest common superstring

- **Citat:** "deterministic polynomial-time algorithm constructing a common superstring of length at most twice the optimum"
- **Metod:** Deterministisk polynomisk‑tidsalgoritm baserad på greedy ihopslagning av maximal överlapp.
- **Öppen fråga:** Kan man konstruera ett polynomiskt algoritm som garanterar en approximation under faktor 2 för SCS‑problemet?
- **Labbförslag:** Skriv ett Python‑program som implementerar algoritmen, kör på slumpmässiga strängfamiljer (n≤8) och jämför den erhållna supersträngens längd med optimal längd beräknad via fullständig sökning.

### 129. Exponential state costs for two-way automata

- **Citat:** "exponential lower bounds both for complementing two-way nondeterministic finite automata and for simulating one-way nondeterministic automata by two-way deterministic ones"
- **Metod:** Kombinatorisk konstruktion av svåra språk och state‑separationstekniker för tvåvägs‑automata.
- **Öppen fråga:** Finns det någon klass av språk där tvåvägs‑deterministiska automata kan simulera tvåvägs‑nondeterministiska med endast subexponentiell state‑ökning?
- **Labbförslag:** Implementera en liten tvåvägs‑NFA med 3–4 tillstånd, konstruera dess komplement med standardmetod och mät antal tillstånd i den resulterande tvåvägs‑DFA; jämför med teoretiska bounden.

- Familj 130: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).

## Begränsningar

- Oraklet läser bara sammanfattningar, inte hela artiklar, och högst tio per dag i den nuvarande budgeten.
- Fynd är modellens tolkning med ordagranna citat; citaten kontrolleras, men tolkningen är inte granskad av en människa.
- Hypoteser, granskningskö och nyhetskontroll är förslag till vidare granskning, inte resultat.

# Professor Oraklets dag – 2026-12-31

*Skriven automatiskt av Oraklets dagliga litteraturforskning. Siffrorna kommer från sparade rapporter, inte från en modells egen sammanfattning. Kandidater och hypoteser är overifierade; inget här påstår en ny vetenskaplig upptäckt.*

## Sammanfattning

- **Fält i dag:** AI för vetenskaplig upptäckt (sökfråga: AI agents scientific discovery)
- **Litteratur:** 30 träffar hittade, 9 sammanfattningar arkiverade, 6 sammanfattningar analyserade, 16 citerade fynd. Modellanrop: 7 av 14.
- **Ny hypoteskandidat:** 1; granskningskö med 6 förslag till studier
- **Problem Bank:** 0 nya problem registrerade automatiskt, 0 väntar på ditt godkännande
- **Experiment senaste dygnet:** 1 körningar, 0 av 0 fall godkända
- **Dagens artikel:** ingen i dag (texten hänvisade till underlag som inte finns; tidigare utkast avvisades: texten överdrev vad verifieringen visar, ordet "bevis"; en mening saknade hänvisning)
- **OpenAI:s matematiksamling:** familj 174, 175, 176 (plats 169 av 373, varv 1); ingen läsning godkänd (ingen läsning godkändes)

## Litteratur

Pipelinen: delvis slutförd.

| Artikel | Status | Fynd |
| --- | --- | --- |
| Spotlight on AI Agents, Scientific Discovery and the Future of Research | summarized | 3 |
| FrontierScholar: Mapping Scientific Progress to Navigate Research Frontiers | summarized | 3 |
| DrugArc: Evaluating AI Agents from Scientific Investigation to Drug Development Decisions | summarized | 3 |
| Wireless AI for Science: Toward a New Paradigm for Wireless Research | insufficient\_evidence | 0 |
| Agentic AI for Scientific Discovery: A Survey of Progress, Challenges, and Future Directions | summarized | 1 |
| Requirements Engineering with Generative AI: A Systematic Literature Review of Using AI Agents for Requirements Engineering Automation | summarized | 3 |
| System for systematic literature review using multiple AI agents: Concept and an empirical evaluation | summarized | 3 |
| Literature Review of AI Agents for Enterprise Teams | insufficient\_evidence | 0 |

### Utdrag ur fynden

- **method:** Co-Scientist, a multi‑agent system, is used to propose and refine research hypotheses. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **result:** Some of the AI‑generated hypotheses were validated in laboratory experiments. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **limitation:** Rules that facilitate collective action may increase wealth inequality. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **method:** FrontierScholar offline distills papers into structured pages, organizes a multi-level research tree, and synthesizes cross-paper progress and gaps. *(FrontierScholar: Mapping Scientific Progress to Navigate Research Frontiers)*
- **result:** FrontierScholar yields higher paper-search recall, citation coverage, and idea novelty than web search and baselines. *(FrontierScholar: Mapping Scientific Progress to Navigate Research Frontiers)*
- **result:** Human validation indicates the system recovers relevant papers missed by benchmarks while keeping high precision. *(FrontierScholar: Mapping Scientific Progress to Navigate Research Frontiers)*
- **method:** The authors created DrugArc, an oncology‑focused benchmark comprising 191 research tasks across seven therapeutic discovery areas. *(DrugArc: Evaluating AI Agents from Scientific Investigation to Drug Development Decisions)*
- **result:** Evaluating 95 matched tasks with nine models yielded mean normalized scientific task scores between 29.3 and 81.4 out of 100. *(DrugArc: Evaluating AI Agents from Scientific Investigation to Drug Development Decisions)*

## Hypoteskandidat

**Fråga:** Which reported method remains robust under a matched, independent replication?

**Hypotes:** The proposed intervention changes the measured outcome relative to a matched baseline; the direction and magnitude remain to be tested.

Underlag: 2 artiklar, 1 rapporterade begränsningar att granska. Status: overifierad, inget experiment kört.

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

ingen överlappning hittad inom budgeten; 10 senare verk att granska. Att inget hittas inom budgeten bevisar inte att idén är ny.

- Agentic AI framework for hypothesis-to-report clinical research via indirect and secure data access (2026)
- Ten simple rules for responsible use of AI and LLMs in computational biology (2026)
- Jr. AI Scientist and Its Risk Report: Autonomous Scientific Exploration from a Baseline Paper (2026)
- PMark: Towards Robust and Distortion-free Semantic-level Watermarking with Channel Constraints (2026)
- What Makes AI Research Replicable? Executable Knowledge Graphs as Scientific Knowledge Representations (2026)

## Problem Bank

- `oraklet-dowhy-backdoor-001` → `dowhy-backdoor`: redan registrerad. Litteratur: Does adjusting for an identified confounder recover a causal effect that the unadjusted association misstates? (3 artiklar)

Registrerade problem erbjuds den dagliga labbkörningen, som kan välja att arbeta på dem.

## Experiment senaste dygnet

| Experiment | Seed | Status | Godkända fall | Rak fråga (labbet/rak) |
| --- | --- | --- | --- | --- |
| rankscreen-consistency | 20261231 | driftfel | 0 av 0 | – |

## Kunskapsminne (VEM-Sci)

Från de senaste 80 körningarna med register (högst 200): 82 preliminärt stödda, 17 avvisade och 26 olösta påståenden. Labbets planering ser samma register och prioriterar där påståenden inte höll eller belägg saknas.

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

Från 80 sparade labbkörningar med VEM-Sci-register (högst 200). Bara experimentens egna oberoende verifierare avgör; varje siffra visas med sitt underlag. Få fall ger stor osäkerhet.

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
| Planering | Planeringen valde högsta lärprioritet | 24 av 67 | körningar planerade med minnet; relativ placering i snitt 0.4636 (0 = högst), 7 val av obeprövat experiment |

## OpenAI:s matematiksamling

Oraklet läser tre resultatfamiljer om dagen ur [openai/math](https://github.com/openai/math), i katalogens ordning ([research/openai-math/katalog.json](https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/main/research/openai-math/katalog.json)). Samlingen är rådata från en ej släppt modell; resultaten är ogranskade påståenden. Citaten är kontrollerade ordagrant mot familjens sammanfattning, men resten är Oraklets tolkning och inte granskad.

| Familj | Ämne | Lean | Kod |
| --- | --- | --- | --- |
| 174. [Deterministic construction of strong thin spanning trees](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/A-polynomial-time-construction-of-strong-thin-trees-September-23-2026) | Combinatorics | huvudresultat | nej |
| 175. [Talagrand’s expectation thresholds, discrete convexity, and graph decompositions](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Graph-Decompositions-at-the-Integral-Expectation-Threshold-October-5-2026) | Combinatorics | huvudresultat | nej |
| 176. [The second Kahn–Kalai conjecture with an edge-count bound](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/The-second-Kahn-Kalai-conjecture-September-24-2026) | Combinatorics | huvudresultat | nej |

- Familj 174: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 175: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 176: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).

## Begränsningar

- Oraklet läser bara sammanfattningar, inte hela artiklar, och högst tio per dag i den nuvarande budgeten.
- Fynd är modellens tolkning med ordagranna citat; citaten kontrolleras, men tolkningen är inte granskad av en människa.
- Hypoteser, granskningskö och nyhetskontroll är förslag till vidare granskning, inte resultat.

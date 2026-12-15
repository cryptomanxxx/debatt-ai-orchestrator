# Professor Oraklets dag – 2026-12-15

*Skriven automatiskt av Oraklets dagliga litteraturforskning. Siffrorna kommer från sparade rapporter, inte från en modells egen sammanfattning. Kandidater och hypoteser är overifierade; inget här påstår en ny vetenskaplig upptäckt.*

## Sammanfattning

- **Fält i dag:** AI för vetenskaplig upptäckt (sökfråga: AI agents scientific discovery)
- **Litteratur:** 20 träffar hittade, 9 sammanfattningar arkiverade, 7 sammanfattningar analyserade, 18 citerade fynd. Modellanrop: 6 av 14.
- **Ny hypoteskandidat:** 1
- **Problem Bank:** 0 nya problem registrerade automatiskt, 0 väntar på ditt godkännande
- **Experiment senaste dygnet:** 1 körningar, 3 av 3 fall godkända
- **Dagens artikel:** ingen i dag (svaret saknade avsnitt; tidigare utkast avvisades: texten hänvisade till underlag som inte finns; texten hänvisade till underlag som inte finns)
- **OpenAI:s matematiksamling:** familj 125, 126, 127 (plats 121 av 373, varv 1); ingen läsning godkänd (ingen läsning godkändes)

## Litteratur

Pipelinen: delvis slutförd.

| Artikel | Status | Fynd |
| --- | --- | --- |
| Spotlight on AI Agents, Scientific Discovery and the Future of Research | summarized | 3 |
| RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement | summarized | 3 |
| Gleaner: A Searchable Catalogue of What a Large AI-Written Proof Leaves Behind | summarized | 2 |
| Agentic AI for Scientific Discovery: A Survey of Progress, Challenges, and Future Directions | summarized | 1 |
| Accelerating QSAR Modeling with Human-AI Collaboration: A Case Study from a Computational Blind Challenge | summarized | 3 |
| Requirements Engineering with Generative AI: A Systematic Literature Review of Using AI Agents for Requirements Engineering Automation | summarized | 3 |
| System for systematic literature review using multiple AI agents: Concept and an empirical evaluation | summarized | 3 |
| Literature Review of AI Agents for Enterprise Teams | insufficient\_evidence | 0 |

### Utdrag ur fynden

- **method:** Co-Scientist, a multi‑agent system, is used to propose and refine research hypotheses. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **result:** Some of the AI‑generated hypotheses were validated in laboratory experiments. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **limitation:** Rules that facilitate collective action may increase wealth inequality. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **method:** The authors created RSI-Compass, an open, extensible evaluation framework and benchmark suite for measuring autonomous research, self‑improvement, and recursive self‑improvement under leakage‑free controls. *(RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recur)*
- **result:** Outer‑loop self‑improvement consistently enhances long‑horizon research, allowing a mid‑tier agent to match or exceed stronger static frontier systems. *(RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recur)*
- **limitation:** Naïve evolution is brittle; aggressive updates cause negative transfer when target models scale up and gains diminish across environments. *(RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recur)*
- **result:** When applied to the Riemann Hypothesis proof, Gleaner catalogues over 81,000 theorems, most of which can be extracted together with their proofs. *(Gleaner: A Searchable Catalogue of What a Large AI-Written Proof Leaves Behind)*
- **result:** AI agents using the catalogue locate most requested theorems more frequently than when searching the original source with a search tool. *(Gleaner: A Searchable Catalogue of What a Large AI-Written Proof Leaves Behind)*

## Hypoteskandidat

**Fråga:** Which reported method remains robust under a matched, independent replication?

**Hypotes:** The proposed intervention changes the measured outcome relative to a matched baseline; the direction and magnitude remain to be tested.

Underlag: 3 artiklar, 1 rapporterade begränsningar att granska. Status: overifierad, inget experiment kört.

## Granskningskö (agentisk trädsökning)

Status: kräver verifiering.

## Nyhetskontroll (citeringsgraf)

ingen överlappning hittad inom budgeten; 10 senare verk att granska. Att inget hittas inom budgeten bevisar inte att idén är ny.

- Ten simple rules for responsible use of AI and LLMs in computational biology (2026)
- PMark: Towards Robust and Distortion-free Semantic-level Watermarking with Channel Constraints (2026)
- Jr. AI Scientist and Its Risk Report: Autonomous Scientific Exploration from a Baseline Paper (2026)
- What Makes AI Research Replicable? Executable Knowledge Graphs as Scientific Knowledge Representations (2026)
- Who Annotates in NLP? A Large-scale Assessment of Human Annotation Reporting between 2018 and 2025 (2026)

## Problem Bank

- `oraklet-dowhy-backdoor-001` → `dowhy-backdoor`: redan registrerad. Litteratur: Does adjusting for an identified confounder recover a causal effect that the unadjusted association misstates? (1 artiklar)

Registrerade problem erbjuds den dagliga labbkörningen, som kan välja att arbeta på dem.

## Experiment senaste dygnet

| Experiment | Seed | Status | Godkända fall | Rak fråga (labbet/rak) |
| --- | --- | --- | --- | --- |
| rankscreen-rank-deficit | 20261214 | passed | 3 av 3 | – |

## Kunskapsminne (VEM-Sci)

Från de senaste 63 körningarna med register (högst 200): 69 preliminärt stödda, 14 avvisade och 23 olösta påståenden. Labbets planering ser samma register och prioriterar där påståenden inte höll eller belägg saknas.

| Experiment | Stödda | Avvisade | Olösta (avstått / utan svar) | Vanligaste felorsaker | Lärprioritet |
| --- | --- | --- | --- | --- | --- |
| act-map-design | 1 | 1 | 14 (1 / 13) | svaret klipptes vid tokengränsen ×13; fel minsta antal ingrepp ×1 | 0.89 |
| act-map-tree | 4 | 0 | 3 (1 / 2) | svaret klipptes vid tokengränsen (nivå 4) ×2 | 0.44 |
| rankscreen-consistency | 29 | 12 | 0 (0 / 0) | avvisat av verifieraren ×12 | 0.30 |
| act-map-transfer | 18 | 1 | 6 (2 / 4) | svaret klipptes vid tokengränsen (nivå 4) ×3; ingreppen täckte inte roten och mediatorn ×1 | 0.30 |
| act-map-budget | 2 | 0 | 0 (0 / 0) | – | 0.25 |
| dowhy-backdoor | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| sympy-quadratic | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| rankscreen-rank-deficit | 9 | 0 | 0 (0 / 0) | – | 0.09 |

"Preliminärt stött" gäller bara det testade fallet och dess verifierare, aldrig etablerad vetenskap.

## DeepRAP-mått

Från 63 sparade labbkörningar med VEM-Sci-register (högst 200). Bara experimentens egna oberoende verifierare avgör; varje siffra visas med sitt underlag. Få fall ger stor osäkerhet.

| Förmåga | Mått | Värde | Underlag |
| --- | --- | --- | --- |
| Resonemang | Påståenden som höll vid verifiering | 83 % | 69 stödda, 14 avvisade |
| Resonemang | Olösta (avstått / utan svar) | 23 (4 / 19) | 106 påståenden |
| Resonemang | Kalibrering: angiven säkerhet mot andel rätt (Brier) | 99 % mot 83 % (0.1692) | 88 fall |
| Abstraktion | ACT-MAP direkt: rätt beslut | 80 % | 16 av 20; per nivå 2: 7/7, 3: 6/7, 4: 3/6 |
| Abstraktion | ACT-MAP trädsökning v1: rätt beslut | 50 % | 1 av 2; per nivå 3: 1/1, 4: 0/1 |
| Abstraktion | ACT-MAP trädsökning: rätt beslut | 80 % | 4 av 5; per nivå 3: 3/3, 4: 1/2 |
| Abstraktion | ACT-MAP två ingrepp: rätt beslut | 100 % | 2 av 2; per nivå 2: 2/2 |
| Abstraktion | ACT-MAP egen mekanism: rätt beslut | 100 % | 2 av 2; per nivå 3: 2/2 |
| Abstraktion | Felaktigt godkända överföringar | 0 | alla ACT-MAP-fall |
| Planering | Ingrepp per rätt fall: Oraklet mot uppräkningsbaslinjen | 2.92 mot 2.64 | 25 fall där båda hade rätt |
| Planering | Två ingrepp: det andra fullbordade täckningen | 100 % | 2 av 2 fall där det var möjligt |
| Planering | Planeringen valde högsta lärprioritet | 21 av 52 | körningar planerade med minnet; relativ placering i snitt 0.4389 (0 = högst), 6 val av obeprövat experiment |

## OpenAI:s matematiksamling

Oraklet läser tre resultatfamiljer om dagen ur [openai/math](https://github.com/openai/math), i katalogens ordning ([research/openai-math/katalog.json](https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/main/research/openai-math/katalog.json)). Samlingen är rådata från en ej släppt modell; resultaten är ogranskade påståenden. Citaten är kontrollerade ordagrant mot familjens sammanfattning, men resten är Oraklets tolkning och inte granskad.

| Familj | Ämne | Lean | Kod |
| --- | --- | --- | --- |
| 125. [The metric k-median approximation threshold and recovery](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Single-Exponential-Recovery-and-Bounded-Price-Strictness-for-Metric-k-Median-September-24-2026) | Theoretical computer science | huvudresultat | nej |
| 126. [Exponential semidefinite complexity of perfect matching](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Exponential-PSD-rank-of-positively-shifted-matching-matrices-October-5-2026) | Theoretical computer science | delvis | nej |
| 127. [Average sensitivity of polynomial threshold functions](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Average-Sensitivity-of-Polynomial-Threshold-Functions-September-25-2026) | Theoretical computer science | huvudresultat | nej |

- Familj 125: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 126: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 127: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).

## Begränsningar

- Oraklet läser bara sammanfattningar, inte hela artiklar, och högst tio per dag i den nuvarande budgeten.
- Fynd är modellens tolkning med ordagranna citat; citaten kontrolleras, men tolkningen är inte granskad av en människa.
- Hypoteser, granskningskö och nyhetskontroll är förslag till vidare granskning, inte resultat.

# Professor Oraklets dag – 2026-12-19

*Skriven automatiskt av Oraklets dagliga litteraturforskning. Siffrorna kommer från sparade rapporter, inte från en modells egen sammanfattning. Kandidater och hypoteser är overifierade; inget här påstår en ny vetenskaplig upptäckt.*

## Sammanfattning

- **Fält i dag:** AI för vetenskaplig upptäckt (sökfråga: AI agents scientific discovery)
- **Litteratur:** 20 träffar hittade, 9 sammanfattningar arkiverade, 6 sammanfattningar analyserade, 16 citerade fynd. Modellanrop: 5 av 14.
- **Ny hypoteskandidat:** 1; granskningskö med 6 förslag till studier
- **Problem Bank:** 0 nya problem registrerade automatiskt, 0 väntar på ditt godkännande
- **Experiment senaste dygnet:** 1 körningar, 0 av 0 fall godkända
- **Dagens artikel:** ingen i dag (texten överdrev vad verifieringen visar, ordet "bekräftar"; tidigare utkast avvisades: texten hänvisade till underlag som inte finns; svaret saknade avsnitt)
- **OpenAI:s matematiksamling:** familj 137, 138, 139 (plats 133 av 373, varv 1); ingen läsning godkänd (ingen läsning godkändes)

## Litteratur

Pipelinen: delvis slutförd.

| Artikel | Status | Fynd |
| --- | --- | --- |
| Spotlight on AI Agents, Scientific Discovery and the Future of Research | summarized | 3 |
| Developing AI Research Systems Through Scientific Discovery: The Cosmological Wavefunction as a Laboratory | summarized | 3 |
| Evidence-Driven Discovery Loops for AI-Train-AI: From Trials to Better Decisions | summarized | 3 |
| Agentic AI for Scientific Discovery: A Survey of Progress, Challenges, and Future Directions | summarized | 1 |
| Agentic AI systems for scientific discovery | unavailable | 0 |
| Requirements Engineering with Generative AI: A Systematic Literature Review of Using AI Agents for Requirements Engineering Automation | summarized | 3 |
| System for systematic literature review using multiple AI agents: Concept and an empirical evaluation | summarized | 3 |
| Literature Review of AI Agents for Enterprise Teams | insufficient\_evidence | 0 |

### Utdrag ur fynden

- **method:** Co-Scientist, a multi‑agent system, is used to propose and refine research hypotheses. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **result:** Some of the AI‑generated hypotheses were validated in laboratory experiments. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **limitation:** Rules that facilitate collective action may increase wealth inequality. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **method:** Developed AI research team organization via an exploratory investigation of Born-Infeld electrodynamics. *(Developing AI Research Systems Through Scientific Discovery: The Cosmological Wavefunction as a Labo)*
- **method:** Used a Main Agent, guided by dialogue with the researcher, to direct research decisions in a study of cosmological BCFW recursion. *(Developing AI Research Systems Through Scientific Discovery: The Cosmological Wavefunction as a Labo)*
- **result:** Produced a new all‑multiplicity two‑minus wavefunction and showed that an AI team can bring a substantial scientific problem to meaningful closure. *(Developing AI Research Systems Through Scientific Discovery: The Cosmological Wavefunction as a Labo)*
- **method:** The paper introduces the Evidence-Driven Discovery Loop (EDL) that couples evidence organization with operation‑aware inspection and experiment construction. *(Evidence-Driven Discovery Loops for AI-Train-AI: From Trials to Better Decisions)*
- **result:** Experiments on machine‑learning engineering tasks achieve strong solution quality across three model backbones. *(Evidence-Driven Discovery Loops for AI-Train-AI: From Trials to Better Decisions)*

## Hypoteskandidat

**Fråga:** Which reported method remains robust under a matched, independent replication?

**Hypotes:** The proposed intervention changes the measured outcome relative to a matched baseline; the direction and magnitude remain to be tested.

Underlag: 3 artiklar, 1 rapporterade begränsningar att granska. Status: overifierad, inget experiment kört.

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

- Ten simple rules for responsible use of AI and LLMs in computational biology (2026)
- Jr. AI Scientist and Its Risk Report: Autonomous Scientific Exploration from a Baseline Paper (2026)
- PMark: Towards Robust and Distortion-free Semantic-level Watermarking with Channel Constraints (2026)
- What Makes AI Research Replicable? Executable Knowledge Graphs as Scientific Knowledge Representations (2026)
- Who Annotates in NLP? A Large-scale Assessment of Human Annotation Reporting between 2018 and 2025 (2026)

## Problem Bank

- `oraklet-dowhy-backdoor-001` → `dowhy-backdoor`: redan registrerad. Litteratur: Does adjusting for an identified confounder recover a causal effect that the unadjusted association misstates? (3 artiklar)

Registrerade problem erbjuds den dagliga labbkörningen, som kan välja att arbeta på dem.

## Experiment senaste dygnet

| Experiment | Seed | Status | Godkända fall | Rak fråga (labbet/rak) |
| --- | --- | --- | --- | --- |
| rankscreen-consistency | 20261221 | driftfel | 0 av 0 | – |

## Kunskapsminne (VEM-Sci)

Från de senaste 68 körningarna med register (högst 200): 75 preliminärt stödda, 15 avvisade och 24 olösta påståenden. Labbets planering ser samma register och prioriterar där påståenden inte höll eller belägg saknas.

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

Från 68 sparade labbkörningar med VEM-Sci-register (högst 200). Bara experimentens egna oberoende verifierare avgör; varje siffra visas med sitt underlag. Få fall ger stor osäkerhet.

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
| Planering | Planeringen valde högsta lärprioritet | 22 av 57 | körningar planerade med minnet; relativ placering i snitt 0.451 (0 = högst), 6 val av obeprövat experiment |

## OpenAI:s matematiksamling

Oraklet läser tre resultatfamiljer om dagen ur [openai/math](https://github.com/openai/math), i katalogens ordning ([research/openai-math/katalog.json](https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/main/research/openai-math/katalog.json)). Samlingen är rådata från en ej släppt modell; resultaten är ogranskade påståenden. Citaten är kontrollerade ordagrant mot familjens sammanfattning, men resten är Oraklets tolkning och inte granskad.

| Familj | Ämne | Lean | Kod |
| --- | --- | --- | --- |
| 137. [One-tape time simulation in two-fifths-power space](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Simulating-One-Tape-Time-in-Two-Fifths-Power-Space-September-25-2026) | Theoretical computer science | huvudresultat | nej |
| 138. [Subset Sum in $\`O(2^{0.49n})\`$ time](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/A-Low-Space-Algorithm-for-Worst-Case-Subset-Sum-September-26-2026) | Theoretical computer science | nej | nej |
| 139. [Subpolynomial query complexity for log-concave sampling](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Subpolynomial-query-complexity-for-well-conditioned-log-concave-sampling-September-26-2026) | Theoretical computer science | huvudresultat | nej |

- Familj 137: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 138: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 139: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).

## Begränsningar

- Oraklet läser bara sammanfattningar, inte hela artiklar, och högst tio per dag i den nuvarande budgeten.
- Fynd är modellens tolkning med ordagranna citat; citaten kontrolleras, men tolkningen är inte granskad av en människa.
- Hypoteser, granskningskö och nyhetskontroll är förslag till vidare granskning, inte resultat.

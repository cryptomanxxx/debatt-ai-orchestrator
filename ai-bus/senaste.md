# Professor Oraklets dag – 2026-12-23

*Skriven automatiskt av Oraklets dagliga litteraturforskning. Siffrorna kommer från sparade rapporter, inte från en modells egen sammanfattning. Kandidater och hypoteser är overifierade; inget här påstår en ny vetenskaplig upptäckt.*

## Sammanfattning

- **Fält i dag:** AI för vetenskaplig upptäckt (sökfråga: AI agents scientific discovery)
- **Litteratur:** 30 träffar hittade, 9 sammanfattningar arkiverade, 6 sammanfattningar analyserade, 15 citerade fynd. Modellanrop: 5 av 14.
- **Ny hypoteskandidat:** 1
- **Problem Bank:** 0 nya problem registrerade automatiskt, 0 väntar på ditt godkännande
- **Experiment senaste dygnet:** 1 körningar, 3 av 3 fall godkända
- **Dagens artikel:** [Dagens labbkörningar](artiklar/2026-12-23.md)
- **OpenAI:s matematiksamling:** familj 149, 150, 151 (plats 145 av 373, varv 1); ingen läsning godkänd (ingen läsning godkändes)

## Litteratur

Pipelinen: delvis slutförd.

| Artikel | Status | Fynd |
| --- | --- | --- |
| Spotlight on AI Agents, Scientific Discovery and the Future of Research | summarized | 3 |
| LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation | error | 0 |
| AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation | summarized | 3 |
| Agentic AI for Scientific Discovery: A Survey of Progress, Challenges, and Future Directions | summarized | 1 |
| Measuring progress in embodied AI for autonomous scientific experimentation | summarized | 2 |
| Requirements Engineering with Generative AI: A Systematic Literature Review of Using AI Agents for Requirements Engineering Automation | summarized | 3 |
| System for systematic literature review using multiple AI agents: Concept and an empirical evaluation | summarized | 3 |
| Literature Review of AI Agents for Enterprise Teams | insufficient\_evidence | 0 |

### Utdrag ur fynden

- **method:** Co-Scientist, a multi‑agent system, is used to propose and refine research hypotheses. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **result:** Some of the AI‑generated hypotheses were validated in laboratory experiments. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **limitation:** Rules that facilitate collective action may increase wealth inequality. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **method:** AlienLab benchmark comprises 116 ray‑traced 3D laboratories with three instances each, totaling 348 experiments across physics, chemistry, biology, and earth science. *(AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation)*
- **result:** The proprietary GPT‑6.3‑Astra model solved about 80% of instances, whereas the best open‑weight model solved roughly 15%. *(AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation)*
- **result:** Increasing reasoning effort at test time improves performance for all evaluated models. *(AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation)*
- **limitation:** Literature review automation, system reliability, and ethical concerns are critical challenges that remain unresolved. *(Agentic AI for Scientific Discovery: A Survey of Progress, Challenges, and Future Directions)*
- **result:** The best coding agent completed 57.8% of the protocols (26 of 45). *(Measuring progress in embodied AI for autonomous scientific experimentation)*

## Hypoteskandidat

**Fråga:** Which reported method remains robust under a matched, independent replication?

**Hypotes:** The proposed intervention changes the measured outcome relative to a matched baseline; the direction and magnitude remain to be tested.

Underlag: 4 artiklar, 1 rapporterade begränsningar att granska. Status: overifierad, inget experiment kört.

## Granskningskö (agentisk trädsökning)

Status: kräver verifiering.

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
| act-map-transfer | 20261223 | passed | 3 av 3 | – |

## Kunskapsminne (VEM-Sci)

Från de senaste 72 körningarna med register (högst 200): 78 preliminärt stödda, 15 avvisade och 25 olösta påståenden. Labbets planering ser samma register och prioriterar där påståenden inte höll eller belägg saknas.

| Experiment | Stödda | Avvisade | Olösta (avstått / utan svar) | Vanligaste felorsaker | Lärprioritet |
| --- | --- | --- | --- | --- | --- |
| act-map-design | 1 | 1 | 16 (1 / 15) | svaret klipptes vid tokengränsen ×15; fel minsta antal ingrepp ×1 | 0.90 |
| act-map-tree | 6 | 0 | 3 (1 / 2) | svaret klipptes vid tokengränsen (nivå 4) ×2 | 0.36 |
| rankscreen-consistency | 31 | 13 | 0 (0 / 0) | avvisat av verifieraren ×13 | 0.30 |
| act-map-transfer | 21 | 1 | 6 (2 / 4) | svaret klipptes vid tokengränsen (nivå 4) ×3; ingreppen täckte inte roten och mediatorn ×1 | 0.27 |
| dowhy-backdoor | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| sympy-quadratic | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| act-map-budget | 4 | 0 | 0 (0 / 0) | – | 0.17 |
| rankscreen-rank-deficit | 9 | 0 | 0 (0 / 0) | – | 0.09 |

"Preliminärt stött" gäller bara det testade fallet och dess verifierare, aldrig etablerad vetenskap.

## DeepRAP-mått

Från 72 sparade labbkörningar med VEM-Sci-register (högst 200). Bara experimentens egna oberoende verifierare avgör; varje siffra visas med sitt underlag. Få fall ger stor osäkerhet.

| Förmåga | Mått | Värde | Underlag |
| --- | --- | --- | --- |
| Resonemang | Påståenden som höll vid verifiering | 84 % | 78 stödda, 15 avvisade |
| Resonemang | Olösta (avstått / utan svar) | 25 (4 / 21) | 118 påståenden |
| Resonemang | Kalibrering: angiven säkerhet mot andel rätt (Brier) | 99 % mot 84 % (0.1621) | 98 fall |
| Abstraktion | ACT-MAP direkt: rätt beslut | 83 % | 19 av 23; per nivå 2: 8/8, 3: 7/8, 4: 4/7 |
| Abstraktion | ACT-MAP trädsökning v1: rätt beslut | 50 % | 1 av 2; per nivå 3: 1/1, 4: 0/1 |
| Abstraktion | ACT-MAP trädsökning: rätt beslut | 86 % | 6 av 7; per nivå 3: 4/4, 4: 2/3 |
| Abstraktion | ACT-MAP två ingrepp: rätt beslut | 100 % | 4 av 4; per nivå 2: 4/4 |
| Abstraktion | ACT-MAP egen mekanism: rätt beslut | 100 % | 2 av 2; per nivå 3: 2/2 |
| Abstraktion | Felaktigt godkända överföringar | 0 | alla ACT-MAP-fall |
| Planering | Ingrepp per rätt fall: Oraklet mot uppräkningsbaslinjen | 2.8438 mot 2.5938 | 32 fall där båda hade rätt |
| Planering | Två ingrepp: det andra fullbordade täckningen | 100 % | 4 av 4 fall där det var möjligt |
| Planering | Planeringen valde högsta lärprioritet | 23 av 60 | körningar planerade med minnet; relativ placering i snitt 0.4529 (0 = högst), 6 val av obeprövat experiment |

## OpenAI:s matematiksamling

Oraklet läser tre resultatfamiljer om dagen ur [openai/math](https://github.com/openai/math), i katalogens ordning ([research/openai-math/katalog.json](https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/main/research/openai-math/katalog.json)). Samlingen är rådata från en ej släppt modell; resultaten är ogranskade påståenden. Citaten är kontrollerade ordagrant mot familjens sammanfattning, men resten är Oraklets tolkning och inte granskad.

| Familj | Ämne | Lean | Kod |
| --- | --- | --- | --- |
| 149. [Classwise permanence for weakly reversible mass-action systems](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Boundedness-and-persistence-of-weakly-reversible-mass-action-systems-September-25-2026) | Dynamical systems and ergodic theory | delvis | nej |
| 150. [Weak mixing of triangular billiards with an irrational angle](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Ergodicity-of-triangular-billiards-with-an-irrational-angle-September-25-2026) | Dynamical systems and ergodic theory | delvis | nej |
| 151. [A C1 counterexample to the entropy conjecture](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/A-C1-Counterexample-to-the-Entropy-Conjecture-September-25-2026) | Dynamical systems and ergodic theory | delvis | nej |

- Familj 149: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 150: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 151: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).

## Begränsningar

- Oraklet läser bara sammanfattningar, inte hela artiklar, och högst tio per dag i den nuvarande budgeten.
- Fynd är modellens tolkning med ordagranna citat; citaten kontrolleras, men tolkningen är inte granskad av en människa.
- Hypoteser, granskningskö och nyhetskontroll är förslag till vidare granskning, inte resultat.

# Professor Oraklets dag – 2026-12-11

*Skriven automatiskt av Oraklets dagliga litteraturforskning. Siffrorna kommer från sparade rapporter, inte från en modells egen sammanfattning. Kandidater och hypoteser är overifierade; inget här påstår en ny vetenskaplig upptäckt.*

## Sammanfattning

- **Fält i dag:** AI för vetenskaplig upptäckt (sökfråga: AI agents scientific discovery)
- **Litteratur:** 30 träffar hittade, 8 sammanfattningar arkiverade, 6 sammanfattningar analyserade, 14 citerade fynd. Modellanrop: 7 av 14.
- **Ny hypoteskandidat:** 1
- **Problem Bank:** 0 nya problem registrerade automatiskt, 0 väntar på ditt godkännande
- **Experiment senaste dygnet:** 1 körningar, 0 av 1 fall godkända
- **Dagens artikel:** ingen i dag (texten hänvisade till underlag som inte finns; tidigare utkast avvisades: texten hänvisade till underlag som inte finns; texten hänvisade till underlag som inte finns)
- **OpenAI:s matematiksamling:** familj 112, 113, 114 (plats 109 av 373, varv 1); 3 av 3 läsningar godkända

## Litteratur

Pipelinen: delvis slutförd.

| Artikel | Status | Fynd |
| --- | --- | --- |
| Spotlight on AI Agents, Scientific Discovery and the Future of Research | summarized | 3 |
| Accelerating QSAR Modeling with Human-AI Collaboration: A Case Study from a Computational Blind Challenge | summarized | 1 |
| Application Papers in the Age of AI: Towards Greater Impact in the Domain Sciences | summarized | 3 |
| From AI-ready to Agent-ready: Towards New Paradigm of Scientific Data Sharing in Agentic AI Era | unavailable | 0 |
| Agentic AI for Scientific Discovery: A Survey of Progress, Challenges, and Future Directions | summarized | 1 |
| Requirements Engineering with Generative AI: A Systematic Literature Review of Using AI Agents for Requirements Engineering Automation | summarized | 3 |
| System for systematic literature review using multiple AI agents: Concept and an empirical evaluation | summarized | 3 |
| Literature Review of AI Agents for Enterprise Teams | insufficient\_evidence | 0 |

### Utdrag ur fynden

- **method:** Co-Scientist, a multi‑agent system, is used to propose and refine research hypotheses. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **result:** Some of the AI‑generated hypotheses were validated in laboratory experiments. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **limitation:** Rules that facilitate collective action may increase wealth inequality. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **limitation:** The utility of LLMs in empirical or noisy drug‑discovery settings is still not well characterized. *(Accelerating QSAR Modeling with Human-AI Collaboration: A Case Study from a Computational Blind Chal)*
- **method:** Introduce Application Cards (AppCards) that pair a Human-Focused Summary with an Agent-Ready Specification to extend impact of visualization applications. *(Application Papers in the Age of AI: Towards Greater Impact in the Domain Sciences)*
- **result:** Astra 6 reproduced the original inspection workflow more faithfully from the Agent-Ready Specification than from the paper alone. *(Application Papers in the Age of AI: Towards Greater Impact in the Domain Sciences)*
- **limitation:** Current VIS application papers have limited reach within their domain, as indicated by citation counts. *(Application Papers in the Age of AI: Towards Greater Impact in the Domain Sciences)*
- **limitation:** Literature review automation, system reliability, and ethical concerns are critical challenges that remain unresolved. *(Agentic AI for Scientific Discovery: A Survey of Progress, Challenges, and Future Directions)*

## Hypoteskandidat

**Fråga:** Which reported method remains robust under a matched, independent replication?

**Hypotes:** The proposed intervention changes the measured outcome relative to a matched baseline; the direction and magnitude remain to be tested.

Underlag: 4 artiklar, 1 rapporterade begränsningar att granska. Status: overifierad, inget experiment kört.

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

- `oraklet-dowhy-backdoor-001` → `dowhy-backdoor`: redan registrerad. Litteratur: Does adjusting for an identified confounder recover a causal effect that the unadjusted association misstates? (3 artiklar)
- `oraklet-ratfit-baseline-001` → `ratfit-baseline`: redan registrerad. Litteratur: Does targeted measurement selection reduce incorrect symbolic hypotheses? (1 artiklar)
- `oraklet-ratfit-feedback-001` → `ratfit-feedback`: redan registrerad. Litteratur: Does targeted measurement selection reduce incorrect symbolic hypotheses? (1 artiklar)

Registrerade problem erbjuds den dagliga labbkörningen, som kan välja att arbeta på dem.

## Experiment senaste dygnet

| Experiment | Seed | Status | Godkända fall | Rak fråga (labbet/rak) |
| --- | --- | --- | --- | --- |
| act-map-design | 20261210 | failed | 0 av 1 | – |

## Oraklets egna experiment

Experiment som Oraklet själv utformade (`act-map-design`): en egen orsaksmekanism som deklarativ specifikation, en förregistrerad förutsägelse om dess identifierbarhet, och undersökningen när labbet gömt mekanismen i okända system. Förutsägelsen avgörs av labbets uppräkning, undersökningen av evidensgrinden; inget av det är Oraklets eget omdöme.

### act-map-design, seed 20261210

Ingen giltig mekanism (spec:truncated); inget påstående prövades.

## Kunskapsminne (VEM-Sci)

Från de senaste 59 körningarna med register (högst 200): 64 preliminärt stödda, 14 avvisade och 20 olösta påståenden. Labbets planering ser samma register och prioriterar där påståenden inte höll eller belägg saknas.

| Experiment | Stödda | Avvisade | Olösta (avstått / utan svar) | Vanligaste felorsaker | Lärprioritet |
| --- | --- | --- | --- | --- | --- |
| act-map-design | 1 | 1 | 12 (1 / 11) | svaret klipptes vid tokengränsen ×11; fel minsta antal ingrepp ×1 | 0.88 |
| act-map-tree | 4 | 0 | 3 (1 / 2) | svaret klipptes vid tokengränsen (nivå 4) ×2 | 0.44 |
| rankscreen-consistency | 29 | 12 | 0 (0 / 0) | avvisat av verifieraren ×12 | 0.30 |
| act-map-transfer | 16 | 1 | 5 (2 / 3) | svaret klipptes vid tokengränsen (nivå 4) ×2; ingreppen täckte inte roten och mediatorn ×1 | 0.29 |
| act-map-budget | 2 | 0 | 0 (0 / 0) | – | 0.25 |
| dowhy-backdoor | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| sympy-quadratic | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| rankscreen-rank-deficit | 6 | 0 | 0 (0 / 0) | – | 0.13 |

"Preliminärt stött" gäller bara det testade fallet och dess verifierare, aldrig etablerad vetenskap.

## DeepRAP-mått

Från 59 sparade labbkörningar med VEM-Sci-register (högst 200). Bara experimentens egna oberoende verifierare avgör; varje siffra visas med sitt underlag. Få fall ger stor osäkerhet.

| Förmåga | Mått | Värde | Underlag |
| --- | --- | --- | --- |
| Resonemang | Påståenden som höll vid verifiering | 82 % | 64 stödda, 14 avvisade |
| Resonemang | Olösta (avstått / utan svar) | 20 (4 / 16) | 98 påståenden |
| Resonemang | Kalibrering: angiven säkerhet mot andel rätt (Brier) | 99 % mot 82 % (0.1794) | 83 fall |
| Abstraktion | ACT-MAP direkt: rätt beslut | 82 % | 14 av 17; per nivå 2: 6/6, 3: 5/6, 4: 3/5 |
| Abstraktion | ACT-MAP trädsökning v1: rätt beslut | 50 % | 1 av 2; per nivå 3: 1/1, 4: 0/1 |
| Abstraktion | ACT-MAP trädsökning: rätt beslut | 80 % | 4 av 5; per nivå 3: 3/3, 4: 1/2 |
| Abstraktion | ACT-MAP två ingrepp: rätt beslut | 100 % | 2 av 2; per nivå 2: 2/2 |
| Abstraktion | ACT-MAP egen mekanism: rätt beslut | 100 % | 2 av 2; per nivå 3: 2/2 |
| Abstraktion | Felaktigt godkända överföringar | 0 | alla ACT-MAP-fall |
| Planering | Ingrepp per rätt fall: Oraklet mot uppräkningsbaslinjen | 2.913 mot 2.6522 | 23 fall där båda hade rätt |
| Planering | Två ingrepp: det andra fullbordade täckningen | 100 % | 2 av 2 fall där det var möjligt |
| Planering | Planeringen valde högsta lärprioritet | 19 av 48 | körningar planerade med minnet; relativ placering i snitt 0.4387 (0 = högst), 6 val av obeprövat experiment |

## OpenAI:s matematiksamling

Oraklet läser tre resultatfamiljer om dagen ur [openai/math](https://github.com/openai/math), i katalogens ordning ([research/openai-math/katalog.json](https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/main/research/openai-math/katalog.json)). Samlingen är rådata från en ej släppt modell; resultaten är ogranskade påståenden. Citaten är kontrollerade ordagrant mot familjens sammanfattning, men resten är Oraklets tolkning och inte granskad.

| Familj | Ämne | Lean | Kod |
| --- | --- | --- | --- |
| 112. [Beyond the square-root exponent for depth-three circuits](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Beyond-the-Square-Root-Exponent-for-Depth-Three-Boolean-Circuits-September-23-2026) | Theoretical computer science | huvudresultat | nej |
| 113. [Approximate counting and entropy of perfect matchings](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/A-Fully-Polynomial-Randomized-Approximation-Scheme-for-Perfect-Matchings-in-General-Graphs-September-23-2026) | Theoretical computer science | huvudresultat | nej |
| 114. [Approximate counting of common integer polymatroid bases](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/An-FPRAS-for-Common-Integer-Polymatroid-Bases-with-Binary-Capacities-October-5-2026) | Theoretical computer science | huvudresultat | nej |

### 112. Beyond the square-root exponent for depth-three circuits

- **Citat:** "requires $2^{\\omega(\\sqrt n)}$ total gates in unbounded-fan-in OR–AND–OR circuits, at every sufficiently large input length."
- **Metod:** Deterministisk polynomtidskonstruktion av ett språk och analys av OR–AND–OR‑kretsar med obegränsad fan‑in.
- **Öppen fråga:** Kan liknande $2^{\\omega(\\sqrt n)}$‑nedre gränser demonstreras för djupare kretsar eller för kretsar med begränsad fan‑in?
- **Labbförslag:** Skriv ett Python‑script som för n≤8 enumererar alla OR‑AND‑OR‑kretsar med ≤10 grindar och verifierar att vissa funktioner kräver fler grindar än en given gräns.

### 113. Approximate counting and entropy of perfect matchings

- **Citat:** "Gives a fully polynomial randomized approximation scheme for counting perfect matchings in arbitrary finite simple graphs, with exact detection of zero counts."
- **Metod:** FPRAS baserad på Markovkedjor och Jerrum‑Sinclair‑algoritmen för perfekt matchning.
- **Öppen fråga:** Finns en deterministisk polynom‑tid algoritm med samma approximationsgaranti för perfekta matchningar?
- **Labbförslag:** Implementera FPRAS med networkx för små grafer (n≤10), jämför den uppskattade räknaren med exakt enumerering via permanenter.

### 114. Approximate counting of common integer polymatroid bases

- **Citat:** "Gives a fully polynomial randomized approximation scheme for counting common integer bases of two integral polymatroids of equal total rank, supplied by exact rank-value oracles."
- **Metod:** FPRAS som använder exakta rang‑värde‑orakler och polynomisk sampling av baser.
- **Öppen fråga:** Kan samma approximation uppnås utan orakelkall, när polymatroid‑representationen ges explicit?
- **Labbförslag:** Generera två små integrala polymatroider (n≤6), implementera rang‑värde‑orakler och kör FPRAS; jämför med exakt uppräkning av gemensamma baser.

## Begränsningar

- Oraklet läser bara sammanfattningar, inte hela artiklar, och högst tio per dag i den nuvarande budgeten.
- Fynd är modellens tolkning med ordagranna citat; citaten kontrolleras, men tolkningen är inte granskad av en människa.
- Hypoteser, granskningskö och nyhetskontroll är förslag till vidare granskning, inte resultat.

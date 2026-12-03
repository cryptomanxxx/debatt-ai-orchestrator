# Professor Oraklets dag – 2026-12-03

*Skriven automatiskt av Oraklets dagliga litteraturforskning. Siffrorna kommer från sparade rapporter, inte från en modells egen sammanfattning. Kandidater och hypoteser är overifierade; inget här påstår en ny vetenskaplig upptäckt.*

## Sammanfattning

- **Fält i dag:** AI för vetenskaplig upptäckt (sökfråga: AI agents scientific discovery)
- **Litteratur:** 20 träffar hittade, 9 sammanfattningar arkiverade, 5 sammanfattningar analyserade, 10 citerade fynd. Modellanrop: 7 av 14.
- **Ny hypoteskandidat:** 1
- **Problem Bank:** 2 nya problem registrerade automatiskt, 0 väntar på ditt godkännande
- **Experiment senaste dygnet:** 1 körningar, 1 av 1 fall godkända
- **Dagens artikel:** ingen i dag (texten hänvisade till underlag som inte finns; tidigare utkast avvisades: texten hänvisade till underlag som inte finns; texten hänvisade till underlag som inte finns)
- **OpenAI:s matematiksamling:** familj 088, 089, 090 (plats 85 av 373, varv 1); ingen läsning godkänd (ingen läsning godkändes)

## Litteratur

Pipelinen: delvis slutförd.

| Artikel | Status | Fynd |
| --- | --- | --- |
| Collaborative AI agents uncover compact symbolic patterns in human behaviour | summarized | 2 |
| Agentic AI for Scientific Discovery: A Survey of Progress, Challenges, and Future Directions | summarized | 1 |
| InsightPro: Condensed Domain Knowledge as a First Step toward Autonomous Research | summarized | 1 |
| Agentic AI systems for scientific discovery | unavailable | 0 |
| From AI for Science to Agentic Science: A Survey on Autonomous Scientific Discovery | insufficient\_evidence | 0 |
| Requirements Engineering with Generative AI: A Systematic Literature Review of Using AI Agents for Requirements Engineering Automation | summarized | 3 |
| System for systematic literature review using multiple AI agents: Concept and an empirical evaluation | summarized | 3 |

### Utdrag ur fynden

- **method:** The authors introduce HUME, a collaborative framework that combines dynamic multi‑agent equation discovery with human‑machine scientific validation. *(Collaborative AI agents uncover compact symbolic patterns in human behaviour)*
- **result:** HUME outperforms thirteen competing methods on six equation‑discovery benchmarks while keeping equations compact and robust to noise. *(Collaborative AI agents uncover compact symbolic patterns in human behaviour)*
- **limitation:** Literature review automation, system reliability, and ethical concerns are critical challenges that remain unresolved. *(Agentic AI for Scientific Discovery: A Survey of Progress, Challenges, and Future Directions)*
- **method:** Introduced InsightPro, a literature database that synthesizes AI research into compact insights and problems linked to supporting papers for agent use. *(InsightPro: Condensed Domain Knowledge as a First Step toward Autonomous Research)*
- **method:** The authors performed a systematic literature review of LLM-supported agent-based RE automation. *(Requirements Engineering with Generative AI: A Systematic Literature Review of Using AI Agents for R)*
- **result:** They identified 50 relevant studies, with 24 describing agent-based architectures and 26 providing benchmarks or evaluation resources. *(Requirements Engineering with Generative AI: A Systematic Literature Review of Using AI Agents for R)*
- **limitation:** The review notes remaining challenges such as hallucinations, scalability, and lack of standardized evaluation frameworks. *(Requirements Engineering with Generative AI: A Systematic Literature Review of Using AI Agents for R)*
- **method:** A multi‑AI‑agent system using LLMs fully automates the SLR workflow. *(System for systematic literature review using multiple AI agents: Concept and an empirical evaluatio)*

## Hypoteskandidat

**Fråga:** Which reported method remains robust under a matched, independent replication?

**Hypotes:** The proposed intervention changes the measured outcome relative to a matched baseline; the direction and magnitude remain to be tested.

Underlag: 2 artiklar, 0 rapporterade begränsningar att granska. Status: overifierad, inget experiment kört.

## Granskningskö (agentisk trädsökning)

Status: kräver verifiering.

## Nyhetskontroll (citeringsgraf)

ingen överlappning hittad inom budgeten; 10 senare verk att granska. Att inget hittas inom budgeten bevisar inte att idén är ny.

- Interaction-finder: automated literature-based discovery of biological entity associations with quote-level provenance (2026)
- PMark: Towards Robust and Distortion-free Semantic-level Watermarking with Channel Constraints (2026)
- Jr. AI Scientist and Its Risk Report: Autonomous Scientific Exploration from a Baseline Paper (2026)
- What Makes AI Research Replicable? Executable Knowledge Graphs as Scientific Knowledge Representations (2026)
- FlowPIE: Test-Time Scientific Idea Evolution with Flow-Guided Literature Exploration (2026)

## Problem Bank

- `oraklet-ratfit-baseline-001` → `ratfit-baseline`: registrerad i dag. Litteratur: Does targeted measurement selection reduce incorrect symbolic hypotheses? (1 artiklar)
- `oraklet-ratfit-feedback-001` → `ratfit-feedback`: registrerad i dag. Litteratur: Does targeted measurement selection reduce incorrect symbolic hypotheses? (1 artiklar)
- `oraklet-dowhy-backdoor-001` → `dowhy-backdoor`: redan registrerad. Litteratur: Does adjusting for an identified confounder recover a causal effect that the unadjusted association misstates? (5 artiklar)

Registrerade problem erbjuds den dagliga labbkörningen, som kan välja att arbeta på dem.

## Experiment senaste dygnet

| Experiment | Seed | Status | Godkända fall | Rak fråga (labbet/rak) |
| --- | --- | --- | --- | --- |
| rankscreen-consistency | 20261203 | driftfel | 1 av 1 | – |

## Kunskapsminne (VEM-Sci)

Från de senaste 52 körningarna med register (högst 200): 57 preliminärt stödda, 14 avvisade och 15 olösta påståenden. Labbets planering ser samma register och prioriterar där påståenden inte höll eller belägg saknas.

| Experiment | Stödda | Avvisade | Olösta (avstått / utan svar) | Vanligaste felorsaker | Lärprioritet |
| --- | --- | --- | --- | --- | --- |
| act-map-design | 1 | 1 | 8 (1 / 7) | svaret klipptes vid tokengränsen ×7; fel minsta antal ingrepp ×1 | 0.83 |
| act-map-tree | 4 | 0 | 3 (1 / 2) | svaret klipptes vid tokengränsen (nivå 4) ×2 | 0.44 |
| rankscreen-consistency | 24 | 12 | 0 (0 / 0) | avvisat av verifieraren ×12 | 0.34 |
| act-map-transfer | 14 | 1 | 4 (2 / 2) | ingreppen täckte inte roten och mediatorn ×1; interventions angav inte en egen målvariabel för vart och ett av de tre ingreppen (nivå 3) ×1 | 0.29 |
| act-map-budget | 2 | 0 | 0 (0 / 0) | – | 0.25 |
| dowhy-backdoor | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| sympy-quadratic | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| rankscreen-rank-deficit | 6 | 0 | 0 (0 / 0) | – | 0.13 |

"Preliminärt stött" gäller bara det testade fallet och dess verifierare, aldrig etablerad vetenskap.

## DeepRAP-mått

Från 52 sparade labbkörningar med VEM-Sci-register (högst 200). Bara experimentens egna oberoende verifierare avgör; varje siffra visas med sitt underlag. Få fall ger stor osäkerhet.

| Förmåga | Mått | Värde | Underlag |
| --- | --- | --- | --- |
| Resonemang | Påståenden som höll vid verifiering | 80 % | 57 stödda, 14 avvisade |
| Resonemang | Olösta (avstått / utan svar) | 15 (4 / 11) | 86 påståenden |
| Resonemang | Kalibrering: angiven säkerhet mot andel rätt (Brier) | 99 % mot 80 % (0.1959) | 76 fall |
| Abstraktion | ACT-MAP direkt: rätt beslut | 86 % | 12 av 14; per nivå 2: 5/5, 3: 4/5, 4: 3/4 |
| Abstraktion | ACT-MAP trädsökning v1: rätt beslut | 50 % | 1 av 2; per nivå 3: 1/1, 4: 0/1 |
| Abstraktion | ACT-MAP trädsökning: rätt beslut | 80 % | 4 av 5; per nivå 3: 3/3, 4: 1/2 |
| Abstraktion | ACT-MAP två ingrepp: rätt beslut | 100 % | 2 av 2; per nivå 2: 2/2 |
| Abstraktion | ACT-MAP egen mekanism: rätt beslut | 100 % | 2 av 2; per nivå 3: 2/2 |
| Abstraktion | Felaktigt godkända överföringar | 0 | alla ACT-MAP-fall |
| Planering | Ingrepp per rätt fall: Oraklet mot uppräkningsbaslinjen | 2.9048 mot 2.7143 | 21 fall där båda hade rätt |
| Planering | Två ingrepp: det andra fullbordade täckningen | 100 % | 2 av 2 fall där det var möjligt |
| Planering | Planeringen valde högsta lärprioritet | 15 av 41 | körningar planerade med minnet; relativ placering i snitt 0.4605 (0 = högst), 6 val av obeprövat experiment |

## OpenAI:s matematiksamling

Oraklet läser tre resultatfamiljer om dagen ur [openai/math](https://github.com/openai/math), i katalogens ordning ([research/openai-math/katalog.json](https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/main/research/openai-math/katalog.json)). Samlingen är rådata från en ej släppt modell; resultaten är ogranskade påståenden. Citaten är kontrollerade ordagrant mot familjens sammanfattning, men resten är Oraklets tolkning och inte granskad.

| Familj | Ämne | Lean | Kod |
| --- | --- | --- | --- |
| 088. [Sharp projection-body inequalities and a counterexample to simplex maximization](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/A-product-counterexample-to-the-simplex-maximum-for-projection-body-volume-September-24-2026) | Convex and metric geometry | huvudresultat | nej |
| 089. [Bounded-distortion L1 embeddings of planar and bounded-treewidth graphs](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/L1-Embeddings-of-Graphs-of-Bounded-Treewidth-September-23-2026) | Convex and metric geometry | huvudresultat | nej |
| 090. [Triangular-lattice optimality, long-range Riesz and Coulomb energies, and spherical logarithmic energy](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/A-sharp-Fourier-certificate-for-planar-circle-packing-September-23-2026) | Convex and metric geometry | delvis | ja |

- Familj 088: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 089: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 090: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).

## Begränsningar

- Oraklet läser bara sammanfattningar, inte hela artiklar, och högst tio per dag i den nuvarande budgeten.
- Fynd är modellens tolkning med ordagranna citat; citaten kontrolleras, men tolkningen är inte granskad av en människa.
- Hypoteser, granskningskö och nyhetskontroll är förslag till vidare granskning, inte resultat.

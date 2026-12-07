# Professor Oraklets dag – 2026-12-07

*Skriven automatiskt av Oraklets dagliga litteraturforskning. Siffrorna kommer från sparade rapporter, inte från en modells egen sammanfattning. Kandidater och hypoteser är overifierade; inget här påstår en ny vetenskaplig upptäckt.*

## Sammanfattning

- **Fält i dag:** AI för vetenskaplig upptäckt (sökfråga: AI agents scientific discovery)
- **Litteratur:** 30 träffar hittade, 8 sammanfattningar arkiverade, 6 sammanfattningar analyserade, 15 citerade fynd. Modellanrop: 6 av 14.
- **Ny hypoteskandidat:** 1
- **Problem Bank:** 0 nya problem registrerade automatiskt, 0 väntar på ditt godkännande
- **Experiment senaste dygnet:** 1 körningar, 3 av 3 fall godkända
- **Dagens artikel:** [Hur väl Oraklets resonemang håller](artiklar/2026-12-07.md)
- **OpenAI:s matematiksamling:** familj 100, 101, 102 (plats 97 av 373, varv 1); 2 av 3 läsningar godkända

## Litteratur

Pipelinen: delvis slutförd.

| Artikel | Status | Fynd |
| --- | --- | --- |
| Agentic AI for Scientific Discovery: A Survey of Progress, Challenges, and Future Directions | summarized | 1 |
| Copanion: Towards a Trustworthy Autonomous Research Agent | summarized | 3 |
| "Alongside us and not against us": Scientists on How Scientific AI Agents Can be Developed Responsibly | summarized | 2 |
| Agentic AI systems for scientific discovery | unavailable | 0 |
| Collaborative AI agents uncover compact symbolic patterns in human behaviour | summarized | 3 |
| Requirements Engineering with Generative AI: A Systematic Literature Review of Using AI Agents for Requirements Engineering Automation | summarized | 3 |
| System for systematic literature review using multiple AI agents: Concept and an empirical evaluation | summarized | 3 |
| Literature Review of AI Agents for Enterprise Teams | insufficient\_evidence | 0 |

### Utdrag ur fynden

- **limitation:** Literature review automation, system reliability, and ethical concerns are critical challenges that remain unresolved. *(Agentic AI for Scientific Discovery: A Survey of Progress, Challenges, and Future Directions)*
- **method:** Copanion combines experience-driven method evolution, structured evidence contracts, interactive Generative‑UI Reports, and both proactive and reactive human steering with budget‑aware execution. *(Copanion: Towards a Trustworthy Autonomous Research Agent)*
- **result:** Copanion raises paper‑review scores by about 7 % compared with the strongest baseline. *(Copanion: Towards a Trustworthy Autonomous Research Agent)*
- **result:** Copanion attains 25 % higher reasoning accuracy than Codex on post‑training tasks. *(Copanion: Towards a Trustworthy Autonomous Research Agent)*
- **method:** The study used semi‑structured interviews with 17 scientists from natural, applied, and social sciences. *("Alongside us and not against us": Scientists on How Scientific AI Agents Can be Developed Responsib)*
- **result:** Responsible AI use differed across researchers and fields, with some deliberately choosing not to adopt AI agents. *("Alongside us and not against us": Scientists on How Scientific AI Agents Can be Developed Responsib)*
- **method:** Introduces HUME, a collaborative framework combining multi-agent equation discovery with human‑machine scientific validation. *(Collaborative AI agents uncover compact symbolic patterns in human behaviour)*
- **method:** Uses adaptive strategies and asynchronous collaboration to coordinate specialized agents guided by physical priors and hierarchical equation structures. *(Collaborative AI agents uncover compact symbolic patterns in human behaviour)*

## Hypoteskandidat

**Fråga:** Which reported method remains robust under a matched, independent replication?

**Hypotes:** The proposed intervention changes the measured outcome relative to a matched baseline; the direction and magnitude remain to be tested.

Underlag: 3 artiklar, 0 rapporterade begränsningar att granska. Status: overifierad, inget experiment kört.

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

- `oraklet-ratfit-baseline-001` → `ratfit-baseline`: redan registrerad. Litteratur: Does targeted measurement selection reduce incorrect symbolic hypotheses? (1 artiklar)
- `oraklet-ratfit-feedback-001` → `ratfit-feedback`: redan registrerad. Litteratur: Does targeted measurement selection reduce incorrect symbolic hypotheses? (1 artiklar)
- `oraklet-dowhy-backdoor-001` → `dowhy-backdoor`: redan registrerad. Litteratur: Does adjusting for an identified confounder recover a causal effect that the unadjusted association misstates? (3 artiklar)

Registrerade problem erbjuds den dagliga labbkörningen, som kan välja att arbeta på dem.

## Experiment senaste dygnet

| Experiment | Seed | Status | Godkända fall | Rak fråga (labbet/rak) |
| --- | --- | --- | --- | --- |
| rankscreen-consistency | 20261207 | passed | 3 av 3 | – |

## Kunskapsminne (VEM-Sci)

Från de senaste 56 körningarna med register (högst 200): 64 preliminärt stödda, 14 avvisade och 17 olösta påståenden. Labbets planering ser samma register och prioriterar där påståenden inte höll eller belägg saknas.

| Experiment | Stödda | Avvisade | Olösta (avstått / utan svar) | Vanligaste felorsaker | Lärprioritet |
| --- | --- | --- | --- | --- | --- |
| act-map-design | 1 | 1 | 9 (1 / 8) | svaret klipptes vid tokengränsen ×8; fel minsta antal ingrepp ×1 | 0.85 |
| act-map-tree | 4 | 0 | 3 (1 / 2) | svaret klipptes vid tokengränsen (nivå 4) ×2 | 0.44 |
| rankscreen-consistency | 29 | 12 | 0 (0 / 0) | avvisat av verifieraren ×12 | 0.30 |
| act-map-transfer | 16 | 1 | 5 (2 / 3) | svaret klipptes vid tokengränsen (nivå 4) ×2; ingreppen täckte inte roten och mediatorn ×1 | 0.29 |
| act-map-budget | 2 | 0 | 0 (0 / 0) | – | 0.25 |
| dowhy-backdoor | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| sympy-quadratic | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| rankscreen-rank-deficit | 6 | 0 | 0 (0 / 0) | – | 0.13 |

"Preliminärt stött" gäller bara det testade fallet och dess verifierare, aldrig etablerad vetenskap.

## DeepRAP-mått

Från 56 sparade labbkörningar med VEM-Sci-register (högst 200). Bara experimentens egna oberoende verifierare avgör; varje siffra visas med sitt underlag. Få fall ger stor osäkerhet.

| Förmåga | Mått | Värde | Underlag |
| --- | --- | --- | --- |
| Resonemang | Påståenden som höll vid verifiering | 82 % | 64 stödda, 14 avvisade |
| Resonemang | Olösta (avstått / utan svar) | 17 (4 / 13) | 95 påståenden |
| Resonemang | Kalibrering: angiven säkerhet mot andel rätt (Brier) | 99 % mot 82 % (0.1794) | 83 fall |
| Abstraktion | ACT-MAP direkt: rätt beslut | 82 % | 14 av 17; per nivå 2: 6/6, 3: 5/6, 4: 3/5 |
| Abstraktion | ACT-MAP trädsökning v1: rätt beslut | 50 % | 1 av 2; per nivå 3: 1/1, 4: 0/1 |
| Abstraktion | ACT-MAP trädsökning: rätt beslut | 80 % | 4 av 5; per nivå 3: 3/3, 4: 1/2 |
| Abstraktion | ACT-MAP två ingrepp: rätt beslut | 100 % | 2 av 2; per nivå 2: 2/2 |
| Abstraktion | ACT-MAP egen mekanism: rätt beslut | 100 % | 2 av 2; per nivå 3: 2/2 |
| Abstraktion | Felaktigt godkända överföringar | 0 | alla ACT-MAP-fall |
| Planering | Ingrepp per rätt fall: Oraklet mot uppräkningsbaslinjen | 2.913 mot 2.6522 | 23 fall där båda hade rätt |
| Planering | Två ingrepp: det andra fullbordade täckningen | 100 % | 2 av 2 fall där det var möjligt |
| Planering | Planeringen valde högsta lärprioritet | 16 av 45 | körningar planerade med minnet; relativ placering i snitt 0.468 (0 = högst), 6 val av obeprövat experiment |

## OpenAI:s matematiksamling

Oraklet läser tre resultatfamiljer om dagen ur [openai/math](https://github.com/openai/math), i katalogens ordning ([research/openai-math/katalog.json](https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/main/research/openai-math/katalog.json)). Samlingen är rådata från en ej släppt modell; resultaten är ogranskade påståenden. Citaten är kontrollerade ordagrant mot familjens sammanfattning, men resten är Oraklets tolkning och inte granskad.

| Familj | Ämne | Lean | Kod |
| --- | --- | --- | --- |
| 100. [Cylinder coverings below the half-area bound](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Finite-angular-cylinder-covers-below-the-half-area-bound-September-27-2026) | Convex and metric geometry | delvis | nej |
| 101. [The sharp simplex conjecture for isotropic constants](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/A-sharp-entropy-bound-and-the-simplex-inequality-for-isotropic-constants-October-5-2026) | Convex and metric geometry | nej | ja; omkörd: pass |
| 102. [The Unique Games Conjecture and optimal approximation thresholds](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/A-Direct-Proof-of-Optimal-Max-Cut-Hardness-September-23-2026) | Theoretical computer science | huvudresultat | nej |

### 101. The sharp simplex conjecture for isotropic constants

- **Citat:** "Proves that simplices uniquely maximize the isotropic constant among convex bodies in every dimension, resolving the strong isotropic constant conjecture."
- **Metod:** Analytisk konvex geometri med affina transformationer och entropi‑nedre gränser.
- **Öppen fråga:** Kan man beskriva alla konvexa kroppar som nästan når isotropikonstantens maximum, och hur snabbt avståndet minskar med dimensionen?
- **Labbförslag:** Generera slumpmässiga konvexa polytoper i ℝ^3 med Python, approximera deras isotropikonstant och jämför med värdet för en simplex.

### 102. The Unique Games Conjecture and optimal approximation thresholds

- **Citat:** "Proves Khot's Unique Games Conjecture."
- **Metod:** Direkta reduktioner baserade på PCP‑teori och Label‑Cover‑hårdhet.
- **Öppen fråga:** Vilken exakt approximationsgräns gäller för Sparsest Cut under antagandet Unique Games Conjecture?
- **Labbförslag:** Implementera reduktionen från ett litet Unique‑Games‑instans till Max‑Cut och mät cut‑vikten jämfört med Goemans‑Williamson‑approximationen.

- Familj 100: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).

## Begränsningar

- Oraklet läser bara sammanfattningar, inte hela artiklar, och högst tio per dag i den nuvarande budgeten.
- Fynd är modellens tolkning med ordagranna citat; citaten kontrolleras, men tolkningen är inte granskad av en människa.
- Hypoteser, granskningskö och nyhetskontroll är förslag till vidare granskning, inte resultat.

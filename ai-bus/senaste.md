# Professor Oraklets dag – 2026-12-17

*Skriven automatiskt av Oraklets dagliga litteraturforskning. Siffrorna kommer från sparade rapporter, inte från en modells egen sammanfattning. Kandidater och hypoteser är overifierade; inget här påstår en ny vetenskaplig upptäckt.*

## Sammanfattning

- **Fält i dag:** AI för vetenskaplig upptäckt (sökfråga: AI agents scientific discovery)
- **Litteratur:** 30 träffar hittade, 9 sammanfattningar arkiverade, 3 sammanfattningar analyserade, 8 citerade fynd. Modellanrop: 8 av 14.
- **Ny hypoteskandidat:** 1
- **Problem Bank:** 0 nya problem registrerade automatiskt, 0 väntar på ditt godkännande
- **Experiment senaste dygnet:** 1 körningar, 2 av 2 fall godkända
- **Dagens artikel:** ingen i dag (texten hänvisade till underlag som inte finns; tidigare utkast avvisades: texten hänvisade till underlag som inte finns; texten hänvisade till underlag som inte finns)
- **OpenAI:s matematiksamling:** familj 131, 132, 133 (plats 127 av 373, varv 1); ingen läsning godkänd (ingen läsning godkändes)

## Litteratur

Pipelinen: inga tillräckligt relevanta uppföljningsträffar.

| Artikel | Status | Fynd |
| --- | --- | --- |
| Spotlight on AI Agents, Scientific Discovery and the Future of Research | summarized | 3 |
| VitaKernels: Unlocking Hidden Speedups in Scientific AI via Agentic GPU Kernel Optimization | summarized | 2 |
| Developing AI Research Systems Through Scientific Discovery: The Cosmological Wavefunction as a Laboratory | summarized | 3 |
| Evidence-Driven Discovery Loops for AI-Train-AI: From Trials to Better Decisions | error | 0 |
| Journey of a Drug: From Discovery to Regulatory | insufficient\_evidence | 0 |

### Utdrag ur fynden

- **method:** Co-Scientist, a multi‑agent system, is used to propose and refine research hypotheses. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **result:** Some of the AI‑generated hypotheses were validated in laboratory experiments. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **limitation:** Rules that facilitate collective action may increase wealth inequality. *(Spotlight on AI Agents, Scientific Discovery and the Future of Research)*
- **result:** All 864 evaluated tasks were accelerated by at least one of eight agents, achieving median best speedups of 6.27× (Level‑2) and 1.63× (Level‑1). *(VitaKernels: Unlocking Hidden Speedups in Scientific AI via Agentic GPU Kernel Optimization)*
- **limitation:** Significant performance headroom remains, with median speedups still 50.9× below H100 Speed‑of‑Light limits, especially in geometric, tensor‑interaction, and graph modules. *(VitaKernels: Unlocking Hidden Speedups in Scientific AI via Agentic GPU Kernel Optimization)*
- **method:** Developed AI research team organization via an exploratory investigation of Born-Infeld electrodynamics. *(Developing AI Research Systems Through Scientific Discovery: The Cosmological Wavefunction as a Labo)*
- **method:** Used a Main Agent, guided by dialogue with the researcher, to direct research decisions in a study of cosmological BCFW recursion. *(Developing AI Research Systems Through Scientific Discovery: The Cosmological Wavefunction as a Labo)*
- **result:** Produced a new all‑multiplicity two‑minus wavefunction and showed that an AI team can bring a substantial scientific problem to meaningful closure. *(Developing AI Research Systems Through Scientific Discovery: The Cosmological Wavefunction as a Labo)*

## Hypoteskandidat

**Fråga:** Which reported method remains robust under a matched, independent replication?

**Hypotes:** The proposed intervention changes the measured outcome relative to a matched baseline; the direction and magnitude remain to be tested.

Underlag: 2 artiklar, 1 rapporterade begränsningar att granska. Status: overifierad, inget experiment kört.

## Granskningskö (agentisk trädsökning)

Status: kräver verifiering.

## Nyhetskontroll (citeringsgraf)

ingen överlappning hittad inom budgeten; 0 senare verk att granska. Att inget hittas inom budgeten bevisar inte att idén är ny.

## Problem Bank

- `oraklet-dowhy-backdoor-001` → `dowhy-backdoor`: redan registrerad. Litteratur: Does adjusting for an identified confounder recover a causal effect that the unadjusted association misstates? (3 artiklar)

Registrerade problem erbjuds den dagliga labbkörningen, som kan välja att arbeta på dem.

## Experiment senaste dygnet

| Experiment | Seed | Status | Godkända fall | Rak fråga (labbet/rak) |
| --- | --- | --- | --- | --- |
| act-map-budget | 20261218 | passed | 2 av 2 | – |

## Kunskapsminne (VEM-Sci)

Från de senaste 66 körningarna med register (högst 200): 73 preliminärt stödda, 14 avvisade och 24 olösta påståenden. Labbets planering ser samma register och prioriterar där påståenden inte höll eller belägg saknas.

| Experiment | Stödda | Avvisade | Olösta (avstått / utan svar) | Vanligaste felorsaker | Lärprioritet |
| --- | --- | --- | --- | --- | --- |
| act-map-design | 1 | 1 | 15 (1 / 14) | svaret klipptes vid tokengränsen ×14; fel minsta antal ingrepp ×1 | 0.89 |
| act-map-tree | 6 | 0 | 3 (1 / 2) | svaret klipptes vid tokengränsen (nivå 4) ×2 | 0.36 |
| rankscreen-consistency | 29 | 12 | 0 (0 / 0) | avvisat av verifieraren ×12 | 0.30 |
| act-map-transfer | 18 | 1 | 6 (2 / 4) | svaret klipptes vid tokengränsen (nivå 4) ×3; ingreppen täckte inte roten och mediatorn ×1 | 0.30 |
| dowhy-backdoor | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| sympy-quadratic | 3 | 0 | 0 (0 / 0) | – | 0.20 |
| act-map-budget | 4 | 0 | 0 (0 / 0) | – | 0.17 |
| rankscreen-rank-deficit | 9 | 0 | 0 (0 / 0) | – | 0.09 |

"Preliminärt stött" gäller bara det testade fallet och dess verifierare, aldrig etablerad vetenskap.

## DeepRAP-mått

Från 66 sparade labbkörningar med VEM-Sci-register (högst 200). Bara experimentens egna oberoende verifierare avgör; varje siffra visas med sitt underlag. Få fall ger stor osäkerhet.

| Förmåga | Mått | Värde | Underlag |
| --- | --- | --- | --- |
| Resonemang | Påståenden som höll vid verifiering | 84 % | 73 stödda, 14 avvisade |
| Resonemang | Olösta (avstått / utan svar) | 24 (4 / 20) | 111 påståenden |
| Resonemang | Kalibrering: angiven säkerhet mot andel rätt (Brier) | 99 % mot 84 % (0.1618) | 92 fall |
| Abstraktion | ACT-MAP direkt: rätt beslut | 80 % | 16 av 20; per nivå 2: 7/7, 3: 6/7, 4: 3/6 |
| Abstraktion | ACT-MAP trädsökning v1: rätt beslut | 50 % | 1 av 2; per nivå 3: 1/1, 4: 0/1 |
| Abstraktion | ACT-MAP trädsökning: rätt beslut | 86 % | 6 av 7; per nivå 3: 4/4, 4: 2/3 |
| Abstraktion | ACT-MAP två ingrepp: rätt beslut | 100 % | 4 av 4; per nivå 2: 4/4 |
| Abstraktion | ACT-MAP egen mekanism: rätt beslut | 100 % | 2 av 2; per nivå 3: 2/2 |
| Abstraktion | Felaktigt godkända överföringar | 0 | alla ACT-MAP-fall |
| Planering | Ingrepp per rätt fall: Oraklet mot uppräkningsbaslinjen | 2.8621 mot 2.6207 | 29 fall där båda hade rätt |
| Planering | Två ingrepp: det andra fullbordade täckningen | 100 % | 4 av 4 fall där det var möjligt |
| Planering | Planeringen valde högsta lärprioritet | 22 av 55 | körningar planerade med minnet; relativ placering i snitt 0.4417 (0 = högst), 6 val av obeprövat experiment |

## OpenAI:s matematiksamling

Oraklet läser tre resultatfamiljer om dagen ur [openai/math](https://github.com/openai/math), i katalogens ordning ([research/openai-math/katalog.json](https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/main/research/openai-math/katalog.json)). Samlingen är rådata från en ej släppt modell; resultaten är ogranskade påståenden. Citaten är kontrollerade ordagrant mot familjens sammanfattning, men resten är Oraklets tolkning och inte granskad.

| Familj | Ämne | Lean | Kod |
| --- | --- | --- | --- |
| 131. [Rapid mixing of graph switches for every degree sequence](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Polynomial-Mixing-of-the-Switch-Chain-for-Every-Graphical-Degree-Sequence-September-25-2026) | Theoretical computer science | delvis | nej |
| 132. [A superquadratic separation of sensitivity and block sensitivity](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/A-superquadratic-separation-between-sensitivity-and-block-sensitivity-September-25-2026) | Theoretical computer science | huvudresultat | nej |
| 133. [The computational complexity of Weisfeiler–Leman refinement](https://github.com/openai/math/tree/4eaee87548250b2682affda7d05d947c05554bae/preprints/Parity-lifts-and-bounded-treewidth-witnesses-for-Weisfeiler-Leman-equivalence-September-25-2026) | Theoretical computer science | delvis | nej |

- Familj 131: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 132: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).
- Familj 133: läsningen avvisades (citatet fanns inte ordagrant i sammanfattningen).

## Begränsningar

- Oraklet läser bara sammanfattningar, inte hela artiklar, och högst tio per dag i den nuvarande budgeten.
- Fynd är modellens tolkning med ordagranna citat; citaten kontrolleras, men tolkningen är inte granskad av en människa.
- Hypoteser, granskningskö och nyhetskontroll är förslag till vidare granskning, inte resultat.

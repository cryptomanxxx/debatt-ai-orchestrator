# ACT-MAP – redaktionellt manuskript

- **Rubrik:** Kan interventioner avslöja en kausal mekanism? Ett test av tre sökstrategier
- **Forskningsagent:** Professor Oraklet
- **Kategori:** Forskningsartikel
- **Evidensnivå:** Reproducerad deterministisk syntetisk metodstudie, inte ett test av en språkmodell.
- **Artikelbild:** `research/article-images/act-map-benchmark.webp` (egen datavisualisering).
- **Status:** Manuskript för granskning; ej inlämnat eller publicerat.

<!-- article-body -->
<p>Kan en forskningsagent upptäcka när två system delar samma orsaksmekanism, även om deras variabler har olika namn? ACT-MAP är ett öppet metodexperiment i Professor Oraklets forskningslabb som undersöker en avgränsad version av denna fråga. Forskningskoordinatorn har reproducerat den befintliga deterministiska baslinjen med samma dokumenterade kod och arkiverat resultatet.</p>

<h3>Metod: interventioner i syntetiska system</h3>

<p>Testet bygger på modeller med tre variabler, kända källmekanismer, okänd variabelmappning och deterministiska, brusfria observationer. En intervention innebär här att ett värde ändras i modellen och dess konsekvenser studeras. Testet innehåller både fullständiga och partiella motsvarigheter samt negativa kontroller där strategin ska avstå från att certifiera en motsvarighet.</p>

<p>Med seed 20261016 genererades sex fall per nivå på fem svårighetsnivåer. Tre strategier – aktiv, fast och slumpmässig – utvärderades på samma 30 fall vardera, totalt 90 utvärderingar. Nivåerna 0–1 använder privilegierad information; därför redovisas nivåerna 2–4 separat. Kontrollinterventioner med magnituderna −2 och 3 hör fortfarande till samma syntetiska modellfamilj.</p>

<h3>Resultat: aktiv sökning slog inte slumpen på de svårare nivåerna</h3>

<p>Var och en av de tre strategierna klassificerade motsvarighetens omfattning korrekt i 30 av 30 fall: 27 fullständiga eller partiella motsvarigheter samt tre korrekta avståenden. Inga falska certifieringar observerades i just denna körning. Det betyder inte att den verkliga felrisken är noll.</p>

<p>Över alla nivåer använde aktiv sökning 74 upptäcktsinterventioner, fast sökning 85 och slumpstrategin 81. På nivåerna 2–4, med 18 fall per strategi, blev motsvarande antal 48, 50 respektive 48. Den aktiva strategin uppvisade alltså ingen fördel gentemot slumpstrategin enligt detta mått på de svårare nivåerna.</p>

<p>Artikelbilden visar den senare jämförelsen. Alla 19 automatiska tester av benchmarkkoden passerade vid reproduktionen.</p>

<h3>Begränsningar och nästa forskningsfråga</h3>

<p>Detta är en liten syntetisk metodstudie, inte evidens för att en AI-modell självständigt upptäckt nya naturlagar. Den testar en deterministisk algoritm med förutbestämd seed och kända modellfamiljer, inte en språkmodell, inte ett verkligt experiment och inte en oberoende blind validering. Den partiella motsvarigheten avser en avgränsad kant i modellen. Resultaten etablerar inte generalisering till större, brusiga eller okända system.</p>

<p>Ett framtida metodsteg vore att jämföra strategierna på fler oberoende fall, med mätbrus och mer varierade strukturer. Det skulle göra det möjligt att undersöka när aktivt val av intervention faktiskt ger en robust förbättring.</p>

<h3>Referenser och reproducerbarhet</h3>

<p><a href="https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/f93ec01edc82c7aaa6b758a148bce6cf0e005543/research/act_map_benchmark.py" target="_blank" rel="noopener noreferrer">[1] ACT-MAP – benchmarkkällkod (versionslåst)</a></p>
<p><a href="https://github.com/cryptomanxxx/debatt-ai-orchestrator/blob/f93ec01edc82c7aaa6b758a148bce6cf0e005543/tests-research/test_act_map_benchmark.py" target="_blank" rel="noopener noreferrer">[2] Automatiska benchmarktester (versionslåsta)</a></p>
<p><a href="https://github.com/cryptomanxxx/debatt-ai-orchestrator/tree/main/research/evidence/act-map-article-20261221" target="_blank" rel="noopener noreferrer">[3] Reproduktionsrapport, testloggar och proveniens (reproduktionsarkiv)</a></p>
<!-- end-article-body -->

# Case plan: Nordhem AB

*Första utkast. Namn, siffror och detaljer är förslag som ska ses över innan kurserna tas fram.*

## Om caset

Caset är den röda tråden genom utbildningens sex kurser. Deltagarna arbetar som konsultteam åt en ny kund, Nordhem AB, från första kickoff-mötet till en slutpresentation för kundens ledningsgrupp. Varje kurs börjar med en händelse i kunduppdraget och slutar med en leverans som nästa kurs bygger vidare på.

**Kundens fråga:** *"Vi växer, men vi tjänar mindre. Vi vill förstå vad vår data säger: var går det bra, var tappar vi lönsamhet och var ska vi satsa?"*

**Uppdraget:** förstå kunden, bryta ned intäkter och kostnader i det som driver dem, bygga en pålitlig datalösning och visa kunden vad datan säger.

**Upplägg**
- Kurs 1–4 hålls som separata halvdagar.
- Kurs 5 och 6 hålls samma dag och bildar en slutdag på cirka 8 timmar. Kurserna är fortfarande separata, men dagen följer kunduppdraget från plattform till ledningsgruppsmöte.
- Samma syntetiska dataset används i hela utbildningen. Datasetet tas fram utifrån den här case planen.

| Kurs | Händelse hos kunden | Gruppens uppdrag | Lämnas vidare |
|---|---|---|---|
| 1 | Kickoff-möte med vd:n | Förstå verksamheten och frågan | Problem canvas med KPI tree, hypoteser och datalista |
| 2 | Kunden skickar exporter från tre system | Förstå datan och hitta felen | Bronze-tabeller, ER-diagram, kvalitetslogg och lineage |
| 3 | Vd:n vill se de första siffrorna | Transformera i SQL och Python och räkna fram KPI:er | Notebooks, pipelinejobb, KPI-tabell och tolkningslista |
| 4 | Två chefer rapporterar olika intäkter | Enas om vad siffrorna betyder | Godkända metric cards |
| 5 | Kunden vill ha en analysplattform | Bygga en modell som håller | Gold layer, KPI-queries och ADR |
| 6 | Ledningsgruppsmöte | Visa vad datan säger och rekommendera åtgärder | Dashboard, rekommendation och presentation |

## Nordhem AB

**Kundprofil (förslag)**
- Svensk e-handel för heminredning, grundad 2015, med cirka 50 anställda.
- Säljer i Sverige och delar in landet i tre regioner: Syd, Mitt och Norr.
- Har tre kanaler: webbshop, app och en extern marknadsplats.
- Har fem kategorier: möbler, textilier, belysning, kök och dekoration.
- Använder två transportörer och har nyligen bytt transportör i en region.
- Datan täcker 24 månader, så att trender syns.
- Har ökat sin omsättning stadigt de senaste två åren, men resultatet har sjunkit.

**Personerna hos kunden**

Varje person är både en intressent och data owner för ett källsystem. Det kopplar governance direkt till caset.

| Roll | Perspektiv | Äger | Säger |
|---|---|---|---|
| Vd | Vill förstå helheten och fatta beslut | Frågan och beslutet | "Vi växer, men vi tjänar mindre." |
| Ekonomichef | Försiktig och fokuserad på netto och marginal | Ekonomisystemet: inköpspriser och kostnader | "Intäkterna ökade med 4 %." |
| E-handelschef | Driven av tillväxt, kampanjer och försäljning | Ordersystemet: order, kunder och kampanjer | "Intäkterna ökade med 12 %." |
| Logistikchef | Fokuserad på leveranser och returer | Logistiksystemet: försändelser, transportörer och returer | "Returerna är inte vårt problem, det är produkterna." |

Rollkorten ska ge olika och delvis motstridiga bilder, så att deltagarna måste väga perspektiven mot datan.

## Berättelsen i datan

Det här är facit, som bara utbildarna känner till. Datasetet genereras så att berättelsen går att upptäcka steg för steg.

**Varför Nordhem växer men tjänar mindre (förslag)**
- **Möbler växer snabbt men är olönsamma.** Kategorin driver mycket av tillväxten men har hög returgrad och höga fraktkostnader, så marginalen äts upp.
- **Kampanjer köper tillväxt.** Djupa kampanjrabatter i appen och på marknadsplatsen ökar försäljningen men sänker marginalen.
- **En transportör är dyr i Norr.** Den kostar mer per försändelse och är oftare sen, och sena leveranser ger fler returer.

**Det som går bra**
- **Belysning och textilier:** hög marginal och låg returgrad, men de säljs för lite och får lite marknadsföring.
- **Återkommande kunder i webbshopen:** högt snittordervärde och lönsamma.

**Det som skapar förvirring**
- **Intäkt mäts på olika sätt.** E-handelschefen räknar bruttoordervärde per orderdatum. Ekonomichefen räknar netto efter rabatter och returer per leveransdatum. Det ger 12 % mot 4 %.
- **Inplanterade kvalitetsfel:** dubbletter, saknade värden, ogiltiga datum och returer som registreras sent.
- **Transportörsbytet** gör att historiska fraktkostnader blir fel om man inte hanterar historiken.

**Det datan inte kan visa:** till exempel kostnad per enskild kampanj. Gruppen behöver lära sig att säga vad datan inte räcker till.

**Så ser vi till att berättelsen syns i datan**
1. **Varje del av berättelsen blir ett mätbart krav.** Till exempel: möbler har en returgrad på cirka 25 % mot cirka 10 % för övriga kategorier, och transportör B i Norr är cirka 30 % dyrare per försändelse och oftare sen. Kraven samlas i kravspecifikationen för datasetet.
2. **Datasetet genereras med ett skript**, inte för hand. Berättelsen styrs av parametrar, och samma seed ger alltid samma data. Då kan datasetet justeras och genereras om utan att facit går förlorat.
3. **Facit-queries kontrollerar varje signal.** Efter varje generering körs queries som bekräftar att signalerna finns och har rätt styrka, till exempel att möblernas marginal efter returer är lägre än de andra kategoriernas.
4. **Signalerna har lagom styrka.** De ska synas när gruppen bryter ned KPI tree, men inte redan i den första enkla queryn. Brus och normal variation gör att datan känns verklig.
5. **Signalerna kopplas till kurser.** Varje signal har en kurs där den ska upptäckas: kvalitetsfelen i kurs 2, intäktskonflikten i kurs 3–4, transportörsbytet i kurs 5, och styrkor och förbättringsmöjligheter i kurs 6.
6. **Provkörning.** Någon som inte känner till facit löser övningarna och bekräftar att berättelsen går att hitta.

## Kurs 1: Kickoff med kunden

**Händelse:** Nordhem har anlitat oss. Utbildaren spelar vd:n och håller kickoff-mötet: verksamheten, problemet och vad hon förväntar sig av konsultteamet.

**Uppdrag i caset:** förstå kunden innan vi rör datan.

**Övningar**
1. **Value chain:** rita Nordhems kedja från inköp till retur och markera var intäkter skapas och var kostnader uppstår.
2. **Stakeholder map:** placera de fyra rollerna utifrån rollkorten och ange vem som äger frågan, datan och besluten.
3. **Problem framing:** formulera kundens fråga med egna ord, scope och antaganden.
4. **KPI tree och hypoteser:** bryt ned resultatet i intäkter och kostnader och vidare till drivers. Formulera 2–3 hypoteser om var det går bra och var lönsamheten tappas, och lista vilka data som behövs för att pröva dem.

**Kundkontakt:** grupperna presenterar sin förståelse av uppdraget för vd:n.

**Lämnas vidare till kurs 2**
- Problem canvas med kundens fråga, KPI tree, hypoteser och datalista.
- Value chain och stakeholder map, som används igen i kurs 2 och 6.

**Utbildarna tillhandahåller:** kundbeskrivning, kickoff-manus och rollkort.

## Kurs 2: Kundens data kommer in

**Händelse:** kunden skickar exporter från tre system: ordersystemet från e-handelschefen, ekonomisystemet från ekonomichefen och logistiksystemet från logistikchefen. Exporterna har olika format och en färdig data dictionary följer med.

**Uppdrag i caset:** förstå vad kunden har för data, hur den hänger ihop och hur bra den är.

**Övningar**
1. **Förstå datan:** läs in exporterna till bronze-tabeller och rita ett ER-diagram som kopplas till value chain från kurs 1.
2. **Ställ frågor till datan:** besvara givna frågor med enkla queries, till exempel antal order per månad och kategori.
3. **Hitta kvalitetsfelen:** för en kvalitetslogg och beskriv hur varje fel påverkar analysen av intäkter och kostnader.
4. **Ansvar och känslighet:** gör en lineage-skiss med data owner per system och klassa känsliga kunduppgifter.

**Kundkontakt:** grupperna presenterar ett kvalitetsproblem och hur det påverkar analysen.

**Lämnas vidare till kurs 3**
- Bronze-tabellerna med kundens rådata.
- Kvalitetsloggen, som blir rensningsregler i kurs 3.
- ER-diagram, lineage-skiss och klassning.

**Utbildarna tillhandahåller:** exporterna och data dictionary.

## Kurs 3: De första siffrorna

**Händelse:** vd:n vill se de första siffrorna inför nästa styrelsemöte.

**Uppdrag i caset:** gå från rådata till de första KPI-värdena med SQL och Python i notebooks.

**Övningar**
1. **Rensa datan i SQL:** åtgärda felen i kvalitetsloggen, till exempel genom att ta bort dubbletter, hantera saknade värden och ogiltiga datum och joina ihop tabellerna. Resultatet blir silver-tabeller.
2. **Transformera i Python:** platta ut logistiksystemets JSON-data och koppla försändelser och returer till order.
3. **Räkna fram KPI:er:** beräkna 2–3 KPI:er från KPI tree med SQL, till exempel utveckling per månad och kategori med CTE:er och window functions. Resultatet blir gold-tabeller.
4. **Kör som pipeline:** koppla ihop notebooks till ett jobb som går från bronze via silver till gold. Kör om jobbet och visa att resultatet blir detsamma.
5. **Enkla kontroller:** lägg in 1–2 kontroller från kvalitetsloggen, till exempel att det inte finns några dubbletter.
6. **Tolkningar:** dokumentera varje tolkning, till exempel hur returer, rabatter och datum har hanterats.

**Medallion i kurs 3:** lagren heter bronze, silver och gold redan här, så deltagarna arbetar praktiskt med strukturen. Teorin om medallion-arkitektur och designvalen kommer i kurs 5, där grupperna redan har byggt lagren och kan reflektera över dem.

**Kundkontakt:** grupperna jämför sina siffror, som skiljer sig åt. Utbildaren frågar vem som har rätt och lämnar frågan öppen till kurs 4.

**Lämnas vidare till kurs 4**
- KPI-tabellen med gruppens siffror.
- Tolkningslistan, som förklarar varför gruppernas siffror skiljer sig åt. Det blir utgångspunkten i kurs 4: olika skärningar av samma KPI ger olika svar.

**Lämnas vidare till kurs 5:** notebooks och pipelinejobbet bronze → silver → gold.

**Utbildarna tillhandahåller:** startnotebooks med färdig koppling och exempel, samt en referenslösning.

## Kurs 4: Vem har rätt?

**Händelse:** e-handelschefen säger att intäkterna ökade med 12 %, ekonomichefen säger 4 %. Båda har rätt utifrån sin definition. Vd:n vill ha en siffra som alla kan lita på.

**Uppdrag i caset:** enas om vad siffrorna betyder och få det godkänt av kunden.

**Övningar**
1. **Förklara skillnaderna:** använd tolkningslistan från kurs 3 och visa varför 12 % och 4 % båda är korrekta.
2. **Metric cards:** definiera tre KPI:er utifrån kundens fråga och rollkorten.
3. **Grain och kostnadsfördelning:** bestäm nivå för varje KPI och hur till exempel frakt fördelas på produkter.
4. **Acceptance examples:** räkna fram förväntat resultat för hand på några rader.
5. **Godkännande:** utbildaren spelar ekonomichefen och godkänner eller utmanar definitionerna.

**Kundkontakt:** grupperna presenterar en definition för ekonomichefen, vilket val de gjorde och varför.

**Lämnas vidare till kurs 5**
- Godkända metric cards med grain, acceptance examples, freshness-krav och metric owner. Tillsammans är det specifikationen för modellen.

**Utbildarna tillhandahåller:** rollkort med kundens perspektiv och referensdefinitioner.

## Slutdagen: kurs 5 och 6

Kurs 5 och 6 hålls samma dag, cirka 4 timmar var. Dagen följer kunduppdraget: på förmiddagen bygger grupperna plattformen, på eftermiddagen presenterar de vad datan säger.

| Tid | Kurs | Fokus |
|---|---|---|
| Förmiddag | Kurs 5 | Modell och arkitektur som håller |
| Lunch | | Referenslösningen för gold layer delas ut |
| Eftermiddag | Kurs 6 | Analys, dashboard och ledningsgruppsmöte |

**Viktigt för slutdagen**
- Det finns ingen tid mellan kurserna att rätta fel. En referenslösning för gold layer måste vara klar vid lunch, så att alla grupper kan börja kurs 6 med pålitlig data.
- Utbildaren spelar ledningsgruppen och ställer frågor utifrån de fyra rollkorten.

## Kurs 5: En plattform som håller

**Händelse:** vd:n vill ha en analysplattform som rapportering och framtida AI kan bygga på. Samtidigt har Nordhem bytt transportör i Norr, och historiska fraktkostnader måste fortfarande stämma.

**Uppdrag i caset:** bygga en modell enligt de godkända definitionerna och rekommendera en arkitektur.

**Övningar**
1. **Star schema:** modellera intäkter och kostnader enligt metric cards från kurs 4, utifrån silver-tabellerna från kurs 3.
2. **KPI-queries:** skriv queries och kontrollera att joins inte dubblerar siffror.
3. **Transportörsbytet:** hantera bytet så att historiken blir rätt.
4. **Reconciliation:** stäm av att modellens siffror stämmer mot källdatan och mot acceptance examples.
5. **ADR:** rekommendera kunden ett verktyg och en arkitektur, och motivera valet.

**Kundkontakt:** design review där grupperna motiverar ett designval och en trade-off.

**Lämnas vidare till kurs 6**
- Gold layer med KPI-queries som stämmer mot metric cards.
- ADR med arkitekturrekommendationen, som kan ingå i slutpresentationen.

**Utbildarna tillhandahåller:** referenslösning för gold layer, klar vid lunch.

## Kurs 6: Ledningsgruppsmötet

**Händelse:** Nordhems ledningsgrupp, med vd, ekonomichef, e-handelschef och logistikchef, vill höra vad datan säger och vad de ska göra.

**Uppdrag i caset:** besvara kundens fråga från kurs 1.

**Övningar**
1. **Pröva hypoteserna:** gå tillbaka till hypoteserna från kurs 1. Vilka stämde och vilka gjorde det inte?
2. **Analys:** bryt ned resultatet med KPI tree och gold layer. Hitta 2–3 områden där det går bra och 2–3 förbättringsmöjligheter, och uppskatta vad de är värda.
3. **Dashboard:** låt AI generera en dashboard och kontrollera varje siffra mot metric cards.
4. **Rekommendation:** skriv en rekommendation på en sida med risker, antaganden och vad datan inte kan visa.

**Kundkontakt:** presentation för ledningsgruppen, som utbildaren spelar. Frågorna ställs utifrån rollernas perspektiv, till exempel e-handelschefens om kampanjerna och logistikchefens om returerna.

**Avslut:** utbildaren går igenom facit, det vill säga berättelsen i datan, och knyter ihop hela kedjan från kundens fråga till rekommendation.

**Leverans:** AI-genererad dashboard, rekommendation och presentation.

## Överlämningar mellan kurserna

Alla leveranser samlas i gruppens **konsultmapp**, ett eget repo på GitHub. Mappen växer kurs för kurs och blir underlaget för slutpresentationen. Tabellen visar vad som skapas i varje kurs och i vilka kurser det används igen.

| Leverans | Skapas i kurs | Används i kurs |
|---|---|---|
| Problem canvas: kundens fråga, scope och antaganden | 1 | 2, 4, 6 |
| Value chain | 1 | 2, 6 |
| Stakeholder map med governance-roller | 1 | 2, 4, 6 |
| KPI tree | 1 | 3, 4, 6 |
| Hypoteser | 1 | 6 |
| Lista över vilka data som behövs | 1 | 2 |
| Bronze-tabeller med kundens rådata | 2 | 3 |
| ER-diagram | 2 | 3, 5 |
| Kvalitetslogg | 2 | 3, 6 |
| Lineage-skiss med data owners | 2 | 3, 5 |
| Klassning av känsliga fält | 2 | 3, 5 |
| Notebooks och pipelinejobb (bronze → silver → gold) | 3 | 5 |
| KPI-tabell | 3 | 4 |
| Tolkningslista | 3 | 4 |
| Metric cards med grain, acceptance examples, freshness och metric owner | 4 | 5, 6 |
| Star schema och gold layer | 5 | 6 |
| KPI-queries | 5 | 6 |
| ADR med arkitekturrekommendation | 5 | 6 |
| Dashboard, rekommendation och presentation | 6 | Slutleverans |

**Två trådar som håller ihop caset**
- **Hypoteserna:** formuleras i kurs 1, får data i kurs 2–3, mätbara definitioner i kurs 4 och prövas i kurs 6.
- **Governance:** rollerna hos kunden äger frågan (kurs 1), datan (kurs 2), definitionerna (kurs 4) och besluten (kurs 6).

## Miljö

**Rekommendation: de tekniska kurserna körs i Azure Databricks.**

**Varför Azure Databricks**
- **Nära verkligheten:** Azure och Databricks är en vanlig kombination hos svenska kunder, och deltagarna lär sig ett verktyg de kommer att möta i uppdrag.
- **Ett verktyg för hela utbildningen:** notebooks med både SQL och Python, jobb för pipelines, medallion-lager, star schema och dashboards finns på samma plats.
- **Governance syns i verktyget:** Unity Catalog visar ägare, kolumnbeskrivningar, behörigheter och lineage automatiskt. Det kopplar teorin i kurs 2 till verkligheten.
- **AI i verktyget:** AI/BI-dashboards med inbyggd AI-assistent kan användas för dashboarden i kurs 6.
- **Inget att installera:** allt körs i webbläsaren, vilket förenklar checklistan före start.

**Upplägg**
- Azure Databricks skapas som en tjänst i den befintliga Azure-prenumerationen och faktureras via Azure. Det behövs inget separat avtal med Databricks.
- En workspace på Premium-nivå med Unity Catalog och serverless compute. Premium är den enda nivån sedan standardnivån pensionerades 1 oktober 2026.
- Deltagarna loggar in med sina Omegapoint-konton via Entra ID.
- Kundens exporter ligger i en gemensam volume, `landing`, som motsvarar kundens leveransyta.
- Varje grupp får egna scheman för bronze, silver och gold, så att grupperna inte påverkar varandra.
- Notebooks versionshanteras via Git-mappar i Databricks som kopplas till gruppens repo på GitHub, det vill säga konsultmappen.
- En kostnadsbudget och ett budgetlarm sätts i Azure. Datamängden är liten, så kostnaden bör bli låg.

**Miljö per kurs**

| Kurs | Var | Vad |
|---|---|---|
| 1 | Digital whiteboard | Value chain, stakeholder map och KPI tree |
| 2 | Databricks: SQL-editor och Catalog Explorer | Läsa in CSV och JSON till bronze, enkla queries, data dictionary som kolumnbeskrivningar, lineage och behörigheter |
| 3 | Databricks: notebooks och jobb | SQL och Python från bronze via silver till gold, körning som ett jobb |
| 4 | Whiteboard och Databricks SQL | Metric cards, och queries som visar varför siffrorna skiljer sig åt |
| 5 | Databricks: notebooks | Star schema i gold, SCD typ 2 med Delta MERGE, dbt som demo |
| 6 | Databricks: AI/BI-dashboards | AI-genererad dashboard på gold layer och verifiering mot metric cards |

**Dataformat**
- **Ordersystemet och ekonomisystemet:** exporter som CSV-filer, vilket är det vanligaste formatet för exporter.
- **Logistiksystemet:** JSON, till exempel försändelsehändelser från transportörernas API. Det ger både strukturerad och semistrukturerad data i kurs 2 utan extra arbete.
- **Efter inläsning:** Delta-tabeller, som lagras som Parquet. Det kopplar till teorin om kolumnformat i kurs 2 och 5.
- **Storlek:** tiotusentals till några hundra tusen rader. Det räcker för att trender ska synas, utan att det blir big data.

**En begränsning att känna till:** primary keys och foreign keys i Databricks är bara informativa, de stoppar inte felaktig data. Demon av en avvisad foreign key i kurs 2 bör därför göras i en liten PostgreSQL-databas som utbildaren kör. Det visar också skillnaden mellan kundens transaktionssystem och en analysplattform.

**Efter utbildningen:** Databricks Free Edition har samma gränssnitt och kan användas för deltagarnas egen övning. Den får inte användas kommersiellt och passar därför inte för själva utbildningen.

**Att göra före kurs 2**
- Skapa workspace och aktivera Unity Catalog. Det kräver en Owner- eller Contributor-roll i prenumerationen och en Entra ID-administratör.
- Sätt upp volume, scheman per grupp, Git-koppling och behörigheter.
- Sätt en budget och ett budgetlarm. Gör en provkörning av kurserna och läs av den faktiska kostnaden i Azure Cost Management.

**Beslut som återstår:** vem som äger miljön och budgeten, och vem som sätter upp den.

## Öppna frågor

- **Kundbeskrivningen:** bilden i case planen räcker för att förstå caset. Till kursmaterialet behövs en kundbeskrivning på 1–2 sidor med nyckeltal (omsättning, resultat och utveckling), organisation och källsystem. Den bör tas fram samtidigt som datasetet, så att siffrorna stämmer.
- **Rollkorten:** ska innehålla de siffror varje roll hänvisar till, till exempel 12 % och 4 %, så att de stämmer med datasetet.
- **Facit för kurs 1:** value chain och KPI tree tas fram som facit i ett senare skede.
- **Utbildningsplanen:** kurs 3 behöver uppdateras med fokus på notebooks och transformationer i stället för tester.
- **Nästa steg:** en kravspecifikation för datasetet utifrån berättelsen i datan och övningarna i varje kurs.

# APP-utbildning: Data Engineering med business-förståelse

## Idén

Utbildningen ger APP:are en grundläggande kunskap inom data engineering som både kan bygga pålitliga datalösningar och förklara vad datan betyder för verksamheten. En korrekt query kan besvara fel fråga, och en snygg dashboard kan vilseleda om ingen är överens om vad siffrorna betyder. Därför varvas tekniska kurser med business-kurser.

- **6 kurser × 4 timmar:** kurs 1–4 hålls som separata halvdagar. Kurs 5 och 6 hålls samma dag och bildar en slutdag på cirka 8 timmar, men är fortfarande separata kurser.
- **Business först:** deltagarna förstår *varför* innan de bygger *hur*.
- **Lära genom att göra:** kort teori, sedan praktiskt arbete och en presentation i varje kurs.
- **Individuellt eller i grupper om 2–3 personer**, beroende på hur många deltagare utbildningsstarten har. Samma grupp eller person arbetar med samma case och dataset genom hela utbildningen.

| # | Kurs | Typ | Central fråga |
|---|---|---|---|
| 1 | Business 101: Kunden och frågan | Business | Varför? |
| 2 | Data Fundamentals | Teknik | Vad har kunden för data? |
| 3 | SQL & Python | Teknik | Vad säger datan? |
| 4 | Business 102: Vad betyder siffrorna? | Business | Vad exakt? |
| 5 | Modellering & arkitektur | Teknik | Vad håller över tid? |
| 6 | Business 103: Vad säger kundens data? | Business | Så vad? |

**Varför denna ordning?**
- **Business 101 först:** deltagarna formulerar kundens fråga och vilka data som behövs innan de möter datan. Då vet de vad de letar efter och vilka fel som spelar roll.
- **Teknik följs av business:** efter de tekniska kurserna 2–3 har grupperna egna siffror som skiljer sig åt. Business 102 reder ut vad siffrorna faktiskt ska betyda, och modellen i kurs 5 byggs utifrån det.
- **Business 103 sist:** när datan är pålitlig och definierad omsätts den i insikter och rekommendationer till kunden.

**Så håller kurserna samman:** varje kurs börjar i det som föregående kurs lämnade över och slutar med en leverans som nästa kurs bygger vidare på. Samma case och samma dataset används hela vägen, så att deltagarna ser hela kedjan från kundens fråga till färdig rekommendation.

## Den röda tråden: vår nya kund Nordhem AB

Den röda tråden består av två delar som hör ihop:

- **Ett case**, vår nya kund Nordhem AB. Caset ger utbildningen en kund, personer och en fråga att arbeta mot.
- **Ett gemensamt dataset** som används i alla kurser där det behövs. Det genereras utifrån de krav som kursernas övningar ställer.

Nordhem AB är en fiktiv e-handel för heminredning och har just anlitat oss. Kundens vd säger: *"Vi växer, men vi tjänar mindre. Vi vill förstå vad vår data säger: var går det bra, var tappar vi lönsamhet och var ska vi satsa?"*

Grupperna arbetar som konsultteam. De lär känna kunden, bryter ned kundens viktigaste KPI:er, intäkter och kostnader, i de delar som påverkar dem och bygger en datalösning. Utbildningen avslutas med att grupperna presenterar för kundens ledningsgrupp vad datan visar.

Grupperna bygger själva ett KPI tree i kurs 1 och arbetar vidare med det genom hela utbildningen. Vilka KPI:er som ingår bestäms när kursinnehållet tas fram.
Varje kurs startar med en ny händelse i kunduppdraget:

1. **Kurs 1:** kickoff-möte med kunden.
2. **Kurs 2:** kunden skickar exporter från sina system.
3. **Kurs 3:** vd:n vill se de första siffrorna.
4. **Kurs 4:** e-handelschefen och ekonomichefen rapporterar olika intäkter.
5. **Kurs 5:** kunden vill ha en analysplattform att bygga vidare på.
6. **Kurs 6:** presentation för kundens ledningsgrupp.

**Datasetet** är syntetiskt och genereras specifikt för utbildningen. Det byggs baklänges från övningarna: först bestäms vad grupperna ska upptäcka i varje kurs, sedan genereras data som gör det möjligt. Utbildarna känner till facit. Datasetet innehåller:

- **Inplanterade fel:** dubbletter, saknade värden, ogiltiga datum och returer som registreras sent.
- **Tvetydigheter:** till exempel vad som räknas som intäkt, vilket ger olika KPI-värden.
- **Insikter om det som går bra:** till exempel en kategori med hög marginal och låg returgrad som säljs för lite.
- **Insikter om förbättringsmöjligheter:** till exempel en kategori vars höga returgrad äter upp marginalen, en transportör som är dyrare och oftare sen i en region, och kampanjrabatter som ökar försäljningen men sänker marginalen.

**Återkommande teman:**
- **Governance:** vem som har ansvar och mandat kring datan återkommer genom kurserna, till exempel vem som äger frågan, datan, definitionen och beslutet.
- **Data och AI:** strukturerad och väldokumenterad data är en förutsättning för att AI ska fungera (kurs 2, 4 och 5). I kurs 6 används AI som verktyg.

## Gemensamt format

1. **Intro:** utbildaren går igenom mål, innehåll, förväntad leverans och vad som händer i kunduppdraget.
2. **Teori:** begrepp med exempel och demo.
3. **Arbete:** utbildaren visar en uppgiftslista. Deltagarna arbetar självständigt, individuellt eller i grupp, medan utbildaren går runt och stöttar.
4. **Presentation:** varje grupp eller deltagare redovisar sitt resultat. Att förklara data för kunden och andra intressenter övas varje gång.

- **Grupp eller individuellt:** uppgifterna fungerar på båda sätten. I planen står "grupp" för båda. Vid individuellt arbete kan deltagare para ihop sig vid diskussionsmomenten, framför allt i kurs 4 och 6.
- **Presentationstider:** tiderna utgår från 4–6 grupper och skalas efter antalet grupper eller deltagare.

- **Slutdagen:** kurs 5 hålls på förmiddagen och kurs 6 på eftermiddagen. Det finns ingen tid mellan kurserna att rätta fel, så en referenslösning för gold layer delas ut vid lunch. Då kan alla grupper börja kurs 6 med pålitlig data.

- Allt arbete sker inom de 4 timmarna. Det finns inga hemuppgifter.
- Det finns ingen avsatt tid för repetition. Att hålla sig uppdaterad ingår i deltagarnas ansvar.
- **Tider:** alla tider är uppskattningar 

---

## Kurs 1: Business 101, kunden och frågan

**Kunskap**
- **Value chain:** aktiviteter, överlämningar, var värde skapas, kostnader och flaskhalsar.
- **Business metrics:** revenue, cost, margin, service quality, leading och lagging indicators.
- **KPI trees:** bryta ned resultat i intäkter och kostnader och vidare till mätbara drivers, och undvika vanity metrics.
- **Stakeholder context:** vem hos kunden som beslutar och vem som använder datan, deras incitament, ägarskap och domänkunskap.
- **Governance roles:** data owner, data steward, technical owner och metric owner samt deras mandat.
- **Problem framing:** kundens fråga, scope och antaganden.

**Genomförande**
- **Intro (60 min):**
  - utbildningens syfte och struktur
  - hur kurserna hänger ihop
  - caset och grupparbetet
  - kickoff-mötet med Nordhem, där utbildaren spelar kundens vd
- **Teori (30 min):** begreppen ovan med ett exempel utanför caset.
- **Arbete (120 min):**
  1. Rita Nordhems value chain: inköp, marknadsföring, order, leverans och retur. Markera var intäkter skapas och var kostnader uppstår. Huvuduppgift, cirka 60 minuter.
  2. Gör en stakeholder map utifrån skriftliga rollkort för vd, ekonomichef, e-handelschef och logistikchef. Ange governance-roller.
  3. Formulera kundens fråga, scope och antaganden.
  4. Bygg ett KPI tree från resultat ned till drivers. Formulera 2–3 hypoteser om var det går bra och var det finns förbättringsmöjligheter, och lista vilka data som behövs.
- **Presentation (30 min):** 3 minuter per grupp. Utbildaren sammanfattar sedan vad som tas med till kurs 2.

**Leverans:** problem canvas på en sida.
**Överlämning:** kundens fråga, KPI tree och listan över vilka data som behövs.

## Kurs 2: Data Fundamentals, vad är data och hur används den?

**Kunskap**
- **Data concepts:** structured, semi-structured och unstructured data, datatyper samt CSV, JSON och Parquet.
- **Data storage:** relationsdatabaser, översikt av NoSQL och skillnaden mellan transactional och analytical workloads.
- **Database basics:** tabeller, primary keys och foreign keys, relationer, kardinalitet och enkel normalisering.
- **Data integrity:** constraints, nullability, uniqueness, referensintegritet, transactions, ACID, commit och rollback.
- **Enkla queries:** SELECT, WHERE, GROUP BY och enkla joins för att utforska datan. Mer avancerad SQL kommer i kurs 3.
- **Data quality:**
  - dimensionerna accuracy, completeness, validity, consistency, uniqueness och timeliness
  - skillnaden mellan data quality och data integrity
- **Data context:** metadata, data dictionary, data owner, source of truth och lineage.
- **Governance och ansvarsfull användning:**
  - vem som bestämmer om data och vilka roller som har vilket ansvar
  - personuppgifter, känsliga data och least privilege
  - classification och lifecycle: känslighet, tillåten användning, retention och deletion
- **Data och AI:** tydliga namn, datatyper och beskrivningar avgör om AI tolkar datan rätt.

**Genomförande**
- **Intro (15 min):** kunden har skickat exporter från sina system.
- **Teori (80 min):**
  - begreppen ovan
  - demos av CSV jämfört med JSON, en avvisad foreign key, commit och rollback samt Nordhems data dictionary
- **Arbete (115 min):**
  1. **Förstå datan:** läs in exporterna till bronze-tabeller och rita ett ER-diagram kopplat till value chain från kurs 1.
  2. **Ställ frågor till datan:** besvara 5 givna frågor med enkla SQL-queries.
  3. **Hitta kvalitetsfelen:** klassa felen per dimension och som quality- eller integrity-problem, och beskriv hur de påverkar analysen av intäkter och kostnader.
  4. **Ansvar och känslighet:** gör en lineage-skiss med data owner och source of truth. Klassa känsliga fält och föreslå access och retention.
- **Presentation (30 min):** ett kvalitetsproblem som påverkar analysen, och vad som saknas jämfört med datalistan från kurs 1.

**Leverans:** ER-diagram, kvalitetslogg, lineage-skiss och klassning.
**Överlämning:** bronze-tabellerna, kvalitetsloggen och klassningen går till kurs 3.

## Kurs 3: SQL & Python, från rådata till första siffrorna

**Kunskap**
- **SQL:** CTE:er, window functions, joins och join-kardinalitet, deduplicering och hantering av saknade värden.
- **Python:** läsa och transformera data, platta ut JSON, funktioner och felhantering.
- **Notebooks:** SQL och Python i samma arbetsflöde.
- **Pipeline:** bronze → silver → gold enligt lineage-skissen från kurs 2, med notebooks som körs som ett jobb. Pipelinen ska vara idempotent, det vill säga att en omkörning inte skapar dubbletter. Lagren används praktiskt här, och teorin om medallion-arkitektur kommer i kurs 5.
- **Enkla kontroller:** kontroller utifrån kvalitetsloggen, till exempel att det inte finns dubbletter.
- **Säkerhet:** klassade fält hamnar inte i loggar, och inga credentials finns i koden.
- **Git:** notebooks versionshanteras i gruppens repo.

**Genomförande**
- **Intro (15 min):** kundens vd vill se de första siffrorna.
- **Teori och demo (40 min).**
- **Arbete (150 min)**, utifrån färdiga startnotebooks:
  1. Rensa datan i SQL utifrån kvalitetsloggen och skapa silver-tabeller.
  2. Platta ut logistiksystemets JSON-data i Python och koppla försändelser och returer till order.
  3. Beräkna 2–3 KPI:er från KPI tree med CTE:er och window functions och spara dem i gold-tabeller.
  4. Kör notebooks som ett jobb från bronze till gold. Kör om jobbet och visa att resultatet inte ändras.
  5. Lägg in 1–2 enkla kontroller från kvalitetsloggen.
  6. Dokumentera vilka tolkningar gruppen har gjort.
  7. Överkurs för den som blir klar tidigt, till exempel fler KPI:er eller fler kontroller.
- **Presentation (35 min):** grupperna jämför sina KPI-värden, som avsiktligt skiljer sig åt. Utbildaren frågar vem som har rätt.

**Leverans:** notebooks, pipelinejobb, KPI-tabell och tolkningslista.
**Överlämning:** de olika siffrorna och tolkningarna går till kurs 4. Notebooks och pipelinejobbet går till kurs 5.

## Kurs 4: Business 102, vad betyder siffrorna?

**Kunskap**
- **Metric definition:** formel, täljare och nämnare, filter, tidsbas, tidszon, edge cases och ägare.
- **Intäkt och marginal:** brutto, netto efter rabatter och netto efter returer. Vilka kostnader som ingår i marginalen.
- **Grain:** order, orderrad eller försändelse. Additiva och icke-additiva mått.
- **Kostnadsfördelning:** hur kostnader som frakt per försändelse fördelas på orderrader och produkter.
- **Krav utifrån kundens fråga:** hur exakt och hur färsk datan behöver vara.
- **Acceptance examples:** givet vissa rader ska resultatet bli X.
- **Governance:** metric owner, godkännande och hantering av ändringar.
- **Data och AI:** tydliga definitioner blir ett semantic layer. Utan det räknar AI fel trots korrekt SQL.

**Genomförande**
- **Intro (15 min):** konflikten mellan e-handelschefen och ekonomichefen, där den ena säger att intäkterna ökade med 12 % och den andra med 4 %.
- **Teori (45 min):** samma data med tre definitioner av intäkt, grain, kostnadsfördelning och acceptance examples.
- **Arbete (135 min):**
  1. Förklara varför gruppernas siffror skiljer sig åt.
  2. Skriv metric cards för tre KPI:er utifrån kundens fråga och rollkorten.
  3. Bestäm grain för varje KPI och hur kostnader fördelas.
  4. Räkna fram acceptance examples för hand.
  5. Ange freshness-krav och metric owner.
  6. Få definitionerna godkända av utbildaren, som spelar kundens ekonomichef.
- **Presentation (45 min):** en definition per grupp, vilket val gruppen gjorde och varför.

**Leverans:** metric cards, grain-beslut, acceptance examples och freshness-krav.
**Överlämning:** specifikationen implementeras i kurs 5.

## Kurs 5: Modellering & arkitektur, en lösning som håller

**Kunskap**
- Operativ jämfört med analytisk modellering.
- **Kimball:** business process, grain, facts, dimensions och star schema.
- **Join fan-out och double counting:** till exempel orderrader × försändelser.
- **SCD typ 1 och 2:** Nordhems byte av transportör, som påverkar fraktkostnaden, används som exempel.
- **Medallion-arkitektur:** bronze, silver och gold.
- **Designval:**
  - data warehouse, data lake eller lakehouse
  - ETL eller ELT
  - star schema eller one big table
- **Verktyg:** Databricks, Snowflake, Fabric och dbt. Vad de gör, var de passar och vilka styrkor och svagheter de har.
- **Data och AI:** en dokumenterad gold layer med semantic layer är en förutsättning för AI.

**Genomförande**
- **Intro (15 min):** kunden vill ha en analysplattform att bygga vidare på.
- **Teori (90 min).**
- **Arbete (105 min):**
  1. Bygg ett star schema för intäkter och kostnader enligt metric cards från kurs 4, utifrån silver-tabellerna från kurs 3.
  2. Skriv KPI-queries och testa att joins inte ger fan-out.
  3. Hantera bytet av transportör som SCD.
  4. Gör en reconciliation: stämmer siffrorna mot källdatan?
  5. Skriv ett arkitekturbeslut (ADR) på en halv sida: vilket verktyg och vilken arkitektur rekommenderar ni kunden, och varför?
- **Design review (30 min):** modellen, ett designval och en trade-off.

**Leverans:** star schema, KPI-queries och ADR.
**Överlämning:** gold layer går till kurs 6.

## Kurs 6: Business 103, vad säger kundens data?

**Kunskap**
- **Analys:** bryta ned intäkter, kostnader och marginal per kategori, kanal, region och transportör samt följa trender.
- **Styrkor och förbättringsmöjligheter:** hitta var det går bra och var lönsamheten går förlorad.
- **Korrelation och kausalitet:** skillnaden mellan dem och vad confounding är.
- **Konfidens:** datakvalitet, täckning och vad datan inte kan visa.
- **Impact:** baseline, uppskattad effekt, kostnad och scenarier.
- **Visualisering:** en poäng per diagram och minimalt brus.
- **AI som verktyg:** prompta fram en dashboard och verifiera varje siffra.
- **Presentation:** budskapet och rekommendationerna först, sedan bevis, risker och nästa steg.
- **Governance:** vem hos kunden äger beslutet och den kvarvarande risken?

**Genomförande**
- **Intro (15 min).**
- **Teori (30 min).**
- **Arbete (135 min):**
  1. Bryt ned resultatet med KPI tree och gold layer: vad driver intäkter och kostnader?
  2. Identifiera 2–3 områden där det går bra och 2–3 förbättringsmöjligheter. Uppskatta vad de är värda.
  3. Formulera rekommendationer till kunden.
  4. Låt AI generera en dashboard med en eller flera sidor utifrån gruppens data och KPI:er.
  5. Kontrollera varje siffra mot gruppens queries och metric cards.
  6. Skriv en rekommendation på en sida med risker och antaganden.
- **Presentation (60 min):** cirka 10–12 minuter per grupp inför kundens ledningsgrupp, inklusive frågor. Utbildaren avslutar med facit, det vill säga vad som var inplanterat i datan.

**Leverans:** AI-genererad dashboard, rekommendation och presentation.

---

## Det här behöver förberedas

**Case och material**
- En kundbeskrivning av Nordhem AB: verksamhet, siffror i stora drag och kundens fråga.
- Material till kickoff-mötet och en ny händelse för varje kurs.
- Skriftliga rollkort för kundens vd, ekonomichef, e-handelschef och logistikchef, med olika och delvis motstridiga perspektiv.
- Presentationer och uppgiftslistor för varje kurs.

**Dataset**
- Ett syntetiskt dataset med kunder, produkter, kategorier, order, orderrader, rabatter och kampanjer, försändelser, transportörer och returer.
- Kostnadsdata: inköpspris per produkt, fraktkostnad per försändelse, kostnad för returhantering och marknadsföring per kanal.
- Inplanterade kvalitetsfel (kurs 2–3), tvetydigheter som ger olika KPI-värden (kurs 3–4) och ett byte av transportör (kurs 5).
- Inplanterade styrkor och förbättringsmöjligheter att hitta i kurs 6.
- En färdig data dictionary.
- Ett facit som beskriver vad som är inplanterat och förväntade resultat.

**Miljö och lösningar**
- En färdig labbmiljö i Azure Databricks innan kurs 2, med Unity Catalog, egna scheman per grupp och Git-koppling. Det finns ingen tid för installation under kurserna.
- Startnotebooks för kurs 3 med färdig struktur, koppling och exempel, så att tiden går till att bygga och inte till att sätta upp.
- En referenslösning efter varje kurs, så att alla grupper kan fortsätta även om något har gått fel eller någon har varit borta. Referenslösningen för gold layer ska vara klar vid lunch på slutdagen.
- Ett godkänt AI-verktyg för dashboarden i kurs 6, testat i förväg.

**Personer**
- En ansvarig per kurs. De tekniska kursansvariga kan justera kurs 2, 3 och 5.
- En utbildare som spelar kunden: vd i kurs 1, ekonomichef i kurs 4 och ledningsgrupp i kurs 6.
- En provkörning av kurserna innan piloten.

## Verktyg för deltagarna

| Behov | Verktyg | Kurs |
|---|---|---|
| Rita value chain, KPI tree, ER-diagram och lineage | Digital whiteboard, till exempel Miro eller Excalidraw | 1, 2, 5 |
| SQL, Python och pipelines | Azure Databricks: SQL-editor, notebooks och jobb | 2–6 |
| Versionshantering | Git och GitHub, via Git-mappar i Databricks | 3, 5 |
| Dashboard | Godkänt AI-verktyg, till exempel AI/BI-dashboards i Databricks eller GitHub Copilot | 6 |
| Presentation | PowerPoint eller motsvarande | 1–6 |

Alla data är syntetiska, så inga riktiga kund- eller produktionsdata används.

**Före start: checklista för deltagarna**

Skickas ut cirka en vecka innan kurs 1. Allt ska vara klart innan kurs 2.

- [ ] Logga in i Databricks-workspacen med Omegapoint-kontot.
- [ ] Skapa eller koppla ett GitHub-konto, som används för gruppens repo.
- [ ] Få åtkomst till det godkända AI-verktyget, senast innan kurs 6.

Utbildarna testar checklistan i förväg och hjälper den som har problem före kursstart.

## Öppna beslut

- Antal deltagare per utbildningsstart, och om deltagarna arbetar individuellt eller i grupp.
- Form av bedömning. Förslaget är feedback utan betyg.
- Vem som äger och sätter upp Databricks-miljön, och budgeten för den.
- Vilket AI-verktyg som används i kurs 6, vilket man vill?
- Kursansvariga, tidplan och pilotgrupp.

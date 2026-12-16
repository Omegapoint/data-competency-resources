# SQL & Python for Data Engineers (cirka 4h totalt)

## Moment 1: ~0.5 h
Introduktion till kursens kärnbegrepp.
* Silver lagret: Vad är silver lagret, vad är viktigt att tänka på, hur modellerar vi detta lager, finns det någon slutanvändare.
* Data pipelines (ETL/ELT): Vad är det, varför behövs det

## Moment 2: ~0.75h
Introduktion till mer avancerad SQL som bland annat används i data pipelines och data analyser. Varva detta med att gå från “dålig/naiv” sql till bra sql utifrån de nya sakerna som man lär sig under gången.
Få en intuition för vad som är bra kod. Utforska queries med hjälp av explain/explain analyse.

## Moment 3: ~0.5h
Basic Python intro kopplat till data engineering (pandas bla) - tänk på att de gjort case i Python så de förväntas ha lite förståelse redan

## Moment 4: ~2h (kanske dela till ett till moment)
Praktiskt, använda Python som en wrapper run SQL queries emot tex en databas. Connecta till denna databas i pyhton. Connecta till ett API via Python kod. Hur gör man anrop/tar emot data säkert? Auth emot databasen/apit?
Vidare, hur hanterar man om saker går fel? Tex du får en 429 från ett API etc. Retries! Implementera detta.

## Mål:
Få fram data, gå från Bronze till ett Silver lager med hjälp av en pipeline, ex ETL.
“Hur säkerställer man att vi inte får dubletter i Silver lagret?”

## I slutet: Rapportskrivning om takes rörande datan (kpi tankar) inför business kursen som kommer efteråt.
Presenterar för varandra vad de kommit fram till för saker, bra sätt att dela kunskap men även träna presentera.


## Övrigt:
Versionskontroll, unit tester. Notebook. säkerhetsrelaterat under kursens gång. 

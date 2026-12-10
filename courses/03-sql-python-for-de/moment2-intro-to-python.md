## Områden:

* Python in the data engineering context
* Working with json
* Parquet (and csv/json)


## Utkast:

## Basics
Vad är en function - kort info. 
Types och collections - list, tuple, set, dict. Kort kort vad dessa är och när de bör användas.
Moduler - fil
Exception - När används dessa, varför?
Loggning (Detta återvänds till i module 3) - Vad bör man logga, vad ska man INTE logga?

| Python basics | Functions, types, collections, modules, exceptions, structured logging

## Typical use cases -
Ingestion -> Läsa data från en källa
Transformation -> städa datan, slå ihop olika källor, strukturera
Orchestration -> koordinera olika uppgifter, dependencies, pipelines
Automation -> automatisera repetetiva uppgifter såsom att filhantering, data checks

## Working with JSON -
Används (ofta) vid kommunikation med APIer. (vi kommer göra det i moment 3).
Inbyggt i Python med json library. Vad finns?
Metoder + korta/enkla kod exempel.
Hur ser objekten ut sen?


## Working with data formats -
CSV, JSON och Parquet och framför allt förklara när man använder vilket format.
Mer detaljer på Parquet. Vad är det, varför använder vi det?
Jämför CSV, JSON och Parquet. Fördelar/nackdelar med respektive format.

## Enkel jämförelse nedan: 
CSV - radbaserat, enkla datautbyten
JSON - Nestadle objekt. API och system integrationer
Parquet - Kolumnbaserat, binärt, analytisk lagring och data lakes

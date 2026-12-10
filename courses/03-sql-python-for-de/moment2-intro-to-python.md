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




## Utkastet påbörjat

Basic python - 

function - Ett återanvändbart kodblock som kan ta in parametrar och retunerar ett värde. Kan användas för att kapsla in logik och göra koden mer modulär och lättare att underhålla.

def my_function(param1, param2):
    # code
    return result

Moduler - En module är en python fil som innehåller funktioner, klasser och variabler som kan användas i andra python filer. Resulterar i att det går att dela upp större projekt i olika delar. Vi använder moduler för att göra projektet lättare att följa och lättare att underhålla. Det gör det även möjligt att återanvända kod i ditt projekt.

Data typer - 
Lista: Ordnad samling som tillåter dubletter. Kan ändras efter skapande. Exempel: [1, 2, 3, 4]
Använd när du har flera värden du vill kunna lägga till och ändra

Tuple: Ordnad samling som inte tillåter dubletter. Kan inte ändras efter skapande. Exempel: (1, 2, 3, 4)
Använd när du har flera värden som inte ska kunna ändras, exempelvis koordinater.

Set: Oordnad samling som inte tillåter dubletter. Kan ändras efter skapande. Exempel: {1, 2, 3, 4}
Använd när du vill undvika dubletter.

Dictionary: Oordnad samling av nyckel-värde-par. Kan ändras efter skapande. Varje nyckel är unik. Exempel: {"key1": "value1", "key2": "value2"}
Använd när du vill koppla information till en unik identifierare, exempelvis en användares ID till deras namn.


Exception - Ett exception är ett fel som uppstår under körning av ditt program som resulterar i att ditt program avbryts. Ett exempel är FileNotFoundError som innebär att du försöker öppna en fil som inte finns. Vi använder exceptions för att hantera oväntade fel. Exception gör det möjligt att fånga och logga fel. Det är däremot viktigt att hantera de fel som du kan förutse och inte använda exception för att hantera dessa. Exempelvis om du försöker öppna en fil som inte finns, kan du först kolla om filen finns innan du försöker öppna den.


Loggning - Används för att dokumentera vad som hänt i ett program. När det kommer till loggning är det viktigt att skriva ordentliga loggar som gör det lättare att felsöka och förstå vad som hänt. Men samtidigt måste man komma ihåg att inte råka logga något som inte får loggas. Loggar kan sparas i lång tid och får inte innehålla känslig information exempelvis personuppgifter,  lösenord, API nycklar och tokens. Tänk på att inte logga  onödig information, det ska finnas en baktanke till den loggning som väljs. Det finns ofta olika nivåer på loggar. I python finns debug, info, warning, error och critical. 
debug - detaljer som krävs för felsöning/debugging
info - information om programmets körning
warning - något oväntat hände, men programmet fortsätter köra
error - något gick fel, men programmet fortsätter köra
critical - något gick fel och programmet kan inte fortsätta köra
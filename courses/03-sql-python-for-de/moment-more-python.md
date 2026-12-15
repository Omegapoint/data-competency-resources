# Python for Data Engineering

#### lite av ett utkast

Deltagarna utgår från en naiv Python-pipeline som hämtar data från en databas och ett API och skriver till Silver-lagret. Under momentet varvas teori med praktiska uppgifter där deltagarna stegvis förbättrar lösningen.

## Database connections
Hur kommunicerar vi med en databas från Python?
- Database drivers och relevanta bibliotek.
- Öppna och stänga connections, context managers.
- Exekvera SQL queries från Python och hantera resultatet.
- Parameterized queries, varför ska vi inte bygga queries med strängformatering?
- Batch processing/chunking, varför vill vi inte läsa in all data i minnet samtidigt?

## API integration
Hur använder vi ett API inom data engineering?
- HTTP requests, GET/POST, headers och status codes.
- Introduktion till `requests`.
- Ta emot och bearbeta JSON-data.
- Paging/batching, hur hämtar vi stora mängder data från ett API?

## Authentication & Security
Hur ansluter vi säkert till databaser och API:er?
- Connection strings, API keys, tokens och introduktion till OAuth.
- Environment variables och secrets management.
- Krypterad kommunikation (HTTPS/TLS).

## Error handling & Retries
Vad kan gå fel när vi kommunicerar med externa system?
- Transient vs permanent errors, efter vilka fel bör vi försöka igen?
- Timeouts, varför behövs dessa?
- Retry policies, maximalt antal försök.
- Exponential backoff, jitter och Retry-After.
- Vad händer om pipelinen misslyckas halvvägs genom en körning?

## Data validation & Quality
Hur säkerställer vi att datan vi tar emot är korrekt?
- Validering av datatyper, obligatoriska fält och business rules.
- När bör validering ske i Python respektive SQL? (jag vet inte sjäv)
- Vilka fel ska stoppa pipelinen och vilka ska endast resultera i att en datapost avvisas?

## Repeatability
Hur säkerställer vi att pipelinen kan köras flera gånger utan oönskade effekter?
- Append, overwrite och upsert.
- Unika nycklar och deduplicering.
- Introduktion till incremental loads och checkpoints.
- Risker med retries vid skrivande operationer.

## Logging
Hur gör vi vår pipeline spårbar, testbar och lättare att felsöka?
- Structured logging, run ID, antal processade och avvisade poster.
- Vad bör och bör inte loggas?

## Praktiskt slutmål
En fungerande ETL-pipeline som på ett säkert och tillförlitligt sätt hämtar data från flera källor, transformerar och validerar datan samt skriver den till Silver-lagret. Pipelinen ska kunna hantera tillfälliga fel och köras om utan att skapa dubbletter.

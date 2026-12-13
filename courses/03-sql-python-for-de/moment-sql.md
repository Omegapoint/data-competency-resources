# Introduction to intermediate/advanced SQL

## UTKAST

## Kombinera data
Varför vill vi kombinera data - användningsområden
Hur kan vi kombinera data - Join, Set operationer
Hur förhindrar vi dubbletter?

## Analysfunktioner
Användningsområden
Vad kan vi använda för att utföra analyser - Aggregation, group by, window function

## Query organisation (jättedålig titel)
Varför vill vi kunna dela upp en query - Användningområden.
Hur kan vi dela upp vår query - subquery, CTE (ta upp typ temp tables osv?)
  * subquery vs CTE
Best practises

## Datakvalitet - Rensning / Validering / berikning
Vad behöver vi kolla när vi går från brons till silver. - duplicerade nycklar, white space, uppfylls business regler, datum, negativa kvantiteter, negativa priser osv
Hur hanterar vi kvalitetsproblem
Ska vi berika datat

## Stored procedure
Vad är en stored procedure
Vilka steg bör ingå
Hur loggar man
Hur hanterar man fel
Hur får vi den Idempotent

## Query optimization
Hur kan vi se om våra queries presterar sub-optimalt
Gå igenom plans samt explain/explain analyse
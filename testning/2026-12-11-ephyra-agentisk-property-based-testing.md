---
titel: Ephyra – property-based testing där kodagenten förbättrar generatorerna
datum: 2026-12-11
kalla: https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/
nyhetsbrev: TLDR DevOps
taggar: [property-based-testing, ai-assisterat, testning, kodagenter, fuzzing]
relevans: medel
---

## Sammanfattning

Datadog (Alp Keles, 24 nov 2026) har släppt **Ephyra**, ett experimentellt open source-bibliotek (Rust) för property-based testing (PBT) byggt för kodagenter: <https://github.com/datadog-labs/ephyra>. Människan definierar *egenskaperna* (vad som alltid ska gälla), och en kodagent skriver och förbättrar *generatorerna* (som skapar testfall) runda för runda, styrd av kodtäckning i systemet som testas. Resultat: 535 tidigare okända buggar i 26 open source-system, varav 373 bekräftade och 313 redan fixade – bland annat i SQLite, PostgreSQL, DuckDB, OCaml, Lean 4, FoundationDB och LiteLLM.

## Nyckelpunkter

- **PBT i korthet:** egenskap (t.ex. "sortering bevarar elementen"), generator (slumpar indata) och shrinker (krymper ett fel till minsta exempel).
- **Agentens roll:** täckningen är återkopplingen. Agenten "klättrar" i täckning genom att lägga till nya funktioner i generatorn. I SQLite-fallet gick täckningen från 35,9 % till 74,1 % på 37 rundor, SQL-funktioner i generatorn från 79 till 261, och 26 buggar hittades.
- **Egenskaper kan vara generella** ("ger aldrig minnesfel") eller domänspecifika, som *Ternary Logic Partitioning* för databaser: resultatet av en fråga ska vara summan av resultaten för `WHERE p`, `WHERE NOT p` och `WHERE p IS NULL`.
- **Exempel på fynd:** en 670 byte lång PostgreSQL-fråga som krävde nästan 100 GB för att parsas (minst 21 år gammal bugg); i LiteLLM avslutades ett streamat verktygsanrop med `finish_reason: "stop"` så att agenten hoppade över verktyget; DuckDB returnerade tre rader för `LIMIT 1`.
- **Startprompt:** "Let's test <my library> with ephyra." Agenten ska läsa README och `STARTUP.md` först, och sedan skriva och optimera tester tills den hittar buggar, validera, triagera och meddela användaren.

## Konkret: kommandon, inställningar, exempel

Artikeln ger inga installationskommandon eller kodexempel. Arbetssättet är:

1. Klona repot och låt Claude Code läsa `README` och `STARTUP.md` (lästes inte i den här körningen).
2. Definiera egenskaperna själv – det är där domänkunskapen sitter.
3. Låt agenten iterera på generatorn med täckning som mått och rapportera minimala reproducerare.

## Begränsningar

- Experimentellt, inte en supportad Datadog-produkt.
- Tillförlitlighet, kostnad och generalitet är inte mätta i kontrollerade experiment.
- Varje buggrapport validerades manuellt av författarna; de avråder i praktiken från att skicka autonoma rapporter till maintainers.
- Riktat mot system i Rust/C/C++/Python-världen; ingen färdig TypeScript-integration nämns.

## Så kan Martin använda det

- **Ta idén, inte nödvändigtvis verktyget:** i TypeScript-projekten går samma loop att göra med fast-check. Låt Claude Code skriva en `fc.record(...)`-generator för t.ex. kampanj- och budgetobjekt i Navigator, kör med `c8`/Vitest-täckning och be agenten i nästa runda utöka generatorn för att nå otäckta grenar.
- **Egenskaper att formulera själv:** "summan av kanalbudgetar ≤ total budget", "en MongoDB-aggregering per dag summerar till totalen för perioden", "omräkning är idempotent".
- **LiteLLM-buggen** är en påminnelse för egna agentintegrationer: testa streaming-fallet separat från icke-streaming när verktygsanrop används.
- Se [Formella metoder + property-based testing](2026-12-10-formella-metoder-property-based-testing.md) och [Tester som data](2026-12-11-tester-som-data.md).

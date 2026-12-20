---
titel: Angie Jones om AI-agenter på Block – 95 % använde AI men leveranstakten stod still
datum: 2026-12-20
kalla: https://newsletter.pragmaticengineer.com/p/building-ai-agents-with-angie-jones
nyhetsbrev: TLDR AI 17 dec (Pragmatic Engineer-avsnitt 16 dec), från "Värt att kolla senare" 17 dec
taggar: [ai-agenter, mognadsmodell, goose, mcp, produktivitet, juniorer, agent-loop]
relevans: hög
---

Lästa källor: Pragmatic Engineers avsnittssida (show notes och 10 takeaways – själva transkriptet fanns inte i den hämtade texten) och The New Stacks artikel "junior developers ai agents block" (21 nov, sponsrad; artikeltexten kom bara som sammanfattning). Detaljer bortom show notes är alltså inte kontrollerade.

## Sammanfattning

Angie Jones (tidigare på Block, Goose-maintainer, numera VP på Agentic AI Foundation) berättar för Gergely Orosz hur Block, med ca 3 500 ingenjörer, nådde ungefär 95 % AI-användning – utan att leveranstakten rörde sig nämnvärt. Förklaringen: i slutet av 2025 användes AI mest som autocomplete. Först när teamet satte som mål att agenter skulle bli medlemmar i sprintteamen och plocka ärenden från tavlan, och när fler team började delegera arbete till agenter i Slack och CI, steg produktiviteten (ingen siffra anges).

Lärdomen är att **adoption utan autonomi inte ger effekt**. Det som räknas är hur stora arbetsbitar man faktiskt lämnar över.

## Nyckelpunkter

- **AI-mognadsmodell (nivå 0–5):**
  0. Använder inte AI
  1. Autocomplete
  2. Konversation (chatta om kod)
  3. Delegerar en del av en större uppgift
  4. Delegerar hela arbetsbitar
  5. Agenten väljer själv arbete och levererar det
- **Agentens beståndsdelar:** loopen är harnessen; modellen är tillståndslös och icke-deterministisk; systeminstruktioner är uppsättningen; verktyg är CLI:er och MCP-servrar; kontext och minne är det som skickas in plus ett lager för det som inte ryms.
- **Goose var första MCP-klienten**, byggd tillsammans med Anthropic. Block påverkade första MCP-versionen.
- **Testning:** AI-appar behöver mer testning än deterministiska appar (Angies text från 2018). Goose kombinerar enhetstester med evals, och Blocks säkerhetsteam red-teamade Goose.
- **Maintainer-flöde i Goose (The New Stack):** *issue först* – problem och design ska vara överenskomna innan någon patch genereras. Agenter används för triage av ärenden, granskning av inkommande kod och säkerhetsskanning. Mänsklig granskningstid per PR är fortfarande kostnaden.
- **Utvecklarmiljön gjordes agentvänlig** av en liten grupp och byggdes in i systemet, så att utvecklare kan peka en agent på ett repo utan särskilda promptar.
- **Juniorer:** ett experiment där 10 nyanställda fick en okänd kodbas, agenter och en och en halv dag – alla levererade första dagen. Seniorens roll blir att avgöra vilka ändringar som är värda att skeppa.
- **Råd:** bygg en egen agent från grunden nu (Angie gillar ramverket Mastra), gärna en som gör något annat än kodning. Kodintervjuer kommer att tappa i värde; erfarenhet av att bygga och driftsätta agenter väger tyngre.
- Kontext: Block varslade 40 % i februari, inklusive Angies team.

## Konkret: kommandon, inställningar, exempel

Inga konfigurationer i källorna. Praktiska mönster att ta efter:

- **Issue-först-mall** (fritt efter Goose-flödet): varje ärende som en agent ska ta har *problem*, *föreslagen design*, *acceptanskriterier* och *filer som berörs* innan agenten startas.
- **Mät mognadsnivå per team/repo:** räkna hur stor andel av mergade PR:er som startats av en agent (nivå 4) jämfört med PR:er där agenten bara assisterat (nivå 2–3).
- **AGENTS.md / CLAUDE.md + färdig dev-miljö** så att agenten kan köra build, test och lint utan instruktioner i prompten.

## Begränsningar

- Show notes, inte transkript – nyanser och siffror kan saknas.
- The New Stack-artikeln är sponsrad och lästes bara i sammanfattning.
- Produktivitetsökningen anges utan siffra.

## Så kan Martin använda det

- **Placera dig själv och teamet på skalan.** Den som mest chattar med Claude (nivå 2) får inte mycket mer fart av bättre promptar; steget är att delegera hela kort. /kort-flödet är redan ett nivå 4-flöde – fortsätt åt det hållet i stället för att optimera chatten.
- **Issue först i adon-infotech och adon-crm:** kräv att Trello-kortet har problem, design och acceptanskriterier innan `/kort` körs. Det sparar granskningstid, som är flaskhalsen.
- **Agentvänlig miljö:** se till att båda repona har kommandon som fungerar direkt för agenten (`npm run test`, `npm run lint`, MongoDB-testdatabas via Docker eller mongodb-memory-server) och att de står i CLAUDE.md.
- **Testa mer, inte mindre, för AI-funktioner:** kombinera vanliga tester med evals ([evals-skills](../claude/2026-12-20-evals-skills-hamel.md)).
- **Karriär:** att kunna visa en egen byggd och driftsatt agent blir en merit i rekrytering – ett litet internt agentprojekt (t.ex. något som inte är kod) är värt tiden.

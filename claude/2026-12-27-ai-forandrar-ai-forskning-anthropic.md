---
titel: Så förändrar AI Anthropics egen forskning – automationsindex, sex ingredienser och "fuzzy" arbete
datum: 2026-12-27
kalla: https://www.anthropic.com/research/ai-changing-ai-research
nyhetsbrev: The Business Engineer
taggar: [anthropic, agenter, delegering, mätning, claude-code, autonomi]
relevans: medel
---

> Läst: originalet i sin helhet (publicerat 21 dec 2026, ansvariga Jun Shern Chan och Francesco Mosconi). The Business Engineer (27 dec, *The AI World in 2027*) tog upp studien. Komplement till [Så skalar agentteam – Anthropics interna data](2026-12-16-agentteam-skalning-anthropic.md), som bygger på en annan post i samma serie.

## Sammanfattning

Anthropic mäter hur mycket av sitt eget AI-forskningsarbete som drivs av agenter. Arbetet delas upp i arbetsströmmar som var och en får en nivå på Epoch AI:s skala AL0 (ingen AI) till AL5 (helt automatiserat). AL4 betyder att agenten gör det mesta från ett övergripande uppdrag medan en människa övervakar, korrigerar och godkänner. Bedömningen görs från "arbetsspår" i interna kanaler och dokument, insamlade och klassade av Claude-agenter.

Huvudresultatet: andelen AI-forskningsarbete på AL4 eller högre gick från under 1 % i februari 2026 till 26 % i augusti och cirka 51 % i slutet av november. Ingen arbetsström har nått AL5. Andelen sammanslagna kodändringar skrivna av interna agenter gick från 0 % till 96,4 % (30 nov).

Den mest användbara delen för en utvecklare är modellen med **sex ingredienser** som en agent behöver för att klara en uppgift utan att en människa kliver in: initiativ, uppdrag (remit), åtkomst, kontext, förmåga och befogenhet. I oktober hade agenterna uppdrag i 96 % av arbetsströmmarna och åtkomst i 66 %, men **kontext bara i 29 %** och **befogenhet att släppa resultatet utan godkännande bara i 19 %**.

## Nyckelpunkter

- **Andel uppgifter på AL4+ per typ (okt):** analysera 78 %, bygga 74 %, kommunicera 70 %, köra 64 %, designa 32 %, **besluta 14 %**. Att ha kärnidén: 23 %.
- **Tydligt mot luddigt:** 78 % av den mest väldefinierade femtedelen är på AL4+, men bara 14 % av den mest luddiga. Den luddiga delens andel av personalens tid ökade från 19 % till 25 %.
- **Kostnad per forskare och dag** (listpris för API, inkl. Claude Code, Cowork, Claude i Slack och interna agenter): median 197 USD i januari, cirka 23 000 USD i november. 90:e percentilen gick från 839 till 252 000 USD. Ingen betalar detta i verkligheten, och interna modeller prissätts efter närmaste publika modell.
- **Produktivitet:** färdigt arbete per person i medianarbetsströmmen ökade ungefär 9 gånger från januari till oktober.
- **Helt utan människa:** cirka 14 % av arbetsenheterna i oktober gick från start till mål utan ingrepp, oftast lågriskarbete.
- **Människor beslutar fortfarande:** om agentarbete ska i produktion, när de ska kliva in, mål i luddigt arbete och de centrala forskningsidéerna. Citat: "Humans increasingly act as managers of AI agents."
- **Riskarbete växer:** tid på riskhantering ökade 191 %, och säkerhet och övervakning av agenter ungefär fyrdubblades.
- **Räkna bara det som används:** en enhet räknas som klar först när någon annan har slagit ihop, godkänt eller agerat på resultatet.

## Konkret: kommandon, inställningar, exempel

De sex ingredienserna som en checklista innan en uppgift lämnas till Claude Code:

| Ingrediens | Fråga | Typisk åtgärd i Claude Code |
|---|---|---|
| Initiativ | Startar agenten själv, eller måste någon trigga den? | Schemalagda uppgifter, hooks, CI-trigger |
| Uppdrag | Är det tydligt vad som ingår? | Tydligt mål och klart-villkor i prompten eller kortet |
| Åtkomst | Når den repo, databas, loggar och docs? | MCP-servrar, behörigheter i `settings.json` |
| Kontext | Känner den till planer och hur uppgiften hänger ihop med annat? | CLAUDE.md, länkade kort, spec-filer |
| Förmåga | Klarar modellen själva uppgiften? | Modellval, skills, testa på en liten bit först |
| Befogenhet | Får resultatet släppas utan godkännande? | Normalt nej: PR-granskning, Claude Approvals |

Det svagaste ledet hos Anthropic var kontext och befogenhet. Det är troligen samma sak i de flesta team.

## Begränsningar

- Klassningen är gjord av Claude och har ännu inte kalibrerats mot mänskliga bedömare. Intervallen täcker urvalsbrus, inte klassningsfel.
- Privata kanaler och DM saknas, och tiden viktas efter mänsklig arbetstid, inte efter betydelse.
- Kostnadssiffrorna beror på hur interna modeller prissätts (tillväxten är 60–350 gånger beroende på antaganden).
- Anthropic skriver själva att måtten inte är en rekommenderad rapporteringsstandard.
- Det är en forskningsorganisation i ett frontierlabb, inte ett vanligt produktteam. Siffrorna går inte att överföra rakt av.

## Så kan Martin använda det

- **Checklista före delegering:** använd tabellen ovan när ett Trello-kort ska köras via /kort-flödet i adon-infotech eller adon-crm. Saknas kontext (planer, beroenden mellan kort) är det där arbetet ska läggas, inte i längre prompter.
- **Dela upp efter tydlighet:** låt agenter ta de väldefinierade delarna (bygga, analysera, migrera, skriva tester) och behåll besluten om prioritering och vad som ska byggas härnäst själv. Det är där automationen är lägst även hos Anthropic.
- **Behåll befogenheten i PR-granskningen:** även om agenter skriver nästan all kod hos Anthropic, godkänner människor vad som går i produktion. Samma linje passar teamets PR-review och CI.
- **Mät bara det som används:** räkna sammanslagna PR:er och stängda kort, inte antal agentkörningar, när det ska bedömas om ett agentflöde ger något.
- Läs gärna tillsammans med [Asanas Enzyme-migrering](../testning/2026-12-27-asana-enzyme-migrering-med-agenter.md), som är ett exempel på en väldefinierad uppgift där alla sex ingredienserna fanns.

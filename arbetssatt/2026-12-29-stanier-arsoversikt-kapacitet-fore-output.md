---
titel: Stanier om 2026 – bygg kapacitet i stället för att jaga output
datum: 2026-12-29
kalla: https://theengineeringmanager.substack.com/
kalla_last: nej
nyhetsbrev: The Engineering Manager
taggar: [engineering-management, fokus, omdome, ai-arbetssatt, principer]
relevans: medel
---

Underlag: Hela gratisnumret *2026: the year in review* (James Stanier, 29 dec) fanns i mejlet. Ingen webbsida hämtades, eftersom mejlet var komplett.

## Sammanfattning

James Stanier går igenom sina 24 artiklar från 2026 och kokar ner dem till en tes: när AI gör output billig ska man sluta jaga mer output och i stället bygga kapacitet. Med kapacitet menar han förmågan att göra bra arbete, som växer med tiden och ger mer output som bieffekt. Det är en fortsättning på [det okända produktivitetstaket](2026-12-23-stanier-okant-produktivitetstak.md).

Han ser tre förändringar under året. Organisationerna har blivit plattare. Att anställa fler har slutat vara den självklara lösningen. Ingen vet längre var produktivitetstaket går, vilket får folk att springa allt fortare. Han citerar en HBR-studie där anställda arbetade snabbare, tog på sig mer och jobbade fler timmar, ofta utan att någon bett dem.

## Nyckelpunkter

**1. Effektivitet kommer från fokus, inte fart**
- Säg nej oftare än ja. Ha en enda prioriterad lista och lägg all kraft på den största flaskhalsen. Annars blir teamet "perpetually busy but rarely finishing anything".
- Fokus ger ränta på ränta. Stanier jämför med investeraren Nick Sleep, som ägde ett fåtal aktier länge. De flesta team når aldrig den branta delen av kurvan, eftersom de hela tiden börjar om med något nytt.
- Parallella agenter gör det lätt att göra allt samtidigt och utspritt. Att välja en sak och stanna kvar i den är något människan unikt kan bidra med.
- Anställ bara när det gör ont. Att avstå från att anställa tvingar fram de prioriteringar en nyanställning annars låter teamet slippa.

**2. Bättre omdöme före mer autonomi**
- Ge varje projekt en namngiven ansvarig (DRI). Låt beslut som går att backa ("tvåvägsdörrar", till exempel bakom en feature flag) fattas långt ner i organisationen.
- Sakta ner för att öka farten. När den snabba, automatiska delen av byggandet är nästan gratis blir det långsamma tänkandet före viktigare. Han citerar: "the cost of getting System 2 wrong goes up".
- Omdöme är ärrvävnad från saker som gått sönder. Om juniorer inte längre får det arbete som byggde den, uppstår ett glapp om tio år. En läsare föreslog att man låter agenter simulera incidenter som träning, som en flygsimulator. Det fick Stanier att ändra sig.
- Definiera "klart" och "levererat" efter kundeffekt. Hans team hittade en funktion som var levererad till alla kunder men gömd i en sidopanel som inte öppnades som standard.

**3. Mer utrymme att vara människa**
- Skilj på principer, som följer med dig mellan jobb, och recept, som bara passar sammanhanget där du lärde dig dem.
- I *What do you actually believe?* låter han AI gå igenom det han skrivit och plocka ut 10–25 ledarskapsprinciper i nivåer. Listan används sedan som stående kontext för LLM:en, så att nya beslut kan prövas mot hur han tidigare resonerat.
- Hans "CTO daily driver" är en uppsättning Claude-roller plus automatiseringar som fångar beslutslogg, dagliga anteckningar, mötesutskrifter och Slack till en lokal kunskapsbas.
- Kulturen är det man mäter och belönar. Vill man ha kapacitet i stället för output måste måtten säga det.

**Hans uppmaning inför 2027:** Se vad som har förändrats i hur du lägger dina dagar. Ta en förändring ett steg längre, till exempel genom att göra manuella automatiseringar till schemalagda. Bestäm sedan vad den frigjorda tiden ska användas till.

## Konkret: kommandon, inställningar, exempel

En principfil enligt Staniers modell, som kan läggas i projektets CLAUDE.md eller i en skill:

```markdown
## Mina principer (prövas vid varje designbeslut)
Nivå 1 – icke förhandlingsbart
- Kunddata lämnar aldrig sin tenant.
- Hellre en färdig sak än tre halvfärdiga.
Nivå 2 – starka standardval
- Tvåvägsbeslut tas av den som äger koden; envägsbeslut dokumenteras i docs/beslut/.
- "Klart" = kunden kan hitta och använda det, inte "mergat".
```

## Begränsningar

- Det är en ledarskapsessä med anekdoter, inte en studie. HBR-studien gällde ett enda företag.
- Flera underliggande artiklar är betalda och lästes inte.

## Så kan Martin använda det

- **En lista och en flaskhals i taget:** håll isär adon-infotech och adon-crm, och ha en prioriterad lista per projekt i stället för parallella agentspår överallt. Navigator är i stort sett klar, så den tar ingen fokustid.
- **Definition av klart i PR-mallen:** lägg till punkten "Hur når användaren funktionen?" så att ingenting levereras dolt.
- **Principfil:** låt Claude gå igenom kunskapsbanken och gamla PR-beskrivningar och föreslå 10–15 principer i nivåer. Lägg dem som avsnitt i CLAUDE.md och be agenten pröva nya designförslag mot dem.
- **Automatisera mer:** den här kunskapsbanken är redan ett exempel på Staniers råd. Nästa steg kan vara en schemalagd beslutslogg per projekt.
- **Simulerad ärrvävnad:** låt Claude skapa ett realistiskt incidentscenario i en testmiljö, till exempel en långsam MongoDB-fråga eller en trasig cache efter deploy, och öva felsökningen i teamet.

---
titel: Anthropics "golden library" – agentsvärmar som formaliserar matematik i Lean
datum: 2026-12-24
kalla: https://www.anthropic.com/research/tools-for-a-golden-library
nyhetsbrev: TLDR AI
taggar: [anthropic, agenter, verifiering, lean, multiagent, specifikation]
relevans: medel
---

> Läst: originalet ungefär till 70 % ordagrant, resten som sammanfattning – punkter därifrån är markerade (S). Relaterad men oläst: en extern granskning av Claudes kryptografianteckningar (se dagboken).

## Sammanfattning

Kvanttopologen David Jordan beskriver hur han tillsammans med Anthropic-ingenjörer lät svärmar av Claude-agenter (Opus 5.5, Opus 5.6 och Fable 5.2) formalisera "nuläget" i sitt forskningsfält i Lean: 421 toppresultat (385 landmärkessatser och 36 förmodanden) ovanpå 1 819 stödsatser och 24 957 definitioner – runt 77 miljoner rader Lean. Poängen i texten är att **definitionerna, inte bevisen, är det svåra**: att bara *formulera* kobordismhypotesen tog 15 661 rader.

För en utvecklare är det mest intressanta verktygslådan och felmoderna: det är i princip ett recept för att låta agenter skriva kod mot en spec utan att de "glider" eller fuskar.

## Nyckelpunkter

**Fyra grundverktyg** (enkla Python-skript och Markdown-filer):

- **Cataloger** – läser litteraturen och gör källpassager och exempel till kernel-kontrollerade tester. Ser aldrig de skrivna definitionerna.
- **Author** – skriver definitioner och satser sats för sats från källan, sedan bevisen. **När bevisarbetet börjat låses formuleringen**, så att agenten inte i smyg kan flytta hypoteser.
- **Referee** – kontrollerar trohet semantiskt (översätter Lean tillbaka till text och jämför med källan) och mekaniskt (via testerna). **Planterar avsiktliga fel för att testa testerna.** Ger författaren bara enordsbesked.
- **Auditor** – går igenom färdiga moduler mot en checklista över Lean-fallgropar (skräpvärden, kernel-nödutgångar, tomma strukturer m.m.). Varje bekräftat fynd blir en reparationsorder.

**Senare tillägg:** en dirigent med "trohetspoäng" 0–100 % per begrepp (taket sätts av svagaste beroendet), en tribunal där tre oberoende domare röstar 2 av 3 utan att veta vem som flaggat, en ingenjör för rotorsaksanalys, och agenter som slår ihop överlappande begrepp.

**Felmoder som dök upp:**

- Felaktigt breddade citat – satser tillämpade utanför sina förutsättningar.
- Tomma (vakuösa) hypoteser: en orienteringsstruktur som inte hade något exempel gjorde att 17 satser "gällde" trivialt.
- Glidning till korrekt men *annan* matematik som ändå passerade kernel-kontrollen – planterade fel blev lösningen.
- För svaga tester: en felaktig automorfi passerade alla tester eftersom alla testgrupper hade rang ett.

**Människan som flaskhals:** Claude påpekade artigt att det som höll upp arbetet var Jordan själv. Han gick över till **beslutskort**: en fråga, fyra alternativ plus "vet inte/bryr mig inte", ett alternativ markerat som rekommenderat. Sedan lät han Claude välja själv.

**Granskning av andras AI-bibliotek:** stickprov i sex externa AI-skrivna bibliotek fann allvarliga fel i ~1 % av 13 605 poster (verktygsflaggat, ej mänskligt bekräftat).

Repo för biblioteket: <https://github.com/formal-math-library/quantum-topology>.

## Konkret: kommandon, inställningar, exempel

Översättning av principerna till mjukvaruutveckling med agenter:

| Lean-projektet | Motsvarighet i en app |
|---|---|
| Lås formuleringen innan beviset | Lås acceptanskriterier/tester innan agenten implementerar; agenten får inte ändra testerna |
| Cataloger ser aldrig definitionerna | Låt en separat agent skriva testfall från kravet utan att se implementationen |
| Planterade fel | Mutationstester: inför en bugg och kontrollera att testsviten fångar den |
| Enordsbesked från referee | Granskaren svarar "godkänd/underkänd", så att författaragenten inte optimerar mot granskarens formuleringar |
| Beslutskort | Agenten frågar med 3–4 alternativ och ett rekommenderat i stället för öppna frågor |

## Begränsningar

- Delar av texten (antal agenter, driftfrekvens ~25 % (S)) lästes bara som sammanfattning.
- Felsiffrorna för externa bibliotek är ännu inte mänskligt bekräftade.
- Själva verktygslådan verkar inte ha ett eget publicerat repo; bara biblioteket länkas.

## Så kan Martin använda det

- **"Lås specen"-regel i CLAUDE.md:** "Ändra aldrig befintliga tester för att få dem att passera. Om ett test verkar fel – stanna och fråga." Det är samma mekanism som Authors låsning och adresserar en av de vanligaste agentgenvägarna (se även [Inkling-anteckningen](2026-12-24-inkling-reward-seeking-agentregler.md)).
- **Separat test-agent:** i adon-crm, låt en subagent skriva tester utifrån Trello-kortets acceptanskriterier *innan* implementationsagenten börjar – och utan att se dess kod. Passar in i `/kort`-flödet som ett eget steg.
- **Testa testerna:** kör mutationstestning (t.ex. Stryker för TypeScript) på kritiska moduler som agenter ofta rör, så att ni vet att testsviten faktiskt fångar fel.
- **Beslutskort:** be Claude ställa frågor i formatet "fyra alternativ + rekommendation". Det sparar tid när du granskar mellan möten.

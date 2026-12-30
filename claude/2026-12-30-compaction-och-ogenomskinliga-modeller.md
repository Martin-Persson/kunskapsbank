---
titel: Breunig om ogenomskinliga verktyg – hur ändrad compaction i Claude Code gjorde långa sessioner sämre
datum: 2026-12-30
kalla: https://www.dbreunig.com/2026/12/29/can-you-master-a-tool-you-can-t-understand.html
nyhetsbrev: TLDR AI
taggar: [claude-code, compaction, kontext, opus-5-6, traces, evals, agents-md]
relevans: hög
---

Läst: Drew Breunigs essä *Can You Master a Tool You Can't Understand?* (29 dec 2026), hela texten. Siffrorna kommer från hans egna traces i ett enda projekt (SideQuestions, ett DSPy-projekt). Några av dem bygger på mycket få compactions.

## Sammanfattning

Breunig menar att AI-modeller är verktyg som bara går att lära känna genom att använda dem. Det finns ingen manual som förklarar varför modellen gör som den gör, så kunskapen blir "vibes", alltså samlad erfarenhet. När modellen byts ut var tredje månad blir den erfarenheten snabbt gammal. Han skriver: *"Opaque tools require experience to master."*

Huvudexemplet är hans egen känsla av att långa Claude Code-sessioner blev sämre med Opus 5.6, särskilt efter auto-compaction. I stället för att nöja sig med känslan gick han igenom sina traces och Claude Codes publika källkod. Han hittade konkreta förändringar:

1. **Compaction-prompten ändrades 9 december.** Avsnittet *analysis*, där modellen fick tänka i ett kladdblock innan den skrev sammanfattningen, togs bort. Det stämmer med Claude Codes changelog 2.1.341: *"Compaction och /rewind skriver sammanfattningen direkt utan utkast"* (se [changelog-anteckningen](2026-12-13-claude-code-changelog.md)). Mediantiden för en compaction med Opus 5.5 sjönk från 62 till 36 sekunder.
2. **Sammanfattningarna blev mer en karta än ett innehåll.** Avsnittet *Files and Code* krympte med 47 % (median 4 972 → 2 658 tecken). Avsnittet *All User Messages* växte i stället (1 615 → 3 366 tecken), men med citat utan sammanhang, till exempel bara "Status?".
3. **Opus 5.6 läser mer själv efter compaction.** Den läser fler filer per anrop (2,0 mot 1,3) och fler rader per läsning (median 76 mot 36). I första turen efter en compaction hade Opus 5.6 läst in cirka 39 000 tecken filinnehåll, mot cirka 11 000 för Opus 5.5. Den läser alltså tillbaka det som sammanfattningen tappade.

Slutsatsen är inte att något är trasigt. Den är att beteendet ändras tyst, både i modellen och i harnessen runt den. Den som vill veta varför något känns sämre måste kunna mäta det.

## Nyckelpunkter

- **Spara traces.** Utan dem blir det tyckande. Breunig använder AgentsView (agentsview.io) för att samla och jämföra traces från flera agenter.
- **Jämför medianer, inte enstaka sessioner.** Han mätte längden på varje avsnitt i sammanfattningen och hur modellen läste filer, före och efter ändringen.
- **"Trädgårdsskötsel" i kodbasen.** Modeller läser allt de hittar, även gamla skript, inaktuella kommentarer och spår av en tidigare modells stil. En gammal pratig stil från Opus 5 fortsatte att påverka senare modeller i hans repo. Att städa miljön är kunskap som håller över modellbyten.
- **Skilj på vanliga uppgifter och uppgifter där vägen spelar roll.** För vanliga uppgifter räcker modellens standardval. För legacy-kod och experiment behöver du själv veta hur modellen beter sig.
- **Egen sammanfattning i stället för auto-compaction.** Breunig kör själv `/clear` och skriver en egen recap. Han kallade det först vidskepelse, men mätningen visade att compaction faktiskt hade ändrats.
- Kärnan i hans råd: lägg tiden på att få miljön att spegla *"what we want, rather than a model's quirks"*.

## Konkret: kommandon, inställningar, exempel

**Undvik att tappa detaljer vid compaction:**

```text
# Innan kontexten tar slut, i stället för att vänta på auto-compaction:
1. Be agenten skriva en överlämning till fil:
   "Skriv docs/handoff.md: mål, beslut hittills, ändrade filer med sökväg
    och vad som ändrats, öppna frågor, nästa steg. Hänvisa med sökväg
    till allt som kan läsas igen."
2. /clear
3. "Läs docs/handoff.md och fortsätt med nästa steg."
```

Raden *"Detail you can fetch again needs only a pointer to it"* fanns med i ett tidigt utkast av Anthropics compaction-prompt men togs bort. Principen fungerar fortfarande bra i en egen överlämning: skriv sökvägar och hänvisningar, inte hela kodstycken.

**Enkel egen mätning (ingen färdig eval behövs):**

- Spara sessionsloggarna från Claude Code. De ligger som JSONL under `~/.claude/projects/`.
- Räkna per session: antal `Read`-anrop, rader per läsning, antal compactions och om uppgiften blev klar. Jämför före och efter ett modellbyte eller en ny version.

**Trädgårdsskötsel:**

- Ta bort gamla engångsskript och utkastfiler från repot, eller lägg dem i en mapp som agenten uttryckligen ska ignorera.
- Håll CLAUDE.md och AGENTS.md kort och aktuell. Det som bara gällde en viss modell ska bort när modellen byts.

## Begränsningar

- Det här är en utvecklares observationer i ett projekt. Breunig säger själv att orsaken kan vara hans egna prompter, skill-filer eller AGENTS.md.
- Siffrorna för Opus 5.5 utan analysis-avsnittet bygger på bara två compactions.
- Modellernas resonemang är dolt, så mycket måste tolkas utifrån beteendet.
- Rådet att skriva preferenser i filer som följer med repot är en tolkning av texten, inte något Breunig skriver rakt ut.

## Så kan Martin använda det

- **CLAUDE.md-regel i både adon-infotech och adon-crm:** "När kontexten närmar sig gränsen: skriv `docs/handoff.md` (mål, beslut, ändrade filer med sökväg, nästa steg) innan compaction." Det passar /kort-flödet, där ett kort ofta går över flera sessioner.
- **Mät innan du byter modell.** När Opus 5.6 känns sämre än 5.5: jämför några sessionsloggar i stället för att gå på känsla. Det hänger ihop med [Opus 5.6-anteckningen](2026-12-22-claude-opus-5-6-sonnet-5-6.md), där Zvi beskriver liknande problem.
- **Städa repona.** Gå igenom adon-infotech och adon-crm efter gamla skript, utkast-md och inaktuella kommentarer som agenten kan plocka upp. Gör det en gång per kvartal, eller när modellen byts.
- **Lägg in en kontroll i PR-reviewn:** finns det nya filer som bara är agentens kladd (planer, loggar, temporära skript)? De ska inte mergas.

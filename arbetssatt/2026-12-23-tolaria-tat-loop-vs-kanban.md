---
titel: Tolaria i december – tät loop med agenten när svaret är oklart, kanban när det är klart
datum: 2026-12-23
kalla: https://refactoring.fm/
kalla_last: nej
nyhetsbrev: Refactoring
taggar: [claude-code, arbetsflode, feature-flags, mobiltestning, design]
relevans: medel
---

> Bygger på mejlets text (betalt Refactoring-nummer, "Redesigning Tolaria and shipping Android!", 23 dec). Inga länkar följdes. Exakt webbadress till numret är okänd; `kalla` pekar på startsidan.

## Sammanfattning

Luca Rossis månadsrapport om hur han bygger öppna anteckningsappen Tolaria med agenter. Den viktigaste ändringen i hans arbetssätt: tidigare gick nästan allt via en kanban där agenter tog kort, byggde, klarade grindarna och flyttade till granskning. Nu när agenterna blivit snabba gör han allt icke-trivialt där han inte vet hur resultatet ska se ut i täta loopar direkt med Claude Code eller Codex på laptopen. Kanban-pipelinen finns kvar för det som är tydligt: buggfixar, små förbättringar, ärenden från GitHub och Discord.

## Nyckelpunkter

- **Tumregel:** agenter klarar sig själva när arbetet är förutsägbart och man vet hur resultatet ska bedömas. Annars är det bättre att sitta bredvid – som med människor.
- **Omdesign via abstraktioner:** den gamla designen hade tokens för färg, spacing och typografi, men inget mellan atomer och stora layouter ("molekylerna" saknades). Lösningen blev tre paneler med fysisk höjd: högre panel = ljusare grå, markering = ett steg upp. Samma regel styr hur kanban-kolumner staplas.
- **Feature flags i alpha:** stora halvfärdiga funktioner (t.ex. grafvyn) ligger bakom flaggor som kan slås på i alpha-versionens inställningar. I produktion är alla flaggor av. Så kan alpha släppas till stable med de bra ändringarna utan att vänta på de stora.
- **Testning på riktiga enheter:** Android-buggarna syntes inte i simulatorn. De bygger en "enhetsfabrik" på BrowserStack, som har en officiell MCP-server, så att agenter själva ska kunna öppna sessioner på riktiga telefoner, köra tester och ta skärmdumpar. Ännu laddas varje bygge upp automatiskt men mycket testas manuellt.
- **Verktyg runt agenterna:** CodeScene (kodhälsogrind + fjärr-MCP där agenten kan fråga vad som bör refaktoreras), Codacy/Verity (kvalitet, säkerhet och "Agent Watch" mot promptinjektion), Unblocked (kontext över kod, ADR:er, Linear, issues), CircleCI (ca 20 jobb, 271 körningar på main under månaden). Obs: alla är sponsorer för projektet.

## Begränsningar

- Sponsrade verktyg; ingen jämförelse.
- Mobilfabriken är fortfarande till stor del manuell.

## Så kan Martin använda det

- **Dela upp korten:** i [/kort-flödet](../veckor/2026-W51.md), märk kort som *tydliga* (bugg, liten ändring, kända acceptanskriterier → kan köras av agent mot grindar) eller *utforskande* (ny vy, oklar UX → sitt med Claude Code lokalt i korta turer). Stämmer med [Kent Beck om korta agentturer](2026-12-21-kent-beck-flow-korta-agentturer.md).
- **Flaggor i Next.js:** en enkel `features.ts` med flaggor som läses från miljövariabel eller MongoDB-dokument, alla `false` i produktion, gör att agentbyggda halvfärdiga funktioner kan mergas tidigt. Se [Feature management när agenter skriver koden](../devops/2026-12-16-feature-management-ai-refactoring.md).
- **Designsystem:** om UI-arbetet i adon-crm känns godtyckligt – definiera några mellannivåkomponenter (panel, lista, kort) innan agenten bygger nya vyer, och skriv in reglerna i `CLAUDE.md`.

---
titel: Vad händer efter att en agent-PR mergats? – storlek förklarar det mesta av skillnaden
datum: 2026-12-18
kalla: https://siddhantkhare.com/writing/what-happens-after-an-agent-pull-request-merges
nyhetsbrev: TLDR Dev, TLDR AI
taggar: [kodagenter, pull-requests, ci, kodgranskning, kvalitet, claude-code, metrik]
relevans: hög
---

## Sammanfattning

Siddhant Khare (17 dec 2026) har undersökt vad det kostar ett team när en PR som skrivits av en kodagent mergas: hur ofta måste den rättas eller revertas inom 28 dagar, jämfört med PR:er skrivna av människor? Och vilka signaler vid merge-tillfället förutsäger en dålig merge?

Huvudresultatet ser alarmerande ut på ytan: **13,7 % av agent-PR:erna var "dåliga merges" mot 7,0 % för människor**. Men när man jämför PR:er i samma repo *och* av samma storlek krymper skillnaden till **+1,1 procentenheter**, och konfidensintervallet (−0,2 till +2,4) innehåller noll. Med författarens ord: "Most of the gap was size." Agent-PR:er är helt enkelt mycket oftare stora.

Två andra fynd är direkt användbara i ett team med PR-review och CI: **mänsklig granskning förutsade inte** vilka agent-PR:er som gick dåligt, men **gröna CI-kontroller gjorde det, lite grann**.

## Nyckelpunkter

**Underlag**
- 200 publika repon (minst 1 000 stjärnor, aktiva sedan 1 nov 2026), urval ur 435 kvalificerade.
- 84 589 PR:er mergade 1 sep–26 okt 2026: 66 767 agent-PR:er och 17 822 mänskliga. Agentgruppen är till 87 % Claude Code (resten Cursor, Codex, Copilot-agenten och Devin). Den "strikta" människogruppen utesluter personer med agentmarkörer i samma repo.
- Raderna följdes på default-grenen till 24 nov (28-dagarsfönster). Protokollet fastställdes i förväg (26 nov), med tio loggade avvikelser.

**Definition av dålig merge**
- Revertad inom 28 dagar, eller en senare fix har ändrat PR:ens tillagda rader.
- En fix räknas om den nämner PR:en, eller om den ändrar minst 2 av PR:ens rader, de raderna utgör minst halva fixen och den landar inom 14 dagar.

**Siffror (agent mot människa)**

| Mått | Agent | Människa |
|---|---|---|
| Dålig merge (poolat) | 13,7 % | 7,0 % |
| Skillnad, samma repo | +3,5 pe (KI +2,3…+4,8) | – |
| Skillnad, samma repo och storleksband | +1,1 pe (KI −0,2…+2,4) | – |
| Revertad | 0,2 % | 0,2 % |
| Fixad inom 72 h | 10,1 % | 5,2 % |
| Raderna ändrades senare överhuvudtaget | 62,6 % | 41,8 % |
| Över 500 ändrade rader | 29 % | 15 % |
| Högst 50 rader | 22 % | 43 % |
| Mänskligt granskad | 34 % | 59 % |

- 58 % av agenternas dåliga merges var stora PR:er.
- 79 % av agenternas dåliga merges fixades av en annan agent-PR, 64 % av samma författare. Medianen till första fix var 34 h för agent-PR:er och 53 h för mänskliga.
- Per verktyg (samma repo): Claude Code +3,7 pe, Cursor +3,0 pe. För Copilot-agenten och Devin fanns för få repon (16 och 10) för att säga något.

**Vad förutsäger en dålig merge?**
- **Mänsklig review:** ingen signifikant effekt (−0,9 pe, KI −3,8…+2,1). "Human review did not predict which agent pull requests went bad."
- **Grön CI:** 76 % av agent-PR:erna passerade. Passerad CI gav −2,3 pe (samma repo) och −1,8 pe vid samma storlek. För människor −3,2 pe.
- Tester i diffen och review-trådar hängde *ihop med fler* dåliga merges. Författaren varnar för att läsa det kausalt; troligen är det svårare ändringar som får både tester och diskussion.

**Granskning av måtten**
- 200 flaggade PR:er klassades av två AI-bedömare (Claude Opus 5.5 och Claude Fable 5.2, kappa 0,85). Ingen människa kontrollerade etiketterna.
- Bara 42–43 % av de flaggade agent-PR:erna och 47–50 % av de mänskliga innehöll ett faktiskt fel. Den viktade uppskattningen blir ungefär **6 % av agent-PR:erna och 3,5 % av de mänskliga** som införde ett fel som fixades eller revertades inom 28 dagar.

## Konkret: kommandon, inställningar, exempel

Författarens rekommendationer, som också finns som AGENTS.md-snutt i artikeln (här med egna ord):

1. Håll agent-PR:er under ungefär **500 ändrade rader**. Dela upp refaktoreringar, genererade filer och beteendeändringar.
2. **Merga aldrig på röd eller pågående CI.** Gör kontrollerna obligatoriska och låt inte auto-merge gå före långsamma kontroller.
3. Spara CI-resultatet vid merge-tillfället. GitHub raderar check-resultat efter retentionstiden (90 dagar).
4. Rikta mänsklig review mot miljöspecifika risker och risker som spänner över flera moduler. Ett godkännande i sig ändrade inte oddsen.
5. Be agenten om ett test som **misslyckas utan ändringen**, och att den anger kommandot den körde.
6. Kräv att fixar namnger vad de fixar ("Fixes a regression from #1234", "Reverts #1234"), så att det går att mäta.
7. Mät er egen siffra och jämför agent- och människo-PR:er i samma repo och storleksband.

Exempel på CLAUDE.md-regler (egen formulering, utifrån punkterna ovan):

```markdown
## Pull requests
- Håll varje PR under ~500 ändrade rader. Dela upp refaktorering, genererad kod och beteendeändring i separata PR:er.
- Lägg till ett test som misslyckas utan ändringen. Skriv i PR-beskrivningen vilket kommando som körde testet.
- En PR som rättar en tidigare PR ska börja med "Fixes a regression from #NNN" eller "Reverts #NNN".
```

Protokoll och skript finns enligt artikeln i repot `Siddhant-K-code/agent-pr-studies` (inte läst här).

## Begränsningar

- Bara samband, inte orsak. Agent- och människo-PR:er skiljer sig i uppgift, författare och team.
- Ungefär hälften av flaggningarna var inte riktiga fel, och etiketterna kontrollerades bara av AI-bedömare.
- Data domineras av Claude Code och publika, populära repon. De största projekten är underrepresenterade.
- Fixar med neutrala titlar som rör andra rader syns inte. Bara GitHub-reviews räknas. CI lästes vid insamling, inte vid merge.
- Analysen av review vid samma storlek lades till efter att resultaten setts.

## Så kan Martin använda det

- **CLAUDE.md i adon-infotech och adon-crm:** lägg in reglerna ovan (PR under ~500 rader, test som misslyckas utan ändringen, "Fixes #NNN"-konvention). Det är billiga regler med stöd i data, och de passar /kort-flödet där varje kort ändå ska bli en avgränsad PR.
- **CI-skydd:** kontrollera att branch protection på `main` kräver gröna kontroller (lint, typkontroll, tester) och att auto-merge inte kan gå förbi långsamma jobb. Studien visar att det är CI, inte ett snabbt "LGTM", som faktiskt minskar dåliga merges.
- **Review-fokus:** när du granskar Claude Codes PR:er, lägg tiden på det agenten inte ser: MongoDB-index och migreringar, miljövariabler, Next.js-cache och beteende som spänner över moduler. Strunta i stilfrågor som lintern redan fångar.
- **Egen mätning:** ett litet skript (eller en Claude-rutin) som en gång i månaden räknar "Fixes #"/"Reverts #"-commits per PR-storlek i respektive repo ger en egen baslinje. Det kopplar till [Snyks software factory](../devops/2026-12-17-snyk-software-factory.md) och [egna linters och auto-merge](../devops/2026-12-10-egna-linters-och-auto-merge.md).
- Se även [Var oenig med AI](../arbetssatt/2026-12-17-var-oenig-med-ai.md): att låta agenten "förbättra" en patch om och om igen gör den större, och storlek är det som driver felen.

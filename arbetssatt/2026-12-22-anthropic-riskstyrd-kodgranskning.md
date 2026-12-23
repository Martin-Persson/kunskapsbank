---
titel: Anthropic – PR:erna fördubblades var 45:e dag, så granskningen styrs efter risk
datum: 2026-12-22
kalla: https://claude.dev/
kalla_last: nej
nyhetsbrev: Claude Developer Newsletter (december)
taggar: [kodgranskning, pr-review, claude-approvals, code-review, risk, agenter]
relevans: hög
---

Originalet ("Our PRs doubled every 45 days. Here's how code review kept up", Mohamed Hegazy, claude.dev, 8 dec 2026) dök inte upp i sökningarna. Anteckningen bygger på två andrahandskällor: [toolnavs.com](https://toolnavs.com/article/4117-anthropics-prs-double-every-45-days-and-a-third-now-merge-with-no-human-review) och [fourweekmba.com](https://fourweekmba.com/ai-a-third-of-claude-app-changes-now-ship-with-no-human-review/). Alla siffror är Anthropics egna om det egna teamet, i andra hand. Där källorna säger olika står det.

## Sammanfattning

När Claude Code skrev allt mer av koden fördubblades antalet PR:er hos Anthropic ungefär var 45:e dag. Mergade ändringar per vecka växte mer än 12 gånger på 23 veckor (juni–november 2026), och per månad från 13 362 i juni till 100 788 i oktober. Om varje ändring ska godkännas av en människa blir människorna flaskhalsen. Hegazys poäng är att granskning är ett **riskstyrningsproblem, inte ett bemanningsproblem**. Det räcker inte att lägga till en AI-granskare; godkännandepolicyn själv måste styra efter risk.

Resultat enligt källorna: i början av november gick 96 % av ändringarna in med högst en människa inblandad, och ungefär en tredjedel helt utan mänsklig granskning "där policyn tillåter". Samtidigt sjönk andelen reverts från 4,9 till 1,6 per 1 000 mergade ändringar (juni → september/oktober).

## Nyckelpunkter

- **Klassificering:** en klassificerare delar in ändringar i hög och lägre risk.
- **Lägre risk:** landar när alla signaler är gröna, med en person – oftast den som bad Claude skriva ändringen – som klickar merge.
- **Alltid människor:** fakturering, hantering av användardata, säkerhet, inloggning, credentials och sökvägar som omfattas av compliance. Enligt toolnavs krävs två människor där; fourweekmba anger ingen siffra.
- **Ny push på samma PR** kräver inget nytt godkännande om den inte tillför risk (toolnavs).
- **Verktyg:** Claude Approvals (beta) bestämmer vem som måste godkänna utifrån vad ändringen gör. Claude Code Review är trimmad på tolv månaders incidenter, reverts, fix-forwards, användarrapporter och stoppade canary-releaser, och fångade nära 80 % av verkliga incidenter i det testsetet i slutet av september.
- **Andra mått (fourweekmba):** median väntan på godkännande för claude.ai webb 5 h → 2 h, median första push till produktion 21 h → 8 h.
- **Varning från källorna:** fix-forwards räknas inte som reverts, och någon trend för användarpåverkande incidenter redovisas inte.
- Toolnavs nämner en Harvard-studie av 655 företag: agenter ökade antalet PR:er men tiden till godkännande steg, trots att 79 % redan hade AI-granskning.

## Konkret: kommandon, inställningar, exempel

Inga exakta regler (filsökvägar, storleksgränser, täckningskrav) finns i källorna. En egen tolkning av modellen i tre nivåer, som utgångspunkt:

| Nivå | Exempel | Krav för merge |
|---|---|---|
| Låg | UI-text, styling, tester, interna verktyg, docs | CI grön + AI-granskning utan fynd + författaren |
| Normal | ny funktion i befintlig modul, API-ändring utan schemaändring | CI grön + AI-granskning + en mänsklig granskare |
| Hög | auth, betalning, persondata, MongoDB-migreringar, behörigheter, secrets, CI-konfig | två mänskliga granskare, alltid |

Hög risk kan pekas ut med `CODEOWNERS` och branch protection på GitHub (krav på granskning från kodägare för vissa sökvägar), även utan Claude Approvals. Se den tidigare anteckningen om [Claude Approvals](../claude/2026-12-10-claude-approvals-kodgranskning.md) för policyfil och observe mode.

## Begränsningar

- Originalet är oläst; siffrorna kommer i andra hand och källorna är inte helt överens om omfattning (alla repon eller bara Claude-apparna och Claude Code).
- Anthropic har egna verktyg, stor testsvit och canary-releaser; ett litet team har inte samma skyddsnät.
- Revertfrekvens är ett ofullständigt kvalitetsmått.

## Så kan Martin använda det

- **Skriv en riskpolicy för adon-infotech och en separat för adon-crm**, med tabellen ovan som mall. I adon-crm hör kunddata och behörigheter självklart till "hög". Lägg den i CLAUDE.md så att agenten vet vilken nivå en ändring hamnar i och kan skriva det i PR-beskrivningen.
- **Börja med `CODEOWNERS` + branch protection** för högrisksökvägar (auth, betalning, `models/`, migreringar). Det är gratis och fungerar direkt.
- **Mät innan ni släpper på kraven:** följ reverts per 1 000 merges och tid till godkännande i några veckor, sätt sedan låg risk på "författaren + grön CI + AI-granskning".
- Kombinera med [Warps merge-risk-skill](2026-12-21-laget-for-agentic-engineering-merge-risk.md), som gör en liknande riskbedömning per PR, och med [agent-PR:er efter merge](../testning/2026-12-18-agent-pr-efter-merge.md) (storlek förklarar det mesta).

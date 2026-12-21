---
titel: Egna linters, auto-fix-bot och auto-merge – från 20 h till 57 min för låg-risk-PR:er
datum: 2026-12-10
kalla: https://swizec.com/blog/if-you-liked-it-you-shoulda-put-a-linter-on-it
nyhetsbrev: TLDR Dev
taggar: [linters, ci, kodgranskning, auto-merge, claude-code, haiku, opus]
relevans: hög
---

## Sammanfattning

Swizec Tellers team drunknade i kodgranskning. En låg-risk-PR tog cirka 20 timmar att merga, småbuggar som fel färg, fel text eller pixelfel lagades aldrig, och tid gick åt till CI-klagomål och konflikter när main hade flyttat sig. Lösningen blev tre lager: många egna linters, en bot som fixar vanliga problem automatiskt och en bot som godkänner och mergar låg-risk-PR:er. Texten publicerades den 8 december 2026.

## Nyckelpunkter

- **Cirka 107 egna linters**, och fler läggs till dagligen. De skrivs med Claude. Arbetsgången: märk en granskningskommentar som återkommer, ta en skärmdump, samla exempel och be Claude skriva en linter för just det.
- **Exempel på regler:** kontroll av migreringsversioner, som auto-fix-boten kan rätta, egna varningar som går längre än standardregler, och upptäckt av upprepad kod (baserad på Facebooks Aroma-paper). Sedan den kom in har ingen copy-paste-kod slunkit igenom.
- **Auto-approve och merge**, infört i mitten av september 2026, för låg-risk-PR:er. Migreringar räknas som riskabla och auto-mergas inte. Exakta kriterier beskrivs inte.
- **Auto-fix-boten** sitter på öppna PR:er och använder en kostnadstrappa:
  1. Deterministiska fixar som inte kostar några tokens.
  2. Haiku för krångligare lintvarningar och enkla mergekonflikter, för bråkdelar av en cent.
  3. Opus som sista utväg för större konflikter där avsikten är tydlig.

  Resultatet blev 79 fixade PR:er på en vecka och 680 fixar på tre veckor.
- **Den viktigaste insikten:** agenter följer skills och .md-filer bara sådär, men de följer linters bra. De skriver kod, kör lintern och itererar tills den går igenom. Det fungerar som en intern granskning före push.

## Siffror (självrapporterade)

| Mått | Resultat |
|---|---|
| Tid till merge, låg-risk-PR | ~20 h → 57 min |
| Mergade PR:er per person och vecka | ~5 → ~13 |
| Supportklagomål märkta "website issue" | −70 % |
| Mergade jämfört med öppnade PR:er | ~20 % färre mergas, så kön växer fortfarande |

## Konkret: kommandon, inställningar, exempel

- Skriv linters för *er* kodbas: "när du ser X, gör Y". Klistra in 3–5 exempel från riktiga PR-kommentarer i Claude Code och be om en ESLint-regel (för JS/TS) med test.
- Lägg lintern i CI och i pre-push, så att agenten kör den själv innan den pushar.
- Gör en kostnadstrappa för automatiska fixar: deterministisk fix (`eslint --fix`, codemods) först, billig modell sedan, och dyr modell bara när avsikten är tydlig.

**Samma tumregel från OpenAI (tillagt 2026-12-21):** Charlie Guo säger i Refactoring (21 dec 2026) att om du gång på gång säger emot modellen om samma misstag ska det bli en linterregel, inte en skill-instruktion. Tester, linters och Playwright-bilder jämförda med Figma är de hårda gränserna; skills och prompter är den mjuka vägledningen. Pyn skriver dessutom lintfelen som prompter och kör dem vid varje filskrivning, se [loop engineering](../claude/2026-12-21-principer-for-loop-engineering.md).

## Begränsningar

- Kriterierna för auto-merge beskrivs inte i detalj.
- Migreringar är fortfarande en flaskhals.
- Siffrorna är egna och delvis kopplade till en ny modell, Opus 5.4, inte bara till linters.

## Så kan Martin använda det

- **Gör om återkommande review-kommentarer till ESLint-regler.** När du granskar Fredriks PR:er och skriver samma kommentar för andra gången, be Claude Code skriva en egen ESLint-regel i stället. Bra kandidater: hårdkodade svenska texter som borde vara i18n-nycklar, direkta MongoDB-anrop utanför datalagret, och saknad felhantering i API-routes.
- **Linters slår CLAUDE.md-regler.** Regler som /kort-flödets agenter ofta missar bör bli linters, eftersom agenten då får ett tydligt fel att iterera mot.
- **Börja med auto-merge för låg risk** när teamet har Claude Team, till exempel för textändringar och rena docs-PR:er, och koppla det till risknivåerna i anteckningen om Claude Approvals.

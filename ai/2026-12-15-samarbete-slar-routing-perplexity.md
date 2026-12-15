---
titel: Samarbete slår routing – stark huvudagent som delegerar till billig modell
datum: 2026-12-15
kalla: https://www.perplexity.ai/hub/blog/collaboration-beats-routing
nyhetsbrev: TLDR AI
taggar: [multi-agent, subagenter, delegering, kostnad, prompt-caching, routing]
relevans: hög
---

## Sammanfattning

Perplexity Frontier Research (14 dec 2026) jämför två sätt att spara pengar med flera modeller:

1. **Routing av hela uppgiften:** en router läser prompten och väljer en modell för hela jobbet.
2. **Samarbete/delegering:** en stark huvudmodell (lead) jobbar med uppgiften och bestämmer under arbetets gång vilka deluppgifter den lämnar till en billigare partner. Leaden skriver en brief, partnern kör sin egen verktygsloop i en delad katalog och skickar tillbaka en rapport, och leaden kontrollerar resultatet.

Delegering vann tydligt. Gemini 4 Neon som lead med DeepSeek-V4.1-Flash som partner nådde samma träffsäkerhet som Gemini ensam till ungefär halva kostnaden, och ~12 procentenheter bättre än två kommersiella routrar till mindre än halva kostnaden. Poängen enligt artikeln är att inget behöver förutsägas från prompten ensam: leaden ser vad som faktiskt är lätt och svårt.

## Nyckelpunkter

Huvudresultat (158 uppgifter från WANDR, TerminalBench 4.1 och TerminalBench Science):

| Uppsättning | Lyckade | Kostnad/uppgift |
|---|---|---|
| Gemini 4 Neon + DeepSeek-V4.1-Flash | 53,1 % | 3,32 $ |
| Gemini 4 Neon ensam | 53,0 % | 6,32 $ |
| OpenRouter Auto Router (samma två modeller) | 41,4 % | 7,06 $ |
| Jev Router (samma två modeller) | 40,9 % | 6,94 $ |

- Claude Opus 5.5 som lead med DeepSeek som partner slog routrarna med liknande marginal.
- Routrars vinster överskattas ofta: "look-ahead"-oraklet som väljer bästa modell utifrån en körning blåses upp av slumpbrus (78,2 % → 57,9 % på nya körningar).

Designlärdomar:

- **Den starka modellen ska leda.** Omvända roller (DeepSeek leder) gav 33,5 %.
- **Anpassa överlämningen efter mottagarens pris.** Till en dyr partner räcker en kort brief; när en stark lead delegerar till en billig kan hela konversationen behövas för kvalitet.
- **Håll leadens prompt-cache varm** medan partnern jobbar (spela upp leadens senaste anrop igen). Cache-miss-kostnaden sjönk från 1,61 $ till 0,18 $ per uppgift och totalkostnaden 36 %, utan mätbar kvalitetsförlust. För Opus kostar en cache-skrivning ~25 gånger en cache-läsning.
- En tydligare instruktion om att "delegera det mesta" sänkte kostnaden i alla fyra fall och höll träffsäkerheten i tre.

Fallgropar:

- **Överdelegering** på vetenskapsuppgifter: träffsäkerheten föll från 63,5 % till 38,1 %. Partnern körde i snitt 300 varv per uppgift mot leadens 18.
- En svag partner kan sänka resultatet (−8,2 p för en kombination).
- Terminaluppgifter delegerades sällan (Opus: 2 %).

## Konkret: kommandon, inställningar, exempel

Mönstret i Claude Code är redan en subagent med billigare modell. Exempel på subagent för avgränsat grovjobb:

```markdown
---
name: researcher
description: Samlar fakta, läser filer och loggar och returnerar en kort rapport. Använd för avgränsade sök- och läsuppgifter.
model: haiku
tools: Read, Grep, Glob, WebSearch
---
Du får en brief med mål, avgränsning och önskat rapportformat.
Returnera högst 300 ord: fynd, filvägar med radnummer, osäkerheter.
Ändra inga filer.
```

Brief-mall för huvudagenten (i CLAUDE.md):

```markdown
## Delegering
- Delegera läs-, sök- och sammanställningsjobb till `researcher` med en brief:
  mål, vad som redan är uteslutet, filer att börja i, rapportformat.
- Kontrollera alltid partnerns resultat innan du bygger vidare.
- Delegera inte uppgifter som kräver många beslut i följd (överdelegering).
```

## Begränsningar

- Skrivet av Perplexity, som säljer flermodellsprodukter. Routrarna konfigurerades av författarna och begränsades till samma två modeller.
- Flera konfigurationer kördes bara en gång; siffrorna är ungefärliga. WANDR är en intern delmängd.
- Olika figurer använder olika urval av uppgifter; jämför bara inom samma avsnitt.
- Cache-trick beror på leverantörens stöd.

## Så kan Martin använda det

- Bekräftar Claude Code-upplägget: låt Opus/Sonnet leda och lägg avgränsade läs- och sökjobb på Haiku-subagenter med en tydlig brief, i stället för att byta modell för hela sessionen.
- Skriv briefs med mål + uteslutet + startfiler + rapportformat. Samma struktur fungerar i `/kort`-flödet när ett Trello-kort lämnas över till Claude Code.
- Var försiktig med delegering av långa beslutskedjor (t.ex. hela migreringar i adon-crm); där är risken för överdelegering störst.
- Koppling till prompt-caching: se [CLAUDE.md-test och prompt-caching](../claude/2026-12-15-claude-md-test-och-prompt-caching.md).

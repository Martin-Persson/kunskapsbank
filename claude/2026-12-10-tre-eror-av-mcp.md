---
titel: Tre eror av MCP – från snåla verktyg till code mode på klienten
datum: 2026-12-10
kalla: https://www.reillywood.com/blog/three-eras-of-mcp/
nyhetsbrev: TLDR AI
taggar: [mcp, code-mode, verktygsdesign, tokens, claude-code]
relevans: hög
---

## Sammanfattning

Reilly Wood, som jobbar på en stor MCP-server, skrev den 8 december 2026 om hur bästa sättet att designa MCP-verktyg har förändrats i takt med att modeller och klienter blivit bättre. Hans tes är att utvecklingen går mot att agenten skriver kod som anropar verktygen. Först sker det på servern, sedan på klienten. Han tror att code mode på klienten blir det dominerande mönstret, men att det ännu inte går att lita på som serverutvecklare.

## Nyckelpunkter

**1. Igår: snåla med allt.** Verktygsdefinitioner och resultat hamnade direkt i kontexten, som var en bristvara, och modellerna klarade stora verktygsuppsättningar dåligt. Serverutvecklare minimerade därför antalet verktyg, tokens per beskrivning och tokens per resultat. Det gav "Franken-verktyg" som buntade ihop orelaterade funktioner, och udda tokensnåla format som TOON. Idag har de flesta klienter tool search, alltså lat inläsning av beskrivningar, och kan skriva stora resultat till disk. Trycket är därför lägre.

**2. Idag: code mode på servern.** Ett exempel är Cloudflares Code Mode. Servern exponerar ett enda verktyg, `execute_code`. Agenten skickar kod, servern kör den i en sandlåda, och bara slutresultatet kommer tillbaka. Mellanliggande data, som "alla ordrar för användaren" när bara de försenade behövs, hamnar aldrig i kontexten. Nackdelarna är att varje serverutvecklare måste bygga en egen sandlåda, och att det inte går att kombinera verktyg från flera servrar eller med agentens egna verktyg.

**3. Imorgon: code mode på klienten.** Sandlådan körs i klienten, och varje verktyg från varje ansluten MCP-server blir en funktion som går att anropa. Exempel: lista Linear-ärenden märkta "bug", filtrera fram krascher och posta antalet i Slack, allt i ett skript. Codex, Claude Code, Pi och OpenCode experimenterar med detta. Servrarna kan då vara enkla: mappa befintliga API:er till verktyg som returnerar JSON och låt klienten sköta kombinationen.

## Konkret: hinder idag

- Code mode finns inte i MCP-specifikationen i någon form.
- Varje klient implementerar det olika, ibland bakom feature flags.
- En server kan inte på ett pålitligt sätt ta reda på om klienten stödjer code mode.

## Begränsningar

- Det är en kort åsiktstext utan mätningar eller tokensiffror.
- Kodexemplen är illustrativ pseudo-JavaScript.
- Förutsägelsen om klientsidan bygger på spec-stöd som inte finns än.

## Så kan Martin använda det

- **Om ADON bygger en egen MCP-server**, till exempel för adon-crm eller adon-infotech-projektets data: designa enkla verktyg som speglar befintliga API:er och returnerar ren JSON, i stället för få "Franken-verktyg". Det fungerar bra både idag och när code mode på klienten slår igenom.
- **Ingen egen sandlåda.** För ett litet team är server-side code mode sannolikt för dyrt att bygga och underhålla. Satsa på enkla verktyg och låt Claude Code sköta kombinationen.
- **Tänk på resultatstorleken i stället för antalet verktyg.** Returnera filtrerbar data med paginering, så att agenten inte drunknar i stora svar.

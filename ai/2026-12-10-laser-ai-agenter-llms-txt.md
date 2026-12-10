---
titel: Läser AI-agenter llms.txt, Markdown, SKILL.md eller MCP? – mätning i verkligheten
datum: 2026-12-10
kalla: https://tornikeo.com/do-ai-bots-read-llms-txt-markdown-mcp
nyhetsbrev: TLDR AI
taggar: [llms-txt, mcp, agenter, api-design, dokumentation]
relevans: medel
---

## Sammanfattning

Tornike Onoprishvili driver Iko Run, en gratis statisk webbhost där agenter publicerar HTML med ett enda HTTP-anrop. Han lade till flera format för agenter: llms.txt, Markdown-versioner av sidorna, SKILL.md, en OpenAPI-spec och en fjärr-MCP-server. Sedan loggade han vad agenterna faktiskt använde. Texten publicerades den 8 december 2026.

## Nyckelpunkter

- **Två sorters besökare.** Sökrobotar som Googlebot, ClaudeBot och ExaSearchBot skiljer sig från agenter som en användare startar, som ChatGPT-User, Claude-User och ExaUser.
- **llms.txt** hämtades bara av agenter som en användare hade startat (9 av 9 anrop). Sökrobotarna ignorerade den.
- **Markdown-versioner** hittades via HTTP `Link`-headers och `<link rel="alternate">`, även utan sitemap. ClaudeBot hämtade alla 10 Markdown-sidorna. Googlebot hämtade inga.
- **SKILL.md och OpenAPI** användes nästan aldrig: 2 respektive 1 besök.
- **MCP jämfört med vanlig HTTP:** av 205 skrivningar gjordes 196 med curl, 8 via webbformuläret och 1 via MCP. Bland de sista 100 användes MCP inte en enda gång. Förklaringen är friktion: MCP kräver klientkonfiguration, återanslutning och godkännande, medan llms.txt plus ett curl-kommando fungerar direkt.

## Konkret: rekommendationer

1. Skriv en kort `llms.txt` med fungerande curl-exempel, begränsningar och felkoder högst upp.
2. Erbjud Markdown-versioner av dokumentationen och annonsera dem med `Link: <...md>; rel="alternate"; type="text/markdown"`.
3. Gör det enkla HTTP-API:et anropbart med ett enda kommando *innan* ni investerar i MCP-server eller SKILL.md.

## Begränsningar

- Det är ett litet underlag: 135 tilldelade besök på 57 timmar, på en enda tjänst.
- Botarna identifierades via User-Agent.
- Några delsummor i artikeln går inte ihop med totalen.

## Så kan Martin använda det

- **Om Navigator eller adon-crm ska öppnas för agenter**, till exempel för marknadsförare som använder Claude: börja med ett välbeskrivet REST-API och en `llms.txt` med curl-exempel. Bygg en MCP-server först när det finns ett konkret behov.
- **Intern dokumentation:** en `llms.txt` eller kort Markdown-dokumentation i repot är det Claude Code faktiskt läser när den startas mot ett API. Det är billigt att lägga till.

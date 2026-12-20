---
titel: tldraw MCP – därför går agentens ändringar via användarens öppna flik
datum: 2026-12-11
kalla: https://tldraw.dev/blog/building-the-tldraw-mcp-changed-how-we-think-about-the-browser
nyhetsbrev: TLDR Dev
taggar: [mcp, claude, agenter, webblasare, arkitektur, latens]
relevans: medel
---

## Sammanfattning

Tim Gilboy (produktchef på tldraw, 10 dec 2026) beskriver hur de byggde minst tre versioner av sin MCP-server på sex månader innan den lanserades. Problemet: tldraw-editorn lever i webbläsaren. Geometri, träffytor, markering, kamera, historik och export drivs av editorn, och den behöver webbläsar-API:er för textmätning, rich text och bildexport. Varje gång en agent ska läsa, ändra eller ta en miniatyrbild av en tavla behövs alltså en körande webbläsare. Lösningen blev att låta agenten arbeta genom en flik som användaren redan har öppen.

## Nyckelpunkter

**Tre försök**

| Försök | Hur | Resultat |
|---|---|---|
| 1. Värdens webbläsare | MCP Apps / HTML-widgets i chattvärdar (Cursor, VS Code, Claude); senare OpenAI:s plugin-tillägg | Fungerade bara där värden kunde rendera en webbläsare – inte för att koppla vilken agent som helst till tldraw.com-filer |
| 2. Molnwebbläsare | Cloudflare Browser Run startade en webbläsare per behov och laddade filen | Bra för läsning, kontext och skärmdumpar, men latensen blev för hög vid upprepade ändringar. Planen var att bara släppa läsverktyg |
| 3. Användarens öppna flik | Agenten arbetar via en flik där filen redan är öppen | Mycket lägre latens för många anrop i rad, och första versionen kunde släppas med både läsning och skrivning |

**Bakgrundsflikar:** synkservern antog att fliken var i fokus när en ändring tillämpades och behövde animation frames. Läsverktyg fungerade redan i bakgrundsflikar, men ändringar gjorde det inte – användaren fick hålla fliken i fokus under stora agentuppdateringar. Efter ändringen kan ändringar tillämpas utan fokus; filen måste fortfarande vara öppen i någon flik.

**Framåt:** tldraw undersöker att köra editorn helt utan webbläsare (textmätning, CSS-mätning och bildrendering), men det är tidigt.

## Konkret: kommandon, inställningar, exempel

- MCP-server: `https://mcp.tldraw.com` (logga in med tldraw-konto). Värdar som nämns: Cursor, VS Code, Claude, Codex och ChatGPT.
- I Claude Code bör en fjärr-MCP över HTTP kunna läggas till med t.ex. `claude mcp add --transport http tldraw https://mcp.tldraw.com` (inlägget visar ingen konfiguration – kontrollera mot tldraws dokumentation).
- Inlägget saknar installationssteg, latenssiffror, detaljer om synkprotokollet och vad som händer när ingen flik är öppen.

## Begränsningar

- Ändringar kräver att filen är öppen i en webbläsarflik någonstans.
- Inget beskrivet fallback-läge när ingen flik finns.

## Så kan Martin använda det

- **Designlärdom för egna MCP-servrar** (t.ex. ett MCP-gränssnitt mot adon-crm eller adon-infotech): ta reda på var den tunga körmiljön redan finns. Om logiken bara går att köra i UI:t, låt agenten gå via användarens session i stället för att starta en egen headless-webbläsare.
- **Mät latens per verktygsanrop, inte per uppgift.** Ett läsanrop på 2 s är okej; tjugo ändringar à 2 s är det inte. Gör verktygen grövre (en "batch-ändring" i stället för många små) om rundresorna dominerar.
- **Kontrollera dolda antaganden** i realtids- och synkkod (fokus, `requestAnimationFrame`, synlighet) när agenter ska kunna ändra data i bakgrunden – samma sak gäller React-appar som pausar polling när fliken är dold.
- **Börja med läsverktyg** om skrivningar är riskabla, och lägg till skrivning när latens och säkerhet är lösta.
- **Prova i praktiken:** koppla tldraw-MCP:n till Claude och låt den rita arkitekturskisser eller flödesdiagram för /kort-flödet direkt i en tldraw-fil.
- Se [Tre eror av MCP](2026-12-10-tre-eror-av-mcp.md).

---
titel: reverse-api-engineer – webbtrafik blir en typad API-klient
datum: 2026-12-24
kalla: https://github.com/kalil0321/reverse-api-engineer
kalla_last: nej
nyhetsbrev: TLDR Dev
taggar: [claude-code, skills, api, playwright, har, verktyg]
relevans: medel
---

> Originalets README lästes inte (dök inte upp i sökningen). Anteckningen bygger på författarens eget inlägg <https://dev.to/kalil0321/reverse-engineering-undocumented-apis-with-claude-1l33>, en tredjepartsgenomgång <https://explainx.ai/blog/reverse-api-engineer-github-trending-website-to-typed-api-client-har-agent-risks-december-2026> (baserad på README och PyPI) och AI-genererad repodokumentation <https://www.greptile.com/grepository/kalil0321/reverse-api-engineer/docs/engineer-core>. Kontrollera kommandon och flaggor mot repot. Plockad från "Värt att kolla senare" i [dagboken 2026-12-23](../dagbok/2026-12-23.md).

## Sammanfattning

reverse-api-engineer spelar in en webbläsares nätverkstrafik som en HAR-fil och låter en AI-agent (som standard Claude via Claude Agent SDK) läsa den och skriva en typad klient som anropar sajtens egna HTTP-endpoints. Den hittar endpoints, query-parametrar, payloads, paginering, obligatoriska headers och beroenden mellan anrop, och lägger resultatet i en mapp med `api_client`, README och exempel. Den kan också ge en `openapi.json` i stället. Verktyget finns som CLI och som skill för Claude Code, Codex, Cursor m.fl. MIT-licens, ~6 900 stjärnor.

## Nyckelpunkter

- **Tre lägen:** *manual* (du klickar, AI:n genererar klienten), *agent* (en AI-agent styr webbläsaren via Playwright MCP, Chrome DevTools MCP eller Vercels agent-browser), *engineer* (kör om genereringen på en sparad HAR).
- **Standard i agentläget är Chrome MCP**, som styr din riktiga Chrome med dina inloggningar och cookies – praktiskt men riskabelt.
- **Utdata:** klient i bl.a. Python, TypeScript, JavaScript, Go, Java, C#; eller OpenAPI i dokumentationsläge. Iterativa körningar redigerar befintlig klient.
- **Verifiering:** Claude-vägen har ett inbyggt verktyg som agenten anropar efter en lyckad körning av klienten mot den riktiga sajten.
- **Isolering:** agentsessionerna laddar enligt genomgången inte dina personliga Claude-inställningar, hooks, plugins eller MCP-servrar (ej verifierat i koden).
- **Körningar sparas** under `~/.reverse-api/runs/`.

## Konkret: kommandon, inställningar, exempel

```bash
# Installation (enligt tredjepartsgenomgången – kontrollera mot README)
uv tool install reverse-api-engineer      # eller: pip install reverse-api-engineer

# Som skill i Claude Code m.fl.
npx skills add kalil0321/reverse-api-engineer

# Skriptat agentläge med JSON-utdata (run-id, HAR-sökväg, skriptsökväg, kostnad)
reverse-api-engineer agent --prompt "capture the public jobs api" \
  --url https://example.com/jobs --json | jq
# Exitkoder: 0 ok, 1 körfel, 2 saknat argument
```

## Begränsningar

- **Användarvillkor:** verktyget kontrollerar inte sajtens villkor. Många sajter förbjuder automatiserad åtkomst; använd officiellt API när det finns.
- **HAR-filer innehåller hemligheter** – headers, cookies, tokens. Committa dem aldrig och radera efter användning.
- **Genererad kod körs lokalt**; läs `api_client` innan du kör den och kolla vilka värdar den anropar.
- **Promptinjektion:** en agent som surfar fritt läser text som angripare kan styra.
- **Odokumenterade endpoints** kan ändras utan förvarning; klienten är skör.
- Källorna är andrahand; ingen av dem testade verktyget på riktigt.

## Så kan Martin använda det

- **Integrationer i adon-crm:** när ett tredjepartssystem saknar dokumenterat API men ni har legitim åtkomst (t.ex. ett eget leverantörskonto), kan verktyget ge ett snabbt första utkast till en TypeScript-klient eller OpenAPI-spec att bygga en riktig integration från. Kontrollera villkoren först.
- **Dokumentera era egna appar:** kör det i dokumentationsläge mot er egen Next.js-app i en testmiljö för att få en OpenAPI-beskrivning av de API-routes frontend faktiskt använder – bra underlag för tester och för att se odokumenterade endpoints.
- **Säkerhetsregel:** använd en separat Chrome-profil eller headless-läge, aldrig din vanliga profil med kund- och adminsessioner. Lägg `*.har` i `.gitignore` i alla repon.

---
titel: OpenCode Browse – MCP-server som låter kodagenter styra din riktiga webbläsare (nu även Firefox)
datum: 2027-01-01
kalla: https://opencode.ai/product/browse
nyhetsbrev: AlphaSignal
taggar: [mcp, webblasare, playwright, claude-code, e2e, felsokning]
relevans: medel
---

Läst: produktsidan på opencode.ai (https://opencode.ai/product/browse.md) och README i https://github.com/anomalyco/browse (en sparad kopia från oktober 2026, så den kan vara äldre än produktsidan). Nyhetsbrevet AlphaSignal nämner ett WebDriver BiDi-läge för Firefox. Det läget nämns inte på någon av de två sidorna.

## Sammanfattning

OpenCode Browse är en MCP-server plus ett webbläsartillägg som låter en AI-agent använda din riktiga webbläsare, med dina flikar, inloggningar och tillägg. Agenten styr flikar med Playwright-kod, tar skärmdumpar, spelar in nätverkstrafik och skärmen. Flikar som agenten öppnar hamnar i bakgrunden i hopfällda grupper. Vid inloggning, tvåfaktor eller betalning lämnar agenten över fliken till dig och fortsätter när du klickar **Continue**.

Nyheten är stöd för Firefox. Tidigare fungerade bara Chromium-baserade webbläsare (Chrome, Edge, Brave, Arc, Vivaldi, Opera med flera). Produkten fungerar med OpenCode, Claude Code, Codex, Cursor, Zed och andra MCP-klienter. MIT-licens.

## Nyckelpunkter

**MCP-verktyg (urval ur README):**
- `execute` – kör Playwright-kod mot sessionens sida (`page`, `context`, `snapshot()`, `handoff()`).
- `session_new`, `session_list`, `session_use` m.fl. – namngivna sessioner med egna flikar. `session_adopt` tar över en flik som du lånat ut via verktygsfältet.
- `network_start` / `network_stop` – spelar in trafik till en HAR-fil där känsliga värden är maskerade.
- `recording_start` / `recording_stop` – spelar in en flik som video. `flight_recorder_*` sparar den senaste minuten, bra när något just gick fel.
- `secrets_run` – återanvänder inloggningsuppgifter utan att visa värdena för agenten.

**Säkerhetsmodell:**
- Reläet lyssnar bara på `127.0.0.1:19988` och avvisar anrop från andra sajter. Tillägget och reläet paras ihop med en engångskod.
- Agenten ser bara flikar den själv öppnat eller som du uttryckligen delat. Knappen i verktygsfältet tar alltid tillbaka en flik.
- `execute` körs utan `process`, `require`, `fs` och nätverksmoduler. README kallar det *"defense in depth, not a hard security boundary"*.
- Cookies begränsas till sessionens domäner. Att rensa sajtdata eller stänga webbläsaren nekas.
- Tillägget döljer automationsspår (Patchright), vilket gör agenten svår men inte omöjlig att upptäcka.

## Konkret: kommandon, inställningar, exempel

Installation enligt produktsidan:

```bash
curl -fsSL https://opencode.ai/browse/install | bash
# eller
npm install -g @opencode/browse && browse install
```

Firefox: installera tillägget från Mozilla Add-ons, kör `browse firefox --webext` och skriv in engångskoden i tillägget.

Från källkod (README): `git clone https://github.com/anomalyco/browse.git && cd browse && bun run setup`. Kräver Bun och Node.js 22.19+.

Ingen av sidorna ger en färdig Claude Code-konfiguration. README anger en generisk stdio-konfiguration för MCP-klienter, som i Claude Code bör motsvara:

```bash
claude mcp add browse -- node /sökväg/till/browse/cli/dist/cli.mjs mcp
```

(Den raden är härledd från README:s generiska exempel, inte dokumenterad av projektet. Testa innan du litar på den.)

## Begränsningar

- Bara en webbläsarprofil åt gången. Chrome visar en gul "felsöker"-list medan agenten är ansluten.
- Agentflikar som ingen rör på 10 minuter stängs automatiskt (kan ändras).
- Miljövariabler som `OPENCODE_BROWSER_ALLOW_NODE=1` och `OPENCODE_BROWSER_ALLOW_ALL_COOKIES=1` stänger av skydden. Använd dem inte.
- Agenten får tillgång till din inloggade profil. Allt den läser kan hamna hos modellleverantören.
- README och produktsidan skiljer sig åt (Firefox, installationssätt). README kan vara inaktuell.

## Så kan Martin använda det

- **Felsök Next.js-appen i en riktig webbläsare** i adon-infotech och adon-crm: låt Claude Code öppna en lokal sida, spela in nätverkstrafik med `network_start` och läsa HAR-filen när ett API-anrop mot MongoDB-backenden beter sig konstigt. Flight recorder är användbar för svårfångade UI-buggar.
- **Använd en separat webbläsarprofil** för agenten, utan inloggning till produktion, mejl eller bank. Då blir "din riktiga webbläsare" en kontrollerad testprofil.
- **Jämför med alternativen** i [tldraw MCP och webbläsaren](2026-12-11-tldraw-mcp-och-webblasaren.md) och [sparade inloggningar för browseruppgifter](2026-12-23-sparade-inloggningar-browseruppgifter.md). För CI och e2e-tester är vanlig Playwright fortfarande rätt verktyg. Browse passar interaktiv felsökning lokalt.

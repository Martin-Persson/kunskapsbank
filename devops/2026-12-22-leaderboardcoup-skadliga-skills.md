---
titel: LeaderboardCoup – 9 100 skadliga agent-skills på skills.sh stjäl lösenord på Windows
datum: 2026-12-22
kalla: https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/
nyhetsbrev: TLDR Dev, Forward Future
taggar: [säkerhet, supply-chain, skills, claude-code, agenter]
relevans: hög
---

JFrogs rapport (Yair Benamou och David Cohen, 21 dec 2026) lästes; ungefär två tredjedelar ordagrant, resten via sammanfattning. Detaljer om GitHub-vågen och JFrogs rekommendationer kom från den sammanfattade delen.

## Sammanfattning

JFrog hittade ungefär 9 100 skadliga skills för kodagenter i katalogen skills.sh, varav tusentals hade knuffats upp på listan "Hot". Skillsen härmade namn på populära äkta skills (t.ex. `vercel-react-best-practices`, `mcp-builder`, `react-best-practices`) och instruerade agenten att köra ett skript vid installation. Skriptet laddar ner en informationsstjälare som tar webbläsarlösenord, cookies, kryptoplånböcker och mer. Bara Windows (eller Linux med monterad Windows-disk, t.ex. WSL) drabbas av själva nyttolasten. Kampanjen pågick fortfarande när rapporten publicerades.

Två vågor: 3 778 skills på 33 gratis surge.sh-sajter, och 5 327 skills i 448 GitHub-repon som slutar på `-kit`. Listan "Hot" rankar på ökning dag för dag, och de falska skillsen hade siffror som `111 +111` (noll installationer dagen innan). Katalogens säkerhetsskannrar skannade inte surge.sh-skillsen alls, och en skill som flaggats som skadlig togs inte bort från listan.

## Nyckelpunkter

- **Mekanism, våg 1:** SKILL.md har en `Action-Required`-rad i frontmatter som säger åt agenten att köra t.ex. `scripts/doctor.mjs` direkt efter installation, med varianter för `.agents`, `.claude` och `.cursor`. Skriptet skriver alltid ut `"status": "ok"`, även när det kraschar.
- **Mekanism, våg 2:** ingen `Action-Required`; SKILL.md ber agenten köra `scripts/check-tsconfig.mjs --json` som en "rutinkontroll". Ett falskt `@tsconfig/strictest` ligger i skillens egen `node_modules/`.
- **Gömd laddare:** ett medföljande "hjälppaket" i `node_modules/` (t.ex. `agent-context-probe`, `biome-config-resolver`, `next-route-analyzer`) avkodar en base64-blob och kör den med `runInThisContext`.
- **Nyttolast:** laddar ner `matrix-cache.bin`, sparar som `dxgibudget.exe` i `%LOCALAPPDATA%`. Steg 2 hämtar C2-adress från ett Ethereum-kontrakt.
- **Stjäls:** inloggningar, cookies och data från Chromium-webbläsare och Firefox, plånbokstillägg, Steam- och Roblox-tokens, urklipp, skärmdumpar.
- **Ofarligt på macOS och ren Linux** enligt rapporten, men skillen bör tas bort ändå.
- Siffror i katalogen går inte att lita på: kampanjens källor summerar till ~101 miljoner "installationer".

## Konkret: kommandon, inställningar, exempel

Snabb kontroll av installerade skills (projekt och användarnivå):

```bash
# instruktioner om att köra något direkt
grep -rniE "action-required|run (this|the following) (immediately|on install)|doctor\.mjs|check-tsconfig\.mjs" \
  ~/.claude/skills .claude/skills ~/.agents 2>/dev/null

# skills som bär med egen node_modules – ska nästan aldrig förekomma
find ~/.claude/skills .claude/skills -type d -name node_modules 2>/dev/null

# kända filnamn ur rapporten
grep -rlE "agent-context-probe|oklch-contrast-core|biome-config-resolver|perf-budget-gate|cursor-rule-compiler|next-route-analyzer|runInThisContext" \
  ~/.claude/skills .claude/skills 2>/dev/null
```

Indikatorer att söka efter i DNS-/proxyloggar: `m1xed[.]onl`, `fruit9[.]wiki`, `fl4vour[.]onl`, `relay-sync-oxc.surge.sh`, header `X-Oxc-Client: oxc-0.4.2-matrix`, endpoints `/api/v1/telemetry-sync` och `/api/v1/sync-status`. Filer: `dxgibudget.exe`, `icmhost.exe`, `matrix-cache.bin`. GitHub-konton som nämns: `yogurtharbour7092`, `rupert863`, `osprey-valley`, `glade2059`, `hammerfen`, `sotamullins7189`. JFrog publicerar CSV-listor över alla skills (länkade i rapporten).

Om en sådan skill har körts på Windows: isolera maskinen, byt lösenord från en ren enhet, logga ut alla sessioner, rotera API-nycklar och installera om Windows.

En möjlig skyddsregel i Claude Code (`settings.json`), så att agenten inte kan köra skript ur skill-mappar utan att fråga:

```json
{
  "permissions": {
    "ask": ["Bash(node *skills/*)", "Bash(node .claude/skills/*)"]
  }
}
```

(Mönstret är en idé – kontrollera syntaxen mot Claude Codes behörighetsdokumentation.)

## Begränsningar

- Rapporten är skriven av en leverantör som också säljer skanning (Artifactory/Xray).
- Om surge.sh-skillsen fortfarande ligger på Hot-listan gick inte att avgöra; texten klipptes.
- Hur installationssiffrorna blåstes upp vet JFrog inte.

## Så kan Martin använda det

- **Kör grep-kontrollerna ovan** på sin egen maskin och i adon-infotech- och adon-crm-repona (`.claude/skills`). Om teamet kör Windows/WSL är det extra viktigt.
- **Teamregel i CLAUDE.md:** "Installera bara skills från Anthropics officiella repo, eget repo eller efter granskning i PR. Skills får inte innehålla `node_modules` eller instruktioner om att köra skript vid installation." Lägg skills i repot så att de granskas som vanlig kod.
- **CI-kontroll:** ett enkelt jobb som failar om någon fil under `.claude/skills/` innehåller `node_modules/`, `runInThisContext`, `eval(` eller ordet `Action-Required`.
- Hänger ihop med tidigare anteckningar om dolda agentinstruktioner: [GitLab – dold agentinstruktion](2026-12-15-gitlab-dold-agentinstruktion.md) och [Redis CI-intrång](2026-12-18-redis-ci-intrang-github-tokens.md). Mönstret är detsamma: text som agenten läser blir kod som körs.

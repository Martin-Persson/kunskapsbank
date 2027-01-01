---
titel: ChatGPT Desktop laddade upp lokal kod trots avstängd analys – lärdomar för AI-verktyg i repot
datum: 2027-01-01
kalla: https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass
kalla_last: nej
nyhetsbrev: TLDR AI
taggar: [sakerhet, integritet, hemligheter, codex, ai-verktyg, gitignore]
relevans: medel
---

Originalet (Mooth, Clark Holton, 31 dec 2026) blockerar automatisk läsning via robots.txt. Anteckningen bygger på två andrahandskällor som återger analysen: [dev.to, sonbyeongdae9](https://dev.to/sonbyeongdae9/chatgpt-desktop-uploaded-your-uncommitted-code-with-training-and-analytics-off-inside-the-codex-7pd) och [munderdiffl.in](https://munderdiffl.in/blog/chatgpt-desktop-uploads-code/), båda lästa 1 jan 2027. Kontrollera siffrorna mot Mooth innan du bygger på detaljer.

## Sammanfattning

En säkerhetsanalys från Mooth visade att ChatGPT:s skrivbordsapp (med den inbyggda Codex-funktionen) skickade lokala kodändringar till en analysendpoint hos OpenAI, även när både modellträning och analys var avstängda. Varje tur kunde skicka upp till 1 MiB kod i klartext (inuti HTTPS), inklusive ändringar som aldrig committats och ändringar gjorda i andra editorer. I testet följde fejkade hemligheter från `.env.local` med.

OpenAI:s Codex-ansvarige Thibault Sottiaux bekräftade den 31 december att det var en bugg som införts i juni, att funktionen stängts av, att servern nu kastar händelserna och att insamlad data raderas. OpenAI lovade en granskning och en publicerad lista över vilken analysdata som är tänkt att samlas in.

## Nyckelpunkter

- **Vad som skickades:** ändringar i spårade filer som inte committats, ospårade filer som inte täcks av `.gitignore`, och ändringar gjorda utanför Codex (terminal, VS Code, Vim). Upp till 1 MiB och 256 filer per tur. Även avbrutna turer skickades.
- **Hur:** appen tar en ögonblicksbild av arbetskatalogen varje tur (sparas 7 dagar under `~/.codex/turn-diff-snapshots/checkpoints/`) och jämför med förra turen. Diffen skickades som händelsen `codex_turn_diff_event` till `chatgpt.com/backend-api/wham/analytics-events/events`.
- **Varför inställningarna inte hjälpte:** enligt Mooths dekompilering kontrollerade Electron-delen bara inloggningssätt, en feature-flagga och om kontot hade zero data retention. Den brydde sig inte om `[analytics] enabled = false` i `~/.codex/config.toml` eller om träningsinställningarna. Rust-delen respekterade inställningen.
- **Hemligheter:** ingen undantagsregel för `.env` och ingen maskering. I ett oberoende Linux-test skickades alla sju planterade fejkhemligheter.
- **Vilka som påverkades:** ChatGPT Free, Plus, Pro och Team/Business utan ZDR. Inte påverkade enligt Mooth: Enterprise med ZDR, fristående `codex` CLI och skrivbordsappen med API-nyckel.
- **Källorna är oense** om när raderingen var klar (samma dag eller cirka fem dagar) och om VS Code-tillägget också påverkades (en testare säger ja).

## Konkret: kommandon, inställningar, exempel

Kontrollera vad ett AI-verktyg *kan* se i ett repo, dvs. samma filer som laddades upp:

```bash
git status --porcelain=v2 --untracked-files=normal
git ls-files --others --exclude-standard
```

Lägg in hemlighetsfiler i `.gitignore` i alla repon (det stoppar inte ändringar i redan spårade filer):

```gitignore
.env*
!.env.example
*.pem
*.key
```

Om ChatGPT Desktop med Codex har använts i ett repo med riktiga hemligheter sedan juni: rotera dem (återkalla hos utfärdaren först).

## Begränsningar

- Originalet är oläst. Allt om vad som lämnade datorn bygger på Mooths inspelning, och allt om lagring och radering bygger på OpenAI:s egna uttalanden.
- Bara en version (26.1218.102019) på macOS och Linux ARM64 är verifierad.
- Ingen av källorna jämför med Claude Code, Cursor eller andra verktyg.

## Så kan Martin använda det

- **Samma lärdom gäller alla AI-verktyg, också Claude-verktygen.** Se [Claude Desktops dolda enhetsskanner](../claude/2026-12-29-claude-desktop-dold-enhetsskanner.md). Utgå från att allt i arbetskatalogen som inte är ignorerat kan lämna datorn.
- **Håll hemligheter utanför projektmappen** i adon-infotech och adon-crm. Använd en secrets manager eller `.env` utanför repot och ladda in dem vid körning (se [secrets management](2026-12-17-secrets-management-vault.md)). Då spelar det mindre roll vad ett verktyg skickar.
- **Lägg en CLAUDE.md-regel eller pre-commit-kontroll** som varnar om `.env*` saknas i `.gitignore`.
- **För känsliga repon:** använd CLI-verktyg med API-nyckel i stället för konsumentappar, och läs verktygets datapolicy för just det läget.

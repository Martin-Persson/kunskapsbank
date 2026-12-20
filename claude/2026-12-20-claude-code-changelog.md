---
titel: Claude Code changelog vecka 51 (2.1.347–2.1.353) + Claude Platform
datum: 2026-12-20
kalla: https://code.claude.com/docs/en/changelog
nyhetsbrev: Claude Code changelog
taggar: [claude-code, changelog, code-review, auto-mode, behörigheter, hooks, mcp, skills, subagenter, claude-p, claude-platform]
relevans: hög
---

## Sammanfattning

Sju Claude Code-releaser kom 14–18 december 2026: **2.1.347** (14 dec), **2.1.348** (15 dec), **2.1.349**, **2.1.350** och **2.1.351** (16 dec), **2.1.352** (17 dec) och **2.1.353** (18 dec). 2.1.350 och 2.1.351 innehöll bara buggfixar. Därtill kom flera poster i den samlade changelogen på claude.com, varav två har ett datum som Martin behöver komma ihåg: **5 januari 2027** (proxyregler för `/v1/messages`) och **16 februari 2027** (auto mode kräver serverkontroller).

Det viktigaste för Martins vardag:

- **`/code-review --stack`** (2.1.352): granskar en gren plus grenarna den bygger på, och `--comment` lägger varje fynd på rätt PR. I `claude -p` döljs nu småfynd som standard; `--include-nits` och `--include-pre-existing` tar tillbaka dem.
- **`/eval-builder`** (beta, betalplaner, 2.1.347): testar `/code-review` mot gamla PR:er. Ett sätt att mäta om din `REVIEW.md` faktiskt gör granskningen bättre.
- **Deny/ask-regler på en enskild MCP-parameter** (2.1.352), t.ex. `mcp__github__create_pull_request(repo:acme*)`.
- **Auto mode ser dina block-regler** (2.1.353): `permissions.deny`, `autoMode.soft_deny` och `autoMode.hard_deny` vägs in. Auto mode stoppar dessutom vissa rekursiva borttagningar även när en ask-regel täcker dem (2.1.352).
- **`MEMORY.md` är inte längre strikta instruktioner** (2.1.348). Strikta regler ska ligga i `CLAUDE.md`.
- **Skills från MCP-servrar är GA** (2.1.353, och på för Pro/Max/Ultra enligt claude.com).
- **MCP events** (opt-in-beta för Pro/Max/Ultra) kom i 2.1.349. Se [MCP events-anteckningen](2026-12-16-mcp-events-claude-code.md).
- **Röstsamtal i Claude Code** (beta, webb och desktop, 15 dec) är nu bekräftat i officiella changelogen. Se [Quick write och röstdiktering](2026-12-18-quick-write-och-rostdiktering.md).

## Nyckelpunkter

**Kodgranskning och CI (`claude -p`)**
- `/code-review --stack` och `--comment` (2.1.352).
- I `claude -p` och VS Code, på Opus 5.5 och Fable under max effort, visas bara viktigare fynd. `--include-nits` och `--include-pre-existing` visar resten (2.1.352).
- `claude -p --output-format json` får fältet `earlier_results` med svar från tidigare varv när bakgrundsarbete startar ett nytt varv (2.1.353).
- `claude -p` kunde ge tomt resultat efter fallback-modell (fixat 2.1.353) och höll ibland bara sista delen av svaret (fixat 2.1.352).
- `claude -p` fortsätter inte längre efter att en managed hook misslyckats; varning på stderr (2.1.348–2.1.349).
- `claude -p` avslutar efter ett nytt försök vid vissa 400-fel och stänger av valfria API-funktioner tills `/clear` (2.1.347). Plan mode i `claude -p` slösar färre varv.
- `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` stänger av bakgrundsuppgifter (2.1.352).
- `/eval-builder` (beta) testar `/code-review` på tidigare PR:er (2.1.347).

**Behörigheter och auto mode**
- Regler per MCP-parameter: `mcp__github__create_pull_request(repo:acme*)` (2.1.352).
- Auto mode läser `permissions.deny`, `autoMode.soft_deny`, `autoMode.hard_deny` (2.1.353).
- Efter ett auto mode-block visas Claudes beskrivning av kommandot, och Claude kan fortsätta efter en prompt (2.1.347, 2.1.353).
- Nya kortkommandon i behörighetsfrågor: `Ctrl+X Y` tillåt alltid, `Ctrl+X O` tillåt för sessionen/en gång, `Ctrl+X D` neka (2.1.347–2.1.353).
- Bash-frågan för t.ex. `rm -rf build` visar vilken mapp kommandot körs i (2.1.353). `rm` mot hemkatalogen eller disken blockeras med varning (2.1.347).
- `find` med både `-prune` och `-delete` nekas (2.1.353).
- **Brytande:** allow-regler som `Bash(rm *)` täcker inte längre `xargs` (2.1.347).
- Auto mode kan tillåta ett kommando med pipes eller `&&` för hela sessionen (2.1.348).
- Fix: auto mode blockerade `package.json`-redigeringar när en `PreToolUse`-hook nämnde filen (regression från 2.1.346, fixat 2.1.349).
- `disableAllHooks`, `disableSkillShellExecution` och `"skipWebFetchPreflight": false` i användarinställningar går nu före projektets `.claude/settings.json` (2.1.353).

**Hooks**
- `UserPromptSubmit`-hooks får `attachments` (bilder och dokument, med sökväg per bild) (2.1.348).
- `mcp_tool`-hooks blockerar den skyddade åtgärden om serverkopplingen tappas; `"onFailure": "continue"` släpper igenom (2.1.353).
- `SubagentStop`-hooks kan nu stoppa en subagent som rapporterar via `SubagentHandback` (gräns via `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`) (2.1.353).
- `SessionStart`-hooks lade till dubbla rader i `CLAUDE_ENV_FILE` vid resume (fixat 2.1.347).

**Subagenter och skills**
- `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` (standard 64, eller 32 med högst 4 GB minne) (2.1.349).
- Fix: subagenter kunde inte skriva `.md`-filer som hette report, summary, findings eller analysis (2.1.347). Relevant om granskningsagenten i /kort-flödet skriver en rapportfil.
- Fix: subagenter kunde inte stoppa sina egna bakgrundsagenter (2.1.347).
- Fix: skills med `context: fork` returnerade bara "Skill execution completed" (2.1.349).
- **Skills-argument:** `$N` är nu en siffra, så `$20` i text skrivs inte över. Använd `$ARGUMENTS[10]` för senare positioner (2.1.347).
- `!`-skalrader i skills med pipade argument lämnas åt Claude (2.1.349).

**MCP**
- MCP events (opt-in-beta) (2.1.349). Skills från MCP-servrar GA (2.1.353).
- En MCP-server tappade alla verktyg om ett verktyg var felformat (fixat 2.1.349). HTTP-MCP-servrar tappade verktyg efter kort nätavbrott (fixat 2.1.348).
- `/logout` ber MCP-servrar återkalla inloggningar (2.1.347). MCP tasks fungerar i forks (2.1.347).
- Inbyggt Claude Platform-plugin med API-dokumentationen i interaktiva sessioner; stängs av i `/plugin` (2.1.349).

**Inställningar, minne och brytande ändringar**
- `MEMORY.md` behandlas inte längre som strikta instruktioner (2.1.348).
- Med `CLAUDE_CONFIG_DIR` satt laddas inte `~/.claude`-instruktioner; lägg till `@~/.claude/CLAUDE.md` (2.1.347).
- Plugins i `enabledPlugins` som inte är installerade kräver `plugin install` eller `/reload-plugins` (2.1.349).
- Sandbox: blockerade sajter failar direkt; skalets startfiler körs i en tom mapp, så projektalias laddas inte – sätt `env` i inställningarna i stället (2.1.349).
- Från **5 januari 2027** skickar betalabonnemang bakom proxy eller egen CA vissa anrop till `/v1/messages/`-sökvägar; proxyregler ska matcha prefixet `/v1/messages` (2.1.352).

**Buggar som kan ha påverkat Martin**
- Unicode-escapes som `\u00e9` gjordes om till tecken i filer, redigeringar och kommandon (fixat 2.1.349). Relevant för svenska strängar i TS-kod och JSON.
- `$PWD` i alias med dubbla citattecken blev `/` (fixat 2.1.349).
- En återupptagen session kunde köra om ett kommando eller en redigering efter krasch (fixat 2.1.349).
- `/rewind` kunde skriva över filer efter `/resume` (fixat 2.1.353).
- `claude purge` raderade delat minne och andra projekts sessioner (`my_app` vs `my-app`) (fixat 2.1.352–2.1.353).
- `gh` 2.103+ loggades ut efter tokenförnyelse; uppdatera till `gh` 2.104+ om `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` är på (2.1.348).

**Övrigt**
- `/desktop` och `claude --desktop` lämnar över sessionen till Claude Desktop (2.1.347).
- Mindre CPU per varv, särskilt med många behörighetsregler (2.1.353). Snabbare start med många plugin-skills (2.1.349).
- Korta PDF:er öppnas direkt; långa läser de första 10 sidorna (2.1.347).
- `/claude-api`-skillen täcker Rust (2.1.352). Se [Rust-SDK](2026-12-17-claude-rust-sdk.md).

## Claude Platform och claude.com-changelogen (14–19 dec)

- **Auto mode ändras 16 februari 2027:** då krävs serverbaserade säkerhetskontroller. Minimiversioner: Claude Code 2.1.345, Claude Desktop 19.9903.1, Agent SDK 0.3.345 (TS) / 0.2.192 (Python), GitHub Actions `@v1` eller v1.0.298. `CLAUDE_CODE_AUTO_MODE_SERVER=0` slutar fungera. Gateways måste skicka anrop och svar oförändrade. ([källa](https://claude.com/changelog/auto-mode-changes-february-16))
- **Bilder från MCP-verktyg i Messages API** (beta, 18 dec): när ett verktyg på en fjärr-MCP-server returnerar en bild skickar MCP-connectorn bilden till Claude, i stället för en textrad. Kräver beta-headern `mcp-client-2026-11-21` som enda MCP-header. ([källa](https://claude.com/changelog/mcp-tool-images-on-the-messages-api))
- **Röstsamtal i Claude Code** (beta, 15 dec): webb och desktop, Pro/Max/Ultra/Team. ([källa](https://claude.com/changelog/voice-conversations-in-claude-code))
- **SSH-sessioner i Claude Desktop GA** (15 dec): kör Claude Code på en egen fjärrmaskin från Code-fliken. ([källa](https://claude.com/changelog/ssh-sessions-in-claude-desktop-are-generally-available))
- **Self-hosted Agent Proxy** (beta, Team/Enterprise, 18 dec) – inte relevant för Martin.

## Konkret: kommandon, inställningar, exempel

```bash
# Granska en stackad gren och kommentera på respektive PR
/code-review --stack --comment

# CI: visa även småfynd och befintliga problem
claude -p "/code-review" --include-nits --include-pre-existing

# Testa granskningen mot gamla PR:er (beta)
/eval-builder
```

```jsonc
// .claude/settings.json – exempel på parameterstyrda MCP-regler och auto mode-block
{
  "permissions": {
    "deny": [
      "mcp__github__merge_pull_request",
      "mcp__github__create_pull_request(repo:*-prod*)"
    ]
  },
  "autoMode": {
    "hard_deny": ["Bash(git push --force*)"]
  }
}
```
(Exakt syntax för `autoMode.hard_deny`/`soft_deny` är inte visad i changelogen – kontrollera i docs innan du använder den.)

## Begränsningar

- Changelogen för 2.1.347 lästes inte i sin helhet (buggfixlistan klipptes), och en kort del av 2.1.349 saknades.
- Inga releaser daterade 19–20 dec fanns när sidan lästes.
- Anteckningen sammanfattar; kontrollera flaggnamn mot källan innan något byggs på dem.

## Så kan Martin använda det

- **CI-granskningen:** om CI-jobbet kör `/code-review` via `claude -p` blev det tystare 17 dec. Bestäm om du vill ha `--include-nits` eller inte – annars kan det se ut som att granskningen blivit sämre. Kör `/eval-builder` på 5–10 gamla PR:er i adon-crm för att se om `REVIEW.md` hjälper.
- **/kort-flödet:** flytta eventuella strikta regler från `MEMORY.md` till `CLAUDE.md`. Kontrollera att granskningsagenten inte skriver till en fil som heter `report.md`/`summary.md` med en äldre version, och använd `Bash(xargs *)`-regel om flödet förlitade sig på att `Bash(rm *)` täckte xargs.
- **Deny-listan per MCP-parameter:** lägg in en regel som hindrar agenten från att skapa PR mot fel repo eller merga via GitHub-MCP – en billig spärr som passar [omtänkta best practices](2026-12-17-omtankta-claude-code-best-practices.md).
- **Kalender:** säkerställ före 16 feb 2027 att GitHub Actions-jobben använder `anthropics/claude-code-action@v1` (eller ≥ v1.0.298) och att `CLAUDE_CODE_AUTO_MODE_SERVER=0` inte står någonstans.
- **Svenska tecken:** om du sett konstiga `é`/`ö` i genererade filer runt 14–16 dec kan `\u`-buggen vara förklaringen; uppdatera och kör om.

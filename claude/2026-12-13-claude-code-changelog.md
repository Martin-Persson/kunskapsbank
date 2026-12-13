---
titel: Claude Code changelog vecka 50 (2.1.339–2.1.346) + Claude Platform
datum: 2026-12-13
kalla: https://code.claude.com/docs/en/changelog
nyhetsbrev: Claude Code changelog
taggar: [claude-code, changelog, hooks, subagenter, skills, mcp, sandbox, auto-mode, plugins, claude-platform]
relevans: hög
---

## Sammanfattning

Fem Claude Code-releaser kom 7–11 december 2026: **2.1.339** (7 dec), **2.1.340** (8 dec), **2.1.341** (9 dec), **2.1.345** (10 dec) och **2.1.346** (11 dec). Totalt runt 280 buggfixar. Mycket rör företagsadmin, self-hosted runners och Bedrock/Vertex/Foundry, vilket Martin kan hoppa över. Det som påverkar hans vardag är:

- **Plan mode blir självständigare** (2.1.345): Claude avgör själv om Explore- och Plan-agenterna ska användas och föreslår plan mode bara när angreppssättet är oklart.
- **Frågor stoppar resten av svaret** (2.1.345): när Claude ställer en fråga körs inte andra åtgärder som planerats i samma svar. Bra för /kort-flödet – inga halvfärdiga steg efter en fråga.
- **Hooks får mer kontext** (2.1.345): tool-, permission- och Stop-hooks får `model` och `context_window.context_window_size`. Asynkrona hooks som avslutar med kod 2 skickar nu sitt meddelande till Claude.
- **Auto mode stramas åt** (2.1.340–2.1.346): godkännanden från hooks i skills/kommandon/agenter ignoreras, sandboxad Bash granskas som andra kommandon, och Claudes egna ändringar i hook-skript kontrolleras.
- **Accept edits frågar före varje `mv`** (2.1.340): headless-, bakgrunds- och schemalagda körningar behöver en allow-regel, t.ex. `Bash(mv *)`.
- **Sandboxen läser inte längre sparade SSH- och molninloggningar** som standard (2.1.341).
- **Subagenter och skills:** subagenter avslutas inte längre i förtid efter att ha startat en Monitor; skills med `context: fork` rapporterar fel när agenten når `maxTurns`; subagenter väljer mer sällan en dyrare modell än sessionens utan att bli ombedda (2.1.339).
- **`/workflows`:** tryck `p` för att återuppta ett misslyckat eller stoppat workflow – klara agenter körs inte om (2.1.345).

## Nyckelpunkter

**Kommandon och UI**
- `/release-notes` heter nu `/changelog` (gamla namnet fungerar).
- `claude login`/`claude logout` pekar nu på `claude auth login`/`claude auth logout`.
- `/effort` utan nivå öppnar modellväljaren (2.1.339).
- Flervalsfrågor tar emot fritext på alla alternativ (2.1.339).
- Behörighetsfrågor väntar medan du har ett osänt meddelande – skicka, rensa eller göm det med Ctrl+S först (2.1.339).
- Nya plugins laddas i öppna sessioner utan `/reload-plugins`; `/plugin install namn@marketplace` installerar direkt på användarnivå (2.1.339).
- Automatiska sessionstitlar beskriver målet med arbetet (2.1.345).
- Agents-vyn behåller klara agenter i upp till 4 timmar (tidigare 1) (2.1.341).

**Hooks**
- `model` och `context_window.context_window_size` i hook-indata (2.1.345).
- Bakgrundshooks rapporterar fel (2.1.345).
- Stop-hooks får inte längre föregående turs svar i `last_assistant_message` när en tur slutar utan text (2.1.339).
- Varning för hooks som ändrar verktygsindata (2.1.339).

**MCP**
- `claude mcp get` visar hemliga headers/env som `[REDACTED]` (2.1.346).
- Bakgrunds-MCP-resultat över 50 000 tecken sparas till fil; verktyget kan höja gränsen med `anthropic/maxResultSizeChars` (2.1.346).
- MCP-servrar hoppas inte längre över i upp till 15 min efter en rättad inställning (2.1.345).
- Ny flagga `--callback-port` för MCP-inloggning när leverantören bara accepterar en port (2.1.341).

**`claude -p` / headless (relevant för CI-granskning och schemalagda uppgifter)**
- Avslutar med status 1 när en skill eller ett kommando inte kan bygga sin prompt (2.1.346).
- `timeout` över 10 minuter stoppar inte längre i förtid (2.1.346).
- Stoppar innan den fortsätter en session från ett annat konto; `--allow-account-switch` eller `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` (2.1.341).
- `/code-review` följer `REVIEW.md` i molnsessioner (2.1.341).
- Schemalagda uppgifter körs inte längre i flera sessioner samtidigt (2.1.341) och hoppar inte över körningar efter resume (2.1.339).

**Prestanda och övrigt**
- Startprompten syns upp till 2 s snabbare (2.1.345).
- Parallella subagenter väntar inte på långsam `git status` (2.1.345).
- Compaction och `/rewind` skriver sammanfattningen direkt utan utkast (2.1.341).
- Claude Code hänger inte när git inte svarar (2.1.340); worktrees tas inte bort direkt efter att arbete sparats i dem (2.1.339).
- `CLAUDE.md`-importer fungerar när ett komma eller en punkt följer sökvägen (2.1.339).
- Skills, kommandon och agenter med frontmatter över 64 KB laddas inte; `/status` visar filen (2.1.340).
- Haiku 5.5 i `/model` på Bedrock/Vertex/Foundry (2.1.339).

**Claude Platform samma vecka** (från plattformens release notes via Releasebot; ej läst i original)
- 9 dec: **Async tools** på Messages API – se [egen anteckning](2026-12-13-async-tools-messages-api.md). Managed Agents får async tools (beta) och egna behörighetspolicyer för custom tools (`auto` / `always_ask`).
- 10 dec: Message Batch-anrop skapar OpenTelemetry-spans `anthropic.messages.create`; stäng av per batch med en `traceparent`-header utan sampled-flagga.
- 8–9 dec: Workload authorization grants (beta) för Managed Agents mot OAuth-skyddade MCP-servrar – se [WAG](2026-12-10-workload-authorization-grant.md).
- Engineering-bloggen hade inga nya inlägg 6–13 dec (senaste: "Migrating our Messages API to Rust", 25 nov).

## Konkret: kommandon, inställningar, exempel

Allow-regel så att schemalagda/headless körningar inte fastnar på `mv` i accept edits-läge (`.claude/settings.json`):

```json
{
  "permissions": {
    "allow": ["Bash(mv *)"]
  }
}
```

Stop-hook som loggar kontextfönstrets storlek (indatat har nu `model` och `context_window.context_window_size`):

```bash
#!/usr/bin/env bash
# .claude/hooks/log-stop.sh – läser hook-JSON från stdin
jq -c '{model, ctx: .context_window.context_window_size}' >> ~/.claude/stop-log.jsonl
```

Återuppta ett stoppat workflow: öppna `/workflows`, markera det och tryck `p`.

Kolla vad som ändrats sedan sist direkt i terminalen: `/changelog`.

## Begränsningar

- Listan är ett urval; varje release har 44–69 buggfixar och mycket rör self-hosted runner, VSCode och moln-/Enterprise-admin. Läs originalet innan du bygger på en detalj.
- Plattformsdelen kommer från Releasebots sammanställning, inte direkt från Anthropics release notes.
- En version 2.1.338 syntes inte i changelogen; 2.1.342–2.1.344 saknas också i listan som lästes.

## Så kan Martin använda det

- **/kort-flödet:** uppdatera till 2.1.346. Lägg `Bash(mv *)` i allow-listan om flödet flyttar filer i accept edits- eller bakgrundsläge. Ta bort eventuella instruktioner som tvingar fram Explore/Plan-agent i varje session – plan mode avgör det nu själv, vilket passar med [Unhobbling](2026-12-10-unhobbling-agent-harnesses.md).
- **Hooks:** om du har en Stop-hook som postar status till Trello-kortet, lägg till `model` och kontextstorlek i kommentaren – det ger en billig logg över vilka kort som drar mycket kontext.
- **CI-granskningen av PR:er:** `claude -p` avslutar nu med kod 1 när en skill inte kan bygga prompten – låt CI-jobbet faila på det i stället för att tyst godkänna. Lägg en `REVIEW.md` i adon-infotech och adon-crm eftersom `/code-review` nu följer den även i molnet.
- **Sandbox:** om något i flödet använder SSH- eller molninloggningar inifrån sandboxen (t.ex. `git push` via SSH), behöver du `sandbox.filesystem.allowRead` för just de filerna.

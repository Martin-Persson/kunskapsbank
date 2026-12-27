---
titel: Claude Code changelog vecka 52 (2.1.354–2.1.358) + Claude Platform
datum: 2026-12-27
kalla: https://code.claude.com/docs/en/changelog
nyhetsbrev: Claude Code changelog
taggar: [claude-code, changelog, opus-5-6, sonnet-5-6, hooks, subagenter, goal, claude-p, mcp, auto-memory, advisor, claude-platform, resumable-messages]
relevans: hög
---

> Lästa sidor: [Claude Code-changelogen](https://code.claude.com/docs/en/changelog) (alla poster över 2.1.353 ordagrant), [samlade changelogen på claude.com](https://claude.com/changelog?product=claude-code&product=claude-developer-platform) (lagrad kopia 24 dec), [Claude Platforms release notes](https://platform.claude.com/docs/en/release-notes/overview.md) och posten om att [advisorn stängs av](https://claude.com/changelog/claude-code-advisor-turns-off-by-default). Anthropics engineering-blogg hade inga nya inlägg (senaste är från 25 nov).

## Sammanfattning

Fem Claude Code-releaser kom 21–24 december 2026: **2.1.354** (21 dec) är den stora, med Opus/Sonnet 5.6 och knappt hundra buggfixar. **2.1.355** och **2.1.356** (22 dec) och **2.1.357** (23 dec) har bara "bug fixes and reliability improvements". **2.1.358** (24 dec) gäller bara auto mode i Git Bash på Windows.

Det viktigaste för Martins vardag:

- **Opus 5.6 och Sonnet 5.6 blir standard** i Claude Code. Sparade 5.5-val flyttas till 5.6, och **effort och auto-compact börjar om på medium**. Sätt dem igen med `/effort` och `/autocompact` om du vill ha en annan nivå. Se även [lanseringsanteckningen](2026-12-22-claude-opus-5-6-sonnet-5-6.md).
- **`/goal` tar 8 000 tecken** (var 4 000), stoppar tidigare när målet är nått och säger om en gräns som "or stop after 20 turns" avslutade körningen.
- **Subagenter** letar mindre efter omvägar när du nekat ett verktygsanrop, och får veta att filer kan ha ändrats när de återupptas efter en användningsgräns.
- **Hooks:** `mcp_tool`-hooks försöker igen i stället för att blockera (kan alltså köras två gånger); `"onFailure": "block"` ger det gamla beteendet. SubagentStop-ändringen från 2.1.353 är **återställd** – använd en `PreToolUse`-hook på `StructuredOutput` i stället.
- **`claude -p` i CI** fick en lång rad fixar: avslutade innan bakgrundssubagenter rapporterat, avslutade med kod 1 och "No messages returned from query", `--json-schema` rapporterade lyckat trots innehållsfilter, och prompt-cache-missar efter omstart.
- **`/code-review --base <branch>`** granskade fel gren sedan 2.1.349. Fixat.
- **`MEMORY.md` har en laddgräns** på 200 rader eller 25 KB. Nu varnar Claude Code vid start och i `/status` när den överskrids.
- **`/doctor prompt-audit`** granskar sparade minnen och flaggar skrivstilsregler som gör svaren sämre.
- **Experimentella advisorn stängs av 5 januari 2027** i CLI, Desktop och VS Code. Anthropic föreslår en subagent med en annan modell om du vill ha en second opinion.

## Nyckelpunkter

**Modeller (2.1.354)**
- `claude-opus-5-6` och `claude-sonnet-5-6` är standard på de flesta planer, 1M kontext, $4/$20 resp. $2/$10 per Mtok.
- Modell-ID:n i settings behålls; gå tillbaka med `/model claude-opus-5-5`.
- Standard-Opus kräver nu datalagring (om inte organisationen har ZDR). `ANTHROPIC_DEFAULT_OPUS_MODEL` håller kvar 5.5.
- **Brytande:** `sonnet` tillsammans med `CLAUDE_CODE_EXTRA_BODY` som sätter thinking till `disabled` eller `between_tools` ger fel på Sonnet 5.6.
- Skills och kommandon med `model: opus|sonnet|haiku` använder sessionens version av familjen (på Bedrock, Vertex och Foundry).
- Fast mode-sessioner stannar på Opus 5.5 där 5.6 inte kan köra snabbt.

**Nytt (2.1.354)**
- Skicka lokala filer till connectors som stöder det (inte i `-p`); filer från connectors sparas i `connector-downloads` under `~/.claude/projects`.
- Shift+Upp/Ned ändrar effort direkt i terminalen.
- `sandbox.filesystem.ask`: sökvägar som sandlådade kommandon bara får öppna efter godkännande.
- Varning när en konversation återupptas i en terminal medan den fortfarande är öppen någon annanstans.
- `CLAUDE_CODE_HORIZONTAL_SCROLL=0` radbryter breda tabeller och kodblock i fullskärm.
- VS Code: inställningen `claudeCode.systemNotifications` och varning när `DISABLE_PROMPT_CACHING` stänger av cachen.
- Code Review: valfri månadsbudget per repo i admininställningarna.

**Ändrat beteende**
- `/rewind` behåller aktuellt permission mode när du väljer en prompt från före en resume eller `/branch`.
- Plugins från npm kräver npm 7+.
- Managed `PostToolUse`-hooks: ett misslyckat verktygsanrop förblir ett fel även om hooken skriver om utdata.
- @-mentions hoppar över vissa symlänkar som pekar ut ur projektet. Lägg till en `Read`-allow-regel för målet om du behöver dem.
- Raden "Sandbox blocked" ovanför inmatningen är borta; blockerade sajter visas under kommandot.

**Buggfixar som påverkar Martin**
- `claude -p`: kör nu klart bakgrundssubagenter, stoppar dem inte efter 10 minuter vid schemalagd väckning, skriver svar efter SIGTERM/Ctrl+C, och `--json-schema` med `--agent` som har en `tools`-lista ger strukturerad utdata igen.
- Subagenter begränsade till Read/Grep/Glob fick se senaste meddelanden i auto mode (regression sedan 2.1.347).
- CLAUDE.md-importer via länkar till filer utanför projektet hoppades tyst över.
- `/usage` visade 2–3 gånger för höga tokensummor. Siffrorna sjunker nu.
- `/permissions` visade ibland inga av projektets sparade regler.
- `/goal` kunde starta om av sig själv efter Esc. Påminnelser och `/loop` kördes dubbelt med sessionen öppen i två fönster.
- `claude stop`, `attach`, `logs`, `respawn` och `rm` tar fullt sessions-ID från `/status`.

**2.1.358 (24 dec)**
- Windows/Git Bash: auto mode kontrollerar `rm` utan utskrivet mål, t.ex. `cd out && rm -rf *`, i stället för att fråga eller vägra.

**Claude Platform (API)**
- **Resumable Messages** (beta, header `resumption-2026-10-08`, 22 dec): ett svar som stoppar på `max_tokens`, servertimeout eller `pause_turn` kan ge en resumption-token. Klienten skickar tillbaka blocken med token och Claude fortsätter.
- **Thinking titles** (beta, 21 dec): `thinking.display: "titles"` på strömmade anrop med header `thinking-display-titles-2026-12-01` ger rubriker i stället för hela tankesammanfattningen. Användbart eftersom tankesammanfattningar på 5.6 kommer först när resonerandet är klart.
- Ny `stop_reason`: `schema_enforcement_failed` kan i sällsynta fall dyka upp vid structured outputs och strikta verktygsanrop på modeller efter 5.5.
- Sonnet 5.6 har alltid thinking på och standard-effort `medium`.
- Enterprise: kostnads- och användningsrapporter kan ge `null` i `model`, `product` och `context_window` för data från 1 nov.

**Advisor stängs av**
- Från **5 januari 2027** stängs den experimentella advisorn av i Claude Code (CLI, Desktop, VS Code) via Anthropics API och appar. Den kan tills vidare slås på med en miljövariabel som posten inte namnger.

## Konkret: kommandon, inställningar, exempel

```bash
# Kontrollera version och modell efter uppdateringen
claude --version          # ska vara 2.1.358 eller senare
/status                   # visar även varning om MEMORY.md är för stor
/effort high              # effort började om på medium vid bytet till 5.6
/autocompact              # samma sak för auto-compact-fönstret

# Gå tillbaka till 5.5 i en session
/model claude-opus-5-5

# Granska sparade minnen och skrivstilsregler
/doctor prompt-audit
```

```jsonc
// .claude/settings.json – hook som kräver lyckat anrop i stället för retry
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "mcp__github__.*",
        "hooks": [{ "type": "mcp_tool", "onFailure": "block" /* ... */ }] }
    ]
  }
}
```

Exakta fält för `mcp_tool`-hooks: kontrollera i [hooks-docs](https://code.claude.com/docs/en/hooks) innan du använder exemplet.

```text
/goal Implementera kortet enligt planen. Klart när tsc, eslint och vitest är gröna
och PR:en är öppnad. Stoppa efter 30 varv.
```

## Begränsningar

- 2.1.355–2.1.357 har inga detaljer alls ("bug fixes and reliability improvements").
- Den samlade changelogen på claude.com lästes som lagrad kopia från 24 dec; poster 25–27 dec kan saknas.
- Advisorns miljövariabel nämns inte i posten.

## Så kan Martin använda det

- **Kolla effort efter uppdateringen.** Om /kort-flödets byggagent kändes "latare" efter 21 dec är det troligen för att effort började om på medium. Sätt `/effort` uttryckligen, eller ange `effort` i subagentdefinitionerna.
- **CI-granskningen (`claude -p`):** uppdatera till 2.1.358 i workflowen. Flera av fixarna (exit 1 utan meddelanden, bakgrundssubagenter som inte hann rapportera, `--json-schema` med `--agent`) kan ha gett sporadiskt röda eller tomma granskningar. Använder du `/code-review --base main` lokalt har den granskat fel sak sedan 2.1.349.
- **`/goal` i /kort-flödet:** med 8 000 tecken får hela kortbeskrivningen och klart-villkoret plats, och en uttrycklig gräns ("stoppa efter N varv") rapporteras nu tydligt.
- **Kör `/doctor prompt-audit`** och se om `MEMORY.md` är över 200 rader/25 KB i adon-infotech och adon-crm. Allt efter gränsen laddas inte. Flytta strikta regler till CLAUDE.md (se [CLAUDE.md-förslaget](2026-12-20-claude-md-forslag-adon.md)).
- **SubagentStop-hooks:** om du byggde något på 2.1.353-ändringen (t.ex. kontroll av granskningsagentens svar) – flytta till `PreToolUse` på `StructuredOutput`.
- **Använder du advisorn?** Den slutar fungera 5 januari. Ersätt med en granskningssubagent med `model: opus`, vilket /kort-flödet redan har.
- **adon-crm:s AI-funktioner (om de anropar API:t):** Resumable Messages löser långa svar som kapas vid `max_tokens` utan att du behöver bygga egen fortsättningslogik. Hantera även `schema_enforcement_failed` i koden som läser structured outputs.

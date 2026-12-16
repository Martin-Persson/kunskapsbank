---
titel: MCP events i Claude Code (beta) – låt Claude reagera på bygg och andra händelser
datum: 2026-12-16
kalla: https://claude.com/changelog/mcp-event-subscriptions-in-claude-code
nyhetsbrev: TLDR AI
taggar: [claude-code, mcp, events, automation, ci]
relevans: hög
---

Lästa källor: changelog-inlägget (15 dec 2026) och avsnittet "Subscribe to events from an MCP server" i <https://code.claude.com/docs/en/mcp>. Jämförelse med <https://code.claude.com/docs/en/channels-reference>.

## Sammanfattning

Claude Code kan nu **prenumerera på events från MCP-servrar** som erbjuder dem, till exempel att ett bygge blev klart. När eventet kommer kan Claude börja arbeta på det – utan att du behöver fråga. Det är en publik beta och kräver en flagga i miljön. Tidigare fick man polla (be Claude kolla CI igen och igen) eller använda den separata channels-mekanismen.

## Nyckelpunkter

- Kräver Claude Code **v2.1.345 eller senare**.
- Kräver inloggning med claude.ai på **Pro, Max eller Ultra**. API-nyckel och LLM gateway stöds inte.
- Endast **lokal, interaktiv terminalsession** med Code Mode avstängt och feature-flag fetching påslaget.
- Modellen måste stödja auto mode.
- Servern ska vara HTTP eller stdio på MCP-protokollrevision **2026-07-28**, tillagd via `claude mcp add` eller `.mcp.json`. claude.ai-connectors stöds inte ännu.
- Fungerar **inte** i permission modes `bypassPermissions` eller `dontAsk`.
- Prenumerationer hanteras i `/tasks`. De avslutas när Claude Code avslutas, vid `/clear`, och senast efter 30 minuter om Remote Control var på när de skapades.
- Docs varnar: prenumerera bara på servrar du litar på – events kan innehålla prompt injection, och Claude agerar med dina nuvarande behörigheter medan du är borta.

## Konkret: kommandon, inställningar, exempel

Starta med flaggan:

```bash
# macOS / Linux / WSL
CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1 claude

# Om event-verktygen inte dyker upp: stäng av Code Mode och starta ny session
CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1 CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=0 claude
```

```powershell
# Windows PowerShell
$env:CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS = "1"
claude
```

I sessionen:

```text
> Vilka MCP-events kan du prenumerera på?
> Subscribe to build.finished for the main branch
  (godkänn behörighetsfrågan)
> /tasks   → välj prenumerationen → x  för att avsluta
```

Docs beskriver inte hur en MCP-server annonserar events (capabilities, notifikationsformat). Channels-mekanismen är snarlik men separat: där deklarerar servern `capabilities.experimental['claude/channel']` och skickar `notifications/claude/channel`; den är i research preview och kräver allowlist. Anta inte att samma format gäller för MCP events.

## Begränsningar

- Beta – API och krav kan ändras.
- Bara lokala interaktiva sessioner; inte i molnsessioner, CI eller med API-nyckel.
- Inga hooks för events beskrivs, och det står inte om events köas när sessionen är upptagen.
- Kräver servrar som redan stöder protokollrevisionen 2026-07-28 – få gör det ännu.

## Så kan Martin använda det

- **CI-bevakning i stället för polling:** när en MCP-server för GitHub Actions eller Vercel stöder events kan Claude vänta på `build.finished` för en PR-gren och direkt läsa loggen, föreslå fix och köra testerna lokalt. Passar /kort-flödet: starta kortet, pusha, låt Claude reagera på bygget.
- **Ingen `bypassPermissions`:** eftersom funktionen kräver vanliga behörighetslägen blir det naturligt att ha en snäv allowlist i `.claude/settings.json` för det Claude får göra när ett event kommer (läsa loggar, köra tester – inte pusha).
- **Säkerhet:** behandla event-innehåll som opålitlig data (jfr [GitLab-anteckningen](../devops/2026-12-15-gitlab-dold-agentinstruktion.md)). Prenumerera bara på egna eller välkända servrar.
- **Ta det lugnt:** vänta tills en server du redan använder (GitHub, Sentry, Vercel) får stöd. Följ [changelog-RSS:en](2026-12-12-claude-changelog-rss.md) för det.

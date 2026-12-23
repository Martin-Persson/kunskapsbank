---
titel: Claude Projects kan skicka meddelanden till varandra (beta)
datum: 2026-12-23
kalla: https://claude.com/changelog/projects-can-message-each-other
nyhetsbrev: TLDR AI
taggar: [claude-code, projects, multiagent, koordinering]
relevans: medel
---

> Läst: changelog-posten (22 dec) och docs-sidan <https://code.claude.com/docs/en/claude-projects> (främst första halvan ordagrant; vissa detaljer om filgränser och inställningar kommer från en sammanfattad del).

## Sammanfattning

Projects i Claude Code (en långlivad konversation där en "Project coordinator" startar trådar per uppgift, som kör parallellt i molnet) kan nu skicka meddelanden till dina andra projekt. Ett projekt kan alltså be ett annat projekt om svar eller en fix, och svaret kommer tillbaka i konversationen du skickade från. Beta på Pro, Max och Ultra.

## Nyckelpunkter

- **Exempel från docs:** "Tell my Payments API project that the v2 endpoint is live", "Ask my Docs site project which pages still mention the old endpoint", "Send this stack trace to my Mobile app project and ask for a fix".
- **Godkännande:** första meddelandet visas för dig med valen *Allow once*, *Always allow* (de två projekten får prata fritt sedan) eller *Deny*.
- **Stänga av:** Project settings → General → "Let this project and other projects message each other". Det rensar också tidigare *Always allow*.
- **Vad ett projekt är:** en tråd är en egen molnsession med projektets repon, instruktioner (upp till 16 000 tecken), minne (`MEMORY.md`) och varje repos `CLAUDE.md`. Däremot följer inte `.mcp.json` eller hooks/behörigheter i `.claude/settings.json` med – MCP läggs som claude.ai-connectors.
- **Krav:** repon på github.com med Claude GitHub App och push-rätt. Finns i claude.ai/code, desktopappens Code-flik och mobilen – inte i terminal-CLI:t, VS Code eller JetBrains.
- Projects drar plankvoten snabbare än enskilda sessioner; trådar som når gränsen väntar och fortsätter vid återställning.

## Begränsningar

- Beta, kan ändras. Ingen angiven gräns för antal meddelanden.
- Hooks från `.claude/settings.json` gäller inte i molntrådarna – säkerhetsregler som bygger på hooks följer inte med.
- Skiljer sig från cross-session messaging i Claude Code CLI (lokala sessioner, sedan augusti).

## Så kan Martin använda det

- **Två projekt, hållna isär:** ett Project för adon-infotech och ett för adon-crm. Låt dem bara prata när ett gränssnitt mellan dem ändras ("berätta för adon-crm att endpointen X har nytt fält Y") – välj *Allow once*, inte *Always allow*, så att projekten inte börjar blanda ihop sina sammanhang.
- Eftersom hooks inte följer med: lägg viktiga regler i `CLAUDE.md` och i projektets instruktioner, och låt CI vara den hårda kontrollen.
- Passar ihop med [/kort-flödet](../veckor/2026-W51.md): ett projekt per repo som tar emot kort, och meddelanden när ett kort påverkar det andra repot.

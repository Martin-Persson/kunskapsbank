---
titel: Whiteboard – visuell granskning av agentskriven kod, med Claude Code-plugin
datum: 2026-12-19
kalla: https://github.com/devdotfast/whiteboard
nyhetsbrev: TLDR Dev (18 dec, från "Värt att kolla senare")
taggar: [claude-code, plugin, mcp, kodgranskning, diagram, pr-review]
relevans: medel
---

Lästa källor: repots README (<https://raw.githubusercontent.com/devdotfast/whiteboard/main/README.md>) och Better Stacks guide <https://betterstack.com/community/guides/ai/whiteboard-ai-code/> (version 0.0.34). Produktsidan whiteboard.build lästes inte.

## Sammanfattning

Whiteboard är en öppen desktop-app (MIT, byggd på Code OSS, alltså VS Code-basen) för att granska kod som en agent har skrivit. I stället för att läsa en lång diff rad för rad ber man agenten förklara ändringen. Agenten ritar då sekvensdiagram, ER-diagram och annoterade diffar på ett canvas via en SDK/MCP-server. Varje nod är länkad till kodraderna, så ett klick hoppar till koden. Diffen är AST-medveten (skriven i Rust): tester och dokumentation viks ihop och stora funktioner sammanfattas som pseudokod. Det finns också en beslutslogg. Appen är för läsning och navigering, inte redigering.

## Nyckelpunkter

- Arbetsflödet utgår från en git-branch, t.ex. "granska min branch mot main". Ingen direkt GitHub-PR-integration nämns.
- Fungerar med Claude Code via plugin. Codex, Cursor, OpenCode och andra MCP-kompatibla agenter nämns också.
- Delade granskningar uppdateras inte för mottagaren. Man måste dela igen efter ändringar.
- Bäst för ett repo i taget. Granskningar över flera repon stöds dåligt.
- En hostad teamversion är planerad, men allt ska fortsatt gå att självhosta.

## Konkret: kommandon, inställningar, exempel

```bash
# macOS
brew install --cask devdotfast/tap/whiteboard
# (övriga plattformar: installer från https://dev.fast/install)

# Koppla Claude Code (eller via appens välkomstskärm)
claude plugin marketplace add devdotfast/whiteboard
claude plugin install whiteboard@devfast --scope user
# Starta om Claude Code efteråt
```

Exempelprompt i Claude Code:

```
Review my current branch against main and open the result in Whiteboard.
```

Telemetri: Settings → Privacy → avmarkera "Share anonymous usage data". Stäng av den innan känslig kod granskas, eftersom Electrons kraschdumpar kan innehålla processminne.

## Begränsningar

- Tidig version (0.0.x). Källorna är oense om plattformsstöd: README anger macOS, Windows och Linux, Better Stack anger macOS och Fedora.
- Diagrammen är agentens påståenden om koden, inte fakta. De måste verifieras mot koden, och det är just där klicklänkarna hjälper.
- Ersätter inte vanlig PR-review på GitHub. Det är ett komplement för att förstå stora ändringar.

## Så kan Martin använda det

- **Stora agent-PR:er i adon-infotech eller adon-crm:** när Claude Code har gjort en ändring över många filer, kör Whiteboard på branchen före PR:en för att få ett sekvensdiagram över flödet (t.ex. Next.js route handler → service → MongoDB). Det gör det lättare att se om arkitekturen följts innan raderna granskas.
- **ER-diagram vid schemaändringar** i MongoDB-modellerna, så att nya fält, index och relationer syns visuellt i reviewn.
- Passar ihop med studien om agent-PR:er (se `testning/2026-12-18-agent-pr-efter-merge.md`): små PR:er och bra översikt betyder mer än djup radgranskning.
- Installera med `--scope user` så att pluginet inte hamnar i projektrepona. Testa först på ett mindre repo eftersom verktyget är så nytt.

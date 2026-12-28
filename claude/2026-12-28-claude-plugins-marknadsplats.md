---
titel: Claudes plugin-katalog och marknadsplatser – installera, dela i teamet, publicera
datum: 2026-12-28
kalla: https://code.claude.com/docs/en/discover-plugins
nyhetsbrev: AlphaSignal (28 dec, Signals #1)
taggar: [claude-code, plugins, marketplace, skills, mcp, hooks, teaminställningar, säkerhet]
relevans: hög
---

Lästa källor: Claude Code-dokumentationen *Discover plugins* och *Anthropic marketplaces* (code.claude.com), Anthropics instruktion för att skicka in plugins (claude.com/docs/plugins/submit), samt BleepingComputer (27 sep) och Unite.AI (25 sep) om lanseringen. AlphaSignal tog upp katalogen 28 dec som nyhet, men enligt källorna öppnade inlämningsportalen **25 september 2026** och marknadsplatsen blev publik i slutet av september. Det nya i december är snarast att katalogen växt och syns mer. Sidorna om plugin-säkerhet, org-inställningar och `plugin.json`-fälten lästes inte (se Begränsningar).

## Sammanfattning

Ett **plugin** är ett paket som kan innehålla skills (SKILL.md), slash-kommandon, subagenter, hooks, MCP-servrar, LSP-servrar och interaktiva MCP-appar. Ett plugin med bara en av delarna räknas som komplett. Samma plugin kan användas i claude.ai, desktop- och mobilapparna, Cowork och Claude Code.

Det finns två saker som lätt blandas ihop:

- **Anthropics katalog** (claude.com/marketplace) är den granskade katalogen i claude.ai. BleepingComputer anger fler än 2 000 connectors och plugins, bland annat från Atlassian, Google, Microsoft, Notion och Salesforce. Webbkatalogen visar antal installationer och märker vissa plugins som verifierade av Anthropic.
- **Marknadsplatser** i Claude Code är git-repon eller JSON-filer med en `marketplace.json`. Den officiella heter `claude-plugins-official` och läggs till automatiskt vid första interaktiva start. Alla kan skapa egna. Anthropic granskar inte tredjepartsmarknadsplatser.

## Nyckelpunkter

- `claude-plugins-official` (repo `anthropics/claude-plugins-official`) innehåller mest partner- och tredjepartsplugins. Anthropics egna är bland andra `commit-commands`, `code-review`, `feature-dev` och språkserverplugins.
- Ämnesmarknadsplatser: `anthropics/skills` och `anthropics/knowledge-work-plugins`.
- **Utfasade:** `claude-community` och `claude-code-plugins`. Enligt dokumentationen kan de sluta laddas. Flytta till `<plugin>@claude-plugins-official`.
- Tre scope: **user** (alla dina projekt), **project** (`.claude/settings.json`, committas och gäller alla i repot) och **local** (`.claude/settings.local.json`, bara du i repot). Local går före project, som går före user. Org-installerade plugins visas som managed och går inte att ändra.
- Project-scope laddar **inte** ner pluginet automatiskt. Varje utvecklare måste köra install-kommandot en gång per klon.
- Automatisk uppdatering är på för de officiella marknadsplatserna och av för tredjeparts-, community- och lokala marknadsplatser.
- Installerade plugins i user- eller local-scope följer inte med till molnsessioner. Där läggs plugins till via claude.ai/customize/plugins.
- Skills från ett plugin anropas med namnrymd: `/<plugin>:<skill>`, t.ex. `/commit-commands:commit`.

## Konkret: kommandon, inställningar, exempel

Bläddra och installera i en session:

```text
/plugin                                              # öppnar fliken Discover
/plugin install commit-commands@claude-plugins-official
/plugin marketplace add anthropics/claude-plugins-official
/plugin marketplace add your-org/plugins#v1.2.0      # låst till en tagg
/plugin install deploy-helper --marketplace your-org/plugins   # lägg till + installera
/reload-plugins                                      # ladda om utan omstart
```

Från skalet (bra i README och onboarding-skript):

```bash
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin install formatter@your-org --scope project
claude plugin list
claude plugin details <namn>
claude plugin update <plugin>@<marknadsplats>
claude plugin enable|disable <namn>
claude plugin uninstall formatter@your-org --scope project
claude plugin prune
```

Marknadsplatskällor kan vara `owner/repo`, en git-URL med `#tagg`, en lokal mapp (`./my-marketplace`) eller en `marketplace.json` på en webbadress.

Bygga och testa ett eget plugin:

```text
min-plugin/
  .claude-plugin/plugin.json     # manifest, höj "version" vid varje release
  skills/<namn>/SKILL.md
  commands/  agents/  hooks/     # valfritt
```

```bash
claude --plugin-dir ./min-plugin          # ladda pluginet för en session
claude plugin validate ./min-plugin       # kontrollera innan publicering
```

En egen teammarknadsplats är ett repo med `.claude-plugin/marketplace.json` som listar pluginen.

Publicera i Anthropics katalog: claude.ai/directory/manage → *Submit new* → *Plugin bundle*. Repot måste ligga på GitHub. Det får vara privat under validering men måste vara publikt innan publicering. Varje version säkerhetsskannas och granskas, och som standard publicerar en granskare varje version. Max 10 inlämningar per organisation och dygn.

## Begränsningar

- **Säkerhet:** ett plugin kan köra hooks och MCP-servrar på din maskin. Dokumentationen säger att man ska läsa detaljpanelen före installation. Installation direkt från en git-adress (`/plugin install your-org/deploy-helper`) sker **utan bekräftelse**, så läs källkoden först. Jämför [LeaderboardCoup – 9 100 skadliga skills](../devops/2026-12-22-leaderboardcoup-skadliga-skills.md).
- Flera kommandon kräver nya versioner, t.ex. `/plugin install …@claude-plugins-official` från v2.1.339 och git-adressinstallation från v2.1.337. Kör `claude --version` först.
- `extraKnownMarketplaces` (för att förregistrera en teammarknadsplats i `.claude/settings.json`) nämns inte på de lästa sidorna. Kontrollera org-sidan (code.claude.com/docs/en/plugins/org) innan du bygger på det.
- Fältreferensen för `plugin.json` och säkerhetssidan lästes inte.
- Antalet "2 000+" blandar connectors och plugins. Ingen uppdelning per typ finns i källorna.

## Så kan Martin använda det

- **Paketera /kort-flödet som ett plugin.** Skillen, granskningsagenten och hooks som i dag ligger utspridda i `.claude/` kan samlas i ett internt plugin i ett eget repo med en `marketplace.json`. Då får både **adon-infotech** och **adon-crm** samma version, och uppdateringar sker med en tagg (`#v1.3.0`) i stället för att kopiera filer mellan repona. Håll projektspecifika regler (Next.js-struktur, MongoDB-scheman) i varje repos CLAUDE.md, inte i pluginet.
- **Projekt-scope för teamet:** lägg in pluginen i `.claude/settings.json` i respektive repo och lägg en rad i README om `claude plugin install <namn>@<marknadsplats> --scope project`, eftersom installationen inte sker automatiskt.
- **Städa bland gamla källor:** kör `claude plugin marketplace list`. Står `claude-community` eller `claude-code-plugins` kvar, flytta till `claude-plugins-official` innan de slutar laddas.
- **PR-review:** testa Anthropics `code-review`-plugin på en adon-crm-PR och jämför med nuvarande granskningsflöde. Lägg också en CLAUDE.md-regel: *installera aldrig plugins från git-adresser utan att läsa koden*.
- **CI:** kör `claude plugin validate` på det interna pluginet i GitHub Actions så att trasiga manifest stoppas innan en tagg sätts.

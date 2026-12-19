---
titel: GitHub Copilot – personliga skills, agenter och instruktioner i molnsessioner via dotfiles
datum: 2026-12-19
kalla: https://github.blog/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/
nyhetsbrev: TLDR DevOps (18 dec, från "Värt att kolla senare")
taggar: [github-copilot, skills, agenter, dotfiles, molnagenter]
relevans: medel
---

Lästa källor: changelog-inlägget (publicerat 2026-12-17; läst vid ett nytt försök samma kväll, via omdirigering till blog.github.com), GitHubs dokumentation <https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/personalize-cloud-sessions> och nyhetssajten <https://ai-tldr.dev/releases/github-copilot-cloud-dotfiles-customizations/>. Changeloggen bekräftar att molnet läser en `.copilot`-katalog i dotfiles-repot med "samma mappstruktur" som lokala `~/.copilot`, men anger inga enskilda filnamn. Sökvägarna nedan kommer från dokumentationen, där den delen bara lästes via sammanfattning.

## Sammanfattning

Copilots molnagent kan nu använda samma personliga anpassningar som Copilot CLI lokalt: instruktioner, skills och egna agenter. De hämtas från ett dotfiles-repo som användaren äger. Anpassningarna gäller bara den egna personens sessioner, inte alla som arbetar i repot. Det är samma idé som Claude Codes uppdelning mellan användarnivå (`~/.claude/`) och projektnivå (`.claude/` i repot), men flyttad till molnet. Enligt ai-tldr är funktionen live på github.com och GitHub Enterprise Cloud, och GHES 3.25 kommer senare.

## Nyckelpunkter

- Repot kan heta vad som helst och vara publikt eller privat, men måste ägas av dig.
- En `.copilot/`-katalog i repots rot krävs. Utan den installeras ingenting.
- Synkade objekt syns under fliken Installed på Customize-sidan. Egna agenter dyker upp i agentväljaren.
- Hela repot kopieras in i sandlådan, inte bara `.copilot/`.
- Inställningen delas med Codespaces (samma dotfiles-val).

## Konkret: kommandon, inställningar, exempel

```
dotfiles/                      # ditt repo
└── .copilot/
    ├── copilot-instructions.md        # personliga instruktioner
    ├── skills/
    │   └── <skill-namn>/SKILL.md      # en mapp per skill
    └── agents/
        └── <agent-namn>.agent.md      # egna agenter
```

1. Kopiera bara skills, instruktioner och agentdefinitioner från lokala `~/.copilot`, inte inställningar, loggar eller sessionsdata.
   Changeloggen hänvisar till en färdig prompt i dokumentationen (avsnittet "Enabling dotfiles for your cloud sessions") som man kör i en lokal Copilot-session för att skapa repot.
2. Gå till <https://github.com/settings/copilot/coding_agent>, välj dotfiles-repot och slå på **"Sync your customizations to the cloud"** (finns också i Codespaces-inställningarna).
3. Kontrollera resultatet på <https://github.com/copilot/customize> under fliken **Installed**.
4. Starta sessionen som **Cloud**, inte **Actions**. Enligt changeloggen följer anpassningarna med oavsett om sessionen startas från github.com eller GitHub Mobile. CLI och VS Code nämns inte, eftersom de redan läser lokala `~/.copilot`.

Tillgängligt på github.com och GitHub Enterprise Cloud. GHES får stöd i version 3.25. Changeloggen nämner inga planbegränsningar.

## Begränsningar

- Fungerar bara i molnsandlådor, inte i sessioner som körs i GitHub Actions.
- `install.sh` och `bootstrap.sh` körs inte. Filerna måste ligga direkt i repot.
- Ändringar slår igenom först när en sandlåda skapas eller återupptas.
- Symlänkar och beroenden till lokala verktyg fungerar dåligt.
- Inga hemligheter i repot.
- Sökvägarna kommer från en sammanfattning av dokumentationen och bör kontrolleras innan något byggs på dem.

## Så kan Martin använda det

- **Samma mönster för Claude Code:** håll personliga skills och agenter (t.ex. `navigator-kortflode`-flödet och egna granskningsagenter) i ett eget privat dotfiles-repo som symlänkas till `~/.claude/skills` och `~/.claude/agents`. Då följer de med till nya maskiner och molnmiljöer. SKILL.md-formatet är i stort sett detsamma hos Copilot och Claude, så samma skill kan läggas i båda katalogerna.
- **Håll isär personligt och projektgemensamt:** det som hela teamet ska följa i adon-infotech eller adon-crm (kodstil, testkrav, PR-regler) hör hemma i repots CLAUDE.md eller `.github/copilot-instructions.md`. Personliga vanor hör hemma i dotfiles.
- Om teamet blandar Copilot och Claude Code: skriv en gemensam skill en gång och generera båda katalogstrukturerna med ett litet skript.

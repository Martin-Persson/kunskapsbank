---
titel: Omtänkta best practices för Claude Code – från prompten till uppsättningen
datum: 2026-12-17
kalla: https://claude.dev/blog/rethinking-claude-code-best-practices/
nyhetsbrev: TLDR AI
taggar: [claude-code, claude-md, auto-mode, deny-rules, sandbox, hooks, ci, kodgranskning, cloud]
relevans: hög
---

Artikel av Lydia Hallie (Anthropic), publicerad 2026-12-16 på claude.dev, kategori "Playbooks", ca 38 min. Hela artikeln lästes.

## Sammanfattning

Huvudtesen: best practices har flyttat "from the prompt to your setup". Förr bestod bra Claude Code-användning av att människan styrde, godkände, sa nej, kontrollerade och startade sessioner. Nu tar modellen, harnessen (Claude Code) och miljön över de flesta av de rollerna. Två frågor återstår för utvecklaren: hur håller man koden av hög kvalitet, och hur håller man sessionen säker när ingen tittar på?

Artikeln går igenom fem gamla mänskliga roller och vad som ersätter dem:

| Gammal roll | Ersätts av |
|---|---|
| Styra (prompta, påminna) | Modellen själv – rensa bort gamla instruktioner |
| Godkänna verktygsanrop | Auto mode (klassificerare) |
| Säga nej | Deny-regler och miljön (sandbox, cloud) |
| Kontrollera | Tester, hooks, CI och en färsk granskare |
| Starta sessioner | Du eller en koordinerande huvudsession |

## Nyckelpunkter

### 1. Styrning – skala ner CLAUDE.md
- Kör `/doctor prompt-audit` för att hitta rader i CLAUDE.md och skills som är föråldrade för nuvarande modell. Den ändrar inget förrän du godkänner. Kör om när du byter modell.
- Ta bort: beskrivningar av kod och mappar (Claude kan läsa själv), "think hard" (använd effort level i stället), IMPORTANT/MUST i versaler, steg-för-steg-instruktioner (lägg procedurer i en skill), lappar för gamla modellmisstag, och allt som en linter eller hook kan tvinga fram.
- CLAUDE.md ska bara innehålla det Claude inte kan se i koden, t.ex. exakt testkommando. Kontrollera storleken med `/context`.
- Förklara *varför* i regler. En never/always-regel som verkligen måste hålla ska bli en deny-regel, en hook eller en CI-kontroll – inte en mening i CLAUDE.md.

### 2. Godkännande – auto mode
- Auto mode är standard sedan augusti. En klassificerare granskar de flesta åtgärder utom läsning/redigering av projektfiler. Den blockerar t.ex. force push och `git reset --hard` om du inte bett om det. Efter 3 blockeringar i rad eller 20 totalt frågar den användaren.
- Kommandon: `claude auto-mode defaults`, `claude auto-mode critique`, `/auto-mode-setup`, `/permissions` (fliken "Recently blocked").
- Rensa gamla allow-regler (kolla `/permissions` och `.claude/settings.local.json`). Breda regler som `Bash(*)` ignoreras av auto mode, men `Bash(git push *)` matchar även `git push --force` och hoppar då över klassificeraren.
- Egna regler i `~/.claude/settings.json` under `autoMode` med nycklarna `environment`, `allow`, `soft_deny`, `hard_deny`. Behåll `"$defaults"` i listan, annars ersätter din lista standardreglerna.
- `autoMode.classifyAllShell = true` låter klassificeraren granska alla skalkommandon.
- Studie (augusti): 1 053 testare fick en prompt utbytt mot ett farligt kommando. Ca 14 % av människorna upptäckte det; auto mode blockerade 89 %. Kommandona var planterade, så hur ofta det händer i verkligheten vet man inte. Auto mode "lowers the risk, but doesn't remove it entirely".

### 3. Säga nej – deny-regler
- Testfrågan: "om Claude gör fel en gång, kan du ta tillbaka det?" Om nej → deny-regel.
- Deny kontrolleras före klassificeraren.
- Begränsningar: Bash-regler matchar bara text (`git checkout -- .` blockeras, `git checkout .` gör det inte). Read-regler missar `grep -r`, skript och `source .env`. `Read(/.env)` täcker bara filen i roten – använd `Read(.env)` för alla nivåer. Inställningar läses bara från startmappen. `/rewind` ångrar inte ändringar som bara gjorts via skalet.

### 4. Sandbox
- `/sandbox` slår på OS-nivåsandlådan för allt ett kommando startar. Utan den kan ett beroende öppna `.env`, skriva utanför projektet och skicka data. Med den gäller deny-reglerna, skrivningar blockeras utom i temp, okända värdar blockeras och SSH-nycklar är spärrade som standard.
- Token som exporterats i skalet fungerar fortfarande tills du lägger till en regel (`credentials.envVars` med `mode: deny`).
- Linux/WSL2 behöver `bubblewrap` och `socat`. Native Windows saknar sandbox.
- Förbehåll: sandlådan "isn't a security boundary"; en repo-fil `.claude/settings.json` kan lätta på eller stänga av den; git över SSH slutar fungera; databaser blir krångliga.

### 5. Cloud-sessioner
- `claude --cloud "Fix the failing test in src/auth/auth.test.ts"` startar en session med färsk kopia av repot som fortsätter när laptopen stängs. Ingen `.env`, inga SSH-nycklar eller GitHub-token som standard.
- `/remote-env` väljer miljö. Pusha branchen först. Utan GitHub-appen laddar `claude --cloud` upp lokala repot inklusive ocommittade spårade ändringar.
- Miljöinställningar: nätverk None/Limited (standard)/Full, "Allow package managers", tillåtna domäner, setup-skript (cachas; över ca 5 min cachas inte), miljövariabler (synliga – inga riktiga hemligheter) och "network secrets" som läggs på efter att anropet lämnat maskinen.
- Planer: Pro, Max, Ultra, Team, Enterprise – inte API-nyckel, molnleverantör, ZDR eller kundhanterade nycklar.

### 6. Kontroller – tester, hooks, CI
- Skriv acceptanstester *före* kodändringen (end-to-end, property-based, differentiella). Skydda dem med `Edit(/tests/acceptance/**)` i deny och diffa mappen före merge.
- En verify-skill i `.claude/skills/verify/SKILL.md`; `/verify` fungerar även utan uppsättning. Men en skill är fortfarande en instruktion som kan hoppas över.
- `/goal` låter modellen kontrollera ett villkor efter varje tur.
- **Stop-hook** gör kontrollen tvingande: exitkod 0 = får stanna; 2 = Claude läser stderr och fortsätter jobba; 1 eller annat = trasig hook, Claude avslutar med felnotis. Ett testskript som avslutar med 1 låter alltså Claude stanna trots röda tester – mappa fel till 2.
- Timeout 10 min (sätt `timeout` i sekunder). Ge upp efter ca 3 försök (då kan felande kod slinka igenom – kör om kontrollerna före merge). `/hooks` visar aktiva hooks, `claude --debug` ger loggar.
- Skydda kontrollerna själva: `Edit(/.claude/hooks/**)`, `Edit(/.claude/settings*.json)`, `Edit(/scripts/check.sh)` i deny.
- CI på varje PR, auto-fix via `/autofix-pr`.
- `.github/CODEOWNERS` för `/.github/`, `/.claude/`, `/scripts/check.sh`, `/tests/acceptance/`, `/package.json`, `/tsconfig.json`. Det blockerar bara merge om branch-reglerna kräver granskning.
- Branch protection: PR krävs, CI-jobb krävs *vid namn*, code owner-granskning, lösta konversationer, uppdaterad branch, gäller även admins, avfärda godkännanden vid nya commits. Inga villkor på CI-jobbet (ett skippat jobb räknas som godkänt). Deploy-nycklar i en GitHub-miljö som bara gäller default-branchen.

### 7. Granskning
- En färsk session granskar varje PR; separata agenter verifierar fynden.
- `REVIEW.md` styr granskningen: fel är alltid "Important", varje påstående kräver fil och rad, och nits begränsas – "Report five of those at most". Behåll taket: en PR gick 50+ rundor över natten utan det.
- Nivåer för betrodda författare: docs/copy – ingen granskning efter gröna checkar; vanligt – en granskare; riskabelt – två. Lista riskabla sökvägar i CODEOWNERS.
- Tre jobb, tre aktörer: färsk agent hittar fel, PR-agenten fixar, branch-reglerna mergar.
- Verktyg: `/code-review` (alla planer), `/security-review`, `/ship` (lokalt, laptop måste vara vaken, committar väntande ändringar, inte i publika repon), `/steward` bevakar en öppen PR. Claude Ship (Team/Enterprise): Code Review, PR Steward (beta, godkänner/mergar inte), Claude Approvals (beta, policyfil, kör observe mode först).
- Gå igenom de senaste 50 mergade PR:erna med `gh` med några veckors mellanrum och leta efter återkommande buggar → nya regler/tester.

### 8. Orkestrering
- En koordinerande session startar trådar (cloud som standard) – Claude Code Projects (beta, väntelista). **Cloud-trådar ignorerar repots `.claude/settings.json`** (inga deny-regler eller hooks), men CLAUDE.md laddas.
- Trådar kör Opus som standard. Det finns ingen inställning för antal trådar – "max tre trådar" är bara en begäran i prompten.
- `/schedule` för schemalagda uppgifter (research preview).

## Konkret: kommandon, inställningar, exempel

Deny-regler i `.claude/settings.json` (från artikeln):

```json
{
  "permissions": {
    "deny": [
      "Read(.env)",
      "Read(.env.local)",
      "Bash(git * --hard*)",
      "Bash(git checkout -- *)",
      "Bash(git stash drop *)",
      "Bash(git clean *)",
      "Bash(git restore *)",
      "Bash(gh pr merge *)",
      "Bash(gh api *merge*)",
      "Edit(/tests/acceptance/**)",
      "Edit(/.claude/hooks/**)",
      "Edit(/.claude/settings*.json)",
      "Edit(/scripts/check.sh)"
    ]
  }
}
```

Hitta ignorerade filer som borde ha Read-deny: `git ls-files --others --ignored --exclude-standard --directory`. Hemmakatalogens nycklar i din egen `~/.claude/settings.json`: `Read(~/.ssh/**)`, `Read(~/.aws/**)`. Lägg `permissions.ask: ["Bash(git push *)"]` i din egen fil, inte repots.

Sandbox i `~/.claude/settings.json`:

```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": false,
    "allowUnsandboxedCommands": false,
    "failIfUnavailable": true,
    "credentials": { "envVars": [{ "name": "YOUR_TOKEN_NAME", "mode": "deny" }] }
  }
}
```

Testa: `claude --settings '{"sandbox": {"enabled": true, "allowUnsandboxedCommands": false}}'` och be den köra `touch ../hello.txt` – det ska misslyckas. Andra nycklar: `sandbox.network.allowedDomains`, `sandbox.network.strictAllowlist`, `sandbox.excludedCommands` (undanta inte testkörare eller `docker *`).

Stop-hook i `.claude/settings.json`:

```json
{
  "hooks": {
    "Stop": [{ "hooks": [{
      "type": "command",
      "command": "bash",
      "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/on-stop.sh"],
      "timeout": 600
    }]}]
  }
}
```

`.claude/hooks/on-stop.sh` (förenklad, egen formulering av artikelns mönster):

```bash
#!/usr/bin/env bash
# Kör bara i cloud-sessioner (valfritt)
[ -n "$CLAUDE_CODE_REMOTE" ] || exit 0
cd "$CLAUDE_PROJECT_DIR" || exit 2
bash scripts/check.sh >&2 && exit 0
echo "Checks failed – se stderr ovan" >&2
exit 2
```

Behåll sista `echo`: tom stdout plus "no such file" får Claude att tro att skriptet saknas. Artikelns fullständiga version räknar försök i en temporär fil och ger upp efter tre.

## Begränsningar

- Auto mode och sandbox minskar risken men tar inte bort den; studien använde planterade kommandon.
- Bash-deny är textmatchning, Read-deny missar indirekta läsningar.
- Cloud-trådar i Projects hoppar över repots deny-regler och hooks.
- Hookens försöksgräns släpper igenom felande kod – CI måste vara sista spärren.
- Projects, PR Steward, Approvals och schemalagda uppgifter är beta/preview; plan- och kostnadsgränser gäller.

## Så kan Martin använda det

- **Rensa CLAUDE.md i adon-infotech och adon-crm** med `/doctor prompt-audit`. Flytta procedurer (t.ex. hur man kör migreringar mot MongoDB) till skills, och flytta "aldrig"-regler till deny-regler eller CI. Jämför med [testen av CLAUDE.md](2026-12-15-claude-md-test-och-prompt-caching.md).
- **Gemensam deny-lista** i båda repona: `.env*`, `git reset --hard`, `gh pr merge` och redigering av `scripts/check.sh`/hooks. Lägg `~/.ssh` och `~/.aws` i den egna filen.
- **Stop-hook med `scripts/check.sh`** som kör `tsc --noEmit`, `eslint`, enhetstester och ev. `next build` – exit 2 vid fel så att agenten fortsätter fixa i stället för att lämna en röd branch. Det passar /kort-flödet: kortet blir inte "klart" förrän checkarna är gröna.
- **CODEOWNERS + branch protection** i GitHub för `.claude/`, `.github/`, `package.json`, `tsconfig.json` och acceptanstester, så att agenten inte kan försvaga sina egna spärrar. Kräv CI-jobbet vid namn och avfärda godkännanden vid nya commits.
- **REVIEW.md med nit-tak (max 5)** för PR-granskningen – undviker oändliga granskningsrundor. Kombinera med [Claude Approvals](2026-12-10-claude-approvals-kodgranskning.md).
- **Kom ihåg** att schemalagda cloud-uppgifter och Projects-trådar inte kör repots hooks – lita på CI i GitHub, inte på lokala hooks, för de flödena.

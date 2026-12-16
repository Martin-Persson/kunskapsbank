---
titel: delegate-skills – låt Claude Code lämna över avgränsade uppgifter till andra kod-CLI:er
datum: 2026-12-16
kalla: https://github.com/amElnagdy/delegate-skills
kalla_last: nej
nyhetsbrev: TLDR Dev
taggar: [claude-code, skills, delegering, multi-agent, codex, worktree]
relevans: medel
---

Andrahandskällor lästa: <https://ai-tldr.dev/tools/delegate-skills/> (sammanfattning av README) och <https://skills.sh/amelnagdy/delegate-skills/copilot-delegate>. GitHub-README:n lästes inte – kontrollera kommandon där innan användning.

## Sammanfattning

delegate-skills är ett paket agent-skills (MIT, JavaScript) där en **orkestrerare** – i praktiken Claude Code – skriver en självständig brief, lämnar uppgiften till en annan kod-CLI (Codex, Copilot, Cursor Agent, OpenCode, Aider m.fl.), väntar på ett resultat, **granskar diffen själv**, kör projektets kontroller och committar. Relayn committar aldrig. Man kan definiera "lanes" (t.ex. feature, tests, ui) med standardverktyg per typ av arbete.

## Nyckelpunkter

- 17 implementer-skills: Aider, Google Antigravity, Claude Code, Cline, OpenAI Codex, Command Code, Cursor Agent, Grok Build, Kimi Code, OpenCode, Pi, Oh My Pi, Qoder, Mistral Vibe, GitHub Copilot CLI, Warp Agent CLI, Z.AI ZCode. Plus `delegate-setup`.
- Relayn kör implementer-CLI:n, skriver `result.json` (schema `delegate-relay.result.v1`: status, exitCode, slutrapport, `touchedFiles`, sessions-id) i en temp-katalog.
- Orkestreraren äger granskning och commit.
- Lane-konfiguration skrivs först efter uttryckligt godkännande; en klonad eller ändrad lane måste godkännas igen.
- Säkerhet enligt sammanfattningen: bara inbyggda Node-moduler, inga egna nätverksanrop, ingen telemetri.

## Konkret: kommandon, inställningar, exempel

Krav: Node 18+, git, och implementer-CLI:n installerad och inloggad.

```bash
npx skills add amElnagdy/delegate-skills --list
npx skills add amElnagdy/delegate-skills --skill delegate-setup
npx skills add amElnagdy/delegate-skills --skill codex-delegate --agent claude-code
# fäst version: amElnagdy/delegate-skills@vMAJOR.MINOR.PATCH
```

Relayn direkt:

```bash
node "<skill-dir>/scripts/relay.mjs" --brief brief.txt --cd /path/to/repo [--read-only] [--resume-last] [--session <id>]
```

Promptexempel i Claude Code:

```text
Use $delegate-setup to discover my installed implementer CLIs and create a fleet for feature, tests, and UI work.
Use $codex-delegate to have Codex implement the refactor in services/billing/, then review and commit it.
```

## Begränsningar

- `--read-only` är ingen hård sandlåda: Grok, Kimi och Warp kan inte tvingas till read-only, och Copilots plan-läge stänger bara av redigering – shell-kommandon körs ändå. Använd ett isolerat git-worktree.
- Implementern körs med dina egna inloggningar och behörigheter.
- Fullt testat bara med Claude Code som orkestrerare.
- Overhead – inte värt det för små uppgifter. Säkerhetsgranskningen på skills.sh för copilot-delegate gav en "Fail" från Snyk.

## Så kan Martin använda det

- **Andra åsikt / billigare modell:** låt Claude Code orkestrera och lämna rena, väl avgränsade uppgifter (t.ex. "skriv Vitest-tester för `lib/pricing.ts`") till en billigare CLI, medan Claude granskar och committar. Samma idé som [Perplexity-anteckningen om samarbete](../ai/2026-12-15-samarbete-slar-routing-perplexity.md).
- **Kör alltid i worktree** (`git worktree add ../adon-crm-delegate`) så att en implementer utan read-only-stöd inte rör huvudkatalogen.
- **Testa först i ett sidoprojekt**, inte i adon-crm eller adon-infotech-projektet, och läs README:n (inte bara sammanfattningen) innan installation.

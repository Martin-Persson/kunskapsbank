---
titel: delegate-skills – låt Claude Code lämna över avgränsade uppgifter till andra kod-CLI:er
datum: 2026-12-16
kalla: https://github.com/amElnagdy/delegate-skills
nyhetsbrev: TLDR Dev
taggar: [claude-code, skills, delegering, multi-agent, codex, worktree]
relevans: medel
---

Lästa källor: README i repot (lagrad kopia från 2026-10-30, ungefär de första två tredjedelarna ordagrant) och `skills/codex-delegate/SKILL.md` i sin helhet. Ej läst: `skills/delegate-setup/references/schema.md` (konfigformat och sökvägar) och `references/writing-the-brief.md`. Andrahandskällorna ai-tldr.dev och skills.sh lästes först; uppgifter som README rättat är ändrade nedan.

## Sammanfattning

delegate-skills är ett paket agent-skills (MIT-licens, ca 2,5k stjärnor) där en **orkestrerare** – i praktiken Claude Code – skriver en självständig brief, lämnar uppgiften till en annan kod-CLI (Codex, Copilot, Cursor Agent, OpenCode, Aider m.fl.), väntar på `result.json`, **granskar diffen själv**, kör projektets kontroller och committar. Relayn committar aldrig. Med `delegate-setup` kan man definiera "lanes" (t.ex. feature, tests, ui) med standardverktyg per typ av arbete.

## Nyckelpunkter

- **18 implementer-skills** (CLI-namn inom parentes): aider, agy (Google Antigravity), claude, cline, codex, commandcode (`cmd`/`cmdc`), cursor (`cursor-agent`), grok, kimi, muse (Muse Code), opencode, pi, omp (Oh My Pi), qoder (`qodercli`), vibe (Mistral Vibe), copilot, warp (`oz`), zcode. Dessutom `delegate-setup` (upptäckt och konfig, delegerar aldrig själv) och `codex-background` (valfri hjälp för väntan i Codex, inte en implementer).
- **Briefen är implementerns enda kontext.** Den ska innehålla mål, nuläge, vad som ska ändras, vad som ska lämnas orört, projektets faktiska kontrollkommandon (hämtade ur CLAUDE.md, AGENTS.md eller Makefile – inte gissade), ett rapportformat och en instruktion att inte committa. En uppgift per brief.
- **result.json** (schema `delegate-relay.result.v1`): `status`, `exitCode`, `signal` (med tips om processen dödades, t.ex. OOM), implementerns slutrapport, `touchedFiles` och sessions-id där CLI:n har ett (för Codex heter fältet `threadId`). Skrivs i en temp-katalog så att repot hålls rent.
- **Lanes:** `delegate-setup` hittar installerade CLI:er, föreslår lanes, visar hela konfigurationen och skriver den först efter uttryckligt godkännande, globalt eller per repo. Dispatch med `--lane <namn>`. Explicita flaggor går före lane-inställningar; fel implementer för en lane ger hårt fel. Projektkonfig är bunden till godkännandet – en klonad eller ändrad konfig fungerar inte förrän den godkänts igen. README-exempel: feature → OpenCode, tests → Codex, ui → Cursor.
- **Säkerhet:** relayn använder bara inbyggda Node-moduler, gör inga egna nätverksanrop, hanterar inga credentials och har ingen telemetri. Undantag: discovery kan köra CLI:erna med `--version` eller modellistor, och de kan i sin tur anropa sina tjänster.
- **Status:** Claude Code är den enda orkestreraren där hela loopen körts; andra är "designed-for, not yet proven". Även per implementer varierar det – vissa har live-körningar, andra (t.ex. opencode, vibe) är bara kontraktstestade.

## Konkret: kommandon, inställningar, exempel

Krav: Node 18+, git, implementer-CLI:n installerad och inloggad som i terminalen. Shell-exemplen förutsätter bash/zsh (Git Bash eller WSL på Windows).

```bash
npx skills add amElnagdy/delegate-skills --list            # bläddra först
npx skills add amElnagdy/delegate-skills --skill delegate-setup
npx skills add amElnagdy/delegate-skills --skill codex-delegate --agent claude-code
npx skills add amElnagdy/delegate-skills --global
# Fäst version: lägg till en befintlig release-tagg, t.ex. amElnagdy/delegate-skills@vMAJOR.MINOR.PATCH
# (kontrollera att taggen finns – Skills CLI installerar via git-ref)
```

Relayn (Codex-exemplet):

```bash
node "<skill-dir>/scripts/relay.mjs" --brief brief.txt --cd /path/to/repo
# --read-only            läsläge (stöds inte av alla CLI:er)
# --ignore-user-config   ignorera användarens Codex-konfig
# --session <threadId>   fortsätt en tråd från result.json – skicka bara delta-briefen
# --resume-last          reserv när tråd-id saknas
# --timeout 2h           watchdog, av som standard (1–2 h rimligt för implementation)
node "<skill-dir>/scripts/relay.mjs" --help
```

Flaggorna skiljer sig per CLI: commandcode `--continue-last`, qoder `--resume <id>` och `--permission-mode plan`, vibe `--plan-only`, warp och agy `--conversation <id>`; muse saknar headless `--resume-last`.

Felkoder (Codex): exit 2 vid fel argument eller tom brief (ingen result.json); exit 127 om codex saknas (result.json med status `codex_unavailable`). Körningen är klar när result.json finns **och** processen avslutats.

Promptexempel i Claude Code:

```text
Use $delegate-setup to discover my installed implementer CLIs and create a fleet for feature, tests, and UI work.
Use $codex-delegate to have Codex implement the refactor in services/billing/, then review and commit it.
Use $opencode-delegate with --lane feature to implement the billing workflow, then review and commit it.
```

## Begränsningar

- **Read-only är inget skydd att lita på:** Kimi och Warp saknar read-only-läge, Grok kan inte hindras från att skriva headless (ändringar flaggas i efterhand som `readOnlyViolation`), Copilots `--read-only` motsvarar `--mode plan`. `touchedFiles` och diffen är granskningshjälp, inte garantier.
- Command Code kräver `--yolo` för headless skrivning – full tillit, sökvägarna i briefen är bara vägledning.
- Aider committar som standard; relayn stänger av auto-commit och dirty-commit.
- Codex sandlåda kan inte skriva `.git` pålitligt, så orkestreraren committar alltid.
- ZCode-CLI:n ligger i desktopappen och finns inte på PATH som standard. Muse-startaren fungerar bara på UNIX. `codex-background` kräver Linux med `/usr/bin/cc` och procfs (Windows: PowerShell).
- Implementern körs med dina egna inloggningar och behörigheter.
- Overhead – inte värt det för små uppgifter.

## Så kan Martin använda det

- **Andra åsikt eller billigare modell:** låt Claude Code orkestrera och lämna rena, avgränsade uppgifter (t.ex. "skriv Vitest-tester för `lib/pricing.ts`") till en billigare CLI, medan Claude granskar diffen och committar. Samma idé som [Perplexity-anteckningen om samarbete](../ai/2026-12-15-samarbete-slar-routing-perplexity.md).
- **Briefen som mall:** kraven på briefen (mål, nuläge, rör inte, kontrollkommandon, rapportformat, committa inte) fungerar bra även för vanliga Claude-subagenter i /kort-flödet. Lägg projektets kontrollkommandon (`npm run lint`, `npx tsc --noEmit`, `npm test`) i CLAUDE.md så att de kan hämtas därifrån.
- **Kör i ett eget worktree** (`git worktree add ../adon-crm-delegate`). README rekommenderar det inte uttryckligen, men eftersom flera CLI:er saknar riktig read-only är det det enkla skyddet.
- **Välj implementers med live-körningar** (t.ex. codex, claude, cursor) och undvik de som kräver `--yolo` eller saknar read-only.
- **Testa först i ett sidoprojekt**, inte i adon-crm eller adon-infotech-projektet.

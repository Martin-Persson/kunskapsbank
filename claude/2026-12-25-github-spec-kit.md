---
titel: GitHub Spec Kit – spec före kod, med Claude Code-integration
datum: 2026-12-25
kalla: https://github.com/github/spec-kit
nyhetsbrev: AlphaSignal
taggar: [claude-code, spec-driven-development, arbetsflode, slash-kommandon, bugfix]
relevans: hög
---

> Läst: repots README, releasesidan, docs-startsidan <https://github.github.com/spec-kit/>, installationsguiden, quickstart och integrationslistan (lagrade kopior från nov–dec). **Kunde inte läsas:** Claude Code-sidan i docs (<https://github.github.com/spec-kit/integrations/claude.html>, klientfel) och metodsidan `spec-driven.md`. Exakt var kommandona hamnar i ett Claude Code-projekt och sökvägen till constitution-filen är därför inte bekräftade.

## Sammanfattning

Spec Kit är GitHubs öppna verktygslåda (MIT) för **Spec-Driven Development (SDD)**: du beskriver vad som ska byggas i klartext, och agenten gör om det steg för steg till en spec, en plan, en uppgiftslista och till sist kod. Du granskar varje steg innan nästa börjar. Ett CLI (`specify`) sätter upp projektet och installerar kommandon/skills i din agent; själva arbetet körs sedan som slash-kommandon i agentens chatt. Claude Code stöds (nyckel `claude`), liksom Copilot, Codex, Gemini, Cursor och ett 40-tal andra.

AlphaSignal lyfte det 25 dec som "Top Repo". Senaste release i det som lästes var **1.4.6 (1 dec)**; nyare kan finnas.

Utöver huvudflödet finns två fristående tillägg: **bug** (felsökning med dom: verified/partial/failed) och **assess** (idébedömning med beslut: go/needs-clarification/kill).

> Tillägg 26 dec: metodsidan `spec-driven.md` är nu läst (lagrad kopia från 29 sep, alltså äldre än 1.4.x) – se avsnittet "Metoden". Claude Code-sidan i docs och `docs/reference/integrations.md` gav fortfarande fel.

## Metoden (spec-driven.md)

- **Grundtanken:** specen styr koden, inte tvärtom. Underhåll betyder att ändra specen; buggar fixas i specen eller planen som gav fel kod, och koden genereras om.
- **Feature-mappar:** `/speckit.specify` tar nästa nummer (001, 002 …), skapar en gren och mappen `specs/<nummer-namn>/`. Exempel: `specs/003-chat-system/` med `spec.md`, `plan.md`, `research.md`, `data-model.md`, `contracts/` (REST/WebSocket), `quickstart.md` och `tasks.md`. Nyare versioner spårar aktiv feature i `.specify/feature.json` och kräver inte git (se ovan).
- **`/speckit.tasks`** läser `plan.md` (krävs) plus `data-model.md`, `contracts/` och `research.md`, och markerar uppgifter som kan köras parallellt med `[P]`.
- **`[NEEDS CLARIFICATION: fråga]`:** spec-mallen kräver att varje oklarhet markeras i stället för att gissas ("Don't guess"). Exempel: inloggning utan angiven metod ska markeras, inte antas vara e-post/lösenord. Checklistan kräver att inga sådana markeringar finns kvar före plan.
- **Specen beskriver VAD och VARFÖR**, aldrig HUR (ingen stack, inga API:er). Kraven ska vara testbara och framgångskriterierna mätbara. Inga "might need"-funktioner.
- **Constitution** (sidan anger `memory/constitution.md`; i nyare installationer troligen `.specify/memory/constitution.md`, inte bekräftat) med nio artiklar, bl.a.:
  - III *Test-First* (märkt NON-NEGOTIABLE): inga implementationer innan tester är skrivna, godkända och har setts fallera.
  - VII *Simplicity*: högst 3 projekt i första implementationen.
  - VIII *Anti-Abstraction*: använd ramverkets funktioner direkt i stället för att linda in dem.
  - IX *Integration-First Testing*: hellre riktiga databaser än mockar; kontraktstester före implementation.
  - IV–VI definieras av varje projekt (t.ex. observability, versionshantering).
- **"Phase -1"-grindar i planmallen:** Simplicity ("≤3 projekt? ingen framtidssäkring?"), Anti-Abstraction och Integration-First ("kontrakt definierade? kontraktstester skrivna?"). En grind som inte klaras måste motiveras under "Complexity Tracking".
- **Ordning vid implementation:** `contracts/` först, sedan tester (kontrakt → integration → e2e → unit), sist källkod som får testerna att gå igenom.
- Detaljer och kodexempel hör inte hemma i `plan.md` utan i en separat `implementation-details/`-fil.

## Nyckelpunkter

- **Huvudflöde:** constitution (en gång per projekt) → specify → clarify → plan → checklist → tasks → analyze → implement → converge. Kortväg: specify → plan → tasks → implement → converge.
- **Converge-loopen:** kör implement och converge om och om igen tills converge rapporterar `Converged`. Det är en inbyggd kontroll att koden faktiskt täcker specen.
- **Aktiv feature** spåras i `.specify/feature.json`, inte via git-gren. Git är valfritt (krävs bara för git-tillägget, som skapar numrerade grenar som `001-feature-name`).
- **Artefakter:** `spec.md`, `plan.md`, `tasks.md`, `checklists/requirements.md`; buggar under `.specify/bugs/<slug>/`, bedömningar under `.specify/assessments/<slug>/` (med `decision.md`). Skript i `.specify/scripts/bash/` (eller powershell/python).
- **Kommandonamn varierar per agent:** Copilot använder `/speckit-specify`, docs skriver ofta `/speckit.specify`, Codex `$speckit-specify`. Kolla vad som faktiskt installerats i `.claude/` efter init.
- **Community-katalog:** 186 tillägg och 42 presets (bl.a. GitLab- och Jira-bundles). Katalogen är "discovery-only" – granska källan innan du installerar något.
- 1.4.0 lade till mappning av reasoning effort för Claude/Copilot/Codex.

## Konkret: kommandon, inställningar, exempel

```bash
# Krav: Python 3.11+, uv (eller pipx)
uv tool install specify-cli
# eller låst version:
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@v1.4.6

# Nytt projekt med Claude Code
specify init mitt-projekt --integration claude

# I ett befintligt repo (icke-tom katalog)
specify init --here --force --non-interactive --integration claude

specify version
specify self check            # finns nyare version?
specify integration status    # vilka agenter är installerade
specify integration install codex   # lägg till en agent till

# Tillägg
specify extension add bug
specify extension add assess
```

Obs: äldre guider visar `--ai claude`. Aktuella docs använder `--integration claude`.

I Claude Code (namnform enligt docs, kontrollera efter init):

```
/speckit-constitution   # projektets principer, en gång
/speckit-specify "Kunder ska kunna exportera sina kontakter som CSV"
/speckit-clarify
/speckit-plan "Next.js App Router, server actions, MongoDB via Mongoose"
/speckit-tasks
/speckit-implement
/speckit-converge       # upprepa implement/converge tills Converged

# Buggflöde
/speckit-bug-assess "Inloggning kraschar efter tokenförnyelse" slug=login-crash
/speckit-bug-fix slug=login-crash
/speckit-bug-test slug=login-crash   # verified / partial / failed

# Idébedömning
/speckit-assess-intake slug=csv-export  ... -research, -define, -shape, -decide
```

## Begränsningar

- Mycket ceremoni för små ändringar. Passar features med flera filer och oklara krav bättre än en enradsfix.
- Claude Code-specifika detaljer (installerade sökvägar, exakt kommandoform) kunde inte verifieras – sidan gav fel.
- Specen blir bara så bra som granskningen. Hoppar man över clarify/analyze får man samma gissningar som annars, fast i fler filer.
- Releasetakten är hög (fyra releaser på tre veckor i november); lås version i team.

## Så kan Martin använda det

- **Jämför med /kort-flödet:** Trello-kortet motsvarar ungefär `specify`, och /kort gör redan plan + implementation. Testa Spec Kit på *ett* större kort i **adon-crm** och jämför: blir planen bättre när `plan.md` och `tasks.md` granskas innan kod skrivs? Behåll i så fall /kort som ingång och låt det anropa `/speckit-plan` och `/speckit-tasks`.
- **Constitution = CLAUDE.md-regler i skarp form.** Lägg in stacken (Next.js/TypeScript/MongoDB), testkrav och PR-regler där, separat för adon-infotech och adon-crm – blanda inte ihop dem i samma repo. Artiklarna VIII och IX passar bra: använd Next.js och Mongoose direkt utan egna wrappers, och testa mot en riktig MongoDB (t.ex. mongodb-memory-server eller en testcontainer) i stället för mockar.
- **`[NEEDS CLARIFICATION]` utan hela Spec Kit:** regeln går att ta in i /kort-flödet direkt – låt Claude Code markera oklarheter i kortets spec och stanna tills de är besvarade, i stället för att gissa.
- **Bug-tillägget** passar som mall för en egen buggskill: assess → fix → test med en tydlig dom (verified/partial/failed) som kan klistras in i PR-beskrivningen.
- **Converge i CI:** spara `spec.md`/`tasks.md` i PR:en så att granskaren kan jämföra diffen mot specen – samma idé som "granska mot krav" i [loop engineering](2026-12-21-principer-for-loop-engineering.md).
- **assess** kan användas innan nya idéer i adon-crm blir kort: go/kill-beslut i `decision.md` i stället för en lös Trello-kommentar.

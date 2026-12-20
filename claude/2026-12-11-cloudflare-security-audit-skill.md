---
titel: Cloudflares security-audit-skill – säkerhetsgranskning med kodagent, även i CI
datum: 2026-12-11
kalla: https://github.com/cloudflare/security-audit-skill
nyhetsbrev: TLDR DevOps
taggar: [claude-code, skills, sakerhet, kodgranskning, ci, subagenter]
relevans: hög
---

## Sammanfattning

Cloudflare har uppdaterat sin öppna skill `security-audit` (MIT-licens) som gör en kodagent till säkerhetsgranskare. Den fungerar med Claude Code, Codex, OpenCode och Pi. Skillen delar upp ett repo i små enheter, låter separata read-only-granskare gå igenom varje enhet parallellt, verifierar varje fynd med en *annan* agent än den som hittade det, och letar sedan efter sårbarheter som går över flera komponenter. Den kan köras som fullständig granskning, inkrementellt mot en baslinje, eller som diff-granskning av en enskild PR i CI. Den är startpunkten i Cloudflares större "vulnerability harness".

## Nyckelpunkter

**Tre arbetssätt**

| Läge | Vad | Utdata |
|---|---|---|
| Unit review (standard) | En read-only-granskare per enhet (~12 filer), parallellt, sedan pass över enheter | `FINAL-REPORT.md`, `findings.json`, SARIF, `baseline.json` |
| Diff review | En ändring, en granskare, ett pass – byggt för CI | Kommentar i PR/MR, SARIF, pipeline-status |
| Six-phase | Sandlådad reproduktion, täckningslogg, oberoende verifiering. 120–150 agenter, 6–9 h | `REPORT.md`, `NEEDS-VALIDATION.md`, `coverage-ledger.json` |

- **Inkrementellt:** `--baseline` och `--stale-only` granskar bara ändrade enheter (ungefär 13 % av enheterna och 16–20 % av tokens jämfört med full granskning i deras körningar). `--scope` begränsar till en katalog.
- **Granskning i två riktningar:** från indata till operationer som nås, och från kontroller som krävs till den kontroll som saknas. Ingen kod körs som standard.
- **Verifiering:** "Agenten som kontrollerar ett fynd är aldrig den som hittade det." En verifierare per ~10 fynd.
- **Extra pass:** cross-unit (grundorsaker över flera enheter), entry points, livscykel/tillstånd, variant-sökning (upp till 10 agenter per bekräftat medel+-fynd), historik (`--history`), beroenden mot OSV (efter godkännande).
- `advise.cjs --repo <dir>` föreslår steg, kostnad och frågor innan någon agent startar.
- **Testat med** Claude Code 2.1.318 och claude-opus-5-5 på effort `medium`. Kräver Node.js 18+ och git.
- **Kostnad:** full granskning av medelstort repo ca 1–2,5 h och 17–51 USD på medium; litet repo 20–40 min.

## Konkret: kommandon, inställningar, exempel

Installation för Claude Code (enligt README, med Claude Codes skills-katalog):

```bash
git clone https://github.com/cloudflare/security-audit-skill.git ~/src/security-audit-skill
SKILLS=~/.claude/skills
mkdir -p "$SKILLS"
rm -rf "${SKILLS:?}/security-audit" && cp -rL ~/src/security-audit-skill/skills/security-audit "$SKILLS/security-audit"
ls "$SKILLS/security-audit/SKILL.md"
```

Kopiera (inte symlänka). Starta en ny session och fråga vilka skills som finns – `security-audit` ska listas. Uppdatera genom `git pull` och kopiera igen.

Användning sker med naturligt språk, inga slash-kommandon:

```
security audit this codebase
security review of this branch against main
security audit of ./services/auth only
security audit this codebase at medium effort
write a threat model file for this repository
security audit of the changes since the last audit, baseline ~/audits/adon-crm/report/baseline.json
```

Föreslaget schema från README: diff review på varje PR, inkrementell unit review vid push till main eller nattligen, full granskning inför release eller veckovis. Exempel för GitHub Actions finns i `diff-review/examples/` och `unit-review/examples/` (innehållet lästes inte).

## Begränsningar

- Fynden är "starka ledtrådar, inte bevis" – standardläget kör ingen kod.
- Enligt Cloudflare var de flesta höga fynd verkliga, men ungefär hälften av medel/låga var brus eller överdrivna.
- En körning hittar ungefär hälften av vad upprepade körningar hittar totalt.
- Six-phase kräver en OS-sandlåda; utan den stannar fynden i `needs_validation`.
- Kostar tokens: räkna med tiotals dollar per full granskning.

## Så kan Martin använda det

- **Kör en full unit review på adon-infotech och adon-crm en gång** (en baseline per repo) (effort medium), spara `baseline.json` utanför repot, och gå igenom `FINAL-REPORT.md` med fokus på höga fynd. Särskilt intressant: auth-flöden i Next.js (middleware, server actions), MongoDB-frågor byggda från request-data och API-nycklar.
- **Diff review i CI** på PR:er som rör `app/api/`, `middleware.ts` eller auth – som ett komplement till [Claude Approvals](2026-12-10-claude-approvals-kodgranskning.md), inte en ersättning.
- **Lär av designen till egna skills:** mönstret "dela upp i enheter → read-only-granskare parallellt → oberoende verifierare → pass över helheten" går att återanvända i en egen review-skill för /kort-flödet.
- **Regel för triage:** behandla medel/låga fynd som hypoteser; be Claude skriva ett test som reproducerar innan du fixar.

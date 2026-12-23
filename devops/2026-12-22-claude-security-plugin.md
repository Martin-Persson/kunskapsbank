---
titel: Claude Security-pluginet – triage av scannerfynd, attackyta och PR-granskning i GitHub Actions
datum: 2026-12-22
kalla: https://claude.com/changelog/claude-security-plugin-triages-findings
nyhetsbrev: Claude Developer Newsletter (december)
taggar: [säkerhet, claude-code, plugin, sarif, github-actions, pr-review]
relevans: hög
---

Lästa sidor: changeloggen (24 nov 2026) och [pluginsidan i marketplace](https://claude.com/marketplace/plugins/claude-security) (version v0.13.1, 18 dec 2026). Dokumentationen på code.claude.com lästes inte, så innehållet i GitHub-workflowfilen saknas.

## Sammanfattning

Claude Security är ett officiellt Claude Code-plugin (beta) för säkerhetsarbete. Det kan skanna hela kodbasen eller bara ändringar (en PR, en commit eller en branch-diff), föreslå patchar för bekräftade fynd, göra en lång attackyteanalys, ta fram en hotmodell och granska PR:er i GitHub Actions. Nyheten i december är **triage**: pluginet tar emot fynd från de scanners du redan har (som SARIF-fil), kontrollerar varje fynd och returnerar de som det bedömer som giltiga, i den ordning de bör åtgärdas. Det sållar bort falsklarm, men man ska titta på vad det förkastar.

## Nyckelpunkter

- **Installation:** `/plugin install claude-security@claude-plugins-official` i Claude Code.
- **Meny `/claude-security`:** *Scan Codebase*, *Scan Changes* (läser ändå hela repot för kontext) och *Suggest Patches* (ger en `.patch`-fil som granskas av en "adversarial panel"; du applicerar själv).
- **Skills:** `claude-security`, `attack-surface-analysis` (tre steg: minska standardytan, tidig nåbarhetsgranskning, granskning av hur konfiguration samverkar), `ci-review` (det GitHub Action kör), `threat-model`, `hosted` (fynd i hostade Claude Security) och `install-cli` (lägger kommandot `claude-security` i `~/.local/bin`).
- **Per fynd:** allvarlighetsgrad, CWE-kategori, möjlig påverkan, reproduktionssteg och åtgärdsförslag.
- **Triage-indata:** SARIF. Andra format nämns inte.
- **PR-granskning i GitHub Actions:** kräver GitHub-hostad Linux-runner på GitHub.com och Claude API-nyckel eller tredjepartsleverantör – fungerar inte med inloggning via Claude-prenumeration. Failar som standard på PR:er från forkar. Med exempel-workflowen passerar Dependabot-PR:er och utkast utan skanning.
- **Säkerhetsvarning:** använd PR-granskningen bara där du litar på alla som kan pusha. PR-text eller kod kan styra skanningen, få den att köra kod och använda jobbets credentials. I ett publikt repo kan resultaten avslöja en levande sårbarhet.
- **Kostnad:** varje körning räknas mot din användning; PR-granskning mot kontot som äger nyckeln. På Pro måste "dynamic workflows" slås på i `/config`.

## Konkret: kommandon, inställningar, exempel

```text
/plugin install claude-security@claude-plugins-official
/claude-security            # välj Scan Changes före en PR
```

Triage av befintliga fynd: exportera SARIF från t.ex. GitHub code scanning eller en scanner som kan skriva SARIF, och ge filen till pluginet. Lista sedan de förkastade fynden och gå igenom några stickprov.

## Begränsningar

- Beta. Bara SARIF bekräftat som indata.
- PR-granskningen kräver API-nyckel (kostar per körning) och är riskabel i repon där obetrodda kan pusha.
- Patchar appliceras manuellt.

## Så kan Martin använda det

- **Före varje större PR i adon-infotech och adon-crm:** kör `/claude-security` → *Scan Changes* lokalt. Det kräver ingen CI-ändring och kostar bara din vanliga användning.
- **Kör `threat-model` en gång per projekt** och checka in resultatet; då har både människor och agenter en gemensam bild av vad som är känsligt (passar ihop med riskpolicyn i [riskstyrd kodgranskning](../arbetssatt/2026-12-22-anthropic-riskstyrd-kodgranskning.md)).
- **Om ni redan har Dependabot/code scanning:** låt pluginet triagera SARIF-exporten, så att teamet bara tittar på fynden som faktiskt är giltiga.
- **GitHub Action först i ett privat repo** där bara teamet kan pusha, och med en API-nyckel med utgiftstak.
- Hänger ihop med [LeaderboardCoup](2026-12-22-leaderboardcoup-skadliga-skills.md): installera säkerhetsverktyg från `claude-plugins-official`, inte från kataloger med topplistor.

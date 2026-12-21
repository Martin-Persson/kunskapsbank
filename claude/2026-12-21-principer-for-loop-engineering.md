---
titel: Principer för loop engineering – nio regler för agentloopar som inte spårar ur
datum: 2026-12-21
kalla: https://jonathannen.com/principles-of-loop-engineering/
nyhetsbrev: Programming Digest
taggar: [agentloopar, claude-code, hooks, ci, auto-merge, harness]
relevans: hög
---

## Sammanfattning

Jon Williams (14 dec 2026) kör agentloopar på företaget Pyn: loopar som arbetar själva, utvärderar resultatet och rättar sig. Han beskriver dem med reglerteknik. Målet är ett system som håller sig stabilt över tid, inte ett perfekt resultat i varje varv. Två förutsättningar krävs: ett mätbart eller observerbart mål, och att vissa försämringar tolereras eftersom de går att upptäcka och backa.

Hela artikeln lästes. Författarnamnet kommer från nyhetsbrevet; sidan själv anger det inte.

## Nyckelpunkter – de nio principerna

1. **Mottryck.** Varje loop har ett tak för öppna PR:er. När taket nås pausar loopen. Genomströmning: `T = C / (1 − A)`, där C är hur många PR:er människor hinner granska och A är andelen som auto-mergas. Med 77 manuella och 23 automatiska blir det 100. Vägen till 200 gick via högre A, inte mer granskning.
2. **Undvik cykler.** Varje utdata har *en* ägande loop, annars river looparna upp varandras arbete. Många mergekonflikter är en användbar signal på överlapp och pausar loopen.
3. **Slut loopen.** Mät vad som händer efter leverans: användning, buggar, sessionsinspelningar. Hos Pyn läser en agent PostHog-inspelningar, hittar fel och rättar dem.
4. **Ett syfte per loop.** Inga megaloopar. Dokumentation ligger i en egen schemalagd loop, så att den byggande agenten inte överdokumenterar småsaker.
5. **Kodbasen är harnessen.** Instruktioner, verktyg och utvärderare ligger i repot. En rättad instruktion påverkar allt senare arbete, en rättad bugg bara sig själv. Ungefär halva hans dag går till harnessen.
6. **En loop måste kunna ta bort.** Någon loop ska radera död kod, städa TODO:er och refaktorera dubbletter. Även harnessverktyg tas bort när en ny modell gör dem onödiga.
7. **Långsam återkoppling ger instabilitet.** Se åtgärderna nedan.
8. **En loop skriver inte om sina egna instruktioner.** Det gör en överordnad loop. Granskaren är aldrig den som skrev PR:en och använder en annan modell.
9. **Stoppvillkor och nödstopp.** PR-taket, konflikttröskeln och utvärderaren stoppar automatiskt. Arkitektur, säkerhet och gränssnitt väntar på en människa. Dessutom finns ett manuellt stopp för allt.

## Konkret: kommandon, inställningar, exempel

Tre snabba återkopplingspunkter från artikeln:

- **Lint vid varje filskrivning** via en `PostToolUse`-hook, med felmeddelanden skrivna som prompter ("gör så här i stället").
- **Snabbare CI:** från cirka 10 minuter till 90 sekunder, till stor del genom mindre kö till runners.
- **"Cold read":** en agent som inte sett PR-texten beskriver ändringen utifrån diffen, och en domare jämför med den riktiga beskrivningen. PR:er med betyg C eller sämre gick från 33 % (sep) till 15 % (okt) till 8 % (nov). En del beror på att PR:erna krympte (median 106 → 37 rader); med samma storleksmix blir det 28, 13 och 10 %. Under betyg A sker ingen auto-merge.

Egen skiss på hooken (inte från artikeln, kontrollera mot aktuell hooks-dokumentation):

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": ".claude/hooks/lint-file.sh" }]
      }
    ]
  }
}
```

```bash
#!/usr/bin/env bash
# .claude/hooks/lint-file.sh – exit 2 skickar stderr tillbaka till Claude
file=$(jq -r '.tool_input.file_path')
case "$file" in *.ts|*.tsx) ;; *) exit 0 ;; esac
out=$(npx eslint "$file" 2>&1) || { echo "$out" >&2; exit 2; }
```

Mall för en ny loop:

```markdown
Syfte (ett, mätbart):
Äger (filer/utdata):
Max öppna PR:er:
Återkoppling (vad mäts efter merge):
Stoppar när:
Kräver människa:
Vem ändrar instruktionerna:
```

## Begränsningar

- Erfarenhet från ett företag med hög volym (100 PR:er om dagen). Alla siffror är självrapporterade.
- Inga värden anges för PR-taket eller konflikttröskeln.
- Fungerar bara där rollback är billig. Datamigreringar är ett dåligt första mål.

## Så kan Martin använda det

- **Börja med en enda loop i ett repo**, till exempel veckovis borttagning av död kod i adon-crm med högst två öppna PR:er. Fyll i mallen ovan först.
- **Schemalagda Claude-uppgifter är redan loopar.** Kontrollera varje uppgift mot princip 4, 8 och 9: ett syfte, inga egna instruktionsändringar, tydligt stopp.
- **Lint-hooken** är den billigaste delen och hjälper varje /kort-körning. Kombinera med [egna linters](../devops/2026-12-10-egna-linters-och-auto-merge.md).
- **Cold read som CI-steg:** låt Claude beskriva diffen utan PR-texten och flagga skillnader. Det hittar smygändringar utanför kortet.
- Auto-merge avgörs av CI, inte av agenten, enligt [CLAUDE.md-förslaget](2026-12-20-claude-md-forslag-adon.md). Riskklassning: se [merge-risk](../arbetssatt/2026-12-21-laget-for-agentic-engineering-merge-risk.md).

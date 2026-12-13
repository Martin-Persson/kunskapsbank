---
titel: Samlad Claude-changelog med filter och RSS
datum: 2026-12-12
kalla: https://claude.com/changelog
nyhetsbrev: AlphaSignal
taggar: [claude-code, claude-platform, changelog, rss, omvarldsbevakning]
relevans: hög
---

## Sammanfattning

Anthropic har en samlad, publik changelog på <https://claude.com/changelog> för alla Claude-produkter: Claude-apparna, Claude Code, Claude Platform (API), Claude Duet, Managed Agents, Security, Science och Tag. Tidigare låg ändringarna utspridda i bloggposter, supportartiklar, plattformens release notes och Claude Codes egen changelog. Nu kan man filtrera på produkt och lanseringsstadium och prenumerera via RSS. AlphaSignal lyfte den 11 dec; sidan i sig lästes direkt.

## Nyckelpunkter

- **En plats för allt.** Varje post har datum, titel, kort beskrivning och taggar för produkt, stadium och funktion.
- **Filter på sidan:**
  - *Lanseringsstadium:* Beta, Generally available, Deprecated.
  - *Produkt:* Claude, Claude Code, Claude Duet, Claude Managed Agents, Claude Platform, Claude Science, Claude Security, Claude Tag.
  - *Övrigt:* Feature (t.ex. Artifacts, Memory, Plugins, Admin controls), Surface (CLI, IDE, Desktop, Slack, Chrome), Model, Department, Account type.
- **RSS:** sidan visar länken "Get updates by RSS" till `https://claude.com/changelog/rss.xml`.
- **Exempel på färska poster (9–11 dec 2026):**
  - *Async tools (GA, Platform/Managed Agents):* appen kan säga att ett verktyg fortfarande kör och skicka resultatet senare, så Claude jobbar vidare under tiden.
  - *Auto mode för egna verktyg i Managed Agents (beta):* egna verktyg kan få vilken behörighetspolicy som helst, även auto.
  - *Statussidan mäter upptid som andel lyckade requests* per API-modellklass, claude.ai och Claude Code (11 dec).
  - *Security Center (GA):* granskar säkerhetsinställningar för chatt, Cowork och Claude Code.
  - *IP Allowlist API (beta)* och *Admin API för projekttaggar (beta)* för Enterprise.
  - *Claude Duet ur research preview* (10 dec) – se [[2026-12-12-claude-duet]].

## Konkret: kommandon, inställningar, exempel

Filtrerade vyer (query-parametrarna kommer från AlphaSignals genomgång; kontrollera i webbläsaren):

```text
https://claude.com/changelog?product=claude-code
https://claude.com/changelog?product=claude-developer-platform
https://claude.com/changelog?stage=beta
https://claude.com/changelog?stage=ga
```

Prenumerera i en RSS-läsare (Feedly, NetNewsWire, Inoreader):

```text
https://claude.com/changelog/rss.xml
```

Läs flödet i ett skript (t.ex. i en schemalagd uppgift eller GitHub Action):

```bash
curl -s https://claude.com/changelog/rss.xml \
  | grep -oE '<title>[^<]+</title>' | head -20
```

## Begränsningar

- RSS-länken syns på sidan men själva flödet gick inte att hämta, varken 12 dec (verktyget nekade) eller vid nytt försök 13 dec (klientfel utan innehåll). Det kan bero på att servern blockerar automatiska hämtningar; testa i en vanlig RSS-läsare. Kontrollera att det svarar och om det går att filtrera per produkt innan något byggs på det.
- Filter-URL:erna ovan är hämtade från AlphaSignal, inte bekräftade mot sidan.
- Oklart hur den nya changelogen förhåller sig till Claude Codes egen changelog i docs (`code.claude.com/docs/en/changelog`). Den detaljerade versionslistan för CLI:t ligger troligen kvar där.
- Bara första sidan lästes; äldre poster är inte genomgångna.

## Så kan Martin använda det

- **Söndagsuppgiften:** låt veckogenomgången läsa `claude.com/changelog` (filtrerat på Claude Code och Platform) i stället för att leta i flera källor. RSS gör det enkelt att bara ta poster sedan förra söndagen.
- **Team-bevakning:** koppla RSS-flödet till en Slack- eller Teams-kanal så att teamet ser nya Claude Code-funktioner (hooks, auto mode, behörigheter) samma dag. Det minskar risken att CLAUDE.md-regler eller CI-flöden bygger på gammalt beteende.
- **Async tools** är intressant för adon-infotech och adon-crm om ni bygger egna agenter mot API:t: långsamma verktyg (t.ex. stora MongoDB-aggregeringar eller exportjobb) behöver inte blockera agentloopen.

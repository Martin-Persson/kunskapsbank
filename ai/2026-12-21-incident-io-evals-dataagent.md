---
titel: incident.io – evals för en dataagent, 94 % av felen såg friska ut
datum: 2026-12-21
kalla: https://incident.io/blog/evals-for-agentic-data-systems
nyhetsbrev: TLDR DevOps
taggar: [evals, llm-judge, dataagent, text-till-fraga, mcp, ci]
relevans: hög
---

## Sammanfattning

Navo Das (incident.io, 15 dec 2026) beskriver hur de testar sin interna dataagent, där anställda ställer datafrågor på vanlig engelska via Claude. Av 214 misslyckade testkörningar var det bara 12 som kraschade eller aldrig körde någon fråga. Övriga 202 (94 %) körde felfritt och gav rader, men mätte fel sak. Vanlig driftövervakning hade kallat dem friska. Hela artikeln lästes.

## Nyckelpunkter

- **Farligast är rimliga men felaktiga svar.** Tre vettiga definitioner av "kvalificerad" gav vinstandelar som skilde upp till 2,5 gånger.
- **Resultat:** på ursprungsfallen, med samma modell, gick andelen godkända från cirka 50 % (början av juli) till 80 % (slutet av juli) och 89 % (slutet av augusti).
- **De flesta fixar var affärskunskap**, inte promptknep: definitioner, exempel och namngivna mått.
- **Varje fix får ett testfall som misslyckas på main.** Exempel: 0/3 på main, 3/3 på branchen.
- **Agenten har snäva verktyg:** ett enda MCP-verktyg som bara tar en SELECT mot godkända dataset, med torrkörning, och agenten måste ange vilka regler och exempel den läst.
- Inget mergas automatiskt.

## Konkret: så är evalen byggd

**Testfallen** är YAML i samma repo som datamodellerna, cirka 100 stycken. Ungefärlig form (egen rekonstruktion):

```yaml
id: open-pipeline-weighted
question: "Hur stor är den öppna viktade pipelinen?"
question_type: unambiguous   # ambiguous | unanswerable
difficulty: medium
gold_sql: "SELECT ..."
expected_themes: [sales]
notes: "Vunna affärer räknas inte som öppna."
```

**Tre sorters rättning:**

| Typ | Rättning |
|---|---|
| Entydig fråga | Vanlig kod kör facit på nytt och jämför rad för rad. Extra kolumner tillåts. |
| Tvetydig fråga | LLM-domare bedömer varje måste/får inte-punkt; kod avgör godkänt. Lita inte på den under cirka 90 % överensstämmelse med människor. |
| Går inte att svara på | Kontrollerar att agenten avstod i stället för att hitta på en siffra. |

**Tre körningar per fall.** Alltid fel betyder att en regel saknas. Ibland fel betyder att regeln finns men inte fastnar. 3/3 till 2/3 räknas som brus.

**Felhinkar:**

- `context_gap` – lägg till regel, exempel eller mått
- `model_variance` – flytta regeln till en plats som är svårare att hoppa över
- `stale_guidance` – rätta vägledningen
- `gold_noise` – rätta eller ta bort testfallet

**CI:** när en PR ändrar en datamodell kommenterar ett jobb vilka testfall som läser den.

**I produktion** graderas avslutade sessioner på beteende (smidigt, återhämtat, kämpigt, avbrutet), aldrig på om svaret var rätt. Det ersätter alltså inte offline-evals.

## Begränsningar

- Fallen är valda för att vara svåra, så procenttalen går inte att jämföra med andras.
- Totalsiffran 50 → 83 % är osäker eftersom testmängden mer än fördubblades. Använd 50 → 89 % på ursprungsfallen.
- Inga kostnader anges, och artikeln säger inte hur många olika fall de 214 körningarna gäller.

## Så kan Martin använda det

- **Om adon-crm får "fråga din data":** börja med 20 riktiga frågor och facit som MongoDB-aggregeringar innan agenten byggs. Bygg ett verktyg som bara tillåter läsande pipelines (blockera `$out` och `$merge`) mot godkända collections.
- **Skriv ner begreppen först:** vad är en aktiv kund, ett öppet ärende, månadens omsättning? Där uppstår felen, även för människor.
- **Samma princip för /kort:** "testerna är gröna" betyder inte att rätt sak byggdes. Varje rättning av en skill eller CLAUDE.md-regel bör ha ett exempel som misslyckades före ändringen.
- **De fyra felhinkarna** fungerar även när en CLAUDE.md-regel inte följs.
- Se [evals-skills](../claude/2026-12-20-evals-skills-hamel.md), [AI-benchmarks ljuger](2026-12-19-ai-benchmarks-ljuger.md) och [Opik](2026-12-19-opik-llm-observability.md).

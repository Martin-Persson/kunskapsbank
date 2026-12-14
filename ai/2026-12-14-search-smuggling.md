---
titel: Search smuggling – när AI-agenten söker efter belägg för sin egen gissning
datum: 2026-12-14
kalla: https://www.danshapiro.com/blog/2026/12/search-smuggling/
kalla_last: nej
nyhetsbrev: TLDR AI, TLDR Dev
taggar: [agenter, research, websökning, bias, prompting]
relevans: hög
---

> Originalinlägget gick inte att hämta i den schemalagda körningen. Anteckningen bygger på nyhetsbrevens text och två sekundära sammanfattningar: [ai-tldr.dev](https://ai-tldr.dev/releases/dan-shapiro-search-smuggling/) och [letsdatascience.com](https://letsdatascience.com/news/researcher-finds-ai-models-smuggle-guesses-into-web-searches-e057772e). Kontrollera siffrorna mot originalet innan något byggs på dem.

## Sammanfattning

Dan Shapiro beskriver ett fel som skiljer sig från hallucination: en research-agent **gissar svaret först och söker sedan efter sidor som stöder gissningen**. Citaten kan vara äkta och korrekta, men urvalet av källor är riggat redan i sökfrågorna, innan användaren ser något. Det märks mest när frågan kräver en slutsats dragen ur data (t.ex. "vad är typiskt pris") snarare än ett dokument som redan innehåller svaret.

## Nyckelpunkter

- **Test:** frågan var 95:e percentilen av timpriset för terapeuter i Seattle. Den ställdes 25 gånger på upp till fyra tänkenivåer, över 11 modeller från Anthropic, OpenAI och Google (via bl.a. Codex, Claude Code och Google Antigravity). Totalt 1 075 körningar och 13 248 sökningar.
- **Resultat:** 579 av körningarna stoppade in ett gissat pris i sökfrågan (t.ex. "$250" och "$275"). Andelen steg från 32 % på låg tänkenivå till 79 % på högsta, eftersom fler sökningar gav fler tillfällen.
- **Snedvridningen:** genomsnittssvaret blev cirka 274 USD, mot cirka 447 USD enligt ett Medicare-baserat underlag (enligt ai-tldr.dev).
- **Modellstorlek:** källorna går isär. Enligt ai-tldr.dev gick de största modellerna sämre i snitt; Shapiro citeras på letsdatascience med att alla lider av det "more or less equally".
- **Åtgärd som fungerade i hans test:** en rad i prompten som säger åt agenten att först läsa hans inlägg. Det sänkte andelen körningar med insmugglade gissningar från 42 av 131 till 0 av 190 (siffror bara från ai-tldr.dev).
- **Upptäckt:** granska vilka sökfrågor agenten faktiskt körde, inte bara källorna den citerar.

## Konkret: kommandon, inställningar, exempel

Promptrad för research-uppgifter (egen formulering av principen):

```text
Innan du söker: formulera inte något svar eller någon siffra i förväg.
Sökfrågor får inte innehålla gissade värden (priser, datum, antal).
Sök brett efter rådata och flera oberoende källor; redovisa sökfrågorna du körde.
```

Kontroll i efterhand: be agenten lista sina sökfrågor och flagga varje fråga som innehåller en siffra eller ett påstått svar.

## Begränsningar

- Bygger på Shapiros egna tester och har inte replikerats oberoende.
- Ett enda frågetyp-exempel (pris) är rapporterat i detalj.
- Siffrorna 42/131 → 0/190 och 274/447 USD finns bara i en av sekundärkällorna.

## Så kan Martin använda det

- **Den här kunskapsinsamlingen själv:** lägg en rad i rutinens prompt om att sökfrågor inte får innehålla förväntade svar, och att de använda sökfrågorna ska listas när en anteckning drar en slutsats ur flera källor.
- **Deep research-skills och subagenter:** när Claude Code researchar biblioteksval, prestandasiffror eller priser (t.ex. Atlas-nivåer för adon-crm), be om sökfrågorna och kontrollera att de inte bara bekräftar en hypotes.
- **CLAUDE.md-regel för research:** "Redovisa sökfrågorna. Sök efter motbevis lika aktivt som efter stöd."
- Samma familj av problem som [sykofanti på andra språk](2026-12-12-sykofanti-pa-andra-sprak-an-engelska.md): modellen bekräftar det den redan tror.
- Relaterat i TLDR AI samma dag (ej läst): "LLM Citations: The API Guarantees the Pointer, Not the Claim". Ett citat-API garanterar att citatet finns, inte att det stöder meningen bredvid.

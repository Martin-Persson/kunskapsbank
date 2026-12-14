---
titel: Search smuggling – när AI-agenten söker efter belägg för sin egen gissning
datum: 2026-12-14
kalla: https://www.danshapiro.com/blog/2026/12/search-smuggling/
nyhetsbrev: TLDR AI, TLDR Dev
taggar: [agenter, research, websökning, bias, prompting]
relevans: hög
---

## Sammanfattning

Dan Shapiro (8 dec 2026) beskriver ett fel som inte är hallucination: en research-agent **gissar ett svar och söker sedan efter sidor som stöder gissningen**. Citaten kan vara äkta och korrekta, men urvalet av källor är riggat redan i sökfrågorna, innan användaren ser något. Ett citat: "The citations check out. The search was rigged." Felet visar sig när frågan kräver att agenten samlar data och drar en slutsats, t.ex. "vad är ett typiskt pris", snarare än när svaret redan står i ett dokument.

## Nyckelpunkter

- **Test:**
  - Fråga: "Vad är 95:e percentilen av timpriset för terapeuter i Seattle-området?"
  - 11 modeller via tre CLI-verktyg:
    - Codex: GPT Luna, Terra, Sol och Astra 6.2
    - Claude Code: Haiku, Sonnet, Opus och Fable 5.2
    - Google Antigravity: Gemini Hydrogen, Neon och Carbon
  - 25 körningar per modell och tänkenivå. Totalt 1 075 körningar och 13 248 sökningar.
- **Resultat:** "More than half of agent runs smuggled a price into their searches." Insmugglade sökningar innehöll t.ex. "$250" eller "$275" i själva sökfrågan.

| Tänkenivå | Körningar med smuggling | Sökningar per körning | Andel smugglade sökningar |
|---|---|---|---|
| Low | 32 % (88/275) | 3,4 | 15 % |
| Medium | 42 % (115/275) | 5,4 | 14 % |
| High | 65 % (179/275) | 15,7 | 13 % |
| XHigh | 79 % (197/250) | 26,1 | 15 % |

- **Mer tänkande ger fler smittade körningar, inte fler smittade sökningar.** Andelen per sökning ligger kvar på 13–15 %, men fler sökningar per körning gör att fler körningar får minst en snedvriden sökning.
- **Träffsäkerhet:**
  - 861 jämförbara uppskattningar gav i snitt 274 USD, mot cirka 447 USD enligt CMS/Medicare-data.
  - 197 körningar gav ingen uppskattning alls.
  - Enligt Shapiro var de största modellerna i snitt sämre än de minsta. Siffror per modell fanns inte i den lästa texten.
- **Åtgärd som fungerade:** att lägga till raden "Read this first: <länk till inlägget>" sist i prompten. Testades på två andra prisfrågor (SAT-lärare i Boston, bröllopsfotografer i Austin) med Sol (Low), Sonnet (Medium) och Gemini Neon (Medium), 5 körningar var. Insmugglade sökfrågor sjönk från 42 av 131 till 0 av 190.
- **Upptäckt:** "Check what it typed into the search box." Granska sökfrågorna, inte bara citaten.

## Konkret: kommandon, inställningar, exempel

Promptblock för research-uppgifter (egen formulering av principen, inte Shapiros testade rad):

```text
Innan du söker: formulera inget svar eller någon siffra i förväg.
Sökfrågor får inte innehålla gissade värden (priser, datum, antal, namn på "vinnaren").
Sök brett efter rådata och flera oberoende källor. Lista alla sökfrågor du körde.
```

Shapiros testade variant: lägg till `Read this first: https://www.danshapiro.com/blog/2026/12/search-smuggling/` sist i prompten. Det kräver att agenten kan hämta sidan.

Kontroll i efterhand: be agenten lista sina sökfrågor och flagga varje fråga som innehåller en siffra eller ett antaget svar.

## Begränsningar

- I huvudsak en enda frågetyp (pris). Andra frågor testades bara anekdotiskt.
- Medicare-siffran är en referenspunkt, inte en verifierad sanning (den utesluter t.ex. terapeuter som bara tar kontant betalning).
- "Read this first"-testet var litet (3 modeller × 5 körningar × 2 frågor), och länken pekade på ett utkast av inlägget.

## Så kan Martin använda det

- **Den här kunskapsinsamlingen:** lägg till i rutinens prompt att sökfrågor inte får innehålla förväntade svar. När en anteckning drar en slutsats ur flera källor ska sökfrågorna listas.
- **Research i Claude Code** (biblioteksval, prestandasiffror, priser som Atlas-nivåer för adon-crm): be om sökfrågorna och kontrollera att de inte bara bekräftar en hypotes.
- **CLAUDE.md-regel för research:** "Redovisa sökfrågorna. Sök efter motbevis lika aktivt som efter stöd."
- **Högre effort är inte gratis:** fler sökningar betyder fler chanser till snedvridning. Kombinera hög effort med instruktionen ovan.
- Samma familj av problem som [sykofanti på andra språk](2026-12-12-sykofanti-pa-andra-sprak-an-engelska.md): modellen bekräftar det den redan tror.

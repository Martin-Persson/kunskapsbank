---
titel: Strukturerad data – HTML-tabell vs CSS grid för skärmläsare
datum: 2026-12-14
kalla: https://htmhell.dev/adventcalendar/2026/12/
nyhetsbrev: TLDR Dev
taggar: [tillgänglighet, html, css, tabeller, frontend]
relevans: medel
---

## Sammanfattning

Krisztina Závecz (HTMHell adventskalender, 12 dec 2026) byggde samma tabell på fem sätt och testade dem med skärmläsare. Tabellen var en användartabell med en Name-kolumn som spänner över flera kolumner, City, Country och en spännande sidfot. Testmiljöer: NVDA + Firefox och JAWS + Chrome på Windows med standardinställningar. VoiceOver testades av sajtens ägare.

Slutsats: **använd `<table>` för tabelldata.** Det hjälper inte att bygga om tabellen i CSS grid med ARIA-roller, och det blir sämre ju mer man spänner celler. Citat: "Don't let grid's great responsive opportunities carry you away."

## Nyckelpunkter

| Variant | NVDA | JAWS | VoiceOver |
|---|---|---|---|
| 1. Semantisk `<table>` | Korrekt struktur, Ctrl+Alt+pilar fungerar, även spännande kolumner | Bäst | Fullt tillgänglig |
| 2. Platt grid utan roller | Läses i DOM-ordning, inget tabelläge | "there are no tables on this page" | Semantik borta, innehåll kvar |
| 3. Platt grid + `role=table/columnheader/cell` | Tabell och rubriker annonseras, men inga rader | "20 kolumner och 1 rad" för en 5×4-tabell | Inget innehåll nåbart |
| 4. Radgrupperat grid med `display: contents` + `role=row` | Struktur, men spännande kolumn förstör rad- och kolumnräkningen | Navigering hoppar fel vid spännande celler | Inget innehåll nåbart |
| 5. `<table>` stylad med `display: grid` | Bra och responsiv, men spännande rubriker bryter strukturen | Samma | Fullt tillgänglig |

- Författaren gav variant 2 betyget "0/10, would not recommend".
- `display: contents` flaggas som en tillgänglighetsrisk eftersom beteendet varierar mellan webbläsare.

## Konkret: kommandon, inställningar, exempel

Säkraste responsiva mönstret enligt artikeln: behåll tabellen och låt den skrolla horisontellt.

```html
<div class="table-scroll" role="region" aria-labelledby="users-caption" tabindex="0">
  <table>
    <caption id="users-caption">Användare</caption>
    <thead><tr><th scope="col">Namn</th><th scope="col">Stad</th><th scope="col">Land</th></tr></thead>
    <tbody>…</tbody>
  </table>
</div>
```

```css
.table-scroll { overflow-x: auto; }
```

(`role="region"`, `tabindex` och `aria-labelledby` är vanlig praxis för att skrollytan ska gå att nå med tangentbordet. Det är ett eget tillägg, inte något artikeln anger.)

Måste det vara grid:

- Använd `table`, `row`, `columnheader` och `cell`.
- Håll strukturen enkel, utan spännande celler.
- Testa med riktiga skärmläsaranvändare.

## Begränsningar

- Två kombinationer av skärmläsare och webbläsare på Windows, plus VoiceOver testat av någon annan. Inga mobila skärmläsare.
- Exempelkoden finns i CodePen-länkar som inte lästs här.

## Så kan Martin använda det

- **Datatabeller i adon-crm och adon-infotech** (kundlistor, rapporter): använd `<table>` med `<caption>`, `<th scope>` och en skrollcontainer på mobil, i stället för div-grid. Fungerar bra ihop med TanStack Table, som renderar riktiga tabellelement.
- **CLAUDE.md-regel:** "Tabelldata renderas med `<table>`/`<th scope>`. Bygg inte tabeller med div + CSS grid. På mobil: horisontell skroll, inte omflyttning till kort, om inte designen kräver det."
- **Review-check:** lägg in en axe/Playwright-kontroll (`@axe-core/playwright`) på sidor med tabeller i CI.

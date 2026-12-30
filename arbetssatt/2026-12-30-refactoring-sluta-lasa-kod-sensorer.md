---
titel: Refactoring inför 2027 – sluta läsa koden, bygg sensorer i stället, och se juniorernas styrkor
datum: 2026-12-30
kalla: https://refactoring.fm/
kalla_last: nej
nyhetsbrev: Refactoring
taggar: [arbetssatt, kodgranskning, prestandatester, guardrails, juniorer, prediktioner, tolaria]
relevans: medel
---

> Bygger på mejlets text, Luca Rossis gratisessä *End of the year reflections* (30 dec 2026). Inga länkar följdes. Den exakta webbadressen är okänd, så `kalla` pekar på startsidan.

## Sammanfattning

Luca Rossi ser tillbaka på 2026. Det viktigaste för honom var att han själv byggde en riktig produkt, Tolaria, en open source-app för markdown-anteckningar med cirka 20 000 GitHub-stjärnor (se [Tolaria-anteckningen](2026-12-23-tolaria-tat-loop-vs-kanban.md)). Han lägger ungefär halva sin tid på att bygga, men skriver knappt någon kod för hand längre. Han hänvisar till AMD:s AI-chef Anush Elangovan, som lägger 40 % av sin tid på kod för att behålla känslan för vad som är möjligt.

Essän avslutas med tre prediktioner för 2027. Den första är den mest användbara för en utvecklare.

## Nyckelpunkter

**1. "Vi slutar läsa kod" – i friska team.**
Rossi tror att det blir normalt att inte läsa det mesta av koden. Det fungerar bara om teamet har byggt skydd som gör läsningen onödig. Frågan att ställa är: varför behöver jag fortfarande läsa den här koden? Behövs fler guardrails, mer dokumentation, fler evals?

Hans exempel: prestanda var det sista skälet till att han läste Tolarias editorkod. Han lade in mätning av de vanligaste åtgärderna (öppna en anteckning, växla mellan rich text och rå markdown med mera). Sedan gjorde han mätningarna till **tester med tröskelvärden**. Om en ändring gör något långsammare än gränsen måste agenten gå tillbaka och fixa det. Därefter behövde han inte läsa den koden längre.

Hans slutsats: tiden som sparas på kodgranskning bör gå till att bygga **bättre sensorer** som kontrollerar varje ändring mot de egenskaper man vill ha. Han nämner också Lean och formella bevis som något agenter kanske kan skriva åt oss.

**2. Närmare maskinen, i språk vi inte förstår.**
Om människor inte läser koden spelar högnivåspråk mindre roll. Rust växer snabbast, eftersom det är snabbt och har bra guardrails och felmeddelanden som agenter kan lära sig av. Han nämner Blood (ett nytt språk från teamet bakom OpenCode med inbyggd verifiering) och Vercels zerolang, där agenter skriver maskinkod direkt utifrån en markdown-beskrivning.

**3. Juniorer blir bra, men många företag förstår det inte.**
Rossi tar tillbaka sin prediktion från 2024 om att juniorer skulle få det svårt. En junior kan sakna år av erfarenhet av att bygga, men ha tio år som användare av de bästa apparna, alltså smak. Med AI kan den smaken användas tidigare. Han tror att det blir ett läge där det lönar sig att anställa nyutexaminerade.

**Övrigt:** Refactoring blir tre mejl i veckan från 2027: idéer på måndagar, en betald essä på onsdagar och en podd på fredagar.

## Konkret: kommandon, inställningar, exempel

**Prestandasensor som test** (Rossis idé, översatt till en webbapp):

```ts
// tests/perf/customer-list.perf.test.ts  (Playwright)
test("kundlistan laddar under 800 ms med 1 000 kunder", async ({ page }) => {
  await seedCustomers(1000);
  const start = Date.now();
  await page.goto("/customers");
  await page.getByRole("row").nth(50).waitFor();
  expect(Date.now() - start).toBeLessThan(800);
});
```

Komplettera med en budget för MongoDB-frågor, till exempel ett test som kör `explain()` på de viktigaste frågorna och kräver att de använder ett index (`IXSCAN`, inte `COLLSCAN`).

**Frågan att ställa i retron:** "Vilken kod läste vi i granskningen den här sprinten, och vilken sensor (test, lint, typ, eval) hade gjort att vi slapp?"

## Begränsningar

- Det här är prediktioner och en personlig årsöversikt, inte belagda resultat.
- "Sluta läsa kod" är riskabelt i team utan stark testtäckning. Rossi betonar själv att det bara gäller friska team.
- Delarna om nya språk som Blood och zerolang är spekulativa och oprövade.

## Så kan Martin använda det

- **Gör prestanda till tester i adon-infotech:** mät de tyngsta vyerna och API-routes, och lägg tröskelvärden i CI. Då kan agenten själv upptäcka och rätta en försämring, och granskaren slipper leta efter den.
- **Inventera varför ni läser kod i PR-review.** Varje återkommande granskningskommentar är en kandidat för en lint-regel, ett test eller en CLAUDE.md-regel. Se [egna linters och auto-merge](../devops/2026-12-10-egna-linters-och-auto-merge.md) och [Senior SWE-bench](../ai/2026-12-30-senior-swe-bench.md) för vilka kvaliteter som brukar brista.
- **adon-crm:** börja med en indexsensor (`explain()`-test) för kund- och aktivitetsfrågorna, eftersom det är där datamängden växer.

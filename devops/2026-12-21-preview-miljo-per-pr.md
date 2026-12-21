---
titel: En previewmiljö per PR i stället för delad staging (Refactoring)
datum: 2026-12-21
kalla: Refactoring, mejlet "Monday Ideas – Edition 239" (21 dec 2026)
nyhetsbrev: Refactoring
taggar: [preview-miljo, staging, ci, pr-review, vercel, mongodb]
relevans: medel
---

Läst: hela mejlets avsnitt. Mejlet hänvisar till en fördjupning, "Do You Need Staging in 2026?", som sökningen inte hittade. Den äldre versionen från 2022, <https://refactoring.fm/p/do-you-need-staging>, ligger bakom betalvägg och lästes bara i den öppna inledningen.

## Sammanfattning

Luca Rossi menar att delad staging blir en flaskhals när AI ökar antalet ändringar: de köar och klumpas ihop. Hans förslag är en miljö per branch eller PR som skapas automatiskt, granskas av produkt och design, och försvinner när PR:en stängs. Går den sönder vet man vems ändring det var.

## Nyckelpunkter

- **Nära produktion**, utan att låtsas vara samma sak. Den ska fånga sådant CI missar, som dataintegration och samspel mellan tjänster.
- **Komplement till flaggor och canary.** Preview minskar risken före merge, gradvis utrullning efter.
- **Lätt att skapa och kasta.** Krånglar det slutar folk använda den.
- **Staging håller sällan måttet** (2022-artikeln): de flesta sparar in på data och infrastruktur, och då missas just de fel den skulle fånga.
- **Delad staging kan finnas kvar** för reglerad data eller svåra migreringar, men som val och inte som grind.

## Konkret: för Next.js och MongoDB

Egna förslag, inte från mejlet:

- Vercel och liknande plattformar ger en URL per PR. Databasen är det svåra.
- Ge varje PR ett eget databasnamn i ett **separat testkluster**, seedat med påhittad data:

```ts
const pr = process.env.VERCEL_GIT_PULL_REQUEST_ID
const dbName = pr ? `preview_pr_${pr}` : process.env.MONGODB_DB
```

- Ta bort databasen i ett CI-jobb när PR:en stängs (`on: pull_request: types: [closed]`).
- Använd aldrig produktionsnycklar i previewmiljöer, och skydda URL:erna med inloggning.

## Begränsningar

- Ett kort resonemang utan mätdata.
- Kostar mer när systemet består av många tjänster.

## Så kan Martin använda det

- **I /kort-flödet:** låt Claude testa mot PR:ens preview-URL och bifoga skärmbilder, i stället för att bara köra lokalt.
- **Kontrollera adon-crm och adon-infotech:** delar previewmiljöerna databas i dag? Då kan en PR:s migrering störa en annans.
- Se [feature management](2026-12-16-feature-management-ai-refactoring.md) för delen efter merge.

---
titel: En previewmiljö per PR i stället för delad staging (Refactoring)
datum: 2026-12-21
kalla: Refactoring, mejlet "Monday Ideas – Edition 239" (21 dec 2026)
nyhetsbrev: Refactoring
taggar: [preview-miljo, staging, ci, pr-review, vercel, mongodb]
relevans: medel
---

Läst: hela mejlets avsnitt och, vid ett nytt försök samma kväll, den öppna delen av [Do You Need Staging in 2026?](https://refactoring.fm/p/do-you-need-staging-in-2026) (7 okt 2026). Den har betalvägg från avsnittet "What still holds", så resonemanget om vad AI ändrar, skydden före merge, previewmiljöerna och slutchecklistan är inte lästa. Artikeln är sponsrad av Upsun. Även 2022 års version, <https://refactoring.fm/p/do-you-need-staging>, har betalvägg efter inledningen.

## Sammanfattning

Luca Rossi menar att delad staging blir en flaskhals när AI ökar antalet ändringar: de köar och klumpas ihop. Hans förslag är en miljö per branch eller PR som skapas automatiskt, granskas av produkt och design, och försvinner när PR:en stängs. Går den sönder vet man vems ändring det var.

## Nyckelpunkter

- **Nära produktion**, utan att låtsas vara samma sak. Den ska fånga sådant CI missar, som dataintegration och samspel mellan tjänster.
- **Komplement till flaggor och canary.** Preview minskar risken före merge, gradvis utrullning efter.
- **Lätt att skapa och kasta.** Krånglar det slutar folk använda den.
- **Staging håller sällan måttet** (2022, upprepat 2026): de flesta sparar in på data och infrastruktur, och då missas just de fel den skulle fånga.
- **Staging gör releaser långsammare:** man väntar, klumpar ihop ändringar, deployar bara på förmiddagar och bråkar om vems ändring som förstörde.
- **Alternativet från 2022:** små diffar, starka automatiska tester, feature flags, gradvis utrullning och bra observability i produktion. Till det kommer previewlänkar och molnbaserade utvecklingsmiljöer.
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

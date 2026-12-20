---
titel: Cloudflare Artifacts – Git för agenter skalat till 40 miljoner repon på 3 månader
datum: 2026-12-11
kalla: https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/
nyhetsbrev: TLDR Dev, TLDR DevOps
taggar: [systemdesign, cloudflare, durable-objects, sqlite, git, agenter, skalning]
relevans: medel
---

## Sammanfattning

Cloudflare Artifacts är Git-lagring för AI-agenter och plattformar som skapar många kortlivade repon (ett per projekt, session eller uppgift). Tjänsten är nu GA och växte till över 40 miljoner repon på tre månader: över 500 000 nya per dag (topp 750 000), median­storlek ca 120 KB och ca 1,5 miljarder operationer per månad. Inlägget (Dina Kozlov, Zebulon Piasecki och Dhruvil Moradiya, 10 dec 2026) handlar om hur arkitekturen klarade det: **ett Durable Object med inbäddad SQLite per repo**. Siffrorna i andrahandskällorna stämmer med originalet.

## Nyckelpunkter

- **Ett repo = ett Durable Object.** Ger isolering och serialiserade skrivningar. Två agenter som uppdaterar samma branch: den ena lyckas, den andra avvisas – inget separat låssystem behövs. Inaktiva repon kostar bara lagring.
- **Lagring:** råa komprimerade Git-objekt plus SQL-tabeller för commits, träd och historik. Vanlig `git clone/push` fungerar mot de råa objekten.
- **Strömmande push:** packfilen tolkas och verifieras medan den kommer in och sparas i SQLite i små batchar. Raderna är dolda tills pushen är validerad och blir sedan synliga utan att kopieras igen. `AsyncLocalStorage` håller reda på varje push staging-id, och koden lämnar tillbaka kontrollen till event-loopen mellan chunkar så att läsningar kan köras under stora pushar.
- **Snabba läsningar:** `readFile`/`readTree` frågar SQL-tabellerna i stället för att packa upp blobbar, med en minnescache framför SQLite.
- **Ingen komprimering två gånger:** basobjekt sparas med klientens exakta komprimerade bytes, och kloner strömmas byte för byte med objektlistan i SQLite i stället för i minnet.
- **128 MB minnesgräns per Durable Object.** Git-motorn skrevs först i Zig (WebAssembly, ~100 KB) och sedan om i TypeScript med Web Streams. Lärdom: att hålla sig under gränsen handlade mer om strömning hela vägen än om språkval. Minnet beror nu på objektstorlek, inte repo- eller pushstorlek.
- **Säker migrering:** båda motorerna delar samma tabeller för objekt och refs (bara additiva schemaändringar) och kördes parallellt bakom en feature flag som kontrollerades vid varje Git-operation. Utrullningen till tiotals miljoner repon krävde ingen datamigrering. Nu körs hela Artifacts i ett språk, så samma team och verktyg täcker API, Git-protokoll och lagring.
- **Direkta fil-API:er** (`readFile`, `readTree`, `readCommit` och Workers-bindningar) växte 200 gånger till 30 miljoner läsningar per dag vid ca 42 ms p50 – nu använda av fler konton än `git pull`. Appar kan läsa filer utan att starta en container.
- **Kortlivade, repo-scopade tokens** för varje sandlåda eller agent i stället för långlivade SSH-nycklar/PAT:ar. Hundratals miljoner skapas per månad.
- **Shallow fork:** kopierar ett commits träd som en enda commit till ett tomt repo, utan historik och brancher (mallar forkas över 60 000 gånger per dag).
- **Lokal utveckling:** skapa repon, importera över HTTPS, utfärda tokens och klona/pusha lokalt. Lokala repon skickar samma händelser som produktion (create, fork, push, token create/revoke osv.), så händelsedrivna Workflows kan testas lokalt.
- **Dataresidens:** namespaces kan låsas till EU eller USA.

## Konkret: kommandon, inställningar, exempel

Shallow fork via REST (från inlägget):

```bash
curl -X POST "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces/$NAMESPACE/repos/my-project/shallow-fork" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"source": {"namespace": "templates", "name": "starter"}, "commit": "<sha>", "message": "Nytt projekt från mall"}'
```

Inlägget visar inga kodexempel för Workers-bindningarna (`readFile`, `readTree`, `readCommit`).

Prissättning enligt inlägget:

| | Workers Free | Workers Paid |
|---|---|---|
| Operationer | 1 000/dag | 10 000/mån ingår, sedan 0,15 USD per 1 000 |
| Lagring | 100 MB totalt (max 32 MB/repo) | 1 GB ingår, sedan 0,50 USD/GB-månad |
| Repon (kommer snart) | Upp till 1 000 | 100 000/mån ingår, sedan 0,01 USD per repo |

## Begränsningar

- p95/p99-latens och genomströmning för stora pushar är inte publicerade.
- Skrivningar är serialiserade per repo – bra för konsistens, men ett repo med många samtidiga skrivare blir en flaskhals.
- Inte tänkt som ersättning för stora monorepon som människor arbetar i.

## Så kan Martin använda det

- **Mönstret "en isolerad enhet per tenant"** (ett Durable Object eller en SQLite per kund/repo) är värt att ha i bakhuvudet för adon-crm: serialiserade skrivningar per kund löser många samtidighetsproblem utan lås. I MongoDB motsvaras det närmast av att hålla skrivningar per tenant i ett dokument/kollektion med optimistisk låsning.
- **Strömma i stället för att buffra** vid importer och exporter (t.ex. stora CSV-importer av kunddata i adon-crm): Web Streams i Node/Next.js route handlers håller minnet konstant.
- **Feature flag per operation vid motorbyte** är ett bra sätt att byta implementation (t.ex. ny kampanjberäkning) med möjlighet att backa direkt.
- **Kortlivade, scopade tokens för agenter:** samma princip bör gälla när Claude Code eller CI-agenter får åtkomst till repon och databaser – se [Workload Authorization Grant](../claude/2026-12-10-workload-authorization-grant.md).
- Relaterat: [Cloudflare cf CLI för agenter](../devops/2026-12-10-cloudflare-cf-cli-for-agenter.md).

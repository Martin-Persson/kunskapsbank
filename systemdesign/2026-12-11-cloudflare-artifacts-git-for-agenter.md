---
titel: Cloudflare Artifacts – Git för agenter skalat till 40 miljoner repon på 3 månader
datum: 2026-12-11
kalla: https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/
kalla_last: nej
nyhetsbrev: TLDR Dev, TLDR DevOps
taggar: [systemdesign, cloudflare, durable-objects, sqlite, git, agenter, skalning]
relevans: medel
---

> Originalinlägget på blog.cloudflare.com dök inte upp i sökningen och lästes inte direkt. Anteckningen bygger på nyhetsbreven och tre sekundärkällor som refererar inlägget: [wpnews](https://wpnews.pro/news/what-we-learned-from-scaling-git-to-40-million-repos-in-3-months), [mlq.ai](https://mlq.ai/news/cloudflare-artifacts-reaches-general-availability-after-scaling-git-to-40-million-repos-in-90-days/) och [dev.to](https://dev.to/paullovelace/cloudflare-artifacts-is-generally-available-git-storage-for-ai-agents-free-tier-included-3odh).

## Sammanfattning

Cloudflare Artifacts är Git-lagring för AI-agenter och plattformar som skapar många kortlivade repon (ett per projekt, session eller uppgift). Tjänsten är nu GA och växte till över 40 miljoner repon på tre månader: över 500 000 nya per dag (topp 750 000), median­storlek ca 120 KB och ca 1,5 miljarder operationer per månad. Inlägget handlar om hur arkitekturen klarade det: **ett Durable Object med inbäddad SQLite per repo**.

## Nyckelpunkter

- **Ett repo = ett Durable Object.** Ger isolering och serialiserade skrivningar. Två agenter som uppdaterar samma branch: den ena lyckas, den andra avvisas – inget separat låssystem behövs. Inaktiva repon kostar bara lagring.
- **Lagring:** råa komprimerade Git-objekt plus SQL-tabeller för commits, träd och historik. Vanlig `git clone/push` fungerar mot de råa objekten.
- **Strömmande push:** stora pushar strömmas in i SQLite i små batchar. Raderna är dolda tills pushen är validerad och blir sedan synliga utan att kopieras igen.
- **128 MB minnesgräns per Durable Object.** Git-motorn skrevs först i Zig (WebAssembly, ~100 KB) och sedan om i TypeScript med Web Streams. Lärdom: att hålla sig under gränsen handlade mer om strömning hela vägen än om språkval. Minnet beror nu på objektstorlek, inte repo- eller pushstorlek.
- **Säker migrering:** båda motorerna kördes parallellt bakom en feature flag som kontrollerades vid varje Git-operation, utan datamigrering.
- **Direkta fil-API:er** (`readFile`, `readTree`, `readCommit` och Workers-bindningar) växte 200 gånger till 30 miljoner läsningar per dag vid ca 42 ms p50 – nu använda av fler konton än `git pull`. Appar kan läsa filer utan att starta en container.
- **Kortlivade, repo-scopade tokens** för varje sandlåda eller agent i stället för långlivade SSH-nycklar/PAT:ar. Hundratals miljoner skapas per månad.
- **Shallow fork:** `/shallow-fork` kopierar ett commits träd som en enda commit till ett tomt repo (mallar forkas över 60 000 gånger per dag).
- **Dataresidens:** namespaces kan låsas till EU eller USA.

## Konkret: kommandon, inställningar, exempel

Prissättning enligt sekundärkällorna (kontrollera mot Cloudflares prissida):

| | Workers Free | Workers Paid |
|---|---|---|
| Operationer | 1 000/dag | 10 000/mån ingår, sedan 0,15 USD per 1 000 |
| Lagring | 100 MB totalt (max 32 MB/repo) | 1 GB ingår, sedan 0,50 USD/GB-månad |

## Begränsningar

- Siffrorna kommer från andrahandskällor; p95/p99-latens och genomströmning för stora pushar är inte publicerade.
- Inte tänkt som ersättning för stora monorepon som människor arbetar i.

## Så kan Martin använda det

- **Mönstret "en isolerad enhet per tenant"** (ett Durable Object eller en SQLite per kund/repo) är värt att ha i bakhuvudet för adon-crm: serialiserade skrivningar per kund löser många samtidighetsproblem utan lås. I MongoDB motsvaras det närmast av att hålla skrivningar per tenant i ett dokument/kollektion med optimistisk låsning.
- **Strömma i stället för att buffra** vid importer och exporter (t.ex. stora CSV-importer i Navigator): Web Streams i Node/Next.js route handlers håller minnet konstant.
- **Feature flag per operation vid motorbyte** är ett bra sätt att byta implementation (t.ex. ny kampanjberäkning) med möjlighet att backa direkt.
- **Kortlivade, scopade tokens för agenter:** samma princip bör gälla när Claude Code eller CI-agenter får åtkomst till repon och databaser – se [Workload Authorization Grant](../claude/2026-12-10-workload-authorization-grant.md).
- Relaterat: [Cloudflare cf CLI för agenter](../devops/2026-12-10-cloudflare-cf-cli-for-agenter.md).

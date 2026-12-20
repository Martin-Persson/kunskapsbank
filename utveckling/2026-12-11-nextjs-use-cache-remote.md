---
titel: Cachar din Next.js-app verkligen? 'use cache' vs 'use cache: remote'
datum: 2026-12-11
kalla: https://blog.sentry.io/nextjs-use-cache/
nyhetsbrev: TLDR Dev
taggar: [nextjs, caching, cache-components, vercel, prestanda, observability, mongodb]
relevans: hög
---

## Sammanfattning

Sentry (Sergiy Dybskiy, Charly Gomez, Sigrid Huemer, 10 dec 2026) visade att `'use cache'` i Next.js 16 kan se ut att fungera men i praktiken aldrig träffa cachen. I deras testapp hoppade andra sidladdningen över databasen under `next start`, men på Vercel kördes samma funktion vid varje request med noll cacheträffar.

Två saker lurade dem:

1. **Sidskalet döljer problemet.** En sida kan levereras från CDN:en (`x-vercel-cache: HIT`) medan en cachad funktion som körs vid request-tid (t.ex. pris som beror på en cookie, inuti Suspense) ändå frågar databasen varje gång. Headern säger bara att *skalet* var cachat.
2. **Standardhanteraren sparade ingenting.** `'use cache'` använder `default`-hanteraren, vars minneslager var avstängt i deras Vercel-deploy. Det var inte kallstarter: även två anrop i samma request missade. `'use cache: remote'` använder `remote`-hanteraren som Vercel tillhandahåller (Runtime Cache, regional och delad mellan instanser) – och då träffade cachen.

Next.js-dokumentationen bekräftar att hostingleverantörer kan byta ut standardhanteraren och att vissa inte sparar `use cache`-resultat vid körning. Observerat på Next.js 16.4.

## Nyckelpunkter

**Var `'use cache'`-resultat hamnar**

| Miljö | Lagring |
|---|---|
| `next start` (en process) | I processminnet |
| Självhostat, flera processer | Per process |
| Självhostat med `cacheHandlers` (t.ex. Redis) | Delat |
| Vercel | Sparades inte (i deras exempel) |

**De tre direktiven**

| | `'use cache'` | `'use cache: remote'` | `'use cache: private'` |
|---|---|---|---|
| Serverlagring | Minne/handler | Remote handler | Ingen |
| Delas mellan | Användare | Användare och instanser | Bara klienten |
| Läsa cookies/headers direkt | Nej (skicka som argument) | Nej (skicka som argument) | Ja |
| Extra kostnad | Ingen | Lagring + nätverk | Ingen |

- Nästling: remote i remote och remote i `use cache` är okej; remote i private och private i remote är ogiltigt.
- `use cache` påverkar fortfarande prefetch och klientens stale-tider även utan serverlagring.

**Sentrys mätningar (p50, 50 requests):** 100 ms arbete tog 101 ms beräknat mot 6,4 ms från remote-cache; 20 ms arbete tog 21 ms mot 13 ms. Varje träff kostar ett nätverksanrop (~10 ms), och Vercel debiterar läsningar och skrivningar.

## Konkret: kommandon, inställningar, exempel

```ts
// next.config.ts – krävs (Next.js 16.0+)
import type { NextConfig } from 'next'
const nextConfig: NextConfig = { cacheComponents: true }
export default nextConfig
```

```ts
// lib/pricing.ts
import { cacheLife, cacheTag } from 'next/cache'

export async function getPrice(productId: string, currency: string) {
  'use cache: remote'
  cacheTag(`product-price-${productId}`)
  cacheLife({ expire: 3600 }) // 1 timme
  return db.products.getPrice(productId, currency)
}

// I komponenten: läs cookien utanför och skicka in som argument
// const currency = (await cookies()).get('currency')?.value ?? 'SEK'
// const price = await getPrice(id, currency)
```

Invalidera vid skrivning: `revalidateTag(\`product-price-${id}\`)` i server action/route som ändrar priset. `await connection()` från `next/server` skjuter upp arbete till request-tid.

**Mäta:** med `@sentry/nextjs` 11.9.0+ skapas `cache.get`- och `cache.put`-spans. Filtrera `span.op:cache.get` och gruppera på `cache.hit`. Mönstret "miss, put, miss, put" betyder att cachen inte används. `code.file.path` på `cache.put` pekar ut funktionen.

**Checklista**

- [ ] `cacheComponents: true` och Next.js ≥ 16.0.
- [ ] Request-värden (cookies, headers) läses utanför och skickas som argument.
- [ ] Logga eller räkna DB-anrop i funktionen: två körningar för samma argument = ingen återanvändning.
- [ ] Anropa samma cachade funktion två gånger i en request – andra ska träffa.
- [ ] Lita inte på `x-vercel-cache: HIT`; den gäller bara skalet.
- [ ] Cachenyckeln har få unika värden (kategori snarare än prisfilter, språk snarare än användar-id).
- [ ] `cacheLife` matchar hur ofta datan ändras, och `revalidateTag` sitter i skrivvägen.

## Begränsningar

- Undvik remote om operationen redan är snabb (< ~50 ms), om nycklarna nästan alltid är unika (sökfilter, per användare), om datan ändras var sekund/minut, eller om du redan har ett KV-lager runt datalagret.
- Persistens mellan deployer kräver en hållbar handler; nycklar beror på funktionskod, Next.js-version och env-variabler lästa med namn (dynamisk `process.env[x]` bryter återanvändningen).
- Statisk export stöds inte.
- Sentrys Vercel-beteende är ett teams observation, inte ett officiellt Vercel-uttalande. Verifiera i egen deploy.

## Så kan Martin använda det

- **Granska adon-infotech och adon-crm:** sök efter `'use cache'` och kontrollera med checklistan ovan om de faktiskt träffar i produktion. Särskilt funktioner som anropas inuti Suspense-gränser där cookies/tenant läses.
- **MongoDB-aggregeringar** för dashboards (t.ex. kampanjstatistik per kund och dag) är typiska kandidater för `'use cache: remote'` med `cacheTag` per kund och `revalidateTag` när ny data skrivs.
- **Självhostat?** Sätt `cacheHandlers` mot Redis, annars blir cachen per process.
- **CLAUDE.md-regel:** "Använd `'use cache: remote'` för dyra DB-anrop vid request-tid; läs aldrig cookies/headers inuti cachade funktioner; lägg alltid till `cacheTag` och motsvarande `revalidateTag`."
- Koppla till [React-ramverk och Next.js App Router](2026-12-10-react-ramverk-overhead-nextjs.md).

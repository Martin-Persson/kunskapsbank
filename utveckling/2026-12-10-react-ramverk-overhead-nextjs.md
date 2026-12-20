---
titel: Hur snabbt kan ett React-ramverk vara? – overhead per request, Next.js App Router vs andra
datum: 2026-12-10
kalla: https://putnami.dev/blog/how-fast-can-a-react-framework-be
nyhetsbrev: TLDR Dev
taggar: [nextjs, app-router, prestanda, react, ssr, benchmark, bun]
relevans: medel
---

## Sammanfattning

Fabien Dumay, grundare av Putnami, mätte den 9 december 2026 hur mycket CPU-tid olika React-ramverk lägger till per request jämfört med ren React 19 bakom `Bun.serve`. De som jämfördes var `@putnami/web`, Next.js 16.5 (App Router och Pages Router), Astro, TanStack Start, Vike, Waku och React Router. Allt kördes på en kärna med wrk, och resultatet är medianer över 5 rundor. Next.js kördes i `minimal`-profil, alltså utan komprimering, loggning eller säkerhetsheaders.

## Nyckelpunkter

**Overhead jämfört med ren React (startsida / sida med 1 000 rader):**

| Ramverk | Startsida | 1 000 rader |
|---|---|---|
| @putnami/web | 42 µs | 64 µs |
| Astro | ~82 µs | ~275 µs |
| Next.js Pages Router | ~459 µs | ~575 µs |
| Next.js App Router | ~1 015 µs | ~13 667 µs |

- **Genomströmning på startsidan (req/s, en kärna):** ren React 35 628, Putnami 14 337, Astro 9 097, Next.js Pages Router 2 053 och Next.js App Router 958.
- **Den viktigaste insikten:** en del overhead är fast per request, som routing, kontext och headers. Annan overhead växer med antalet renderade element. För Next.js App Router växer den kraftigt med sidstorleken, ungefär 13 gånger från startsidan till sidan med 1 000 rader. Pages Router håller sig relativt platt.
- **Node.js jämfört med Bun:** på Node.js var App Routers overhead 1 708 µs på startsidan.
- **Klient-JS (gzip):** App Router 133,5 KiB och Pages Router 116 KiB.
- Testet visar *vilka* ramverk som växer, inte *varför*. Det går inte att säga hur mycket som beror på Server Components.

## Konkret: tips (generella, inte Next.js-specifika i artikeln)

- Profilera per sidstorlek. Fast kostnad och kostnad per element kräver olika åtgärder.
- Kolla efter upprepat arbete per element, till exempel getters eller uppslag i loopar. I Putnamis eget fall kostade 4 000 getter-anrop 56 µs per request.
- Bygg handlers och dyra objekt en gång, inte per request.
- Servera förrenderade sidor från minnet där det går.

## Begränsningar

- Det är ett syntetiskt benchmark med data i minnet, utan databas och nätverk. I verkligheten dominerar ofta MongoDB-anrop.
- Testet kördes på en maskin, och författaren satte upp alla ramverk själv utan granskning från underhållarna.
- Författaren bygger ett konkurrerande ramverk.

## Så kan Martin använda det

- **Stora listor i App Router:** om en sida i adon-infotech eller adon-crm renderar långa tabeller på servern, som kundlistor eller aktivitetsloggar, kan ramverkets overhead per element märkas. Paginera, virtualisera, eller rendera tunga listor som klientkomponenter med data från API.
- **Mät innan ni optimerar:** kör en enkel profilering (`next build && next start` plus `autocannon` mot en tung sida) för att se om ramverket eller databasen är flaskhalsen.
- **Inget skäl att byta ramverk** för interna admin-verktyg. Där är databas och nätverk viktigare än några millisekunders CPU.

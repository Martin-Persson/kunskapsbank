---
titel: HTTP Cache-Control testat – bara 1 av 8 uppsättningar var både snabb och färsk efter deploy
datum: 2026-12-15
kalla: https://tabishapps.com/blog/http-cache-control-test
kalla_last: nej
nyhetsbrev: TLDR Dev
taggar: [http, caching, nextjs, deploy, prestanda, webb]
relevans: hög
---

> **Källa:** Originalet hittades inte i sökresultaten och kunde inte läsas. Anteckningen bygger på TLDR Devs sammanfattning (15 dec 2026) och på MDN:s referenssida för Cache-Control (<https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control>), som lästes. Siffrorna (285 KB, 4 av 8) kommer bara från nyhetsbrevet och bör kontrolleras mot originalet.

## Sammanfattning

Testet serverade en liten sida med åtta olika uppsättningar av cache-headers och mätte i Chrome: upprepade besök, omladdning och vad som hände efter en deploy. Med `max-age` sjönk upprepade besök från 285 KB till 0 KB, men **4 av 8** uppsättningar visade fortfarande den gamla versionen efter deployen. Bara en kombination var både snabb och färsk:

- **Hashade filnamn** för statiska filer (`app.3f9a1c.js`) med `Cache-Control: max-age=31536000, immutable`
- **`Cache-Control: no-cache`** på HTML-sidan

Det är samma mönster som MDN rekommenderar.

## Nyckelpunkter

Från MDN (läst):

- `no-cache` betyder **inte** "cacha inte". Svaret får sparas men måste valideras mot servern (ETag/Last-Modified → 304) före varje återanvändning. Rätt för HTML.
- `no-store` betyder att inget får sparas alls. Använd för känsligt innehåll, inte för vanlig HTML.
- `max-age=0` gör svaret inaktuellt direkt, men kan i vissa fall återanvändas om servern inte svarar. `max-age=0, must-revalidate` motsvarar `no-cache`; MDN rekommenderar `no-cache` som enklare.
- `immutable` används med lång `max-age` och gör att webbläsaren inte ens validerar vid omladdning. Det fungerar bara när nytt innehåll alltid får ny URL (hash i filnamnet).
- `no-cache` garanterar inte validering vid bakåtknapp/bfcache.

Varför de andra misslyckas (tolkning utifrån sammanfattningen): lång `max-age` på HTML gör att den gamla HTML:en, som pekar på gamla assets, ligger kvar tills den går ut. Utan hash i filnamnen kan en lång `max-age` på JS/CSS inte ogiltigförklaras alls.

## Konkret: kommandon, inställningar, exempel

```http
# Statiska, hashade filer
Cache-Control: public, max-age=31536000, immutable

# HTML
Cache-Control: no-cache
```

Next.js gör detta i stort sett själv: `/_next/static/*` får `public, max-age=31536000, immutable` och har hash i namnen. Det som kan gå fel är egna filer i `public/` utan hash och egna headers i `next.config`:

```ts
// next.config.ts – bara för egna filer i public/ som får hash i namnet
async headers() {
  return [
    {
      source: '/assets/:path*',
      headers: [{ key: 'Cache-Control', value: 'public, max-age=31536000, immutable' }],
    },
  ];
}
```

Kontrollera vad som faktiskt skickas:

```bash
curl -sI https://example.se/ | grep -i cache-control
curl -sI https://example.se/_next/static/chunks/main-*.js | grep -i cache-control
```

## Begränsningar

- Originalet är inte läst; testets exakta åtta uppsättningar är okända här.
- Testet gjordes bara i Chrome och med en liten sida. CDN-lager (Vercel, Cloudflare) har egna regler (`s-maxage`, `CDN-Cache-Control`) som inte ingår.
- Next.js ISR/dynamiska sidor styr cache på andra sätt (`revalidate`, `use cache`), se [Next.js use cache: remote](2026-12-11-nextjs-use-cache-remote.md).

## Så kan Martin använda det

- **Snabb granskning i adon-infotech och adon-crm:** kör `curl -sI` mot startsidan och en fil i `public/`. Saknar filerna i `public/` hash men har lång `max-age` är det en källa till "användaren ser gammal version efter deploy".
- Bilder och PDF:er i `public/` utan hash: ge dem kort `max-age` eller versionera URL:en (`logo.v2.svg`).
- Lägg till en rad i CLAUDE.md: "Lång max-age/immutable bara på filer med innehållshash i namnet; HTML ska ha no-cache."
- Bra testfall för en Playwright-kontroll i CI: hämta HTML efter deploy och verifiera att den refererar den nya build-id:n.

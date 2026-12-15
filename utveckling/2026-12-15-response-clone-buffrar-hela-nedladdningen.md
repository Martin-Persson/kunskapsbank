---
titel: Response.clone() för en liten förhandsvisning buffrade hela nedladdningen
datum: 2026-12-15
kalla: https://octri.dev/blog/how-a-response-preview-buffered-an-entire-download
nyhetsbrev: TLDR Dev
taggar: [nodejs, streams, fetch, minne, prestanda, typescript]
relevans: hög
---

## Sammanfattning

Emad Khair (octri.dev, 3 dec 2026) ville logga de första ~4 KB av ett HTTP-svar för diagnostik, till exempel för att se om en HTML-felsida kom tillbaka där JSON förväntades. Den naturliga lösningen, `response.clone()` och läsa kopian efteråt, gjorde att Node höll **hela** svaret i minnet en extra gång. En nedladdning på 64 MB kostade 64 MB extra.

Orsaken: `clone()` delar bodyn i två grenar, precis som `ReadableStream.tee()`. Varje gren får varje chunk. Originalet läses i den takt appen vill, och chunkar som kopian inte har läst ännu köas för den. Kön har ingen gräns, så mottrycket (backpressure) når aldrig originalet. Att man bara tänker läsa 4 KB senare spelar ingen roll, eftersom strömmen inte kan veta det i förväg. **Kostnaden beror på när kopian läses, inte hur mycket som läses.**

## Nyckelpunkter

Mätningar (Node v22.16.0, median av 3 körningar, efter GC, `arrayBuffers`):

| Variant | 16 MB | 64 MB |
|---|---|---|
| Ingen clone | 0,07 MB | 0,07 MB |
| Oläst clone | 16,07 MB | 64,07 MB |
| Läs 4 KB tidigt från clone + cancel | ~0,26 MB | ~0,26 MB |
| TransformStream som kopierar prefix | 0,07 MB | 0,07 MB |

- `heapUsed` rörde sig bara från ~6,69 till ~6,91 MB och **döljer problemet**. Mät `process.memoryUsage().arrayBuffers` (ingår även i `external`).
- `await`a inte `cancel()` på en tee-gren innan den andra grenen är klar; det kan hänga tills den andra grenen är färdig.
- Kopiera de bytes du behöver i stället för att spara en `subarray` av chunken. En liten vy håller annars hela den stora bufferten vid liv.

## Konkret: kommandon, inställningar, exempel

Lösningen: fånga prefixet medan appen läser den riktiga bodyn, utan någon andra gren.

```ts
function withPreview(response: Response, max = 4096) {
  const preview = new Uint8Array(max);
  let captured = 0;

  const body = response.body!.pipeThrough(
    new TransformStream<Uint8Array, Uint8Array>({
      transform(chunk, controller) {
        const n = Math.min(chunk.byteLength, max - captured);
        if (n > 0) {
          preview.set(chunk.subarray(0, n), captured); // kopiera, behåll inte vyn
          captured += n;
        }
        controller.enqueue(chunk); // oförändrad chunk vidare
      },
    }),
  );

  return { body, getPreview: () => preview.subarray(0, captured) };
}

// Användning: konsumera body i stället för response.body
const res = await fetch(url);
const { body, getPreview } = withPreview(res);
await pipeline(Readable.fromWeb(body), fs.createWriteStream(path));
logger.debug({ preview: new TextDecoder().decode(getPreview()) });
```

Kontrollera minnet i ett test:

```ts
const before = process.memoryUsage().arrayBuffers;
// ... kör nedladdningen ...
global.gc?.(); // node --expose-gc
console.log((process.memoryUsage().arrayBuffers - before) / 1e6, 'MB');
```

## Begränsningar

- Läser appen aldrig bodyn fångas inget, och en delvis läsning ger en delvis förhandsvisning.
- Bygger du ett nytt `Response` av `body` försvinner metadata som `url` och `redirected`.
- 4 KB av ett svar kan innehålla känsliga data. Håll isär beslutet att inspektera lokalt och beslutet att skicka data vidare (loggar, Sentry).

## Så kan Martin använda det

- **Next.js route handlers och server actions:** sök i koden efter `.clone()` på `Response` eller `Request`, särskilt i middleware, loggning, fetch-wrappers och felhantering. Ett `res.clone().text()` i en loggrad är ofarligt för små JSON-svar men dyrt för filer och exporter.
- Bra kandidat för en kodgranskningsregel i CLAUDE.md: "Använd inte `Response.clone()` för loggning/diagnostik; använd en pass-through `TransformStream` med begränsat prefix."
- Relevant om adon-infotech eller adon-crm proxar filer (PDF:er, exporter, bilder) genom Node: mät `arrayBuffers`, inte bara heap, när minnet ser konstigt ut.
- Samma mönster fungerar för MongoDB GridFS-strömmar och andra Web Streams i Node.

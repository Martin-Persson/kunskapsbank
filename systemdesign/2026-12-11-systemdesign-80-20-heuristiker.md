---
titel: 80/20 i systemdesign – 20 heuristiker "problem + signal → mönster"
datum: 2026-12-11
kalla: mejl från systemdesignone@substack.com (inget webbinlägg)
nyhetsbrev: System Design Newsletter (Neo Kim)
taggar: [systemdesign, monster, arkitektur, intervju, skalning]
relevans: medel
---

## Sammanfattning

Neo Kim (System Design Newsletter, 11 dec 2026) skickade ett mestadels säljande mejl, men med en användbar kärna: 20 % av mönstren löser 80 % av systemdesignfrågorna. Poängen är *mönstermatchning* – att känna igen problemtypen och veta varför ett mönster passar, i stället för att memorera färdiga lösningar. Mejlet finns inte som webbinlägg, så källan är mejlet.

## Nyckelpunkter

Heuristikerna i formen "signal + signal → mönster":

| Signal | Mönster |
|---|---|
| Skrivningar + toppar | Kö |
| Latens + globala användare | CDN |
| Last + tillväxt | Skala ut horisontellt |
| Läsningar + flaskhals | Cache |
| Requests + toppar | Throttling / rate limiting |
| Retry + säkerhet | Idempotens |
| Kärnfunktion + fel | Redundans |
| Datamängd + tillväxt | Sharding |
| Text + sök | Inverterat index |
| Uppladdning + stora filer | Chunking |
| Hållbarhet + fel | Replikering |
| Broadcast + realtid | Pub/Sub |
| Plats + sök | Geohashing |
| Skrivning + konflikt | Optimistisk låsning |
| Opålitlig kod + körning | Container/sandlåda |
| Realtid + uppdateringar | WebSockets |
| Trafik + tillförlitlighet | Lastbalanserare |
| Distribuerad + transaktion | Saga |
| Samtidighet + konsistens | Radlåsning |

Typiska intervjuområden: sök, geodata, sociala flöden, bokningssystem, platsdelning, meddelanden, lagring och delning.

## Konkret: kommandon, inställningar, exempel

Översatt till Martins stack:

- **Idempotens:** idempotensnyckel som unikt index i MongoDB (`createIndex({ idempotencyKey: 1 }, { unique: true })`) för webhooks och betalningsliknande flöden.
- **Optimistisk låsning:** `updateOne({ _id, version }, { $set: {...}, $inc: { version: 1 } })` och kontrollera `matchedCount`.
- **Cache:** `'use cache: remote'` i Next.js, se [Next.js use cache](../utveckling/2026-12-11-nextjs-use-cache-remote.md).
- **Kö:** bakgrundsjobb för tunga importer i stället för att göra dem i request-handlern.

## Begränsningar

- Heuristiker, inte regler – varje mönster har kostnader (cache-invalidering, eventual consistency, driftkomplexitet).
- Mejlet är tunt och främst en säljkampanj; inga djupare förklaringar.

## Så kan Martin använda det

- **Granskningschecklista i /kort-flödet:** be Claude identifiera signalerna i en ny funktion ("många skrivningar med toppar?", "retries?", "samtidiga ändringar av samma dokument?") och föreslå mönster från tabellen.
- **adon-crm:** samtidiga ändringar av avtal/krediter → optimistisk låsning; externa webhooks → idempotensnycklar.
- **adon-crm:** stora kundimporter → kö + chunking; översikter och rapporter → cache.

---
titel: API-design från grunden – konsekvens, versionering, felformat, paginering, rate limits och säkerhet
datum: 2026-12-30
kalla: https://newsletter.systemdesign.one/
kalla_last: nej
nyhetsbrev: System Design Newsletter
taggar: [api-design, rest, paginering, versionering, felhantering, rate-limiting, caching, sakerhet]
relevans: medel
---

> Bygger på mejlets text: gratisnumret *#213: Understanding API Design* av Irina Dominte och Neo Kim (30 dec 2026). Mejlet var avkortat i slutet, så avsnitten om testning och avslutning saknas. Inga länkar följdes. Den exakta webbadressen är okänd, så `kalla` pekar på nyhetsbrevets startsida.

## Sammanfattning

En genomgång av hur man designar API:er som håller över tid. Grundtanken är att dålig API-design blir dyrare med tiden. En liten inkonsekvens blir ett underhållsproblem när många klienter beror på den. Ett bra API är förutsägbart: den som har lärt sig en del av det ska kunna gissa hur resten fungerar.

Artikeln går igenom principer (konsekvens, designa för klienten, versionering från början), mönster (resurser, operationer, autentisering, fel, paginering, filter, fältval, rate limiting, caching), dokumentation, versionering, prestanda och säkerhet.

## Nyckelpunkter

**Principer**
- **Konsekvens framför allt.** Samma namngivning överallt (antingen snake_case eller camelCase, plural för samlingar), samma beteende för samma operation och **ett enda felformat**.
- **Designa för klienten, inte för databasen.** Exponera inte databasschemat rakt av. Undvik API:er som kräver många anrop för en vanlig vy, men skicka inte heller allt. Erbjud fältval, filter och paginering.
- **Versionera från början.** Ha en tydlig policy för hur länge gamla versioner stöds, räknat i månader och inte veckor.

**Mönster**
- **Resurser i hierarki:** `/articles/{id}/comments/{commentId}`. Handlingar som inte passar CRUD görs explicita: `POST /orders/{id}/cancel`.
- **Idempotens** där det går, så att omförsök inte skapar dubbletter.
- **Långa operationer asynkront:** returnera ett uppgifts-id direkt, och låt klienten fråga om status eller få en webhook.
- **ID:n:** UUID är globalt unika men långa. Löpnummer är kompakta men avslöjar datavolym.
- **Behörighet på varje anrop**, inklusive kontroll av att anroparen äger just den resursen. Lita aldrig på kontroller i klienten.

**Fel**
- Samma form på alla fel: kod, läsbart meddelande, och vid behov detaljer per fält.
- "Invalid request" är oanvändbart. "Field email must be a valid email address" går att åtgärda.
- Skilj klientfel (4xx) från serverfel (5xx). Visa aldrig stackspår, SQL eller interna tjänstenamn.
- Ange om felet är tillfälligt (försök igen) eller permanent.

**Paginering**
- Offset (`?limit=20&offset=40`) är enkelt men blir långsamt vid stora offset och hanterar samtidiga ändringar dåligt.
- Cursor (en ogenomskinlig token) skalar bättre och tål ändringar, men gör det svårt att hoppa till en viss sida.
- Lägg metadata i svaret: finns fler resultat, och hur hämtas nästa sida. Standardstorlek 20–100 och ett dokumenterat maxvärde.

**Rate limiting och caching**
- Token bucket tillåter korta toppar men begränsar genomsnittet. Fast fönster kan dubbleras vid fönstergränsen. Glidande fönster är rättvisare men kräver mer tillstånd.
- Skicka headers med gräns, kvarvarande anrop och återställningstid. Returnera 429 med `Retry-After`.
- `ETag` + `If-None-Match` ger 304 Not Modified. `Cache-Control: private` för svar som är unika per användare.

**Prestanda och säkerhet**
- N+1-frågor är den vanligaste prestandafällan. Lös dem med eager loading eller dataloader.
- Indexera fält som används i filter, sortering och joins. Paginera i databasen, inte i applikationen.
- Validera all indata vid API-gränsen med allowlist. Sätt storleksgränser på request-kroppar.
- **Mass assignment:** kopiera aldrig hela request-kroppen till modellen. Ange uttryckligen vilka fält som får uppdateras.
- Jämför hemligheter i konstant tid. Var försiktig med CORS.

## Konkret: kommandon, inställningar, exempel

**Enhetligt felformat i en Next.js route handler:**

```ts
// lib/api-error.ts
export type ApiError = {
  error: { code: string; message: string; details?: { field: string; issue: string }[]; retryable?: boolean };
};

export function apiError(status: number, code: string, message: string,
                         details?: ApiError["error"]["details"], retryable = false) {
  return Response.json({ error: { code, message, details, retryable } } satisfies ApiError, { status });
}

// app/api/customers/route.ts
const parsed = CustomerInput.safeParse(await req.json());   // zod
if (!parsed.success) {
  return apiError(400, "VALIDATION_FAILED", "Ogiltig indata",
    parsed.error.issues.map(i => ({ field: i.path.join("."), issue: i.message })));
}
```

**Cursorpaginering mot MongoDB** (i stället för `skip`, som blir långsamt vid stora offset):

```ts
const limit = Math.min(Number(searchParams.get("limit") ?? 20), 100);
const cursor = searchParams.get("cursor");                 // senaste _id från förra sidan
const filter = cursor ? { _id: { $lt: new ObjectId(cursor) } } : {};
const items = await db.collection("customers")
  .find(filter).sort({ _id: -1 }).limit(limit + 1).toArray();
const hasMore = items.length > limit;
const page = items.slice(0, limit);
return Response.json({
  data: page,
  pagination: { limit, hasMore, nextCursor: hasMore ? String(page.at(-1)!._id) : null },
});
```

**Mot mass assignment:**

```ts
const { name, email, phone } = parsed.data;               // bara tillåtna fält
await db.collection("customers").updateOne(
  { _id, orgId: session.orgId },                            // ägarkontroll i själva frågan
  { $set: { name, email, phone } });
```

## Begränsningar

- Texten är en bred översikt med goda standardråd, inte en djupdykning. Den tar inte ställning i frågan REST mot GraphQL mot RPC.
- Mejlet var avkortat. Avsnitten om testning och slutsatser saknas.
- Fotnoterna i artikeln pekar på fördjupningar som inte lästes.

## Så kan Martin använda det

- **API-stilguide som CLAUDE.md-regel** i adon-crm: ett felformat (`{ error: { code, message, details } }`), plural för samlingar, cursorpaginering med maxgräns 100 och zod-validering på alla route handlers. Agenten följer en skriven konvention mycket bättre än en outtalad.
- **Granskningspunkt i PR:** finns ägarkontroll (`orgId`, `userId`) i själva MongoDB-frågan? Kopieras request-kroppen rakt in i `$set`? Det är de två vanligaste säkerhetsfelen i agentskriven API-kod.
- **adon-infotech:** byt `skip`/`limit` mot cursorpaginering i listor som kan växa. Indexera fälten som används i filter och sortering.
- Passar ihop med [80/20-heuristikerna för systemdesign](2026-12-11-systemdesign-80-20-heuristiker.md).

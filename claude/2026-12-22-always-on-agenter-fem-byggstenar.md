---
titel: Always-on-agenter – fem byggstenar (inbox, timers, minne, behörigheter, outbox)
datum: 2026-12-22
kalla: https://claude.com/resources/articles/building-always-on-agents
nyhetsbrev: Claude Developer Newsletter (december)
taggar: [agenter, managed-agents, minne, behörigheter, arkitektur, claude-api]
relevans: medel
---

Anthropics artikel "Building always-on agents" (13 nov 2026) lästes. Den har inga fullständiga kodexempel.

## Sammanfattning

En "always-on"-agent är i själva verket vilande nästan hela tiden. Den vaknar för en **körning** (en händelse kommer in, agenten arbetar, sparar läget) i en **session** (transkriptet av meddelanden och verktygsanrop). Artikeln beskriver fem byggstenar som behövs för att en sådan agent ska fungera pålitligt över många sessioner, och vilka Claude-produkter som tillhandahåller vad.

## Nyckelpunkter

1. **Event inbox:** en beständig lagring (t.ex. en databastabell) som fylls av en handler och läses av *en* worker. Källor: webhooks, schemalagda jobb, bakgrundsjobb. Handlern kvitterar snabbt; inboxen är sanningskällan; slå ihop väntande händelser till en körning; deduplicera på källans ID; börja med en inbox per användare.
2. **Timers:** *follow-up* (en deadline agenten sätter åt sig själv) och *schedule* (återkommande, t.ex. ett dagligt nyhetsbrev). Lagras separat; en schemaläggare pollar och lägger förfallna poster i inboxen.
3. **Minne:** en katalog med filer i beständig lagring – användarinstruktioner, användaranteckningar, tidigare meddelanden, uppgiftsframsteg. Ladda ett litet index per körning och hämta filer vid behov. Spara bara det agenten inte kan slå upp igen, och pekare till sådant som finns i andra system. Valfri "dreaming" som städar minnet.
4. **Behörigheter** – där risken är störst: credential-proxy utanför agentens miljö, klassificerare (auto mode) och *uppskjutna verktygsanrop* som avslutar körningen, sparar sessionen och fortsätter när användarens svar kommer in som en händelse.
5. **Outbox:** en körning slutar med att skicka ett meddelande, vara tyst eller vänta på godkännande. Oftast räcker ett enkelt "send"-verktyg; en formell outbox (tabell + dispatcher) behövs för takt och felåterhämtning.

**Produkter:** Claude Managed Agents (beta) kör loopen och har hostat minne (versionerat, kan vara läsbart), vault för credentials, behörighetspolicyer som kan skjuta upp anrop och "scheduled deployments" – men inbox, follow-up-timers och outbox bygger man själv. Claude Code har auto memory, auto mode och en hook som kan skjuta upp ett verktygsanrop. Messages API har memory-verktyget, prompt caching och compaction.

## Konkret: kommandon, inställningar, exempel

En minimal inbox i MongoDB enligt mönstret (egen skiss, inte från artikeln):

```ts
// events: { _id, userId, sourceId, type, payload, status: "pending"|"done", createdAt }
await db.collection("events").createIndex({ userId: 1, sourceId: 1 }, { unique: true }); // dedup

// webhook-handler: spara och kvittera direkt
await db.collection("events").updateOne(
  { userId, sourceId: evt.id },
  { $setOnInsert: { type: evt.type, payload: evt, status: "pending", createdAt: new Date() } },
  { upsert: true },
);
return new Response(null, { status: 202 });

// worker (en per användare): hämta alla väntande, kör agenten en gång, markera done
```

Tunga kontroller (t.ex. prompt injection-filtrering) görs i körningen, inte i webhook-handlern.

## Begränsningar

- Konceptuell artikel utan fullständigt exempel.
- Managed Agents är beta; mycket av infrastrukturen bygger man fortfarande själv.

## Så kan Martin använda det

- **adon-crm:** om en agent ska bevaka t.ex. inkommande leads eller uppföljningar är mönstret ovan (MongoDB-inbox + en worker + follow-up-timers) ett säkert sätt att undvika dubbla körningar och tappade händelser.
- **Behörigheter först:** låt agenten aldrig hålla credentials själv; lägg utskick och skrivningar mot kunddata bakom uppskjutna anrop som kräver godkännande.
- **"Börja tyst"**: artikeln råder att låta agenten förtjäna mer uppmärksamhet över tid. Det gäller även Martins egna schemalagda uppgifter (som den här kunskapsinsamlaren).
- Relaterat: [Async tools i Messages API](2026-12-13-async-tools-messages-api.md), [Workload Authorization Grant](2026-12-10-workload-authorization-grant.md).

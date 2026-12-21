---
titel: Discord – släpp rätt trafik först när systemet är överlastat
datum: 2026-12-21
kalla: https://discord.com/blog/how-discord-sheds-the-right-traffic-when-things-go-wrong
nyhetsbrev: TLDR DevOps
taggar: [systemdesign, load-shedding, circuit-breaker, resiliens, incidenter]
relevans: medel
---

## Sammanfattning

När Discords tjänster föll under last hindrade omförsök dem från att återhämta sig. Tidigare nödlösning var manuella brandväggsregler per URL. Nu är varje anrop märkt med hur viktigt det är, och automatiska brytare släpper det minst viktiga först. Will Hughes, 17 dec 2026. Hela artikeln lästes.

## Nyckelpunkter

- **Prioritet per funktion, inte per endpoint.** Funktionsgrupper (chatt, röst, inloggning, skrivindikator) får nivå S, A, B, C eller E. Över 1 700 endpoints och 700 jobb är märkta.
- **Nivån följer med anropet** genom alla tjänster via headers.
- **Guards** är omslag runt anrop som ger mätvärden, automatisk brytning och manuell avstängning.
- **Stegvis brytning:** E först, sedan C, sedan B. S och A bryts aldrig automatiskt, bara manuellt.
- **Lokalt beslut** i varje tjänst, utan central samordnare.
- **Långsamt är också trasigt.** Ett test där en tjänst medvetet skalades ner visade att brytarna bara reagerade på fel, inte på tröghet. Då infördes tidsgränser per endpoint.
- **Omfattning:** över 400 miljarder skyddade anrop om dagen, cirka 4 miljoner blockerade, varav 57 % på nivå E. Manuell avstängning användes cirka 20 gånger i ett tiotal incidenter sedan maj.

## Konkret: en minimal variant

Egen förenkling för en Next.js-app, inte Discords kod:

```ts
type Tier = 'S' | 'A' | 'B' | 'C' | 'E'
const order: Tier[] = ['E', 'C', 'B', 'A', 'S']

// flags.shedUpTo sätts från en feature flag, t.ex. 'C' stänger av E och C
export async function guard<T>(
  tier: Tier, name: string, fn: () => Promise<T>, fallback: () => T, maxMs = 2000,
) {
  const shed = flags.shedUpTo as Tier | null
  if (shed && order.indexOf(tier) <= order.indexOf(shed)) return fallback()
  const start = performance.now()
  try {
    return await fn()
  } finally {
    const ms = performance.now() - start
    metrics.record(name, { tier, ms, slow: ms > maxMs })
  }
}
```

## Begränsningar

- Discord publicerar inga tröskelvärden eller tidsfönster.
- Automatiska brytare behöver mycket trafik för att bedöma läget. I små system räcker oftast manuell avstängning.
- I en serverlös miljö delar instanserna inte minne, så lokala räknare fungerar sämre där.

## Så kan Martin använda det

- **Gör listan innan den behövs:** vad i adon-crm måste fungera när MongoDB är överlastat? Inloggning och ärenden är troligen S, dashboards och statistik E.
- **Avstängningsflaggor för tunga men oviktiga delar**, som rapporter och autouppdatering. En flagga per nivå räcker långt. Se [feature management](../devops/2026-12-16-feature-management-ai-refactoring.md).
- **Kontrollera omförsök i klienten:** TanStack Query och liknande försöker om automatiskt. Använd backoff och försök inte om vid 429 och 503 utan väntetid.
- **Sätt tidsgränser** på MongoDB-frågor (`maxTimeMS`) så att tröghet syns som fel.
- Se [Ubers failover-test](../devops/2026-12-11-uber-failover-validering-muttloader.md) för samma tanke om att testa felet i förväg.

---
titel: Formella metoder (P) + property-based testing – Teleports sätt att hitta samtidighetsbuggar
datum: 2026-12-10
kalla: https://goteleport.com/blog/formal-methods-property-based-testing-p-language/
nyhetsbrev: TLDR DevOps
taggar: [property-based-testing, formella-metoder, p-language, samtidighet, go, ai-assisterat]
relevans: medel
---

## Sammanfattning

Russell Jones på Teleport beskrev den 6 december 2026 hur de hittade och fixade en samtidighetsbugg. Flera cacher skrev till samma hälsomätvärde, `teleport_cache_health`, så den cache som rapporterade sist vann, och mätvärdet kunde fastna på fel värde efter omstarter. De modellerade systemet i språket P, lät en model checker hitta en felaktig ordning av händelser och förde sedan över modellen till ett property-based test i Go.

## Nyckelpunkter

**Modellering i P** (används bland annat på AWS och är relativt lätt att lära sig):

1. **Modellera nuvarande beteende.** Varje cache blev en tillståndsmaskin med tillstånden Init, Healthy, Unhealthy och Stopped. Mätvärdet var en enda delad flagga.
2. **Skriv en specifikation.** En monitor kräver att mätvärdet *till slut* stämmer med verkligheten, en liveness-egenskap. Systemet får inte stanna i ett felaktigt tillstånd för alltid.
3. **Injicera fel.** En `FaultInjector` växlar cachernas hälsa slumpmässigt, vilket simulerar nätverksproblem.
4. **Kör checkern.** Den hittade en felaktig körning på 0,08 sekunder och gav ett spår av händelserna.
5. **Modellera fixen.** Hälsan spåras per cache och sammanställs med `anyHealthy()`. Därefter hittade checkern inga fel.

**Property-based testing i Go** med biblioteket Rapid (`StateMachineActions`):

- Testet skapar 2–4 cacher och anropar slumpvis `SetCacheHealthy`, `SetCacheUnhealthy` och `SetCacheDown` i 100 iterationer.
- Efter varje steg jämförs Prometheus-mätvärdet med modellens förväntade värde.
- Testet återskapade buggen konsekvent, och eftersom det speglar P-modellen nästan ett till ett hindrar det att koden glider ifrån designen.

**AI:** frontier-modeller som Claude och Codex har under året blivit kapabla att lära ut formella metoder, hjälpa till att skriva modeller och skriva property-based tests. Hur AI användes för just den här buggen beskrivs inte.

## Konkret: motsvarighet i JS/TS

- **fast-check** är TypeScripts motsvarighet till Rapid, och `fc.commands()` ger modellbaserad testning av tillståndsmaskiner.
- Mönstret: definiera en enkel modell (ett vanligt objekt), slumpa kommandon mot både modellen och den riktiga koden, och jämför efter varje steg.

## Begränsningar

- Ett försök att även formellt verifiera `anyHealthy()` blev långt och skört och övergavs. Håll specifikationerna smala.
- Formella metoder kräver inlärning. Värdet är störst där buggar är dyra.

## Så kan Martin använda det

- **Budget- och kampanjlogiken i Navigator** (budgetsteg, kanaler som aktiveras vid trösklar, dagar som följer budgeten) är en tillståndsmaskin med kantfall. Ett fast-check-test som slumpar sekvenser av budget- och kanaländringar och kontrollerar regler som "dagar återhämtar sig när budgeten höjs" eller "aldrig under minsta dagsbudget" hade fångat sådant som Codex-granskningen hittade manuellt.
- **Krediter och avtal i adon-crm**, till exempel krediter som ska låsas upp först vid avtalsstart: modellera tillstånden och testa slumpade ordningar av "skapa avtal", "starta", "lås upp manuellt" och "förbruka".
- **Låt Claude Code skriva testet:** be den först beskriva systemet som en tillståndsmaskin och sedan skriva ett fast-check-test med `fc.commands()`.

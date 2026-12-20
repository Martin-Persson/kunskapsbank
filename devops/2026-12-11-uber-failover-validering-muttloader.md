---
titel: Uber validerar failover i produktion med Muttloader
datum: 2026-12-11
kalla: https://www.uber.com/gb/en/blog/validating-production-failovers/
nyhetsbrev: TLDR DevOps
taggar: [devops, resiliens, failover, lasttest, sre, produktion]
relevans: medel
---

## Sammanfattning

Uber (Johan Mena m.fl., 3 dec 2026) beskriver **Muttloader**, som testar om en tjänst klarar failover genom att flytta *riktig* trafik till färre instanser tills en mål-CPU nås. Bakgrund: i oktober 2020 föll ett databaskluster för orderspårning i en region, failovern överlastade den kvarvarande regionen och "räddningen blev ett eget avbrott". Företagsövergripande failover-övningar var svåra att samordna, gick inte alltid vid topptrafik och en enda underdimensionerad tjänst kunde avbryta allt. Lasttester i staging förkastades (dyra, låg träffsäkerhet, risk med skrivningar).

## Nyckelpunkter

- **Mekanism:** Ubers service mesh-lastbalanserare (Muttley) kan dränera trafik från instanser. Muttloader automatiserar en sekvens av dräneringar tills målbelastningen nås.
- **PID-regulator:** indata är tjänst och mål (oftast CPU %). Regulatorn justerar trafikandelen stegvis och håller sedan målet medan den organiska trafiken varierar. Låga fasta P/D-värden undviker överskjutning; I sätts från kapacitet och RPS/CPU-kvot mätt före testet.
- **Rattar:** stegtid, soak-tid (hur länge målet ska hållas – fångar t.ex. läckor av fildeskriptorer) och max antal steg.
- **Behörighetskontroll före varje test:** kapacitet spridd över zoner/regioner, tillräckligt jämn trafik, topologi som tillåter snabb omdirigering, CPU som skalar förutsägbart med RPS.
- **Avbrottssignaler:** kölatens för requests (stiger innan svarstiderna spikar), CPU/minne mot statiska trösklar, svarstid mot baslinje från före testet, varje oväntad processavslutning, tjänstens egna larm med snävare trösklar. Även nätverksproblem och företagsövergripande frysningar avbryter.
- **Säkerhet för verktyget självt:** varje deploy av Muttloader testas end-to-end mot syntetiska lågprioriterade tjänster; ny kod bakas några dagar på lågkritiska tjänster; varje trafikflytt har ett utgångsdatum och ett separat system larmar om något lever kvar efter det.
- **Resultat:** tiotusentals tester på fem år, nu ca 2 000 tester per månad på närmare 500 tjänster. Inför helgerna 2025 hittades 39 kritiska tjänster som inte skulle klara förväntad failover-last. Samma trafikflyttare används för canary-tester av bibliotek (75 regressioner fångade).

## Konkret: kommandon, inställningar, exempel

En nedskalad variant för ett mindre team (egen tolkning, inte från artikeln):

1. Välj en tillståndslös tjänst med minst tre instanser.
2. Mät baslinje i 15 min: p95-latens, felkvot, CPU.
3. Ta bort instanser ur lastbalanseraren stegvis (t.ex. 1 av 4, sedan 2 av 4), håll varje steg 10 min.
4. Avbryt direkt om p95 > 1,5 × baslinjen, felkvot > 1 %, CPU > 85 % eller någon process startar om.
5. Sätt en timer som automatiskt återställer instanserna efter max X minuter, oavsett vad som händer.

## Begränsningar

- Fungerar bara för tillståndslösa tjänster där vilken instans som helst kan svara; databaser täcks bara indirekt.
- Brusiga larm sänker andelen lyckade tester.
- Kräver en trafikflyttningsmekanism i service mesh/lastbalanserare och tillräcklig trafik.

## Så kan Martin använda det

- **Före trafiktoppar** (t.ex. månadsskiften eller kampanjer hos kunderna i adon-infotech och adon-crm): gör ett manuellt "två instanser i stället för fyra"-test under normal trafik och se om Next.js-servern och MongoDB-anslutningspoolen klarar det.
- **Avbrottskriterier i förväg** är den viktigaste lärdomen även utan automatisering: skriv ner dem i runbooken innan testet.
- **Kölatens som tidig signal:** i Node motsvaras det av event loop-lag – lägg till det som mätvärde i övervakningen.
- **Utgångsdatum på temporära ändringar** (feature flags, dränerade instanser, nedskalningar) med larm om de lever kvar – en enkel regel att införa i CI/infra.

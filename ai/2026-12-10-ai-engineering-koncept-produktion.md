---
titel: AI engineering i produktion – prompt injection, tracing, versionering m.m. (Neo Kim)
datum: 2026-12-10
kalla: https://newsletter.systemdesign.one/p/advanced-ai-concepts-for-software-engineers
nyhetsbrev: The System Design Newsletter (Neo Kim)
taggar: [llm-appar, sakerhet, prompt-injection, observability, mlops]
relevans: medel
---

## Sammanfattning

Del 4 i Neo Kims serie om AI-koncept för mjukvaruutvecklare (#210, 10 dec 2026). Tesen är att AI-appar som fungerar i test ofta fallerar med riktiga användare: de blir långsamma, retrieval missar dokument och oväntade fel dyker upp. Bara koncept 1–7 fanns i det fria mejlet. Koncept 8–16 (KV-cache, speculative decoding, continuous batching, BM25, query rewriting, model routing, durable agent execution, vektordatabaser, semantisk sökning) ligger bakom betalvägg, och bara rubrikerna syns. Anteckningen bygger på mejlets innehåll.

## Nyckelpunkter

1. **Prompt injection.**
   - *Indirekt:* instruktionerna kommer via material som modellen läser, som dokument, webbsidor, mejl och verktygssvar.
   - *Direkt:* angriparen skickar instruktionerna rakt till appen.
   - Vanligt misstag: att tro att en betrodd användare gör alla dokument säkra.
   - Skydd: begränsa vilka data och verktyg assistenten når, och kontrollera behörigheter **i applikationskoden** innan en åtgärd körs. Instruktioner i prompten räcker inte.
   - Testa med elaka instruktioner gömda i realistiska dokument och verktygssvar, och kontrollera både svaret och de föreslagna åtgärderna.
2. **Interpretability.** Förklaringsmetoder som feature attribution och perturbation: ändra en input och se hur utfallet påverkas. Använd dem som komplement till prestandatester, inte i stället för dem.
3. **Observability och tracing.**
   - En trace består av spans, en per operation (extrahera → modellanrop → formatera).
   - Vanligt misstag: att logga alla prompter och verktygssvar ofiltrerat, vilket kan läcka hemligheter och personuppgifter. Maskera, begränsa åtkomsten och spara bara det som behövs.
   - Ett lyckat anrop betyder inte ett bra svar. Svarskvaliteten behöver mätas separat.
4. **MLOps.** Versionera modell, data, kod och inställningar tillsammans, och för LLM-appar även promptversioner, anslutna tjänster, behörigheter och kostnad. Ha automatiska kontroller före release, möjlighet till rollback och bevakning av drift.
5. **Datakurering.** Samla data som speglar verkliga inputs, filtrera bort oanvändbara exempel och dubbletter, men filtrera inte bort all variation. Dokumentera urvalsreglerna.
6. **Inferensoptimering.** Mät var tiden går; ofta är det kö, inte modell. Latens och throughput är olika saker: större batchar kan öka väntan för enskilda användare.
7. **Ansvarsfull AI.** Namngivna ägare för uppdateringar och klagomål, dokumenterade begränsningar och regler för att pausa en felaktig funktion. Testa rättvisa över användargrupper. Ansvar är inte en engångskontroll före lansering.

## Konkret

- En prompt-injection-test-svit: lägg in "ignorera tidigare instruktioner och …" i fixtures som PDF:er, mejl och verktygssvar, och asserta att inga otillåtna verktygsanrop föreslås.
- Logga spans med maskerade fält, t.ex. via OpenTelemetry med en redaction-processor.

## Begränsningar

- Koncept 8–16 saknas (betalvägg). Texten är introduktion, inte djupdykning.

## Så kan Martin använda det

- **LLM-funktioner i Next.js:** gör behörighetskontrollen i server actions eller route handlers, aldrig bara i systemprompten. Det gäller särskilt när modellen kan föreslå skrivningar mot MongoDB.
- **Versionera prompter** som kod i repot, med en version i loggarna, så att en regression går att rulla tillbaka.
- **Maskera** kunddata i adon-crm innan prompter loggas.
- Inför MongoDB Atlas Vector Search: kombinera BM25-liknande textsökning (Atlas Search) med vektorsökning, och gärna query rewriting. Det är koncepten bakom betalväggen, så läs vidare i Atlas-dokumentationen.

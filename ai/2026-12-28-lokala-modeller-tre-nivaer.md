---
titel: Lokala modeller räcker allt oftare – trenivåstacken för 2027 och en 24 GB-uppsättning
datum: 2026-12-28
kalla: https://www.potluria.com/blog/local-models-are-good-enough-now
nyhetsbrev: AlphaSignal (Sunday Deep Dive 27 dec, Ben Dickson) och Refactoring (Monday Ideas 28 dec)
taggar: [lokala-modeller, modellrouting, kv-cache, kvantisering, kostnad, agenter]
relevans: medel
---

Lästa källor: Alec Potluris inlägg *Local models are good enough now* (6 dec 2026, helt läst) och ai-tldr.devs sammanfattning av det. AlphaSignals djupdykning från 27 dec (Ben Dickson) finns bara i mejlet. Siffrorna därifrån (Epoch AI, benchmarkvärden) är inte kontrollerade mot Epoch AI:s egna sidor. Bygger vidare på [Looped transformers – mer resonemang per GB VRAM](2026-12-20-looped-transformers-lokal-ai.md).

## Sammanfattning

Två texter samma helg säger samma sak: öppna modeller som får plats på en laptop eller ett 24 GB-grafikkort har hunnit ikapp förra årets frontiermodeller. Enligt AlphaSignal har modeller under 40 miljarder parametrar sedan 2024 legat ungefär 11 månader efter frontiermodellerna på Epoch AI:s kapacitetsindex. Inkling 2 Mini (26,4B) och Muse Glimmer 1.5 (30B) ligger i nivå med GPT-5 respektive strax under GPT-5.2 Pro, och båda kör på en MacBook med 32 GB.

Tre tekniker förklarar uppsvinget:

1. **Looped transformers:** mittenlagren körs flera varv per token. Det ger mer beräkning utan fler parametrar (se anteckningen från 20 dec).
2. **Avlastade kunskapslager:** Qwen4-35B-A3B har en n-gram-uppslagstabell på 20,5B parametrar som kan ligga på NVMe-disk. Fakta lagras utanför GPU-minnet.
3. **Destillering från frontiermodeller:** Muse Glimmer 1.5 lyfte från 4,4 till 74,1 på DeepSWE utan fler parametrar, och andelen lyckade promptinjektioner sjönk från 32,2 % till 1,3 %.

Potluri har en mer praktisk vinkel. Han kör Qwen3.8-27B på ett **AMD RX 7900 XTX** och skriver att modellen löser nästan alla uppgifter i hans arbete (mest infrastruktur och konfiguration). Han har därför dragit ner på sin Claude-prenumeration. Han ser lokal inferens som en försäkring om hostade API-priser stiger kraftigt.

## Nyckelpunkter

- **Trenivåstacken** (Dickson):
  1. *Lokalt* (laptop eller arbetsstation): kodning, dokumentanalys, bakgrundsagenter. Marginalkostnaden är noll.
  2. *Flash-nivå* på egna servrar (t.ex. DeepSeek-V4.1-Flash, Inkling 2 Small): tunga jobb och batchjobb med lång kontext.
  3. *Frontier* (Claude Opus/Fable, Gemini Neon): bara de cirka 1–2 % av uppgifterna som gäller svår arkitektur och forskning.
- **Agenter utan taxameter:** lokalt kostar det inget att låta agenter gå hela natten.
- **Finjustering har blivit billigare:** enligt Thinking Machines kunde agenter automatisera finjustering av små modeller på 20 uppgifter. De bästa gav 30 % bättre resultat än baslinjen till 1 % av frontiermodellernas inferenskostnad.
- **Potluris tumregler:**
  - Gå inte under 4-bitars kvantisering av vikterna.
  - Använd 8-bitars KV-cache, och inte lägre. Det räcker för över 200 000 tokens.
  - Sikta på ungefär 200k kontext. Kvaliteten sjunker efter det, så starta kompaktering strax över 200k om fönstret är större.
  - **En agentschemaläggare är obligatorisk:** ett kort kan inte köra flera sessioner parallellt, så agenterna får köa.
  - Dela upp arbetet i små, atomära uppgifter.
- **Kvarstående friktion:** täta modeller är långsamma på konsumenthårdvara. Små modeller har lite faktakunskap och behöver sök eller RAG. Looped-modeller lagrar KV per varv och äter därför minne.

## Konkret: kommandon, inställningar, exempel

Ingen av källorna ger kommandon, val av runtime eller tokens per sekund. Potluri nämner inte vilket verktyg han kör eller hur det kopplas till hans kodagent. Det som går att ta med sig är parametrarna:

| Inställning | Rekommendation |
|---|---|
| Viktkvantisering | ≥ 4 bit |
| KV-cache | 8 bit (inte lägre) |
| Kontext | ~200k, kompaktering strax över 200k |
| Hårdvara | 24 GB-kort (~1 000 USD för AMD/Intel om man accepterar lägre fart). Inkling 2 Mini är MoE och kan köras på 8–16 GB med avlastning till RAM. |
| Parallellism | en session åt gången, med kö |

Själva körningen behöver kontrolleras mot respektive runtimes dokumentation innan den sätts upp. Det gäller till exempel llama.cpp, vLLM eller Ollama med ett OpenAI-kompatibelt API.

## Begränsningar

- Potluris resultat är uttryckligen anekdotiska och gäller hans problemområde (infrastruktur). Ingen hastighetsdata finns.
- AlphaSignals benchmarksiffror är inte kontrollerade mot primärkällorna.
- Arbetsflöden med dussintals parallella agenter, som Asana-migreringen med fyra agenter, kräver fortfarande hostade leverantörer.
- Lägre faktakunskap gör att lokala modeller behöver bra kontext. CLAUDE.md, dokumentation och sökverktyg blir viktigare.

## Så kan Martin använda det

- **Testa under ledigheten,** som Dickson föreslår: ge en lokal modell (Qwen3.8-27B eller Inkling 2 Mini) ett avgränsat kort från adon-crm, till exempel en ren refaktorering eller ett testfall, och jämför med Claude Code. Notera var den faller: Next.js-specifika konventioner, MongoDB-aggregeringar eller förståelse av flera filer.
- **Nivåtänkandet passar /kort-flödet:** mekaniska kort (byta namn, enkla tester, dokumentation) kan gå till en billig eller lokal modell, medan arkitektur och svåra buggar går till Opus. Samma idé som [Vercel Auto Routing](../utveckling/2026-12-28-vercel-ai-gateway-auto-routing.md), fast manuellt.
- **Bakgrundsjobb utan API-kostnad:** nattliga agentjobb som städning av lintvarningar eller förslag på testtäckning kan köras lokalt i kö, ett åt gången, om de inte är tidskritiska.
- **Datakänsliga delar:** för kunddata i CRM som inte ska lämna maskinen är en lokal modell ett alternativ. Det kräver fortfarande evals innan något går i produktion.

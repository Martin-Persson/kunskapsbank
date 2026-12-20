---
titel: Looped transformers – mer resonemang per GB VRAM (Inkling 2 Mini, NVIDIA Dory 1.0 4B)
datum: 2026-12-20
kalla: https://thinkingmachines.ai/news/inkling-2-mini/
nyhetsbrev: AlphaSignal (Sunday Deep Dive, 20 dec, Ben Dickson)
taggar: [lokala-modeller, looped-transformer, inferens, kv-cache, vllm, ollama, llama-cpp]
relevans: medel
---

Lästa källor: Thinking Machines lanseringsinlägg för Inkling 2 Mini (ca 3/4 ordagrant, resten via sammanfattning – driftsättningslistan och begränsningarna är märkta "(sammanfattning)"), Sebastian Raschkas faktablad om Dory 1.0 4B (helt) och MindStudios genomgång av Dory-benchmarks (andrahandskälla med minst ett faktafel, se Begränsningar). Utöver det AlphaSignals text i mejlet.

## Sammanfattning

En vanlig transformer skickar varje token genom varje lager exakt en gång. Fler lager ger en smartare modell men kostar GPU-minne, eftersom varje lager har egna vikter. En **looped transformer** kör i stället mittenlagren flera varv per token. Beräkningsdjupet ökar men antalet parametrar (och därmed VRAM för vikterna) gör det inte. Man byter alltså beräkning mot minne – ett bra byte på laptops och enkel-GPU-servrar som oftast är minnesbegränsade.

AlphaSignal beskriver tre exempel:

- **Inkling 2 Mini** (Thinking Machines, 20 nov): MoE-modell med 24 lager i fyra block om sex. Första och sista blocket körs en gång, de två mittblocken tre gånger: 48 lagerkörningar per token. 26,4 B parametrar totalt, ca 20 GB i minnet (NVFP4 för expertlagren, MXFP8 för de sista fyra). Ryms på en Mac med 32 GB.
- **NVIDIA Dory 1.0 4B** (16 okt, licens OpenMDW 1.1): tät modell med ingångsstack, delat rekurrent block och utgångsstack. Antal varv väljs vid inferens. Ca 3,2 GB VRAM enligt AlphaSignal, 262 144 tokens kontext enligt Raschka.
- **FermiSense** gjorde om den täta Gemma 4 31B till en looped modell för en specialuppgift (kontroll av medicinteknisk upphandling) som måste köras i kundens egen miljö. De tränade mittlagren med *On-Policy Self-Distillation* (OPSD) på 61 produkter, några timmar på en GPU. Bästa resultat vid tre varv: 85,9 % mot basmodellens 83,1 %, och fel minskade till en sjättedel.

## Nyckelpunkter

- **Loopa mitten, inte slutet.** Thinking Machines mätte att loopning av mittblocken gav större vinst än loopning av de sista lagren (1,51–1,91x mot 1,24–1,36x beräkningsekvivalent).
- **Resonemang förbättras, kunskap gör det inte.** Fler varv hjälper kodning, verktygsanrop och instruktionsföljning. Faktaminne ändras inte – "att tänka hårdare" hittar inte fakta som saknas i vikterna.
- **Avtagande nytta.** Inklings forskningsvariant gick från 16 s till 37 s "tidshorisont" utan chain-of-thought mellan 1 och 3 varv; vinsten planar ut efter 3. FermiSense toppade också vid 3.
- **Dory på SWE-bench Verified** (AlphaSignal): 50,3 % vid ett varv, 61,8 % vid fyra – i nivå med Qwen3.5-9B och över Gemma 4 26B-A4B (57,4 %).
- **Inkling 2 Mini-benchmarks** (Thinking Machines): SWE-bench Verified (bara bash) 79,2 %, Terminal Bench v2.1 71,6 %, MCP Atlas 82,7 %. Artificial Analysis Intelligence Index 20, i nivå med Qwen3.8 27B men ca 6x billigare och 4x snabbare enligt AlphaSignal.
- **Mindre synligt resonemang.** Mer arbete sker i dolda aktiveringar i stället för som CoT-tokens. Färre utdatatokens, men sämre insyn i hur modellen tänkte.
- **KV-cachen växer med varven.** Standard är en cachepost per varv, så minnet växer linjärt med antalet varv. Dory har ett läge som bara behåller sista varvets värden ("last loop"), vilket håller KV-minnet platt med liten precisionsförlust. MindStudio: vid 32K kontext och två varv ca 2 GB per sekvens med per-varv-cache mot ca 1,3 GB med last-loop.
- **Kräver stöd i inferensmotorn.** AlphaSignal nämner vLLM, SGLang, Ollama och llama.cpp. Enligt MindStudio måste vLLM få antalet varv vid start, så flera varvtal kräver flera instanser.

## Konkret: kommandon, inställningar, exempel

Inga färdiga kommandon visades i källorna. Det som går att använda:

- Modeller på Hugging Face:
  - `thinkingmachines/Inkling-2-Mini` (samt forskningsvarianten `thinkingmachines/TML-d24-varloop-research`, tränad med 1–5 varv)
  - `nvidia/NVIDIA-Nemotron-Labs-Dory1.0-4B-BF16`
- Inkling 2 Mini körs via Ollama på Mac med minst 32 GB RAM, och finns som GGUF via Unsloth/llama.cpp samt i SGLang, vLLM och NVIDIA NIM (sammanfattning – kontrollera på sidan).
- Dory-arkitektur enligt Raschka: 8 ingångslager + 20 delade lager × 2 varv + 8 utgångslager = 56 lagerkörningar, gated GQA med 3:1 sliding window/full attention (fönster 1 024), 224 KiB KV-cache per token i bf16. AlphaSignal anger i stället 1, 2 eller 4 varv (36–96 lagerkörningar). Kolla `config.json` på Hugging Face innan du räknar på minne.
- Driftsmönster för Dory (MindStudio, overifierat): en instans med 2 varv som standard och en med 4 varv för svåra förfrågningar, med routing framför.

## Begränsningar

- Siffrorna går isär mellan källorna: Inkling 2 Mini anges ha 3,4 B eller 5,4 B aktiva parametrar (5,4 B räknar loopade vikter flera gånger). Dorys lagerlayout skiljer sig mellan Raschka (8/20×2/8) och MindStudio (16/40/16, upp till 8 varv).
- MindStudio kallar Gemma 3 27B en MoE-modell, vilket är fel (den är tät). Läs deras jämförelser med försiktighet.
- Inkling 2 Mini kör ett fast antal varv; bara forskningsmodellen har variabelt antal.
- Svagare i flerturs-chatt och uppgifter med många samtidiga krav (sammanfattning).
- Ingen dynamisk växling av varvantal per förfrågan i vLLM.

## Så kan Martin använda det

- **Lokal kodassistent:** om du vill köra en lokal modell bredvid Claude Code (t.ex. för känsliga kunddata i adon-crm som inte får lämna maskinen) är Inkling 2 Mini via Ollama på en 32 GB-Mac ett realistiskt alternativ. Behåll Claude för det kunskapstunga; den lokala modellen gör verktygsanrop och mekaniska ändringar.
- **Välj modell efter uppgiftstyp:** loopade modeller är bra på resonemang och agentflöden men inte på faktakunskap. För frågor om MongoDB-API:er eller Next.js-detaljer behövs RAG eller docs i kontexten (t.ex. via MCP), inte fler varv.
- **Kostnad vs latens i egna AI-funktioner:** om adon-infotech-projektet någon gång ska ha en självhostad modell ger varvantalet en ratt mellan latens och kvalitet. Mät med egna evals (se [evals-skills](../claude/2026-12-20-evals-skills-hamel.md)) i stället för att lita på benchmark-siffror ([AI-benchmarks ljuger](2026-12-19-ai-benchmarks-ljuger.md)).
- **Granskning:** eftersom mindre syns i CoT blir det viktigare att granska utdata (tester, diffar) än att läsa modellens resonemang.

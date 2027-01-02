---
titel: Raschka – The State of LLMs 2026 (öppna modeller, arkitekturtrender, harness som årets ord)
datum: 2027-01-02
kalla: https://magazine.sebastianraschka.com/p/the-state-of-llms-2026
nyhetsbrev: TLDR AI (via "Värt att kolla senare" 2027-01-01)
taggar: [llm, oppna-modeller, arkitektur, moe, kv-cache, harness, lokala-modeller, prognoser]
relevans: medel
---

Läst: Sebastian Raschkas årsöversikt (publicerad 31 dec 2026). Ungefär en tredjedel av texten lästes ordagrant (inledningen av avsnitt 1 och arkitekturavsnitten 2.1–2.5). Resten kom som en sammanfattning från hämtverktyget och är märkt **(sammanfattning)** nedan. Kontrollera de siffrorna mot artikeln innan du bygger på dem. Diagrammen gick inte att läsa.

## Sammanfattning

Raschka räknar **98 stora öppna modellsläpp 2026** (110 om varje arkitekturvariant räknas för sig) i sitt *LLM Architecture Gallery*. December var den intensivaste månaden. Hans huvudbudskap är att nästan allt nytt handlar om att pressa ut mer effektivitet ur samma grundarkitektur. Allt bygger fortfarande på GPT-designen, och han rekommenderar fortfarande GPT-2 som startpunkt för att lära sig.

De bästa öppna modellerna ligger **3–6 månader efter** de proprietära på Artificial Analysis-indexet. Räknar man med interna, opublicerade modeller tror han att gapet är 6–9 månader. En modell som går att köra på en laptop ligger ungefär 11 månader efter frontier enligt Epoch AI.

Årets ord (preliminärt) är **"harness"**. Vilket verktyg som kör modellen kan spela större roll än skillnaden mellan två modeller **(sammanfattning)**.

## Nyckelpunkter

**Tre sätt att använda öppna modeller**
1. Lokalt – för integritet och för att själv bestämma när modellen byts.
2. Billigt API – för många parallella agenter.
3. Som konkurrent till topp-modellerna på svåra problem (buggjakt, säkerhetsgranskning, forskning).

**Kostnad per uppgift slår poäng på topplistan.** På Artificial Analysis *Coding Agent Index* fick DeepSeek och Kimi samma poäng (49), men kostnaden per uppgift var 0,43 $ mot 2,94 $. Det blir ungefär sex DeepSeek-uppgifter per Kimi-uppgift.

**Arkitekturtrender (ordagrant läst)**
- **GQA** (grouped-query attention) används av 72 av 110 modeller (65,5 %), varav 34 också har sliding-window attention. Exempel: 32 query-huvuden men 2 KV-huvuden ger 1/16 så stor KV-cache.
- **MLA** (multi-head latent attention, från DeepSeek-V2) ökar långsamt. I DeepSeek-V2-artikeln slog MLA vanlig attention med så lite som 4 % av KV-cachen.
- **DeepSeek Sparse Attention**: en "lightning indexer" poängsätter tokens och en top-k-väljare plockar de viktigaste. SWA tar i stället bara de senaste.
- **Rekurrenta hybrider** (t.ex. Gated DeltaNet, fast minne som uppdateras per token) mer än fördubblades till 40 % under andra halvåret.
- **MoE** används av 82 av 110 modeller (74,5 %). *Latent MoE* (NVIDIA, krymper indata innan experterna) finns i 15,9 %.
- **Looped transformers** återanvänder samma lager flera varv och får mer djup utan fler parametrar. Alla fem i galleriet kom under andra halvåret. Att loopa mittenlagren i Inkling 2 Mini slog att loopa de sista på 27 av 28 tester. Se [looped transformers-anteckningen](2026-12-20-looped-transformers-lokal-ai.md).

**Lång kontext (sammanfattning)**: Över hälften av modellerna från andra halvåret klarar 1M+ tokens. Agent-harnesses använder ändå oftast 100–200K tokens per session. Att en modell anger ett stort fönster betyder inte att den hittar rätt i hela fönstret.

**Träning och harness (sammanfattning)**
- Median för förträningsdata steg från 14,8T (2025) till 18,8T tokens (2026).
- Samma modellpar skilde 18,4 poäng i ett harness men bara 1,9 i ett annat.
- Att gå från hög till max reasoning effort gav GLM-5.2 7,5 poäng på DeepSWE för ca 1,08 $ mer per försök.
- Fem drivkrafter bakom årets framsteg: arkitektur, förträning, efterträning, inferensskalning och harness engineering.

**"Decision models" (sammanfattning)**: allmänna textklassificerare som väljer mellan alternativ och ger kalibrerade sannolikheter. De används för routing och sortering, som ett billigare alternativ till en hel LLM.

## Prognoser för 2027

- GQA finns kvar i mer än hälften av modellerna. MLA ökar långsamt, oftare ihop med sparse attention.
- Rekurrenta hybrider växer mest. Latent MoE ökar kraftigt. MoE-andelen ligger kvar runt 75 %.
- Gapet mellan öppet och stängt ligger kvar på 3–6 månader.
- Fler lager slutar ha egen KV-cache. I Gemma 4 E4B ger de första 24 lagren K/V åt alla 42.
- **(sammanfattning)** 30–50 % av öppna släpp under andra halvåret 2027 blir looped.
- **(sammanfattning)** "Granskarnas år": att bygga mjukvara är lätt, att underhålla den (säkerhet, drift) är svårt. Därför blir pålitliga granskare och gott omdöme viktigare.

## Konkret: kommandon, inställningar, exempel

- **Jämför kostnad per uppgift** på Artificial Analysis innan du byter modell för agentarbete, inte bara poängen.
- **llama.cpp**: `--lazy-mode on` sparade 10,9 GiB RAM-topp för en modell med n-gram-embeddings, mot 3,5 % lägre avkodningshastighet **(sammanfattning)**.
- **Laptop-modeller**: Qwen3.8 27B och Muse Glimmer 1.5 går på en MacBook Pro med 48 GB.
- **Testa lång kontext själv**: lägg in en känd fakta djupt i en stor kontext och kontrollera att modellen hittar den innan du litar på att 1M tokens fungerar.

## Begränsningar

- Två tredjedelar av artikeln lästes bara via sammanfattning (avsnitt 2.6–5 och prognoserna om looping och granskare).
- Raschka skriver själv att han inte använt Anthropics modeller under andra halvåret 2026. Översikten handlar främst om öppna modeller.
- Siffror om gapet bygger på ett enda index (Artificial Analysis Progress Index) och ändras snabbt.

## Så kan Martin använda det

- **Harness före modell.** När Claude Code och ett annat verktyg ger olika resultat är det oftare harness (kontext, verktyg, CLAUDE.md, skills) än modellen som avgör. Lägg tiden på CLAUDE.md, hooks och skills i adon-infotech och adon-crm, inte på att byta modell.
- **Kostnad per uppgift som mått.** Om Martin kör parallella subagenter eller schemalagda körningar (som den här) är det kostnad per klar uppgift som räknas. Att logga tokens per PR eller per kort i /kort-flödet ger ett eget mått.
- **Lokal modell för känslig kod.** Vill han ha något som aldrig lämnar datorn är en 27B-modell på en 48 GB-Mac nu ett realistiskt alternativ för enklare uppgifter. Kopplar till [ChatGPT Desktop-läckan](../devops/2027-01-01-chatgpt-desktop-laddade-upp-lokal-kod.md).
- **Granskning blir flaskhalsen.** Prognosen om "granskarnas år" passar med [blind granskning med flera agenter](../claude/2027-01-01-blind-granskning-flera-agenter.md): lägg automatiserad granskning i PR-flödet i stället för att skriva mer kod snabbare.
- **Decision models för routing.** En billig klassificerare som sorterar inkommande ärenden i adon-crm (t.ex. kategori eller prioritet) kan vara billigare och stabilare än ett LLM-anrop per ärende.

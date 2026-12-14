---
titel: Nattlig agenttriage med Claude Routines och Sentry MCP
datum: 2026-12-12
kalla: https://sentry.io/cookbook/automate-ai-agent-triage-claude-routines/
nyhetsbrev: TLDR Dev (från "Värt att kolla senare" 2026-12-11)
taggar: [claude-code, routines, schemalagda-uppgifter, mcp, sentry, observability, agenter]
relevans: hög
---

## Sammanfattning

Sentry beskriver (cookbook + blogginlägg av Trevor Elkins, aug 2026) hur de låter en **Claude Routine** – en schemalagd Claude-uppgift – varje morgon gå igenom gårdagens konversationer för deras egen AI-agent Seer. Rutinen hämtar data via **Sentry MCP** från Sentrys *Agent Tracing*, hittar trasiga verktygsanrop och felaktiga resonemang, och skapar ärenden i **Linear** – men bara för nya problem. Arbetsfördelningen: MCP hämtar och filtrerar data, Claude står för omdömet. Sentry säger att de flesta fixar landade samma dag.

## Nyckelpunkter

**Förutsättningar**
- Sentry-projekt med en AI-agent och Agent Tracing påslaget i SDK:t (guider finns för Python, Node.js, Next.js, React Native m.fl.).
- Claude-konto med tillgång till Routines.
- Linear (eller annan tracker) med MCP-connector.

**Steg (cookbook, 15–20 min)**
1. Slå på Agent Tracing och sätt `tracesSampleRate` tillräckligt högt; använd Sentrys sampling-strategier vid hög volym.
2. Verifiera i Sentry under *Explore → Agents*: varje konversation ska visa längd, antal meddelanden, fel, kostnad och verktygsanrop.
3. Lägg till Sentry MCP-connectorn (`mcp.sentry.dev`) och Linear MCP i Claude.
4. Skapa rutinen: daglig körning på morgonen.
5. Granska de första körningarna och justera.

**Vad rutinen gör varje körning (bloggen)**
1. Aggregerad statistik för perioden (antal konversationer).
2. Aggregerad verktygsstatistik: vilka verktyg felar och hur ofta.
3. Stickprov på spans från felande verktyg.
4. Stickprov på hela konversationer *med och utan* verktygsfel – stämmer slutsatsen med resonemanget?
5. Hämtar agentens kodbas som kontext.
6. Sammanställer en rapport med nya fynd.
7. Söker i Linear efter befintliga ärenden och skapar bara nya.

**Exempelutfall:** ~450–550 konversationer och ~11 000 verktygsanrop på ett dygn. Ca 21 % av konversationerna hade minst ett verktygsfel, mest självkorrigerade omförsök. Grundorsaker: ett `repo_name` där en monorepo-sökväg hängts på ("repository not found"), en gissad `project_slug`, och två konversationer som hängde 30–56 s innan ett ogenomskinligt "internal error" (backend-signal). Fixen: ge agenten reponamnet i stället för att låta den gissa.

**Felkategorier att bevaka:** verktygsfel (ovanligt hög andel), hallucinerade indata (gissade id:n), latensavvikelser, agentloopar (många fler verktygsanrop än normalt), kostnadsavvikelser, och resonemangsfel utan verktygsfel.

## Konkret: kommandon, inställningar, exempel

Promptmall (Sentrys struktur, egen översättning och anpassning – håll den kort och fokuserad på omdöme, specificera inte exakta MCP-frågor):

```text
Använd Sentry MCP och titta på de senaste 24 timmarnas konversationer för <produkt>.
Leta efter fel under <steg> och avgör om några verktyg är trasiga.
Ta stickprov även på lyckade konversationer och kontrollera dem.
Sök i Linear-projektet <projekt> efter befintliga ärenden och
skapa ärenden bara för nya fynd, med exempel-länkar och felandelar.
```

Tips från källan:
- Sök alltid efter dubbletter innan ärenden skapas.
- Ta stickprov på både felande och lyckade konversationer.
- Sortera stickprov på antal verktygsanrop eller tokenåtgång för att hitta agenter som "trashar".
- Hårdkoda inte org-detaljer – använd variabler.
- Rutinen läser inte allt: aggregat först, sedan några dussin stickprov av 400–800 konversationer. Kostnaden beskrivs som ungefär en längre chattsession.

Samma upplägg fungerar med cron + LLM-API eller en GitHub Action; Routines sköter schemat och MCP-anslutningen.

### SDK-setup för Agent Tracing i Next.js (tillagt 2026-12-14)

Källor: [Getting started](https://docs.sentry.io/product/agents/getting-started/) och [Next.js agent tracing](https://docs.sentry.io/platforms/javascript/guides/nextjs/agent-tracing.md).

- **Versioner:** automatisk instrumentering av AI-SDK:er kräver `@sentry/nextjs` **11.0.0 eller senare** med tracing påslaget. Streamande gen_ai-spans kräver 10.61.0 eller senare.
- **Integrationer som instrumenteras automatiskt från 11.0.0** (ingen manuell `integrations`-post behövs): Vercel AI SDK, OpenAI, Anthropic, Google Gen AI, LangChain, LangGraph, Mistral, Groq, Together AI, Mastra med flera.
- **Steg:**
  1. Skapa ett Sentry-projekt för repot.
  2. Kör `npx sentry@latest` för att installera/konfigurera.
  3. Skicka en agent-request.
  4. Titta under **Explore → Agents**.
  5. Namnge agenterna så att de kan filtreras.
- **Integritet:** SDK:n spelar in prompter och svar (in- och utdata) **som standard**. Stäng av globalt:

```ts
Sentry.init({
  dsn: process.env.SENTRY_DSN,
  dataCollection: { genAI: { inputs: false, outputs: false } },
});
```

  Det går också att styra per integration med `recordInputs` och `recordOutputs`.
- **Conversations** (gruppera en chatt): anropa `Sentry.setConversationId("conv_abc123")` i början av varje request som gör AI-anrop (`null` nollställer). Anropa `Sentry.setUser({ id, email, username })` per request/session så att användarkolumnen fylls i.
- Annat (inte läst): manuell instrumentering för egna runtimes och MCP-övervakning (`.../nextjs/mcp-monitoring.md`). `llms.txt` finns på `docs.sentry.io/llms.txt`.

## Begränsningar

- Cookbook-källan visar ingen SDK-kod. Setupen ovan kommer från Sentry-dokumentationen. `sendDefaultPii` och `tracesSampleRate` för AI-spans beskrivs inte på de lästa sidorna, se tracing-sidan för Next.js.
- Inget exakt schema (cron) eller Routine-konfiguration anges.
- "Fixar samma dag" är en anekdot, inte ett mätvärde.
- Sentrys inlägg är delvis marknadsföring för Sentry; mönstret är leverantörsneutralt.

## Så kan Martin använda det

- **Mönstret passar exakt den här kunskapsbanken:** en schemalagd Claude-uppgift som läser data via MCP, tar stickprov, kontrollerar mot befintliga poster (här `_meta/behandlade.md`, där Linear-sökning) och bara skriver nytt.
- **Next.js (adon-infotech, adon-crm):** om ni har AI-funktioner (t.ex. LLM-anrop i API-routes) – slå på Sentry Agent Tracing i `@sentry/nextjs` och sätt upp en morgonrutin som skapar Trello-kort (i stället för Linear) för nya felmönster. Korten kan sedan köras genom /kort-flödet.
- **Lärdomen om gissade id:n** är direkt användbar i egna verktyg/MCP-servrar: ge agenten exakta identifierare (reponamn, projekt-id, MongoDB-collection) i kontexten i stället för att låta den gissa och försöka igen.
- **CI-variant:** samma prompt i en nattlig GitHub Action med Claude Code headless om Routines inte passar.

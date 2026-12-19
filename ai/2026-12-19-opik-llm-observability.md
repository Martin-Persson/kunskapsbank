---
titel: Opik – öppen plattform för tracing, evals och övervakning av LLM-appar och agenter
datum: 2026-12-19
kalla: https://github.com/comet-ml/opik
nyhetsbrev: TLDR AI (15 dec, från "Värt att kolla senare")
taggar: [observability, evals, llm-as-judge, tracing, opentelemetry, mcp, sjalvhostning]
relevans: medel
---

Repots README lästes, ungefär första halvan ordagrant. Självhostning, integrationer och licensdetaljer kom via sammanfattning och är markerade "(sammanfattning)". TypeScript-SDK:ns mapp gick inte att läsa, så npm-paketnamnet är inte bekräftat.

## Sammanfattning

Opik (från Comet) är en Apache-2.0-licensierad plattform för att felsöka, utvärdera och övervaka LLM-applikationer, RAG-system och agentflöden. Hela plattformen, inklusive backend, kan självhostas gratis. Den täcker samma behov som Langfuse, LangSmith och Logfire: spårning av varje LLM-anrop och verktygsanrop i ett träd, dataset och experiment, LLM-as-judge-mått (hallucination, svarsrelevans, kontextprecision), promptversionering, dashboards med regler för onlineutvärdering, guardrails och en optimerare för promptar och agenter. Den har också en PyTest-integration för att köra evals i CI.

## Nyckelpunkter

- **Tracing:** dekoratorn `@track` loggar funktionen och alla nästlade anrop. OpenTelemetry stöds, så alla språk med ett OTel-SDK kan skicka spår (sammanfattning).
- **Evals:** dataset, experiment och färdiga LLM-as-judge-mått som Hallucination, Answer Relevance och Context Precision, samt heuristiska och egna mått.
- **Integrationer:** Anthropic, OpenAI, LangChain/LangGraph, LlamaIndex, CrewAI, DSPy, LiteLLM, Ollama, Google ADK m.fl. Vercel AI SDK nämns. Det finns också ett Claude Code-plugin, `comet-ml/opik-claude-code-plugin` (sammanfattning).
- **MCP för kodagenter:** Opik kan kopplas till agenten så att den kan läsa traces och resultat.
- **Skala:** projektet anger över 40 miljoner traces per dag.

## Konkret: kommandon, inställningar, exempel

```bash
# Python-SDK
pip install opik
opik configure          # frågar efter självhostad adress eller Comet-API-nyckel

# Koppla en kodagent via MCP (kräver uv)
uvx opik mcp configure
# alternativ: npx add-mcp https://www.comet.com/opik/api/v1/mcp --name opik-mcp

# Självhosta (sammanfattning)
git clone https://github.com/comet-ml/opik.git
cd opik && ./opik.sh          # hela sviten i Docker, UI på localhost:5173
./opik.sh --stop              # --clean tar bort alla datavolymer
```

```python
from opik import track

@track
def svara(fraga: str) -> str:
    ...
```

För TypeScript finns ett SDK. Kontrollera paketnamn och exempel i Opiks quickstart (<https://www.comet.com/docs/opik/>) innan det används.

## Begränsningar

- TypeScript-SDK:n, Helm-installationen och Vercel AI SDK-integrationen lästes inte och kan vara mindre mogna än Python-delen.
- Självhostningen kör flera tjänster i Docker, så det är tyngre än att logga till MongoDB själv.
- LLM-as-judge-mått har samma problem som Hamel Husain beskriver (se [AI-benchmarks ljuger](2026-12-19-ai-benchmarks-ljuger.md)): de måste kalibreras mot handgranskade exempel.

## Så kan Martin använda det

- **AI-funktioner i adon-crm:** om CRM:et får LLM-funktioner (sammanfattningar, klassificering av ärenden) ger Opik spårning och evals utan att man bygger en egen trace-viewer. Självhosta lokalt med `./opik.sh` först och utvärdera innan något går i produktion.
- **Evals i CI:** PyTest-integrationen passar för Python-delar. För Next.js/TypeScript-delen kan man skicka OTel-spår från route handlers till Opik och köra eval-dataset som ett separat CI-jobb som rapporterar spridning, inte bara medelvärde.
- **Claude Code-uppföljning:** pluginet och MCP-kopplingen gör det möjligt att låta Claude Code läsa traces från en misslyckad körning och föreslå orsaken. Det är värt att testa när en AI-funktion beter sig oväntat.
- Jämför med Logfire (`Värt att kolla senare` 17 dec) innan ett verktyg väljs. Opik är helt öppen källkod, vilket väger tungt om data inte får lämna egen miljö.

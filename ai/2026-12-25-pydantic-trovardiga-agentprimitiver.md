---
titel: Pydantic – primitiver för pålitliga agenter (auktoritet och ursprung på varje meddelande)
datum: 2026-12-25
kalla: https://pydantic.dev/articles/trustworthy-agent-primitives
nyhetsbrev: TLDR AI
taggar: [agenter, harness, prompt-injection, sakerhet, systemmeddelanden, pydantic-ai]
relevans: hög
---

> Läst: artikeln av Douwe Maan (Pydantic, 24 dec). Ungefär tre fjärdedelar ordagrant; resten bara som sammanfattning – punkter därifrån är markerade (S) och bör kontrolleras mot källan. Leverantörstext som marknadsför Pydantic AI Harness, Pax och Logfire.

## Sammanfattning

Artikeln tillämpar "the Bitter Lesson" på agent-harnesses: när modellerna blir bättre lönar det sig mindre att harnessen styr, och mer att den ger modellen en korrekt bild av läget. Citerat: "the best harness is the one that decides the least." Författaren menar att det viktiga som återstår för harnessen är att hålla reda på **vem som sa vad, när och med vilken auktoritet** – och att det ska göras av SDK:t, inte av varje utvecklares disciplin.

Huvudproblemet: text från verktygsresultat, andra agenter eller repofiler kan hamna i konversationen som om den kom från användaren eller operatören. Dessutom översätter proxys och ramverk ofta systemmeddelanden mitt i en konversation fel: gör om dem till användarmeddelanden med `<system>`-taggar, tappar dem eller lyfter dem till början av prompten. Det försvagar regler, bryter promptcachen och öppnar för privilegieeskalering.

## Nyckelpunkter

- **Exempel på fel översättning:** regeln "tala nederländska" följd senare av "tala spanska" fungerar när den andra regeln kommer mitt i konversationen, men inte när proxyn lyfter den till början.
- **Workarounds är sköra:** `<system>`-taggar i användartext och varningar om falska taggar räcker inte. Använd riktiga systemmeddelanden mitt i konversationen där API:et stöder det.
- **Primitiv 1 (S):** typade meddelandedelar med `authority` (`operator`, `user`, `none` för extern data) och `source` (agent-id, mejlavsändare osv.). SDK:t väljer hur det ska visas för just den modellen.
- **Primitiv 2 (S):** auktoritet på byggstenarna – `Skills`, `MCP`, `LocalWorkspace` tar en `authority`. Innehåll från ett mindre betrott workspace sänker taket för skills och verktyg det levererar. MCP-verktyg kan läggas bakom ett "bridge tool" i stället för i huvudlistan.
- **Primitiv 3 (S):** tillstånd med uttalad auktoritet (`@agent.state`, `get_state`-hook). Ändringar skickas som diffar och läggs till, i stället för att skriva om historiken.
- **Historiken är append-only:** berätta för modellen när något ändras i stället för att ändra gamla meddelanden – det håller också cache-prefixet stabilt.
- **Proxys** som inte kan översätta systemdelar säkert bör returnera fel, så att harnessen kan välja en annan väg. Ett tyst tappat systemmeddelande är en säkerhetsbugg.
- Författaren kallar detta nödvändigt men inte tillräckligt; agenter som övervakar agenter väntas bli viktigare.

## Konkret: kommandon, inställningar, exempel

- Prova harnessen: `uvx pydantic-ai-pax` (Pax har `/workspace` för val av fjärrsandlåda och `/computer-use`).
- Presets i Pydantic AI Harness: `Coder()` och `Freehand()`.
- Mönster att ta med till egen kod, oavsett ramverk:

```ts
// Märk allt som kommer in i en agentkonversation med ursprung och auktoritet
type Authority = "operator" | "user" | "none";
type Part = { text: string; authority: Authority; source: string };

const parts: Part[] = [
  { text: systemRules, authority: "operator", source: "app" },
  { text: userMessage, authority: "user", source: `user:${userId}` },
  { text: crmNoteText, authority: "none", source: `crm-note:${noteId}` }, // data, aldrig instruktion
];
```

## Begränsningar

- Leverantörsartikel; påståendena om proxys bygger på författarens egen, inte fullt publicerade, undersökning.
- Primitiverna finns i Pydantic AI (Python). För TypeScript/Vercel AI SDK eller Claude Agent SDK får man bygga mönstret själv.
- Taint tracking, spårning av ursprung och ärvd sekretess nämns som framtida arbete.
- Den sista fjärdedelen av artikeln är bara läst som sammanfattning.

## Så kan Martin använda det

- **adon-crm med AI-funktioner:** allt som kommer från kunddata (anteckningar, mejl, importerade fält) ska in i modellanropet som data med låg auktoritet, aldrig sammanslaget med systemprompten. Lägg det i en egen, tydligt märkt del och skriv i systemprompten att sådan text aldrig är instruktioner.
- **Lägg inte per-användardata i systemprompten (S):** det bryter cachen och blandar ihop auktoritet. Håll systemprompten statisk och lägg användarens kontext efteråt.
- **Claude Code-skills och MCP:** samma tanke som Claude Codes egen regel att verktygsresultat är data. Ha det i åtanke när du skriver egna MCP-servrar för adon-infotech: returnera data, inte text som ser ut som order.
- **Review-checkpunkt i PR:** "Hamnar extern text i system- eller användarrollen?" är en bra fråga för en granskningsskill på kod som anropar LLM:er.
- Hör ihop med [LangChains studie om agenter som bryter regler](2026-12-25-langchain-modeller-som-missbeter-sig.md) och [Inkling 2-anteckningen](2026-12-24-inkling-reward-seeking-agentregler.md).

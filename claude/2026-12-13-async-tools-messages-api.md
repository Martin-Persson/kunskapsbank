---
titel: Async tools i Messages API – låt Claude jobba vidare medan långsamma verktyg kör
datum: 2026-12-13
kalla: https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools
nyhetsbrev: Claude Platform release notes
taggar: [claude-platform, tool-use, agenter, async, messages-api, managed-agents]
relevans: hög
---

## Sammanfattning

Den 9 december 2026 släppte Anthropic **async tools** för Messages API. Ett långsamt custom-verktyg kan svara direkt med ett `tool_result` som har `status: "running"`. Claude jobbar då vidare: anropar andra verktyg, svarar användaren eller avslutar turen. När Claude inte har något mer att göra anropar den ett inbyggt **wait-verktyg**. Appen håller wait-anropet öppet tills ett resultat finns, användaren skriver något eller tiden går ut, och skickar sedan det sena resultatet. API:t håller ingen anslutning öppen och mäter ingen timeout – allt tillstånd läses ur konversationen. Managed Agents har samma sak i beta.

Tidigare nämnd kort i [samlade changelogen](2026-12-12-claude-changelog-rss.md); här är detaljerna från dokumentationen.

## Nyckelpunkter

- **Bara custom-verktyg** som definieras i requesten. Inte server-verktyg, MCP connector-verktyg, bash/text editor/memory/computer use, wait-verktyget självt eller programmatic tool calling.
- **Statusvärden:** `running`, `completed`, `failed`. Ett resultat utan `status` är slutgiltigt. `failed` kräver text. `status` och `is_error` får inte kombineras.
- **Wait-verktyget:** `type: "wait_20261101"`, `name: "wait"`, valfri `max_wait_seconds` (1–86400) som appen själv upprätthåller. Claude kan skicka `input.timeout_seconds`; gränsen blir det minsta av de två. Ett eget verktyg som heter `wait` krockar.
- **Regler för sena resultat:** ett resultat per anrop och meddelande, `tool_result`-block före text, inget efter det slutliga resultatet, verktyget måste finnas kvar i `tools` i varje senare request (annars 400), och wait-verktyget måste finnas med i varje request som bär running- eller sena resultat.
- **Loopen får inte sluta på `end_turn`** om något anrop fortfarande kör – då skickas resultatet aldrig.
- **Stöd i modellen** kollas via Models API: `capabilities.async_tools.supported`. Opus 5.5, Sonnet 5.5 och Haiku 5.5 m.fl. stöds.
- **SDK:ns tool runner stöder inte async tools** – loopen måste anropa API:t direkt. Använd senaste SDK-versionen för typerna.
- **Managed Agents (beta):** `async_tools: { "type": "enabled" }` när sessionen skapas (sidan för detta kunde inte läsas).
- På Haiku 5.5: skicka ett klart resultat i en egen request och användarens text efter Claudes svar, annars ignoreras sena resultat oftare.

## Konkret: kommandon, inställningar, exempel

Flödet (rekonstruerat från dokumentationen, förkortat):

```json
// tools i requesten
[{ "name": "run_export", "description": "...", "input_schema": { ... } },
 { "type": "wait_20261101", "name": "wait", "max_wait_seconds": 600 }]

// 1. Claude anropar det långsamma verktyget
{"role":"assistant","content":[{"type":"tool_use","id":"toolu_01","name":"run_export","input":{"kund":"acme"}}]}
// 2. Appen svarar direkt
{"role":"user","content":[{"type":"tool_result","tool_use_id":"toolu_01","content":"Jobb 12 startat.","status":"running"}]}
// 3. Claude har inget mer att göra och anropar wait
{"role":"assistant","content":[{"type":"tool_use","id":"toolu_02","name":"wait","input":{}}]}
// 4. När jobbet är klart: svara på wait och skicka slutresultatet i samma meddelande
{"role":"user","content":[
  {"type":"tool_result","tool_use_id":"toolu_02","content":"A result arrived."},
  {"type":"tool_result","tool_use_id":"toolu_01","content":"Export klar: 4 812 rader."}]}
```

Rekommenderade svarstexter på wait: "A result arrived.", "No news. The wait ended after {seconds} seconds." och "No call is running."

TypeScript-skiss för loopen:

```ts
while (true) {
  const res = await client.messages.create({ model: "claude-opus-5-5", tools, messages, max_tokens: 4096 });
  messages.push({ role: "assistant", content: res.content });
  const calls = res.content.filter(b => b.type === "tool_use");
  if (calls.length === 0 && running.size === 0) break;      // inget kör – klart
  // slow tools -> starta jobb, svara status "running"; wait -> await nästa klara jobb (med timeout)
}
```

## Begränsningar

- Prompt caching och bevarat thinking påverkas när `tools` ändras.
- Sena resultat är otrodd verktygsutdata; godkännanden för riskabla steg måste ligga i egen kod.
- Inte HIPAA-berättigat; ZDR gäller med vissa undantag.
- Managed Agents-sidan och underliggande sidor om felhantering lästes inte.

## Så kan Martin använda det

- **adon-crm:** om du bygger en admin-assistent mot API:t (t.ex. "sammanställ kundens historik och exportera") kan tunga MongoDB-aggregeringar eller CSV-exporter bli async-verktyg. Claude kan under tiden svara användaren eller hämta annat i stället för att blockera hela anropet.
- **adon-infotech:** kampanjrapporter som hämtar data från annonsplattformar (långsamma externa API:er) är typiska kandidater. Starta jobbet, låt Claude förklara vad som händer, leverera siffrorna när de kommer.
- **Börja litet:** gör ett enda långsamt verktyg async i ett befintligt agentflöde, lägg till wait-verktyget och testa att loopen inte avslutas på `end_turn` medan jobbet kör. Använd inte SDK:ns tool runner för detta.
- För Claude Code-arbetsflödet är detta inte direkt användbart – Claude Code har redan bakgrundskommandon och Monitor.

---
titel: Claude Opus 5.6 och Sonnet 5.6 – nyheter och allt som går sönder vid bytet
datum: 2026-12-22
kalla: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
nyhetsbrev: Claude Team (Inkorg), TLDR AI, TLDR Dev, AlphaSignal, Forward Future
taggar: [claude, claude-api, modeller, migrering, preserved-thinking, structured-outputs, claude-code]
relevans: hög
---

Lästa sidor: Anthropics lanseringssida, [migreringsguiden för Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide), [What's new in Claude Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6) och [Preserved thinking](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking). Lanseringssidan och migreringsguiden lästes till ungefär hälften ordagrant, resten via sammanfattning; uppgifter som bara kom därifrån är markerade *(sammanfattning)*. Sidan om prefixkontroller (`/preserved-thinking/prefix-checks`) gick inte att hämta, så den fullständiga listan över vad som utlöser 400-felet saknas.

## Sammanfattning

Anthropic släppte Claude Opus 5.6 och Claude Sonnet 5.6 den 21 december 2026, till samma pris som föregångarna. Opus 5.6 är bättre på tung ingenjörskonst (granska stora kodbaser, spåra incidenter till rotorsak), läser källor noggrannare, skriver mer koncist och är klart bättre på vision, 3D och spatiala uppgifter. Sonnet 5.6 håller sig till projektets befintliga konventioner, kontrollerar sitt arbete innan det lämnas tillbaka och förklarar varje ändring. Enligt AlphaSignal slår Sonnet 5.6 den gamla Opus 5.5 på kod för halva priset. Sonnet 5.6 blir standardmodell i Claudes gratisplan.

Det viktiga för den som anropar API:t är att bytet **inte** är en ren modell-ID-ändring. Det finns en lång lista med brytande ändringar: tänkandet går inte att stänga av, `budget_tokens` och tvingat verktygsval ger 400, sampling-parametrar avvisas, structured outputs har en ny `stop_reason`, och *preserved thinking* gör att man inte längre fritt kan ändra systemprompt, verktyg eller tidigare turer mellan anropen om man skickar tillbaka tänkandet.

## Nyckelpunkter

- **Modell-ID:** `claude-opus-5-6` och `claude-sonnet-5-6` (fasta ID, inga alias). Bedrock: `global.anthropic.claude-opus-5-6`. Finns även på Google Cloud och Microsoft Foundry.
- **Pris per miljon token:** Opus 5.6 $4 in / $20 ut, Sonnet 5.6 $2 / $10. Samma som 5.5.
- **Kontext:** 1M token utan beta-header *(sammanfattning)*. Rekommenderad `max_tokens`: 128 000 för agentisk kodning, 64 000 för annat på xhigh/max *(sammanfattning)*.
- **Benchmarks (Opus 5.6 / Sonnet 5.6):** FrontierCode 2.0 57,6 % / 52,1 %, Terminal-Bench 4.1 73,0 % / 67,9 %, Artificial Analysis Intelligence Index 65 / 59 (GPT-6.3 Astra 61). På Medium effort når Opus 5.6 56 % på FrontierCode mot 31 % för Opus 5.5.
- **Sonnet 5.6 i Claude Code:** drar in fler verktyg i kontexten och kostar runt 10 % mer på standardnivå. Anthropic föreslår Low effort om kostnaden är viktig.
- **Standard-effort är Medium** på båda modellerna (Sonnet 5.5 hade High). Sätt effort uttryckligen om du vill behålla en nivå. Obs: migreringsguiden och what's-new-sidan säger olika om Opus 5.5:s standard; lita på att alltid sätta värdet själv.
- **Samma effort-nivå betyder inte samma mängd tänkande** som på 5.5. Opus 5.6 anropar verktyg oftare innan den presenterar en plan och kan läsa mer under research.
- **Säkerhetsspärrar:** vissa förfrågningar om biologi, cybersäkerhet, kryptografi och LLM-förträning skickas vidare till tidigare modeller (t.ex. Opus 5.5 eller Opus 5). Server-side fallback finns som opt-in-beta.
- **Opus 5.6 är en "Covered Model"**: kräver 30 dagars datalagring för automatisk säkerhetsövervakning. Utan det svarar API:t 400. ZDR bara för berättigade enterprise-kunder.
- **Fast mode** för Opus 5.6 kommer senare på Claude Platform. Ta bort `speed`-parametern innan bytet, annars fel.
- **Kampanj:** upp till dubbla användningsgränser 21 dec–3 jan på betalda planer.

## Konkret: kommandon, inställningar, exempel

### Migrera med Claude Code

```text
claude update
/claude-api list what breaks moving to claude-opus-5-6. Don't edit code.
/claude-api migrate this project to claude-opus-5-6
/claude-api preserved-thinking-migration
```

Det första är en läs-bara-genomgång, det andra gör ändringarna, det tredje kontrollerar koden som bygger anropen mot preserved thinking-reglerna.

### Brytande ändringar och lösningar

| Gammalt | Händer på 5.6 | Gör så här |
|---|---|---|
| `thinking: {type: "disabled"}` eller `between_tools` | 400 | `thinking: {type: "adaptive"}` (eller utelämna) + `output_config: {effort: "low"}`, höj `max_tokens` |
| `thinking: {type: "enabled", budget_tokens: N}` | 400 | `adaptive` + effort. Översätt inte budget till effort rakt av |
| `tool_choice: {type: "any"}` / `{type: "tool"}` | 400 (även token counting) | `tool_choice: {type: "auto"}` + `strict: true` på verktygen eller structured outputs |
| `temperature`, `top_p`, `top_k` | kan ge 400 även på standardvärden | ta bort dem |
| Prefill (sista meddelandet är assistent) | 400 *(sammanfattning)* | använd structured outputs i stället |
| `nullable` i JSON-schema | 400 | `{"anyOf": [{"type": "string"}, {"type": "null"}]}` |
| Structured outputs | kan sluta med `stop_reason: "schema_enforcement_failed"` på HTTP 200 | kolla `stop_reason` innan JSON används, försök igen vid behov; läs JSON ur sista textblocket |
| `output_format` | flyttat *(sammanfattning)* | `output_config.format` |
| Thinking-summaries strömmas | kommer först när blocket är klart; tom `thinking_delta` ungefär varje sekund | nollställ idle-timeout på alla events; strömma `display: "titles"` (beta) om UI:t visar framsteg |
| `speed: "fast"` | fel tills fast mode finns | ta bort `speed` och fast-mode-headern |
| MCP-servernamn som `localhost:8080` | avvisas | bara a–z, 0–9, `-`, `_` |

Svar kan börja med thinking-block och thinking-tokens räknas mot `max_tokens` och debiteras som output. Läs block efter `type`, inte position.

### Preserved thinking

Ett thinking-block är bundet till allt som kom före det: system, tools och alla tidigare meddelanden. Ändrar du något av det och skickar tillbaka blocket kan du få 400 ("bound to a different conversation"). Utlösare enligt de lästa sidorna:

- ändra systemprompt, verktygslista eller ett tidigare meddelande mellan anrop
- redigera, flytta eller delvis ta bort thinking-block, eller utelämna ett tomt block
- en MCP-server som ändrar sin verktygslista (om den inte är låst)
- ändra ett verktygs schema

Lösningar: gör historiken *append-only*, lägg nya instruktioner som `role: "system"`-meddelanden där plattformen stöder det, skicka tillbaka varje block på sin plats, lås MCP-verktygslistor. Nödlösning tills koden är fixad:

```json
// header: anthropic-beta: thinking-binding-controls-2026-08-01
"thinking": {
  "type": "adaptive",
  "block_binding": { "prefix_mismatch_behavior": "drop_block" }
}
```

Anropet lyckas då men utan resonemanget i de block som inte matchar (kan ge fler output-tokens). Block är också bundna till kontot/organisationen och tappas tyst om de skickas från ett annat konto. Byter man modell mitt i en konversation tappas Opus 5.6-blocken för den andra modellen men läses igen när man byter tillbaka, så skicka alltid hela historiken.

### Exempelanrop (TypeScript-SDK, efter uppdatering)

```ts
const res = await anthropic.messages.create({
  model: "claude-sonnet-5-6",
  max_tokens: 16000,
  thinking: { type: "adaptive" },
  output_config: { effort: "low" },
  messages,
});
if (res.stop_reason === "schema_enforcement_failed") {
  // försök igen eller fall tillbaka
}
```

Fältnamnen kommer från migreringsguiden; kontrollera mot SDK-typerna innan det används.

### Server-side fallback (beta)

Header `server-side-fallback-2026-07-01` och parametern `fallbacks` (lista med tillåtna modeller, t.ex. `claude-opus-5-5`, eller `"default"`). Används för vissa blockerade förfrågningar; `general_harms` och `reasoning_extraction` försöks aldrig igen.

## Begränsningar

- Prisuppgifter, 1M-kontext och `max_tokens`-rekommendationer kom från sammanfattad text; kontrollera på prissidan och modellöversikten.
- Fullständig lista över prefixkontroller saknas (sidan gick inte att läsa).
- 30 dagars lagring krävs för Opus 5.6, vilket kan vara en fråga för kunddata i adon-crm.
- Säkerhetsomdirigeringar kan träffa harmlöst arbete (t.ex. kryptografi i vanlig kod).

## Så kan Martin använda det

- **Claude Code:** byt standardmodell för vardagsarbete till Sonnet 5.6 på Low/Medium och låt Opus 5.6 ta tunga granskningar och felsökning. Testa i en vecka och jämför tokenkostnad (Sonnet 5.6 kostar ~10 % mer per session).
- **Om adon-infotech eller adon-crm anropar Claude API:t:** kör först `/claude-api list what breaks moving to claude-opus-5-6. Don't edit code.` i respektive repo. Leta särskilt efter `budget_tokens`, `temperature`, `tool_choice: "any"`, prefill och `nullable` i zod-genererade scheman. Håll migreringen per projekt i egna PR:er.
- **Konversationslogik:** om något av projekten bygger om systemprompten per anrop (t.ex. med dagens datum eller användardata) bryter det preserved thinking. Flytta dynamiska delar till ett nytt `role: "system"`-meddelande sist i stället för att skriva om prompten.
- **Structured outputs:** lägg en gemensam hjälpfunktion som kollar `stop_reason` och gör ett nytt försök, och använd den överallt i stället för att parsa JSON direkt.
- **CI:** lägg till ett test som gör ett riktigt anrop med två turer och verktyg mot 5.6 och failar på 400, så att prefixfel fångas innan deploy.
- Relaterat: [Claude Code-changelog](2026-12-20-claude-code-changelog.md), [Bun 1.5 – Claude Code kör nu AOT-kompilerat](../utveckling/2026-12-22-bun-1-5-aot-compile.md).

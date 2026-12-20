---
titel: evals-skills – skills som låter en kodagent bygga evals för LLM-funktioner (Hamel Husain & Shreya Shankar)
datum: 2026-12-20
kalla: https://hamel.dev/blog/posts/evals-skills/
nyhetsbrev: TLDR AI 17 dec (via Hamels benchmark-artikel), från "Värt att kolla senare"
taggar: [skills, evals, llm-as-judge, claude-code, plugin, error-analysis, testning]
relevans: hög
---

Lästa källor: Hamels blogginlägg (helt), README i det gamla repot `hamelsmu/evals-skills` (helt) samt skill-katalogerna skills.sh och SkillsMP (för det nya repots skill-lista). Själva GitHub-repot `ai-evals-course/evals-skills` lästes inte direkt; skill-listan nedan är en sammanvägning och bör kontrolleras där.

## Sammanfattning

Hamel Husain och Shreya Shankar (som håller kursen *AI Evals for Engineers & PMs*) har paketerat sina vanligaste råd om evals som **skills för kodagenter**. Fokus är *produkt-evals* – din pipeline, din uppgift, dina data – inte generella benchmarks som MMLU. Poängen är att stoppa de vanligaste misstagen: att direkt gripa efter generiska mått eller full automation innan man har tittat på data. Agenten guidas i stället att läsa traces, kategorisera fel, skriva domare (LLM-as-judge) för det som är subjektivt, och kalibrera domarna mot mänskliga etiketter.

Repot har flyttat. `hamelsmu/evals-skills` är märkt "This repository is deprecated." Nya hemmet är `ai-evals-course/evals-skills`, ett plugin som heter `evals`.

## Nyckelpunkter

Skills (sammanvägt från bloggen och katalogerna):

| Skill | Gör |
|---|---|
| `evals-start` | Ingång. Väljer rätt skill utifrån läget. |
| `eval-audit` | Granskar en befintlig eval-pipeline och listar problem efter allvar (t.ex. ingen felanalys, ovaliderade domare). |
| `error-discovery` | Felanalys: bygger en granskningsapp, väljer varierade exempel och grupperar anteckningar till felmoder. (Hette `error-analysis` i gamla repot.) |
| `build-review-interface` | Bygger ett webbgränssnitt för att granska traces och sätta etiketter. |
| `write-code-eval` | Kodbaserade evaluatorer för kända felmoder med objektiva regler. |
| `write-judge-prompt` | LLM-as-judge för subjektiva kriterier (ton, trohet mot källan, relevans, fullständighet). |
| `validate-evaluator` | Kalibrerar domaren mot mänskliga etiketter: datauppdelning, TPR/TNR, biaskorrigering. Körs efter `write-judge-prompt`. |
| `generate-synthetic-data` | Syntetiska indata via dimensioner och tupler. |
| `evaluate-rag` | Utvärdering av hämtning och generering i RAG. |

- **Arbetsordning:** installera, kör `evals-start`. Den skickar dig oftast till `eval-audit` (har du redan evals) eller `error-discovery` (har du traces som ingen har läst). Erfarna kan välja skill direkt.
- **Kod före domare:** använd kodbaserade evals där regeln är objektiv och LLM-domare bara där tolkning krävs.
- **En domare är inte klar förrän den är validerad** mot människors bedömningar.
- Bloggen föreslår en prompt som kör `eval-audit`-kontrollerna i parallella subagenter och sammanställer en rapport.

## Konkret: kommandon, inställningar, exempel

Nya repot (bloggen och skills.sh):

```bash
npx skills add ai-evals-course/evals-skills
# eller fullständig URL:
npx skills add https://github.com/ai-evals-course/evals-skills
```

Gamla repots Claude Code-pluginvariant (README, utfasad men visar mönstret):

```text
/plugin marketplace add hamelsmu/evals-skills
/plugin install evals-skills@hamelsmu-evals-skills
/plugin update evals-skills@hamelsmu-evals-skills
```

Starta om Claude Code; skills syns då som `/evals-skills:<namn>`. Med npx går en enskild skill att installera med `--skill eval-audit`, och `npx skills check` / `npx skills update` håller dem aktuella.

Exempel på start i Claude Code:

```text
Kör evals-start. Vi har en Next.js-route som sammanfattar kundärenden med Claude.
Traces finns i Langfuse/Opik. Inga evals finns än.
```

## Begränsningar

- Skills är "only a starting point" och ska anpassas till egna data.
- Täcker bara vanliga misstag. Produktionsövervakning, CI/CD och dataanalys ingår inte.
- `eval-audit` är inte en komplett lösning (bloggens fotnot).
- Skill-listorna skiljer sig mellan källorna (skills.sh listar 11 skills inklusive `start` och `error-analysis`, SkillsMP 9). Kontrollera i repot.

## Så kan Martin använda det

- **AI-funktioner i adon-crm:** om CRM:et får LLM-funktioner (sammanfattning av kundhistorik, klassning av ärenden) – börja med `error-discovery` på 50–100 riktiga traces innan någon domare skrivs. Spara etiketterna i MongoDB så att de kan återanvändas för `validate-evaluator`.
- **Kodevals i CI:** `write-code-eval` passar för objektiva regler (giltig JSON enligt Zod-schemat, inga personnummer i svaret, rätt språk). Kör dem som vanliga Vitest-tester i PR-pipelinen; LLM-domare kan köras nattligt.
- **Granskningsgränssnitt:** `build-review-interface` kan bygga en enkel Next.js-sida för att märka traces – bra för ett litet team där inte alla öppnar ett observability-verktyg.
- **Kombinera med [Opik](../ai/2026-12-19-opik-llm-observability.md) eller [Logfire](../utveckling/2026-12-20-logfire-frontend-observability.md)** som trace-källa, och med lärdomarna i [AI-benchmarks ljuger](../ai/2026-12-19-ai-benchmarks-ljuger.md): titta på egna data först.
- Installera i användarnivå (`~/.claude/skills`) så finns de i både adon-infotech- och adon-crm-repot utan att blanda ihop projekten.

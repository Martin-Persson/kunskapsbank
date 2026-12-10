---
titel: Ticketsystem som kommunikationsmodell för agenter (LangChain)
datum: 2026-12-10
kalla: https://www.langchain.com/blog/unreasonable-effectiveness-of-ticketing-systems-for-agents
nyhetsbrev: TLDR Dev
taggar: [agenter, human-in-the-loop, arbetsflode, evals, trello]
relevans: medel
---

## Sammanfattning

Harrison Chase (LangChain, 6 dec 2026) menar att det svåraste i agentutveckling är kommunikation, och att ticketsystem, som byggdes för mänskliga organisationer, löser tre svåra agentproblem: specar och evals, tillstånd över lång tid samt asynkron human-in-the-loop. Han delar in användningen i ett rutnät efter vem som skapar ärendet och vem som utför det.

## Nyckelpunkter

| | Människa → agent | Agent → människa | Agent → agent |
|---|---|---|---|
| Kommunicerar | Uppgiftens omfång och när den är "klar" | Blockerare och godkännanden | Uppdelning av arbetet |
| Passar för | Många liknande, verifierbara uppgifter | Proaktiva agenter som behöver godkännande | Långa, autonoma mål |
| Löser | Evals/specar | Asynkron HITL | Långsiktigt tillstånd |
| Exempel | Kundsupport (Decagon) | LangChains GTM-agent | Factorys workstreams |

- Stängda ärenden visar vad som gjordes och av vem. Det ger ett mått på ROI och ett mål att optimera mot.
- Ärenden ger agenten en beständig plats för tillstånd utanför kontextfönstret.
- Exempel på agent → människa: säljarna har en vy med uppgifter som agenten väntar på godkännande för, t.ex. att skicka mejl.
- Livscykeln kan glida: agenten lär sig av en människas första ärenden och tar sedan över, så att flödet går från människa → agent till agent → agent.

## Konkret

- Människa → agent: definiera "klart" i ärendet så att utfallet går att verifiera automatiskt.
- Agent → människa: samla blockerade åtgärder i en kö per person i stället för att avbryta i chatten.
- Agent → agent: låt långkörande agenter skapa egna delärenden för att bryta ned arbetet och följa sina subagenter.

## Begränsningar

- Det är en taxonomi och ett resonemang, inte en mätning. Rekommendationerna är delvis härledda.
- Artikeln kommer från LangChain, som säljer agentplattform (LangSmith).

## Så kan Martin använda det

- **/kort-flödet följer redan mönstret människa → agent med Trello:** kortet är specen. Stärk det genom att kräva acceptanskriterier på kortet, så att Claude kan stämma av "klart" mot dem.
- **Agent → människa:** låt Claude lägga ett kommentar- eller checklistobjekt "Väntar på Martin: …" på kortet när den behöver ett beslut, i stället för att stanna tyst.
- **Agent → agent:** vid större uppgifter kan Claude bryta ned arbetet i checklistor eller länkade kort som subagenter tar. Det ger spårbarhet och överlever kontextbyten.
- Kopplar till Shopifys anslagstavla för agentkoordinering, se [[2026-12-10-shopify-rust-omskrivning-agentflotta]].

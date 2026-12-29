---
titel: Learner-1 – en separat modell som "drömmer" och städar agentens minne
datum: 2026-12-29
kalla: https://supermemory.ai/learner-1/
nyhetsbrev: TLDR AI
taggar: [agentminne, dreaming, minneskonsolidering, supermemory, kontext]
relevans: medel
---

Läst: Supermemorys lanseringssida (22 dec 2026, Prasanna AP och Dhravya Shah). Ungefär sista tredjedelen kom via sammanfattning. Det gäller träningsdetaljer, de publika benchmarkerna i bilagan, produktionssiffror och pris, som är markerade *(sammanfattning)*. Supermemorys API-dokumentation och prissida lästes inte.

## Sammanfattning

Learner-1 är en mindre hjälpmodell från Supermemory som bara gör en sak: den skriver och underhåller minne åt en AI-agent. Huvudmodellen gör uppgiften. Learner-1 tittar efteråt på det nya materialet (en session, en chatt eller ett dokument) och på de minnen som redan finns. Sedan bestämmer den vad som ska läggas till, ändras, slås ihop eller glömmas.

Bakgrunden är *dreaming*, alltså att agenten då och då konsoliderar sina anteckningar. Den slår ihop dubbletter, rättar fel och rensar bort sådant som blivit inaktuellt. OpenAI och Anthropic har båda visat att det förbättrar minnet, men det är dyrt när en stor modell gör jobbet. Supermemory hävdar att 95 % av anteckningar som skrivs under arbetet aldrig läses igen. Deras slutsats: låt inte huvudmodellen skriva anteckningar medan den arbetar, eftersom det tar uppmärksamhet från uppgiften. Lägg i stället minnesarbetet på en billig specialmodell.

## Nyckelpunkter

- **Fem operationer på minnet:**
  - `new` lägger till ett nytt minne.
  - `update` ersätter ett minne men behåller den tidigare versionen.
  - `extend` lägger till ett minne som kopplas till ett befintligt.
  - `derive` slår ihop flera minnen till ett härlett minne. Det är själva konsolideringen.
  - `forget` sätter ett datum då minnet ska tas bort.
- **Billigt resonemang:** ungefär 120 ord plus 50 ord per skrivet minne. Kostnaden växer med antalet minnen, inte med källans längd.
- **Styrning per nivå:** organisationen och varje namespace kan styra vad som ska extraheras.
- **Träning** *(sammanfattning)*: SFT följt av RL (GRPO). Belöningen straffar minnen som inte stöds av källan och bryr sig inte om längd.
- **Intern benchmark:** 262 frågor om tio personer efter fjorton månaders chattar och mejl. Sonnet 5.6 svarar utifrån varje modells anteckningar, och kostnaden räknar in minnesskrivningen.
  - Learner-1: 94,3 % till 0,028 $ per uppgift
  - Opus 5.6: 96,6 % till 0,065 $
  - Sonnet 5.6: 98,5 % till 0,099 $
  - Fördelen är alltså priset, inte träffsäkerheten.
- **Publika benchmarks** *(sammanfattning)*: LongMemEval-S 94,0 % (Mem0 v3: 93,4 %) och LoCoMo 93,0 % (Mem0 v3: 91,6 %).
- **I produktion** *(sammanfattning)*: andelen uppdateringar steg från 6 till 24 %, härledda minnen från 3 till 31 % och minnen med glömdatum från 0,3 till 18 %. Minnet underhålls alltså i stället för att bara växa.
- **Forskning som nämns:** OpenAI:s *Dreaming: Better memory for a more helpful ChatGPT* (juni 2026) och Anthropics *The components of agent memory*. I Anthropics exempel gick dreaming på ett kodkorpus från 13 % till 48 % av bedömningskriterierna när antalet sessioner ökade från 2 till 128. De siffrorna är återgivna av Supermemory och inte kontrollerade.

## Konkret: kommandon, inställningar, exempel

- Learner-1 körs i Supermemory Cloud via console.supermemory.ai. Enligt sammanfattningen är det gratis att börja, med 5 $ i krediter per månad. API och SDK är inte kontrollerade.
- Mönstret går att använda utan Supermemory. Ett minimalt "drömsteg" för en Claude Code-baserad agent:

```text
Efter varje N:e session (eller som schemalagd uppgift):
1. Läs in nya sessionsanteckningar + befintlig minnesfil (t.ex. docs/agent-minne.md).
2. Låt en billig modell (Haiku/Sonnet) returnera en lista operationer:
   new | update (behåll gammal version) | extend | derive (slå ihop) | forget (med datum)
3. Varje operation måste citera källraden den bygger på – annars avvisas den.
4. Skriv tillbaka filen och committa med diff, så att en människa kan granska.
```

## Begränsningar

- Det är Supermemorys egen lanseringstext. Huvudbenchmarken är intern, och där är Opus och Sonnet mer träffsäkra.
- Ingen egen sektion om begränsningar. Det är oklart hur väl modellen hanterar kod, eftersom testet byggde på chattar och mejl.
- Minnet ligger i Supermemorys moln, så det är en tredjepartstjänst för potentiellt känsliga data.

## Så kan Martin använda det

- **Idén passar kunskapsbanken och CLAUDE.md-filerna:** kör en periodisk konsolidering som slår ihop dubbletter, markerar inaktuella regler med datum och tar bort det som inte används. Det hör ihop med Zvis råd att rensa regelfiler inför Opus 5.6 ([Opus 5.6-anteckningen](../claude/2026-12-22-claude-opus-5-6-sonnet-5-6.md)).
- **Använd en billig modell för städjobbet:** låt Haiku eller Sonnet föreslå `derive` och `forget` för `CLAUDE.md` i adon-infotech respektive adon-crm, var för sig, och granska som en vanlig PR.
- **Kräv källhänvisning per minne.** Det är det som gör Learner-1:s belöning strikt och det som skyddar mot påhittade regler.
- **Bygg inte in Supermemory i adon-crm** utan att först ha bedömt var kunddata hamnar.

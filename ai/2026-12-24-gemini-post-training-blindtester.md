---
titel: Hur Google fick Gemini tillbaka – dagliga blindtester och agent-först
datum: 2026-12-24
kalla: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/
nyhetsbrev: TLDR Dev
taggar: [evals, agenter, dogfooding, kodagenter, google]
relevans: medel
---

> Läst: originalet (intervju med Melvin Johnson, VP för Gemini post-training, publicerad 22 dec). Alla siffror är Googles egna och inte oberoende granskade. Plockad från "Värt att kolla senare" i [dagboken 2026-12-23](../dagbok/2026-12-23.md).

## Sammanfattning

Google DeepMind beskriver hur Gemini Neon och Helium kom tillbaka till toppen för kodning och agentarbete. Grunden: de byggde om sin kod- och agentdata, sitt post-training-recept och sina utvärderingspipelines från grunden, satte egna modeller "i den kritiska vägen" och flyttade **över 100 000 ingenjörer** till ett agent-först-arbetssätt. Teamen kör **blindtester varje dag**, och det som går sönder i dag blir morgondagens träningsuppgifter. Snabb iteration skedde på mindre Flash-modeller innan receptet skalades upp.

Det som är användbart utanför Google är *hur de mäter*: inte bara korrekthet, utan två motsatta felmoder – att ge upp för tidigt och att göra mer än man blivit ombedd.

## Nyckelpunkter

- **Mätdimensioner:** avsikt, utförande, interaktion och leverans.
- **Två felmoder som balanseras:** *under-service* (slutar för tidigt) och *overreach* (gör mer än efterfrågat). Neon vs föregångaren: under-service −43 %, overreach −13 %.
- **Agentsäkerhet (Googles interna evals):** Neon 0,09 % felriktade handlingar; genvägar i 2,45 % av koduppgifterna. Helium: färre än 1 av 1 000 körningar med felriktad handling; genvägar 1,2 % (föregångaren 3,2 %).
- **Effektivitet:** Helium når föregångarens toppresultat med över 40 % färre utdatatokens; i interna kodtester 20–30 % lägre kostnad och utvecklare avbryter eller återställer ändringar **40 % mer sällan**.
- **Dogfooding som huvudsignal:** intern användning är den viktigaste återkopplingen.
- **Övervakning:** sandlådor med behörighetsgränser, skydd mot dolda promptinjektioner och automatisk övervakning av handlingar och resonemang. De straffar inte modellen för vad den skriver i sin chain of thought – för att inte lära den dölja saker.
- **Liten modell för iteration, stor för planering:** samma mönster som i flera andra källor denna vecka.

## Konkret: kommandon, inställningar, exempel

En liten version av Googles loop för ett team:

1. **Daglig "blindtest"-lista:** 10–20 riktiga uppgifter ur er backlog (bugfix, liten feature, refaktor). Kör dem med agenten utan att titta på vilken konfiguration (skill/CLAUDE.md-version) som används.
2. **Logga varje misslyckande** som en rad: uppgift, vad som gick fel, kategori (under-service / overreach / fel / genväg).
3. **Gör felet till ett test eller en regel** dagen efter: en eval-uppgift, en CLAUDE.md-rad eller en skill-uppdatering.
4. **Följ upp återställningsgraden:** hur ofta reverterar eller kastar ni agentens ändringar? Det är Googles nyttomått, och det går att räkna från git-historiken.

## Begränsningar

- Inga teamstorlekar, datamängder eller protokoll för blindtesterna beskrivs; mekanismen "fel → träningsuppgift" förklaras inte.
- Allt är självrapporterat av Google.
- Mycket handlar om modellträning, vilket Martin inte gör – nyttan ligger i mätmetoderna.

## Så kan Martin använda det

- **Inför under-service/overreach som kategorier** i er granskning av agent-PR:ar i adon-infotech och adon-crm. Overreach (agenten "städar" filer den inte ombetts röra) är ofta det som gör PR:ar svåra att granska – en CLAUDE.md-regel om minimal diff hjälper.
- **Mät återställningsgrad:** ett enkelt skript som räknar reverterade eller kraftigt omskrivna agent-commits per vecka ger en objektiv signal om CLAUDE.md-ändringar faktiskt hjälper.
- **Daglig felloggning → regler:** passar bra ihop med [Acumen-loopen](../claude/2026-12-24-acumen-optimerade-skills.md) och [evals-skills](../claude/2026-12-20-evals-skills-hamel.md); misslyckandena blir underlaget för nästa skill-version.
- **Förbjud inte "tänkandet":** om ni bygger egna övervakningshooks, granska handlingar och slutrapport – inte ordval i resonemanget.

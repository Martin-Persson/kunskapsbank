---
titel: METR – hur mycket snabbar AI upp Anthropics egen utveckling? (okt 2026)
datum: 2026-12-13
kalla: https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/
nyhetsbrev: TLDR Dev (från "Värt att kolla senare" 2026-12-11/12)
taggar: [ai-forskning, produktivitet, ai-assisterad-utveckling, anthropic, metr, mätning]
relevans: medel
---

## Sammanfattning

Punkten i "Värt att kolla senare" gällde Anthropics artikel *Understanding the acceleration in AI capabilities*. Den sidan gick inte att hämta i den schemalagda körningen (se dagboken). I stället lästes den oberoende utvärdering som artikeln bygger på: METR:s *Independent Assessment of AI R&D Acceleration at Anthropic in October 2026* (Tom Cunningham, Nate Rush, Parker Whitfill, Hjalmar Wijk, publicerad 5 nov 2026, reviderad 6 och 25 nov).

METR satt inne hos Anthropic 12 aug–29 okt 2026 (ca 2,5 heltidspersoner i elva veckor). De hade tillgång till interna benchmarkresultat, data om algoritmisk effektivitet och träningsberäkning, personalstyrka, kodrader och PR:er, kostnad för agentinferens, interna enkäter och ett femtontal intervjuer. Tre frågor: har kapacitetsökningen accelererat, hur stor del beror på AI, och finns flaskhalsar som kan bromsa?

Slutsatsen: Anthropic förbättrar troligen kapaciteten på **väldefinierade uppgifter ungefär dubbelt så snabbt** som under mars 2024–oktober 2025. Ungefär 80 % av den nuvarande accelerationen tillskrivs AI, och då främst **AI-assisterad** utveckling (människor plus verktyg) snarare än helt autonoma bidrag.

## Nyckelpunkter

- **Mått:** AECI, Anthropics variant av Epoch Capabilities Index. Trenderna anpassas styckvis linjärt med brytpunkt i oktober 2025. "Acceleration" = kvoten mellan tillväxttakter.
- **Huvudsiffra:** 1,9x acceleration sedan okt 2025 (95 % KI 1,5–2,8x). Olika analysval ger 1,1x–2,9x. Haiku 5.5-systemkortet angav tidigare 1,7x; skillnaden förklaras främst av nyare, opublicerade modeller.
- **Hela branschen** (alla frontlabb): ca 1,4x.
- **Självrapporterad uppsnabbning** för senaste interna modell: ca 12x (okt 2026), upp från ca 1,2x för Claude 3.7 Sonnet. METR kallar dessa Slack-enkäter "mycket lös evidens".
- **Andel som beror på AI:** "perhaps ≈80%" av accelerationen i oktober 2026, med stor osäkerhet. Beräkningskapacitet (compute) uteslöts som orsak.
- **Flaskhalsar:** inga tydliga flaskhalsar för de kommande 12 månaderna i algoritmer, träningsberäkning, experimentberäkning eller data.
- **Vad som går snabbare enligt intervjuerna:** att implementera och köra experiment (en forskare uppskattade ca 80 % kortare tid från idé till experiment), att avfärda dåliga idéer tidigt, att testa fler idéer parallellt och mindre "barnvaktande" av implementation. En intervjuperson kallade uppsnabbningen av mjukvaruutveckling "extremt betydande".
- **Vad som inte är tydligt:** två intervjupersoner tillskrev vinsterna mer till nyrekryteringar än till AI, och en uppskattade AI:s andel till 15–20 %. Helt autonoma bidrag till de viktigaste träningsstegen hade inte synts än.

## Konkret: kommandon, inställningar, exempel

Ingen kod, men en användbar mätmodell för egna team:

| METR mäter | Motsvarighet i ett vanligt utvecklingsteam |
|---|---|
| Tillväxttakt före/efter brytpunkt | Ledtid idé → mergad PR före/efter att Claude Code infördes |
| Självrapporterad uppsnabbning | Enkät "hur mycket snabbare känns det?" (lös evidens) |
| Kodrader, PR:er, agentkostnad | Antal PR:er, granskningstid, tokenkostnad per PR |
| Intervjuer kodade ja/lutar ja/gränsfall/nej | Retro-frågor: "vilka uppgifter blev faktiskt snabbare?" |

Poängen är att jämföra **mätt** takt med **upplevd** takt: 12x upplevt mot ca 2x mätt.

## Begränsningar

- Anthropic hade rätt att stryka material och strök en majoritet av den evidens METR själva tyckte var mest informativ. METR kunde inte prova icke-publika modeller.
- Anthropic avbröt den del som skulle verifiera fördelningen av compute mellan kapacitet och säkerhet.
- Accelerationen kan gälla främst väldefinierade, verifierbara uppgifter. Basnivån för Anthropic kan ha varit ovanligt låg, vilket blåser upp kvoten.
- Benchmarks börjar mättas (över 50 % på alla 15).
- METR använde Claude för datainsamling och analys och redovisar själva en intressekonflikt.
- Anthropics egen artikel lästes inte; delar av METR-sidan lästes som sammanfattning, inte ordagrant.

## Så kan Martin använda det

- **Skilj mellan känsla och mätning.** Gapet mellan 12x självrapporterat och ca 2x mätt är ett bra argument för att faktiskt mäta effekten av Claude Code i teamet: ledtid per PR, antal granskningsrundor och andel PR:er som går rakt igenom CI, före och efter.
- **Lägg AI-tiden där den gör mest nytta:** väldefinierade uppgifter med tydlig verifiering (tester, typer, CI). Det är där accelerationen syns. I adon-crm och adon-infotech betyder det: skriv acceptanskriterier och tester först, låt agenten implementera, och låt CI avgöra.
- **Fler parallella försök:** samma mönster som forskarna beskriver – kör flera agentförsök (t.ex. i separata worktrees) och släng de sämsta, i stället för att finslipa ett enda.
- **Var skeptisk till egna siffror:** om teamet säger "dubbelt så snabbt", fråga vad som mättes.
- Läs Anthropics egen artikel när den går att hämta (länken står i dagboken).

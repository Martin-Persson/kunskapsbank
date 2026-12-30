---
titel: Pass@k och best-of-k – flera billiga försök kan slå en dyr modell, om du kan välja rätt svar
datum: 2026-12-30
kalla: https://lukasschwab.me/blog/gen/pass-at-k
nyhetsbrev: TLDR AI
taggar: [pass-at-k, best-of-k, benchmarks, kostnad, verifierare, parallella-agenter, terminal-bench]
relevans: medel
---

Läst: Lukas Schwabs *Can you take Pass@k to the Cost-Intelligence Frontier?* (29 dec 2026), hela texten. Data från Terminal-Bench 4.1 per 17 dec 2026.

## Sammanfattning

De flesta benchmarkar rapporterar **pass@1**, alltså hur ofta modellen klarar en uppgift på första försöket. Men med kodagenter kan man köra samma uppgift flera gånger parallellt och välja det bästa resultatet. Då är **pass@k** intressantare: sannolikheten att *minst ett* av k försök lyckas.

Schwab visar med Terminal-Bench-data att billigare modeller som körs flera gånger kan slå de dyraste modellerna på både pris och träffsäkerhet. Modellerna kompletterar dessutom varandra. Den verkliga gränsen för vad man får per krona består därför av **kombinationer av modeller**, inte av en enskild modell.

Det stora förbehållet är att pass@k förutsätter att man *vet* vilket försök som lyckades. Utan ett bra sätt att välja vinnare krymper vinsten snabbt.

## Nyckelpunkter

- **Formel.** Med n körda försök varav c lyckades skattas pass@k som 1 − C(n−c, k)/C(n, k), med medelvärde över uppgifterna. Samma n körningar ger pass@k för alla k ≤ n.
- **Siffror från Terminal-Bench 4.1** (66 uppgifter, 5 försök per uppgift):
  - GPT-6.3 Astra (max): pass@1 68,2 % för cirka 5 dollar per uppgift.
  - Kimi K3.1 Pro: pass@1 59,7 % för cirka 3,3 dollar, men pass@5 84,8 %, högst av alla.
  - Astra misslyckas helt på 17 uppgifter. Kimi löser alla utom tio minst en gång. Bara sex uppgifter förblev olösta för båda.
  - DeepSeek V4.1 Flash körd två gånger slår en större modell på både pris och träffsäkerhet.
- **Att välja vinnaren är det svåra.** Alternativ: facit (tester), agenter som granskar varandra, majoritetsröstning eller en verifierare. I en studie från Mercor fångade urval via utvecklingspoäng ungefär **55 %** av vinsten jämfört med ett perfekt facit.
- **Granskning är det som saknas.** Schwab kallar granskning av k lösningar *"an underserved product problem in agent harnesses"*.
- **Variation genom olika modeller, inte temperatur.** Allt fler API:er tar bort temperaturreglaget. Variationen bör komma från att använda olika modeller.
- **Snabb infrastruktur avgör hur många agenter du kan köra.** Byggcache, snabb linter och snabb runtime gör att fler parallella agenter ryms på en maskin.

## Konkret: kommandon, inställningar, exempel

**Best-of-k för ett kort med tydliga tester:**

```text
1. Skapa k git worktrees från samma commit (t.ex. k = 3).
2. Kör samma uppgift i varje worktree, gärna med olika modeller
   (t.ex. Opus + Sonnet + en billigare modell).
3. Kör samma tester och lint i alla tre. Släng de som failar.
4. Bland de som klarar sig: låt en separat granskningsagent jämföra diffarna
   (minsta diff, följer kodbasens mönster, inga onödiga beroenden).
5. En människa granskar bara vinnaren.
```

**När det lönar sig:** när det finns ett pålitligt facit, till exempel tester, typkontroll eller ett reproducerbart felfall. Utan facit blir resultatet nästan som pass@1, men till k gånger kostnaden.

## Begränsningar

- Bara fem försök per modell. Skattningen blir bättre när antalet körningar är mycket större än k.
- Terminal-Bench ifrågasätts. Flera källor som Schwab hänvisar till menar att Kimi K3.1 Pro är överanpassad till benchmarken.
- Leaderboarden innehöll fel, till exempel en för låg kostnad för DeepSeek. Schwab har rättat sina data.
- Pass@k passar uppgifter med ett tydligt rätt svar. För chatt och öppna designfrågor fungerar det dåligt.

## Så kan Martin använda det

- **Svåra buggar i adon-crm:** när ett fel går att reproducera i ett test, låt två eller tre agenter försöka parallellt i egna worktrees och behåll den som får testet grönt med minst diff. Kopplas till [Senior SWE-bench](2026-12-30-senior-swe-bench.md), där "fel grundorsak" är det vanligaste felet. Flera oberoende försök ökar chansen att någon hittar rätt orsak.
- **Satsa först på "facit".** Best-of-k fungerar bara med bra tester. I adon-infotech betyder det: integrationstester mot MongoDB och tester för API-routes i Next.js, innan man börjar köra parallella agenter.
- **Granskningsagent som väljer.** En subagent som jämför flera diffar och motiverar sitt val är en bra kandidat för en skill.
- **Snabba upp CI lokalt.** Kortare tid för lint, typkontroll och tester gör att fler agentförsök ryms i samma tid.

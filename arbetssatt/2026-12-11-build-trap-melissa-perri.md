---
titel: Ta sig ur "build trap" – Melissa Perri om produkt, ingenjörer och AI
datum: 2026-12-11
kalla: https://refactoring.fm/p/how-to-escape-the-build-trap-with
nyhetsbrev: Refactoring
taggar: [arbetssatt, produkt, outcomes, ai-assisterat, team, claude-code]
relevans: medel
---

## Sammanfattning

Refactoring Podcast avsnitt 78 (Luca Rossi, 11 dec 2026) med Melissa Perri, författare till *Escaping the Build Trap* och *Product Operations*. Anteckningen bygger på Lucas betalsammanfattning i mejlet. Kärnbudskapet: AI har gjort det snabbt att bygga, så nu är **beslutsfattandet** flaskhalsen. Organisationer som inte kan bestämma vad som är viktigt lika snabbt som ingenjörerna bygger kommer att bygga slumpmässiga saker.

## Nyckelpunkter

1. **Build trap = mål formulerade som saker att leverera.** Perri frågar vad som händer med retention, kunder eller intäkter efter leverans. AI förstärker mest problem som redan fanns – Randy Shoups team på eBay levererade tio gånger snabbare utan att påverka resultatet.
2. **Ingenjörer som partner, inte ärendehanterare.** Varningstecknet är en produktchef som inte hinner med research eftersom dagarna går åt till att skriva tickets, så att ingenjörer plockar ärenden utan kontext. Lösning: ta med ingenjörer på en del användarintervjuer och dela veckovisa klipp från kundsamtal.
3. **AI-personas ersätter inte kunder.** AI tar dig snabbare till en hypotes, men luckorna fylls bara av riktiga kundsamtal.
4. **Spec-driven development kan bli vattenfall.** En 40-sidors spec (skriven av människa eller Claude) läser ingen. Luca: det avgörs av batchstorleken – små specs och snabba iterationer är inte vattenfall.
5. **"Spara 200 miljoner med AI" är ett utfall, inte en strategi.** Strategin börjar i var AI ger hävstång.
6. **Autonoma team kräver ett strategiramverk:** riktning, tydliga utfall och gränser, med frihet att experimentera inom dem. Produktoperativmodellen: strategi, organisationsdesign och produktoperations (data, research, kadenser).
7. **Claude Code i praktiken:** Product Institute byggde om hela sin webbplats med ett litet team. Mest tid gick till grundarbete – instruktioner för innehåll, eget designsystem och komponenter. Vissa uppgifter gick från en månad till två dagar, men bara för att teamet hade omdöme att bedöma resultatet.
8. **Juniorer behövs fortfarande** för att framtida seniorer ska finnas, men ett team med bara juniorer kan inte avgöra om AI-resultatet är korrekt.

## Konkret: kommandon, inställningar, exempel

- Byt formulering i backloggen: från "Bygg X" till "Öka/minska Y genom X" och följ upp Y efter leverans.
- Dela ett kort kundklipp eller citat per vecka i teamkanalen.
- Håll specs små: en sida per kort, iterera.

## Begränsningar

- Bygger på en sammanfattning av ett 90 minuter långt samtal; poddavsnittet är inte genomlyssnat.
- Mest relevant för produkt- och ledarskapsfrågor, mindre för daglig kodning.

## Så kan Martin använda det

- **/kort-flödet:** lägg till ett fält "Förväntat utfall" i Trello-korten för adon-infotech och adon-crm, och be Claude i granskningssteget kontrollera att ändringen faktiskt stödjer utfallet – inte bara att koden fungerar.
- **Specs i Claude Code:** håll planerna korta och per kort (en sida), så att de faktiskt läses och granskas i PR:en.
- **Grundarbetet först:** Perris erfarenhet bekräftar att CLAUDE.md, designsystem och komponentregler är det som gör AI-flödet snabbt – lägg tid där innan stora funktioner.
- **Kundkontakt:** när adon-crm-användare rapporterar problem, läs originalbeskrivningen själv i stället för bara en sammanfattning.

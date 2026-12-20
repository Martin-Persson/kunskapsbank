---
titel: Unhobbling agent harnesses – 9 antimönster som håller tillbaka Claude
datum: 2026-12-10
kalla: https://claude.dev/blog/unhobbling-agent-harnesses/
nyhetsbrev: TLDR AI
taggar: [claude-code, claude-md, harness, subagenter, prompter, skills]
relevans: hög
---

## Sammanfattning

Lance Martin (claude.dev, 8 dec 2026) menar att struktur i agent-harnesses (detaljerade prompter, fasta arbetsflöden, snäva gränser) ofta lades till för att lappa svagheter hos äldre modeller. När modellerna blir bättre kan samma struktur öka kostnaden utan att höja kvaliteten. Ibland gör den till och med resultatet sämre. Strukturen bör därför granskas och skalas bort där den inte längre gör nytta.

Siffrorna kommer från ett leksaksbenchmark (en "support desk" med planterade antimönster). Författaren kallar dem själv illustrativa. Ett exempel från verkligheten: Claude Code tog bort över 80 % av sin systemprompt inför Opus 5 och Fable 5 utan mätbar förlust på kodevals.

## Nyckelpunkter – de 9 antimönstren

**A. Lappar för brister som Claude inte längre har**

1. **Verifieringsritualer.** "Dubbelkolla ditt arbete" fick agenten att göra om uppslag och höjde kostnaden ~23 % utan att noggrannheten ökade. *Åtgärd:* kontrollera det färdiga resultatet mot tydliga klarkriterier, skicka tillbaka specifika fel och begränsa antalet omförsök.
2. **Överflödiga granskningssteg.** En granskare på varje verktygsanrop gav ~89 % högre kostnad och ingen vinst. *Åtgärd:* gör en enda kontroll när uppgiften är klar, t.ex. med `/goal` i Claude Code.
3. **Tankestöttor.** Tvingade `<brainstorm>`-taggar eller instruktioner att "tänka högt" behövs inte sedan interleaved thinking kom.

**B. Att tala om för Claude hur problem ska lösas**

4. **Fasta processinstruktioner** (stegordning, sprintar, förbestämda regler). *Åtgärd:* ge mål, skäl och klarkriterier. Föreskriv steg bara när ordning eller fullständighet verkligen spelar roll. Exempel: regeln "undvik kommentarer" ersattes med "matcha omgivande kods kommentarstäthet, namngivning och idiom".
5. **Smala verktyg.** Enkla specialverktyg sätter ett tak för vad agenten kan göra. I ett projekt med 1 000 agenter ersattes ett meddelandeverktyg med en delad SQL-databas, och teamet blev klart snabbare med en tredjedel av output-tokens. *Åtgärd:* ge generella verktyg med enkla gränssnitt (shell, SQL). Behåll smala verktyg bara när de upprätthåller en gräns.
6. **Felkalibrerade subagenter.** Påtvingad delegering till specialistroller gav ~55 % högre kostnad, eftersom specialisten gjorde om uppslag. *Åtgärd:* beskriv när delegering lönar sig, men tvinga den inte. Dela upp arbetet efter vilken kontext delarna behöver, inte efter ett organisationsschema.

**C. Dolda eller förvrängda resurssignaler**

7. **För små tokenbudgetar.** En budget på 6 000 tokens som visades som nedräkning fick Claude att skriva överlämningsanteckningar som ingen läste. Andelen lösta ärenden sent i passet föll till 41 %, jämfört med 100 % vid 40 000 tokens. *Åtgärd:* visa de verkliga gränserna och använd hårda gränser bara som sista skydd.
8. **Ingen tidsuppfattning.** Utan klocka för förfluten tid felbedömer Claude om den hinner klart före en timeout. *Åtgärd:* visa den verkliga tidsbudgeten.
9. **Boosters** (IMPORTANT, MUST, CRITICAL, "var extra noga"). De gav onödiga extrasteg och ~11 % högre kostnad. *Åtgärd:* använd effort-parametern i stället.

Efter att alla antimönster togs bort sjönk kostnaden per ärende med ~23 %, och noggrannheten gick från 99,1 % till 99,9 %.

## Konkret: kommandon, inställningar, exempel

- Kör `/doctor prompt-audit` i Claude Code mot CLAUDE.md och skills. För egna harnesses finns `/claude-api prompt-audit`.
- Gör en eval före och efter varje förändring och jämför både poäng och kostnad.
- För varje regel som behålls: skriv **när** den gäller och **varför**.
- För obevakade körningar: ge Claude ett sätt att rapportera saknade filer, trasiga credentials och tysta verktygsfel.

## Begränsningar

- Siffrorna kommer från ett enda leksaksbenchmark. Artikeln säger själv att råden "kanske inte gäller alla harnesses".
- Artikelns avsnittslista har nio punkter, men en figur talar om "åtta" planterade mönster.
- Smala verktyg och hårda gränser som skyddar säkerhet och data ska vara kvar.

## Så kan Martin använda det

- **Granska CLAUDE.md i adon-infotech och adon-crm:** stryk "IMPORTANT/MUST", stryk "dubbelkolla alltid" och ersätt steglistor med mål + klarkriterier + skäl. Lägg till "gäller när …, eftersom …" på varje kvarvarande regel. Kör `/doctor prompt-audit`.
- **Se över /kort-flödet och skills:** tvingar flödet fram en granskningsagent efter varje steg? Byt i så fall till en enda slutkontroll mot kortets acceptanskriterier.
- **Subagenter:** beskriv när det lönar sig att delegera (t.ex. bred kodsökning) i stället för att alltid delegera.
- **Schemalagda uppgifter**, som just den här insamlaren: visa verklig tids- och tokenbudget och låt Claude rapportera blockerare i stället för att tyst misslyckas.

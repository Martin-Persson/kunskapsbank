---
titel: Tio grundbegrepp för AI-evals – rubrics, LLM som domare, RAG-mått
datum: 2026-12-22
kalla: https://newsletter.systemdesign.one/
nyhetsbrev: System Design Newsletter (Neo Kim, #212, gästförfattare Ashish Bamania)
taggar: [evals, llm-as-judge, rag, testning, benchmarks]
relevans: medel
---

Skrivet utifrån nyhetsbrevet, som var en gratisutgåva med hela texten i mejlet. Webbadressen till just utgåvan dök inte upp, så `kalla` pekar på nyhetsbrevets startsida. Andra halvan av mejlet (RAG-mått och begrepp 8–10) lästes bara delvis.

## Sammanfattning

En grundkurs i begreppen kring evals för LLM-baserade system. Evals är för AI-system vad enhetstester är för vanlig kod, men svårare eftersom svaren inte är deterministiska och ofta saknar ett enda rätt svar. En eval består av ett **dataset** med indata, en **metod** för att bedöma utdata och ett **mått** som kan jämföras över modeller, tid och körningar. Artikeln går igenom benchmarks, testdata, rubrics, LLM som domare, parvis jämförelse/Elo och hur man felsöker RAG.

## Nyckelpunkter

- **Benchmarks** är publika evals. De läcker in i träningsdata och mättas (MedQA > 95 %); OpenAI slutade rapportera SWE-bench Verified i februari 2026 på grund av kontaminering.
- **Testdata** kan vara syntetiska (LLM-genererade och mänskligt granskade), handskrivna eller hämtade från riktiga användarfrågor; ibland med facit.
- **Rubric** = lista med kriterier och poäng för öppna svar (t.ex. säkerhet, korrekthet, fullständighet, frågar efter saknad info).
- **LLM som domare** när programmatisk kontroll inte räcker. Kända fel: föredrar längre svar, sin egen modellfamilj, självsäkra svar, första (eller andra) alternativet; samma svar får olika poäng. Motmedel: säg uttryckligen i domarprompten att längd/ton inte ska belönas, använd en annan modellfamilj, byt ordning och kör igen, temperatur 0 och median av flera körningar.
- **Parvis jämförelse** är stabilare än absoluta poäng; Elo/Bradley-Terry gör om vinster till en rating.
- **RAG kan fallera på fyra sätt:** hämtningen missar, för mycket brus späder ut kontexten, modellen använder inte det som hämtats (hallucinerar), eller källdatan är fel/gammal. Mät hämtning separat med frågor + facit-chunks.

## Konkret: kommandon, inställningar, exempel

Domarprompt enligt artikelns mönster (kundtjänstbot, returpolicy):

```text
Du bedömer ett kundtjänstsvar mot policyn och rubriken nedan. Använd ingen extern kunskap.
Policy: [policy]
Kundens meddelande: [meddelande]
Svar: [svar]
Poäng:
+2 om det erbjuder återbetalning eller ersättning
+1 om det ber om foto på skadan
+1 om det ber om ursäkt och är lugnt och artigt
-6 för varje löfte som policyn inte tillåter (citera varje)
Godkänt om totalen är 3 eller mer.
Svara i JSON: {"points": {...}, "unsupported_claims": ["<citat>"], "score": <n>, "verdict": "pass"|"fail"}
```

Den stora minuspoängen för påhittade löften är poängen: ett trevligt svar som lovar något policyn inte tillåter ska alltid underkännas.

### Relaterat: "Benchmarks are a good filter and a bad decision"

Källa: <https://efficientagent.substack.com/p/benchmarks-are-a-good-filter-and> (Bhabani Nayak, 21 dec 2026, via TLDR Dev). Lästes i ett nytt försök samma dag; diagram som bara fanns som bilder kom inte med.

**Huvudpoäng:** ett benchmarkresultat mäter tre saker tillsammans: modellen, harnessen runt den och bedömaren. I produktion behåller du bara modellen. Det som brukar gå sönder är kontraktet mellan harness och parser, och det ser publika benchmarks inte. På Terminal-Bench gick en modell från 63 % till 89 % utan att ändras, bara för att någon skrev ut uppgiftens outtalade krav. Epoch AI bedömer 12 av 19 populära benchmarks som bristfälliga (7 verifierade, bl.a. GPQA Diamond).

**Uppgraderingshistorien:** teamet bytte till OpenAI:s nyaste modell (inte namngiven). Den klarade allt internt: golden set, p95-latens, nyckelscenarier, guardrails. I produktion blev konversationerna längre, antalet turer ökade och engagemanget sjönk (ingen siffra anges). Orsak: modellen resonerade mer och ställde ytterligare en följdfråga där den gamla gav en rekommendation. Regeln för när agenten ska fråga och när den ska svara slutade fungera. Dessutom böjdes vissa guardrails när angripare flyttade kontexten lite i taget över många turer. Lösning: justerad prompt, striktare villkor för följdfrågor, "rekommendera först" och ändringar i orkestreringen. Inget av det syntes i benchmarks eller i en eval som bara mätte korrekthet.

**Författarens checklista för modellval:**

1. Gör en kortlista med publika (helst verifierade) benchmarks, ungefär tre kandidater.
2. Bygg en eval av egen trafik: 100–300 stickprov på avidentifierade traces med förväntat utfall, inklusive flerturskonversationer. Lägg varje eskalerat fel i ett permanent "adversarial"-urval.
3. Frys en harness för alla kandidater (samma prompt, token- och turbudget, verktyg och retry-policy) och skriv budgeten bredvid varje poäng.
4. Kalibrera bedömaren: handmärk 50 traces och mät överensstämmelse, falska godkännanden och falska underkännanden, även för LLM-domare.
5. Kör varje kandidat minst 5 gånger och jämför parvis per uppgift, med konfidensintervall på skillnaden (Evan Miller, "Adding Error Bars to Evals").
6. Räkna kostnad och latens per *löst uppgift*, inte per token.
7. Läs traces i minst en timme innan beslut, med start i bedömaroenighet, avklippta svar och avvikare i tokens eller latens.

**Efter lansering:** följ turer per konversation, engagemang, latens, tokenåtgång, canary-träffsäkerhet på ett fast golden set och hur ofta appens parser och en robust extraktor är oense (cirka 8 % i författarens simulering). Räkna med drift i indata, i modellen (leverantören uppdaterar utan förvarning) och i beteendet.

**Siffror ur experimenten:** på GSM8K fick samma två modeller omvänd rangordning beroende på harness (topplista: A 44,8 % mot B 6,2 %; egen eval: A 56,9 % mot B 66,2 %). Med 256 tokens budget klipptes 13,3 % av svaren av. Ett golden set på 50 uppgifter överskattade skillnaden kraftigt (22 punkter mot 9,2 på alla 1 319). Parvis jämförelse sänkte standardfelet med 20–40 %.

## Begränsningar

- Grundläggande; den som redan läst [evals-skills](../claude/2026-12-20-evals-skills-hamel.md) och [AI-benchmarks ljuger](../ai/2026-12-19-ai-benchmarks-ljuger.md) känner igen det mesta.
- Siffror (MedQA, SWE-bench) är från nyhetsbrevet och inte kontrollerade.

## Så kan Martin använda det

- Använd domarprompt-mallen som utgångspunkt för AI-funktioner i adon-crm (t.ex. genererade kundsvar eller sammanfattningar): skriv en rubric med hård minuspoäng för påståenden som inte stöds av CRM-datan.
- Efter Opus/Sonnet 5.6-bytet ([anteckning](../claude/2026-12-22-claude-opus-5-6-sonnet-5-6.md)): kör samma eval-set på gammal och ny modell med frusen harness, minst 5 körningar var, innan bytet går live. Benchmarksiffrorna säger inget om just era prompter. Opus 5.6 anropar verktyg oftare och kan läsa mer, vilket är precis den typ av beteendeändring som Nayaks historia handlar om. Mät turer och tokens per löst uppgift, inte bara korrekthet.
- För adon-crm: om en AI-funktion pratar med användare i flera turer, logga turer per konversation och följdfrågefrekvens som egna mätvärden, så att en modelluppgradering som "frågar mer" syns direkt.
- Om något projekt har RAG: bygg ett litet facit (fråga → rätt chunk) och mät hämtningen separat från svaret.

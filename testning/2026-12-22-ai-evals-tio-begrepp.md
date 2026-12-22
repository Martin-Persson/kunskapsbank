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

TLDR Dev (22 dec) länkade en artikel på efficientagent.substack.com som inte gick att hitta via sökning. Enligt nyhetsbrevet: ett benchmarkresultat mäter modell + harness + bedömare tillsammans, medan produktion använder modellen med din egen setup. Författaren beskriver en uppgradering som klarade alla interna evals men sänkte engagemanget, eftersom den nya modellen ställde fler följdfrågor. Råd: använd topplistor för att korta listan, testa sedan på egen trafik. (`kalla_last: nej` för den delen.)

## Begränsningar

- Grundläggande; den som redan läst [evals-skills](../claude/2026-12-20-evals-skills-hamel.md) och [AI-benchmarks ljuger](../ai/2026-12-19-ai-benchmarks-ljuger.md) känner igen det mesta.
- Siffror (MedQA, SWE-bench) är från nyhetsbrevet och inte kontrollerade.

## Så kan Martin använda det

- Använd domarprompt-mallen som utgångspunkt för AI-funktioner i adon-crm (t.ex. genererade kundsvar eller sammanfattningar): skriv en rubric med hård minuspoäng för påståenden som inte stöds av CRM-datan.
- Efter Opus/Sonnet 5.6-bytet ([anteckning](../claude/2026-12-22-claude-opus-5-6-sonnet-5-6.md)): kör samma lilla eval-set på gammal och ny modell innan bytet går live – benchmark-siffrorna säger inget om just era prompter. Håll koll på beteendeskillnader som "fler följdfrågor".
- Om något projekt har RAG: bygg ett litet facit (fråga → rätt chunk) och mät hämtningen separat från svaret.

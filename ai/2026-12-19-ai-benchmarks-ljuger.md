---
titel: Lies, Damned Lies, and AI Benchmarks – läs tracesen innan du litar på siffran
datum: 2026-12-19
kalla: https://hamel.dev/blog/posts/benchmarks/
nyhetsbrev: TLDR AI (17 dec, från "Värt att kolla senare")
taggar: [evals, benchmarks, llm-as-judge, felanalys, modellval]
relevans: hög
---

Artikeln (Hamel Husain och Antaripa Saha, publicerad 2026-12-17) lästes. Ungefär första halvan lästes ordagrant; fotnoterna och slutet kom via sammanfattning. Siffror som bara stod i den delen är markerade "(sammanfattning)".

## Sammanfattning

Författarna har gått igenom traces från flera populära benchmarks med egna, enkla trace-viewers. I nästan alla hittade de allvarliga fel inom några minuter till en timme: graders som underkänner korrekt arbete, fel facit, omöjliga uppgifter, harness-buggar och medelvärden som döljer enorm varians. Benchmarks byggs dessutom allt oftare av en kommersiell "industrial-benchmark complex", där data, graders och miljöer ofta är AI-genererade och sällan granskade. Slutsatsen: publika benchmarks duger för att välja vilka modeller man ska prova, men aldrig som beslutsunderlag. Där behövs egna evals på den egna produktens data.

## Nyckelpunkter

- **Grader-fel:** I DeepSWE underkändes en rimlig varningstext för att ordet "invalid" saknades, vilket prompten aldrig krävde. En grader skrev över agentens testfil, så resultatet blev 0 trots att alla 52 dolda tester gick igenom.
- **Omöjliga uppgifter belönar "FAIL":** I OSWorld ska agenten läsa batterinivån på en VM utan batteri. Den modell som svarade DONE fick 0, den som svarade FAIL fick 1. Agenter har också läst benchmarkens GitHub-repo och laddat ner facit.
- **Dubbletter i facit:** I RTEB har 1 856 av 1 998 dokument en exakt dubblett där bara den ena kopian ger poäng. Efter sammanslagning steg en modells poäng från 0,678 till 0,855.
- **Formatkrångel:** OfficeQA Pro underkänner "543,000,000" mot "543 million" och "2010 to 2014" mot "2010-2014", men godkänner vissa felaktiga svar.
- **Medelvärdet döljer variansen:** En modell fick 0, 1,0 och 0,034 på samma uppgift, med medelvärdet 0,345. Att köra LiveMCPBench 23 gånger med samma agent gav mellan 58 % och 77 % (Eugene Yan).
- **Epoch AI** har granskat 19 benchmarks och klassat 12 som "Flawed", bland andra SWE-bench Verified, SWE-Bench Pro, Terminal-Bench 4 och OSWorld. GPQA Diamond och SimpleQA Verified klassas som "Verified".
- **Harness betyder lika mycket som modellen:** Bara ett byte av harness tog en modell från 34 % till 68 % på SWE-bench Verified Mini (sammanfattning). METR bedömer att ungefär hälften av de testgodkända SWE-bench Verified-PR:erna skulle avvisas av maintainers (sammanfattning).
- Citat: "if you take benchmarks at face value, they will lie to you."

## Konkret: kommandon, inställningar, exempel

Författarnas metod för att granska en benchmark (eller sina egna evals):

1. **Läs traces först.** En timme och ett fåtal traces räcker för att hitta de flesta allvarliga fel.
2. **Bygg en enkel trace-viewer per benchmark/eval**, en sida som visar prompt, agentens steg, slutsvar och graderns motivering bredvid varandra. De har publicerat `evals-skills` (github.com/ai-evals-course/evals-skills, inte läst) för att låta en agent bygga sådana.
3. **Prioritera vad du läser:**
   - Om över ca 75 % är godkänt: läs misslyckandena först.
   - Uppgifter med stor varians mellan körningar.
   - Uppgifter där modellerna skiljer sig mycket (kontrollera att scaffold, prompt och budget är lika).
   - Avvikande antal turer, latens eller verktygsanrop.
   - Körningar som slog i tids- eller kostnadstaket (timeouts redovisas ofta felaktigt).
   - Graders som kontrollerar regler som inte står i prompten.
   - Spår av reward hacking: webbuppslag, läckta facit, läsning av benchmarkens repo.
4. **Testa gradern** mot rimliga men felformaterade rätta svar och mot rimliga fel svar.
5. **Rapportera varians, budgetar och ej genomförda körningar**, inte bara medelvärdet.
6. **Bygg egna produkt-evals**, som författarna kallar "the highest ROI activity in AI".

## Begränsningar

- Författarna säljer en evals-kurs, så de har ett eget intresse i budskapet. Exemplen är ändå konkreta och går att kontrollera.
- Flera siffror kommer från andras granskningar (Epoch, Eugene Yan, METR) som inte lästes här.
- Modellnamnen i exemplen (Fable 5, Muse Spark, Gemini 4 Argon m.fl.) är ögonblicksbilder. Det som håller är metoden.

## Så kan Martin använda det

- **Vid modellval för agenter i adon-infotech eller adon-crm:** lita inte på topplistor. Plocka 20–30 riktiga uppgifter ur Trello-korten/PR-historiken, kör två modeller genom samma Claude Code-uppsättning och läs tracesen. Det är ett eget mini-benchmark som säger mer än SWE-bench.
- **LLM-as-judge i egna flöden** (t.ex. AI-funktioner i adon-crm): testa domaren mot korrekta svar i ett annat format, t.ex. "543 miljoner" mot "543 000 000" och datum i olika format. Normalisera innan jämförelse eller låt domaren få explicita regler.
- **Trace-viewer som Next.js-sida:** en enkel `/evals/[run]`-sida som läser körningar från en MongoDB-collection (`evalRuns` med prompt, steg, output, poäng och graderns motivering) är snabb att bygga och gör det lätt att läsa misslyckanden. Komplettera gärna med [Opik](2026-12-19-opik-llm-observability.md) om man inte vill bygga själv.
- **I CI:** kör eval-sviten flera gånger och redovisa spridningen (min/median/max) i PR-kommentaren i stället för en enda procentsiffra.
- Möjlig CLAUDE.md-regel för eval-arbete: "Rapportera aldrig bara ett medelvärde. Visa varians, antal timeouts och minst tre lästa misslyckanden."

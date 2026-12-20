---
titel: AI undergräver forskningen om problemlösning – att hitta rätt problem är svårare än att lösa det (fast.ai, Rachel Thomas)
datum: 2026-12-20
kalla: https://www.fast.ai/posts/2026-12-09-problem-finding/
nyhetsbrev: TLDR 17 dec (från "Värt att kolla senare" i dagboken 2026-12-17)
taggar: [problemformulering, samarbete-med-ai, agenter, kravarbete, solveit]
relevans: medel
---

Originalet lästes vid ett nytt försök på Martins begäran samma kväll (första körningen byggde på andrahandskällor från Crystal Method och Zeli). Originalets rubrik är "AI Undermines Decades of Research on Effective Problem Solving". Del 2 i serien och SolveIts lanseringsinlägg är inte lästa.

## Sammanfattning

Rachel Thomas (fast.ai, 9 dec 2026) bygger texten på sin inbjudna keynote på NeurIPS Education Track 2026. Huvudtesen: **det svåraste med de flesta problem är att hitta och formulera rätt problem, inte att lösa det.** Dagens modeller är byggda för att ta ett väldefinierat problem med tydliga ramar och leverera en lösning. Det går emot decennier av forskning inom konst, molekylärbiologi och industridesign, som visar att problem och lösning utvecklas tillsammans. AI-branschen satsar nästan bara på *automation* (delegera väldefinierade uppgifter) och för lite på *samarbete* (arbetspass där målet ändras under vägen). Thomas betonar att riktningen är ett val och inte given.

Texten är del 1 av 2. Del 2 handlar om forskning om mänsklig lycka: <https://www.fast.ai/posts/2026-12-15-ai-miserable/>.

## Nyckelpunkter

- **Konststudien (Getzels & Csikszentmihalyi, 1960-tal, School of the Art Institute of Chicago):** studenter fick en timme att teckna utifrån 27 föremål. Hälften valde snabbt och började. Den andra hälften utforskade länge – bytte föremål och material, suddade och började om, vissa i upp till 50 minuter. Konstkritiker bedömde "problemfinnarna" som mer originella och estetiskt starka. Fem år efter examen hade de mer framgångsrika karriärer, medan de som skyndade sig oftast hade lämnat konsten.
- **Molekylärbiologi:** deltagare fick lära sig hur aktivatorgener fungerar och fick sedan ett fall där enzymproduktionen aldrig stannade. De som frågade "vilken gen är aktivatorn?" körde fast. De som frågade vad som förklarar avvikelsen hittade den verkliga mekanismen: hämning. Skillnaden är att söka belägg för en känd hypotes kontra att hitta hypotesen.
- **Industridesign:** problemrum och lösningsrum samevolverar (Maher & Poon, 1994). En studie där professionella designers gjorde om papperskorgar för ett holländskt tåg visade samma fram-och-tillbaka.
- **Modeller kan "optimera säkert i ett delrum"** som missar det viktiga, och filtrerar bort det utforskande arbetet (citerad artikel på OpenReview).
- **Diogo Almeida (TypeSafe AI)** bygger vidare på Suttons "The Bitter Lesson" med "the bitterest lesson of all": att göra rätt uppgift väger tyngre än data, beräkning och algoritmer.
- **Arvind Narayanan (Princeton, ICML 2026):** delegerings-/automationsagenter passar väldefinierade uppgifter med avsikten klar från start. Samarbetsagenter passar mål som utvecklas, som problemfinnande. De skiljer sig i när de ska användas, designkriterier, felmoder, affärsmodell och effekt på människans kunnande – och tillförlitlighet är inte alltid en fördel för en samarbetsagent.
- **SolveIt** (Answer.AI och fast.ai) är byggt för att problem och lösning ska utvecklas tillsammans, i små iterativa steg. Texten säger att detta går emot hur grundmodeller tränas.
- **Daron Acemoglu** frågar vems mål AI ska följa ("which humans?") – AI-ledares intressen skiljer sig från arbetares.

Korta citat:
- "What good is progress if you're not doing the right task in the first place!" (Almeida)
- "Automation agents and collaboration agents should be trained, scaffolded, and evaluated differently." (Narayanan)

## Konkret: kommandon, inställningar, exempel

Texten är argumenterande och ger få konkreta råd. Hennes linje, översatt till arbete med Claude Code:

- **Lägg verklig tid på problemfinnande innan något löses**, och formulera om problemet medan lösningen växer fram.
- **Skilj på två lägen:**
  - *Automation:* kortet är tydligt specificerat → delegera hela (plan → kod → test).
  - *Samarbete:* det är oklart vad som ska byggas → små iterativa steg, där agenten tar fram tolkningar, frågor och prototyper i stället för en färdig lösning.
- Promptmönster för samarbetsläget:
  ```text
  Lös inte uppgiften än. Beskriv 3 olika sätt att förstå vad problemet egentligen är,
  vilka antaganden varje tolkning bygger på, och vad vi behöver ta reda på för att välja.
  ```
- För den som bygger AI-verktyg: designa och utvärdera samarbetsagenter separat från automationsagenter, och förstärk människans förmåga i stället för att ersätta den.

## Begränsningar

- Mest argumentation och forskningsöversikt; inga mätningar på mjukvaruutveckling.
- Molekylärbiologistudiens författare nämns inte i texten (bara i ett bildfilnamn, "dunbar-1993"), så attributionen är obekräftad.
- SolveIts arbetssätt beskrivs bara översiktligt; lanseringsinlägget (<https://www.fast.ai/posts/2026-11-16-solveit-launch/>) är inte läst.

## Så kan Martin använda det

- **Kortflödet:** inför ett "utforska"-läge för Trello-kort där kravet är oklart. Claude tar då fram problemformuleringar och frågor till kunden innan `/kort` går över till implementation. Det gäller särskilt nya funktioner i adon-crm, där kraven ofta formas under arbetet.
- **Granska problemet, inte bara diffen:** fråga först i PR-review om det här löser rätt problem – en agent kan leverera en perfekt lösning på fel fråga.
- **Planläget** i Claude Code är rätt plats för problemfinnande. Låt det ta tid i stället för att godkänna första planen.
- Hänger ihop med [Angie Jones mognadsmodell](2026-12-20-angie-jones-ai-agenter-block.md): nivå 4–5 (delegera hela arbetsbitar) passar automationsuppgifter. Oklara uppgifter behöver samarbetsläget först. Se också [Kent Beck om mastery](2026-12-17-kent-beck-mastery-ai.md) och [var oenig med AI](2026-12-17-var-oenig-med-ai.md).

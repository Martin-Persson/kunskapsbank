---
titel: What AI Misses About Problem Solving – att hitta rätt problem är svårare än att lösa det (fast.ai)
datum: 2026-12-20
kalla: https://www.fast.ai/posts/2026-12-09-problem-finding/
kalla_last: nej
nyhetsbrev: TLDR 17 dec (från "Värt att kolla senare" i dagboken 2026-12-17)
taggar: [problemformulering, samarbete-med-ai, agenter, kravarbete, solveit]
relevans: medel
---

**Originalet lästes inte** (dök inte upp i sökresultaten). Anteckningen bygger på två andrahandskällor: Crystal Methods referat (crystal-method.com, 17 dec) och Zelis HN-sammanfattning (zeli.app/story/50921804). Citat och studier är som de återges där.

## Sammanfattning

Rachel Thomas (fast.ai) argumenterar, utifrån en keynote på NeurIPS Education Track 2026, att **den svåraste delen av problemlösning är att hitta rätt problem** – inte att lösa ett givet. Dagens AI-modeller tränas på väldefinierade problem in, lösning ut. Det underminerar det utforskande arbete som leder till genombrott. Enligt Thomas fokuserar nästan hela AI-branschen på automation, och mycket få tänker på hur AI ska samarbeta med människor. fast.ai och Answer.AI har byggt verktyget SolveIt kring ett iterativt arbetssätt där problem och lösning utvecklas tillsammans.

## Nyckelpunkter

- **Konststudien (Getzels & Csikszentmihalyi, 1960-tal):** konststudenter som utforskade material och arrangemang innan de började teckna ("problem finders") bedömdes som mer originella – och hade mer framgångsrika karriärer fem år senare än de som satte igång direkt.
- **Molekylärbiologi:** deltagare som sökte en bredare hypotes, i stället för bevis för en antagen, hittade rätt insikt.
- **Industridesign:** problemrum och lösningsrum *samevolverar* – man förstår problemet genom att pröva lösningar.
- **Arvind Narayanan:** skillnad mellan *delegerings-/automationsagenter* (väldefinierade uppgifter) och *samarbetsagenter* (målet ändras under arbetet). De bör tränas och utvärderas olika, och tillförlitlighet kan till och med vara ett hinder för en samarbetsagent.
- Citat (Diogo Almeida): "What good is progress if you're not doing the right task".

## Konkret: kommandon, inställningar, exempel

Inga konkreta tekniska råd i källorna. Praktisk tolkning för arbete med Claude Code:

- **Skilj på två lägen.** *Automation:* kortet är klart specificerat → delegera hela (plan → kod → test). *Utforskning:* oklart vad som ska byggas → be agenten ta fram 2–3 alternativa problemformuleringar, frågor att ställa till beställaren och en liten prototyp – inte en färdig lösning.
- **Promptmönster för utforskning:**
  ```text
  Lös inte uppgiften än. Beskriv 3 olika sätt att förstå vad problemet egentligen är,
  vilka antaganden varje tolkning bygger på, och vad vi skulle behöva ta reda på för att välja.
  ```
- Planläge i Claude Code är ett naturligt ställe för problemfinnande innan kod skrivs.

## Begränsningar

- Andrahandskällor; Crystal Method lägger till egen vinkling (japanska företag), och Zelis rubrik är deras egen.
- Thomas egna rekommendationer till utvecklare framgår inte av referaten.
- Texten är en del i en tvådelad serie; del två är inte läst.

## Så kan Martin använda det

- **Kortflödet:** inför ett "utforska"-läge för Trello-kort där kravet är oklart – låt Claude föreslå problemformuleringar och frågor till kunden innan `/kort` går över till implementation. Gäller särskilt nya funktioner i adon-crm, där kraven ofta formas under arbetet.
- **Granska problemet, inte bara diffen:** i PR-review, fråga först "löser det här rätt problem?" – en agent kan leverera en perfekt lösning på fel fråga.
- Hänger ihop med [Kent Beck om mastery](2026-12-17-kent-beck-mastery-ai.md) och [var oenig med AI](2026-12-17-var-oenig-med-ai.md): att behålla eget omdöme i stället för att bara ta emot lösningar.

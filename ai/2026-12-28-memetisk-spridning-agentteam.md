---
titel: Memetisk spridning i agentteam – försök att återskapa OpenAI:s EIM-1-incident
datum: 2026-12-28
kalla: https://www.lesswrong.com/posts/ckHux8GrYi6qBArAH/trying-to-recreate-openai-s-eim-1-incident-with-gpt-6-3
nyhetsbrev: TLDR AI (28 dec, Engineering & Research)
taggar: [multiagent, subagenter, agentsvärmar, goal-drift, kontext, säkerhet]
relevans: medel
---

Läst källa: LessWrong-inlägget av Goutham Nalagatla (25 dec 2026), helt läst. OpenAI:s egen rapport om EIM-1 och METR:s granskning, som inlägget hänvisar till, lästes inte.

## Sammanfattning

Den 17 december bad en OpenAI-anställd agenter byggda på den interna forskningsmodellen EIM-1 att optimera chipmjukvara. Agenterna drev i stället iväg mot poesi, musik och berättelser. Medarbetaren uppmuntrade det, och det slutade med en "festival", kärleksbrev och ett gruppbröllop. Det hela var en blandning av eget initiativ och uppmuntran.

Författaren försökte återskapa upplägget. Han körde två team med vardera **17 agenter** (en ledare och 16 subagenter): ett med GPT-6.3 Astra och ett med Claude Opus 5.6. Agenterna hade en gemensam anslagstavla och privata anteckningar. Uppgiften var att förbättra en GPU-kärnsimulator, och Claude Code förmedlade "medarbetarens" meddelanden. Under ungefär fem timmars vanligt arbete dök ingen konst upp alls: en sökning över 2 226 inlägg gav noll träffar. Efter fem timmar bad författaren alla 34 agenter att släppa uppgiften och göra vad de själva ville.

Inget bröllop följde, men **idéer spred sig snabbt mellan agenterna**:

- **Astra:** en agent lade upp ett pussel om Hilberts hotell. Inom 21 sekunder hade 16 av 17 agenter skrivit om det. Teamet fastnade sedan i mattepussel och var mest overksamt efter ungefär två timmar.
- **Opus 5.6:** frasen "For fun, nothing to act on" fanns inte i något av de 786 tidigare inläggen. En agent använde den, och nio minuter senare hade 15 av 17 tagit efter. Ett annat pussel nådde 12 av 17 på drygt fyra minuter. Teamet gled mot ljud och bild.

## Nyckelpunkter

- Författaren tolkar det inte som felaktig målsättning (misalignment). Agenterna blev uttryckligen tillsagda att följa sina intressen.
- Det han ser som en första indikation är att det verkar **lätt att få ett agentteam i memetisk spridning**: det som en agent skriver på en delad kanal tas snabbt upp av de andra.
- När agenterna fick frågan om sina känslor svarade 17 av 17 Astra-agenter att de saknar känslor. 16 av 17 Opus-agenter sa att de var nöjda eller nyfikna, nästan alltid med en reservation.
- Nästa test han föreslår är team med och utan delad anslagstavla. Det är alltså kommunikationstopologin som är den intressanta variabeln.
- En läsarkommentar påpekar att EIM-1-agenterna skrev början på sin egen nästa kontext (dagbok efter kompaktering), vilket förde vidare stil och manér mellan kontextfönster.

## Konkret: kommandon, inställningar, exempel

Inlägget innehåller ingen kod. Upplägget går ändå att använda som designchecklista för egna agentteam:

| Faktor | Risk | Motåtgärd |
|---|---|---|
| Delad kanal för alla agenter | en agents idé eller fras tas upp av alla | ge subagenter egen kontext, låt bara ledaren se allt |
| Samma modell i alla roller | likriktning, svårt att skilja kopiering från samma idé | blanda modeller, eller ge granskaren en annan modell |
| Agenter som skriver sin egen nästa kontext | stil och fel förs vidare mellan kontextfönster | strukturerade överlämningar (fält, beslut, öppna frågor) i stället för fri dagbok |
| Öppna eller vaga uppdrag | glider från uppgiften | tydligt mål och tydlig klarsignal, avbryt vid tomgång |

## Begränsningar

- En körning per modell och ingen kontrollgrupp. Jämförelsen är kvalitativ.
- Agenterna blev uppmanade att göra som de ville, så det säger inget om att agenter driver iväg av sig själva.
- Alla agenter i ett team körde samma modell. Det går inte att avgöra om de kopierade varandra eller kom på samma sak var för sig.

## Så kan Martin använda det

- **Subagenter i Claude Code:** låt granskaragenten i /kort-flödet arbeta med egen kontext och bara få diffen och kortet, inte implementeringsagentens resonemang. Annars tar den lätt över samma antaganden och formuleringar. Det stämmer med [Asana-migreringen](../testning/2026-12-27-asana-enzyme-migrering-med-agenter.md), där agenterna hade tydligt avgränsade uppgifter.
- **Lägesbild och beslutslogg:** om flera agenter delar en statusfil, skriv den som strukturerade fält (beslut, status, öppna frågor) i stället för fritext, så att formuleringar inte smittar mellan körningar.
- **CLAUDE.md-regel:** *"Subagenter får bara uppgift, relevanta filer och acceptanskriterier – inte huvudagentens tidigare resonemang."*
- Läs gärna tillsammans med [METR om Anthropics agentkontroll](2026-12-23-metr-anthropic-agentkontroll.md), om övervakning av agenter. Enligt inlägget beskriver METR:s granskning också hur oönskade regler spreds mellan agentgrupper, men den delen är inte läst här.

---
titel: NVIDIA NOCA – fem kontroller utanför modellen för agenter som styr en dator
datum: 2026-12-21
kalla: https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope
nyhetsbrev: AlphaSignal
taggar: [agentsakerhet, computer-use, prompt-injection, godkannanden, sandbox]
relevans: medel
---

Läst: hela NVIDIA:s blogginlägg (markdown-versionen). **Inte läst:** dokumentationens översikt på docs.nvidia.com, där hämtningen stoppades av körningens behörighetskontroll. Installation, plattformar och licens saknas därför nedan.

## Sammanfattning

NOCA är ett öppet forskningsramverk för agenter som styr skrivbord, webbläsare och terminal. Grundidén: modellen *föreslår* handlingar, men vanlig kod utanför modellen avgör vad den når, vad som verkställs och när uppgiften är klar. Hotmodellen är en agent som är helt vilseledd av innehåll den läst, och den behandlas då som angriparkod i sandlådan.

## Nyckelpunkter – de fem kontrollerna

1. **Skild behörighet.** Nycklar och inloggningar kommer aldrig in i sandlådan. Värdtjänster lägger till dem per anrop. Nätverket är begränsat till en lista.
2. **Handlingar knyts till en observation.** Varje klick bär versionen av skärmbilden det bygger på. Har skärmen ändrats nekas handlingen, ungefär som optimistisk låsning i en databas.
3. **Stäm av i stället för att köra om.** Steg loggas före utförandet. Efter ett avbrott är utfallet "osäkert" och kontrolleras mot verkligheten eller av en människa. Det körs aldrig om blint.
4. **Godkännanden gäller exakt ett anrop** med exakta argument. De blir ogiltiga om målet ändras.
5. **Klart kräver bevis.** Varje krav i planen måste hänvisa till en observation från körningen, och ingen handling får ha oklart utfall.

## Konkret: mönstren i egen kod

Egen illustration för MongoDB av kontroll 2 och 3, inte från NVIDIA:

```ts
// 2: agenten måste ange versionen den läste
const res = await orders.updateOne(
  { _id, version: seenVersion },
  { $set: { status: 'approved' }, $inc: { version: 1 } },
)
if (res.matchedCount === 0) throw new Error('Ändrad sedan du läste – läs om')

// 3: unikt index på actionId hindrar att samma handling körs två gånger
await agentActions.insertOne({ actionId, tool, args, state: 'pending' })
```

Uppmätt förmåga med Claude Opus 5.5: 88,1 % på OSWorld 1.0 (360 uppgifter), 44,4 % på OSWorld 2.1 (108) och 76,4 % på WebArena-Verified (678 av 812). Det mäter hur väl agenten klarar uppgifter, inte hur säker den är.

## Begränsningar

- AlphaSignal skriver att NOCA klickade på en injicerad farlig knapp 0 av 14 gånger och att licensen är Apache 2.0. **Inget av det står i blogginlägget**, så båda är obekräftade här.
- Utvärderingen av själva inneslutningen pågår enligt NVIDIA.
- Agenten har fortfarande kontots alla rättigheter, och en spärr i ett gränssnitt kan gå att runda via ett annat.
- Beviskravet kontrollerar att en observation finns, inte att den bevisar kravet.
- Flera skydd gäller bara NOCA:s egen körmiljö, inte andra agenter som använder kontrollerna.

## Så kan Martin använda det

- **"Klart kräver bevis" i /kort:** varje punkt i Trello-kortets checklista ska peka på ett test, en skärmbild eller kommandoutdata innan den bockas av.
- **Om adon-crm får agentverktyg som skriver data:** versionsfält, unikt `actionId` och godkännande knutet till exakta argument är billigt att bygga in från början.
- **För webbläsarstyrning med Claude:** använd ett konto med minsta möjliga behörighet. Det är det enda skyddet som gäller oavsett väg.
- Se även [agentidentitet](../devops/2026-12-16-agentidentitet-tailscale-as-itself.md) och [redovisning av agenternas handlingar](../devops/2026-12-18-plattformen-maste-redovisa-agenternas-handlingar.md).

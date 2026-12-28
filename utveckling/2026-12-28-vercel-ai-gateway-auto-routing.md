---
titel: Vercel AI Gateway Auto Routing – modellen vercel/auto väljer modell per anrop
datum: 2026-12-28
kalla: https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway
nyhetsbrev: TLDR AI (28 dec, Quick Links)
taggar: [vercel, ai-sdk, ai-gateway, modellrouting, kostnad, nextjs, observability]
relevans: hög
---

Lästa källor: Vercels changelog om Auto Routing (26 dec 2026, publik beta), dokumentationssidan *Auto routing* (uppdaterad 23 dec) och changelogen om routingregler (2 jul 2026). Dokumentationssidan om routingregler lästes inte.

## Sammanfattning

Vercel AI Gateway har fått **Auto Routing**. I stället för att ange en modell anropar man `vercel/auto`, och gatewayen väljer modell för varje anrop. Först klassar en separat beslutsmodell, `vercel/decision`, hur svår förfrågan är. Den svarar aldrig på själva prompten. Sedan väljs den billigaste modellen som klarar nivån, ur en kurerad lista som Vercel uppdaterar när nya modeller släpps. Det finns ingen extra avgift för routingen.

Beslutsmodellen sorterar in förfrågan i fyra nivåer:

| Nivå | Exempel enligt dokumentationen |
|---|---|
| Light | byta namn på en symbol, rätta ett stavfel, enkel uppslagsfråga |
| Standard | en välspecificerad funktion, enkel buggfix |
| Advanced | ändringar i flera filer, felsökning med ofullständig information |
| Frontier | subtila samtidighetsbuggar, arkitekturbeslut, juridisk eller finansiell analys |

## Nyckelpunkter

- Fungerar med AI SDK 6 eller senare, OpenAI Chat Completions, OpenAI Responses och Anthropic Messages. AI SDK 5 nekas.
- **Cachemedveten:** medan prompt-cachen är varm stannar konversationen på samma modell och leverantör. Tool-resultat-turer stannar kvar utan nytt beslutsanrop. Först när cachen gått ut bedöms nästa användarmeddelande på nytt, och då kan billigare modeller komma i fråga. Auto Routing slår på automatisk cachning som standard.
- Beslutsmodellen får 1,5 sekunder. Vid timeout eller fel används en fast uppskattning som lutar mot Standard.
- Beslutsmodellen tittar på senaste användarmeddelandet och närliggande kontext. Ett "kör på" bedöms därför efter det arbete det godkänner.
- Du kan inte redigera mållistan direkt. Den begränsas av teamets modell- och leverantörs-allowlist. Det finns ingen reglage för kostnad mot kvalitet. Priset väger mindre ju troligare Frontier-nivån är.
- Användaren kan styra med vanligt språk, till exempel "use your smartest model" eller "switch to a cheaper model". Det flyttar ett steg upp eller ner, inte till en namngiven modell.
- **Kostnad:** varje anrop debiteras som upp till två vanliga anrop, beslutsanropet och det routade anropet, enligt målmodellens ordinarie pris.
- **Begränsningar i betan:** bara text (annat ger 400), ingen batch, inga WebSockets och ingen BYOK.
- **Routingregler** (sedan juli) är brandväggsliknande regler för hela teamet. *Rewrite* byter en modell mot en annan och *deny* blockerar en modell. En rewrite-regel kan peka befintlig trafik mot `vercel/auto` utan kodändring.

## Konkret: kommandon, inställningar, exempel

AI SDK (Next.js route handler eller server action):

```typescript
import { generateText } from 'ai';

const { text, providerMetadata } = await generateText({
  model: 'vercel/auto',
  prompt: 'Sammanfatta kundens senaste ärenden.',
  providerOptions: {
    gateway: {
      sessionId: conversationId,     // grupperar en konversation (eller headern x-session-id)
      zeroDataRetention: true,       // valfritt, inte på som standard
      disallowPromptTraining: true,  // valfritt
      // sessionAffinity: false,     // bedöm varje anrop på nytt
    },
  },
});

const routing = providerMetadata?.gateway?.routing as
  { canonicalSlug?: string; finalProvider?: string } | undefined;
console.log('Modell:', routing?.canonicalSlug, 'Leverantör:', routing?.finalProvider);
```

Beslutsdetaljer finns i `providerMetadata.gateway.router`: `candidates`, `dropped` och `decision.outcome` (rated, pin, skipped, timeout, unavailable, failed). I gatewayens loggar finns en panel för routingbeslut, och beslutsanropen syns som egna rader.

cURL: `POST https://ai-gateway.vercel.sh/v1/chat/completions` med `Authorization: Bearer $AI_GATEWAY_API_KEY` och `"model": "vercel/auto"`.

Routingregler via Vercel CLI:

```bash
vercel ai-gateway rules add --type rewrite \
  --source anthropic/claude-opus-4.8 \
  --destination anthropic/claude-haiku-4.5
vercel ai-gateway rules add --type deny --source openai/gpt-5.5
```

## Begränsningar

- Publik beta. Vilka modeller som ingår står inte i text på sidorna, utan bara i dashboarden.
- Changelogen och dokumentationen använder fälten `routing` och `router` lite olika. Kontrollera mot den SDK-version ni kör.
- Routingen är en svart låda. Kvalitetsskillnader mellan nivåerna måste mätas med egna evals, annars vet man inte vad man sparar på bekostnad av vad.
- Att byta modell mitt i en konversation kan ändra ton och format. Därför finns session affinity.

## Så kan Martin använda det

- **Om adon-crm eller adon-infotech använder AI SDK via Vercel:** byt modellsträngen till `vercel/auto` för en avgränsad funktion med blandad svårighet, till exempel sammanfattningar och klassning av CRM-ärenden. Logga `canonicalSlug` tillsammans med anropet i MongoDB så att det syns vilken modell som svarade och vad det kostade.
- **Mät innan ni litar på den:** kör en liten eval (se [Tio grundbegrepp för AI-evals](../testning/2026-12-22-ai-evals-tio-begrepp.md)) med fast modell mot `vercel/auto` på samma testfall och jämför kvalitet och kostnad.
- **Routingregler som nödbroms:** en deny-regel stänger av en modell för hela teamet utan deploy. Det är användbart om en modell börjar ge fel eller blir dyr.
- **Samma idé i Claude Code-flödet:** nivåerna Light/Standard/Advanced/Frontier är en bra mall för /kort-flödet. Låt Haiku eller Sonnet ta mekaniska kort och spara Opus till arkitektur och svåra buggar. Det kan skrivas som en CLAUDE.md-regel för vilken subagentmodell som används när.

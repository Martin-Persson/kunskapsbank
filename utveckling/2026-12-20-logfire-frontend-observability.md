---
titel: Pydantic Logfire Frontend Observability – från klick i webbläsaren till backend- och agentspår i ett trace
datum: 2026-12-20
kalla: https://pydantic.dev/articles/frontend-observability-launch
nyhetsbrev: TLDR Dev (17 dec), från "Värt att kolla senare"
taggar: [observability, opentelemetry, nextjs, web-vitals, rum, session-replay, tracing]
relevans: medel
---

Lästa källor: lanseringsartikeln (16 dec), dokumentationen för `@pydantic/logfire-browser`, GA-changeloggen (16 dec) och Next.js-guiden i Logfires docs.

## Sammanfattning

Logfire (från Pydantic-teamet) skickar nu telemetri från webbläsaren till samma lager som backend-spåren: sidladdningar, Core Web Vitals (LCP, INP, CLS), långsamma interaktioner, långsamma anrop och JavaScript-fel från riktiga sessioner. Målet är **ett trace från klicket hela vägen ner till databasen** – och till AI-agentens anrop om backend kör en sådan. Det bygger på OpenTelemetrys web-SDK, så backend kan vara vad som helst som talar OTel.

Grundfunktionen är **GA på alla planer utan extra kostnad** sedan 16 dec. Session Replay, source maps och CSP-övervakning är fortfarande early access.

## Nyckelpunkter

- **Paket:** `@pydantic/logfire-browser` (ESM). Session replay är ett separat paket, `@pydantic/logfire-session-replay`, som laddas utanför första bundeln.
- **Säker token i webbläsaren:** en begränsad *frontend application token* som bara kan skriva för den appen och inte läsa projektdata. Ingen backend-proxy behövs (det krävdes i den tidigare JS-lösningen). Lägg aldrig en vanlig skrivtoken i klientkod.
- **Trace-propagering:** standard är att trace-kontext skickas med `fetch`/XHR till samma origin. För API på annan origin måste propagering konfigureras och tracing-headrarna tillåtas i CORS.
- **Web Vitals som spans:** `web_vital.lcp`, `web_vital.inp`, `web_vital.cls`, `web_vital.fcp`, `web_vital.ttfb`, plus histogram. Sessionen är attributet `session.id`. Allt går att fråga med SQL över `records`.
- **Frontend-sidan** i Logfire visar Web Vitals (p75), vilka element som ger dåliga värden, topp-sidor, anrop och fel, med filter på sida, land och app-version.
- **Frustrationssignaler:** `browser.rage_click` (tre klick inom ca 1 s), `browser.slow_click` (svar efter 2,5–7 s), `browser.dead_click` (inget svar på 7 s). Max 50 per session.
- **`profile: 'errors'`** exporterar bara traces med fel eller 5xx (men hela tracet), och stänger av sidladdnings-spans och Web Vitals.
- **Session Replay** spelar in DOM-ändringar, inte video. Text, inmatning och bilder maskas innan data lämnar webbläsaren; querysträngar tas bort; ca 10 % av sessionerna spelas in helt. Ett JS-fel triggar uppladdning. Pris: 1 000 replay-enheter ingår per period på Team/Growth, sedan 4 USD per 1 000 från 1 jan 2027.

## Konkret: kommandon, inställningar, exempel

```bash
npm install @pydantic/logfire-browser
```

Skapa en frontend-applikation i projektet (Frontend > Applications / Create application) och kopiera `baseUrl` och token.

**Next.js 15.3+** – `instrumentation-client.ts` i projektroten (laddas en gång i webbläsaren innan appen blir interaktiv):

```ts
import * as logfire from '@pydantic/logfire-browser'

logfire.configureFrontend({
  baseUrl: 'https://logfire-us.pydantic.dev',
  token: process.env.NEXT_PUBLIC_LOGFIRE_FRONTEND_TOKEN!, // frontend-token, inte skrivtoken
  rum: {
    frustration: { rageClicks: true, deadClicks: true, ignoreSelectors: ['.quantity-stepper'] },
  },
  // diagLogLevel: logfire.DiagLogLevel.ALL, // bara under utveckling
})
```

(Miljövariabeln är mitt tillägg; docs visar token som sträng.)

**Serversidan i Next.js** (separat från browser-paketet):

```bash
npm install @vercel/otel logfire
```

```ts
// instrumentation.ts
import { registerOTel } from '@vercel/otel'
export function register() {
  registerOTel({ serviceName: 'nextjs-app' })
}
```

```bash
# .env.local – serverhemlighet, aldrig i klientkod
OTEL_EXPORTER_OTLP_ENDPOINT=https://logfire-api.pydantic.dev
OTEL_EXPORTER_OTLP_HEADERS='Authorization=<write-token>'
```

Övrigt:

- `configureFrontend()` ska anropas **en gång**, före appens lyssnare och anrop. Under SSR/SSG bara i webbläsarkod.
- `data-logfire-component="MessageList"` på en sektion gör att Web Vitals-mål där rapporteras under det namnet.
- Sätt route-mallar så att `/kunder/123` och `/kunder/456` grupperas som en sida (recept finns för Next.js).
- `tracePersistence: true` sparar ej kvitterade traces i `sessionStorage` och försöker igen på nästa sida (minst-en-gång-leverans, dubbletter kan uppstå).
- På Vercel: saknas spans efter ändrade miljövariabler – rensa data-cachen och deploya om.
- Samtycke för replay: `autoStart: false`; `stop({ discard: true })` avbryter men kan inte ta tillbaka redan skickad data.

## Begränsningar

- Bara webb. Mobilappar kan skicka OTel-traces men får inte Frontend-sidan, Web Vitals eller replay.
- Web Vitals per mjuk navigering kräver `rum.webVitals.reportSoftNavs: true` och Chromium 151+. Firefox och Safari ger mätvärden per dokument.
- Long Animation Frame-rapportering är opt-in och bara Chromium.
- Innehållsblockerare kan stoppa telemetrin – en egen first-party-domän hjälper.
- Maskning i replay är inte komplett (vissa attribut, stilmallar och egna events kan läcka data). Läs integritetsinställningarna innan känsliga sidor spelas in.
- `traceparent` nämns inte uttryckligen på de lästa sidorna, bara "trace context".

## Så kan Martin använda det

- **adon-crm:** koppla ett långsamt klick i kundvyn till rätt API-route och MongoDB-fråga i samma trace. INP-spans plus serverns spans visar direkt om det är React-rendering eller databasen som är flaskhalsen. Kombinera med [startTransition och INP](2026-12-14-starttransition-inp.md).
- **Ingen proxy behövs** – bra för Next.js på Vercel. Men lägg frontend-token i `NEXT_PUBLIC_…` och skrivtoken bara på servern; lägg in en CLAUDE.md-regel om det så att agenten inte blandar ihop dem.
- **Personuppgifter:** CRM-data är känslig. Börja utan session replay, eller med `autoStart: false` och maskning kontrollerad. Undvik kund-ID i URL:er om querysträngar ändå loggas.
- **Agenttriage:** en Claude-rutin kan fråga Logfire (SQL över `records`) efter nya fel per release och föreslå fix, likt [Sentry-flödet](../claude/2026-12-12-sentry-claude-routines-agenttriage.md).
- Jämför med [Opik](../ai/2026-12-19-opik-llm-observability.md): Opik är starkare på LLM-evals, Logfire på hela stacken inklusive frontend.

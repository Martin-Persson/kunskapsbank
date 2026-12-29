---
titel: Intrång i Mistrals Vibe-sandlådor – vad molnagenters arbetsytor kan läcka
datum: 2026-12-29
kalla: https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html
kalla_last: ja
nyhetsbrev: TLDR AI
taggar: [sakerhet, molnagenter, sandlador, github-token, hemligheter, incident]
relevans: medel
---

**Lästa källor:** [The Hacker News](https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html) (Swati Khandelwal, 28 dec 2026), läst i ett nytt försök samma dag på Martins begäran, och [ActuIA](https://www.actuia.com/en/news/mistral-ai-warns-some-vibe-users-of-an-intrusion-in-early-november/) (27 dec), som bygger på Mistrals mejl till användarna. Mistral har inte publicerat någon egen säkerhetsrapport. Som tillägg lästes AWS-dokumentationen för [Bedrock Managed Agents for OpenAI](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html), som nämndes i samma nyhetsbrev.

## Sammanfattning

En okänd angripare kom åt ett begränsat antal av Mistrals Vibe-sandlådor. Det är de tillfälliga molnmiljöer där kodagenten arbetar. Mistral säger att det bara gäller sandlådor som skapades den 3–4 november 2026. Användarna fick veta det i ett mejl 50 dagar senare. ActuIA daterar mejlet till 24 dec, medan The Hacker News bara skriver "förra veckan". Enligt Mistral stoppades åtkomsten inom några timmar, stulna inloggningsuppgifter återkallades och de berörda sandlådorna stängdes. I sandlådorna kan det ha funnits källkod från GitHub, uppladdade filer, sessionshistorik och hemligheter som låg i miljön. Mistral skriver att de inte kan bekräfta exakt vilka data som fanns i varje sandlåda. Det är inte fastställt att något stals.

Hur angriparen kom in är okänt. Det är inte heller känt hur många som drabbades eller när Mistral upptäckte intrånget. ActuIA kopplar händelsen till en serie intrång mot AI-utvecklarplattformar som Wiz kallat "Black October". Ingen koppling är bevisad.

Uppgifterna går isär om vad som stals. Enligt AFP kallade Mistral det som togs för "system credentials", men kundmejlet nämner inga stulna uppgifter. Mistral säger till Bloomberg att en oberoende utredning gjorts tillsammans med myndigheterna, utan att säga vilka. Incidenten fanns varken på Mistrals säkerhetssida eller i deras trust center när The Hacker News skrev artikeln.

Det viktiga för en utvecklare: i Vibe Code Web får varje sandlåda en GitHub-token som kan läsa valda repon och pusha i användarens namn. Tokenen kan klona, pusha commits och öppna PR:er. Enligt Mistrals dokumentation begränsas den till det smalaste av användarens egna behörigheter och GitHub-appens behörigheter, och den kringgår inte branch protection. Det är inte bekräftat att någon token stals eller användes. En molnagents arbetsyta är alltså lika känslig som en utvecklardator med inloggad git.

## Nyckelpunkter

- **Exponerat:** källkod, filer, sessionshistorik och hemligheter i sandlådan.
- **Mistrals åtgärder:** åtkomsten är återkallad och infrastrukturen säkrad. Sandlådor från andra datum ska inte vara berörda.
- **Användarna uppmanas att** byta alla lösenord och nycklar som kan ha legat i sandlådan och att hålla utkik efter ovanlig aktivitet.
- **GitHub:** återkalla Mistral-appen under `github.com/settings/applications`. Pushade brancher finns kvar och bör granskas, särskilt de som skapats sedan 3 november.
- **Mistral avråder** från produktionshemligheter i sandlådan och rekommenderar testuppgifter med begränsade rättigheter.
- **Spara loggar i tid:** GitHubs Git-händelser sparas bara sju dagar, så händelserna från november är troligen redan borta. Övriga organisationshändelser sparas 180 dagar och den personliga säkerhetsloggen 90 dagar. Mistrals egen granskningslogg visar inte åtkomst till filer i sandlådorna.
- **Fart:** i Wiz-fallen kom första bedrägliga API-anropet inom 30 minuter efter att stulna nycklar användes.
- **GDPR:** eftersom Mistral inte anger när intrånget upptäcktes går det inte att bedöma om 72-timmarsfristen hölls.

**Kontrast: AWS ansvarsdelning för molnagenter.** Bedrock Managed Agents for OpenAI är i preview och kör OpenAI:s Codex-harness. AWS sköter agentloopen, sessionshistoriken och modellanropen, som görs med en IAM-sessionsroll i kundens konto. Kunden äger exekveringsmiljön, alltså AgentCore Runtime eller en egen `codex exec-server`, och med den verktyg, filer och behörigheter. AWS dokumentation varnar för att kommandon som modellen kör kan läsa filer, nå nätverket och använda miljöns behörigheter. Det är samma risk som i Vibe, men här ligger miljön hos kunden. Tjänsten finns i fyra regioner, inga i EU.

## Konkret: kommandon, inställningar, exempel

Checklista för alla molnagenter (Claude Code på webben, Codex Cloud, Vibe och liknande):

```text
1. Ge agentens GitHub-app tillgång till enskilda repon, aldrig "All repositories".
2. Inga produktionsnycklar i agentmiljön – använd testnycklar med låg kvot och utgiftstak.
3. Branch protection på main: agenten får bara pusha till egna brancher, merge kräver review.
4. Sätt kort livslängd på tokens och rotera vid varje incident hos leverantören.
5. Övervaka: GitHub audit log + faktura/usage-larm på LLM-nycklar.
6. Vid incident: återkalla appen, rotera, gå igenom brancher skapade i perioden.
7. Exportera GitHubs audit log direkt – Git-händelser försvinner efter 7 dagar.
```

## Begränsningar

- Båda källorna bygger på Mistrals mejl och uttalanden till AFP och Bloomberg. Det finns ingen teknisk redogörelse.
- Metoden är okänd, så man vet inte om något i användarnas egen konfiguration hade gjort skillnad.

## Så kan Martin använda det

- **Gå igenom vilka GitHub-appar** (Claude, Codex med flera) som har åtkomst till repona för adon-infotech och adon-crm. Begränsa dem till de repon som behövs.
- **Håll MongoDB Atlas-strängar och betalnycklar för adon-crm** borta från molnagenternas miljöer. Ge dem en egen testdatabas med en användare som bara har de rättigheter som behövs.
- **Lägg in utgiftslarm** på Anthropic- och OpenAI-nycklarna, så att ett läckage märks på minuter i stället för på fakturan.
- **Hör ihop med** [sandlådor som behörighetsmodell](2026-12-26-sandlador-som-behorighetsmodell.md), [CI-egress-kontroll](2026-12-23-ci-egress-kontroll.md) och [Redis CI-intrånget med GitHub-tokens](2026-12-18-redis-ci-intrang-github-tokens.md). Det är samma mönster: en token i en miljö som någon annan når.

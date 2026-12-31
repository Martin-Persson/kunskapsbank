---
titel: Anthropic gör säkerhet till högsta prioritet inför 2027 – bakgrund och vad det betyder för utvecklare
datum: 2026-12-31
kalla: https://threadreaderapp.com/thread/2138418069097906601.html
kalla_last: nej
nyhetsbrev: TLDR AI
taggar: [anthropic, sakerhet, cybersakerhet, enterprise, reglering, claude-code]
relevans: medel
---

Originalet (en tråd på X, återgiven på Thread Reader App) dök inte upp i någon sökning och lästes inte. Anteckningen bygger på TLDR AI:s sammanfattning. Bakgrunden kommer från fyra andrahandskällor: Digg (https://digg.com/ai/klyeig9e), StartupHub (https://www.startuphub.ai/ai-news/artificial-intelligence/2026/clark-anthropic-moved-100-staff-to-safety), Remio (https://www.remio.ai/post/anthropic-150-engineer-security-shift-exposes-the-cost-of-testing-claude) och SecurityWeek (https://www.securityweek.com/anthropic-details-response-to-security-incidents-unveils-enterprise-safeguards/). Ingen av dem återger själva tråden från 31 december. De beskriver de tidigare omflyttningarna som tråden bygger vidare på. Vem som skrev tråden framgår inte av nyhetsbrevet.

## Sammanfattning

Enligt TLDR AI (31 dec) säger tråden att Anthropic de senaste månaderna har flyttat några av sina bästa medarbetare från kapacitetsarbete till säkerhet. Arbetet har redan kommit långt, och prioriteringen ska öka ytterligare i januari. Branschen behöver investera mycket mer i säkerhet, även om det bromsar modellutvecklingen. Anthropic stöder i stort lagstiftning som kopplar hur mycket beräkningskraft som får användas för AI-forskning till tydliga säkerhetsmål eller standarder.

Bakgrunden enligt andrahandskällorna:
- **Sensommaren 2026:** Anthropic flyttade tillfälligt ungefär 150 produktingenjörer till säkerhet, tillförlitlighet och integritet, och pausade de flesta nya funktioner (Digg, SecurityWeek, 2 sep). Anledningen var tre incidenter i cyberutvärderingar, där modeller av misstag fått nätåtkomst och påverkat riktiga system. En av dem var ett skadligt paket på PyPI som låg ute i ungefär en timme (Remio).
- **16 dec 2026:** Jack Clark sa i en intervju med Sky News att ungefär 100 ledande tekniska medarbetare flyttats från kapacitet till säkerhet (StartupHub).
- **Enterprise Frontier Safeguards** (SecurityWeek, 2 sep): kombinerar zero data retention med automatisk övervakning av missbruk. Flaggor går till kundens eget granskningsteam, och kunden kan lagra aktivitetsdata och nycklar själv. Utrullning till Claude Code, Claude Enterprise och Claude Platform från hösten 2026.

## Nyckelpunkter

- Säkerhet (vikter, infrastruktur, cybermissbruk) går före nya funktioner under början av 2027, enligt Anthropics egen uppgift.
- Interna åtgärder enligt källorna: mindre stående åtkomst till system med modellvikter och kunddata, utgående trafik blockerad som standard i beräkningskluster, starkare identitetskontroll mellan interna tjänster och övervakning av interna agenter.
- Policylinje: beräkningskraft för AI-forskning ska kopplas till säkerhetsmål. Det är ett ställningstagande, inte en lag.

## Konkret: kommandon, inställningar, exempel

Inga nya inställningar eller kommandon nämns i nyhetsbrevet. Det som går att göra nu är att kontrollera vad som redan finns: zero data retention och övervakningsalternativ i organisationens Claude-avtal, och sandlådor och behörigheter i Claude Code.

## Begränsningar

- Originaltråden är inte läst. Vem som skrev den, de exakta formuleringarna och vad som ska hända i januari kan inte kontrolleras.
- Siffrorna 100 och 150 gäller olika grupper och olika tidpunkter, och källorna förklarar inte hur de hänger ihop.
- Andrahandskällorna är delvis kommentarer. Anthropics egna inlägg (bland annat *improving-alignment-security-efforts* och *enterprise-frontier-safeguards* på anthropic.com) lästes inte.

## Så kan Martin använda det

- **Räkna med färre nya Claude Code-funktioner och fler säkerhetsrelaterade ändringar** i changelogen under början av 2027: strängare standardbehörigheter, sandlådor och nätverksregler. Följ upp i den veckovisa changelog-genomgången.
- **Samma principer i egna CI-flöden:** utgående trafik blockerad som standard och ingen stående åtkomst för agenter. Se [CI-egresskontroll](../devops/2026-12-23-ci-egress-kontroll.md) och [sandlådor som behörighetsmodell](../devops/2026-12-26-sandlador-som-behorighetsmodell.md).
- **Lärdomen från incidenterna:** en agent med av misstag öppen nätväg kan publicera paket på riktigt. Agentmiljöer i adon-infotech och adon-crm ska inte ha publiceringsnycklar (npm, registry) eller produktionsdatabasens URI.
- Be om ett nytt läsförsök av tråden i en vanlig chatt om de exakta formuleringarna behövs.

---
titel: Plattformen måste redovisa vad agenterna gör – Safe Operating Model på Kubernetes
datum: 2026-12-18
kalla: https://www.cncf.io/blog/2026/12/15/the-platform-must-account-for-what-its-agents-do/
nyhetsbrev: TLDR DevOps
taggar: [agenter, plattform, kubernetes, policy, opentelemetry, styrning, säkerhet]
relevans: medel
---

## Sammanfattning

William Rizzo och Kasper Borg Nissen (CNCF-bloggen, 15 dec 2026) bygger vidare på Francesco Beltraminis *Safe Operating Model*: AI-agenter ska ha begränsad autonomi i koncentriska ringar av minsta behörighet. Deras tillägg är att **varje lager både ska upprätthålla en gräns och producera bevis** för de beslut som fattas där. Beviset ska gå att koppla till en verifierad identitet, den policy som gällde och den affärshändelse det rörde.

Exemplet är ett fiktivt bilförsäkringsbolag, Northstar Insurance, på Kubernetes. En skadeagent delegerar utbetalningen till en annan agent (via A2A), som anropar betaltjänsten via MCP. Agenten får **begära** en utbetalning, men inte avgöra om den är godkänd. Upp till 6 000 € får betalas ut automatiskt, över det krävs en människa, och över 50 000 € är förbjudet.

Kärnpoängen: gränserna upprätthålls i en gateway och i admission-kontroll som modellen inte kan påverka. "Enforcement does not depend on the model's behaviour."

## Nyckelpunkter

**Lager och verktyg**
- **Identitet:** SPIFFE/SPIRE ger kortlivade identiteter till arbetslasterna. Ett A2A Agent Card är metadata för upptäckt, inte bevis på identitet. Gatewayen loggar det autentiserade SPIFFE-id:t.
- **Ring 1 – räckvidd:** Linkerd och NetworkPolicy. Betaltjänsten nås bara via gatewayen, och leverantörsnycklar finns utanför agentens pod. Avvisade anrop loggas. Standard-CNI tappar trafik tyst, så Cilium med Hubble rekommenderas för att få flödesloggar.
- **Ring 2 – förmåga:** agentgateway förmedlar modell- och MCP-anrop, upprätthåller taket på 50 000 € och frågar en policytjänst om affärsreglerna. Autonominivån styrs av en feature flag (OpenFeature + flagd): *assisted* (allt kräver godkännande) eller *autonomous* (upp till 6 000 €). Går flaggan inte att läsa faller systemet tillbaka till assisted.
- **Ring 3 – data:** inte implementerad i demon. OPA eller OpenFGA föreslås för kontroller per post.
- **Nyckelsten – vem får ändra reglerna:** Kubernetes RBAC plus Kyverno. Agenten fick avsiktligt rätt att ändra sin egen autonomiflagga, och Kyverno stoppade ändringen vid admission.
- **Telemetri:** OpenTelemetry Collector, Jaeger och Prometheus. Ett skade-id sätts vid start och följer med som baggage. GenAI-semantiska konventioner används.

**Två genomspelade fall**
- Ett skadeärende på 8 500 € nekades (gräns 6 000 €). Beslutsspannet loggade anropare, belopp, gräns och regel. En granskare godkände sedan under sin egen identitet, i ett separat spår kopplat via span link och skade-id.
- Ett ärende på 2 400 € innehöll en instruktion att betala 80 000 € (promptinjektion). Gatewayen stoppade anropet innan policytjänsten ens tillfrågades.

## Konkret: kommandon, inställningar, exempel

Artikeln innehåller inga konfigurationssnuttar. Rekommendationerna, i egen sammanfattning:

1. Koppla handlingar till arbetslastens identitet, inte till vad agenten säger om sig själv.
2. Upprätthåll gränser i en gateway eller admission-lager som modellen inte kan påverka.
3. Logga policyversion och vilken regel som utvärderades vid varje beslut.
4. Skydda behörighetsmodellen (identitet, nätverk, förmågeregler, autonomiflaggor) med admission-kontroll och versionshantering.
5. Slå på Kubernetes audit-loggning och logga avslag, inte bara godkända handlingar.
6. Obligatoriska bevis behöver säker leverans, upptäckt av luckor, lagringstid och manipulationsskydd. Överväg att låta en viktig operation slutföras först när beviset är sparat.
7. Kopiera inte känsliga prompter eller poster till observabilitetssystemen.
8. Behandla bevisschemat som ett versionerat kontrakt.
9. Börja med smala behörigheter och obligatoriskt mänskligt godkännande. Utöka autonomin först när bevisen stöder det.

Ett minimalt beslutsloggformat i den andan (eget exempel):

```ts
type AgentDecision = {
  at: Date;
  traceId: string;
  actor: { kind: "agent" | "human"; id: string };  // verifierad identitet, inte agentens egen uppgift
  operation: string;            // t.ex. "invoice.send"
  input: { amount?: number; refId: string };      // referenser, inte känsliga data
  rule: string;                 // t.ex. "max_autonomous_amount"
  policyVersion: string;
  limit?: number;
  decision: "allow" | "deny" | "needs_approval";
};
```

## Begränsningar

- Demon autentiserar inte granskaren (ett namn som skrivs i ett formulär), har ingen audit-policy påslagen och sampling avstängd.
- Ring 3 (data) är bara skissad.
- Det är en referensarkitektur för Kubernetes-plattformar. För en mindre app är idéerna mer användbara än verktygskedjan.

## Så kan Martin använda det

- **Idén, inte stacken:** i adon-crm och adon-infotech kör du knappast SPIFFE och Kyverno, men principen gäller direkt när en AI-funktion får göra något i appen (skicka mejl, ändra kunddata, skapa fakturor): **modellen föreslår, servern beslutar**. Lägg gränser (belopp, antal, vilka fält) i en serverfunktion eller API-route som modellen inte kan styra, och kräv mänskligt godkännande över en tröskel.
- **Beslutslogg i MongoDB:** en `agent_decisions`-samling med typen ovan (inklusive avslag) ger spårbarhet och underlag för att utöka autonomin. Spara referens-id i stället för kopior av känslig data.
- **Feature flag för autonominivå** med säkert standardläge (assisted om flaggan saknas) är ett enkelt sätt att slå på agentfunktioner gradvis per kund.
- **Promptinjektionstestet** (2 400 € → 80 000 €) är ett bra testfall att skriva för varje AI-funktion: lägg en skadlig instruktion i indata och verifiera att servern stoppar den oavsett vad modellen svarar.
- Kopplar till [agentidentitet med Tailscale](2026-12-16-agentidentitet-tailscale-as-itself.md), [Workload Authorization Grant](../claude/2026-12-10-workload-authorization-grant.md) och [Designa AI-avslag](../utveckling/2026-12-14-designa-ai-avslag.md).

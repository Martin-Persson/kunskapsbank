---
titel: Feature management när agenter skriver koden – skilj deploy från release
datum: 2026-12-16
kalla: https://refactoring.fm/
nyhetsbrev: Refactoring
taggar: [feature-flags, release, ci-cd, agenter, progressive-delivery, riskklassning]
relevans: hög
---

Källa: Refactorings essä "Feature management in the age of AI" av Luca Rossi och Jonathan Nolen (CPO på LaunchDarkly), 16 dec 2026. Betalt nyhetsbrev – anteckningen bygger på hela mejlet. Texten är skriven i partnerskap med LaunchDarkly. Ingen egen webbadress till artikeln hittades i mejlet, därför pekar `kalla` på nyhetsbrevets startsida.

## Sammanfattning

När team skickar mycket mer kod än för ett år sedan får varje ändring mindre mänsklig uppmärksamhet. Rossi menar att releasesteget blir människans sista försvarslinje – men att **release** (exponera för användare) ska skiljas från **deploy** (lägga koden på servrarna). Feature flags är verktyget för det: trunk-baserad utveckling, gradvis utrullning och kill switch. Med agenter blir det fler ändringar som kan gå sönder eller behöva rullas tillbaka, så flaggor går från "trevligt att ha" till nödvändigt.

## Nyckelpunkter

**Tre frågor för varje release:** Kan du styra vem som ser den? Kan du mäta den separat? Kan du stänga av den utan att röra något annat?

**Trafikljus för var människan sitter:**
- 🟢 Agenten skickar och rullar ut själv: copy-ändringar, interna verktyg, små UI-fixar.
- 🟡 Agenten skickar bakom flagga med automatisk rollback och en människa som bevakar: ny funktion för en del av användarna.
- 🔴 Människa godkänner utrullningen: svårvända ändringar som betalningar, auth och datamigreringar.

Klassningen kan automatiseras: ett system läser varje PR, föreslår risknivå och lägger till flagga vid behov. Börja med att systemet bara rekommenderar och en människa godkänner, och öka förtroendet stegvis. Full autonomi kallas "a seductive trap".

**Flaggskuld är det verkliga problemet.** Gamla flaggor, inkonsekventa namn och oklart ägarskap. AI gör det både värre (fler flaggor) och lättare (underhåll kan automatiseras) – Rossi anser att det senare väger tyngst. Strategier:
- Skapa flaggan och öppna samtidigt PR:en som tar bort den; låt den ligga öppen.
- Tak för antal tillfälliga flaggor, kontrollerat vid PR.
- Fast tid för städning.
- Namn per modul/område och tydlig skillnad mellan permanenta och tillfälliga flaggor.

**Bygga eller köpa:** ett enkelt flaggsystem (regler, en utvärderingsfunktion, ett sätt att ändra) är billigt att bygga med agenter men drar mot scope creep (A/B-test, targeting, audit-logg) och blir lätt systemets mest anropade tjänst – ett avbrott slår mot allt. För få kortlivade flaggor räcker en konfigfil; när ingen har överblicken längre rekommenderar Rossi en hanterad tjänst (Unleash eller GrowthBook självhostat, eller LaunchDarkly).

**Checklista:**
1. Kan en enskild ändring stängas av utan redeploy och utan att rulla tillbaka annat?
2. Står det nedskrivet vilka ändringar som får gå ut själva och vilka som kräver en människa?
3. Hur upptäcker ni att en ändring beter sig fel i produktion, och hur snabbt?
4. Finns det en namngiven person per riskområde som kan stänga av, och vet hen om det?
5. Hur tas flaggor bort, och vem äger det?

## Konkret: kommandon, inställningar, exempel

Minimalt flaggsystem för Next.js + MongoDB (eget exempel):

```ts
// lib/flags.ts
import { cache } from "react";
import { db } from "@/lib/mongo";

type Flag = { key: string; enabled: boolean; rolloutPercent: number; allowUserIds: string[]; temporary: boolean; owner: string; removeBy?: Date };

const loadFlags = cache(async () => {
  const flags = await db.collection<Flag>("featureFlags").find().toArray();
  return new Map(flags.map(f => [f.key, f]));
});

function bucket(userId: string, key: string) {
  let h = 0;
  for (const c of `${key}:${userId}`) h = (h * 31 + c.charCodeAt(0)) >>> 0;
  return h % 100;
}

export async function isEnabled(key: string, userId: string) {
  const f = (await loadFlags()).get(key);
  if (!f || !f.enabled) return false; // okänd flagga = av (säker default)
  if (f.allowUserIds.includes(userId)) return true;
  return bucket(userId, key) < f.rolloutPercent;
}
```

CLAUDE.md-regel för agenter:

```markdown
## Feature flags
- Ny användarsynlig funktion → bakom flagga i featureFlags (temporary: true, owner, removeBy).
- Öppna samtidigt en draft-PR "Ta bort flagga <key>" som raderar flaggan och den gamla kodvägen.
- Max 10 tillfälliga flaggor; vid fler: ta bort en gammal först.
- 🔴-områden (betalning, auth, migreringar): föreslå, men aktivera aldrig flaggan själv.
```

## Begränsningar

- Sponsrad text: LaunchDarkly-produkterna (CodeControl, AgentControl, Release Autopilot) beskrivs positivt; jämför med öppna alternativ.
- Flaggor kräver observability i produktion – utan mätning går det inte att rulla ut gradvis på riktigt.
- Ett eget flaggsystem måste vara snabbt och tåla avbrott (cache, säkra standardvärden).

## Så kan Martin använda det

- **adon-crm:** inför trafikljusklassningen i PR-mallen (🟢/🟡/🔴) och låt Claude föreslå nivå i PR-beskrivningen. Auth, betalning och Mongo-migreringar är alltid 🔴.
- **Eget enkelt flaggsystem** enligt skissen ovan räcker så länge flaggorna är få; flytta till GrowthBook eller Unleash om antalet växer.
- **Flagg-städning i /kort-flödet:** när Claude skapar en flagga ska den också öppna borttagnings-PR:en, så att städningen inte glöms.
- **adon-infotech-projektet:** checklistans fem frågor fungerar som en kort genomgång av releaseprocessen – särskilt fråga 4 (vem kan stänga av).
- Koppla till [CI/CD-anteckningarna](2026-12-10-egna-linters-och-auto-merge.md): auto-merge för 🟢-ändringar blir rimligare när release styrs av flaggor.

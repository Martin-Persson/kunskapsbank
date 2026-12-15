---
titel: Meta code-proof – agentskill som bevisar kodegenskaper i Lean
datum: 2026-12-15
kalla: https://research.meta.ai/blog/code-proof-for-everybody
nyhetsbrev: TLDR AI
taggar: [formell-verifiering, lean, skills, agenter, testning]
relevans: medel
---

## Sammanfattning

Meta (14 dec 2026) har släppt **code-proof**, en agentskill som hjälper en AI-agent att bevisa att en kodbit uppfyller en säkerhetsregel för **alla** möjliga indata. Bevisen kontrolleras i bevisassistenten Lean. Det bygger på Metas arbete med "Leanified Hoare Logic": en specifikation skrivs som en Hoare-trippel `{förvillkor} kod {eftervillkor}`.

Skillen har tre lägen:

- **Cert (ProofCert):** använder CompCerts C-semantik som betrodd modell. Bara sekventiell C.
- **Flight:** en LLM genererar en semantik för det specifika programmet, som kontrolleras mot kompilatorns konformitetstester; sedan skrivs bevis i Lean. Täcker 14 språk.
- **Breeze:** mappar programmet direkt in i LHL-språket och tar fram kandidatspecifikationer samtidigt.

## Nyckelpunkter

- Repo: <https://github.com/facebookresearch/code-proof> (inte läst; installationsinstruktioner och vilka agenter som stöds står där).
- Exempel på bevisade egenskaper: Apache-fixen för CVE-2021-42013 (den byggda sökvägen innehåller aldrig `.` eller `..`), att quicksort sorterar för alla indata, att fastLZ-komprimering matchar referensspecifikationen, samt Karatsuba, Dijkstra och Heapsort.
- Arbetsgång enligt bloggen: formulera egenskapen som specifikation, låt LLM:en försöka bevisa, kontrollera i Lean, granska antagandena manuellt. Mutationstestning (muta-assist) används för att pröva semantiken.
- Kostnad: ~1,38 miljoner tokens för ett semantiskt quicksort-bevis.

## Konkret: kommandon, inställningar, exempel

Exempel på hur en egenskap formuleras (pseudokod, inte skillens exakta syntax):

```text
{ input är en godtycklig sträng }
  path = normalize(input)
{ path innehåller inga segment "." eller ".." }
```

För TypeScript-kod i vardagen är property-based testing närmaste praktiska motsvarighet, se [formella metoder och PBT](2026-12-10-formella-metoder-property-based-testing.md).

## Begränsningar

- Bevisen gäller modellen av koden. Det finns ett "semantiskt gap" mot verklig kod och avsikt (t.ex. täcker Apache-beviset bara strängen, inte symlänkar).
- ProofCert stöder bara sekventiell C. Flight och Breeze bygger på LLM-genererad semantik som bloggen själv kallar grov.
- När Breeze hittade hundratals buggar introducerade fixarna ofta nya buggar.
- Dyrt i tokens.

## Så kan Martin använda det

- Inte direkt för Next.js/MongoDB-koden i adon-infotech eller adon-crm idag: TypeScript ingår inte uttryckligen, och kostnaden är hög.
- Tankesättet går att använda: formulera säkerhetsregler som för- och eftervillkor (t.ex. "en användare kan aldrig läsa en annan kunds dokument") och låt Claude Code skriva property-based tester med fast-check mot dem.
- Värt att följa om skillen får stöd för TypeScript eller blir tillgänglig som Claude Code-plugin.

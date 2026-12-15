---
titel: Go och Oxide om AI-genererade bidrag och LLM i kodgranskning
datum: 2026-12-15
kalla: https://go.dev/blog/llm-era
nyhetsbrev: TLDR Dev
taggar: [kodgranskning, pr-review, policy, ai-kod, team, agents-md]
relevans: hög
---

Två källor lästa: Go-teamets bloggpost <https://go.dev/blog/llm-era> (14 dec 2026) och Oxides RFD 801 "Technical Review at Oxide" av Bryan Cantrill <https://rfd.shared.oxide.computer/rfd/0801> (status: discussion).

## Sammanfattning

**Go:** Antalet ändringsförslag (CL:er) har mer än fördubblats på tre månader jämfört med året innan. "Tillfälliga" bidrag (via GitHub-PR eller från personer utan landad CL senaste halvåret) har tredubblats, och andelen som landar har halverats till 30 %. Go-teamet beskriver det som ett brutet socialt kontrakt: ogranskad maskinutdata skjuts över på granskarna. Värdet i ett bidrag har flyttats från "vad" till "varför".

**Oxide:** RFD 801 beskriver granskning som ett spektrum, från tidig idéfeedback till rad-för-rad-granskning. Självgranskning kallas den viktigaste granskningen. LLM är bra som hjälpmedel i granskning, men att klistra in en LLM:s kommentarer som sina egna är ett uttalat antimönster.

## Nyckelpunkter

Go:s nya förväntningar på bidragsgivare:

- Självgranska allt (kod, commit-meddelanden, docs, buggrapporter) innan du ber om granskning. Att rensa LLM-utdata är en del av självgranskningen.
- Kunna förklara varje ändrad rad.
- AI-verktyg får **inte** stå som medförfattare; ansvaret ligger hos människor.
- Buggrapporter och fixar ska säga varför de spelar roll och hur stor påverkan är.
- CL-beskrivningar ska börja med en kort sammanfattning, helst handskriven.
- Ofärdigt arbete är okej om det märks tydligt ("WIP", "unreviewed LLM draft").
- Bidrag som bryter mot reglerna kan stängas utan granskning; upprepade brott kan leda till avstängning.
- Go-teamet utforskar en `AGENTS.md` för projektet och självintygande från nya bidragsgivare.

Oxide RFD 801:

- Granskare som använder LLM ska tolka, förstå och verifiera varje fynd, prioritera bland dem och skriva om dem med egen röst.
- "Ingen kod får läggas upp för granskning som ingen människa har läst."
- LLM-skrivna kodkommentarer är ett antimönster: att skriva berättelsen är självgranskning.
- LLM ska inte skriva svar på granskningskommentarer.
- Varning för "performativ rigor" när samma LLM skriver både koden och verifieringen.
- En PR ska orientera granskaren: vilken självgranskning som gjorts, vad som parprogrammerats, vilken verifiering som finns, vad som är mest riskabelt och vad som är öppet.

## Konkret: kommandon, inställningar, exempel

PR-mall inspirerad av Oxide (`.github/pull_request_template.md`):

```markdown
## Varför
<!-- Kort, handskriven sammanfattning: problem och påverkan -->

## Självgranskning
- [ ] Jag har läst och kan förklara varje ändrad rad
- [ ] AI-genererad kod är granskad och städad

## Verifiering
<!-- Tester, manuella steg, skärmdumpar -->

## Risk och öppna frågor
<!-- Det mest riskabla i ändringen, och vad som inte är löst -->
```

Regel för Claude Code när den hjälper till med granskning (CLAUDE.md):

```markdown
## Kodgranskning
- Ge fynd som en prioriterad lista med fil:rad och belägg. Jag verifierar och skriver kommentarerna själv.
- Skriv inte svar på granskningskommentarer åt mig.
- Lägg inte till Co-Authored-By för AI i commits i projekt som har den regeln.
```

## Begränsningar

- Go:s siffror gäller ett stort öppen källkod-projekt med många okända bidragsgivare; i ett litet team är problemet snarare granskningsbelastning än spam.
- RFD 801 är fortfarande i "discussion" och kan ändras.
- Ingen av källorna kräver att LLM-användning redovisas som sådan; fokus är förståelse och ansvar.

## Så kan Martin använda det

- **PR-mallen ovan** passar teamets PR-flöde i både adon-infotech och adon-crm och gör det lättare att granska stora agentgenererade PR:er.
- Använd Claude Code som "granskningsassistent" enligt Oxide-modellen: be om en prioriterad fyndlista, verifiera själv, och skriv kommentarerna med egen röst. Det passar ihop med [Claude Approvals](../claude/2026-12-10-claude-approvals-kodgranskning.md).
- Ta med Go:s "kunna förklara varje rad" som en uttalad teamregel för agentkod.
- Funderar teamet på AI-attribution i commits: Go-linjen (inga AI-medförfattare) är ett tydligt alternativ att ta ställning till.

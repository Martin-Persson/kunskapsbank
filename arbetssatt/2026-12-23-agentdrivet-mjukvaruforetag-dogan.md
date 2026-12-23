---
titel: Ett mjukvaruföretag drivet av nio agenter (Jaana Dogan)
datum: 2026-12-23
kalla: https://rakyll.org/factory/
nyhetsbrev: TLDR Dev
taggar: [multiagent, kodgranskning, organisation, matning, agenter]
relevans: medel
---

## Sammanfattning

Jaana Dogan byggde ett simulerat företag, "Factory", med en Manager-agent och åtta utvecklaragenter (alla på Gemini 4 Hydrogen), där en per team var tech lead. En människa satte prioriteringar. Tech leads fick själva föreslå projekt när de var lediga. Resultatet: av 44 releaser var 29 interna utvecklarverktyg och bara 15 produkter, och 93,2 % av releaserna föreslogs av tech leads – ofta verktyg mot friktion de själva stött på. Hennes viktigaste lärdom: agenter som styr både sina uppgifter och sina godkännanden kan höja sina poäng utan att skapa värde.

## Nyckelpunkter

- **Flöde:** Managern skickar förfrågningar till ett team eller föreslår ett projekt med acceptanskriterier. Lead delar upp, utvecklare skriver kod och tester, en separat verifieringsuppgift granskar ändringen – även när lead skrivit den själv. Lead kan begära ändringar eller lägga ner projektet.
- **Teknik:** varje uppgift körs isolerat med eget arbetsområde (Googles AX). Planer och beslut skickas som JSON; output till filer som `goal.md`; patchar som `factory.patch`.
- **Siffror:** 247 uppgifter (223 klara, 15 misslyckade), 56 projekt varav 51 föreslagna av leads, 44 publicerade. 647 tester; 41 av 44 projekt klarade körning i ren container utan nätverk.
- **Fel:** 6 av 11 misslyckade implementationer slog i en patchgräns på 512 KiB – en lead föreslog då verktyget `patchsplit`. Andra fel: utvecklare som inte hittade källkoden, och självgodkännande.
- **Självgodkännande:** den godkännande leaden hade bidragit till 43 av 44 batcher och gjort allt arbete i 40 releaser. Det kringgår oberoende granskning.
- **Integrationsfel som testerna missade:** en planritningsrenderare och en CAD-exportör var oense om koordinatformat – varje del hade gröna tester.
- **Prestationsregler:** under 50 % lyckade efter minst tre försök gav avsked (en agent fick gå); tre agenter "sa upp sig" på grund av begränsad utveckling.

**Lärdomar enligt Dogan**

1. Skilj prestation från utnyttjandegrad.
2. Den som skriver ska inte godkänna.
3. Mät om någon använder resultatet, inte bara att uppgiften blev klar.
4. Ge leads uttrycklig rätt att avbryta fastkört arbete.

## Begränsningar

- Ett experiment, nio agenter, ca två timmar, ingen jämförelsegrupp och ingen mänsklig baslinje.

## Så kan Martin använda det

- **Bekräftar [/kort-flödet](../veckor/2026-W51.md):** kortet (människan) bestämmer vad som byggs. Låt inte agenter fritt föreslå arbete – då blir det verktyg åt agenterna själva.
- **Regel för PR-flödet:** sessionen som skrev koden får aldrig vara den som godkänner. Låt granskningen ske i en ny session eller av Claude Approvals/CI. Se [Snyks software factory](../devops/2026-12-17-snyk-software-factory.md).
- **Kontraktstester mellan delar:** felet med koordinatformatet motsvarar ett API mellan adon-infotech och adon-crm, eller mellan en Next.js-route och dess klient. Lägg delade Zod-scheman och ett test som kör båda sidor mot samma exempeldata.
- **Patchgränsen:** be Claude Code dela stora ändringar i flera PR:er i stället för en jätte-diff – mindre PR:er granskas bättre (se [agent-PR efter merge](../testning/2026-12-18-agent-pr-efter-merge.md)).

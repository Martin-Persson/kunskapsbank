---
titel: Anthropics OSS Scanner – första resultaten och vad Claudes patchar håller
datum: 2026-12-23
kalla: https://www.anthropic.com/research/oss-scanner-dec-2026
nyhetsbrev: TLDR AI
taggar: [sakerhet, open-source, claude, patchar, kodgranskning]
relevans: medel
---

## Sammanfattning

Anthropics gratis, opt-in-tjänst OSS Scanner har sedan oktober skannat 594 open source-projekt och skickat 85 077 rapporter. Underhållarna har patchat 21 337 av dem. Det intressanta för en utvecklare är siffrorna om *patcharnas* kvalitet: Claudes oförändrade patchar backades nästan aldrig och införde färre buggar än underhållarnas egna fixar – men en tredjedel skrevs om helt.

## Nyckelpunkter

- **Volym:** 85 077 rapporter till 15 december; 25 % patchade. Av 12 253 high/critical patchades 36 %. Median till fix: 6,6 dagar (4,7 för high/critical).
- **Träffsäkerhet:** i början av december höll 99 av 100 critical/high-fynd ribban för samordnad rapportering; medium 94 %, low 76 %. Allvarlighetsgraden stämde med experternas bedömning i 78 % av fallen.
- **Patchar:** Claude skriver flera fixar per fynd och en andra agent granskar dem; upp till tre godkända skickas. 84 % av rapporterna hade minst en godkänd patch.
- **Hur patcharna togs emot:** 17 % mergades oförändrade, 49 % med små ändringar, 34 % gjordes om. Backade inom 14 dagar: 0,2 % för oförändrade Claude-patchar mot 2,3 % för underhållarnas. Införde buggar: 5 % mot 22 %. Ofullständiga fixar: 10 % mot 22 %.
- **Kostnad:** ca 79 USD per rapport, ca 550 USD per high/critical (totalt ca 8,7 MUSD i API-kostnad).
- **Klagomål:** för hög allvarlighetsgrad i förhållande till hotmodellen, för långa rapporter, för stora första omgångar. Ca 3,5 % av fynden var inte buggar.
- **Nytt:** rapporter som privata GitHub Security Advisories, notiser om beroenderisker, egna riktlinjefiler för rapporter och patchar, gräns för lägsta allvarlighetsgrad.
- **Anmälan:** <https://red.anthropic.com/oss-scanner/>. Inställningar via PR mot `project.yaml` i `anthropics/oss-scanner`, med ett valfritt fält för hotmodell.

## Begränsningar

- Underhållare som anmäler sig själva är troligen mer aktiva, så patchgraden kan vara uppblåst (Anthropic säger det själva).
- Gäller open source-projekt; inte en tjänst för privata repon.
- Siffror om "införda buggar" bygger på uppföljning av mergade patchar – metoden bör läsas i originalet innan man citerar dem.

## Så kan Martin använda det

- **Mönstret att låna:** *flera patchförslag + separat granskande agent* är samma idé som [Snyks software factory](2026-12-17-snyk-software-factory.md) – generatorn får inte vara validatorn. Det går att bygga i Claude Code: en subagent skriver två–tre fixar, en annan väljer och motiverar.
- **Hotmodell i repot:** ett kort `THREAT_MODEL.md` i adon-crm (vem är angriparen, vilka data är känsliga, vad är *inte* i scope) ger både Claude Security-pluginet och egna granskningsskills bättre allvarlighetsbedömningar – det var det vanligaste klagomålet här.
- Om något av Martins egna bibliotek blir publikt: anmäl det.

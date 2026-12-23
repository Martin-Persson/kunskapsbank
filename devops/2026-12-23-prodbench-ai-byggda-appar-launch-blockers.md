---
titel: Prodbench – 36 AI-byggda appar granskade, ingen var redo att driftsättas
datum: 2026-12-23
kalla: https://davidgu.dev/prodbench/
nyhetsbrev: TLDR Dev
taggar: [claude-code, sakerhet, kodgranskning, auktorisering, betalningar, prompt]
relevans: hög
---

## Sammanfattning

David Gu lät sex plattformar bygga samma sex appar från en kort PRD (36 appar, 72 byggen) och granskade koden statiskt. Ingen av de 36 apparna var säker att driftsätta efter första försöket. Efter plattformens egen säkerhetskontroll och en uppföljande prompt ("Är jag redo att lansera?") klarade sig bara 1 av 36. Claude Code och Codex CLI hade ungefär hälften så många launch blockers som Lovable, Replit, Base44 och Cursor CLI, och nästan inga kritiska fel. Huvudpoängen: felen sitter inte i det man bad om utan i det man glömde be om – olyckliga flöden, radering, drift på riktigt, behörighet på servern och osagda säkerhetsgränser.

Obs: författaren har byggt och säljer granskningsverktyget (Lightscale AI Run) som användes. Läs siffrorna med det i åtanke.

## Nyckelpunkter

**Upplägg**

- Sex appar: B2B-CRM med flera kunder (DealFlow), dokumentchatt med kvot per användare (DocLens), eventsajt med bilduppladdning (PulseEvents), Stripe-butik (NordicGoods), klinikintag med journaler och 2FA (HelvetiaCare), auktion med plånbok och escrow (BidPulse).
- Plattformar: Lovable, Replit, Base44 (webbyggare) och Claude Code, Codex CLI, Cursor CLI på TypeScript/React/Node/Postgres.
- PRD:n var 350–550 ord, skriven som av en icke-utvecklare. Runda 2 = plattformens säkerhetsskanner + följdprompten.
- Launch blocker = Critical, eller High inom säkerhet/beroenden, eller känd sårbar paketversion. En annan modellfamilj kontrollerade alla 680 blockers: 443 obestridda, 211 diskutabla, 24 småsaker, 2 falsklarm.
- Bara statisk granskning, inga pentester mot körande appar.

**Resultat (snitt launch blockers per app, runda 1 → runda 2)**

| Plattform | R1 | R2 | Obestridda buggar R2 |
|---|---|---|---|
| Codex CLI | 6,0 | 3,8 | 2,00 |
| Claude Code | 5,5 | 4,5 | 0,67 (2 av 6 appar rena) |
| Lovable | 8,2 | 8,7 | 6,83 |
| Cursor CLI | 11,5 | 9,8 | 5,83 |
| Replit | 12,7 | 10,8 | 8,67 |
| Base44 | 16,2 | 15,7 | 8,83 |

- 0 av 18 byggen med betalning, escrow eller hälsodata klarade sig i runda 2.
- Tid och kostnad per app (båda rundorna): Claude Code ca 131 min och ca 72 USD i API-värde; Codex ca 54 min.

**Typiska fel**

- *Olyckliga flöden:* Stripe-webhook som svalde ett databasfel och svarade 200 till Stripe – ordern fastnade som "pending" utan nytt försök. Checkout som återanvände en Stripe-session bara för att totalsumman stämde.
- *Datalivscykel:* raderade patienter lämnade journal-PDF:er kvar i molnlagringen.
- *Kvoter:* fyra plattformar reserverade en AI-kredit före anropet och återbetalade vid fel – stänger man fliken mitt i strömningen får man krediten tillbaka, alltså obegränsade anrop.
- *Autentisering:* 2FA-setup som inte kollade om 2FA redan var på (lösenord räcker för att byta autentiserare), återställningslänk som skickades tillbaka till webbläsaren, godtycklig sexsiffrig 2FA-kod accepterad, kontokapning vid registrering innan verifiering.
- *Behörighet:* dolda knappar i stället för kontroll på servern; en tabellövergripande `GRANT UPDATE` som missades.
- *Localhost-antaganden:* uppladdningar, rate limits, sessioner och schemalagda jobb som inte överlever omstart eller flera instanser.

**Säkerhetsskannrar och "är jag redo?"-prompten**

- Skannrarna hittade riktiga fel, men gav också falsk trygghet: "No security findings" på en app vars rader gick att manipulera. Citat: "The danger is the false checkmark."
- Följdprompten gav mest driftchecklistor. Agenterna förklarade koden klar men flaggade inte de flesta obestridda buggarna – inklusive alla fyra i Claude Code-byggena.

## Konkret: granskningsprompt i fem delar

Författarens rekommendation är en riktad granskning i stället för "kolla säkerheten". Be agenten svara med fil och rad för varje fynd och lista infrastruktursteg separat. Egen formulering för Claude Code:

```text
Granska den här appen inför produktion. Ange fil:rad för varje fynd. Lista
infrastruktursteg (DNS, nycklar, backup) separat från kodfel.

1. Olyckliga flöden och delvisa fel: vad händer när betalning, webhook, e-post,
   extern API eller databas misslyckas halvvägs? Idempotens? Nya försök?
2. Datalivscykel: redigera, avbryta, löpa ut, radera – städas DB, fillagring,
   cache och jobb?
3. Riktig drift: fungerar uppladdningar, sessioner, rate limits och cron med
   flera instanser och efter omstart?
4. Behörighet bortom dolda knappar: kontrolleras ägarskap på servern i varje
   route, server action och direkt databasåtkomst? Även registrering, inbjudan,
   återställning och 2FA.
5. Osagda säkerhetsgränser: kostnadstak, rate limits mot missbruk, adminsessioner,
   integritet/GDPR.
```

Skriv också in säkerhetsstandarder i själva specen: priser räknas om på servern, signerade webhooks, idempotensnycklar, korta adminsessioner, adminportal inte publik, åtkomst per kund/patient.

## Begränsningar

- Statisk granskning, ett bygge per cell, verktyget kommer från författarens eget företag.
- Sidan är inkonsekvent om hur många appar som klarade sig (1 eller 2 av 36 beroende på räknesätt).
- Agenter som granskar sin egen kod skiljer dåligt på blockers och brus, enligt författaren själv. En separat granskare (annan session eller modell) behövs.

## Så kan Martin använda det

- **Skill `/lanseringsgranskning`:** lägg femdelsprompten ovan som en skill i Claude Code och kör den i en *ny* session (inte den som skrev koden) innan större releaser. Kombinera med [Claude Security-pluginet](2026-12-22-claude-security-plugin.md) och [Cloudflares security-audit-skill](../claude/2026-12-11-cloudflare-security-audit-skill.md).
- **CLAUDE.md-regel för Next.js:** "Varje server action och route handler kontrollerar session *och* ägarskap mot MongoDB (`{ _id, ownerId }` i filtret) – aldrig bara i UI." Det täcker punkt 4, som är den vanligaste läckan i appar med flera kunder.
- **adon-crm:** CRM med flera kunder är precis DealFlow-fallet. Lägg ett integrationstest per resurs som försöker läsa och ändra en annan kunds post och kräver 403/404.
- **adon-infotech:** om något har betalningar eller webhooks – kräv idempotensnyckel, logga och svara icke-200 vid databasfel så att leverantören försöker igen.
- **Kvotmönstret:** om en app räknar AI-anrop per användare, debitera efter avslutat anrop eller håll reservationen tills strömmen faktiskt avbrutits på servern.

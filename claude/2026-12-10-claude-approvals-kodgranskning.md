---
titel: Claude Approvals – hur Anthropic skalade kodgranskning när PR:erna dubblades var 45:e dag
datum: 2026-12-10
kalla: https://claude.dev/blog/our-prs-doubled-every-45-days/
nyhetsbrev: TLDR Dev
taggar: [claude-code, kodgranskning, pr-review, ci, riskklassning, claude-ship]
relevans: hög
---

## Sammanfattning

Anthropic (Mohamed Hegazy, 8 dec 2026) beskriver hur Claude Code-CLI:t och Claude-apparna klarade att antalet mergade ändringar växte över 12 gånger på 23 veckor. Mänsklig granskning var flaskhalsen: folk började "stämpla" varandras PR:er eller lät köerna växa. Lösningen heter **Claude Approvals**: ett deterministiskt system som kör en fast uppsättning kontroller på varje ändring och sedan avgör *vem* som måste godkänna, en människa, Code Review eller en annan signal. Mänsklig uppmärksamhet läggs bara där risken är hög, och reverts används som skyddsräcke.

Kompletterande källa: [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/) (Addy Osmani m.fl., 15 okt 2026). Den beskriver hela "livet för en ändring" och ger en checklista som går att kopiera. Produkten släpps externt som **Claude Ship** (PR Steward + Claude Approvals, beta för Team/Enterprise), enligt [The New Stack](https://thenewstack.io/claude-ship-automated-approvals/).

## Nyckelpunkter

- **Riskklassning per ändring, inte per fil.** Klassificerare känner igen vilken *sorts* ändring som görs i en fil, och en policy läggs ovanpå. Det ersätter grova regler som "hela filen är känslig".
- **Enkelt slog avancerat.** Ett beslutsträd med många faktorer gav hög recall men för många falsklarm. Det som fungerade var att beskriva produkten, dess risker och var fel blir dyra, och sedan låta en modell klassa om ändringen behöver mer mänsklig input. Klassificerarna kalibrerades på historiska data och spelades upp mot ett års PR:er innan de gick i produktion.
- **Risknivåer:**
  - *Låg* (dokumentation, texter, interna funktioner, additiva ändringar bakom feature flag): ingen människa krävs när automatiska kontroller och säkerhetskontroller är gröna.
  - *Medel* (vanliga produktändringar samt känsliga områden som cache, auto-updater och systemprompter): en människa.
  - *Hög*: två människor.
- **Alltid människa** för betalning, användardata, säkerhet, inloggning, credentials, compliance, CI-workflowfiler och allt som ägarna markerat som känsligt.
- Bara betrodda författare får de lättare spåren. En agents godkännande räknas aldrig som en människas, och ett godkännande gäller en specifik commit.
- **Ändrad avsikt kräver nytt godkännande.** Systemet upptäcker om en push ändrar PR:ens avsikt eller form. En granskare kan godkänna med en kommentar och lita på senare pushar som håller sig inom den.
- **Nästlade policyer** per mapp, produkt och organisation, med en standardpolicy överst. Det finns också "break glass" vid incidenter.
- **Granskningen måste konvergera.** En PR gick över 50 rundor automatisk granskning och åtgärd under en natt. Lösningen blev ett tak på 3 rundor, omgranskning av bara den nya diffen och att samma fynd inte upprepas. Andelen PR:er som behövde 5 eller fler rundor föll från 8,9 % till 1,5 %.

## Siffror (självrapporterade)

- Reverts per 1 000 mergade ändringar sjönk från 4,9 (juni) till 1,6 (oktober), samtidigt som antalet merges ökade från 13 362 till 100 788 i månaden.
- I början av november landade 96 % av ändringarna med högst en människa, och ungefär en tredjedel helt utan mänsklig granskning där policyn tillåter det.
- Code Review fångade nära 80 % av verkliga incidenter i eval-setet.
- Medianen för tid till landning för claude.ai-webben gick från 11 h till 4 h.

## Konkret: kommandon, inställningar, exempel

Ändringens livscykel enligt Claude Code-teamet:

1. **Före PR:** Claude kör test, build och lint, och en subagent granskar diffen i ett nytt, rent kontextfönster.
2. **AI-granskning på varje PR:** flera agenter letar buggar parallellt, en andra grupp röstar om varje fynd, och bara fynd med tillräckligt stöd publiceras. Fynden taggas *Important*, *Nit* eller *Pre-existing*. Djupet ställs per repo till Quick, Standard eller Deep.
3. **Säkerhetsgranskning** som kan blockera merge.
4. **Obligatorisk CI.** PR-mallen frågar efter *Testing*, *Risk* och *How to revert*.
5. **Merge queue** som kör om kontrollerna mot senaste main.
6. **Feature flags**, intern utrullning först och en `latest`-kanal före `stable`.
7. **Snabb rollback** och veckovis jour.

Filer i repot:

- `CLAUDE.md`: kort fil med stack, konventioner och mål. Den laddas vid varje granskning.
- `REVIEW.md`: skrivs av kodägarna. Den beskriver vad ett fel är, sätter tak för nits, listar sökvägar att hoppa över och kräver evidens i form av fil och rad.
- `CODEOWNERS` och branch protection för auth, billing, CI, release och installers, med "Dismiss approvals on new commits" påslaget.
- Lokalt finns kommandona `/code-review` och `/security-review`, och i CI Claude Code GitHub Action.

Utvärderingsloopen:

- Incidenter och reverts blir eval-fall, och granskaren poängsätts om varje gång prompt, verktyg eller modell ändras.
- Brus mäts via hur författarna reagerar på kommentarerna: åtgärdat, ifrågasatt, avsiktligt eller ignorerat.

## Begränsningar

- Det finns ännu inga circuit breakers som skärper godkännandekraven automatiskt när revert- eller incidenttalen stiger.
- Upptäckt av fel vilar fortfarande på författaren och jouren.
- Approvals är i beta och fungerar bara på GitHub.
- Nästan 59 % av upprepade granskningsfynd gällde gammal kod, så granskaren hittar ofta gamla buggar snarare än nya.
- Alla siffror är Anthropics egna.

## Så kan Martin använda det

- **Kopiera checklistan till adon-infotech och adon-crm:**
  - Lägg till sektionerna *Testing / Risk / How to revert* i PR-mallen.
  - Skapa en `REVIEW.md` där återkommande review-kommentarer samlas.
  - Lägg `CODEOWNERS` på auth, MongoDB-migreringar, betalning och `.github/workflows/`.
- **Skriv ner risknivåer** i CLAUDE.md, så att Claude Code själv kan föreslå nivå i PR-beskrivningen. Exempel: "Låg = copy/docs/ändring bakom flagga; Medel = vanlig feature; Hög = auth, datamodell i MongoDB, betalning, CI". Börja strikt och lätta på kraven när det finns evidens.
- **Tak på granskningsrundor.** I /kort-flödet: om Claude och granskaren har gått mer än 3 varv, stoppa och be om en ny implementationsidé i stället för fler fixar.
- **Färsk-kontext-granskning före PR:** låt en subagent granska diffen innan PR:en öppnas. Det är billigt och fångar mycket.
- **Mät reverts per 1 000 merges** som enkel kvalitetssignal när teamet släpper in mer AI-genererad kod.

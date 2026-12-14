---
titel: Miro tog bort 12 år av AngularJS på 30 arbetsdagar med kodagenter
datum: 2026-12-14
kalla: https://miro.com/articles/engineering/how-miro-got-rid-of-angular-in-thirty-working-days/
nyhetsbrev: TLDR Dev
taggar: [agenter, migrering, legacy, ci, feature-flags, verifiering, kodgranskning]
relevans: hög
---

## Sammanfattning

Ahmed El Gabri (Senior Staff Engineer, Miro, 23 nov 2026) beskriver hur en enda ingenjör som styrde många kodagenter tog bort AngularJS ur Miros webbklient. AngularJS hade funnits där sedan 2014 (version 1.8.2), trots att ramverket gick ur support i slutet av 2021. Arbetet pågick 1 juli–2 september 2026: 56 mergade PR:er, cirka 30 arbetsdagar, och alla ändringar granskades av författaren. Kodbasen är en TypeScript-monorepo på cirka 7 miljoner rader med ungefär 11 deployer om dagen.

Varför det hade stått still i sex år: React-bryggor lät båda ramverken leva sida vid sida, så inget tvingade bort det gamla. Dedikerade team, tiger teams och konsulter förlorade alltid mot produktplanen. I mitten av augusti, med 130 referenser kvar, hade författaren ett utkast till pitch för två–tre kvartal till med ett eget team. Det skickades aldrig, för två veckor senare var allt borta.

Det intressanta är inte att agenterna skrev koden, utan **ramverket runt dem**: en spärrhake i CI, beroendeordnade uppgifter, adversariell verifiering och feature flags.

## Nyckelpunkter

- **Spärrhaken först ("lås dörren"-PR:en).** En regex-räknare ersattes med en skanner som parsar koden och räknar registreringar per typ (direktiv, komponenter, templates, DI-registreringar, paketimporter). Räkningarna ligger i en JSON-fil i repot. En pre-commit-hook och en CI-kontroll fäller varje ändring som ökar någon siffra, och en lintregel stoppar AngularJS-importer i nya filer. Därefter kunde siffran bara gå nedåt. Två PR:er till tog bort cirka 2 000 rader död kod.
- **Beroendeordning.** Epiken delades i uppgifter i ordningen: kod utan beroenden först, sedan delade tjänster, bryggor, runtime, byggkonfiguration, skannern själv och sist kvarvarande namn.
- **Loop per uppgift:**
  1. Välj en uppgift vars beroenden redan är borta.
  2. Agenten implementerar och öppnar ett utkast till PR.
  3. Människan granskar och säger emot.
  4. En egen skill "barnvaktar" CI (inklusive E2E) tills allt är grönt.
  5. Beteendeförändringar läggs bakom en feature flag med gradvis utrullning.
  6. AngularJS-versionen raderas först när React-versionen har legat på 100 % ett tag.
- **Adversariell verifiering.** 25 agenter kartlade parallellt sex områden (vad som finns och vad som använder det). En andra grupp fick i uppdrag att motbevisa den första. Det fällde 10 av 19 påståenden om att något var "säkert att ta bort", innan någon kod ändrats. Exempel: en hjälpfunktion som patchade metoder på Scope-prototypen i runtime (syns inte i importgrafen), och skannerskript som en blockerande CI-kontroll körde.
- **Dolda sidoeffekter som hittades:**
  - En tom klicklyssnare på en div över hela vyn gjorde att Chromium såg den som touch-mål.
  - Wireframe-widgets ritades om av AngularJS digest-cykel, så en checkbox kunde ändras i datan men inte på skärmen.
  - `@types/angular` laddades via `types` i tsconfig utan import, och att ta bort den bröt fyra orelaterade filer.
- **Feature flags som rollback.** React-versionen skeppades på 0 %, rampades upp i steg och bevakades. Incidentkanalen listade vilken flagga som skulle stängas av, så vem som helst i en annan tidszon kunde stänga av utan revert.
- **E2E-fällan.** E2E-sviten kör med alla flaggor avstängda, så under utrullningen testades den gamla vägen medan kunderna fick den nya. Lösningen var "kanariefågel-PR:er" (aldrig mergade) som tvingar på en flagga och kör hela sviten. Fyra sådana öppnades.
- **Siffror:** 166 → 0 referenser, +19 456 / −27 751 rader (netto −8 295), cirka 1 101 filer. Modellkostnad cirka 14 000 USD, varav författaren uppskattar 80–90 % till migreringen. Över 50 ingenjörer granskade PR:er.
- **Vad som gick fel:** en P3-incident nådde produktion. Den mildrades genom att stänga av flaggan, och en fix var ute tre timmar senare. Agenterna var "confidently wrong" flera gånger. Wireframe-widgets flyttades nästan 1:1 och behöver skrivas om.
- **Förövning:** en migrering från ESLint 7 till Oxlint hade misslyckats med alla modeller tidigare. Med två timmars planering först gick PR:en igenom CI direkt, och lint-tiden sjönk från cirka 11 minuter till cirka 90 sekunder. Författaren kallar det en enda datapunkt.

## Konkret: kommandon, inställningar, exempel

Spärrhake-mönstret i en JS/TS-repo (egen tolkning, inte Miros kod):

```jsonc
// legacy-counts.json – committas i repot
{ "angularDirectives": 41, "angularTemplates": 63, "angularImports": 12 }
```

```bash
# CI-steg: fäll om någon räkning ökat
node scripts/count-legacy.mjs > /tmp/now.json
node scripts/compare-counts.mjs legacy-counts.json /tmp/now.json   # exit 1 om något > baslinjen
```

- Lägg samma kontroll i en pre-commit-hook (t.ex. husky/lefthook) så att agenten får fel lokalt.
- Lägg en ESLint-regel (`no-restricted-imports`) som stoppar det gamla paketet i nya filer.
- Uppdatera baslinjen nedåt i samma PR som tar bort användningar.

Adversariell verifiering som prompt till en andra subagent:

> "Här är en lista med påståenden om att X är säkert att ta bort. Försök motbevisa varje påstående. Leta efter runtime-patchning, dynamiska strängreferenser, CI-skript, tsconfig `types`, globala sidoeffekter."

## Begränsningar

- En migrering i en kodbas. Författaren säger själv att andra siffror kommer att se annorlunda ut.
- Prompterna och CI-barnvaktsskillen publiceras inte.
- "Räknaren på noll" var inte samma sak som klart: runtime-paket, byggkonfiguration, bryggor och skannerns egen CI-kontroll måste också bort.
- Processen var semi-autonom. Människan satte planen, granskade varje ändring och bestämde utrullningen.

## Så kan Martin använda det

- **Spärrhake i adon-crm och adon-infotech.** Välj ett mönster som ska bort (t.ex. gamla `pages/`-routes, en äldre datahämtning, direkta MongoDB-anrop utanför repository-lagret). Skriv ett räkneskript, committa en baslinje-JSON och lägg en CI-kontroll som fäller om siffran ökar. Då kan Claude Code arbeta i små PR:er utan att någon annan PR för in nya förekomster.
- **CLAUDE.md-regel:** "Påståenden om att något är oanvänt eller säkert att radera ska verifieras av en separat subagent som försöker motbevisa dem innan ändringen görs."
- **Feature flag-kanarier:** om E2E-sviten (Playwright) kör med flaggor av, lägg en CI-matris eller en manuell workflow som kör sviten med en flagga påslagen innan utrullning.
- **Skill-idé `/barnvakta-ci`:** en skill som bevakar PR-checkar, läser fel och pushar fixar tills det är grönt. Kombinera med PR-granskningen som Martin redan har.
- Jämför med [Shopifys Rust-omskrivning](2026-12-10-shopify-rust-omskrivning-agentflotta.md), som har samma kärna: en spärrhake (strikt xfail) plus en snabb verifieringsloop.

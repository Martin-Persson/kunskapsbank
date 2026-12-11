---
titel: Tester som data – skydda testkontraktet när AI skriver både kod och tester
datum: 2026-12-11
kalla: https://martinfowler.com/articles/tests-as-data.html
nyhetsbrev: TLDR Dev
taggar: [testning, ai-assisterat, tester-som-data, dsl, customer-tests, kodgranskning, claude-code]
relevans: hög
---

## Sammanfattning

Matteo Vaccari (Thoughtworks Italia) publicerade den 11 november 2026 en lång artikel på martinfowler.com om ett problem som många AI-team redan känner igen: när en kodagent skriver både produktionskoden och testerna går det inte längre att lita på testerna. Agenten refaktorerar gärna tester och kod samtidigt, skriver tester som bekräftar den nuvarande implementationen (buggar inklusive), mockar tungt och producerar så mycket testkod att ingen orkar granska den. I intervjuer med 26 utvecklare i början av 2026 var bristande tillit till AI-skrivna tester ett återkommande tema.

Artikelns tes i tre steg:

1. När AI skriver koden blir utvecklaren dess **kund**.
2. Därför ska **kundtester** (black-box, beteende utifrån) vara det primära kontraktet, inte utvecklartester som testar interna detaljer.
3. Kontraktet ska ligga i **testdata, inte testkod**: varje scenario är indata och förväntad utdata i en tabell eller ett litet testspråk, och en separat, liten testkörare tolkar filerna. Data är svårare för en agent att "råka" skriva om, och en ändring syns direkt i diffen.

Thoughtworks Technology Radar (vol. 35, nov 2026) har tekniken "tests as data over tests as code" i ringen **Assess**: lovande, men ännu inte brett beprövad med AI.

## Nyckelpunkter

- **Fokusera på det som spelar roll.** Behåll testnamn, indata och förväntat utfall. Ta bort all boilerplate. Ett Java-HTTP-test krymper till en YAML-lista med `name`, `request` och `greeting`.
- **Tabeller för tillståndslösa fall.** En tabell visar direkt vilka fall som täcks och vilka som saknas. Regel: varje rad är en tillståndslös operation med indata och förväntat utfall.
- **Tabeller ersätter upprepade Gherkin-scenarier.** Exempel: en behörighetstabell med kolumnerna `role`, `session_state`, `resource`, `expected_result`, `logged`.
- **Strukturerade scenarier för tillstånd.** När något kräver flera steg (logga in, sedan åtkomst) används ett textformat med `GIVEN model:`, `WHEN user:`, `THEN page:` / `THEN model:`. Bakom det finns *parsers* (läser setup och kommandon), *printers* (renderar tillstånd som text så att fel ger en ren diff) och en *sidokanal* för att seeda tillstånd.
- **Separat testkörare.** Testerna ligger i textfiler och tolkas av en relativt liten körare, som AI gärna får skriva. Utvecklaren granskar köraren en gång och testfallen löpande.
- **Föregångare:** Go:s tabelldrivna tester och `go`-kommandots skriptbaserade tester, Fit (Ward Cunningham), Specification by Example, Cucumber/Gherkin och Approval Tests.

## Konkret: kommandon, inställningar, exempel

Rekommenderat arbetssätt (enligt artikeln):

1. Skissa ett exempel på test-DSL:en själv.
2. Låt AI skriva en testkörare för den.
3. Människa och AI fyller på med testfall.

Tabellformat (egen illustration i artikelns stil, för en Next.js-API-route):

```yaml
# tests/data/rabatt.yaml
- name: ingen rabatt under tröskel
  request: { orderTotal: 499, customerType: standard }
  expected: { discount: 0 }
- name: tio procent över tröskel
  request: { orderTotal: 500, customerType: standard }
  expected: { discount: 50 }
- name: partner alltid 15 procent
  request: { orderTotal: 100, customerType: partner }
  expected: { discount: 15 }
```

Körare med Vitest (cirka 15 rader, kan skrivas av Claude):

```ts
// tests/data-runner.test.ts
import { describe, it, expect } from 'vitest'
import { readFileSync } from 'node:fs'
import { parse } from 'yaml'
import { calculateDiscount } from '@/lib/discount'

const cases = parse(readFileSync('tests/data/rabatt.yaml', 'utf8'))

describe('rabatt (tester som data)', () => {
  for (const c of cases) {
    it(c.name, () => {
      expect(calculateDiscount(c.request)).toEqual(c.expected)
    })
  }
})
```

Skydda kontraktet i CI: låt ett jobb flagga PR:er där en agent ändrat filer under `tests/data/` (kräv mänsklig godkännare, t.ex. via CODEOWNERS).

```
# .github/CODEOWNERS
/tests/data/  @martin-persson
```

## Begränsningar

- Tabeller passar bara när indata, setup och utfall är enkla skalära värden. Annars krävs strukturerade scenarier med parser och printer, vilket kostar en del att bygga.
- Kundtester end-to-end kan vara långsamma och flakiga.
- Fit-erfarenheten: om ingen faktiskt skriver tester i formatet blir underhållet en kostnad. Författaren menar att AI ändrar den kalkylen, men Radar klassar det fortfarande som Assess.
- Data är inget bevis på korrekthet. Delar av artikelns senare avsnitt (Approved Logs, Digital Twins, mutationstestning) har bara lästs som sammanfattning; kontrollera mot källan innan du bygger på dem.

## Så kan Martin använda det

- **CLAUDE.md-regel för Navigator och adon-crm:** "Ändra aldrig filer under `tests/data/` utan att fråga. Nya testfall läggs till som nya rader; befintliga rader är kontraktet." Kombinera med CODEOWNERS så att PR-granskningen alltid fångar ändringar i kontraktet.
- **Budget- och kampanjregler i Navigator** (trösklar, kanaler som aktiveras, minsta dagsbudget) är perfekta för tabeller: en rad per budgetnivå och förväntad kanalmix. Det blir lättare att se vilka kantfall som saknas än i en hög `it()`-block.
- **Behörigheter i adon-crm**: en tabell `roll × resurs × förväntat utfall` ersätter många nästan identiska tester och visar luckor direkt.
- **I /kort-flödet:** låt Claude först föreslå nya rader i datafilen (som du godkänner), och först därefter implementera. Då blir testfallen specen, inte en eftertanke.
- Se även [property-based testing](2026-12-10-formella-metoder-property-based-testing.md) och [Ephyra](2026-12-11-ephyra-agentisk-property-based-testing.md) för att låta en agent hitta fall du inte tänkt på.

---
titel: Superpowers-pluginet gjorde starka kodagenter sämre – processinstruktioner vs mål
datum: 2026-12-14
kalla: https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent
nyhetsbrev: TLDR AI, TLDR Dev
taggar: [claude-code, skills, plugins, prompting, claude-md, benchmark]
relevans: hög
---

## Sammanfattning

Superpowers (github.com/obra/superpowers) är ett populärt skill-paket för Claude Code och andra kodagenter. Det tvingar fram ett arbetsflöde där agenten skriver spec och implementationsplan innan den kodar, och lägger mycket tid på dokumentation, tester och granskning. Randal Olson (12 dec 2026) körde 42 verkliga kodärenden genom Codex med och utan Superpowers, med tre modeller av olika styrka (Sol, Terra och Luna).

Resultatet: pluginet **sänkte** lösningsgraden för de starkare modellerna och hjälpte bara den svagaste. Mediankostnad och körtid steg för alla tre. Olsons gissning är att arbetsflödet beskriver för starka modeller hur de ska göra saker de redan kan avgöra själva. Han drar en allmän slutsats om instruktioner:

- Instruktioner som säger **hur** något ska göras begränsar framtida vinster.
- Instruktioner som säger **vad** som ska göras och vad "bra" betyder håller sig när modellerna blir bättre.

## Nyckelpunkter

- **Metod:**
  - 30 ärenden från den svåra delen av Longtail-SWE (ovanligare språk, valda för att starka agenter ibland löste dem och ibland inte).
  - 12 Python/TypeScript/Go-ärenden från SWE-bench-Live.
  - En patch räknades som löst bara om den klarade alla obligatoriska kontroller.
  - Kod och resultat finns i github.com/rhiever/superpowers-benchmark.
- **Lösningsgrad (utan → med Superpowers):**
  - Sol: 65,5 % → 54,8 %
  - Terra: 56,0 % → 53,6 %
  - Luna: 27,4 % → 34,5 %
- **Kostnad:** för Sol steg mediankostnaden per ärende (inklusive subagenter) från 0,75 till 2,19 USD. Mediankostnad och körtid steg för alla tre modellerna.
- **Ingen analys per steg.** Författaren har inte testat varje instruktion för sig och kan inte säga vilka som orsakar försämringen.
- Olson hänvisar också till att Anthropic tagit bort över 80 % av Claude Codes systemprompt utan mätbar förlust på kodevals (inte kontrollerat här).
- Hans råd: "When you upgrade your model, don't assume the instructions and skills you relied on still help." Testa dem igen vid varje modellbyte.

## Konkret: kommandon, inställningar, exempel

Mät samma sak i egen repo (egen skiss):

1. Plocka 10–20 avslutade ärenden med känd lösning och tester som verifierar den.
2. Kör Claude Code headless (`claude -p "<ärendetext>"`) i en ren worktree per ärende, med och utan skillen/pluginet.
3. Mät: tester gröna (ja/nej), tokens/kostnad, tid och antal ändrade filer.
4. Behåll processkills bara där de höjer utfallet för den modell du faktiskt använder.

Formulering i CLAUDE.md:

```markdown
<!-- Föreskrivande (riskerar att bromsa starka modeller) -->
Skriv alltid först en spec, sedan en plan, sedan tester, sedan kod.

<!-- Målstyrt -->
Klart = befintliga tester gröna, nya beteenden har tester,
`npm run typecheck` och `npm run lint` passerar, PR-beskrivningen förklarar varför.
```

## Begränsningar

- 42 ärenden, en harness (Codex) och tre modeller. Antal körningar per villkor och statistiska test anges inte.
- Arbetsflödet testades som helhet, så det går inte att säga vilka delar som hjälper eller stjälper.
- Säger lite om stora uppgifter som rör många filer, där plan-först oftast motiveras.

## Så kan Martin använda det

- **Gå igenom CLAUDE.md och skills i adon-infotech och adon-crm:** ersätt steg-för-steg-processer med tydliga klart-kriterier. Behåll process där den skyddar något, t.ex. "fråga innan migrering mot produktionsdatabasen".
- **/kort-flödet:** överväg att låta planfasen vara valfri för små kort och obligatorisk för kort som rör flera moduler eller datamodellen. Följ hur ofta planen faktiskt ändrar utfallet.
- **Vid modellbyte:** kör en liten jämförelse på några avslutade Trello-kort med och utan dina skills, innan du antar att de fortfarande hjälper.
- Stämmer med [Unhobbling agent harnesses](2026-12-10-unhobbling-agent-harnesses.md): onödiga begränsningar i harnessen kostar mer ju starkare modellerna blir.

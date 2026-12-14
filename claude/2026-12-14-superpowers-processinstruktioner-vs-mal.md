---
titel: Superpowers-pluginet gjorde starka kodagenter sämre – processinstruktioner vs mål
datum: 2026-12-14
kalla: https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent
kalla_last: nej
nyhetsbrev: TLDR AI, TLDR Dev
taggar: [claude-code, skills, plugins, prompting, claude-md, benchmark]
relevans: hög
---

> Originalartikeln gick inte att hämta i den schemalagda körningen. Anteckningen bygger på de två TLDR-sammanfattningarna. Läs originalet innan du drar slutsatser om enskilda instruktioner.

## Sammanfattning

Superpowers (obra/superpowers) är ett populärt plugin/skill-paket för Claude Code och andra kodagenter. Det tvingar fram ett arbetsflöde: skriv spec, gör en plan, skriv tester, och koda först därefter. Randal Olson körde 42 verkliga kodärenden genom Codex med och utan pluginet, på tre modeller av olika styrka (Sol, Terra och Luna i hans namngivning).

Resultatet: pluginet **sänkte** lösningsgraden för de starka modellerna och höjde den bara för den svagaste, samtidigt som kostnad och körtid steg för alla tre. Hans tolkning är att processinstruktioner berättar för starka modeller saker de redan kan lista ut själva, och att **mål håller bättre än föreskrivna steg** när modellerna blir bättre.

## Nyckelpunkter

- Sol (starkast): lösningsgrad 65,5 % → 54,8 %. Mediankostnad per ärende 0,75 → 2,19 USD.
- Terra: 56,0 % → 53,6 %.
- Luna (svagast): 27,4 % → 34,5 %.
- Mediankostnad och körtid steg för alla tre modellerna.
- Testet mätte arbetsflödet som paket; det säger inte vilka enskilda instruktioner som hjälpte eller stjälpte.
- Mätt i Codex, inte i Claude Code. Effekten kan skilja sig mellan harnesses och modeller.

## Konkret: kommandon, inställningar, exempel

Hur man kan mäta samma sak i egen repo (egen skiss):

1. Plocka 10–20 avslutade ärenden med känd lösning och test som verifierar den.
2. Kör Claude Code headless (`claude -p "<ärendetext>"`) i en ren worktree per ärende, med och utan pluginet/skillen aktiverad.
3. Mät: testerna gröna (ja/nej), tokens/kostnad, tid, antal ändrade filer.
4. Jämför per modell. Slå bara på processkills där de faktiskt höjer utfallet.

Skillnad i formulering för CLAUDE.md:

```markdown
<!-- Föreskrivande (riskerar att bromsa starka modeller) -->
Skriv alltid först en spec, sedan en plan, sedan tester, sedan kod.

<!-- Målstyrt -->
Klart = alla befintliga tester gröna, nya beteenden har tester, `npm run typecheck` och `npm run lint` passerar.
```

## Begränsningar

- 42 ärenden, en harness och tre modeller. Inget om hur det ser ut på längre uppgifter med många filer, där plan-först brukar motiveras.
- Kostnadssiffran är en uppskattad tokenkostnad.
- Originalet är inte läst, så metoddetaljer (t.ex. hur ärendena valdes) saknas här.

## Så kan Martin använda det

- **Granska CLAUDE.md och skills i adon-infotech och adon-crm:** stryk steg-för-steg-processer som modellen ändå klarar, och ersätt dem med tydliga klart-kriterier (tester, typecheck, lint, PR-mall). Behåll process där den skyddar något, t.ex. "fråga innan migrering mot produktionsdatabasen".
- **/kort-flödet:** överväg att låta planeringsfasen vara valfri för små kort och obligatorisk bara för kort som rör flera moduler eller datamodellen. Mät hur ofta planen faktiskt ändrar utfallet.
- **Mät innan du installerar populära plugins.** Kör en liten jämförelse på egna avslutade Trello-kort innan ett nytt plugin slås på för hela teamet.
- Stämmer med [Unhobbling agent harnesses](2026-12-10-unhobbling-agent-harnesses.md): onödiga begränsningar i harnessen kostar mer när modellerna blir starkare.

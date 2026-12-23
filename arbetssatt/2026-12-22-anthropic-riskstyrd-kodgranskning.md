---
titel: Anthropic – PR:erna fördubblades var 45:e dag, så granskningen styrs efter risk
datum: 2026-12-22
kalla: https://claude.dev/blog/our-prs-doubled-every-45-days/
nyhetsbrev: Claude Developer Newsletter (december)
taggar: [kodgranskning, pr-review, claude-approvals, code-review, risk, evals, agenter]
relevans: hög
---

Originalet ("Our PRs doubled every 45 days. Here's how code review kept up.", Mohamed Hegazy, claude.dev, 8 dec 2026) lästes i sin helhet i ett nytt försök 23 dec. En första version byggde på andrahandskällor; den är ersatt. Vissa värden fanns bara i diagram och saknas här.

## Sammanfattning

När Claude Code började skriva allt mer av koden fördubblades antalet PR:er för Claude Code och Claude-apparna ungefär var 45:e dag. Mergade ändringar per vecka gick från 3 099 till 38 876 mellan 1 juni och 9 november 2026, mer än 12 gånger. Om varje ändring måste godkännas av en människa blir människor flaskhalsen, och två mönster dök upp: team som stämplade varandras ändringar i Slack, och team som höll emot och byggde upp köer.

Lösningen var att **styra granskningen efter risk**. En enkel LLM-klassificerare delar in ändringar i hög risk (två människor) och lägre risk (en människa plus gröna signaler). Vissa områden kräver alltid människor. Policyn ligger i nästlade filer som team kan överstyra, och en daglig "yttre loop" följer utfallen och justerar klassificerarna.

Resultat (web/desktop, mobil och CLI tillsammans): i början av november gick 96 % av ändringarna in med högst en människa (författaren plus den som godkände sista committen), och ungefär en tredjedel helt utan mänsklig granskning där policyn tillåter. Samtidigt sjönk reverts per 1 000 mergade ändringar med ungefär två tredjedelar medan volymen ökade mer än sju gånger.

## Nyckelpunkter

**Siffror**

| Månad 2026 | Mergade ändringar | Reverts per 1 000 |
|---|---|---|
| Juni | 13 362 | 4,9 |
| Juli | 13 098 | 3,6 |
| Augusti | 30 527 | 2,5 |
| September | 58 235 | 1,6 |
| Oktober | 100 788 | 1,6 |

Fix-forwards räknas inte som reverts. Tillgänglighet senaste tre månaderna: Claude chat API 99,76 % → 99,988 %, Claude Code API 99,82 % → 99,985 %. Claude.ai webb (median, ungefär tre månader tidigare mot början av november): väntan på godkännande 5 h → 2 h, från landning till produktion 11 h → 4 h, första push till produktion 21 h → 8 h. Där bidrar även kontinuerlig deploy, inte bara Approvals. Code Review fångade nära 80 % av de verkliga incidenterna i det interna testsetet i slutet av september (ingen siffra för falsklarm).

**Evals byggda på utfall, inte på granskningskommentarer**
- Testdata från de senaste tolv månaderna: incidenter spårade till ändringen som orsakade dem, publika GitHub-issues som fick många reaktioner, alla reverts, fix-forwards och, för CLI:t, varje misslyckad befordran från canary till stable.
- Skälet: utfall har en enda sanning, medan granskningskommentarer är subjektiva och blir dåliga etiketter.

**Klassificeraren**
- Första försöket var ett beslutsträd med flera dimensioner (riskfyllda filer, allmän riskanalys, ändringen, storlek). Bra recall men dålig precision: för många säkra ändringar flaggades.
- Det som fungerade var en **mycket enklare LLM-klassificerare**. Systemprompten beskriver produkten, var riskerna finns och var fel är dyra att rätta, och frågar om ändringen behöver mer mänsklig input. Den trimmades på historisk data med ett undanhållet testset och spelades upp mot förra årets PR:er innan den slogs på.
- Lägre risk: alla signaler gröna (Code Review, en extra säkerhetsskanning, klassificerare för risk och omfattning), sedan granskar en människa – oftast den som bad Claude skriva ändringen – och klickar merge.
- **Alltid människor:** fakturering, användardata, säkerhet, inloggning, hantering av credentials och sökvägar som omfattas av compliance och branschregler.
- Lågriskändringar har en **monitor** som larmar om målmåtten försämras.

**Designa bort risken**
- När en del av systemet ständigt klassades som högrisk byggdes den om i stället. Exempel: CLI:ts uppstartsväg. En krasch vid start är dyrare än senare buggar, och nästan allt i startvägen gjorde annan kod riskfylld. Startvägen kortades till det minsta nödvändiga och resten fick vanlig felhantering.

**Claude Approvals (beta)**
- Ett deterministiskt system som kör kontroller på varje ändring och bestämmer vem som måste godkänna: människa, Code Review eller annan signal.
- Finkornigt: policyn säger vilka *typer av ändringar* som är tillåtna i en fil, inte bara att filen är känslig.
- **Nästlade policyfiler:** en standardpolicy högst upp, mappar, produkter och team kan överstyra riskklassningen. Ändringar i policy och klassificerare går genom samma centrala process.
- Egna klassificerartyper: *Risk* (hur illa blir det om ändringen är fel?), *Architecture* (invarianter som ska hållas), *Decisions* (kräver ett beslut i PR:en en människa?), *Break glass* (incidenthantering som lättar på reglerna).
- **Ny push på samma PR:** systemet avgör om avsikten eller formen ändrats tillräckligt för nytt godkännande. Man kan godkänna, kommentera vad som ska ändras, och PR:en landar om ändringarna håller sig inom kommentarerna och inte tillför risk.
- Säkerhetsteamet använder en variant för att snabbspåra stora mängder sårbarhetsfixar.
- Inga exempel på policyfilernas format visas i artikeln.

**Code Review och PR Steward**
- Code Review hoppar över utkast, kommenterar mönster i stället för varje förekomst, fokuserar på viktiga problem (inte petitesser eller gamla fel), och senare rundor tittar bara på nya ändringar utan att öppna stängda fynd igen. Kodstandarder förtydligades så att modellen gör rätt första gången.
- PR Steward (beta) tar hand om merge-konflikter och fallerande tester åt författaren, väntar när main är trasig och godkänner eller mergar aldrig själv.

**Yttre loop, dagligen:** gå igenom utfall (incidenter, buggar, reverts, tillförlitlighet, stoppade canaries), kör evals mot baslinjer ("en missad baslinje betyder att något ska undersökas") och uppdatera klassificerarna.

**Det som gick fel**
- Beslutsträdet: för låg precision.
- En gemensam policy för olika produkter (CLI, desktop, API, backend) blev antingen för strikt eller för slapp; löstes med policy per mapp/produkt.
- Förtroendet släpade efter verktygen: när ändringar utan mänskligt godkännande var tillåtna begärde folk ändå granskning och blockerade sina egna ändringar. Förtroende fick byggas som ett eget arbete.

## Konkret: kommandon, inställningar, exempel

En klassificerarprompt i artikelns anda (egen formulering, inte från artikeln):

```text
Produkt: adon-crm, ett CRM för [kundtyp] byggt på Next.js och MongoDB.
Där riskerna finns: inloggning och sessioner, behörigheter per organisation,
kunddata (personuppgifter), fakturering, migreringar av MongoDB-scheman, CI/CD.
Var fel är dyra: dataläckor mellan organisationer, förlorad kunddata, trasig inloggning.

Här är diffen och PR-beskrivningen. Behöver ändringen mer mänsklig granskning
än författaren? Svara i JSON: {"risk": "hög"|"lägre", "skal": "<en mening>"}.
Svara "hög" om ändringen rör något av områdena ovan, även indirekt.
```

Starta med en enkel testmängd av *egna utfall*: lista PR:er som ledde till revert, hotfix eller buggrapport det senaste året, och kontrollera att klassificeraren skulle ha satt "hög" på dem (recall) utan att flagga nästan allt (precision).

Utan Claude Approvals kan grunden byggas med GitHubs egna verktyg: `CODEOWNERS` + branch protection för högrisksökvägar (två granskare), och en workflow som kör klassificeraren och sätter en etikett `risk:hög` / `risk:lägre` på PR:en.

## Begränsningar

- Skalan är en stor organisation med egna verktyg (Approvals och PR Steward är beta, Code Review kräver Team/Enterprise). Det som går att flytta är principerna.
- Exakta definitioner av "gröna signaler" och policyfilernas format saknas.
- Inget sägs om rollback-rutiner eller feature flags; canary nämns bara för CLI:t.
- Alla siffror är Anthropics egna om det egna teamet.

## Så kan Martin använda det

- **Börja med listan över områden som alltid kräver människor**, en för adon-infotech och en för adon-crm. I adon-crm: kunddata, behörigheter per organisation, inloggning, fakturering, migreringar. Lägg den i CLAUDE.md och i `CODEOWNERS`.
- **Bygg en liten utfallsbaserad testmängd** av gamla reverts och hotfixar innan någon klassificerare får styra. Det är samma tanke som i [evals-anteckningen](../testning/2026-12-22-ai-evals-tio-begrepp.md): mät på egna utfall, inte på benchmarks eller åsikter.
- **Prova klassificeraren i "skuggläge"**: låt den bara sätta en etikett på PR:er i några veckor och jämför med vad som faktiskt gick fel. Släpp på kraven först när precisionen är godkänd.
- **Låt risk driva arkitekturen**: om samma modul ständigt hamnar i "hög", överväg att isolera den (som Anthropic gjorde med CLI:ts startväg), t.ex. bryta ut behörighetskontrollen i adon-crm till ett litet, vältestat lager.
- **Följ förtroendet som ett eget mått**: tid till godkännande och tid till produktion, inte bara antal buggar.
- Relaterat: [Claude Approvals](../claude/2026-12-10-claude-approvals-kodgranskning.md), [Warps merge-risk-skill](2026-12-21-laget-for-agentic-engineering-merge-risk.md), [Agent-PR:er efter merge](../testning/2026-12-18-agent-pr-efter-merge.md), [Claude Security-pluginet](../devops/2026-12-22-claude-security-plugin.md).

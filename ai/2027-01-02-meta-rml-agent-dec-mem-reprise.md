---
titel: Meta RML-Agent – DEC-MEM och REPRISE, så att agenter inte dömer en idé på ett enda misslyckat försök
datum: 2027-01-02
kalla: https://github.com/facebookresearch/rml-agent
kalla_last: nej
nyhetsbrev: TLDR AI (via "Värt att kolla senare" 2027-01-01)
taggar: [agenter, minne, experiment, felsokning, flaky-tester, ml-forskning, meta]
relevans: medel
---

Repot lästes inte direkt. Anteckningen bygger på två källor:
- DEC-MEM-artikeln på arXiv, [2612.14007](https://arxiv.org/pdf/2612.14007) (Yinhan He m.fl., University of Virginia, Meta och Nokia). Ungefär 30 % lästes ordagrant, bland annat problemet, metoden och Tabell 1. Resten kom som en sammanfattning från hämtverktyget.
- [explainx.ai:s genomgång](https://explainx.ai/blog/meta-rml-agent-dec-mem-reprise-ml-research-agents-false-negatives-lucky-wins-december-2026) (andrahandskälla, 31 dec 2026) för repot, REPRISE och installationen.

Kontrollera mot repots README innan du bygger vidare.

## Sammanfattning

När en agent testar idéer (en ML-hypotes, en fix, en optimering) brukar den lära sig av utfallet: misslyckat betyder dålig idé och lyckat betyder bra idé. Metas repo *rml-agent* visar att ett enda försök kan lura åt båda hållen:

- **Falskt negativ**: en bra idé misslyckas av ett tråkigt skäl (fel i koden, för lite beräkningstid, fel mått). Agenten stryker den och kommer aldrig tillbaka. Artikeln kallar det **"false-negative lock-in"**.
- **Turvinst**: en svag idé vinner på en gynnsam slumpfrö och behålls.

Repot innehåller två metoder. **DEC-MEM** ("deconfounded memory") hanterar misslyckandena. **REPRISE** hanterar vinsterna.

## Nyckelpunkter

**Fyra orsaker till ett misslyckat försök** (artikeln):
1. Hypotesen är fel (HYP).
2. Implementationen eller testriggen är trasig (HNS).
3. Beräkningsbudgeten räckte inte (CPT).
4. Utvärderingsmåttet passar inte (MSN).

**DEC-MEM i tre steg**
1. **Tillskriv orsak.** Läs körloggen med detektorer. Appendixet listar åtta, bland annat out-of-memory, timeout, NaN i loss, shape-fel, tomma features, degenererade prediktioner och identiska utdatafiler. Kör sedan billiga **kontrafaktiska prober**: byt till en verifierat korrekt implementation, kör med skalad budget eller poängsätt med ett annat mått. Prober väljs efter förväntad riskminskning per kostnad. Startantaganden (priors): 0,40 hypotes, 0,30 rigg, 0,20 beräkning, 0,10 mått.
2. **Spara med orsak.** Hypotesen sparas ihop med orsak och belägg. Är felet riggen sparas en procedurfix och tilltron sänks inte. Vid budget- eller måttfel behålls hypotesen för nytt försök. Den kastas först när tilltron är låg *och* det finns negativa belägg under flera olika kombinationer av uppgift, modell, budget och mått. Artikeln: *"We discard a hypothesis conservatively."*
3. **Hämta med utforskning.** Halva hämtbudgeten går till idéer med hög relevans och tilltro. Andra halvan går till osäkra eller lite prövade idéer, så att misstänkta falska negativ testas igen.

**REPRISE** (andrahandskällan): kör lovande vinnare igen på nya slumpfrön och skicka bara in en vinnare som håller. Att välja bästa av flera brusiga körningar ger annars en uppblåst poäng.

**Resultat (Tabell 1, DeepSeek-v4-pro, samma antal episoder)**

| Metod | Lock-in-andel (lägre bättre) | Orsaks-F1 | Kumulativ vinst |
|---|---|---|---|
| DEC-MEM | 0,392 ± 0,190 | 0,375 | 0,396 |
| Inget minne | 0,436 | 0,100 | 0,201 |
| Reflexion | 0,452 | 0,103 | 0,266 |
| AIDE | 0,891 | 0,103 | 0,389 |
| ReasoningBank / Mem0 / ExpeL | 1,000 | ~0,1 | – |

Den tydligaste vinsten är att DEC-MEM kan säga *varför* något misslyckades (F1 0,375 mot ca 0,10). De vanliga minnesmetoderna (Mem0, ExpeL, ReasoningBank) låste in **alla** falska negativ. Att DEC-MEM slår "inget minne" på lock-in ligger dock inom spridningen. Utan utforskningsdelen i hämtningen steg lock-in till 0,790.

Uppsättning: åtta uppgifter från MLE-bench Lite, 12 hypoteser per uppgift (hälften giltiga), 30 episoder, 10 frön, tre modeller. 30 % av körningarna fick planterade riggfel.

## Konkret: kommandon, inställningar, exempel

Enligt andrahandskällan:

```bash
git clone https://github.com/facebookresearch/rml-agent.git
cd rml-agent
pip install -e decmem && cd decmem && make test
# Egen integration: implementera ProbeEnvironment i attributor.py (se ResearchEnv)

pip install -e reprise
# REPRISE kräver MLS-Bench på en låst commit (1bf379153e36) och en modellserver
python -m reprise.run search --mlsbench <sökväg> --task <uppgift> \
  --base-url http://localhost:8000/v1 --model <modell> --gpu-budget-seconds <n>
```

Artikelns egen kod ligger enligt abstract på `github.com/YinhanHe123/ICLR2027-Deconfounded-Memory-Mechanism`.

## Begränsningar

- Licens **CC BY-NC 4.0**, alltså bara icke-kommersiellt bruk. Idéerna kan användas, koden inte i kundprojekt.
- Repot hade två commits. DEC-MEM:s effekttabell saknades i repot, så resultaten går inte att återskapa därifrån. REPRISE-artikeln var inte publicerad.
- REPRISE är bara kopplat till MLS-Bench. MLS-Bench ligger på ett personligt GitHub-konto, inte hos facebookresearch, så kontrollera ursprunget.
- REPRISE kör agentgenererad kod utan sandlåda. Kör i container.
- Orsakslistan är grov. Budgetorsaken känns dåligt igen (recall 0,416). Måttorsaken förekom nästan aldrig i data **(sammanfattning)**.
- Priors är handsatta och passar kanske inte andra domäner.

## Så kan Martin använda det

Poängen är mönstret, inte ML-forskningen. Samma fälla finns när en agent felsöker eller prövar fixar i Next.js/MongoDB-kod:

- **Flaky tester och CI.** Innan en agent drar slutsatsen "fixen fungerade inte" ska den utesluta riggen: timeout, MongoDB-container som inte startat, port upptagen, fel miljövariabel, cachad build. Det är samma som orsak 2 och 3. En regel i CLAUDE.md för adon-infotech och adon-crm kan vara: *"Om ett test misslyckas efter en ändring: läs felet och avgör först om det är testmiljön (timeout, anslutning, seed-data) eller koden. Kör om en gång innan du kastar ändringen."*
- **Turvinster i prestanda.** En optimering som bara var snabbare i en körning ska mätas igen. Be Claude köra benchmarken minst tre gånger och rapportera spridningen innan den påstår förbättring (REPRISE-tanken).
- **Logga orsak, inte bara utfall.** Om Martin låter Claude föra en "prövat och förkastat"-lista (t.ex. i ett kort i /kort-flödet eller i en anteckning i repot) ska varje rad ha skälet och beviset. *"Förkastad: index på `customerId` – p95 oförändrad, mätt 3 gånger"* är bättre än *"funkade inte"*.
- **Detektorlistan som checklista.** De åtta detektorerna (OOM, timeout, NaN, shape-fel, tomma features, degenererade prediktioner, konstiga datauppdelningar, identiska utdatafiler) går att översätta till en felsöknings-skill: tomt svar från API, identisk output före och efter ändring, tom collection, felaktig seed.
- Kopplar till [blind granskning](../claude/2027-01-01-blind-granskning-flera-agenter.md): båda handlar om att inte låta ett enda intryck avgöra.

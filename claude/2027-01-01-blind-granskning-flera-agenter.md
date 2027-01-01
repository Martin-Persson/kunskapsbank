---
titel: Blind granskning först – flera AI-granskare hittar mer när de inte ser varandras fynd
datum: 2027-01-01
kalla: https://blog.jyotiska.in/i-shut-down-my-agent-swarm-harness/
nyhetsbrev: TLDR AI
taggar: [subagenter, kodgranskning, multi-agent, code-review, verifiering, claude-code]
relevans: hög
---

Läst: *I built and shut down an agent swarm harness (and then pivoted)* av Jyotiska (blog.jyotiska.in, 31 dec 2026). Repot som inlägget länkar till (github.com/jyotiska/chorus) kunde inte läsas. Obs: det finns ett annat, orelaterat projekt med samma namn, `Chorus-AIDLC/Chorus` (en Next.js-baserad harness för kodagenter med stöd för Claude Code, AGPL-3.0). De är inte samma sak.

## Sammanfattning

Författaren byggde under sex veckor "Chorus", en harness där många LLM-agenter samarbetar. Först handlade det om att lösa uppgifter tillsammans, sedan om att bygga kod i svärm. Den 10 december arkiverade han hela kodsvärmen och raderade nästan 10 000 rader. Han pivoterade till något smalare: flera agenter som **granskar dokument oberoende av varandra** innan de jämför.

Skälet till nedläggningen är tre felmönster som han mätte i sina egna loggar:

1. **Drift:** en session gjorde 2 379 anrop och 0 commits.
2. **Förhastad enighet:** gruppen blev överens om ett fel svar, och LLM-domaren gav ändå 20/20 i samarbetspoäng.
3. **Loopar:** 3 723 anrop och fortfarande i planeringsfasen.

Han argumenterar som för distribuerade system: delade skrivningar (kod) kräver lås och konfliktlösning, så en kapabel agent med hela diffen vinner oftast. Flera oberoende granskare lönar sig för läsintensivt arbete över många filer, där fynd kan kontrolleras billigt.

## Nyckelpunkter

**Experimentet (240 sessioner, 30 293 API-anrop, temperatur 0.2):**
- Tre upplägg: en ensam agent (*Solo*), ett råd med öppen chatt där alla ser allt (*Open-Chat*), och ett strukturerat råd där varje specialist först läser ensam (*Blind Structured*).
- Fyra modeller och fyra dokumentsamlingar med totalt 38 planterade fel (bland annat investeringsunderlag, en klinisk studie och en försäkringspolicy på fem dokument).
- Träffsäkerhet (recall): blind 96,6 %, öppen chatt 94,9 %, ensam 91,1 %. Det blinda rådet var också 24 % snabbare än öppen chatt (261 mot 341 sekunder).
- I de svåraste granskningarna med många tabeller: blind 94,6 % mot ensam 84,7 %.
- Ett listigt faktureringsfel (en årsomräknad överdebitering för Q4) hittades 19 av 20 gånger av det blinda rådet och 9 av 20 gånger av en ensam agent.
- Ett blint råd med en billig Flash-modell kostade 0,072 dollar per körning och gav 97,3 % recall. En dyr resonerande modell ensam kostade 0,078 dollar och gav 96,7 %. Hans slutsats: *"Architecture beat model price."*

**Fyra designregler i den nya versionen:**
1. **Blind först.** Steg 1: varje specialist läser ensam utan att se de andra. Först i steg 2 korsförhörs fynden.
2. **Inget citat, inget fynd.** Varje fynd måste citera källan ordagrant. Ett vanligt Python-skript kontrollerar citatet, och fynd utan giltigt citat underkänns.
3. **Oenighetskarta i stället för tvingad enighet.** Olösta meningsskiljaktigheter visas i stället för att slås ihop.
4. **Lokalt först.** Filer tolkas lokalt, och i läget `air_gapped` blockeras utgående verktyg.

## Konkret: kommandon, inställningar, exempel

Mönstret går att bygga direkt i Claude Code med subagenter, utan Chorus:

```markdown
<!-- .claude/commands/blind-review.md -->
Granska diffen mot main i två steg.

Steg 1 (blint): starta tre subagenter parallellt, var och en med EN lins:
- säkerhet (auth, injektion, hemligheter, behörighetskontroller i API-routes)
- data (MongoDB-frågor, index, transaktioner, migreringar, null-fall)
- beteende (React-state, felhantering, kantfall, tester som saknas)
Ge dem INTE varandras resultat. Varje fynd ska ha fil, rad och ett
ordagrant citat av den kodrad det gäller.

Steg 2 (jämför): läs alla tre listorna. Stryk fynd vars citat inte finns
i diffen (kontrollera med grep). Lista överens-fynd, unika fynd och
oenigheter separat. Slå inte ihop oenigheter.
```

Citatkontrollen kan göras med ett litet skript i en hook eller i steg 2: `grep -F "<citat>" <fil>` och underkänn om det inte matchar.

## Begränsningar

- Det är författarens eget benchmark utan granskning och utan publicerat dataset. Felen planterades av honom själv, och han definierar själv precision och recall.
- Skillnaden mot öppen chatt är bara 1,7 procentenheter. Antal körningar per upplägg anges inte, och inget signifikanstest redovisas.
- 19/20 mot 9/20 gäller ett enda planterat fel.
- Experimentet gäller dokumentgranskning, inte kodgranskning. Överföringen till PR-review är Martins egen tolkning, men argumentet (läsintensivt arbete, fynd som går att kontrollera) passar kod bra.
- Författaren säger själv att råd inte lönar sig där en enda modell redan ligger runt 99 %.

## Så kan Martin använda det

- **PR-review i adon-infotech och adon-crm:** bygg kommandot ovan som `/blind-review`. Tre subagenter med var sin lins, utan delad kontext, och sedan en jämförelse. Det passar ihop med [Claude Approvals](2026-12-10-claude-approvals-kodgranskning.md) och [OpenAI:s code review-agent](../devops/2026-12-24-openai-code-review-agent.md).
- **"Inget citat, inget fynd" som CLAUDE.md-regel** för all granskning: *Varje granskningsfynd ska citera den exakta kodraden. Fynd utan citat räknas inte.* Det minskar påhittade fynd och gör det snabbare att verifiera.
- **Låt inte agenterna skriva kod i svärm.** Det stämmer med [delat tillstånd-anteckningen](../devops/2026-12-31-parallella-kodagenter-delat-tillstand.md): en agent skriver, flera läser.
- **Billig modell i flera exemplar kan slå en dyr modell.** Testa granskningssubagenterna på Haiku eller Sonnet i stället för Opus och jämför träffarna på några gamla PR:er med kända buggar.
- **Visa oenigheter i PR-kommentaren** i stället för en sammanslagen dom. Det hjälper människan som granskar att se var agenterna var osäkra.

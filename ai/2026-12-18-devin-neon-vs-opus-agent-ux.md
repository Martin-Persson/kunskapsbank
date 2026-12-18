---
titel: Devin – Neon mot Opus, att mäta agentens beteende som lagkamrat
datum: 2026-12-18
kalla: https://devin.ai/blog/neon-vs-opus
nyhetsbrev: TLDR AI
taggar: [kodagenter, utvärdering, modellval, devin, claude-opus, gemini]
relevans: medel
---

## Sammanfattning

Cognition (Devin) har jämfört Googles Gemini 4 Neon med Claude Opus 5.5 i sin egen harness. Modellerna har liknande poäng på kodbenchmarks, men i produktion skiljer de sig i **hur de beter sig som lagkamrater**: om de håller sig inom uppdraget, tar sig förbi hinder och berättar vad de gjort. Neon gav färre frustrerade användare och färre klagomål på att agenten gick utanför uppdraget. Opus var bättre på att verifiera sitt arbete och på frontend/UI.

Cognitions egen poäng är att Neon "isn't writing better code": väl öppnad mergas en PR lika ofta med båda modellerna. Skillnaden ligger i arbetssättet, och den syns mest i asynkrona flöden där användaren inte följer varje steg.

## Nyckelpunkter

**Metod**
- A/B-test på Devin-sessioner utanför enterprise: sessioner där Opus normalt hade valts skickades slumpmässigt till Neon.
- Signaler per session: metadata (mergad PR, sessionslängd) plus signaler som en LLM-domare bedömde i aggregat (`completed`, `user correction`, `scope overreach`, `blocked externally`, frustration, underleverans).
- Repriser: samma beslutsögonblick kördes om "dussintals" gånger per modell med samma verktyg och utan tidigare kontext.

**Resultat (relativ förändring från Opus 5.5 till Neon)**

| Signal | Förändring |
|---|---|
| Uttalad frustration | −9,4 % |
| Användaren rättar agenten | −7,5 % |
| Klagomål på att gå utanför uppdraget | −22,1 % |
| Klagomål på underleverans | −17,3 % |
| Slutförd | +4,8 % |
| Blockerad externt | −10,3 % |
| Mergad PR | +4,4 % |
| Bot-sessioner: upprepade instruktioner | −25,1 % |
| Bot-sessioner: påminnelser om status | −12,3 % |

**Konkreta beteendeskillnader i repriserna**
- *Hålla sig inom uppdraget:* med "hjälp till att landa fixen" och ett godkännande lade Opus PR:en i merge-kön i 10 av 10 körningar. Neon frågade först i 8 och väntade i 2. Opus behövde en uttrycklig regel, Neon inte.
- *Ta sig förbi hinder:* när CI-loggarna hade gått ut reproducerade Neon mypy-kontrollen lokalt i 12 av 12 körningar. Opus bad om lov i 9 av 12.
- *Kommunikation:* efter en merge uppdaterade Neon ärendet i 6 av 6 körningar. Opus gjorde det i 0 av 6 och slutade tyst i 5 av 6.
- *Verifiering (Opus bättre):* Opus körde pre-commit-hooks oombedd i 12 av 12 körningar, Neon i 3. Opus kör lokala tester 28 % oftare.
- *UI (Opus bättre):* Neon gjorde snabbt ett första utkast, men användarna fick iterera mer. Opus fångade layout- och stilfall själv.

**Slutsatser**
- Benchmarks mäter isolerad kodförmåga. Produktion mäter också lagkamratsbeteende.
- Cognition utforskar att välja den användarvända modellen för UX och arbetssätt, och låta den delegera till andra modeller.
- I asynkrona flöden behöver användaren ett spår av vad som hänt och vad som pågår.

## Konkret: kommandon, inställningar, exempel

Mätmetoden går att låna i liten skala:

1. **Objektiv metadata:** mergad PR ja/nej, antal commits efter första review, sessionslängd.
2. **Bedömda signaler:** låt en LLM-domare gå igenom sessionsloggar och tagga `scope_overreach`, `user_correction`, `silent_stop`.
3. **Beteenderäkning:** hur ofta du upprepar en instruktion eller frågar "hur går det?".
4. **Repriser:** kör samma kort/prompt flera gånger från samma utgångsläge och räkna beteendet (t.ex. "körde agenten testerna utan att bli ombedd?").

Exempel på CLAUDE.md-regler som täcker Opus svagheter enligt studien (egen formulering):

```markdown
- Merga aldrig, och lägg inte PR:er i merge-kö, utan att jag uttryckligen ber om det.
- Om en kontroll inte går att läsa (t.ex. utgångna CI-loggar), försök reproducera den lokalt innan du frågar mig.
- Avsluta alltid med en kort status: vad som är gjort, vad som återstår, vad du väntar på.
```

## Begränsningar

- Bara relativa förändringar redovisas. Inga absoluta nivåer, urvalsstorlekar, konfidensintervall eller validering av LLM-domaren.
- Cognition har egenintresse i sin produkt och sitt modellval.
- Resultaten gäller Devins harness och verktyg. Claude Code med egna CLAUDE.md-regler kan bete sig annorlunda.

## Så kan Martin använda det

- **CLAUDE.md-reglerna ovan** passar direkt i /kort-flödet för adon-infotech och adon-crm: ingen merge utan uttrycklig order, reproducera lokalt i stället för att fråga, och alltid en avslutande status. Det är precis de beteenden som skilde modellerna åt.
- **Utnyttja Opus styrka:** att Opus kör hooks och tester självmant och fångar UI-detaljer passar bra för React/Next.js-gränssnitt. Behåll den för frontend-kort.
- **Mät ditt eget flöde lätt:** när navigator-kortflödet granskar svar från Claude Code, för en enkel räkning av "fick jag upprepa mig?" och "gick den utanför kortet?". Efter några veckor vet du vilka regler som behövs.
- Kopplar till [samarbete slår routing](2026-12-15-samarbete-slar-routing-perplexity.md) och [agentteam i Anthropic](../claude/2026-12-16-agentteam-skalning-anthropic.md).

---
titel: CLAUDE.md testad – bara regler som koden döljer gör skillnad – och 5 misstag som förstör prompt-cachen
datum: 2026-12-15
kalla: https://tabishapps.com/blog/claude-md-file-test/
nyhetsbrev: Hittad via sökning (TLDR Dev-länk till tabishapps.com)
taggar: [claude-code, claude-md, prompt-caching, kostnad, subagenter, best-practice]
relevans: hög
---

Två artiklar från tabishapps.com lästes: <https://tabishapps.com/blog/claude-md-file-test/> (publicerad 5 dec, uppdaterad 12 dec 2026) och <https://tabishapps.com/blog/prompt-caching-coding-agents/> (17 nov, uppdaterad 12 dec). De hittades när en artikel från samma sajt i TLDR Dev söktes upp.

## Sammanfattning

**CLAUDE.md-testet:** Ett litet Python-projekt med husregler (belopp i hela ören, ett REGISTRY för nya funktioner, felkoder i docs, auditpost för varje ändring, en fil märkt "ändra inte"). Tre uppsättningar: ingen CLAUDE.md, en autogenererad och en handskriven med nio korta regler. Varje körning var en ny Haiku-subagent.

- Omgång 1 (regler som syns i koden): alla 12 körningar fick full pott. Filen gjorde ingen skillnad.
- Omgång 2 (tre dolda ekonomiregler, t.ex. att återbetalningar över 50 000 öre kräver `approval_id`): ingen fil och autogenererad fil fick 7/10 och klarade 1 av 4 regler. Den handskrivna fick 10/10 och klarade alla, till ~5 % fler tokens.

Slutsatsen: värdet ligger i reglerna som bara finns i folks huvuden. Den autogenererade filen (~400 ord) var korrekt men upprepade bara det koden redan visar.

**Prompt-caching:** Kodagenter skickar hela konversationen vid varje varv. Prefix-cachen återanvänder arbete bara fram till första token som skiljer sig. I testet (lokal modell via MLX) lästes 10 275 tokens utan cache, 2 513 med cache när ett nytt varv lades till, och 10 244 när en tidsstämpel ändrades i systemprompten (bara de första 32 tokens matchade).

## Nyckelpunkter

Vad som hör hemma i CLAUDE.md:

- Affärsregler och beslut som inte syns i koden.
- Filer som inte får ändras.
- Det enda kontrollkommandot som måste gå igenom innan agenten säger att den är klar.
- **Inte** sådant agenten ser i koden ändå. Varje rad kostar tokens i varje körning.
- Testa egna rader: ge agenten en uppgift med en dold regel, med och utan raden. Blir resultatet lika gör raden inget.

Fem misstag som förstör prompt-cachen:

1. **Värden som ändras per varv i systemprompten** (klockslag, git status, "varv 14 av 40"). Lägg sådant i ett nytt meddelande sist.
2. **Byta effort/resonemangsnivå mitt i sessionen**; vissa mallar skriver in den i första systemblocket.
3. **Lägga till verktyg högt upp i verktygslistan**; allt efter måste läsas om.
4. **Stora verktygsresultat** (3 000 rader när 40 behövdes) som följer med i varje senare anrop. Sök först, läs radintervall.
5. **Tyst trunkering**: visar ett verktyg 100 av 640 rader utan att säga det kan modellen ändra kod den aldrig sett. Skriv ut en markör.

## Konkret: kommandon, inställningar, exempel

Exempel på bra CLAUDE.md-rader (i testets anda):

```markdown
## Regler som inte syns i koden
- Belopp lagras alltid i öre (heltal), aldrig float.
- Återbetalningar över 50 000 öre kräver approval_id.
- Rör aldrig lib/legacy/*.
- Klar = `npm run check` (typecheck + lint + test) går igenom.
```

Trunkeringsmarkör i egna MCP-verktyg:

```ts
return {
  content: [{ type: 'text', text: lines.slice(0, 100).join('\n') +
    `\n[visar rad 1–100 av ${lines.length}; sök eller be om ett annat intervall]` }],
};
```

Checklista för sessioner: inga datum, tider, git status eller sökvägar i systemprompten; välj modell, effort och verktyg vid start; börja om eller `/compact` i långa sessioner; läs med sökning och radintervall; säg alltid när utdata är trunkerad; ge subagenter en kort brief i stället för hela historiken.

## Begränsningar

- CLAUDE.md-testet: litet projekt, en liten modell, två körningar per uppsättning, och filen lästes på uppmaning i prompten i stället för att laddas automatiskt av Claude Code. Omgång 2 var byggd så att filen skulle spela roll.
- Cache-testet gjordes med en lokal modell (Gemma 3 12B via MLX), inte Claude. Principerna gäller generellt men siffrorna är inte Claude-specifika.

## Så kan Martin använda det

- **Rensa CLAUDE.md i adon-infotech och adon-crm:** stryk det som koden redan visar (mappstruktur, ramverk) och lägg till de outtalade reglerna: datamodellsregler i MongoDB, vad som inte får röras, och ett enda "klar"-kommando.
- Kör testets metod på en regel i taget: be en subagent lösa en uppgift med och utan raden.
- **Egna hooks och MCP-servrar:** se till att `SessionStart`-hooks inte skriver in klockslag eller git status i något som hamnar i början av kontexten varje varv, och att egna verktyg trunkerar med markör.
- Hänger ihop med [Superpowers: mål i stället för process](2026-12-14-superpowers-processinstruktioner-vs-mal.md) och [Samarbete slår routing](../ai/2026-12-15-samarbete-slar-routing-perplexity.md).

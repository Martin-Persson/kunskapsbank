---
titel: Kent Beck – flow kräver korta agentturer
datum: 2026-12-21
kalla: https://newsletter.kentbeck.com/p/human-need-flow
nyhetsbrev: Refactoring
taggar: [flow, arbetssatt, claude-code, prompting, matning]
relevans: medel
---

## Sammanfattning

Kent Beck (8 dec 2026) menar att dagens AI-verktyg optimeras för mer arbete per tur, även när väntan förstör koncentrationen. Han trodde först att flow var priset man betalar, men vill nu pröva om det går att behålla. Hela inlägget lästes, utan betalvägg. Det hör ihop med [mastery-inlägget](2026-12-17-kent-beck-mastery-ai.md) i samma serie.

## Nyckelpunkter

- **Trösklar:** 0,1 s känns omedelbart, 1 s håller dig kvar, 10 s gör att du lätt tappar tråden, 1 min och du scrollar.
- **Fyra saker att följa**, som konsekvenser och inte mål:
  - turens längd (ska ner)
  - hur mycket systemet väntar på människan i stället för tvärtom
  - spridningen, inte bara snittet
  - andelen frågor från agenten som var värda att ställa
- **Varning för Goodharts lag:** kortare turer får inte köpas med dummare frågor.
- **Vänd invändningen till ett mål:** "det går inte eftersom X" blir "när X är löst kan vi".

## Konkret: experimentet

Instruktionen han föreslår: "Never take a turn longer than X." Resten är att agenten vid överskridet tak ska stanna, slänga halvfärdigt arbete och be om hjälp. Han anger inget värde på X.

Egen svensk variant för parläge:

```markdown
## Parläge (när jag skriver "par")
- Ta ett litet steg i taget: en funktion eller ett test, sedan stopp.
- Når du inte klart på cirka 2 minuter: stanna, säg vad som var för stort
  och föreslå en mindre uppdelning.
- Ställ bara frågor vars svar ändrar nästa steg.
```

Agenter har dålig tidsuppfattning. En gräns i steg eller filer fungerar troligen bättre än en i minuter (min bedömning, inte Becks).

## Begränsningar

- Ett resonemang och ett förslag till experiment, inga mätresultat.
- Går emot strategin att delegera hela arbetsbitar, som [Angie Jones](2026-12-20-angie-jones-ai-agenter-block.md) förordar. Båda kan stämma för olika uppgifter.

## Så kan Martin använda det

- **Välj läge per kort.** Tydligt kort: delegera hela via /kort och gör något annat. Oklart eller svårt kort: parläge med korta turer.
- **Undvik mellanläget** med turer på 1–5 minuter där du sitter och väntar. Gör uppgiften mindre, eller stor nog att lämna.
- **Testa en vecka** i adon-crm: notera när du tappade tråden och hur lång turen var.
- Snabbare tester och typkontroll kortar varje tur utan att agenten ändras.

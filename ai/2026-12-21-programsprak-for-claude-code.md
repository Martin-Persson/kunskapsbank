---
titel: Vilket språk passar Claude Code bäst? JavaScript mot TypeScript i ett litet test
datum: 2026-12-21
kalla: https://dev.to/mame/which-programming-language-is-best-for-claude-code-508a
nyhetsbrev: TLDR Dev
taggar: [claude-code, benchmark, typescript, javascript, kostnad]
relevans: medel
---

## Sammanfattning

Yusuke Endoh, Ruby-committer, lät Claude Code (Opus 4.6, high effort) bygga en förenklad Git i 15 språkvarianter, 20 gånger per variant. Ruby, Python och JavaScript var snabbast, billigast och jämnast. Statiskt typade språk var 1,4–2,6 gånger långsammare och dyrare. Testet gjordes i mars 2026 men togs upp av TLDR först nu. Hela artikeln lästes, men inte rapporten i repot.

## Nyckelpunkter

| Språk | Tid (två faser) | Kostnad | Rader | Godkända |
|---|---|---|---|---|
| Ruby | 73 ± 4 s | $0,36 | 219 | 40/40 |
| Python | 75 ± 5 s | $0,38 | 235 | 40/40 |
| **JavaScript** | **81 ± 5 s** | **$0,39** | 248 | 40/40 |
| Go | 102 ± 37 s | $0,50 | 324 | 40/40 |
| Rust | 114 ± 55 s | $0,54 | 303 | 38/40 |
| Python + mypy strict | 125 ± 19 s | $0,57 | 326 | 40/40 |
| **TypeScript** | **133 ± 29 s** | **$0,62** | 310 | 40/40 |
| Haskell | 174 ± 44 s | $0,74 | 224 | 39/40 |
| Ruby + Steep | 187 ± 70 s | $0,84 | 304 | 40/40 |

- TypeScript tog cirka 1,6 gånger så lång tid och kostade lika mycket mer än JavaScript. I första fasen krävdes 12 turer mot 6.
- Kort kod är inte samma sak som billig kod: Haskell gav få rader men många tänketokens.
- Bara 3 av 600 körningar misslyckades, så testet säger nästan inget om *kvalitet*.

## Konkret: upplägget

Fas 1 byggde `init`, `add`, `commit` och `log`. Fas 2 lade till `status`, `diff`, `checkout` och `reset`. Prompten var i princip "läs specen, implementera, få testskriptet grönt". Kod och data: `github.com/mame/ai-coding-lang-bench` (inte läst).

## Begränsningar

- Litet projekt från noll, några hundra rader. Typer gör mest nytta i stora befintliga kodbaser, vilket författaren själv påpekar.
- En enda modell, äldre än dagens.
- Författaren är Ruby-committer och hade gratis Claude Max via Anthropics program för öppen källkod. Han redovisar båda.

## Så kan Martin använda det

- **Byt inte bort TypeScript.** Testet mäter engångsbyggen, inte refaktorering och underhåll i adon-crm eller adon-infotech, där typfel är billig återkoppling till agenten.
- **Engångsskript:** låt Claude skriva ren JavaScript (`.mjs`) eller Python för datakontroller och små verktyg som ska kastas.
- **Mät själv:** ta ett avslutat kort, kör om det tre gånger med och utan en ändring i uppsättningen och jämför tid, kostnad och om testerna går igenom. Tre körningar visar också spridningen.
- Snabb typkontroll minskar merkostnaden, se [TypeScript 7.1](../utveckling/2026-12-18-typescript-7-1.md).

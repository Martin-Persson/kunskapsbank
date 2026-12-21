---
titel: Fin flyttade 2 miljoner rader Ember till React – slutläget först, öar sedan
datum: 2026-12-21
kalla: https://fin.ai/blog/building-the-react-future-inside-the-ember-app
nyhetsbrev: TLDR Dev
taggar: [react, migrering, tanstack-query, shadow-dom, skills, arkitekturbeslut, agenter]
relevans: hög
---

## Sammanfattning

Fins Ember-app var cirka tio år gammal, runt 2 miljoner rader, och över 30 team levererade till den ungefär 45 gånger om dagen. En total omskrivning gick inte. Teamet bestämde i stället hur en bra ren React-app ska se ut, byggde den som "öar" inne i Ember-appen och gjorde React till standard för allt nytt. Senare kunde agenter ta mycket av rutinarbetet, eftersom slutläget var tydligt nedskrivet. Pat O'Callaghan, 8 dec 2026. Hela artikeln lästes.

## Nyckelpunkter

- **Designa slutläget först.** Porta inte gamla mönster. Varje gammalt beteende behöver då bara en ny lösning.
- **Hela sidor, inte spridda komponenter.** Många små React-rötter hade krävt omarbete när Ember togs bort.
- **Iframe fungerade inte** (modaler, DevTools, produktturer). Lösningen blev en ö i Shadow DOM, så att ny Tailwind och egen CSS-reset kan användas utan arv.
- **Liten händelsebrygga.** React ber Ember om det som saknas, till exempel notiser. Varje händelse räknas som skuld och kräver godkännande.
- **Två routrar** som lämnar över till varandra; Ember äger URL:en tills vidare.
- **Tråkig standardstack:** React Router, TanStack Query med förhämtning i loaders, React Hook Form, Lingui, Vite och Vitest. Ingen Redux eller MobX, eftersom lite klienttillstånd blev kvar.
- **Lägg till bibliotek först när ett verkligt tak nås.**

## Resultat

- Cirka 360 ingenjörer har levererat React, de flesta utan tidigare erfarenhet.
- Sista veckan i november: 1 337 React-PR:er mot 303 Ember-PR:er.
- Nästan alla PR:er skrivs av agenter, och en godkännandeagent släpper igenom 74 % automatiskt.
- Inboxen, den mest komplexa delen, blev först helt fri från Ember trots att den var planerad sist.

## Konkret: ordningen de följde

1. Leverera en egen sida för att hitta problem i CI, deploy och ö-lösningen.
2. Ta in ett produktteam, sedan några till med inlånade experter.
3. Dokumentera så att team klarar sig själva, plus en "React-vecka".
4. Gör React till standard för allt nytt. Buggfixar och tätt kopplade delar stannar i Ember. Ett flödesschema avgör gränsfall.
5. **En sida per arkitekturbeslut**, och en React-skill som pekar agenterna till besluten.
6. Migreringsskills i tre delar: bedöm funktionen, planera flytten, verifiera efteråt.

Skiss på en sådan skill (egen, inte Fins):

```markdown
---
name: migrera-funktion
description: Använd när en befintlig vy ska flyttas till det nya mönstret.
---
1. Bedöm: lista beteenden, anrop, behörigheter och beroenden. Skriv inget än.
2. Planera: koppla varje beteende till ett beslut i docs/adr/. Saknas beslut – fråga.
3. Bygg enligt målmönstret, inte som en rad-för-rad-port.
4. Verifiera: gå igenom listan från steg 1 och visa belägg för varje punkt.
```

## Begränsningar

- Skalan är mycket större än de flesta team har. Shadow DOM-öar är onödiga om båda världarna redan är React.
- Artikeln anger inga kvalitetsmått (buggar, reverts) och inga konkreta lintregler.
- Siffrorna är självrapporterade.

## Så kan Martin använda det

- **Samma metod för interna mönsterbyten** i adon-infotech eller adon-crm, till exempel Pages till App Router, gammal datahämtning till servern eller ett nytt formulärbibliotek: slutläge, standard för nytt, sedan gradvis flytt.
- **Skriv korta ADR:er i `docs/adr/`** och länka från CLAUDE.md. De hjälper både kollegor och agenter, och är billigare än långa regellistor.
- **Räkna övergångslösningarna.** Håll en lista över adaptrar och bryggor och låt CI klaga om den växer.
- Kombinera med [Miros spärrhake](../ai/2026-12-14-miro-angularjs-bort-med-agenter.md), som hindrar det gamla från att öka.

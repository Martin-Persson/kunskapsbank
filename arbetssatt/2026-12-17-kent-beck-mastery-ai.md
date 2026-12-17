---
titel: Kent Beck – mastery och AI-assistenten som låter dig lära dig
datum: 2026-12-17
kalla: https://open.substack.com/pub/tidyfirst/p/human-need-mastery
nyhetsbrev: Software Design: Tidy First? (Kent Beck)
taggar: [ai-assisterad-utveckling, larande, arbetssatt, motivation]
relevans: medel
---

Underlag: hela inlägget i mejlet (kort gratisinlägg, 17 dec 2026). Mejlet kom till Inkorgen, inte mappen Nyhetsbrev.

## Sammanfattning

Kent Beck utgår från Daniel Pinks *Drive*: inre motivation kräver autonomi, mastery och syfte. Det här inlägget handlar om mastery – den aldrig avslutade processen att förstå sitt ämne på djupet. Frågan: hur skulle "anden" (Becks ord för AI-kodassistenten) se ut om den hjälpte användaren att bli skickligare, inte bara levererade kod?

Han använder Ward Cunninghams mönsterspråk *Episodes*: ett programmeringsavsnitt har fyra faser – problem, kontextinsamling (spänningen växer när man ser hur svårt det är), insikt ("ka-ching!") och lösning. Koden är det synliga resultatet, men avsnittet ger också känsla av (och verklig) kompetens, självförtroende, gemenskap och ägarskap. När AI hoppar över kontextinsamling och insikt försvinner de bieffekterna.

## Nyckelpunkter

- **Låt AI:n förhöra dig.** Beck ber assistenten bygga en modell av vad han förstår och inte förstår, och ställa frågor som förfinar modellen. Problemet: det blir ett extra steg efter att funktionen är klar.
- **"Test-first" för lärande:** börja varje funktion med både "vad jag vill bygga" och "vad jag vill lära mig", och instruera assistenten att inte sluta förrän båda målen är uppnådda.
- **Överraskningar skapar mastery.** Kan assistenten ta med dig i flödet så att du kan avbryta när något verkar konstigt och gräva?

## Konkret: kommandon, inställningar, exempel

Promptmönster (egen formulering utifrån Becks idé):

```
Mål att bygga: <funktion>
Mål att lära mig: <t.ex. hur MongoDB:s aggregation pipeline hanterar $lookup med index>
Arbeta inte klart förrän båda målen är uppfyllda. När koden är klar:
ställ 3–5 frågor som testar om jag förstått det jag ville lära mig,
och förklara där jag svarar fel.
```

Kan läggas som en skill (`/lär`) eller som avslutande steg i ett arbetsflöde.

## Begränsningar

- Ett kort tankeinlägg med frågor, inte en färdig metod.
- Förhörssteget kostar tid; Beck noterar själv att det känns som ett extra steg.

## Så kan Martin använda det

- **I /kort-flödet:** lägg till ett valfritt fält "Vill lära mig" på kortet. När Claude Code är klar avslutas sessionen med några kontrollfrågor om det området. Bra för delar av stacken där Martin vill bli vassare (t.ex. React Server Components eller MongoDB-index).
- **Granskning:** i stället för att bara läsa diffen – be Claude förklara *varför* en lösning valdes och vilka alternativ som förkastades. Kopplar till [Goedeckes tes](2026-12-17-var-oenig-med-ai.md): för att våga säga nej måste man förstå.

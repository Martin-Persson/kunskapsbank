---
titel: Man måste vara oenig med AI för att använda den väl (Sean Goedecke)
datum: 2026-12-17
kalla: https://seangoedecke.com/you-have-to-be-disagreeable-to-use-AI-well
nyhetsbrev: TLDR Dev
taggar: [ai-assisterad-utveckling, kodgranskning, arbetssatt, agenter, omdöme]
relevans: hög
---

Essä av Sean Goedecke, publicerad 2026-12-01. Hela texten lästes.

## Sammanfattning

Goedecke menar att det som avgör hur väl man använder LLM:er inte är intelligens utan viljestyrka och självförtroende. Liknelsen är palantiren i Sagan om ringen: de smarta (Saruman, Denethor) knäcktes av den, medan Aragorn använde den väl eftersom han inte *litade* på den. Modellerna har "technical values of their own that you will not share" – egna tekniska ideal som inte är dina – och blind tillit ger subtilt fel resultat.

Det typiska felmönstret: man får en rimlig diff, ber agenten förbättra den, och sedan igen, och igen. Resultatet blir en svulstig diff full av fallbacks, mutexar och dubbelkontroller av data – i praktiken omöjlig att merga.

Samtidigt argumenterar han *för* delegering: värdet kommer av att aggressivt lämna över fler uppgifter. Kärnfärdigheten är att låta modellen ta fram vad som behövs – och sedan inte acceptera hela planen.

## Nyckelpunkter

- **Tumregel:** acceptera aldrig mer än hälften av agentens förslag. Accepterar du fler är det en varningssignal om att ditt omdöme håller på att glida.
- Själv avvisar han ungefär 50 % av förslagen vid kodning och över 90 % vid textgranskning (hans granskningsverktyg ger ofta ett tjugotal förslag, han väljer kanske ett).
- Ca 80 % av hans publicerade blogginlägg innehåller minst en punkt som modellerna "tiggde" om att få ändra.
- Ansvaret ligger hos dig – du har "skin in the game" mot kollegor, chef och användare. Testet är om *du* är nöjd, inte om AI:n är det.
- Även när ett förslag låter smart och du inte riktigt förstår det: avfärda det hellre än att låta det glida in.
- Exempel åt andra hållet: han skrotade ett utkast efter att modellerna argumenterat övertygande emot det. Att vara oenig betyder inte att aldrig lyssna.

## Konkret: kommandon, inställningar, exempel

Essän innehåller inga verktyg eller kommandon. Översatt till praktik:

1. **Stoppa "förbättra igen"-loopen.** Bestäm i förväg vad PR:en ska lösa. När den gör det – sluta be om förbättringar.
2. **Gå igenom granskningsförslag ett och ett** och markera accepterat/avvisat. Räkna andelen under en vecka.
3. **Ställ en storleksgräns för PR:er** (rader eller filer) så att en uppsvälld agentdiff fastnar.
4. **Fråga "vilket problem löser den här raden?"** om varje ny fallback, lås eller retry. Saknas ett konkret problem – ta bort.

## Begränsningar

- Opinionstext: siffrorna (50 %, 80 %, 90 %) är författarens egna intryck, inte mätningar.
- Ingen teamprocess beskrivs – inga PR-regler, CI-spärrar eller mått.
- Säger lite om hur man skiljer bra från dåliga förslag när man inte förstår dem.

## Så kan Martin använda det

- **CLAUDE.md-regel i adon-infotech och adon-crm:** "Lägg inte till fallbacks, retries, lås eller extra validering om inte uppgiften kräver det. Om du ser ett sådant behov: beskriv det i PR-texten i stället för att implementera det." Kombinera med en storleksgräns.
- **I /kort-flödet:** när Claude föreslår extra förbättringar efter att kortets krav är uppfyllda – skapa ett nytt kort i stället för att utöka PR:en.
- **PR-granskning:** behandla granskningsagentens kommentarer som förslag, inte krav. En enkel vana: svara "avböjt – inte i scope" på minst lika många som du accepterar. Passar ihop med nit-taket i [omtänkta best practices](../claude/2026-12-17-omtankta-claude-code-best-practices.md).
- Samma tanke i [Kent Becks text om mastery](2026-12-17-kent-beck-mastery-ai.md): behåll ditt eget omdöme och din egen förståelse.

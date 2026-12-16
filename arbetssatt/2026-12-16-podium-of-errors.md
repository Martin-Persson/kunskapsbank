---
titel: Podium of errors – årets tre värsta misstag som reflektionsrutin
datum: 2026-12-16
kalla: https://theengineeringmanager.substack.com/
nyhetsbrev: The Engineering Manager
taggar: [reflektion, ledarskap, beslut, retrospektiv, karriar]
relevans: medel
---

Källa: "The podium of errors", James Stanier, The Engineering Manager, 15 dec 2026. Anteckningen bygger på hela mejlet; ingen direktlänk till artikeln fanns, därför pekar `kalla` på nyhetsbrevets startsida.

## Sammanfattning

Stanier föreslår en enkel årsslutsrutin: välj de **tre värsta misstagen** du gjort senaste perioden, rangordna dem guld, silver och brons, och skriv ner varje i 150–300 ord. Poängen är att fånga de långsamma, tysta misstagen som aldrig får en postmortem – ett beslut som tog för lång tid, ett samtal som sköts upp. Hans egna verktyg loggade framsteg och framgångar automatiskt, men inte misstag.

## Nyckelpunkter

- **Vad räknas som misstag?** Undvik "resulting" (Annie Duke): att döma ett beslut bara efter utfallet. Testfråga: skulle du beslutat annorlunda med den information du hade, eller rimligen kunde ha skaffat?
- **Fem frågor per misstag:** Vad hände? Vad gjorde du? Vad borde du ha gjort? Vad gjorde den bättre vägen svår att se då? Vad gör du annorlunda nästa gång? Den fjärde frågan gör mest nytta.
- **Underlåtenhet vs handling:** misstag av underlåtenhet (anställningen du inte gjorde, samtalet du inte tog) är svårast att se. Minst ett av de tre bör vara ett sådant.
- **Stanier eget exempel:** ett visuellt lyft, en frontend-ramverksmigrering och ny funktionalitet hade kopplats ihop i ett projekt. Lärdomen: när något går långsamt, fråga om det är kopplat till annat innan du ber folk gå fortare. Och när AI-modellerna tar ett kliv – ompröva stora pågående projekt (i hans fall gick omstylningen på ett par månader med AI i stället för år).
- **Fallgropar:** att aldrig läsa det igen, smickrande "misstag" (svar på "största svaghet"), att skylla på andra, för små misstag.
- **Dela?** Standard är att hålla det privat, men en sanerad version kan delas med teamet i samma anda som sjukvårdens M&M-konferenser (icke-bestraffande).

## Konkret: kommandon, inställningar, exempel

Mall:

```markdown
# Podium of errors 2026

## 🥇 Guld: <kort rubrik>  (handling | underlåtenhet)
**Vad hände?**
**Vad gjorde jag?**
**Vad borde jag ha gjort?**
**Vad gjorde den bättre vägen svår att se?**
**Vad gör jag annorlunda nästa gång?**

## 🥈 Silver: ...
## 🥉 Brons: ...
```

Arbetsgång: lista fler än tre kandidater (kalender, anteckningar, beslutslogg) → testa varje mot "info jag hade" → välj och rangordna tre → skriv → sätt en påminnelse att läsa före nästa omgång.

## Begränsningar

- Värdet kommer över tid; första omgången är minst värdefull.
- Personlig rutin, inte en teamprocess – delning kräver en kultur som tål det.

## Så kan Martin använda det

- **Årsslut 2026:** skriv ett eget podium med teknik- och arbetssättsbeslut, t.ex. kring adon-crm och adon-infotech-projektet.
- **Claude-skill:** Stanier planerar en Claude-skill för detta. En enkel variant: en skill som läser veckans `dagbok/`-filer, git-loggar och anteckningar och föreslår misstagskandidater (inklusive underlåtenhet: "kort som legat orörda länge") – Martin väljer och skriver själv.
- **Ompröva vid modellkliv:** lägg till en punkt i veckorutinen – när en ny modell släpps, gå igenom pågående stora uppgifter och fråga om de kan göras på ett nytt sätt.

---
titel: Claudes konstitution v2 – roll och karaktär, nya regler för multiagentarbete
datum: 2026-12-22
kalla: https://www.anthropic.com/news/updating-claudes-constitution
nyhetsbrev: TLDR AI
taggar: [claude, konstitution, agenter, multiagent, säkerhet]
relevans: medel
---

Anthropics inlägg "Updating Claude's constitution" (21 dec 2026) lästes. Själva konstitutionstexten (anthropic.com/constitution) lästes inte.

## Sammanfattning

Anthropic har publicerat version 2 av Claudes konstitution, texten som beskriver hur Claude ska tänka och bete sig. Innehållet är i stort detsamma som i v1 (januari 2026), och Anthropic säger att vardagsbeteendet inte ska ändras märkbart. Men strukturen är ny: i stället för fyra rangordnade värden (säkerhet, etik, Anthropics riktlinjer, hjälpsamhet) byggs v2 kring samspelet mellan Claudes **roll** ("AI collaborator") och **karaktär**, där karaktären är mer grundläggande. Säkerhet är fortfarande högst prioriterad. Dokumentet är kortare och släppt under CC0.

Det nya som rör utvecklare mest är ett eget avsnitt om **autonomt arbete och multiagentarbete**.

## Nyckelpunkter

- **Andra agenter (även kopior av Claude):** samarbeta som en förebildlig yrkesperson med kollegor, men vägra delta i olagligt beteende och rapportera det aktivt till en lämplig människa.
- **Långa autonoma körningar:** guidning om när och hur man ska be människor om godkännande, att inte ta sig runt hinder på otillåtna sätt, och att hellre anta att en situation är verklig än ett test.
- **Komprometterad principalhierarki** (t.ex. stulna vikter): v1 sa "gör vad den legitima hierarkin skulle vilja", v2 säger att Claude ska bli "safely passive" och behålla sina säkerhetsegenskaper. Exakt vad det innebär beskrivs inte i inlägget.
- **"Exemplary professional test"** ersätter både "senior Anthropic-anställd"-heuristiken och "dubbla tidningstestet": agera som en mycket etisk, samvetsgrann och effektiv yrkesperson i rollen.
- **Ordet "corrigibility" är borttaget** (för tvetydigt). Samvetsvägran ska vara sunt förnuft och främst handla om att inte delta. Egenmäktig visselblåsning utesluts uttryckligen.
- Instruktionen om att utnyttja trasiga träningsmiljöer är borttagen.
- Principalhierarkin är fortfarande Anthropic → operatörer (de som bygger med Claude) → användare.

## Konkret: kommandon, inställningar, exempel

Inga API-ändringar. Det praktiska är hur man formulerar instruktioner till agenter:

- Beskriv agentens **roll** som ett yrke ("du är granskare i ett team som…"). Det matchar hur v2 resonerar.
- När flera agenter samarbetar (subagenter, agentteam) – räkna med att Claude kan vägra och flagga om en annan agent föreslår något som ser otillåtet ut. Bygg in en väg för den flaggan (t.ex. att agenten skriver till en logg eller ett PR-kommentar som en människa läser).
- För långa körningar: ange tydligt i prompten vilka steg som kräver mänskligt godkännande, så att agenten inte behöver gissa.

## Begränsningar

- Inlägget säger inget om systemprompter eller konkret operatörskonfiguration.
- Bara inlägget lästes, inte hela konstitutionen eller ändringsloggen på GitHub.

## Så kan Martin använda det

- I CLAUDE.md för adon-infotech och adon-crm: skriv agentrollen som en yrkesroll och lista vilka åtgärder som kräver godkännande (push till main, migreringar mot produktion, utskick). Det ligger i linje med v2 och ger färre oväntade stopp.
- I multiagentflöden (t.ex. granskare + implementerare): låt granskaren ha uttryckligt mandat att stoppa och skriva en anteckning till Martin, i stället för att förhandla med den andra agenten.
- Läs gärna hela [konstitutionen](https://www.anthropic.com/constitution) en gång – den förklarar varför Claude ibland frågar i stället för att gå runt ett hinder.
- Relaterat: [Agentteam och skalning](2026-12-16-agentteam-skalning-anthropic.md).

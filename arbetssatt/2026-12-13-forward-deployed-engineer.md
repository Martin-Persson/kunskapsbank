---
titel: Forward deployed engineer – rollen som växte 100 gånger på två år
datum: 2026-12-13
kalla: https://businessengineer.ai/p/the-state-of-the-forward-deployed
nyhetsbrev: The Business Engineer
taggar: [karriar, forward-deployed-engineer, enterprise-ai, roller]
relevans: medel
kalla_last: nej
---

## Sammanfattning

Gennaro Cuofano (The Business Engineer) beskriver läget för rollen *forward deployed engineer* (FDE): en utvecklare som jobbar inne hos kunden och får AI att fungera i kundens verkliga processer, data och system. Artikeln ligger till stor del bakom betalvägg. Anteckningen bygger på den del som fanns i mejlet (ungefär första halvan).

Huvudtesen är att det fortfarande finns ett stort glapp mellan vad modellerna klarar och vad en organisation tryggt kan lämna över till dem. Mycket av den kunskap som behövs (policyer, undantag, interna system) är odokumenterad. FDE:n är den som sluter glappet. Den stora möjligheten ligger enligt författaren i att bygga system som **behåller och återanvänder** den kunskap FDE:erna samlar in.

## Nyckelpunkter

- **Tillväxt:** 58 annonser med "forward deployed" i titeln i oktober 2024 mot 6 084 i oktober 2026. Jan–nov 2026: 35 745 FDE-annonser, 6,1 gånger fler än samma period 2025. Vanliga utvecklarannonser låg i stort sett still.
- Ca 16 800 personer har titeln, och 73 % av dem tog den under 2026.
- **Största annonsörerna** är konsultbolag och IT-tjänsteföretag, inte AI-labben.
- De flesta som går in i rollen är **erfarna utvecklare** som ofta byter roll inom sin nuvarande organisation.
- Rollen har (ännu) **ingen konsekvent lönepremie** jämfört med vanlig mjukvaruutveckling.
- **Ursprung:** IBM:s "customer engineers" (1940-tal) och Palantir, som delade upp arbetet i två roller: *Delta* (FDE, skriver koden) och *Echo* (deployment strategist, äger problemdefinition och kundrelation).
- **Palantirs poäng:** kunduppdragen var produktutveckling. Insikter från fältet blev produktfunktioner (Foundry). Skillnaden mot en konsultfirma är vad man gör med kunskapen: börjar varje leverans från noll är det en tjänsteverksamhet, men förbättrar varje leverans produkten är det mjukvara.
- **2025–2026:** OpenAI startade ett FDE-team och senare "Deployment Company" (över 4 miljarder dollar, köpte Tomoro). Anthropic startade implementeringsbolaget Ode (1,5 miljarder dollar, med Blackstone, Hellman & Friedman och Goldman Sachs). Deloitte och Accenture har egna FDE-avdelningar.
- OpenAI:s FDE-chef uppskattar att i ca 80 % av AI-projekt som går dåligt är det **driftsättningen**, inte modellen, som är problemet.

## Konkret: kommandon, inställningar, exempel

Vad rollen i praktiken kräver, utifrån artikelns beskrivning:

1. Förstå kundens data, regler, interna system och godkännandeflöden.
2. Fånga odokumenterad kunskap (undantag som erfarna medarbetare hanterar varje dag) och göra den körbar för en modell.
3. Bygga integrationer och arbetsflöden runt modellen.
4. Föra tillbaka återkommande mönster till produkten så att nästa driftsättning går snabbare.

## Begränsningar

- Andra halvan av artikeln (lönedata, vilka bolag som anställer, författarens "deployment ceiling") är betald och lästes inte.
- Siffrorna kommer från författarens egen genomgång av jobbannonser; metoden syns inte i den fria delen.
- Texten är skriven ur ett affärs- och investeringsperspektiv.

## Så kan Martin använda det

- **Karriär:** FDE är i grunden "fullstack-utvecklare som bygger AI-lösningar nära kunden" – Next.js/React/TypeScript/MongoDB plus Claude Code, MCP och agentflöden passar bra. Det är värt att söka på titeln "forward deployed engineer" vid jobbsökning, särskilt hos konsultbolag. Räkna inte med högre lön bara för titeln.
- **Arbetssätt i egna projekt:** tänk som Palantir. När något byggs för en kund i adon-infotech eller adon-crm: dokumentera undantag och domänregler som filer agenten kan läsa (CLAUDE.md, skills, referensfiler), så att nästa leverans inte börjar från noll.
- **Delta/Echo-uppdelningen** fungerar även i små team: den som definierar problemet och den som implementerar behöver jobba tätt, men det är olika uppgifter.

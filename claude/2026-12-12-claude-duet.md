---
titel: Claude Duet – proaktiv arbetsagent ur research preview
datum: 2026-12-12
kalla: https://claude.com/blog/claude-duet-waitlist-lifted
nyhetsbrev: AlphaSignal
taggar: [claude, agenter, duet, claude-code, behorigheter, connectors]
relevans: medel
---

## Sammanfattning

Claude Duet är Anthropics proaktiva agent för arbete, en fristående app. Den 10 dec 2026 lämnade den research preview och väntelistan togs bort i fler än 150 länder. Duet bevakar anslutna verktyg (mejl, kalender, chattar, dokument) och tar upp uppgifter utan att bli tillfrågad. Den har en egen molndator med webbläsare och kan alltså jobba vidare medan man är borta. Standardmodellen är Claude Opus 5.5. Det mest intressanta för utvecklare: man kan starta ett projekt eller en **Claude Code-session direkt från Duet**.

## Nyckelpunkter

**Tillgänglighet**
- Planer: Pro, Max, Ultra och Team. Enterprise kan begära privat beta via säljkontakt.
- Plattformar: iOS, Android, Mac och webben (`claude.ai/duet`).
- Team-planer: Duet slås på 17 dec 2026; ägaren kan slå på det tidigare eller hålla det avstängt.
- **Ännu inte i EES, Storbritannien eller Schweiz** – alltså inte i Sverige i dag. Anthropic säger att stöd är på väg.
- Användningen räknas mot samma gränser som Claude och Claude Code.

**Vad den gör**
- Morgonbrief: prioriteringar, vad som hänt under natten, förberedelse inför dagens möten, kalenderkrockar.
- Följer kanaler och flaggar tidskänsliga saker även när man inte är taggad.
- Håller koll på åtaganden och skriver utkast till uppföljningar.
- En Tasks-flik (delad att-göra-lista) och en enda löpande chatt; man kan ge mål i stället för enskilda uppgifter.
- Använder kontots minne, skills, plugins och anslutna appar. Fler än 15 000 connectors och plugins i Claude Marketplace; där det saknas en connector används webbläsaren.

**Behörighetsmodell**
- Frågar ungefär en tredjedel mer sällan än i preview inför mejl-, kalender- och dokumentarbete, och ger en rekommendation när den behöver ett beslut.
- *Stående regler:* man kan säga en gång vad den får göra själv, t.ex. posta uppdateringar i en viss Slack-kanal.
- Frågar alltid före betalningar, raderingar och andra riskfyllda steg. Schemalagda uppgifter man själv satt upp körs utan fråga.
- En separat klassificerare kontrollerar viktiga åtgärder mot vad man bad om (samma skydd som i Claude och Claude Code).

**Webbläsare och dator**
- Man kan titta på dess webbläsare och ta över när som helst, t.ex. för inloggning eller betalning, och sedan lämna tillbaka.
- Inloggning via sparade 1Password-uppgifter i vissa länder; webbläsaren är byggd för att inte se lösenorden.
- Datoranvändning på Mac är opt-in; läsbehörighet till utvalda filer går att ge.

**Koppling till Claude Code**
- Starta ett projekt eller en Claude Code-session från appen och välj vad den får läsa och agera på.
- Duet kan skicka meddelanden till Claude Code-sessioner utan behörighetskort varje gång; Auto mode kontrollerar varje meddelande, och större förfrågningar ställs fortfarande som frågor.

## Konkret: kommandon, inställningar, exempel

- Webb: `https://claude.ai/duet`
- Kom igång: <https://support.claude.com/en/articles/17631495-get-started-with-claude-duet>
- Mac: <https://support.claude.com/en/articles/18942477-install-and-use-claude-duet-for-mac>
- Exempel på stående regel (formulering i chatten): *"Du får posta dagliga statusuppdateringar i teamets projektkanal utan att fråga. Fråga alltid innan du mejlar kunder."*
- Exempel på mål i stället för uppgift: *"Se till att alla PR:er i adon-crm som väntat på review i mer än två dagar får en påminnelse, och sammanfatta läget varje morgon."*

## Begränsningar

- Inte tillgänglig i EES/Sverige än – värt att hålla koll på changelogen ([[2026-12-12-claude-changelog-rss]]).
- Den exakta menyvägen för stående regler och villkoren för Enterprise-betan står inte i källorna.
- Proaktiv agent med tillgång till mejl och kalender: tänk igenom vad den får skicka i ditt namn. Källan betonar att man själv styr vad som skickas.
- AlphaSignal skriver "6 000+ verktyg", Anthropics blogg "över 15 000 connectors och plugins" – bloggen är förstahandskällan.

## Så kan Martin använda det

- **När den når Sverige:** låt Duet ta morgonbriefen (mejl, kalender, Trello-kort för adon-infotech och adon-crm) och starta Claude Code-sessioner för kort som är redo – ett naturligt nästa steg för /kort-flödet, där Duet blir dirigenten och Claude Code gör kodjobbet.
- **Redan nu:** idén med *stående regler* går att återanvända i egna Claude Code-flöden – skriv i CLAUDE.md eller i en skill vilka steg som får tas utan fråga (t.ex. köra tester, skapa branch) och vilka som alltid kräver bekräftelse (push till main, migreringar mot MongoDB-produktion).
- **Behörighetsdesign:** mönstret "fråga med en rekommendation" är bra även för egna agenter: be inte bara om ja/nej, utan föreslå det man tror är rätt.

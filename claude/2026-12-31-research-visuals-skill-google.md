---
titel: Googles research-visuals-skill – en skill som hindrar agenten från att överdesigna diagram
datum: 2026-12-31
kalla: https://flaviocopes.com/research-visuals/
nyhetsbrev: TLDR AI
taggar: [skills, agent-skills, diagram, visualisering, skill-design, antigravity, gemini]
relevans: medel
---

Läst: Flavio Copes *Testing Google's research-visuals agent skill* (30 dec 2026), hela texten. Själva skillen i repot github.com/google-gemini/demolab lästes inte. Allt om filinnehållet nedan kommer från Copes genomgång.

## Sammanfattning

Google DeepMind har öppen källkod-släppt `research-visuals`, en liten agent-skill i formatet med `SKILL.md`, som följeslagare till sin `deep-research`-skill. Den bestämmer när en rapport ska ha bilder, hur många och i vilken form, och den förbjuder uttryckligen det mesta som agenter brukar lägga på: kort, skuggor, gradienter, "pills" och figurnummer. Copes testade de tre vägarna med ett tema (undervattenskablar) i Antigravity. Hans slutsats: kodade HTML/SVG-diagram är bäst eftersom siffrorna blir exakta, och skillen är *"one of the cleanest examples"* på hur man stoppar en agent från att överdesigna.

Det intressanta för Claude Code-arbete är skill-designen, inte Gemini-bildmodellen: en kort `SKILL.md` med en beslutstabell och subtraktiva regler, plus ett litet skript utan beroenden.

## Nyckelpunkter

**Struktur (tre filer):**
- `SKILL.md` (30 rader): beslutstabell för vilken visualiseringsväg som ska användas, plus regler för "subtraktivt hantverk". Fast palett: `#FFFFFF` bakgrund, `#111111` text, `#575B5F` sekundärtext, `#D8DCE0` hårlinjer och en enda accentfärg.
- **Antal bilder styrs explicit:** noll för rena textfrågor, noll till två för textdrivna ämnen, två till fyra för bildtunga rapporter.
- `references/nano-banana-3.md`: API-dokumentation för bildmodellen, laddas bara när den behövs (progressive disclosure).
- `scripts/nb3.py` (161 rader, bara Pythons standardbibliotek): underkommandon `generate`, `transparent`, `svg`, `restyle`, `upscale`, med omförsök vid 429 och 5xx.

**De tre vägarna i testet:**
1. **Kodat diagram** (HTML/SVG, renderat till PNG i headless Chrome i 2x). Latens New York–London: fiber 65 ms, LEO-satellit 95 ms, GEO 600 ms. Exakta staplar, inga påhittade siffror. Bäst.
2. **Transparent genomskärningsbild med HTML-etiketter.** Bildmodellen ritar en bild utan text, och etiketter och pekarlinjer läggs i HTML ovanpå. Två etiketter krockade först, men det rättades med en CSS-ändring utan att bilden behövde göras om. Svårast men flexibelt.
3. **Karta direkt från bildmodellen.** Cirka 39 sekunder och rätt palett på första försöket, enligt Copes bedömning.

## Konkret: kommandon, inställningar, exempel

```bash
npx skills add google-gemini/demolab --skill research-visuals -g -y
# hamnar i ~/.agents/skills/research-visuals

python3 ~/.agents/skills/research-visuals/scripts/nb3.py generate \
  --ratio 3:2 --size 2K --thinking high --prompt "..." --out karta.png
```

Kräver `GEMINI_API_KEY` för bildvägarna. Utan nyckel faller skillen tillbaka på HTML/SVG. `SKILL.md` hårdkodar `google-chrome --headless=new`. På macOS hängde Chrome efter att PNG:n skrivits, och Copes löste det med ett Node-skript som dödar Chrome när filen finns.

Mönster att låna till en egen skill (exempel, inte Googles text):

```markdown
## Välj form
| Innehåll | Form |
|---|---|
| Siffror som jämförs | HTML/SVG-diagram, aldrig genererad bild |
| Flöde eller arkitektur | Mermaid |
| Inga siffror, ren text | Ingen bild |

## Förbjudet
Kort, skuggor, gradienter, emoji-ikoner, mer än en accentfärg.
```

## Begränsningar

- Copes testade bara i Antigravity. Att skillen fungerar i Claude Code följer av formatet men är inte verifierat i artikeln.
- Googles påstående om 97,5 % föredragna resultat i en blindtest med 40 ämnen är inte kontrollerat.
- Statiska vita PNG:er passar inte mörkt läge, interaktiva diagram eller data som ändras ofta.
- Ingen kostnadsuppgift för bildmodellen, bara tider (39–60 sekunder per bild vid 2K).

## Så kan Martin använda det

- **Mall för egna skills.** Formen "kort SKILL.md + beslutstabell + förbudslista + referensfil som laddas vid behov + litet skript utan beroenden" passar bra för en skill i adon-crm som tar fram rapporter eller PR-beskrivningar med diagram. Jämför med [optimerade skills](2026-12-24-acumen-optimerade-skills.md) och [evals för skills](2026-12-20-evals-skills-hamel.md).
- **Siffror ska ritas med kod.** Låt aldrig en bildmodell rita diagram med data från MongoDB. Rendera HTML/SVG eller ett diagrambibliotek så att värdena är exakta.
- **Subtraktiva regler mot "AI-look".** En förbudslista i en designskill (eller i CLAUDE.md för frontend i adon-infotech) är ett billigt sätt att få bort skuggor, gradienter och kortlayouter som agenter lägger till av vana.
- **Text och bild separat.** Att lägga etiketter i HTML ovanpå en textfri bild gör det lätt att rätta och översätta utan att generera om bilden.

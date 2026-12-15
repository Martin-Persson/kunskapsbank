---
titel: Claude bygger hemskärmswidgetar och Auto-modellrouter för Enterprise
datum: 2026-12-15
kalla: https://claude.com/resources/articles/make-widgets
nyhetsbrev: TLDR AI, AlphaSignal
taggar: [claude, widgets, mobil, modellval, enterprise, connectors]
relevans: medel
---

Lästa källor: <https://claude.com/resources/articles/make-widgets>, <https://claude.com/changelog/home-screen-widgets-from-claude>, <https://claude.com/resources/articles/auto-model-router> och <https://support.claude.com/en/articles/18415222-model-router-in-unified-claude-beta>. Alla publicerade 14 dec 2026.

## Sammanfattning

**Widgetar (beta):** I Claude-appen kan man be Claude bygga en egen hemskärmswidget för iPhone, iPad eller Android genom att beskriva vad den ska visa. Widgeten kan hämta data från **en** ansluten app (connector) eller godkända webbsidor, och kan använda Claude själv, t.ex. för att plocka ut det viktigaste inför ett möte. Den uppdateras även när appen är stängd. Ändringar görs genom att be Claude om dem.

**Auto-modellrouter (beta, Claude Enterprise):** Administratörer kan slå på "Auto", som läser första meddelandet i varje ny chatt och väljer Haiku 5.5, Sonnet 5.5 eller Opus 5.5 plus en effort-nivå. Finns bara i den nya förenade chatt/Cowork-upplevelsen, **inte i Claude Code**.

## Nyckelpunkter

Widgetar:

- Kräver Pro, Max eller Ultra och iOS 26.4+ eller Android 12+.
- Uppdateras vanligtvis var 15:e–60:e minut. Både skapandet och widgetens anrop räknas mot användningsgränsen.
- Öppnar man inte appen på sju dagar pausas uppdateringarna.
- Android: scrolla, skriva direkt i widgeten och matcha bakgrundsbilden.
- Kan inte delas ännu; de flesta hälso- och ekonomiconnectorer stöds inte.
- Exempel: nästa möte med förberedelsepunkter och anslutningsknapp, nedräkning till lansering med uppgiftslista, ordrar ur ett kalkylark.

Auto-routern:

- Haiku för korta enkla jobb, Sonnet för vardagsarbete, Opus för flerstegs- och viktiga uppgifter. Mappningen kan ändras.
- Läser upp till 2 000 tecken av första meddelandet (eller upp till tredje meddelandet om de första bara är hälsningar). Chatten stannar sedan på vald modell för att behålla prompt-cachen.
- Användaren kan byta modell, men ett byte mitt i chatten innebär att hela konversationen bearbetas om.
- Ingen extra avgift; Anthropic beskriver det som ungefär kostnadsneutralt.
- Inte tillgängligt för organisationer med zero data retention, HIPAA eller egna krypteringsnycklar. Varje Auto-förfrågan sparas i 28 dagar.

## Konkret: kommandon, inställningar, exempel

Exempelprompt för en widget (i Claude-appen):

> "Gör en hemskärmswidget som visar mina tre nästa möten idag från kalendern, med en rad om vad jag behöver förbereda för varje."

Lägga till på iPhone: håll inne på hemskärmen → Redigera → Lägg till widget → Claude → välj widgeten.

Auto-routern: Organisationsinställningar → Models → "Auto model for unified Chat and Cowork" → standard för hela organisationen eller för vissa roller.

## Begränsningar

- Båda är beta. Widgetar kan behöva flera försök.
- Routern påverkar inte Claude Code; där gäller fortfarande `/model` och modellinställningar.
- Widgetarna drar av användningsgränsen även när man inte tittar på dem.

## Så kan Martin använda det

- **Widget för det egna arbetsflödet:** en widget som visar dagens möten via Microsoft 365-connectorn, eller en som läser Trello-tavlan och visar korten i "Pågår" för adon-infotech respektive adon-crm (två separata widgetar, så projekten hålls isär).
- Kunskapsbanken: en widget som visar dagens dagboksrubriker skulle kräva GitHub-connector; kolla om det stöds innan det testas.
- Auto-routern är bara relevant om teamet kör Claude Enterprise. Principen "välj modell vid start och byt inte mitt i" stämmer med prompt-cache-rådet i [CLAUDE.md-test och prompt-caching](2026-12-15-claude-md-test-och-prompt-caching.md).

---
titel: Snyks "software factory" – generatorn får inte vara validatorn
datum: 2026-12-17
kalla: https://snyk.io/blog/building-snyk-software-factory-ai-agents/
nyhetsbrev: TLDR Dev
taggar: [agenter, ci, kodgranskning, agents-md, sandbox, beroenden, mätvärden]
relevans: hög
---

Blogginlägg av Manoj Nair (Snyk), 2026-12-16. Hela texten lästes (lagrad kopia).

## Sammanfattning

Snyk byggde om sin utvecklingsorganisation kring AI-agenter under 2026 och delar sina interna siffror. Grundprincipen: "the generator cannot be the validator" – kod som en agent skriver måste kontrolleras av något annat än samma agent. Det som gör agentkod säker att skeppa är oberoende kontroller, inte att agenten lovar att den testat.

Den mest användbara datapunkten: PR:er med en AI-signerad commit föll i beroendekontrollen (open source-dependency check) 2,7 % av gångerna mot 1,7 % för övriga. Med kontrollen i loopen hade AI-PR:erna ändå samma revert-frekvens efter 30 dagar som resten.

## Nyckelpunkter

**Kvalitet och CI**
- AI-PR:er misslyckas oftare (2,7 % mot 1,7 %) i beroendekontrollen.
- Med kontrollen i flödet ökade CI-volymen ungefär sexfaldigt, första-försöket-andelen låg kvar runt 94 % och reverts sjönk från 1,5 till 0,4 per 100 mergade PR:er.
- Flaskhalsen blev granskningskapacitet, inte byggkapacitet – nästa investering är automatisk granskning.

**Förutsättningar för agenterna**
- `AGENTS.md` i varje repo som beskriver hur koden byggs, testas och är organiserad. Andelen repon med filen gick från under hälften (augusti) till över 95 % (september).
- Agenter kör självständigt i sandlådor utan tillgång till credentials.
- Tillfälliga testmiljöer som startar på ungefär en minut.
- En gemensam karta över hur tjänsterna hänger ihop.
- "Forge": ingenjören beskriver en ändring i klartext och agenter lämnar en merge-klar PR med bevis som en människa granskar.
- En publicerad lista över vad agenter *inte* ska snabba upp, och en ranklista över avvägningar som agenter kan fråga direkt.

**Effekter (Snyks egna siffror)**
- Mergade PR:er per person och arbetsdag: 0,44 (maj) → 0,94 (september).
- Andelen AI-arbete som agenter körde helt själva: 1,9 % (juni) → 37,8 % (september). I oktober hade 56 % av mergade PR:er en AI-signerad commit.
- Agentgranskning täckte 1 600 PR:er i 150 repon på fyra dagar.
- Ett team raderade 80 000 rader död kod (ca 12 %) och 64 inaktuella feature flags.
- En granskningsagent kortade en indexmigrering på en tabell med 2 miljoner rader från över 30 minuter till 105 sekunder.
- Säkerhetsforskning: 36,82 % av 3 984 skannade agent-skills hade en säkerhetsbrist; 76 innehöll skadlig kod.

## Konkret: kommandon, inställningar, exempel

Artikeln anger inga exakta CI-konfigurationer. Mönstret att kopiera:

1. `AGENTS.md`/`CLAUDE.md` i varje repo med bygg-, test- och strukturinfo.
2. Agenter i sandlåda utan produktionshemligheter.
3. En oberoende kontroll i CI som agenten inte kan påverka – t.ex. beroendeskanning (`npm audit --audit-level=high`, Snyk eller Dependabot) som obligatoriskt jobb.
4. Märk agentcommits (t.ex. `Co-Authored-By: Claude`) så att du kan jämföra fel- och revert-frekvens mellan AI- och människo-PR:er.
5. Mät reverts per 100 mergade PR:er över tid.

## Begränsningar

- Leverantörens egen text om egna produkter (Evo, Forge); metod och baslinjer saknas för flera siffror.
- Exakta kontroller, trösklar och CI-inställningar beskrivs inte.
- Forge är internt och går inte att använda.
- Införandet var ojämnt: alla team kunde eller borde inte jobba så direkt.

## Så kan Martin använda det

- **Obligatorisk beroendekontroll i GitHub Actions** för både adon-infotech och adon-crm (`npm audit` eller Dependabot + krav på grön status). Agenter drar gärna in paket – det är exakt där Snyk såg skillnaden.
- **Märk AI-commits** och följ upp en enkel siffra varje månad: andel reverts eller hotfixar för PR:er med respektive utan Claude-commit. Det ger underlag för hur mycket granskning som behövs.
- **Granska skills innan installation** – 37 % hade säkerhetsbrister. Läs SKILL.md och skript själv, särskilt från okända källor.
- Principen "generator ≠ validator" stämmer med [omtänkta best practices](../claude/2026-12-17-omtankta-claude-code-best-practices.md): en färsk session granskar, PR-agenten fixar, branch-regler mergar.

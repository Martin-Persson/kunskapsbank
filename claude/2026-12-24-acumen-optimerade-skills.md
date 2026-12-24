---
titel: Acumen – skills som optimeras mot riktiga uppgifter (54 % → 93 %)
datum: 2026-12-24
kalla: https://arxiv.org/html/2612.27552
nyhetsbrev: AlphaSignal
taggar: [claude-code, skills, evals, skill-md, codex, instruktioner]
relevans: hög
---

> Läst: arXiv-artikeln (de första ~30 % ordagrant, resten som sammanfattning – siffror från den delen är markerade (S)) och AlphaSignals artikel <https://alphasignal.ai/paper/stanford-builds-acumen-to-turn-coding-agents-into-self-improving-instruction>. Bilagorna med de exakta författarpromptarna (Appendix C) lästes inte.

## Sammanfattning

Forskare (scverse/Stanford) har byggt **acumen**, ett verktyg som skriver och förbättrar en `SKILL.md` för ett specifikt Python-paket genom att låta en panel av kodagenter (Claude Code och Codex, sju modeller) försöka lösa riktiga uppgifter med paketet, läsa deras transkript och skriva om skillen tills den faktiskt hjälper. På paketet *decoupler* gick andelen lösta testuppgifter från **54 % utan skill till 93 %** med skills optimerade av Claude Fable 5.1 – utan att kostnaden per körning ökade.

Den viktigaste insikten är inte siffran utan varför ett första utkast inte räckte: en skill som agenten skrivit direkt ur källkoden gav ingen signifikant förbättring (54 % → 57–59 %), och agenterna laddade den bara i ungefär hälften av fallen. Det som gjorde skillnad var att (1) agenten faktiskt laddar skillen – beskrivningen är utlösaren – och (2) att innehållet beskriver det man gör fel om man gissar: icke-uppenbara standardvärden, obligatorisk förbehandling och rätt ordning mellan stegen.

## Nyckelpunkter

- **Problemet:** det finns få skills för öppna paket, handskrivna är dyra och agentgenererade har svagt stöd för att de laddas eller hjälper.
- **Loopen (acumen fit):**
  1. Epok 1: agentpanelen kör träningsuppgifterna *utan* skill.
  2. En meta-agent (med paketets källkod, men utan befintliga skills/guidefiler) läser transkripten, ser vad som lyckades och misslyckades, och skriver en första skill.
  3. Varje version testas av panelen i en ny sandlåda (eget hem, internet, paketet installerat, *ingen* källkod). Skillen läggs i `.claude/skills` respektive `.agents/skills`.
  4. Meta-agenten reviderar utifrån transkript plus en sammanställning av lyckade körningar och **om skillen laddades**. Den får köra Python för att kontrollera sina påståenden.
  5. Varje version poängsätts på en valideringsdel. Stopp när förbättringen är under 5 procentenheter två epoker i rad, når 100 % eller efter 10 epoker. Bästa valideringsversionen vinner.
  6. Den valda skillen körs en gång på en separat testdel, jämte en baslinje utan skill.
- **Strikt isolering:** meta-agenten ser bara träningstranskript – aldrig validerings- eller testkörningar. Annars skulle den kunna “lära sig svaren”.
- **Bedömning:** exakt strängmatchning mot ett känt svar; 3 replikat per körning; tokens, kostnad, tid, steg och laddning loggas.
- **Resultat:**
  - Utkast utan optimering: 54 % → 59 % (Fable) / 57 % (Astra), ej signifikant. Laddning ~45 %.
  - Optimerat med Fable: 93 %, laddning 85 %. Optimerat med GPT-6 Astra: 62 %, laddning 56 %.
  - (S) Fem av sju agenter nådde 100 %. Haiku 4.5 gick 15 % → 81 %. Svåra uppgifter gick från ~0 % till över 90 %.
  - (S) Kostnad per körning oförändrad (~0,13 USD), för Haiku lägre (0,14 → 0,08). En optimeringskörning kostade 200–440 USD, nästan allt i agentutvärdering.
  - (S) En "wiki" med anteckningar mellan epoker hjälpte inte.
  - (S) Fables skills var längre (3,1k vs 2,0k ord) med fler konkreta API-anrop och parameternamn – men längd är inte bevisat som orsak.
- **Distribution:** `acumen ship` lägger till ett konsolskript `<paket>-install-skills` i paketet, bygger ett wheel i ren miljö och öppnar en PR om paketet ligger på GitHub.

## Konkret: kommandon, inställningar, exempel

```bash
# Repo: https://github.com/scverse/acumen (läs README innan – installationsdetaljer ej verifierade här)
acumen tasks   # utkast till utvärderingsuppgifter – måste granskas manuellt
acumen fit     # hela optimeringsloopen
acumen ship    # paketerar skillen med paketet (<paket>-install-skills)
```

Skrivregler för skills som artikeln (via sammanfattningen av författarpromptarna) lyfter fram:

- Organisera kring **mål**, inte kring API-ytan.
- Skriv uttryckligen ut det en agent gör fel om den gissar: icke-uppenbara defaults, obligatorisk förbehandling, stegordning.
- Håll `SKILL.md` kort; lägg detaljer i `references/*.md`.
- Nämn aldrig dataset eller svar från uppgifterna (då överanpassar du).
- Verifiera varje påstående mot det installerade paketet.
- Lägg krut på frontmatterns `description` – det är den som avgör om skillen laddas.

## Begränsningar

- Ett enda paket (decoupler), åtta handskrivna uppgifter. Exakt-matchning ignorerar delvis rätt svar och metodkvalitet.
- Tränings-, validerings- och testdelar delar arbetsflöden; vinsten visar generalisering mellan instanser, inte till ny funktionalitet.
- Bara tre optimeringskörningar per villkor; meta-agenterna körde i olika harnesses, så modell och harness går inte att skilja åt.
- Resultatet beror kraftigt på vilken modell som är meta-agent.
- Automatgenererade uppgifter kan belöna felaktiga arbetsflöden om ingen domänkunnig granskar dem.

## Så kan Martin använda det

- **Mät laddning, inte bara känsla.** När du skriver en skill för adon-infotech eller adon-crm (t.ex. för MongoDB-mönster, Next.js-routing eller ert PR-flöde): kör 5–10 realistiska uppgifter i Claude Code och kontrollera i transkripten om skillen ens laddades. Laddas den inte, skriv om `description` först.
- **Skriv "fel man gör om man gissar"-listan.** Bra innehåll för en MongoDB-skill: vilka index som krävs innan en viss query, att `ObjectId` måste konverteras i API-lagret, i vilken ordning migreringar och seed körs. Det är exakt den sortens kunskap som gav lyft i studien.
- **Gör en mini-acumen manuellt:** baslinje utan skill → låt Claude läsa transkripten från misslyckade körningar → revidera skillen → kör igen på *andra* uppgifter. Håll en liten testmängd som Claude aldrig får se när den skriver skillen.
- **Koppla till evals-arbetet:** detta är [evals-skills](2026-12-20-evals-skills-hamel.md)-tänket tillämpat på skills själva. Bra kandidat till `/kort`-flödet: ett kort "Utvärdera skill X mot 8 uppgifter".
- **Billiga modeller vinner mest.** Haiku-lyftet (15 % → 81 %) talar för att en bra skill gör det rimligt att låta Haiku/Sonnet-subagenter ta rutinjobb i projekten.

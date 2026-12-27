---
titel: Asana migrerade bort från Enzyme på två veckor med fyra parallella agenter
datum: 2026-12-27
kalla: https://asana.com/inside-asana/migrating-off-enzyme-2-weeks
nyhetsbrev: The Business Engineer
taggar: [testning, react-testing-library, enzyme, migrering, kodagenter, parallella-agenter, feedbackloopar]
relevans: hög
---

> Läst: originalet i markdownform (<https://asana.com/inside-asana/migrating-off-enzyme-2-weeks.md>). Sidan saknar författare och datum. Den är skriven i samarbete med OpenAI, så verktyget är Codex och inte Claude Code. Metoden är verktygsoberoende. The Business Engineer (27 dec) nämnde fallet som exempel på vad som krävs för att agenter ska ge verkligt värde.

## Sammanfattning

Asana hade sedan 2022 ett pågående projekt att flytta frontendtesterna från **Enzyme** till **React Testing Library (RTL)**. I den takt det gick skulle det ta ungefär fem år till. Med kodagenter blev det klart på cirka en och en halv veckas ingenjörstid, utspridd över två kalenderveckor (en sprint). Enzyme är nu helt borta ur kodbasen. Samtidigt förbättrades täckningen, dåliga tester rättades och ett ännu äldre testramverk (före Enzyme) togs bort.

Den viktigaste lärdomen är oväntad: **en kort prompt fungerade bäst**. Allt de lade på extra (biljetter, anteckningsfil, subagenter, detaljerade RTL-instruktioner) gjorde resultatet sämre. Det som avgjorde var kodbasen själv: ett tidigare RTL-beslut, bra testhjälpare, tydliga konventioner och riktiga exempel att kopiera. Dessutom fanns snabba kontroller: typkontroll, lint, tester och CI.

Flaskhalsen var inte modellen utan verktygen: långsam lint (ibland över tio minuter), flaky steg och att CI och lokala kontroller inte stämde överens. Inaktuell intern dokumentation som fortfarande rekommenderade Enzyme ledde agenterna fel.

## Nyckelpunkter

- **Parallellisering per katalog:** upp till fyra agenter samtidigt, var och en på en egen katalog. Datorn hölls vaken så att de kunde köra över natten.
- **Mänsklig granskning två gånger om dagen:** ingenjörerna gick igenom framsteg och öppna PR:er morgon och kväll.
- **Tydlig definition av klart:** "inget mer Enzyme" är lätt att kontrollera maskinellt, och det gör uppgiften lämplig för agenter.
- **Lätta filer först:** prompten bad agenten börja med de filer som var enklast att konvertera.
- **Det som gjorde saken sämre:** spårade biljetter, en löpande anteckningsfil, att be agenten starta subagenter och en mycket detaljerad prompt om RTL-konventioner. Artikeln sammanfattar det som att enkelheten vann.
- **Kodbasen är instruktionen:** agenten kopierar de mönster som finns, även de dåliga. Gamla dokument och agentinstruktioner som pekar mot Enzyme blev "vilseledande träningsmaterial".
- **Ekonomi (deras grova uppskattning):** cirka 11 000 USD i modellanvändning och 1 000 USD i infrastruktur, mot uppskattningsvis 6 miljoner USD i ingenjörstid för hela omfånget manuellt.
- Citat: "AI doesn't remove the need for engineering taste, it amplifies it."

## Konkret: kommandon, inställningar, exempel

Prompten var ett mål på fem meningar. Fritt återgiven struktur:

1. Migrera repot från Enzyme-tester till React Testing Library-stil.
2. Följ befintliga normer och best practices i kodbasen.
3. Migrera alla filer i `<katalog>` som använder Enzyme.
4. Testa ändringarna med `<testkommando>`.
5. Börja med de filer som är lättast att konvertera.

Motsvarande i Claude Code (en session per katalog, t.ex. i var sin git worktree):

```bash
# en worktree per katalog så att agenterna inte krockar
git worktree add ../app-mig-components -b mig/components
cd ../app-mig-components
claude -p "Migrera alla filer i src/components som använder enzyme till React Testing Library. \
Följ befintliga normer och testhjälpare i kodbasen. \
Kör 'npm run typecheck && npm run lint && npx jest src/components' efter varje fil. \
Börja med de filer som är lättast att konvertera. Öppna en PR när katalogen är klar." \
  --permission-mode acceptEdits
```

Förarbete som enligt artikeln lönar sig mest:

- Rensa eller uppdatera dokumentation och CLAUDE.md-rader som rekommenderar det gamla mönstret.
- Se till att det finns några riktigt bra exempel på det nya mönstret och delade testhjälpare.
- Gör lint, typkontroll och tester snabba, och se till att lokalt och CI ger samma svar.
- Skriv ett maskinellt kontrollerbart klart-villkor, t.ex. `! grep -r "from 'enzyme'" src`.

## Begränsningar

- Antalet testfiler och tester redovisas inte, och det finns ingen uppdelning av hur många PR:er som behövde rättas för hand.
- Siffrorna är egna grova uppskattningar, och texten är skriven tillsammans med OpenAI (marknadsföringsinslag).
- Fallet bygger på att Asana redan hade bra konventioner och testinfrastruktur. Utan det är det oklart hur väl en kort prompt fungerar.
- Att "subagenter gjorde det sämre" gäller deras uppsättning och den uppgiften, och är ingen allmän regel.

## Så kan Martin använda det

- **Mall för stora mekaniska migreringar** i Next.js-kodbaser: t.ex. Pages Router till App Router i en katalog i taget, gamla datahämtningsmönster till nya, eller byte av testbibliotek (Jest till Vitest, Enzyme eller gamla mönster till RTL). Kör en Claude Code-session per katalog i separata worktrees och granska PR:erna morgon och kväll.
- **Kortare prompter, bättre kodbas:** i stället för långa instruktioner, lägg tiden på ett par mönsterexempel och snabba kontroller. Det stämmer med [principerna för loop engineering](../claude/2026-12-21-principer-for-loop-engineering.md) och [Unhobbling agent harnesses](../claude/2026-12-10-unhobbling-agent-harnesses.md).
- **Städa CLAUDE.md före en migrering:** i både adon-infotech och adon-crm, sök efter regler eller dokument som pekar på det gamla mönstret innan agenter släpps lös. Agenten följer det som står där.
- **Mät feedbackloopen:** om lint eller tester tar flera minuter i adon-crm:s CI är det troligen den största flaskhalsen för agentarbete. Det är värt att åtgärda innan man parallelliserar.
- **Klart-villkor i CI:** lägg till ett steg som misslyckas om det gamla importmönstret finns kvar. Då kan agenten själv se när den är klar, och PR-granskningen blir enklare.

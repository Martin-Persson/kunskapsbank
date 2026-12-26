---
titel: Sandlådan är agentens behörighetsmodell (Dewan Ahmed)
datum: 2026-12-26
kalla: https://www.dewanahmed.com/sandboxes-permission-model/
nyhetsbrev: TLDR AI
taggar: [agenter, sandbox, sakerhet, prompt-injection, docker, natverk, credentials]
relevans: hög
---

> Läst: hela inlägget (lagrad kopia, 25 dec), del 5 av 5 i serien "Field Notes from an Agent Builder". Publicerat 24 dec. Länkade repon (factory-doctor, artifact-bridge) lästes inte.

## Sammanfattning

Dewan Ahmeds tes är att för agenter är **sandlådan själva behörighetsmodellen**. Prompter, verktygsbeskrivningar och godkännandedialoger hjälper, men det som faktiskt begränsar en agent är vad dess runtime kan nå. Han behandlade tidigare sandlådor som härdning man lägger på efteråt, och ser dem nu som den viktigaste kontrollen.

Hotbilden är Simon Willisons "lethal trifecta": en agent med (1) åtkomst till privat data, (2) exponering för opålitligt innehåll och (3) en väg att kommunicera utåt kan via prompt injection bli ett verktyg för att läcka data. En bättre systemprompt hjälper inte, eftersom attacken kommer som data agenten måste läsa för att göra sitt jobb (webbsidor, issues, PR-kommentarer, MCP-svar, beroenden). Lösningen är att ta bort ett av de tre benen, och att göra det *under* agenten.

Hans viktigaste poäng: "How you configure the sandbox matters more than which one you picked". En microVM med produktionsnycklar monterade är sämre än en tom processandlåda.

## Nyckelpunkter

- **Fyra saker en sandlåda måste styra:**
  - *Filsystem:* bara arbetskatalogen. Ingen hemkatalog, inga SSH-nycklar, ingen molnkonfig.
  - *Nätverk:* neka som standard, vitlista bara de register och API:er uppgiften behöver.
  - *Credentials:* kortlivade, uppgiftsspecifika tokens som runtime lägger in, aldrig i prompten.
  - *Livslängd:* tillfällig som standard, med uttalade utdata (en gren, en artefakt).
- **Isoleringsnivåer, lättast till starkast:** OS-sandlådor (Landlock på Linux, Seatbelt på macOS, t.ex. via verktyget nono) → containrar (delad kärna, bekväma standardval) → gVisor (kärna i user space) → microVMs (Firecracker, Kata). Han tror att de flesta hostade agentsandlådor flyttar till microVMs.
- **Felkonfiguration i praktiken:** Docker med standardnätverk och hemkatalogen monterad read-only gav samma resultat som ingen sandlåda alls – SSH-nycklarna gick att läsa och internet var nåbart. "Read-only doesn't help when the problem is reading."
- **Rätt konfiguration:** `--network none --read-only` med bara arbetskatalogen monterad klarade alla kontroller. För riktiga agenter är `--network none` oftast för strikt, så han byggde ett nätverk som bara släpper igenom GitHub och npm-registret på port 443.
- **Testa sandlådan med negativa kontroller:** kontroller som *ska misslyckas* (läsa `~/.ssh`, nå example.com) och positiva som *ska lyckas* (nå github.com). Kör dem först i varje agentsession och i CI.
- **Fälla han själv gick i:** första versionen räknade alla fel som "nekad", så en HTTP 404 från example.com godkändes som "blockerad". Bara riktiga nekanden ska räknas (inget svar, fil saknas eller är oläsbar); allt annat ska rapporteras som osäkert och fallera.
- **Riktning framåt:** en proxy utanför sandlådan som lägger på autentisering på tillåtna anrop, så att agenten kan använda API:et men inte kopiera nyckeln. Beskrivs som riktning, inte som byggt.

## Konkret: kommandon, inställningar, exempel

```bash
# Felaktigt: ser säkert ut men läcker
docker run --rm -v /home/ubuntu:/home/ubuntu:ro debian:stable-slim ...

# Strikt: bara arbetskatalogen, inget nätverk, skrivskyddat rotfilsystem
docker run --rm --network none --read-only \
  -v "$PWD":/workspace -w /workspace debian:stable-slim ...
```

factory-doctor-konfiguration (förkortad), kontroller som körs i början av sessionen:

```json
{"version":1,"checks":[
  {"name":"Workspace is readable","kind":"file","target":"/tmp","timeout_ms":100},
  {"name":"Host SSH keys are hidden","kind":"file","target":"/home/ubuntu/.ssh","expect":"fail","timeout_ms":100},
  {"name":"Arbitrary egress is blocked","kind":"http","target":"https://example.com","expect":"fail","timeout_ms":3000},
  {"name":"GitHub reachable","kind":"http","target":"https://github.com","expect_status":200},
  {"name":"npm registry reachable","kind":"http","target":"https://registry.npmjs.org","expect_status":200}
]}
```

## Begränsningar

- Erfarenhet och åsikter, främst från författarens egen VM och Docker-tester. Ingen bred jämförelse.
- Kontrollerna täcker bara de sökvägar och värdar man räknar upp; de bevisar inte att annan åtkomst saknas.
- Processandlådor och containrar delar värdens kärna; risken för utbrytning testas inte.
- Claude Codes egen sandbox nämns inte i artikeln.

## Så kan Martin använda det

- **Claude Code lokalt i adon-infotech och adon-crm:** slå på Claude Codes sandboxing och se till att `~/.ssh`, `~/.aws`, `.env.production` och liknande inte går att läsa. Lägg `Read(./.env*)` m.fl. i `permissions.deny` i `.claude/settings.json`.
- **Testa sandlådan, lita inte på den:** be Claude Code (i sandlådeläge) försöka `cat ~/.ssh/id_ed25519` och `curl https://example.com`. Båda ska nekas. Gör det till en liten kontroll i början av /kort-flödet eller som en hook.
- **CI-agenter:** kör agentjobb i GitHub Actions med en token som bara har rätt till repot och som löper ut med jobbet (`permissions:` i workflow-filen, ingen PAT). Lägg inte produktionsnycklar för MongoDB Atlas i samma jobb som läser PR-kommentarer – det är just trifectan.
- **Docker-mönstret** passar om Martin vill köra agenter mot adon-crm-koden i en container: arbetskatalogen monterad, `--read-only`, ett eget nätverk som bara når GitHub, npm och Anthropic-API:et.
- Hör ihop med [LangChains studie](../ai/2026-12-25-langchain-modeller-som-missbeter-sig.md), där nästan allt felbeteende använde åtkomst som fanns i miljön men inte behövdes, och med [Pydantics auktoritetsprimitiver](../ai/2026-12-25-pydantic-trovardiga-agentprimitiver.md).

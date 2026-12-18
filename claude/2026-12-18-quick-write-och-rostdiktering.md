---
titel: Quick write i Claude Desktop och röstdiktering i Claude Code
datum: 2026-12-18
kalla: https://claude.com/resources/articles/talk-instead-of-type
nyhetsbrev: TLDR AI, AlphaSignal, Forward Future
taggar: [claude, claude-code, röst, diktering, desktop, produktivitet]
relevans: medel
---

Lästa källor: [artikeln](https://claude.com/resources/articles/talk-instead-of-type), [changeloggen](https://claude.com/changelog/dictate-with-quick-write), [hjälpartikeln om quick write](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop) och [Claude Code-dokumentationen om röstdiktering](https://code.claude.com/docs/en/voice-dictation).

## Sammanfattning

Anthropic släppte den 17 december tre röstnyheter i Claude:

1. **Quick write** (beta) i Claude Desktop: håll en tangent, prata, och texten skrivs där markören står, i nästan vilken app eller webbsida som helst. Claude kan också städa upp talet eller skriva och redigera text åt dig.
2. **Voice tasks:** i röstläget kan du ge Claude en uppgift (t.ex. bygga en presentation eller uppdatera ett kalkylark) och fortsätta prata medan den arbetar.
3. **Fler språk och live-översättning:** diktering på 60 språk (från 23), röstläge på 50 (från 15), och live-översättning mellan två personer på en delad telefon.

För en utvecklare är det viktiga att quick write **inte skriver i terminaler**. Där gäller i stället Claude Codes egen röstdiktering (`/voice`), som är en separat funktion och som stöder svenska.

## Nyckelpunkter

**Quick write**
- Finns i Claude Desktop för macOS (14+), Windows och Linux (bara X11, inte Wayland). Kräver Claude Desktop 19.28495.0 eller senare.
- Beta på Free, Pro, Max och Ultra. Inte på Team eller Enterprise ännu. Har datorn en Claude-enhetspolicy måste en administratör slå på funktionen.
- Tre funktioner: diktera, "Write for me" och prata/skriva med Claude.
- "Clean up dictation" är på som standard. Du kan rätta dig själv medan du pratar: "klockan 3, nej förresten 4" blir "klockan 4". Slå av för exakt ordalydelse.
- Skriver **inte** i terminaler, lösenordshanterare, säkra fält eller appar på din "never-type"-lista. I kodeditorer får du en kopieringsknapp för text med flera rader. Om inget kan skrivas hamnar texten i urklippet.
- Tar inga skärmdumpar. Med ingen text markerad kan Claude be om lov att läsa fönstrets text ("Always" gäller hela appen eller sajten).
- Ljud lagras inte. Upprensade dikteringar och förfrågningar sparas som text i en quick write-lista tills du raderar dem, och används inte för träning (utom om de flaggas i säkerhetsgranskning). Det räknas mot användningsgränserna.

**Voice tasks och live-översättning**
- Voice tasks: Pro, Max, Ultra och Team.
- Live-översättning (beta): iPhone och Android, Pro/Max/Ultra, alla 50 röstlägesspråk. Starta genom att be om det i en chatt.

**Claude Code-diktering**
- Tal transkriberas direkt i prompten. Ljudet strömmas till Anthropic för transkribering, men det kostar inga tokens och räknas inte i `/usage`.
- Kräver inloggning med claude.ai-konto. Fungerar **inte** med API-nyckel, Bedrock, Google Cloud eller Foundry. Är `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` eller `apiKeyHelper` satt tar de företräde och måste tas bort.
- Kräver lokal mikrofon: fungerar inte i molnsessioner eller över SSH. WSL kräver WSLg. VS Code-tillägget stöder diktering, men inte i Remote/SSH/Dev Containers/Codespaces.
- 20 språk, **svenska (`sv`) ingår**. Ordförrådet är anpassat för kod, och projektnamn och git-grenens namn skickas med som ledtrådar.

## Konkret: kommandon, inställningar, exempel

**Slå på quick write:** Settings → Desktop app → Quick write → "Dictate anywhere". På macOS: tillåt Accessibility och Microphone.

| Funktion | macOS | Windows/Linux |
|---|---|---|
| Diktera | håll höger Cmd | håll höger Ctrl |
| Prata med Claude (skriv/svara åt mig) | höger Cmd + höger Option | höger Ctrl + höger Shift |
| Skriv en förfrågan | håll höger Option | håll höger Alt |

Esc avbryter (eller skriver den råa texten om uppstädningen pågår). Dikteringen stannar efter två minuter. Under samma inställningssida finns "Words to recognize" (upp till 30 ord, bra för projekt- och biblioteksnamn), modellval och never-type-listan. Historiken hanteras under Settings → Privacy → Your data → Quick write → Manage.

**Claude Code:**

```text
/voice         # växla på/av (behåller läget)
/voice hold    # håll Space för att spela in (standard)
/voice tap     # tryck Space för att starta, igen för att skicka
/voice off
```

Permanent i användarinställningarna (`~/.claude/settings.json`):

```json
{
  "language": "swedish",
  "voice": { "enabled": true, "mode": "tap", "autoSubmit": false }
}
```

Observera att `language` styr både dikteringen och språket i Claudes svar. Med `autoSubmit: true` skickas prompten när du släpper (hold) om transkriptet har minst tre ord.

Byta tangent i `~/.claude/keybindings.json` (exempel från dokumentationen):

```json
{ "context": "Chat", "bindings": { "meta+k": "voice:pushToTalk", "space": null } }
```

Undvik en ensam bokstav i hold-läget. Hold-detektionen bygger på terminalens tangentupprepning; är den avslagen, använd `/voice tap`. På macOS, om terminalen inte syns under Mikrofon: `tccutil reset Microphone com.googlecode.iterm2` (med appens bundle-id, aldrig utan).

## Begränsningar

- Quick write är beta och saknas på Team/Enterprise. Den fungerar inte i terminaler, och på Linux bara under X11.
- Ersatt markerad text blir ren text: fetstil och länkar försvinner.
- Claude Code-dikteringen kräver claude.ai-inloggning och lokal mikrofon. Den går inte att använda i molnsessioner (t.ex. de schemalagda körningarna).
- Röstläge där Claude *pratar tillbaka* i Claude Code (AlphaSignal 16 dec) och påståendet att Claude Code nu kan "chatta mitt i en uppgift" (AlphaSignal 18 dec) har inte bekräftats i någon förstahandskälla. Det är inte samma sak som `/voice`.

## Så kan Martin använda det

- **Längre prompter till /kort-flödet:** den dyraste delen av en bra prompt är kontexten (vilka filer, vad som inte får röras, vad som gick fel). Med `/voice tap` och `"language": "swedish"` kan du prata in den i stället för att korta ner den. Kombinera med "Words to recognize"-tanken genom att nämna komponent- och samlingsnamn tydligt.
- **Quick write för allt runt koden:** PR-beskrivningar på GitHub, Trello-kort, mejl och Slack. Lägg till projektnamn som adon-infotech, adon-crm och vanliga MongoDB-samlingar i "Words to recognize".
- **Tänk på `language`:** sätter du svenska i Claude Code svarar Claude också på svenska. Vill du ha engelska commit-meddelanden och kommentarer i ett repo, skriv det som regel i det repots CLAUDE.md.
- Om du kör Claude Code med API-nyckel i något projekt fungerar inte dikteringen där. Logga in med claude.ai-kontot i de terminaler där du vill prata.

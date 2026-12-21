---
titel: TasteLab – ge agenten visuell feedback på skisser innan den skriver UI-kod
datum: 2026-12-21
kalla: https://github.com/postHog/tastelab
nyhetsbrev: TLDR Dev
taggar: [mcp, claude-code, ui, design, prototyper, posthog]
relevans: hög
---

Lästa källor: README (lagrad kopia från 16 dec) och <https://www.everydev.ai/tools/tastelab>.

## Sammanfattning

Kodagenter bygger ofta färdigt UI innan man vet vad man vill ha. TasteLab från PostHog är ett lokalt webbgränssnitt med MCP-server. Agenten skickar HTML-skisser, textvarianter eller frågor, du betygsätter, ändrar text och ritar i webbläsaren, och agenten får strukturerad feedback innan den rör produktionskoden.

## Nyckelpunkter

- Två MCP-verktyg: `create_round` (1–12 objekt, väntar tills du skickar in) och `get_feedback` (hämtar svaret om klienten hann få timeout).
- Objekttyper: `ui`, `animation`, `pair` (A/B), `copy` (2–3 textvarianter), `url` (bara localhost) och `question` (text, val, skala 1–5 eller skiss).
- Betyg med tangenterna A (accept), M (maybe) och R (reject). Text går att redigera direkt i skissen.
- "Wrong direction – rethink from scratch" startar en ny runda.
- Egna designtokens läses från `.tastelab/tastelab.toml`, så skisserna liknar produkten.

## Konkret: kommandon, inställningar, exempel

```bash
# macOS/Linux (skriptet kontrollerar SHA-256, lägger binären i ~/.local/bin)
curl -fsSL https://raw.githubusercontent.com/PostHog/tastelab/main/install.sh | sh
# eller från källkod
cargo install --git https://github.com/PostHog/tastelab

claude mcp add --transport stdio tastelab -- tastelab mcp
tastelab init        # skapar .tastelab/tastelab.toml
```

På Windows: hämta `tastelab-windows-x64.zip` från Releases och lägg exe-filen i PATH som `tastelab.exe`.

Delad konfiguration i `.mcp.json`:

```json
{ "mcpServers": { "tastelab": { "command": "tastelab", "args": ["mcp"] } } }
```

Webbgränssnittet ligger på `127.0.0.1:4179`, eller nästa lediga port.

Exempelprompt (egen):

> Öppna en TasteLab-runda med tre layouter för kundlistans filterpanel innan du skriver React-kod. Använd våra tokens. Fråga också om täthet på skala 1–5.

## Begränsningar

- Mycket ungt: version 0.1.0, sex commits och cirka 100 stjärnor vid läsningen.
- Ingen licens hittades. Kontrollera det före användning på jobbet.
- README säger inte var rundor och skisser sparas eller hur länge.
- Skisserna är HTML, inte era riktiga komponenter. Vägen till React återstår.
- Lyssnar bara lokalt och kör skisser i sandlådade iframes, men daemon-läget nämner ingen autentisering.

## Så kan Martin använda det

- **Steg noll i /kort för UI-kort** i adon-crm: en runda med två–tre riktningar, sedan implementation av vinnaren. Bäst när kortet saknar design.
- **Lägg in era färger och typsnitt** i `tastelab.toml` en gång, så blir skisserna jämförbara med det som finns.
- **Copy-varianter:** knapptexter, tomma lägen och felmeddelanden på svenska går snabbt att välja mellan.
- **Utan installation:** be Claude Code skriva tre fristående HTML-filer och ge feedback i chatten. Samma idé, sämre återkoppling.
- Efteråt, för själva koden: [Whiteboard](2026-12-19-whiteboard-visuell-kodgranskning.md).

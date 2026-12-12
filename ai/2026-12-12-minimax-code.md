---
titel: MiniMax Code – öppen terminalkodagent med ACP och egen modell
datum: 2026-12-12
kalla: https://github.com/MiniMax-AI/minimax-code
nyhetsbrev: TLDR Dev (från "Värt att kolla senare" 2026-12-11)
taggar: [kodagenter, acp, zed, cli, byok, jamforelse-claude-code]
relevans: medel
---

## Sammanfattning

MiniMax Code (kommando `mcode`) är MiniMax öppna terminalkodagent, i stort sett en motsvarighet till Claude Code. Den har ett interaktivt TUI, ett headless-läge för skript och CI, och stöd för **Agent Client Protocol (ACP)** så att den kan köras i editorer som Zed. Förstahandskoden är MIT-licensierad. Den kör MiniMax egna modeller som standard men tar egna leverantörer via OpenAI- eller **Anthropic-kompatibla** API:er. TLDR Dev påstod att den använder 57 % färre tokens än Claude Code med samma modell; det påståendet hittades inte i README eller på Zeds sida och är overifierat.

## Nyckelpunkter

- **Tre ingångar:** `mcode [prompt]` (TUI), `mcode exec [prompt]` (headless för CI), `mcode acp` (editorer).
- **Lightweight-läge:** `mcode --mode lightweight "…"` skickar inga verktygsscheman och kan alltså inte läsa eller ändra filer – billig frågestund.
- **Egen modell (BYOK):** API-format `openai-completions`, `openai-responses` och `anthropic-messages`. Konfig sparas under `custom_provider` i profilens `config.yaml`.
- **Projektinstruktioner:** `mcode init .` skapar eller uppdaterar `AGENTS.md` (inte CLAUDE.md).
- **Utbyggnad:** plugins (officiella, lokala eller från GitHub), inbyggda skills, subagenter, MCP och hanterade connectors. Hooks nämns inte i README.
- **ACP/Zed:** listad i ACP-registret; kan installeras därifrån i Zed eller köras manuellt.
- **Versioner (okt–dec 2026):** källkoden är en 0.6.3-preview, publicerat CLI `@minimax-ai/code@0.6.9`, ACP-paketet `@minimax-ai/code-acp@0.8.8`.

## Konkret: kommandon, inställningar, exempel

Installation:

```bash
# macOS/Linux/WSL (installerar i ~/.minimax-code)
curl -fsSL https://filecdn.minimax.chat/public/install.sh | bash

# eller via npm (Node 22.19+, 24.2+, 25 eller 26)
npm install -g @minimax-ai/code@latest --registry=https://registry.npmjs.org/ \
  --ignore-scripts=false --include=optional \
  --allow-scripts=@minimax-ai/code,better-sqlite3

mcode --version
mcode login --region global
```

Egen leverantör (exempel med Anthropic-format; namn och URL är platshållare):

```bash
export MCODE_PROVIDER_API_KEY=...
mcode provider add --name min-leverantor \
  --base-url https://example.com/v1 \
  --api-format anthropic-messages \
  --model <modellnamn> \
  --api-key-env MCODE_PROVIDER_API_KEY --use
```

ACP i Zed (manuellt):

```bash
npx @minimax-ai/code-acp@0.8.8 acp
```

## Begränsningar

- Dokumentationssidan (`agent.minimax.io/docs/cli/features` → `code.minimax.io`) kunde inte läsas; fullständig funktionslista, SDK, hooks och tokenjämförelsen är okontrollerade.
- README-kopian som lästes var från slutet av oktober och kan vara inaktuell.
- Kräver MiniMax-konto med krediter eller egen API-nyckel; Alpine/musl stöds inte av installationsskriptet.
- Kodbidrag tas bara emot från repo-medarbetare. Desktopappens källkod är inte publicerad.
- `curl | bash` från en CDN – granska skriptet innan körning på jobbdator.

## Så kan Martin använda det

- **Jämförelse, inte byte:** intressant som referens för hur andra byggt Claude Code-liknande verktyg (headless-läge, ACP, AGENTS.md). Claude Code har mognare skills/hooks-ekosystem.
- **AGENTS.md vs CLAUDE.md:** fler verktyg standardiserar på `AGENTS.md`. Överväg att i Navigator/adon-crm ha en `AGENTS.md` med gemensamma regler och låta `CLAUDE.md` referera till den, så att teamet kan använda olika agenter mot samma instruktioner.
- **Tokenpåståendet:** om det någon gång blir relevant – testa själv med samma modell och samma uppgift (t.ex. en avgränsad Trello-kort-implementation) och jämför tokenåtgång, i stället för att lita på siffran.

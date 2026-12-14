---
titel: Supabase CLI v3 – lokalt som standard, bekräftelse för fjärrändringar och läsbehörig felsökning för agenter
datum: 2026-12-14
kalla: https://supabase.com/blog/supabase-cli-v3-agentic-debugging
nyhetsbrev: TLDR DevOps
taggar: [cli, agenter, säkerhet, databaser, felsökning, claude-code]
relevans: medel
---

## Sammanfattning

Supabase har gjort om sitt CLI (v3.0.0 släpptes 2 nov 2026; bloggposten är från 10 dec) så att kodagenter kan använda det säkert. Martin använder MongoDB och inte Supabase, men designen är ett bra mönster för hur ett CLI, eller ett eget skript, ska bete sig när en agent kör det:

1. **Lokalt som standard.** Kommandon som kan köras lokalt riktas mot den lokala stacken om man inte uttryckligen säger `--remote`.
2. **Fjärrändringar kräver bekräftelse**, och CLI:t frågar inte agenten. Det stoppar och säger att agenten ska fråga användaren.
3. **Läsbehörig felsökning utan bekräftelse:** loggar och SELECT-frågor mot produktion som returnerar JSON.

## Nyckelpunkter

- `supabase db push` går mot den lokala databasen och skriver ut `Target: local stack (127.0.0.1:54322)`. Med `--remote` riktas det mot det länkade projektet, eller mot `--remote=<project-ref>`, en branch eller en databas-URL.
- Ändrande fjärrkommandon listar ändringarna och frågar, med **Nej som standardsvar**. I en agentkörning stoppar kommandot med meddelandet: "This is an agent run: ask the user before re-running with --yes."
- CI misslyckas utan `--yes`.
- När CLI:t upptäcker en kodagent svarar det i JSON, och felen kan innehålla ett förslag på nästa steg.
- **Felsökning:**
  - `supabase logs --remote --since 24h --output-format json --sql "..."` läser projektets loggar och kan filtrera på tjänst, nivå och tid. Request-id finns i svarshuvudet `sb-request-id`.
  - `supabase db query --remote --read-only "select ..."` accepterar bara läsande satser.
- `config.jsonc` är standard för nya projekt sedan 3.4.0. Kommandon: `supabase config validate`, `convert` och `diff`.
- pg-delta är ny motor för schemadiff, och flaggor/miljövariabler går nu före konfigfilen.
- Supabase föreslår att CLI:ts agentinstruktioner läggs i AGENTS.md eller CLAUDE.md, men CLI:t kan inte kontrollera att användaren faktiskt fick frågan.

## Konkret: kommandon, inställningar, exempel

Migrering av CI från v2 till v3:

```bash
# före (v2)
supabase db push
supabase functions deploy
# efter (v3)
supabase db push --yes --remote
supabase functions deploy --yes
```

Felsöka en enskild request:

```bash
supabase logs --remote --since 24h --output-format json \
  --sql "select source, timestamp, event_message from logs where log_attributes['request_id'] = '<sb-request-id>'"
```

## Begränsningar

- Bloggposten är en lansering; den fullständiga listan över borttagna kommandon finns i migreringsguiden, som inte lästs här.
- "Bekräftelse" bygger på att agenten följer instruktionen. Det är ett skyddsräcke, inte en garanti.

## Så kan Martin använda det

- **Kopiera mönstret till egna skript** i adon-infotech och adon-crm (seed, migreringar, datafix mot MongoDB):
  - `--target=local` som standard.
  - `--remote` plus `--yes` krävs för produktion.
  - Upptäck agentkörning via en miljövariabel (t.ex. att `CLAUDECODE` är satt), och stoppa med ett tydligt "fråga användaren".
  - `--json` som utdata.
- **Läsbehörig felsökning för Claude Code:** skapa en MongoDB-användare med bara `read`-roll och ett skript `scripts/db-query.mjs --read-only` som Claude får köra utan att fråga, med skrivande kommandon spärrade i `settings.json`. Det ger samma "felsök i produktion utan risk" som Supabase beskriver.
- **CLAUDE.md-rad:** "Ändringar mot fjärrdatabas eller deploy kräver att du frågar mig först, även om kommandot har `--yes`."
- Passar ihop med [Cloudflare cf CLI för agenter](2026-12-10-cloudflare-cf-cli-for-agenter.md), som har samma idé om JSON-utdata och agentvänliga fel.

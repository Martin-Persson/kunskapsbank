---
titel: OpenAI:s färdiga kodgranskningsagent i Agents API
datum: 2026-12-24
kalla: https://developers.openai.com/api/docs/guides/agents-api/prebuilt-agents/code-review
nyhetsbrev: TLDR AI
taggar: [kodgranskning, pr-review, agenter, github, ci, openai]
relevans: hög
---

> Läst: docs-sidan för kodgranskningsagenten och översiktssidan för Agents API (<https://developers.openai.com/api/docs/guides/agents-api/overview>). Själva sidinnehållet kom till stor del som sammanfattning, så kontrollera exakta parameternamn mot API-referensen innan något byggs.

## Sammanfattning

OpenAI har släppt en färdig granskningsagent (`openai-code-review-v1`) i sitt Agents API (beta). Den bygger på de promptar och inställningar OpenAI använder internt och letar efter **regressioner** i en pull request innan merge. Den jämför head-commiten mot merge-basen, följer samma indata genom gammal och ny kod, letar efter en anropare som faktiskt kan trigga felet och kontrollerar om ett test eller en guard redan utesluter det. Fynden rangordnas efter påverkan, citerar koden och rapporten listar beslut som behöver en människa samt filer agenten *inte* läste.

Det intressanta för Martin är inte OpenAI-produkten i sig utan metoden – den går att kopiera rakt in i en Claude Code-baserad granskning.

## Nyckelpunkter

- **Vad den är:** en mall som paketerar modell, granskningsinstruktioner och skrivskyddade GitHub-verktyg (GitHubs MCP-server i read-only-läge). Ingen sandlåda behövs (`environment: {"type": "none"}`).
- **Metod:** diff mot merge-bas → spåra indata genom gammal och ny kod → hitta en verklig anropare → kolla om test/guard skyddar. Exempel i docs: en default-offset som ändras från 0 till 20 gör att anropare hoppar över första sidan.
- **Stabilitetskontroll:** agenten kontrollerar base-tip, head och antal ändrade filer före och efter granskningen. Har något ändrats avbryter den, och anroparen får hämta ny PR-data och starta om.
- **Rapport:** Markdown i sista meddelandet; fynd rangordnade efter påverkan; lista över olästa sökvägar; beslut som kräver människa. Ingen dokumenterad svårighetsskala.
- **Anpassning per session:** `agent`-objektet kan ersätta modell, resonemangsnivå, instruktioner, verktyg, utdataformat och subagenter. Subagenter är avstängda som standard (`multi_agent.enabled`, `max_concurrent_subagents`).
- **Oberoende andra granskning:** OpenAI rekommenderar en *separat* session som får första rapporten som utkast och ska verifiera varje fynd mot den låsta källan – subagenter ersätter inte detta.
- **Fler färdiga agenter:** CI-diagnos och säkerhetsgranskning (inte lästa).
- **Pris:** modellens vanliga API-priser; inget separat pris för granskningsagenten.

## Konkret: kommandon, inställningar, exempel

Flödet enligt docs (parafraserat, Python-SDK):

1. GitHub fine-grained token med läsrätt på *Contents* och *Pull requests*, lagrad som `GITHUB_TOKEN` på servern – aldrig i prompt eller kod.
2. Skapa ett vault (`client.beta.agents.vaults.create`) och en credential (`vaults.credentials.create`) med `auth.type = "static_bearer"` och `mcp_server_url = https://api.githubcopilot.com/mcp/readonly`.
3. Starta session:

```python
client.beta.agents.sessions.create(
    agent_id="openai-code-review-v1",
    environment={"type": "none"},
    vault_ids=["vault_123"],
    input="Review https://github.com/OWNER/REPO/pull/123.\n"
          "merge_base: <merge_base_commit.sha>\n"
          "base_tip: <base.sha>\nhead: <head.sha>\nchanged_files: <antal>",
)
```

4. Polla `GET /v1/agents/sessions/{id}/turns` tills turen är klar, läs sedan `.../items`.
5. I GitHub Actions: token som repo-secret `AGENT_GITHUB_TOKEN`, skickas bara i ett betrott steg.

Värt att notera: alla SHA:er ska vara fullständiga och `changed_files` ska räkna *alla* filer, även bortom första sidan i GitHubs API.

## Begränsningar

- Beta (`client.beta.*`, header `OpenAI-Beta: agents=v1`); detaljer kan ändras.
- Ingen dokumenterad tröskel för allvarlighetsgrad och ingen lista över vad som ignoreras.
- Skrivskyddad – den postar inte själv kommentarer i PR:en enligt det som lästes; det får anroparen göra.
- Inget stöd för instruktionsfil i repot (typ AGENTS.md) nämns; anpassning sker i API-anropet.

## Så kan Martin använda det

- **Låna metoden till Claude-granskningen i adon-crm och adon-infotech.** Lägg in i er granskningsprompt/skill: "För varje möjlig regression: hitta en konkret anropare i kodbasen, och kontrollera om ett test eller en guard redan stoppar den. Rapportera bara fynd där du hittat en anropare." Det minskar brus jämfört med generella "kodlukt"-kommentarer. Jämför med [Anthropics riskstyrda kodgranskning](../claude/2026-12-22-anthropic-riskstyrd-kodgranskning.md).
- **Kräv lista över olästa filer.** Be granskningsagenten avsluta med "filer jag inte läste" – då ser den mänskliga granskaren var luckorna finns.
- **Lås SHA:erna.** I CI-jobbet: skicka med merge-bas och head-SHA och låt agenten avbryta om PR:en fått nya commits under granskningen – annars granskar den fel version.
- **Andra granskning som separat körning.** En andra Claude-session som bara ska *verifiera* första rapportens fynd är billig och tar bort falska larm innan de hamnar i PR:en.
- **Skrivskyddad token.** Samma princip som i [CI-egress-anteckningen](2026-12-23-ci-egress-kontroll.md): granskningsagenten behöver bara läsrätt.

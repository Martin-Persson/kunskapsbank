---
titel: Anropa en MCP-server direkt från egen backendkod med fetch (Ben Newton)
datum: 2026-12-26
kalla: https://benenewton.com/blog/call-mcp-server-from-server-code
nyhetsbrev: TLDR AI
taggar: [mcp, typescript, backend, json-rpc, webhooks, sakerhet]
relevans: medel
---

> Läst: hela inlägget (publicerat 24 dec). Exemplet bygger på författarens egen tjänst VitalWall.

## Sammanfattning

En MCP-servers HTTP-endpoint är i grunden en vanlig JSON-RPC-POST. Därför kan vanlig backendkod anropa MCP-verktyg direkt, utan MCP-SDK och utan någon modell i loopen. Ben Newtons exempel: en betalningswebhook postar "betalning klar" till en vägg via samma `post_item`-verktyg som en agent skulle använda.

Poängen är att deterministiska, redan bestämda handlingar inte behöver en agent. En agent i mitten ger ett extra modellanrop, latens och risk för fel verktygsval. Finns det ett riktigt REST-API ska man använda det. MCP-vägen är för när MCP-servern finns men REST-API:t saknas eller saknar just den operation man behöver.

## Nyckelpunkter

- **Samma verktyg, samma validering** för agenter och egen kod. MCP-servern har redan autentisering, indatakontroller och en upptäckbar verktygslista (`tools/list`).
- **Autentisering:** bearer-token från serverns miljövariabel, aldrig i klienten. En token per jobb med minsta möjliga scope. OAuth-servrar passar dåligt för bakgrundsjobb: "a cron job can't click Allow."
- **Behörighet ska kontrolleras vid varje verktygsanrop** (scope plus ägarskap av posten), inte en gång vid anslutning.
- **`isError`-fällan:** ett verktygsfel kan komma som HTTP 200 med `result.isError: true`. Att bara kolla `res.ok` missar felet.
- **Omförsök kan köra verktyget två gånger** om svaret försvinner. JSON-RPC-`id` skyddar inte; verktyget behöver ett eget idempotensargument, annars ska automatiska omförsök stängas av.
- **Protokollversioner skiljer sig:** spec 2025-11-25 och äldre kräver `initialize` + `initialized` och ibland ett sessions-id – där fungerar inte en enda POST. Spec 2026-07-28 har ingen handskakning men kräver headers som `MCP-Protocol-Version`, `Mcp-Method` och `Mcp-Name` samt ett `_meta`-block.
- Servern kan svara med JSON eller en event stream (`data:`-rader), så `res.json()` kan fallera. Använd det officiella TypeScript-SDK:t när sessioner eller strömmar är inblandade.
- **Prompt injection åt andra hållet:** text du postar via ett verktyg kan senare hamna i en agents kontext. Bygg meddelanden av kontrollerade fält och märk extern text.

## Konkret: kommandon, inställningar, exempel

```bash
# Se vilka verktyg servern har
curl -s https://vitalwall.com/mcp \
  -H "Authorization: Bearer $VITALWALL_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

```ts
// Node 18+, ingen SDK (förenklad efter artikelns hjälpfunktion)
async function callTool(name: string, args: Record<string, unknown>) {
  const res = await fetch(process.env.MCP_URL!, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.MCP_TOKEN}`,
      "Content-Type": "application/json",
      Accept: "application/json, text/event-stream",
    },
    body: JSON.stringify({ jsonrpc: "2.0", id: 1, method: "tools/call", params: { name, arguments: args } }),
    signal: AbortSignal.timeout(5000),
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  const body = await res.json();
  if (body.error) throw new Error(body.error.message);
  if (body.result?.isError) throw new Error(body.result.content?.[0]?.text ?? "Tool error");
  return body.result;
}

await callTool("post_item", { wall_id: process.env.WALL_ID, content: "Payment cleared: $129.00" });
```

## Begränsningar

- Hjälpfunktionen hanterar bara JSON-svar och stateless servrar utan handskakning. Mot andra MCP-servrar kan den gå sönder.
- Hårdkodade verktygsnamn går sönder när servern döper om dem.
- Rate limits, loggning och versionshantering tas inte upp.

## Så kan Martin använda det

- **adon-crm:** om en extern tjänst bara erbjuder MCP (inget REST-API) kan en Next.js-route handler eller server action anropa den direkt med mönstret ovan, t.ex. från en webhook. Lägg token i serverns miljövariabler och kör aldrig anropet från klienten.
- **Egna MCP-servrar:** bygger Martin en MCP-server för adon-infotech (så att Claude Code kan läsa data) kan samma server återanvändas från backendkoden i stället för att bygga ett separat internt API. Då gäller samma validering för agent och kod.
- **Testning:** `callTool` är lätt att använda i Vitest/Jest-integrationstester mot en lokal MCP-server – kontrollera både `res.ok` och `isError`.
- **Idempotens:** för verktyg som skapar poster i MongoDB, ta emot en `idempotencyKey` och spara den med ett unikt index, så att omförsök inte skapar dubbletter.

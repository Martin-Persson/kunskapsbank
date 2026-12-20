---
titel: Workload Authorization Grant (WAG) – egen identitet för varje AI-agent via OAuth
datum: 2026-12-10
kalla: https://claude.com/blog/workload-authorization-grant
nyhetsbrev: TLDR AI
taggar: [mcp, oauth, sakerhet, agenter, managed-agents, identitet]
relevans: medel
---

## Sammanfattning

WAG är en öppen standard byggd på OAuth som ger varje bakgrundsagent en egen, spårbar identitet och avgränsad åtkomst. Den ersätter delade API-nycklar och servicekonton. Anthropic tillkännagav den 8 dec 2026, och den är samförfattad med OpenAI, Okta, Defakto och Ping Identity. Den finns som IETF Internet-Draft: [draft-carleton-workload-authz-grant](https://datatracker.ietf.org/doc/html/draft-carleton-workload-authz-grant). Utkastet är individuellt och informativt, inte IETF-standard.

Problemet med delade nycklar: man kan inte se vilken agent som anropar, agenterna får mer åtkomst än de behöver, och vill man stänga av en agent måste nyckeln bytas för alla.

## Nyckelpunkter

**Flödet enligt utkastet:**

1. **Engångsuppsättning:** en admin registrerar plattformens Workload Identity Provider (WIP) hos varje auktoriseringsserver (AS) med issuer och nycklar. Ingen klient-registrering, inget client ID eller secret.
2. **Per agent:** plattformen skapar agenten med ett opakt id som aldrig återanvänds. Inget skickas till AS.
3. **Per åtkomst:** agenten hämtar en WAG (en JWT) från sin WIP och gör ett vanligt OAuth-tokenanrop:
   ```
   grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer
   assertion=<WAG-JWT>
   resource=https://mcp.example.com   # RFC 8707, rekommenderas
   ```
4. AS validerar och utfärdar en access token enligt sin egen policy. Nya agenter accepteras vid första kontakt.

**JWT-detaljer:**

- Headern har `typ: oauth-wag+jwt`, och AS måste avvisa allt annat.
- Obligatoriska claims: `iss`, `sub` (agent-id), `aud`, `exp`, `iat`, `jti`. Valfria: `scope` och `nickname`, som bara får visas och aldrig styra behörighet.
- Inga refresh tokens. Assertionerna ska vara kortlivade.
- Fel returneras som `invalid_grant`, `invalid_scope` eller `invalid_target`.

**Stöd i dag:**

- Claude Managed Agents utfärdar WAG från ett credential vault (privat beta).
- Claude Tag har det i publik beta.
- Datadog och PostHog stöder WAG i sina MCP-servrar.
- Defakto som IdP; Okta bygger stöd.

## Konkret: att ta emot WAG i en egen MCP-server/SaaS

1. Registrera den betrodda WIP:en (issuer + JWKS-URL, så att nycklarna kan roteras).
2. Validera JWT:n: kontrollera `typ`, signaturen mot JWKS, att `aud` är din AS, `exp` och `jti` (skydd mot replay).
3. Mappa claims till behörigheter. Begränsa hur många nya agenter som tillåts per registrerad WIP.
4. Logga `sub` per anrop, så att varje agent kan spåras och stängas av individuellt.

## Begränsningar

- Delegering för en användares räkning ("on behalf of user") ligger utanför utkastet.
- Proof of possession saknas; det är en bearer-assertion. Replay-hantering och ägarskap för agenter är öppna frågor.
- Allt är beta och utkast och kan ändras.

## Så kan Martin använda det

- Om adon-crm eller adon-infotech någon gång exponerar en **MCP-server** för agenter: designa redan nu för en identitet per agent och avgränsade tokens, inte en delad API-nyckel i `.env`.
- Även utan WAG går principen att tillämpa direkt: ge varje automatisk agent (CI-bot, schemalagd Claude-uppgift) en egen token med minsta möjliga scope, så att den kan återkallas separat.
- Bevaka Okta-stödet. Det avgör om WAG blir praktiskt i vanliga SaaS-miljöer.

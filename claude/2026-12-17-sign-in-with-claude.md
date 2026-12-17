---
titel: Sign in with Claude – logga in i appar och plugins med Claude-kontot (beta)
datum: 2026-12-17
kalla: https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude
nyhetsbrev: TLDR AI
taggar: [claude, oauth, oidc, plugins, connectors, mcp, autentisering]
relevans: medel
---

Lästa källor: artikeln <https://claude.com/resources/articles/connect-plugins-with-claude-account> (den TLDR länkade till), changeloggen <https://claude.com/changelog/sign-in-with-claude-is-now-available> (2026-12-16), översiktsdokumentationen, flödessidan (`.../sign-in-with-claude-flow`) och sidan för connectors (`.../sign-in-from-your-connector`). Ej lästa (hämtningen stoppades): setup-sidan, sidan med endpoints/parametrar och sidan med scopes/claims.

## Sammanfattning

Sedan 2026-12-16 kan användare skapa konto i och logga in på stödda plugins med sitt Claude-konto. Utvecklare kan lägga till "Sign in with Claude" som inloggningsalternativ i sin egen app, webbplats eller connector genom att skapa en OAuth-app i Claude Console. Det är ett vanligt OpenID Connect-flöde (authorization code + PKCE) där Anthropic är identitetsleverantör. Appen får namn och e-post som användaren godkänt – aldrig Claude-inloggningen, och ingen rätt att använda Claude eller debitera användaren (det är en separat funktion, "linked billing").

Beta på Free, Pro, Max, Ultra och Team; endast för kontoskapande och inloggning.

## Nyckelpunkter

- **Två ingångar:** (1) en "Continue with Claude"-dialog när någon lägger till din connector i Claude (Anthropic måste slå på den för listningen), (2) en "Sign in with Claude"-knapp på din egen inloggningssida.
- **Användaren ser:** appens namn och "Confirm your identity" + "Share your email address" (plus namn med scope `profile`). Efter godkännande går webbläsaren tillbaka till appen med en signerad ID-token.
- **Plugins som redan stöder det:** bl.a. Airtable, Clerk, Netlify, Sentry, Supabase, Vercel, Webflow, Zapier och monday.com.
- **Krav för connector-ägare:** remote connector med "Authentication requirement" = "Always required", Verified-listning (inte Community), Admin-roll i Console-organisationen, hemsida på en domän du kan bevisa att du äger.
- En ny app startar i testläge där bara testanvändare kan logga in. Publicering kräver granskning av Anthropic.
- Varje app får ett eget `sub` för samma person.

## Konkret: kommandon, inställningar, exempel

Endpoints:
- Authorize: `https://auth.claude.com/oauth/authorize`
- Token: `https://auth.claude.com/v1/oauth/token`
- PAR (valfritt): `https://auth.claude.com/v1/oauth/par` (request_uri giltig 600 s)
- Issuer: `https://identity.anthropic.com/users`
- Signering: ES256 som standard (RS256 valbart).

Flöde:
1. Bygg authorize-URL med `response_type=code`, `client_id`, `redirect_uri`, `scope=openid email` (+ `profile`), `state`, `nonce`, `code_challenge`, `code_challenge_method=S256` (PKCE krävs).
2. I callback: kontrollera `state` mot sessionen, att `iss` är `https://identity.anthropic.com/users`, och om `error` finns.
3. Byt koden (engångs, giltig 5 min) mot token: POST JSON med `grant_type=authorization_code`, `code`, `code_verifier`, `redirect_uri`, `client_id` och klientautentisering (JWT client assertion, eller client secret för konfidentiella appar).
4. Validera ID-token: signatur, `iss`, `aud` = ditt client ID, `exp`, `nonce`. Access-token behövs inte för ren inloggning.
5. Koppla konto via `sub`, inte e-post. E-postmatchning måste vara exakt (gemener A–Z). Konton utan verifierad e-post måste logga in på annat sätt först.

`offline_access` ger refresh-token (slås på i appens Permissions-flik).

Skiss för Next.js (egen kod, inte från dokumentationen) – eftersom det är standard-OIDC bör en generisk provider i Auth.js fungera:

```ts
// auth.ts (Auth.js v5) – skiss, kontrollera mot setup-sidan innan användning
{
  id: "claude",
  name: "Claude",
  type: "oidc",
  issuer: "https://identity.anthropic.com/users",
  clientId: process.env.CLAUDE_CLIENT_ID,
  clientSecret: process.env.CLAUDE_CLIENT_SECRET,
  authorization: { params: { scope: "openid email profile" } },
  checks: ["pkce", "state", "nonce"],
}
```

Om issuerns discovery-dokument inte ligger på standardadressen måste endpoints anges manuellt – discovery-URL:en stod inte på de lästa sidorna.

## Begränsningar

- Beta: endpoints, parametrar och beteende kan ändras; kanske inte lämpligt för produktion.
- Vissa medlemmar i Claude Enterprise-organisationer kan inte logga in med Claude – alla konton behöver ett annat inloggningssätt också.
- Dialogen visas inte för Enterprise-medlemmar eller i mobilapparna.
- Anthropic meddelar inte appen när en användare raderar sitt Claude-konto.
- Linked Identity Terms: du måste ha en integritetspolicy för inloggningsdata och radera den inom 30 dagar efter att kontot stängts.
- Desktop-, mobil- och CLI-appar får inte hämta callback-resultatet genom att polla backend.

## Så kan Martin använda det

- **adon-crm:** om CRM:et ska exponeras som connector/MCP-server mot Claude ger detta en smidig onboarding – användaren skapar konto direkt från Claude. Kräver dock Verified-listning, så det är mer aktuellt när produkten är publik.
- **Som extra inloggningsalternativ** i en Next.js-app (Auth.js med generisk OIDC-provider). Behåll alltid e-post/lösenord eller annan IdP eftersom vissa Enterprise-användare spärras.
- Koppla användare på `sub` i MongoDB (t.ex. `accounts`-collection med `{ provider: "claude", sub }` och unikt index) – inte på e-post.
- Läs setup-sidan och sidan om scopes/claims innan något byggs (de kunde inte läsas i dag).

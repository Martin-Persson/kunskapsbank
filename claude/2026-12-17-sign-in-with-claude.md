---
titel: Sign in with Claude – logga in i appar och plugins med Claude-kontot (beta)
datum: 2026-12-17
kalla: https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude
nyhetsbrev: TLDR AI
taggar: [claude, oauth, oidc, plugins, connectors, mcp, autentisering]
relevans: medel
---

Lästa källor: artikeln <https://claude.com/resources/articles/connect-plugins-with-claude-account> (den TLDR länkade till), changeloggen <https://claude.com/changelog/sign-in-with-claude-is-now-available> (2026-12-16), översiktsdokumentationen, flödessidan (`.../sign-in-with-claude-flow`) och sidan för connectors (`.../sign-in-from-your-connector`). **Uppdaterad 2026-12-19:** setup-sidan, endpoints/parametrar (ca 80 % ordagrant) och scopes/tokens/claims är nu lästa. Se avsnittet "Tillägg 2026-12-19" längst ned.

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

Discovery-dokumentet ligger på standardadressen för issuern (se tillägget nedan), så `issuer` räcker. Klienthemligheten måste dock skickas i body (`client_secret_post`), och HTTP Basic stöds inte. Auth.js/oauth4webapi använder Basic som standard, så lägg till `client: { token_endpoint_auth_method: "client_secret_post" }` i providern.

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
- Setup- och claims-sidorna är nu lästa (se nedan). Viktigast vid bygget: `client_secret_post`, rotation av refresh-token utan grace period och att `email_verified` kan saknas.

## Tillägg 2026-12-19: setup, endpoints, scopes och claims

Källor: <https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-setup>, <https://platform.claude.com/docs/en/manage-claude/oauth-apps/endpoints-and-parameters>, <https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims>.

### Registrering och publicering

- Skapas i en **Claude Console-organisation** (inte claude.ai) som använder första parts-API:t. Kräver Admin-roll. Sida: <https://platform.claude.com/customers/oauth-apps> → **Create**.
- Fält: App name, "What the app can do" = *Sign in with Claude for individuals*, Authentication mode (klienttyp) och Redirect URI. Acceptera Linked Identity Terms.
- **Testläge:** max 10 testanvändare (fliken Settings). Skaparen är testanvändare automatiskt.
- **Publicering:** *Submit for review*. Kräver bevis på ägarskap av hemsidans domän via TXT-post ("Prove your domain"), hemsida på egen domän (inte delad hostingdomän), konfidentiell klientautentisering och organisationens default workspace. Status: In review → Active eller Not approved.
- Ändrat namn, logotyp, hemsida eller ny redirect-URI i en live-app skickar den till ny granskning. Godkänns den inte inom 14 dagar begränsas inloggningen till testanvändare.
- **Bara den egna organisationen:** "Who can link" = din organisation. Då krävs ingen granskning, men bara medlemmar kan logga in. Bra för interna verktyg.

### Klienttyper

- **Confidential** (app med backend): client secret (visas en gång, skickas som `client_secret` i body) eller signerad JWT (`private_key_jwt` med t.ex. AWS, Google Cloud eller Kubernetes som identitetsleverantör; assertion max 1 h; RS/ES/PS-algoritmer, inte HS eller none).
- **Public** (desktop, mobil, CLI): bara `client_id`.
- **SPA utan backend:** token-endpointen saknar CORS, så använd en confidential client med backend, t.ex. Next.js route handlers.

### Redirect-URI:er

- Exakt matchning, inga wildcards. Undantag: `http://localhost:*/callback` matchar alla portar.
- HTTPS och inget fragment. HTTP tillåts bara för localhost, 127.0.0.1 och [::1]. Max 10 per app.

### Endpoints och discovery

| Vad | URL |
|---|---|
| Discovery | `https://identity.anthropic.com/users/.well-known/openid-configuration` |
| JWKS | `https://identity.anthropic.com/users/jwks.json` |
| Authorize | `https://auth.claude.com/oauth/authorize` |
| PAR | `https://auth.claude.com/v1/oauth/par` (svar 201, `request_uri` giltig 600 s) |
| Token | `https://auth.claude.com/v1/oauth/token` |
| Revoke | `https://auth.claude.com/v1/oauth/revoke` |

- Ingen userinfo-endpoint. Uppgifterna kommer bara från ID-token.
- Discovery: `code` + `query`, PKCE endast `S256`, auth-metoder `private_key_jwt`, `client_secret_post` och `none`, signering ES256/RS256, `authorization_response_iss_parameter_supported: true`.
- Token-body kan vara JSON eller form-urlencoded. Inga credentials i query string.
- `prompt=login` och `max_age` tvingar **inte** fram ny inloggning. Läs `auth_time` i stället.

### Scopes

- `openid` (ger ID-token), `email`, `profile` (namn). Dessa tre är aktiva från start.
- `offline_access` (refresh-token) måste först aktiveras under fliken Permissions → "Offline access".
- `billing:attribution` hör till Linked billing, inte till inloggning.

### Tokens och livslängder

- Authorization code: 5 min, engångs. Access-token: 1 h (`expires_in: 3600`), används inte för identitet. ID-token: giltig 10 min efter utfärdande. Refresh-token: upp till 1 år från första kodutbytet; förnyelse förlänger inte (se `refresh_token_expires_in`).

### ID-token-claims

- `iss`, `sub` (pairwise per app, opak sträng upp till 255 ASCII-tecken), `aud` (client ID), `iat`, `exp`, `nbf`, `jti`, `auth_time`, `nonce`.
- `email` (kan vara en Apple-relayadress), `email_verified` (finns bara när adressen är verifierad, aldrig `false`; saknas = overifierad).
- `name` (med `profile`) och `amr`: `["otp"]` (e-postlänk/kod) eller `["fed"]` (Google, Apple, Microsoft, SSO).

### Refresh-beteende (viktigt)

- **Rotation utan grace period:** varje refresh ger ett nytt refresh-token och det gamla slutar fungera direkt. Kör en refresh i taget. Att återanvända ett gammalt token kan döda de nyaste.
- Vid timeout, 429 eller 5xx: försök igen med **samma** token efter `retry-after`. Får du `invalid_grant` hade det förra anropet lyckats, och användaren måste logga in igen.
- En ny inloggning med `offline_access` kan avsluta tidigare tokens, även på andra enheter.
- ID-token från refresh saknar `nonce`, `auth_time`, `email_verified` och `amr`. Om `email` skiljer sig från den sparade adressen ska den behandlas som overifierad.

### Revoke och fel

- POST med `client_id` och `token`. Skicka senaste refresh- eller access-token för att avsluta hela "sign-in connection". Svar: `{"revoked_connection_ids": [...]}`. En tom lista betyder inte nödvändigtvis att inget avslutades.
- `access_denied` kan betyda att personen inte *får* godkänna (t.ex. vissa Enterprise-konton), inte bara att hen sa nej.
- `invalid_client` vid refresh kan bero på att Offline access stängts av. 429/5xx ska återförsökas med backoff, och 501 betyder att endpointen är avstängd.

### Uppdaterad Auth.js-skiss

```ts
// auth.ts (Auth.js v5) – fortfarande en skiss, testa mot testläget först
{
  id: "claude",
  name: "Claude",
  type: "oidc",
  issuer: "https://identity.anthropic.com/users",
  clientId: process.env.CLAUDE_CLIENT_ID,
  clientSecret: process.env.CLAUDE_CLIENT_SECRET,
  client: { token_endpoint_auth_method: "client_secret_post" }, // Basic stöds inte
  authorization: { params: { scope: "openid email profile" } },
  checks: ["pkce", "state", "nonce"],
  // Koppla konto på profile.sub; lita på e-post bara om profile.email_verified finns
}
```

För refresh i MongoDB: spara refresh-token per användare och uppdatera det atomiskt (`findOneAndUpdate` med det gamla token som villkor), så att två parallella förfrågningar inte förnyar samtidigt och slår ut varandra.

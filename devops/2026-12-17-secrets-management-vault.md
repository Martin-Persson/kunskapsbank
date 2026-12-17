---
titel: Hemlighetshantering – från .env till HashiCorp Vault och dynamiska credentials
datum: 2026-12-17
kalla: mejl – The System Design Newsletter #211 (Neo Kim och gästförfattaren Ayaan), 17 dec 2026
nyhetsbrev: System Design Newsletter
taggar: [sakerhet, hemligheter, vault, kubernetes, env, ci-cd]
relevans: medel
kalla_last: nej
---

Underlag: förhandsversionen i mejlet (gratisdelen av en betald artikel; texten slutar mitt i avsnittet om dynamiska credentials). Ingen webbversion hittades i sökningen.

## Sammanfattning

Under 2026 läckte över 543 000 fungerande credentials via publika GitHub-repon, enligt nyhetsbrevet – och att radera filen hjälper inte: nyckeln ligger kvar i git-historiken och kan fortfarande vara giltig. Artikeln går igenom varför vanliga sätt att hantera hemligheter räcker dåligt när systemet växer, och hur HashiCorp Vault löser lagring, åtkomst och livscykel.

Hemlighetshantering omfattar hela livscykeln: skapa, lagra, distribuera, rotera och återkalla – plus att hålla hemligheten borta från loggar och konfigurationsfiler.

## Nyckelpunkter

**Vanliga metoder och deras svagheter**
- `.env` och miljövariabler: håller hemligheter ur koden, men en committad `.env` ligger kvar i historiken, och den som når processen kan läsa miljön.
- Kubernetes Secrets: bara base64-kodade (inte krypterade), lagras okrypterat i etcd om inte encryption at rest är påslaget, kräver RBAC, och uppdateras inte automatiskt när databaslösenordet byts.
- Delade credentials: flera tjänster med samma databasanvändare gör rotation riskabel (allt måste uppdateras samtidigt), läckor smittar alla, och i databasloggen går det inte att se vilken tjänst som gjorde vad.

**Vault**
- Allt går via ett HTTP-API (CLI och webbgränssnitt använder samma API). Vault Core kontrollerar behörighet, routar till rätt komponent och hanterar *leases* för tidsbegränsade hemligheter.
- Autentiseringsmetoder: Kubernetes (service account-token), AWS-identiteter, AppRole (RoleID + SecretID). Efter inloggning får klienten en token kopplad till policies.
- Secrets engines monteras på sökvägar: `secret/` (KV-lagring), `database/` (databascredentials). En begäran till `database/creds/backend` hamnar hos databasmotorn.
- All data krypteras av en "security barrier" före lagring. Vault startar *sealed* och måste låsas upp: manuellt via Shamirs secret sharing (flera nyckeldelar) eller auto-unseal via KMS/HSM.
- **KV v1** sparar bara senaste värdet; **KV v2** versionshanterar (återställ efter felaktig uppdatering). Att byta en API-nyckel i Vault byter den inte hos leverantören – rotationen måste göras där också.
- **Dynamiska hemligheter:** Vault skapar tillfälliga databasanvändare per begäran med begränsad livslängd, så tjänster inte delar samma lösenord i månader. Leveransen till appar sker via Vault Agent och Kubernetes-integrationer (enligt innehållsförteckningen; den delen ingick inte i förhandsversionen).

## Konkret: kommandon, inställningar, exempel

Grundläggande Vault-CLI (standardkommandon, inte ur artikeln):

```bash
vault kv put secret/adon-crm/stripe api_key=sk_live_...   # KV v2
vault kv get -field=api_key secret/adon-crm/stripe
vault kv rollback -version=2 secret/adon-crm/stripe
vault read database/creds/backend                          # dynamisk databasanvändare
```

Grundhygien oavsett verktyg:
- `.env*` i `.gitignore` och deny-regel för agenten (`Read(.env)`).
- Secret scanning/push protection i GitHub.
- Vid läcka: **rotera först**, rensa historik sedan.

## Begränsningar

- Bara förhandsversionen lästes; avsnitten om dynamiska credentials, leases, återkallning och Vault Agent saknas.
- Siffran 543 000 och uppgiften om CISA kommer från nyhetsbrevet och är inte kontrollerade.
- Vault är tungt att drifta för ett litet team.

## Så kan Martin använda det

- **MongoDB:** ge varje tjänst (Next.js-appen, bakgrundsjobb, rapportskript) en egen databasanvändare med minsta behörighet i stället för en delad. Då kan en läckt nyckel roteras utan att allt går ner, och Atlas-loggarna visar vem som gjorde vad. Atlas stöder dessutom tillfälliga databasanvändare.
- **För adon-infotech och adon-crm** räcker troligen Vercels/hostingens krypterade miljövariabler plus GitHub secret scanning; Vault blir aktuellt först med många tjänster eller egen Kubernetes-drift.
- **Agentsäkerhet:** se till att Claude Code inte kan läsa `.env` (deny-regel + sandbox, se [omtänkta best practices](../claude/2026-12-17-omtankta-claude-code-best-practices.md)) och att cloud-sessioner bara får "network secrets", inte riktiga nycklar i miljövariabler.

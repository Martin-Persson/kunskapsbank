---
titel: Agenter ska logga in "som sig själva" – Tailscale-exemplet med Meta Muse
datum: 2026-12-16
kalla: https://tailscale.com/blog/ai-agents-tailscale-identity-tags-policy
nyhetsbrev: TLDR DevOps
taggar: [sakerhet, agenter, identitet, least-privilege, tailscale, audit]
relevans: hög
---

Källa: "The AI that logged in as me", Reza Ramezanpour, Tailscale-bloggen, 14 dec 2026.

## Sammanfattning

Författaren kopplade Meta Muse – en AI-agent med inbyggd Tailscale-connector – till sitt test-tailnet och loggade anslutningarna. Alla agentens anrop syntes som användaren själv: samma inloggning, alla hans rättigheter, inga taggar. Agenten fick alltså full åtkomst till nätverket, och i audit-loggarna gick det inte att skilja agentens handlingar från människans. Muse frågar visserligen innan varje hämtning, men frågan gäller **vart** anropet går, inte **vilken identitet** det skickas med.

Artikeln kopplar det till Simon Willisons "lethal trifecta": opålitlig indata + privat data + en väg ut. En webbsida med inbäddade instruktioner räcker för att data läcker. Lösningen är mönstret **"as itself"**: agenten får en egen, taggad identitet som policyn kan begränsa och loggarna kan följa.

## Nyckelpunkter

- "As me"-autentisering = agenten ärver alla användarens rättigheter och syns som användaren i loggar. Man kan inte blockera agenten utan att blockera sig själv.
- "As itself" = egen identitet (taggad nod), least privilege via policy, separat audit-spår.
- Agentens egna "fråga först"-dialoger skyddar inte mot fel identitet. Nätverkspolicyn är kontrollen man kan lita på.
- Lås policyn med tester så att en senare ändring inte råkar öppna upp.
- Kräv godkännande av nya enheter – när Muse återanslöt kom den tillbaka som en ny otaggad enhet ägd av användaren.

## Konkret: kommandon, inställningar, exempel

Stegen i Tailscale enligt artikeln:
1. **Auth key** i stället för webbinloggning för agenten. Auth keys kan bära förbestämda taggar.
2. **Taggar** som `tag:muse` och `tag:connector`, där bara `autogroup:admin` äger taggarna (tagOwners), så att ingen nod kan tagga om sig själv.
3. **Grants** i stället för "allow all": `autogroup:member` når allt, taggade noder bara det som uttryckligen tillåts. Muse får bara nå `tag:connector` på TCP 80, och en app-capability begränsar till två verktyg (`prom_query`, `prom_alerts`).
4. **Tests-block** i policyn: `tag:muse` → `tag:connector:80` accepteras; port 22, 443 och användarens egna maskiner nekas. Editorn vägrar spara ändringar som bryter testerna.
5. **Device approval** ("manually approve new devices"): tagga noden först (Machines → Edit ACL tags), godkänn sedan.

Kontrollera identiteten för en IP:

```bash
tailscale whois 100.x.y.z   # visar taggar, ägare och capabilities
```

Skiss av policyn (egen rekonstruktion i HuJSON, inte ordagrant från artikeln – kontrollera mot Tailscales docs):

```jsonc
{
  "tagOwners": {
    "tag:muse":      ["autogroup:admin"],
    "tag:connector": ["autogroup:admin"],
  },
  "grants": [
    { "src": ["autogroup:member"], "dst": ["*"], "ip": ["*"] },
    { "src": ["tag:muse"], "dst": ["tag:connector"], "ip": ["tcp:80"] },
  ],
  "tests": [
    { "src": "tag:muse", "accept": ["tag:connector:80"], "deny": ["tag:connector:22", "tag:connector:443"] },
  ],
}
```

## Begränsningar

- Artikeln visar inga `tailscale up`-kommandon för auth keys och taggar; de finns i Tailscales dokumentation.
- Exemplet gäller Tailscale och Meta Muse, men principen gäller alla agenter med OAuth- eller tokenåtkomst.
- Tagga andra noder först – en strikt grant kan annars stänga ute befintliga taggade servrar.

## Så kan Martin använda det

- **Egna tokens för agenter:** ge Claude Code och CI-agenter egna GitHub-tokens (fine-grained, ett repo, minsta scope) och egna MongoDB-användare (`readWrite` bara på test-databasen) i stället för dina personliga. Då syns agentens handlingar separat i Atlas- och GitHub-loggar.
- **Bryt trifectan:** en agent som läser opålitlig indata (webbsidor, mejl, issues) ska inte samtidigt ha produktionsdata och fri internetåtkomst. Gäller både adon-crm och adon-infotech-projektet.
- **Policy som test:** samma idé som Tailscales tests-block går att använda för `.claude/settings.json` – ett litet skript i CI som kontrollerar att `deny`-reglerna för t.ex. `.env` och `git push` finns kvar.
- Läs ihop med [Workload Authorization Grant](../claude/2026-12-10-workload-authorization-grant.md) och [GitLab-injektionen](2026-12-15-gitlab-dold-agentinstruktion.md).

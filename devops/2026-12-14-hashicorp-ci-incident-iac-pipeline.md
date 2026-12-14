---
titel: HashiCorps CI-incident och HCP Terraform-intrånget – IaC-pipelinen är en del av perimetern
datum: 2026-12-14
kalla: https://spacelift.io/blog/lessons-from-the-hashicorp-ci-incident
nyhetsbrev: TLDR DevOps
taggar: [säkerhet, supply-chain, terraform, ci, oidc, lockfiler]
relevans: hög
---

## Sammanfattning

I december 2026 upptäckte HashiCorp skadlig aktivitet i sina CI-system (5 dec). Den 9 dec rapporterades obehörig åtkomst inom HCP Terraform, och tjänsten stängdes av. Självhostade Terraform och Vault påverkas inte enligt HashiCorp. Spacelifts säkerhetschef (11 dec) och en forskningsnotis från Cloud Security Alliance (12 dec) går igenom vad det betyder. Båda är sekundärkällor; HashiCorps egen bulletin (HCSEC-2026-64) har inte lästs här.

Kärnbudskapet: när man inte längre kan lita på signeraren måste förtroendet förankras i något som registrerades **före** incidentfönstret, alltså hashar och artefakter publicerade före 5 dec. Och allt i en IaC-kontrollplan (state, variabler, OAuth-tokens) ska behandlas som potentiellt exponerat tills motsatsen är visad.

## Nyckelpunkter

- **Tidslinje (enligt källorna):**
  - 5 dec: skadlig aktivitet i CI. Enligt Aikido pushade två automationskonton kod som stal hemligheter till 12 repon, och inloggningsuppgifter togs från minst sex.
  - 7 dec: bulletinen publiceras. Nya releaser stoppas, och HashiCorp rekommenderar lockfiler och att pausa automatiska uppgraderingar.
  - 8 dec: inga bevis för att releaser eller signeringsnyckeln komprometterats.
  - 9 dec: obehörig åtkomst i HCP Terraform, och tjänsten stängs av.
  - 11 dec: "a small subset of customers" har påverkats.
  - 12 dec: tjänsten fortfarande nere.
- **Vad som kan ha exponerats i en IaC-plattform** (CSA:s analys, inte bekräftat):
  - providers credentials och workspace-variabler
  - state-filer (inklusive historiska versioner) och plan-resultat
  - VCS OAuth-tokens, SSH-nycklar och API-tokens
  - privata moduler och Sentinel-policyer
- **State kan innehålla hemligheter i klartext.** Att markera outputs som `sensitive` tar inte bort dem ur state.
- **Rekommenderade åtgärder (sammanslaget):**
  1. Inventera credentials, hemligheter i state och tokens.
  2. Rotera statiska molnnycklar med högst behörighet först.
  3. Granska molnens auditloggar (CloudTrail m.fl.) från 5 dec.
  4. Strama åt OIDC-förtroendet. Överväg en tillfällig deny för plattformens OIDC-utfärdare.
  5. Stoppa självhostade agenter och utfärda nya tokens innan de kopplas in igen.
- **Supply chain:**
  - Committa `.terraform.lock.hcl`.
  - Kör inte `init -upgrade` under utredningen.
  - Rensa providercacher.
  - Kör `-lockfile=readonly` i CI.
  - Pinna CLI- och modulversioner.
  - Använd "cooldown" innan nya beroendeversioner släpps in.
- **Långsiktigt:**
  - Kortlivade credentials via OIDC; citat: "The cheapest secret to rotate is the one that expires on its own."
  - Egen state-backend med kryptering, versionshantering och audit.
  - Separata roller för plan och apply.
  - En testad break-glass-väg.
  - Klassa IaC-kontrollplaner som "tier zero" i leverantörsrisken.

## Konkret: kommandon, inställningar, exempel

Hook före `init` (Spacelifts exempel):

```bash
set -euo pipefail
test -f .terraform.lock.hcl || { echo "Missing .terraform.lock.hcl"; exit 1; }
rm -rf .terraform/providers
terraform init -backend=false -input=false -lockfile=readonly
```

Registrera hashar för alla plattformar så att CI-runners och utvecklardatorer matchar:

```bash
terraform providers lock -platform=linux_amd64 -platform=darwin_arm64
```

Samma princip i GitHub Actions för npm-världen:

```yaml
- run: npm ci            # följer package-lock exakt, misslyckas vid avvikelse
- uses: actions/checkout@<full-commit-sha>   # pinna actions på SHA, inte tagg
```

## Begränsningar

- Spacelift-texten är delvis marknadsföring; hook-exemplet är Spacelift-specifikt.
- Hur angriparen kom in, och om CI-händelsen och HCP Terraform-intrånget hänger ihop, var oklart när källorna skrevs.
- CSA:s resonemang om OIDC-förtroende är en slutsats utifrån arkitekturen, inte ett rapporterat fynd.

## Så kan Martin använda det

- **Samma läxa gäller npm och GitHub Actions** i adon-infotech och adon-crm: lockfil committad, `npm ci` i CI, actions pinnade på commit-SHA, och Dependabot/Renovate med en minsta ålder innan nya versioner mergas.
- **Kortlivade credentials:** om CI deployar till moln eller MongoDB Atlas, byt statiska nycklar i GitHub Secrets mot OIDC där det går. Behåll annars så få och så snävt scopade nycklar som möjligt, och ha en rotationsrutin.
- **Agenter och hemligheter:** en Claude Code-session som kör `terraform`, `vercel` eller Atlas-CLI ärver alla miljövariabler. Ge agenten en separat, läsbehörig profil, och skydda `.env*` med permissions i `settings.json`.
- **CLAUDE.md-regel:** "Kör aldrig `npm update`, `npm install <pkg>@latest` eller `terraform init -upgrade` utan att fråga. Nya beroenden ska pinnas."
- Koppla till [Cloudflares security-audit-skill](../claude/2026-12-11-cloudflare-security-audit-skill.md) för en återkommande genomgång av CI-hemligheter.

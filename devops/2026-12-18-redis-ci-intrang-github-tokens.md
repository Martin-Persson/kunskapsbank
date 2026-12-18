---
titel: Redis CI-intrång – kapade GitHub-konton dumpade hemligheter via workflows
datum: 2026-12-18
kalla: https://redis.io/blog/security-incident-redis-development-systems-122026/
nyhetsbrev: TLDR DevOps
taggar: [säkerhet, github-actions, supply-chain, hemligheter, signering, oidc]
relevans: hög
---

Lästa källor: Redis egen [incidentrapport](https://redis.io/blog/security-incident-redis-development-systems-122026/) (uppdaterad 17 dec), StepSecuritys [tidslinje](https://www.stepsecurity.io/blog/redis-ci-account-compromise-timeline) (läst till ungefär 70 %, resten via sammanfattning) och Cloud Security Alliances [forskningsnotis](https://labs.cloudsecurityalliance.org/research/csa-research-note-redis-ci-signing-key-exposure-20261216-csa/).

## Sammanfattning

Den 14 december pushade två Redis-ingenjörers GitHub-konton 27 commits till nio repon inom en kvart. Commitarna lade till GitHub Actions-workflows som läste ut alla hemligheter som jobben hade tillgång till. Angriparen kom också åt 8,4 MB backupdata från 26 instegsdatabaser (köpta via tredjepartstjänster). Allvarligast var att ett **benchmark-repo** (`memtier_benchmark`) hade tillgång till nyckeln som signerade Redis APT-paket, eftersom dess release-jobb signerade paketindexen.

Det här är den tredje stora CI-incidenten på två veckor (efter [HashiCorp](2026-12-14-hashicorp-ci-incident-iac-pipeline.md) och "bex"). Mönstret är detsamma: angriparen behöver ingen sårbarhet i workflow-koden. **Ett konto med skrivrätt räcker**, och hemligheter som ligger på repo- eller org-nivå blir åtkomliga för vilken ny workflow som helst.

## Nyckelpunkter

**Tidslinje (UTC)**
- 8 dec: memtier_benchmark 2.6.2 släpps. Release-jobbet kör i miljön `Build` och importerar APT-signeringsnyckeln.
- 13 dec: enligt Redis tar sig angriparen in i en tjänst för testresultat och läser lagrade inloggningsuppgifter med en stulen åtkomstnyckel.
- 14 dec, 18:45–19:00: 27 commits till nio repon från två ingenjörskonton. Redis återkallar tokens och stänger av Actions i de nio repona.
- 15 dec: Actions avstängt i 208 repon.
- 16 dec: Aikido går ut med incidenten. Redis byter signeringsnycklar.
- 17 dec: Redis meddelar att ingen släppt programvara ändrats.

**Hur workflows dumpade hemligheter**
- Trigger: vanlig `push` till en slit-och-släng-gren. En första commit körde bara `echo hi` för att testa att nya workflows kördes.
- Nio payloads skrev `toJSON(secrets)` hexkodat genom `od` till jobbloggen. GitHub maskerar exakta hemlighetsvärden i loggen, men inte deras hexkodning.
- 17 payloads base64-kodade hemligheterna och skrev dem till repot via contents-API:t med `contents: write`. Grenen raderades 13–31 sekunder efter pushen.
- Inget skickades utanför GitHub. **Egress-övervakning hade alltså inte fångat det.**
- Hemligheter som kunde läsas: AWS-uppladdningsnycklar, GitHub App-nycklar, en Redis Cloud API-nyckel, PyPI-, Docker Hub- och crates.io-tokens samt en Claude Code OAuth-token.

**Signeringsnyckeln**
- Miljön `Build` i memtier_benchmark hade varken grenregel eller krav på granskare. Miljönamn är skiftlägesokänsliga (`Build` = `build`).
- Inga nya APT- eller RPM-index har publicerats efter 8 dec, men om nyckeln kopierats är okänt.

**Redis åtgärder**
- Ny signeringsnyckel, separata nycklar för APT och RPM, och signering i **AWS KMS** så att privata nycklar aldrig finns i GitHub Actions.
- Tre GitHub App-nycklar bytta. Terraform-providern v2.21.0 verifierad genom att alla 13 arkiv byggdes om byte för byte.
- Nya releaser pausade medan pipelines byggs om med inloggningsuppgifter utanför de systemen.

## Konkret: kommandon, inställningar, exempel

Härdning som StepSecurity och CSA rekommenderar, omsatt till GitHub-inställningar:

1. **Hemligheter i environments, inte på repo-/org-nivå.** Varje miljö som har publicerings- eller signeringshemligheter ska ha en regel för grenar/taggar (t.ex. bara `main` eller `v*`-taggar), obligatoriska granskare och "Prevent self-review".
2. **OIDC i stället för långlivade nycklar** till moln och paketregister, avgränsat per repo, gren och miljö.
3. **Minsta behörighet för `GITHUB_TOKEN`:** sätt en restriktiv standard och öppna per jobb.

```yaml
# .github/workflows/ci.yml
permissions:
  contents: read            # standard för hela workflowen

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<full-commit-sha>   # pinna på SHA
      - run: npm ci && npm test

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production   # grenregel + granskare i miljöns inställningar
    permissions:
      contents: read
      id-token: write         # OIDC mot molnleverantören, ingen statisk nyckel
    steps:
      - run: ./deploy.sh
```

4. **Skydda taggar med rulesets**, så att release-taggar inte kan flyttas.
5. **Detektion:** larma på nya workflow-filer på andra grenar än default och på `toJSON(secrets)` i workflows. Kräv godkännande innan ändrade workflows som refererar hemligheter körs.
6. **Exportera auditloggen:** GitHubs Git-händelser sparas bara i sju dagar.
7. **Separat signering:** flytta paketsignering till en isolerad tjänst (t.ex. KMS) i stället för vanlig CI.

## Begränsningar

- Hur ingenjörernas inloggningsuppgifter stals är inte offentligt.
- Källorna säger emot varandra om huruvida workflows i modul-repona körde. Redis säger att de hölls för godkännande, StepSecurity hittade tecken på raderade körningar.
- Det är oklart om Redis- och bex-attackerna har samma avsändare.
- StepSecuritys text lästes inte i sin helhet. Rekommendationerna i slutet bygger delvis på en sammanfattning.

## Så kan Martin använda det

- **Gör en snabbgenomgång av repona för adon-infotech och adon-crm:** vilka hemligheter ligger på repo-nivå (Vercel-token, MongoDB Atlas-URI, Sentry DSN/auth-token)? Flytta allt som kan deploya eller skriva till produktion till en `production`-miljö med grenregel för `main`.
- **Sätt `permissions: contents: read` överst i alla workflows** och öppna bara där det behövs. Det är en rad per fil och stoppar commit-back-tricket.
- **Claude Code i CI:** den här incidenten läckte en Claude Code OAuth-token. Kör du Claude Code i GitHub Actions (t.ex. review-jobb), lägg dess token i en egen miljö och ge jobbet minimala rättigheter. Se även [agentidentitet](2026-12-16-agentidentitet-tailscale-as-itself.md).
- **Kontona är perimetern:** hårdvarunyckel eller passkey för GitHub-kontot och korta livslängder på personliga tokens. Ett kapat konto med skrivrätt är allt som behövdes här.
- **Dependabot/Renovate:** pinna tredjeparts-Actions på commit-SHA. Det skyddar inte mot just den här attacken, men mot nästa supply-chain-variant.
- Relaterat: [hemlighetshantering från .env till Vault](2026-12-17-secrets-management-vault.md) och [HashiCorps CI-incident](2026-12-14-hashicorp-ci-incident-iac-pipeline.md).

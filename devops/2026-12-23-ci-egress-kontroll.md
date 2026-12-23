---
titel: CI-byggen ska inte nå hela internet – egress-kontroll med domän och sökväg
datum: 2026-12-23
kalla: https://harness.io/blog/your-ci-build-can-reach-the-entire-internet-it-shouldnt
nyhetsbrev: TLDR DevOps
taggar: [ci, sakerhet, supply-chain, github-actions, natverk]
relevans: hög
---

> Läst: Harness-artikeln (19 dec) och Depots dokumentation om nätverksregler (adressen <https://depot.dev/docs/github-actions/how-to-guides/egress-filtering> visar innehållet från <https://depot.dev/docs/network-policies>).

## Sammanfattning

I de stora CI-intrången – Codecov 2021, tj-actions/changed-files 2025 (över 23 000 repon) och npm-masken Shai-Hulud – var sista steget alltid detsamma: hemligheter skickades *ut* från byggmaskinen. Harness argumenterar för att byggen ska ha utgående trafik som standard nekad och bara släppa igenom kända mål. Domänlistor räcker inte, eftersom `github.com` och `storage.googleapis.com` tjänar både dig och angriparen. Därför filtrerar de på sökväg också, via en gateway som terminerar TLS.

## Nyckelpunkter

**Tre nivåer av filtrering**

1. IP och port – svagt när målen ligger bakom CDN.
2. Domän (DNS eller TLS SNI) – bra start, men släpper igenom allt på github.com.
3. Begäran (metod, värd, sökväg) – kräver TLS-terminering, men kan skilja `github.com/acme-corp/*` från `github.com/*`.

**Exempelregler från artikeln**

| Mål | Regel |
|---|---|
| `github.com/acme-corp/*` | tillåt |
| `github.com/*` | neka |
| `storage.googleapis.com/acme-build-cache/*` | tillåt |
| `storage.googleapis.com/*` | neka |

**Hur Harness gör**

- All utgående trafik från byggmaskinen går genom en gateway utanför bygg-VM:en (via `HTTP_PROXY`/`HTTPS_PROXY` eller omdirigering på nätverksnivå).
- Gatewayen terminerar TLS med en egen CA, läser metod, värd, sökväg och headers (inte bodies), frågar en policymotor och skickar vidare.
- **Fail closed:** når den inte policymotorn blockeras begäran.
- Lasttest: ca 1 000 samtidiga byggen, över 1,3 miljoner begäranden på en halvtimme, under 0,1 % fel.
- CA:n måste in i byggmiljön: systemets trust store, `NODE_EXTRA_CA_CERTS` för Node, `REQUESTS_CA_BUNDLE` för Python, Javas keystore.

**Rekommenderad ordning**

1. Kör i övervakningsläge först och logga vilka mål byggena faktiskt når.
2. Minska antalet mål (intern registry/spegel).
3. Börja med domäner, lägg sedan sökvägsregler för GitHub, molnlagring och registries.
4. Lägg in CA:n i gemensamma basimages.
5. Behandla nekade anrop som signaler att utreda.

**GitHub Actions-alternativ**

- Artikeln nämner att GitHub annonserat en inbyggd egress-brandvägg för hostade runners, och StepSecurity Harden-Runner som agent i jobbet.
- **Depot** (runner-tjänst): profiler i dashboarden, "When no rule matches: Deny" plus tillåtna mål. Mål anges som exakt värd (`registry.npmjs.org`), `*.domän`, IP eller CIDR – inga sökvägar. Max 500 regler. Neka vinner över tillåt. Kan tilldelas per arbetsflöde (`release.yml`) och testas där först. Varje ändring blir en numrerad revision.

## Konkret: StepSecurity Harden-Runner i GitHub Actions

Exemplet nedan är min egen skiss utifrån Harden-Runners allmänt kända användning, *inte* från artiklarna – kontrollera mot StepSecuritys dokumentation innan det används:

```yaml
steps:
  - uses: step-security/harden-runner@<pinnad-sha>
    with:
      egress-policy: audit   # byt till block när listan nedan stämmer
      allowed-endpoints: >
        github.com:443
        api.github.com:443
        registry.npmjs.org:443
        objects.githubusercontent.com:443
  - uses: actions/checkout@<pinnad-sha>
```

## Begränsningar

- Harness-lösningen gäller Harness Cloud; ingen konfigurationssyntax ges i artikeln.
- TLS-terminering i CI är ett eget förtroendeproblem (gatewayen ser all trafik).
- Domänlistor stoppar inte exfiltrering via tillåtna domäner som github.com.

## Så kan Martin använda det

- **GitHub Actions i adon-infotech och adon-crm:** börja med `egress-policy: audit` i ett jobb i en vecka, se vilka domäner `npm ci`, Next.js-bygget och testerna når, och gå sedan över till `block`. Hänger ihop med [Redis CI-intrånget](2026-12-18-redis-ci-intrang-github-tokens.md) och [HashiCorps CI-incident](2026-12-14-hashicorp-ci-incident-iac-pipeline.md).
- **Separera jobb:** låt jobbet som har produktionshemligheter (deploy) vara det med strängast egress, och kör tester och linters utan hemligheter alls.
- **Agenter i CI:** när Claude Code körs i Actions (granskning, auto-fix) – samma regel: nekat som standard, tillåt bara Anthropics API och GitHub.
- METR:s granskning av Anthropic påpekar att nätverksregler är en *svag* kontroll mot en agent som vill ut – se [METR-anteckningen](../ai/2026-12-23-metr-anthropic-agentkontroll.md). Egress är ett lager, inte hela skyddet.

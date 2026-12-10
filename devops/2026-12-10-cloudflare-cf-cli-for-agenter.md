---
titel: Cloudflare cf CLI – en CLI byggd för kodagenter (JSON som standard, dry-run, kommandosök)
datum: 2026-12-10
kalla: https://developers.cloudflare.com/cf/agents/
nyhetsbrev: TLDR DevOps
taggar: [cli-design, agenter, cloudflare, json, dry-run, claude-md]
relevans: medel
---

## Sammanfattning

Cloudflare har lanserat `cf`, en ny CLI för hela Cloudflare-API:et som ska ersätta Wrangler. Den är byggd med kodagenter som huvudanvändare. Agenter körde redan nästan hälften av all Wrangler-användning, och när de använde Wrangler lade de till `--json` på varje kommando och filtrerade med jq. I `cf` är JSON standard. Den är formaterad och färgad för människor i en terminal och komprimerad för agenter.

## Nyckelpunkter

- **JSON som standard.** Tabeller får man be om. Kommandona beskriver dessutom sina egna indata, så att en agent kan hitta rätt kommando utan förkunskap.
- **Kommandosök:** `cf cli search "add an A record"` ger upp till fem matchande kommandon som JSON.
- **Schema:** `cf schema d1 create` visar vilka fält som krävs.
- **Dry-run:** kommandon som ändrar något tar `--dry-run`, som skriver ut metod, URL och body som JSON och avslutar. Det kräver inga credentials.
- **Fel** ger exitkod skild från noll och skrivs till stderr.
- **Agentloopen som fungerar:** search → schema → dry-run → kör.
- **Instruktion till agenten:** Cloudflare rekommenderar att man lägger en rad i sin AGENTS.md/CLAUDE.md på användarnivå om att använda `cf`, utom när projektet har en Wrangler-konfiguration.

## Konkret: kommandon, inställningar, exempel

```bash
npm install --global cf
cf cli search "provision D1"
cf schema d1 create
cf d1 create --name my-db --dry-run
cf d1 create --name my-db
```

I CI och headless: sätt `CLOUDFLARE_API_TOKEN`.

## Begränsningar

- `cf` är i öppen beta och kräver Node 22.18+.
- För `cf dev`, `build` och `deploy` i ett Wrangler-projekt krävs först `cf migrate`.

## Så kan Martin använda det

- **Designmönster för egna verktyg:** om ADON bygger interna skript eller CLI:er som Claude Code ska köra, till exempel för att seeda testdata i MongoDB eller exportera kampanjer, så låna mönstret. JSON-output som standard, `--dry-run` på allt som skriver, tydliga exitkoder och ett `--help` som beskriver indata. Det gör verktygen säkra att lämna åt en agent.
- **Dry-run som säkerhetsnät i /kort-flödet:** låt agenten köra skrivande skript med `--dry-run` först och visa resultatet innan den kör på riktigt. Det passar regeln om att aldrig skriva till produktionsdata.

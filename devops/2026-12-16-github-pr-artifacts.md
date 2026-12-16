---
titel: GitHub PR-artifacts – egen flik för rapporter, skärmdumpar och agentbevis på PR:en
datum: 2026-12-16
kalla: https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/
nyhetsbrev: TLDR DevOps
taggar: [github, pr-review, ci, agenter, mcp, gh-cli]
relevans: hög
---

Lästa källor: GitHubs changelog (15 dec 2026) och docs-sidan <https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/adding-artifacts-to-a-pull-request>. Referenssidan <https://docs.github.com/en/pull-requests/reference/pull-request-artifacts> (REST-fält, behörigheter, storleksgränser, lagringstid) gick inte att läsa.

## Sammanfattning

Pull requests på github.com har fått en flik **Artifacts** för Markdown- och HTML-dokument som hör till PR:en: prestandajämförelser, visuella diffar, arkitekturdiagram, testrapporter, granskningssammanfattningar. Varje artifact kan kopplas till en **specifik commit**, så granskaren ser vilken version rapporten gäller. Personer, workflows, appar och agenter kan publicera dem via REST API, en `gh`-extension eller GitHubs MCP-server. Det ersätter långa bot-kommentarer i tråden.

## Nyckelpunkter

- Public preview, opt-in **per användarkonto**: profilbild → **Feature preview** → **Pull Request Artifacts** → **Enable**.
- Markdown kan innehålla bilder och video (bifogas). HTML kan vara självständiga, interaktiva rapporter.
- Commit-kopplingen visar vilken version rapporten gäller – docs påminner om att kontrollera att den inte är inaktuell.
- Att slå på previewn skapar inga rapporter; något måste publicera dem.
- MCP: GitHub MCP Server **v2.3.0+** med feature-flaggan `pull_request_artifacts` påslagen låter agenter läsa och skriva artifacts.
- Exempelrepo: `github/pr-artifacts-getting-started`.

## Konkret: kommandon, inställningar, exempel

REST (skapa eller uppdatera):

```text
PUT /repos/{owner}/{repo}/pulls/{pr_number}/artifacts/{name}
```

(Body-fält och token-scope står på referenssidan som inte lästes.)

gh CLI:

```bash
gh extension install github/gh-pr-artifact

# Markdown-rapport
gh pr-artifact publish https://github.com/OWNER/REPO/pull/123 \
  --name verification-report --body-file report.md

# Markdown med skärmdumpar (refereras i report.md som ![Före](./screenshots/before.png))
gh pr-artifact publish https://github.com/OWNER/REPO/pull/123 \
  --name ui-walkthrough --body-file report.md \
  --attach ./screenshots/before.png \
  --attach ./screenshots/after.png

# HTML-rapport
gh pr-artifact publish https://github.com/OWNER/REPO/pull/123 report.html
```

Skiss på ett Actions-steg (eget exempel, inte från GitHub – kontrollera token-behörigheter mot referenssidan):

```yaml
- name: Publicera Playwright-rapport som PR-artifact
  if: github.event_name == 'pull_request'
  env:
    GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: |
    gh extension install github/gh-pr-artifact
    gh pr-artifact publish "${{ github.event.pull_request.html_url }}" \
      --name e2e-rapport --body-file e2e-summary.md \
      --attach ./test-results/screenshot-home.png
```

## Begränsningar

- Preview och "subject to change". Endast github.com enligt källorna.
- Okänt (ej läst): exakta REST-fält, nödvändiga token-scopes, storleksgränser, sandboxning av JS i HTML, lagringstid.
- Opt-in per konto betyder att granskare som inte slagit på previewn kanske inte ser fliken.

## Så kan Martin använda det

- **Bevis från Claude Code på PR:en:** låt Claude i /kort-flödet avsluta med en `verification-report.md` (vad som ändrats, vilka tester som körts, före/efter-skärmdumpar via Playwright) och publicera den som artifact i stället för en lång PR-beskrivning. Granskaren får en ren tråd och en rapport knuten till rätt commit.
- **Visuella diffar för Next.js-sidor:** i adon-crm kan CI ta skärmdumpar av ändrade sidor och publicera dem som `ui-walkthrough`.
- **Bundle-storlek och Lighthouse:** HTML-rapporter från `@next/bundle-analyzer` eller Lighthouse CI passar som interaktiva artifacts.
- **MCP:** slå på `pull_request_artifacts` i GitHub MCP-servern så att Claude kan läsa tidigare rapporter när den svarar på review-kommentarer.
- **Nästa steg:** läs referenssidan i en vanlig chatt innan workflow-steget byggs, för att få rätt token-scope.

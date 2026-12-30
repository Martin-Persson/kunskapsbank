---
titel: Ge kodagenter en egen GitHub-identitet – bot-konto, egen SSH-nyckel och spårbara commits
datum: 2026-12-30
kalla: https://www.alexghr.me/blog/coding-agent-identity/
kalla_last: nej
nyhetsbrev: TLDR AI
taggar: [agenter, git, github, identitet, ssh, sakerhet, branch-protection, codeowners]
relevans: hög
---

> **Originalet lästes inte.** Alex Gherghisans inlägg *I stopped letting coding agents pretend to be me* (29 dec 2026) dök inte upp i något sökresultat. Det som står om det här kommer från nyhetsbrevet och från listningen på bloggens startsida (https://www.alexghr.me/blog/). Konkreta kommandon kommer från två andra källor som beskriver samma idé:
> - Justin Poehnelt, *Agent identity for git commits*: https://justin.poehnelt.com/posts/agent-identity-git-commits/
> - OpenClaws dokumentation om GitHub-identitet: https://docs.openclaw.ai/gateway/config-tools/github-identity (delvis läst via sammanfattning)

## Sammanfattning

Om en kodagent pushar och öppnar PR:er med ditt GitHub-konto ser allt ut som ditt arbete. Kollegor kan inte se vem som gjorde vad, och branch protection och CODEOWNERS kan inte behandla agentens ändringar på ett eget sätt. Agenten har dessutom alla dina rättigheter.

Gherghisan gav därför sina agenter ett eget konto, `alexghr-bot`. Enligt bloggens listning använder han verktyget **Pact** för att agenterna ska kunna signera commits och pusha som boten. Botens privata SSH-nyckel ligger då inte i Docker-containern där agenten kör. Agenten får alltså använda nyckeln utan att kunna läsa eller kopiera den. Hur Pact fungerar i detalj framgår inte av listningen.

Poehnelt beskriver en enklare variant: ett bot-konto, en egen SSH-nyckel och miljövariabler per kommando, så att din egen `~/.gitconfig` och `~/.ssh/config` inte ändras.

Det är samma princip som i [Tailscale-anteckningen](2026-12-16-agentidentitet-tailscale-as-itself.md): agenten ska agera som sig själv, inte som du.

## Nyckelpunkter

- **Spårbarhet.** `git log --author=<bot>` visar exakt vad agenten har gjort. Granskare ser direkt att en PR kommer från en agent.
- **Egna regler för boten.** Branch protection kan kräva mänsklig granskning av allt boten öppnar, och boten ska inte kunna kringgå reglerna. CODEOWNERS kan ha undantag.
- **Minsta behörighet.** Boten läggs till som collaborator bara på de repon den behöver, med skrivrätt men inte admin.
- **Nyckeln är det svaga ledet.** En nyckel utan lösenfras i agentens miljö kan läsas av agenten och av allt som körs där. Gherghisans lösning med Pact håller nyckeln utanför containern.
- **En instruktion är ingen spärr.** Om agenten bara "ombeds" använda bot-identiteten via en regelfil kan den låta bli. Tekniska spärrar (separat nyckel, separat användare, sandlåda) är säkrare.
- **Workflows är extra känsliga.** OpenClaw kräver full behörighet för ändringar i `.github/workflows/*.yml`, eftersom workflows kan köra kod från PR-brancher.

## Konkret: kommandon, inställningar, exempel

**1. Skapa bot-konto och nyckel** (Poehnelts variant):

```bash
# Skapa GitHub-kontot "martin-persson-bot" manuellt och lägg det som collaborator på repot.
ssh-keygen -t ed25519 -C "<bot-mejl>" -f ~/.ssh/agent_key
# Lägg ~/.ssh/agent_key.pub under botens konto: Settings → SSH and GPG keys.
```

Poehnelt skapar nyckeln utan lösenfras (`-N ""`). Det är bekvämt men innebär att den som kommer åt filen kan använda den.

**2. Commit och push som boten utan att ändra din globala konfiguration:**

```bash
GIT_AUTHOR_NAME="martin-persson-bot" GIT_AUTHOR_EMAIL="<bot-mejl>" \
GIT_COMMITTER_NAME="martin-persson-bot" GIT_COMMITTER_EMAIL="<bot-mejl>" \
git commit -m "feat: lägg till kundfilter"

GIT_SSH_COMMAND="ssh -i ~/.ssh/agent_key -o IdentitiesOnly=yes" git push
```

**3. Alternativt per worktree eller per repo** (standard-git):

```bash
git config user.name "martin-persson-bot"
git config user.email "<bot-mejl>"
git config core.sshCommand "ssh -i ~/.ssh/agent_key -o IdentitiesOnly=yes"
```

**4. Skydd på GitHub:**

- Branch protection på `main`: kräv godkänd review, och lägg inte boten i listan över dem som får kringgå reglerna.
- CODEOWNERS: kräv att en människa äger ändringar i `.github/workflows/`, `package.json` och migreringar.

**5. Andra varianter:**

- OpenClaw har en inbyggd "hanterad GitHub-identitet" (`tools.github` med `kind: "oauth"` eller `"app-installation"`). Den kan sättas per agent och skriver inga hemligheter i konfigurationen.
- En GitHub App ger kortlivade token och kan begränsas till vissa repon. Källorna jämför inte App, bot-konto och fine-grained PAT. Det behöver kontrolleras innan något väljs.

## Begränsningar

- Gherghisans inlägg är oläst. Hur Pact fungerar, och om det är ett eget verktyg eller något allmänt tillgängligt, är okänt.
- Ett extra GitHub-konto kan kosta en plats i en betald organisation.
- Bot-identiteten ger spårbarhet, men ingen säkerhetsgräns om agenten fortfarande kör som din OS-användare med tillgång till dina egna nycklar.
- I Claude Code på webben och i molnsessioner pushar Claude redan via GitHub-appen. Den här lösningen gäller främst lokala agenter och egna containrar.

## Så kan Martin använda det

- **Lokala agentkörningar i adon-infotech och adon-crm:** skapa ett bot-konto, lägg det som collaborator på båda repona och låt /kort-flödet committa med bot-identiteten. Då syns direkt i PR-listan vilka PR:er som kommer från agenten.
- **Branch protection:** kräv en mänsklig review på allt som boten öppnar. Det passar teamets PR-review och [riskstyrd kodgranskning](../arbetssatt/2026-12-22-anthropic-riskstyrd-kodgranskning.md).
- **Ha nyckeln utanför agentens räckhåll.** Om agenten kör i en container: montera inte `~/.ssh`. Använd en egen nyckel bara för boten, helst via en ssh-agent på värden, i stället för en fil i containern. Det är samma idé som Pact.
- **CLAUDE.md-regel:** "Committa alltid som botidentiteten (inställd i repo-config). Ändra aldrig `user.name`, `user.email` eller `core.sshCommand`."

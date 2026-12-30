---
titel: Ge kodagenter en egen GitHub-identitet – bot-konto, signerade commits och nyckeln utanför containern
datum: 2026-12-30
kalla: https://www.alexghr.me/blog/coding-agent-identity/
nyhetsbrev: TLDR AI
taggar: [agenter, git, github, identitet, ssh, commit-signering, sakerhet, branch-protection, docker]
relevans: hög
---

Läst: Alex Gherghisans *I stopped letting coding agents pretend to be me* (29 dec 2026), hela texten, i ett nytt försök samma kväll. Som komplement lästes Justin Poehnelts *Agent identity for git commits* (https://justin.poehnelt.com/posts/agent-identity-git-commits/) och OpenClaws dokumentation om GitHub-identitet (https://docs.openclaw.ai/gateway/config-tools/github-identity, delvis via sammanfattning). Pact-repot (github.com/alexghr/pact) lästes inte.

## Sammanfattning

Gherghisans agenter committade, pushade och öppnade PR:er så att allt såg ut som hans eget arbete. Han ville att de skulle kunna pusha medan han var borta, men inte som han: *"I just don't want it pushing as me."*

Hans första försök var en SSH-nyckel på en YubiKey. Det kräver en fysisk beröring vid varje push, vilket är säkert, men då kan agenterna inte pusha när han inte är där.

Lösningen blev ett eget GitHub-konto, `alexghr-bot`, med en egen nyckel. Nyckeln får inte ligga i Docker-containern där agenten kör, eftersom agenten då kan läsa den. Han löste det i **Pact**, sin egen agent-harness som kör agenter i Docker-containrar:

- På värden kör en **broker** som har botens privata nyckel.
- I containern finns bara två hjälpkommandon, `pact-git-sign` och `pact-git-ssh`, och den publika nyckeln. Hjälpkommandona skickar förfrågningar till brokern över HTTP.
- **Signering:** när agenten kör `git commit` skickar `pact-git-sign` den osignerade commiten till brokern. Brokern kontrollerar att committer-fältet är boten och signerar med `ssh-keygen -Y sign -n git`. Commiten får märket *Verified* på GitHub. Att bara ange `alexghr-bot` i git-konfigurationen räcker inte, eftersom signaturen kräver botens privata nyckel.
- **Push och pull:** `pact-git-ssh` är satt som `core.sshCommand` och skickar SSH-trafiken vidare till brokern. Brokern tillåter bara `git-upload-pack` och `git-receive-pack`, kontrollerar användare, host, port och repo mot en lista över tillåtna remotes, och bygger själv SSH-anropet.

Varför inte pusha direkt från värden? Då kunde git-hooks som agenten har skrivit köras utanför containern. Nu körs hookarna kvar i containern.

Det är samma princip som i [Tailscale-anteckningen](2026-12-16-agentidentitet-tailscale-as-itself.md): agenten ska agera som sig själv, inte som du.

## Nyckelpunkter

- **Spårbarhet.** Granskare ser direkt att en PR eller commit kommer från agenten. `git log --author=<bot>` visar allt agenten gjort.
- **Den privata nyckeln lämnar aldrig värden.** Agenten kan bara be brokern signera och pusha, och bara mot tillåtna remotes.
- **Agenten kan inte utge sig för att vara du** i signerade commits, eftersom brokern kontrollerar committer-fältet. Vid rebase behålls ursprunglig författare, medan boten blir committer.
- **Alternativ han förkastade:**
  - Montera SSH-nyckeln i containern: nyckeln läcker till agenten.
  - Vidarebefordra `ssh-agent`: nyckeln stannar på värden, men det går inte att begränsa vilka repon den används mot.
  - YubiKey med fysisk beröring: säkert, men kräver att han är närvarande.
- **Servern måste skydda branchen.** Brokern styr bara botens nyckel och tillåtna remotes. Agenten kan fortfarande pusha till alla brancher som boten har rätt till. Gherghisan kör framför allt en egen Forgejo-instans (där boten heter `codex`) med regler som stoppar direkt push till `main`. Han granskar och mergar själv.
- **PR:er och kommentarer går inte via SSH.** Om agenten använder din GitHub-token står ditt namn på PR:en. Pact har en MCP-brygga som använder botens token från värden, men den beskrivs inte i inlägget.
- **En instruktion är ingen spärr** (Poehnelt). Om agenten bara "ombeds" använda bot-identiteten kan den låta bli. Tekniska spärrar är säkrare.
- **Workflows är extra känsliga** (OpenClaw). Ändringar i `.github/workflows/*.yml` kan köra kod från PR-brancher och bör kräva mänsklig granskning.

## Konkret: kommandon, inställningar, exempel

**Pacts git-konfiguration i containern** (från inlägget, värdena enligt hans `git-identity.sh`):

```ini
[user]
    signingkey = ~/.config/pact/git-signing.pub     ; bara publika nyckeln
[gpg]
    format = ssh
[gpg "ssh"]
    program = pact-git-sign                          ; skickar signeringen till brokern
    allowedSignersFile = ~/.config/pact/git-allowed-signers
[commit]
    gpgsign = true
[core]
    sshCommand = pact-git-ssh                        ; skickar push/pull till brokern
[ssh]
    variant = ssh
```

**Enklare variant utan broker** (Poehnelt): bot-konto, egen nyckel och miljövariabler per kommando.

```bash
# Skapa GitHub-kontot "martin-persson-bot" och lägg det som collaborator på repot.
ssh-keygen -t ed25519 -C "<bot-mejl>" -f ~/.ssh/agent_key
# Lägg ~/.ssh/agent_key.pub under botens konto: Settings → SSH and GPG keys
# (både som Authentication key och som Signing key om commits ska signeras).

GIT_AUTHOR_NAME="martin-persson-bot" GIT_AUTHOR_EMAIL="<bot-mejl>" \
GIT_COMMITTER_NAME="martin-persson-bot" GIT_COMMITTER_EMAIL="<bot-mejl>" \
git commit -m "feat: lägg till kundfilter"

GIT_SSH_COMMAND="ssh -i ~/.ssh/agent_key -o IdentitiesOnly=yes" git push
```

Den här varianten ger spårbarhet, men nyckeln ligger kvar där agenten kan läsa den. Det är just det Pact undviker.

**Per repo eller worktree** (standard-git, med SSH-signering):

```bash
git config user.name "martin-persson-bot"
git config user.email "<bot-mejl>"
git config core.sshCommand "ssh -i ~/.ssh/agent_key -o IdentitiesOnly=yes"
git config gpg.format ssh
git config user.signingkey ~/.ssh/agent_key.pub
git config commit.gpgsign true
```

**Skydd på GitHub:**

- Branch protection på `main`: kräv godkänd review och signerade commits. Lägg inte boten bland dem som får kringgå reglerna.
- CODEOWNERS: kräv att en människa äger ändringar i `.github/workflows/`, `package.json` och migreringar.

## Begränsningar

- Pact är Gherghisans egen harness. Inlägget visar konfigurationen men inte hur brokern installeras, eller vilka Docker-inställningar som används. Det står i repot, som inte lästes.
- Hur agenten öppnar PR:er som boten (MCP-bryggan) beskrivs inte.
- Ett extra GitHub-konto kan kosta en plats i en betald organisation. Inget av källorna jämför bot-konto, GitHub App och fine-grained PAT. Det behöver kontrolleras innan något väljs.
- I Claude Code på webben och i molnsessioner pushar Claude redan via GitHub-appen. Den här lösningen gäller främst lokala agenter och egna containrar.

## Så kan Martin använda det

- **Lokala agentkörningar i adon-infotech och adon-crm:** skapa ett bot-konto, lägg det som collaborator på båda repona och låt /kort-flödet committa med bot-identiteten. Då syns direkt i PR-listan vilka PR:er som kommer från agenten.
- **Branch protection:** kräv en mänsklig review på allt boten öppnar, och kräv signerade commits. Det passar teamets PR-review och [riskstyrd kodgranskning](../arbetssatt/2026-12-22-anthropic-riskstyrd-kodgranskning.md).
- **Ha nyckeln utanför agentens räckhåll.** Om agenten kör i en container: montera inte `~/.ssh`. Pacts upplägg med en broker på värden är förebilden. En enklare första version är Poehnelts variant med en nyckel som *bara* boten har, så att en läckt nyckel inte ger åtkomst till dina egna repon.
- **CLAUDE.md-regel:** "Committa alltid som botidentiteten (inställd i repo-config). Ändra aldrig `user.name`, `user.email`, `core.sshCommand` eller `gpg`-inställningarna."

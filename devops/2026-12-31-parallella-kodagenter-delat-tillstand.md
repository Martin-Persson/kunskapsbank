---
titel: Tio kodagenter i ett repo – det som går sönder är delat tillstånd, inte merge-konflikter
datum: 2026-12-31
kalla: https://discuss.huggingface.co/t/ten-coding-agents-one-repo-what-breaks-first/194935
nyhetsbrev: TLDR AI
taggar: [agenter, parallella-agenter, git-worktree, disk, ci, deploy, lasning, claude-code]
relevans: hög
---

Läst: forumtråden *Ten coding agents, one repo: what breaks first?* av artemgetorigin (Hugging Face Forums, 30 dec 2026), hela inlägget och svaren. Som komplement lästes *.tandem: a free desktop app for running many coding agents* (https://discuss.huggingface.co/t/tandem-a-free-desktop-app-for-running-many-coding-agents-from-reading-how-372-developers-do-it/194666, mburaksayici, 26 dec 2026). Författaren bygger produkten Origin (getorigin.io), så siffrorna kommer från hans eget arbetsflöde. Inlägget anger inte vilka agenter eller modeller som användes.

## Sammanfattning

Författaren loggade 30 dagar (29 nov–28 dec 2026) av ett repo där många agentsessioner committade parallellt till main. Slutsatsen: git hanterar konflikter bra. Det som går sönder är allt som sessionerna delar utan att veta om det: arbetskatalog, git-konfiguration, testprocesser, disk, attribuering och deploy-lås. Han beskriver det som *"less of a prompting problem and more of a shared-state problem"*. Det löses inte med fler regler i agentens instruktioner, utan med regler som tvingas fram i kod.

Tandem-tråden kompletterar från människans håll. Efter att ha läst hur 372 utvecklare på Hacker News beskriver sina agentuppsättningar konstaterar författaren att de flesta slår i taket vid ungefär fem samtidiga agenter, oftast för att man tappar bort vilken agent som väntar på en.

## Nyckelpunkter

**Skalan (30 dagar):**
- 1 052 commits på main, varav 845 kopplade till agentsessioner, från 709 olika sessioner.
- Upp till 17 sessioner som landade commits under en och samma timme. 206 av 275 aktiva timmar hade flera sessioner igång.
- 66 % av alla commits landade inom 10 minuter från en annan sessions commit.
- 594 av 2 519 filer ändrades av olika sessioner inom 24 timmar.

**Det som gick sönder, i inläggets ordning:**
1. **Arbetskatalogen.** Agenter bytte branch och committade av misstag varandras halvfärdiga ändringar. Separata git worktrees hjälpte.
2. **Delat git-tillstånd.** Worktrees delar fortfarande `.git/config` och stash. En agent ändrade repots konfiguration och påverkade alla aktiva sessioner.
3. **Processer.** Agenter dödade varandras testkörningar. Vid ett tillfälle gav 29 testworkers fördelade på tre worktrees sporadiska fel.
4. **Disk.** 132 worktrees tog 82 GB och lämnade 115 MB ledigt. Två dagar senare fanns 193 worktrees.
5. **Attribuering.** Commits hamnade ibland på fel agentsession. Han fick införa en strikt koppling mellan session och worktree.
6. **Deploy.** 27 deployer på en dag, 20 av dem inom fyra timmar. Två deployer startade med två sekunders mellanrum eftersom låset bara gällde på den egna maskinen.

**Det som fungerade:** agenter som granskade varandra. En ändring klarade alla 4 831 webbtester, en andra agent hittade ändå en bugg och en tredje fixade den och lade till ett regressionstest.

**Svar i tråden:** en kommentator saknar en felfrekvens och föreslår ett "bokföringskort" per incident: berört arbete, sett direkt eller rekonstruerat i efterhand, återhämtning och antal sessioner i samma tidsfönster. Mått: incidenter per antal samtidiga sessioner, så att siffror från olika uppsättningar går att jämföra.

**Tandem** (MIT, macOS/Windows/Linux, version 0.1.x, github.com/mburaksayici/.tandem) kör Claude Code, Codex, Gemini CLI och OpenCode sida vid sida, samlar alla agenters behörighetsfrågor i en kö och visar en diff per tur. Enligt författaren kommer en andra fråga medan den första besvaras "2–3 gånger" vid ungefär fem agenter.

## Konkret: kommandon, inställningar, exempel

Inlägget ger inga kommandon. Följande är vanliga git- och skalkommandon som täcker felen ovan. Kontrollera mot `git help worktree` innan de används i skript.

**Disk – städa worktrees och se vad de kostar:**

```bash
git worktree list                 # vilka finns
git worktree prune                # ta bort poster för kataloger som redan raderats
du -sh ../wt-* 2>/dev/null | sort -h   # vilka är störst (node_modules, .next)
git worktree remove ../wt-feature-x    # ta bort en färdig worktree
```

I Next.js-projekt är det `node_modules` och `.next/` som äter disk. pnpm med delad store (`pnpm install` i varje worktree länkar mot samma globala store) kostar betydligt mindre än npm, som kopierar allt.

**Delad git-konfiguration – lägg sessionens inställningar per worktree:**

```bash
git config extensions.worktreeConfig true        # en gång per repo
git config --worktree user.name "agent-session-42" # gäller bara den här worktree:n
```

Utan `--worktree` skriver `git config` till den delade `.git/config` och påverkar alla sessioner, vilket är fel nummer 2 ovan.

**Processer – ge varje worktree egna portar och testresurser:**

```bash
# t.ex. i en setup-hook per worktree
export PORT=$((3000 + SESSION_NR))
export MONGODB_URI="mongodb://localhost:27017/test_${SESSION_NR}"
```

Begränsa parallella testworkers per session (`vitest --pool=threads --maxWorkers=2`, `jest --maxWorkers=2`) så att tre worktrees inte startar 29 workers tillsammans.

**Deploy – låset måste ligga där alla ser det.** I GitHub Actions räcker en concurrency-grupp:

```yaml
concurrency:
  group: deploy-production
  cancel-in-progress: false
```

## Begränsningar

- Ett enda team och en egen produkt. Siffrorna är beskrivande, inte kontrollerade, och inlägget anger varken antal agenter, verktyg eller modeller (titelns "tio" står inte i texten).
- Ingen felfrekvens, vilket kommentatorn också påpekar. Det går inte att säga hur ofta felen inträffar per session.
- Tandems "fem agenter"-tak bygger på författarens egen läsning av HN-kommentarer. Själva analysen (mburaksayici.com) lästes inte.

## Så kan Martin använda det

- **Gör det till en checklista innan fler parallella Claude Code-sessioner körs** i adon-infotech eller adon-crm: egen worktree per session, `--worktree`-konfiguration, egna portar och egen testdatabas i MongoDB per session, begränsat antal testworkers.
- **Disken först.** Lägg en `git worktree prune` och en storlekskoll i en `SessionEnd`- eller `Stop`-hook, eller i en veckovis scheduled task. 82 GB på en månad är en realistisk siffra med `node_modules` och `.next` i varje worktree.
- **Regler i kod, inte i CLAUDE.md.** Det som absolut inte får hända (pusha till main utan CI, ändra delad git-konfiguration, starta deploy) bör blockeras av en `PreToolUse`-hook eller branch protection, inte bara stå som en mening i instruktionerna. Det stämmer med [egen git-identitet för kodagenter](2026-12-30-egen-git-identitet-for-kodagenter.md), som också löser attribueringsfelet.
- **Deploy-lås i CI.** Kontrollera att deploy-workflowen i båda projekten har en `concurrency`-grupp, så att två agent-PR:er som mergas samtidigt inte deployar ovanpå varandra.
- **Granskningsagent som standard.** Mönstret "tester gröna, en andra agent hittar buggen, en tredje skriver regressionstestet" passar PR-flödet. Se även [Senior SWE-bench](../ai/2026-12-30-senior-swe-bench.md) och [så skalar agentteam](../claude/2026-12-16-agentteam-skalning-anthropic.md).
- **Räkna med cirka fem agenter som tak** för en person. Det som avgör är hur snabbt man ser vilken agent som väntar, inte hur många som kan köras.

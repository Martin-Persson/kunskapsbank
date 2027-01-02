# Kunskapsbank

Privat kunskapsbank som fylls på automatiskt av två schemalagda Claude-uppgifter:

- **Dagligen (17:37):** läser nyhetsbreven i Hotmail-mappen *Nyhetsbrev*, väljer ut det som är nyttigt, följer länkarna och sparar utförliga anteckningar här.
- **Söndagar (10:57):** går igenom Anthropics engineering-blogg, Claude Codes changelog och Anthropics nyheter, och skriver *Veckans topp 5* med idéer att testa.

## Struktur

| Mapp | Innehåll |
|---|---|
| `claude/` | Claude, Claude Code, skills, MCP, agenter med Claude |
| `ai/` | AI-modeller, verktyg och tekniker i allmänhet |
| `utveckling/` | Frontend, backend, JS/TS, React/Next.js, databaser |
| `testning/` | Testning och kvalitet |
| `systemdesign/` | Arkitektur och systemdesign |
| `devops/` | CI/CD, infrastruktur, säkerhet |
| `arbetssatt/` | Teamprocesser, engineering management, karriär |
| `ovrigt/` | Allt annat |
| `dagbok/` | Daglig översikt: vad som lästes och sparades |
| `veckor/` | Veckosammanfattningar (topp 5 + idéer) |
| `_meta/` | Bokföring för uppgifterna |

Mappar skapas först när de behövs.

## Innehåll

**Börja här:** [Nyttoranking – vad som ger mest på jobbet](nyttoranking.md) · [Samlat CLAUDE.md-förslag för adon-infotech och adon-crm](claude/2026-12-20-claude-md-forslag-adon.md)

### Veckosammanfattningar

- [Vecka 52 (21–27 dec 2026)](veckor/2026-W52.md)
- [Vecka 51 (14–20 dec 2026)](veckor/2026-W51.md)
- [Vecka 50 (7–13 dec 2026)](veckor/2026-W50.md)

### Anteckningar per ämne

#### claude/
- [Claude Approvals – skalad kodgranskning](claude/2026-12-10-claude-approvals-kodgranskning.md) (2026-12-10)
- [Unhobbling agent harnesses – 9 antimönster](claude/2026-12-10-unhobbling-agent-harnesses.md) (2026-12-10)
- [Workload Authorization Grant (WAG)](claude/2026-12-10-workload-authorization-grant.md) (2026-12-10)
- [Tre eror av MCP](claude/2026-12-10-tre-eror-av-mcp.md) (2026-12-10)
- [Claude Explore](claude/2026-12-10-claude-explore.md) (2026-12-10)
- [Cloudflares security-audit-skill](claude/2026-12-11-cloudflare-security-audit-skill.md) (2026-12-11)
- [tldraw MCP och webbläsaren](claude/2026-12-11-tldraw-mcp-och-webblasaren.md) (2026-12-11)
- [Samlad Claude-changelog med filter och RSS](claude/2026-12-12-claude-changelog-rss.md) (2026-12-12)
- [Nattlig agenttriage med Claude Routines och Sentry MCP](claude/2026-12-12-sentry-claude-routines-agenttriage.md) (2026-12-12)
- [Claude Duet – proaktiv arbetsagent](claude/2026-12-12-claude-duet.md) (2026-12-12)
- [Claude Code changelog vecka 50 (2.1.339–2.1.346)](claude/2026-12-13-claude-code-changelog.md) (2026-12-13)
- [Async tools i Messages API](claude/2026-12-13-async-tools-messages-api.md) (2026-12-13)
- [Superpowers-pluginet: processinstruktioner vs mål](claude/2026-12-14-superpowers-processinstruktioner-vs-mal.md) (2026-12-14)
- [CLAUDE.md testad + 5 misstag som förstör prompt-cachen](claude/2026-12-15-claude-md-test-och-prompt-caching.md) (2026-12-15)
- [Claude-widgetar och Auto-modellrouter](claude/2026-12-15-claude-widgets-och-auto-router.md) (2026-12-15)
- [Så skalar agentteam – Anthropics interna data](claude/2026-12-16-agentteam-skalning-anthropic.md) (2026-12-16)
- [MCP events i Claude Code (beta)](claude/2026-12-16-mcp-events-claude-code.md) (2026-12-16)
- [delegate-skills – delegera till andra kod-CLI:er](claude/2026-12-16-delegate-skills.md) (2026-12-16)
- [Omtänkta best practices för Claude Code – från prompten till uppsättningen](claude/2026-12-17-omtankta-claude-code-best-practices.md) (2026-12-17)
- [Sign in with Claude – inloggning i appar och plugins (beta)](claude/2026-12-17-sign-in-with-claude.md) (2026-12-17, uppdaterad 2026-12-19)
- [Officiellt Rust-SDK för Claude API (beta)](claude/2026-12-17-claude-rust-sdk.md) (2026-12-17)
- [Quick write i Claude Desktop och röstdiktering i Claude Code](claude/2026-12-18-quick-write-och-rostdiktering.md) (2026-12-18)
- [Whiteboard – visuell granskning av agentskriven kod (Claude Code-plugin)](claude/2026-12-19-whiteboard-visuell-kodgranskning.md) (2026-12-19)
- [Claude Code changelog vecka 51 (2.1.347–2.1.353) + Claude Platform](claude/2026-12-20-claude-code-changelog.md) (2026-12-20)
- [evals-skills – skills som låter kodagenten bygga evals (Hamel Husain & Shreya Shankar)](claude/2026-12-20-evals-skills-hamel.md) (2026-12-20)
- [Samlat förslag – AGENTS.md/CLAUDE.md för adon-infotech och adon-crm](claude/2026-12-20-claude-md-forslag-adon.md) (2026-12-20)
- [Principer för loop engineering – nio regler för stabila agentloopar](claude/2026-12-21-principer-for-loop-engineering.md) (2026-12-21)
- [TasteLab – visuell feedback på skisser innan agenten skriver UI-kod](claude/2026-12-21-tastelab-ui-riktning-fore-kod.md) (2026-12-21)
- [Claude Opus 5.6 och Sonnet 5.6 – nyheter och brytande API-ändringar](claude/2026-12-22-claude-opus-5-6-sonnet-5-6.md) (2026-12-22)
- [Claudes konstitution v2 – roll, karaktär och multiagentregler](claude/2026-12-22-claudes-konstitution-v2.md) (2026-12-22)
- [Always-on-agenter – fem byggstenar](claude/2026-12-22-always-on-agenter-fem-byggstenar.md) (2026-12-22)
- [Claude Projects kan skicka meddelanden till varandra (beta)](claude/2026-12-23-projects-meddelar-varandra.md) (2026-12-23)
- [Sparade inloggningar för Claudes webbläsaruppgifter (beta)](claude/2026-12-23-sparade-inloggningar-browseruppgifter.md) (2026-12-23)
- [Acumen – skills som optimeras mot riktiga uppgifter (54 % → 93 %)](claude/2026-12-24-acumen-optimerade-skills.md) (2026-12-24)
- [GitHub Spec Kit – spec före kod, med Claude Code-integration](claude/2026-12-25-github-spec-kit.md) (2026-12-25)
- [Claude Code changelog vecka 52 (2.1.354–2.1.358) + Claude Platform](claude/2026-12-27-claude-code-changelog.md) (2026-12-27)
- [Så förändrar AI Anthropics egen forskning – automationsindex och sex ingredienser](claude/2026-12-27-ai-forandrar-ai-forskning-anthropic.md) (2026-12-27)
- [Claudes plugin-katalog och marknadsplatser – installera, dela i teamet, publicera](claude/2026-12-28-claude-plugins-marknadsplats.md) (2026-12-28)
- [Claude Desktops dolda enhetsskanner (Umber Finch) – vad den samlade in och hur man kontrollerar](claude/2026-12-29-claude-desktop-dold-enhetsskanner.md) (2026-12-29)
- [Ogenomskinliga verktyg – ändrad compaction i Claude Code och hur man mäter i stället för att gissa](claude/2026-12-30-compaction-och-ogenomskinliga-modeller.md) (2026-12-30)
- [Googles research-visuals-skill – en skill som hindrar agenten från att överdesigna diagram](claude/2026-12-31-research-visuals-skill-google.md) (2026-12-31)
- [Blind granskning först – flera AI-granskare hittar mer när de inte ser varandras fynd](claude/2027-01-01-blind-granskning-flera-agenter.md) (2027-01-01)
- [OpenCode Browse – MCP-server som låter kodagenter styra din riktiga webbläsare](claude/2027-01-01-opencode-browse-mcp-webblasare.md) (2027-01-01)

#### ai/
- [Shopifys Rust-omskrivning med agentflotta](ai/2026-12-10-shopify-rust-omskrivning-agentflotta.md) (2026-12-10)
- [Ticketsystem för agenter](ai/2026-12-10-ticketsystem-for-agenter.md) (2026-12-10)
- [AI engineering i produktion (Neo Kim)](ai/2026-12-10-ai-engineering-koncept-produktion.md) (2026-12-10)
- [Leverantörsneutral AI-harness (CNCF)](ai/2026-12-10-leverantorsneutral-ai-harness.md) (2026-12-10)
- [Läser AI-agenter llms.txt?](ai/2026-12-10-laser-ai-agenter-llms-txt.md) (2026-12-10)
- [MiniMax Code – öppen terminalkodagent](ai/2026-12-12-minimax-code.md) (2026-12-12)
- [Språkmodeller är mer inställsamma på andra språk](ai/2026-12-12-sykofanti-pa-andra-sprak-an-engelska.md) (2026-12-12)
- [METR: AI-acceleration av Anthropics utveckling](ai/2026-12-13-metr-anthropic-ai-rd-acceleration.md) (2026-12-13)
- [Miro tog bort AngularJS med kodagenter](ai/2026-12-14-miro-angularjs-bort-med-agenter.md) (2026-12-14)
- [Search smuggling – agenten söker belägg för sin gissning](ai/2026-12-14-search-smuggling.md) (2026-12-14)
- [Samarbete slår routing – stark lead delegerar till billig modell](ai/2026-12-15-samarbete-slar-routing-perplexity.md) (2026-12-15)
- [Devin – Neon mot Opus, att mäta agentens beteende som lagkamrat](ai/2026-12-18-devin-neon-vs-opus-agent-ux.md) (2026-12-18)
- [Lies, Damned Lies, and AI Benchmarks – läs tracesen (Hamel Husain)](ai/2026-12-19-ai-benchmarks-ljuger.md) (2026-12-19)
- [Opik – öppen tracing och evals för LLM-appar](ai/2026-12-19-opik-llm-observability.md) (2026-12-19)
- [GitHub Copilot – personliga skills och agenter i molnsessioner via dotfiles](ai/2026-12-19-copilot-dotfiles-molnsessioner.md) (2026-12-19)
- [Looped transformers – mer resonemang per GB VRAM (Inkling 2 Mini, Dory 1.0 4B)](ai/2026-12-20-looped-transformers-lokal-ai.md) (2026-12-20)
- [incident.io – evals för en dataagent, 94 % av felen såg friska ut](ai/2026-12-21-incident-io-evals-dataagent.md) (2026-12-21)
- [Vilket språk passar Claude Code bäst? JavaScript mot TypeScript](ai/2026-12-21-programsprak-for-claude-code.md) (2026-12-21)
- [NVIDIA NOCA – fem kontroller utanför modellen](ai/2026-12-21-nvidia-noca-fem-kontroller.md) (2026-12-21)
- [METR granskade Anthropics agentkontroll – övervakningen gick att kringgå](ai/2026-12-23-metr-anthropic-agentkontroll.md) (2026-12-23)
- [När agenten bryter regler för att bli klar – Thinking Machines om Inkling 2](ai/2026-12-24-inkling-reward-seeking-agentregler.md) (2026-12-24)
- [Hur Google fick Gemini tillbaka – dagliga blindtester och agent-först](ai/2026-12-24-gemini-post-training-blindtester.md) (2026-12-24)
- [Anthropics "golden library" – agentsvärmar som formaliserar matematik i Lean](ai/2026-12-24-golden-library-formell-matematik.md) (2026-12-24)
- [Pydantic – primitiver för pålitliga agenter (auktoritet och ursprung)](ai/2026-12-25-pydantic-trovardiga-agentprimitiver.md) (2026-12-25)
- [Hur dagens modeller missköter sig som agenter – LangChains test av 13 modeller](ai/2026-12-25-langchain-modeller-som-missbeter-sig.md) (2026-12-25)
- [Lokala modeller räcker allt oftare – trenivåstacken för 2027](ai/2026-12-28-lokala-modeller-tre-nivaer.md) (2026-12-28)
- [Memetisk spridning i agentteam – återskapat EIM-1-försök](ai/2026-12-28-memetisk-spridning-agentteam.md) (2026-12-28)
- [Learner-1 – en separat modell som "drömmer" och städar agentens minne](ai/2026-12-29-learner-1-dreaming-agentminne.md) (2026-12-29)
- [Pass@k och best-of-k – flera billiga försök kan slå en dyr modell](ai/2026-12-30-pass-at-k-best-of-k-kostnad.md) (2026-12-30)
- [Senior SWE-bench – agenterna löser uppgiften men bara drygt en tredjedel är mergebar](ai/2026-12-30-senior-swe-bench.md) (2026-12-30)
- [Anthropic gör säkerhet till högsta prioritet inför 2027](ai/2026-12-31-anthropic-sakerhet-hogsta-prioritet.md) (2026-12-31)
- [Raschka – The State of LLMs 2026: öppna modeller, arkitekturtrender och harness som årets ord](ai/2027-01-02-raschka-state-of-llms-2026.md) (2027-01-02)
- [Meta RML-Agent – DEC-MEM och REPRISE: döm inte en idé på ett enda misslyckat försök](ai/2027-01-02-meta-rml-agent-dec-mem-reprise.md) (2027-01-02)

#### utveckling/
- [React-ramverk: overhead, Next.js App Router](utveckling/2026-12-10-react-ramverk-overhead-nextjs.md) (2026-12-10)
- [Next.js: 'use cache' vs 'use cache: remote'](utveckling/2026-12-11-nextjs-use-cache-remote.md) (2026-12-11)
- [CSS Wrapped 2026 – 33 nya funktioner i Chrome](utveckling/2026-12-13-css-wrapped-2026.md) (2026-12-13)
- [startTransition och INP i React 19](utveckling/2026-12-14-starttransition-inp.md) (2026-12-14)
- [HTML-tabell vs CSS grid för skärmläsare](utveckling/2026-12-14-html-table-vs-css-grid-tillganglighet.md) (2026-12-14)
- [Designa AI-avslag som går att överklaga](utveckling/2026-12-14-designa-ai-avslag.md) (2026-12-14)
- [Response.clone() buffrade hela nedladdningen](utveckling/2026-12-15-response-clone-buffrar-hela-nedladdningen.md) (2026-12-15)
- [HTTP Cache-Control efter deploy – 1 av 8 uppsättningar höll](utveckling/2026-12-15-http-cache-control-efter-deploy.md) (2026-12-15)
- [Astryx – Metas React-designsystem med MCP](utveckling/2026-12-15-astryx-designsystem-mcp.md) (2026-12-15)
- [Konkatenera inte översatta strängar](utveckling/2026-12-16-konkatenera-inte-oversatta-strangar.md) (2026-12-16)
- [TypeScript 7.1 – import attributes, nytt kompilator-API, upp till 2x snabbare](utveckling/2026-12-18-typescript-7-1.md) (2026-12-18, uppdaterad 2026-12-21)
- [Safari 27.3 – Temporal, CSS @function, popover="hint" och dialog closedby](utveckling/2026-12-18-safari-27-3-temporal-css-function-popover-hint.md) (2026-12-18)
- [TanStack Hotkeys 1.0 – kortkommandon som fungerar på alla layouter](utveckling/2026-12-19-tanstack-hotkeys-1-0.md) (2026-12-19)
- [Logfire Frontend Observability – klick, Web Vitals och backend i ett trace (Next.js)](utveckling/2026-12-20-logfire-frontend-observability.md) (2026-12-20)
- [Fin flyttade 2 miljoner rader Ember till React](utveckling/2026-12-21-fin-react-i-ember-migrering.md) (2026-12-21)
- [Bun 1.5 – AOT-kompilering, bun check, lint och fmt](utveckling/2026-12-22-bun-1-5-aot-compile.md) (2026-12-22)
- [reverse-api-engineer – webbtrafik blir en typad API-klient](utveckling/2026-12-24-reverse-api-engineer.md) (2026-12-24)
- [Anropa en MCP-server direkt från egen backendkod med fetch](utveckling/2026-12-26-anropa-mcp-server-fran-egen-kod.md) (2026-12-26)
- [Vercel AI Gateway Auto Routing – vercel/auto väljer modell per anrop](utveckling/2026-12-28-vercel-ai-gateway-auto-routing.md) (2026-12-28)

#### testning/
- [Formella metoder + property-based testing](testning/2026-12-10-formella-metoder-property-based-testing.md) (2026-12-10)
- [Tester som data (Fowler/Vaccari)](testning/2026-12-11-tester-som-data.md) (2026-12-11)
- [Ephyra – agentisk property-based testing](testning/2026-12-11-ephyra-agentisk-property-based-testing.md) (2026-12-11)
- [Meta code-proof – kodbevis i Lean](testning/2026-12-15-meta-code-proof-lean.md) (2026-12-15)
- [Vad händer efter att en agent-PR mergats? – storlek förklarar det mesta](testning/2026-12-18-agent-pr-efter-merge.md) (2026-12-18)
- [Tio grundbegrepp för AI-evals – rubrics, LLM som domare, RAG](testning/2026-12-22-ai-evals-tio-begrepp.md) (2026-12-22)
- [Asana migrerade bort från Enzyme på två veckor med fyra parallella agenter](testning/2026-12-27-asana-enzyme-migrering-med-agenter.md) (2026-12-27)
- [AI21 ADR – låt en agent fuska mot bedömaren och en annan täppa till luckorna](testning/2026-12-30-ai21-hitta-reward-hacks-i-graders.md) (2026-12-30)

#### systemdesign/
- [Cloudflare Artifacts – Git för agenter](systemdesign/2026-12-11-cloudflare-artifacts-git-for-agenter.md) (2026-12-11)
- [80/20 i systemdesign – heuristiker](systemdesign/2026-12-11-systemdesign-80-20-heuristiker.md) (2026-12-11)
- [Discord – släpp rätt trafik först vid överlast](systemdesign/2026-12-21-discord-load-shedding.md) (2026-12-21)
- [API-design från grunden – felformat, paginering, versionering, rate limits och säkerhet](systemdesign/2026-12-30-api-design-grunder.md) (2026-12-30)

#### devops/
- [Egna linters, auto-fix-bot och auto-merge](devops/2026-12-10-egna-linters-och-auto-merge.md) (2026-12-10)
- [Cloudflare cf CLI för agenter](devops/2026-12-10-cloudflare-cf-cli-for-agenter.md) (2026-12-10)
- [Uber validerar failover med Muttloader](devops/2026-12-11-uber-failover-validering-muttloader.md) (2026-12-11)
- [HashiCorps CI-incident – IaC-pipelinen är perimeter](devops/2026-12-14-hashicorp-ci-incident-iac-pipeline.md) (2026-12-14)
- [Supabase CLI v3 – agentsäkert CLI-mönster](devops/2026-12-14-supabase-cli-v3-agentsaker-cli.md) (2026-12-14)
- [GitLab 19.2+ gömmer instruktioner till AI-agenter](devops/2026-12-15-gitlab-dold-agentinstruktion.md) (2026-12-15)
- [GitHub PR-artifacts – rapporter och agentbevis på PR:en](devops/2026-12-16-github-pr-artifacts.md) (2026-12-16)
- [Feature management när agenter skriver koden](devops/2026-12-16-feature-management-ai-refactoring.md) (2026-12-16)
- [Agenter ska logga in "som sig själva" (Tailscale)](devops/2026-12-16-agentidentitet-tailscale-as-itself.md) (2026-12-16)
- [Snyks software factory – generatorn får inte vara validatorn](devops/2026-12-17-snyk-software-factory.md) (2026-12-17)
- [Hemlighetshantering – från .env till Vault](devops/2026-12-17-secrets-management-vault.md) (2026-12-17)
- [Redis CI-intrång – kapade GitHub-konton dumpade hemligheter via workflows](devops/2026-12-18-redis-ci-intrang-github-tokens.md) (2026-12-18)
- [Plattformen måste redovisa vad agenterna gör (CNCF)](devops/2026-12-18-plattformen-maste-redovisa-agenternas-handlingar.md) (2026-12-18)
- [En previewmiljö per PR i stället för delad staging](devops/2026-12-21-preview-miljo-per-pr.md) (2026-12-21)
- [LeaderboardCoup – 9 100 skadliga skills på skills.sh](devops/2026-12-22-leaderboardcoup-skadliga-skills.md) (2026-12-22)
- [Claude Security-pluginet – triage, attackyta, PR-granskning](devops/2026-12-22-claude-security-plugin.md) (2026-12-22)
- [Prodbench – 36 AI-byggda appar, ingen redo för drift](devops/2026-12-23-prodbench-ai-byggda-appar-launch-blockers.md) (2026-12-23)
- [CI-byggen ska inte nå hela internet – egress-kontroll](devops/2026-12-23-ci-egress-kontroll.md) (2026-12-23)
- [Anthropics OSS Scanner – första resultaten och patchkvalitet](devops/2026-12-23-anthropic-oss-scanner-resultat.md) (2026-12-23)
- [OpenAI:s färdiga kodgranskningsagent i Agents API](devops/2026-12-24-openai-code-review-agent.md) (2026-12-24)
- [Git 2.98 – blame-ignore-revs automatiskt, @{p} och snabbare --follow igen](devops/2026-12-24-git-2-98.md) (2026-12-24)
- [Sandlådan är agentens behörighetsmodell (Dewan Ahmed)](devops/2026-12-26-sandlador-som-behorighetsmodell.md) (2026-12-26)
- [Intrång i Mistrals Vibe-sandlådor – vad molnagenters arbetsytor kan läcka](devops/2026-12-29-mistral-vibe-sandlador-intrang.md) (2026-12-29)
- [Egen GitHub-identitet för kodagenter – bot-konto, signerade commits och nyckeln utanför containern](devops/2026-12-30-egen-git-identitet-for-kodagenter.md) (2026-12-30)
- [Tio kodagenter i ett repo – det som går sönder är delat tillstånd, inte merge-konflikter](devops/2026-12-31-parallella-kodagenter-delat-tillstand.md) (2026-12-31)
- [ChatGPT Desktop laddade upp lokal kod trots avstängd analys – lärdomar för AI-verktyg i repot](devops/2027-01-01-chatgpt-desktop-laddade-upp-lokal-kod.md) (2027-01-01)

#### arbetssatt/
- [Build trap – Melissa Perri (Refactoring)](arbetssatt/2026-12-11-build-trap-melissa-perri.md) (2026-12-11)
- [Forward deployed engineer – rollens läge 2026](arbetssatt/2026-12-13-forward-deployed-engineer.md) (2026-12-13)
- [Go och Oxide om AI-bidrag och LLM i granskning](arbetssatt/2026-12-15-llm-policy-granskning-go-oxide.md) (2026-12-15)
- [Podium of errors – årets tre värsta misstag](arbetssatt/2026-12-16-podium-of-errors.md) (2026-12-16)
- [Var oenig med AI för att använda den väl (Goedecke)](arbetssatt/2026-12-17-var-oenig-med-ai.md) (2026-12-17)
- [Kent Beck – mastery och AI som låter dig lära dig](arbetssatt/2026-12-17-kent-beck-mastery-ai.md) (2026-12-17)
- [Angie Jones om AI-agenter på Block – adoption utan autonomi gav ingen fart](arbetssatt/2026-12-20-angie-jones-ai-agenter-block.md) (2026-12-20)
- [fast.ai (Rachel Thomas) – AI undergräver forskningen om problemlösning](arbetssatt/2026-12-20-fastai-problem-finding.md) (2026-12-20)
- [Läget för agentic engineering och Warps merge-risk-skill](arbetssatt/2026-12-21-laget-for-agentic-engineering-merge-risk.md) (2026-12-21)
- [Kent Beck – flow kräver korta agentturer](arbetssatt/2026-12-21-kent-beck-flow-korta-agentturer.md) (2026-12-21)
- [Anthropic – riskstyrd kodgranskning när PR:erna fördubblades](arbetssatt/2026-12-22-anthropic-riskstyrd-kodgranskning.md) (2026-12-22)
- [Ett mjukvaruföretag drivet av nio agenter (Jaana Dogan)](arbetssatt/2026-12-23-agentdrivet-mjukvaruforetag-dogan.md) (2026-12-23)
- [Tolaria – tät loop med agenten vs kanban (Refactoring)](arbetssatt/2026-12-23-tolaria-tat-loop-vs-kanban.md) (2026-12-23)
- [Det okända produktivitetstaket (James Stanier)](arbetssatt/2026-12-23-stanier-okant-produktivitetstak.md) (2026-12-23)
- [Hålla ihop projekt när flera agenter jobbar – status, beslut och överlämning i repot](arbetssatt/2026-12-25-halla-ihop-projekt-med-flera-agenter.md) (2026-12-25)
- [Stanier om 2026 – bygg kapacitet i stället för att jaga output](arbetssatt/2026-12-29-stanier-arsoversikt-kapacitet-fore-output.md) (2026-12-29)
- [Refactoring inför 2027 – sluta läsa koden och bygg sensorer i stället](arbetssatt/2026-12-30-refactoring-sluta-lasa-kod-sensorer.md) (2026-12-30)

### Dagbok

- [2027-01-02](dagbok/2027-01-02.md)
- [2027-01-01](dagbok/2027-01-01.md)
- [2026-12-31](dagbok/2026-12-31.md)
- [2026-12-30](dagbok/2026-12-30.md)
- [2026-12-29](dagbok/2026-12-29.md)
- [2026-12-28](dagbok/2026-12-28.md)
- [2026-12-27](dagbok/2026-12-27.md)
- [2026-12-25](dagbok/2026-12-25.md)
- [2026-12-24](dagbok/2026-12-24.md)
- [2026-12-23](dagbok/2026-12-23.md)
- [2026-12-22](dagbok/2026-12-22.md)
- [2026-12-21](dagbok/2026-12-21.md)
- [2026-12-20](dagbok/2026-12-20.md)
- [2026-12-19](dagbok/2026-12-19.md)
- [2026-12-18](dagbok/2026-12-18.md)
- [2026-12-17](dagbok/2026-12-17.md)
- [2026-12-15](dagbok/2026-12-15.md)
- [2026-12-16](dagbok/2026-12-16.md)
- [2026-12-14](dagbok/2026-12-14.md)
- [2026-12-13](dagbok/2026-12-13.md)
- [2026-12-12](dagbok/2026-12-12.md)
- [2026-12-11](dagbok/2026-12-11.md)
- [2026-12-10](dagbok/2026-12-10.md)

# Nyttoranking – vad i kunskapsbanken ger mest på jobbet

Senast uppdaterad 2026-12-20 (83 anteckningar, 10–20 dec). Rankingen bygger på tre saker: hur snabbt något går att använda i det dagliga arbetet (Claude Code, /kort-flödet, PR-granskning och CI, Next.js med MongoDB), vad det kostar att införa, och hur väl underlaget håller.

Det mesta av värdet ligger i ett tiotal anteckningar, och flera av dem landar i samma tre filer: CLAUDE.md, PR-mallen och CI-jobbet. CLAUDE.md-förslagen är sammanslagna i [ett samlat förslag](claude/2026-12-20-claude-md-forslag-adon.md).

## Topp 10 – gör något med dem nu

1. **Rensa CLAUDE.md** – [samlat förslag för adon-infotech och adon-crm](claude/2026-12-20-claude-md-forslag-adon.md), byggt på [testad CLAUDE.md](claude/2026-12-15-claude-md-test-och-prompt-caching.md), [Unhobbling](claude/2026-12-10-unhobbling-agent-harnesses.md), [Superpowers](claude/2026-12-14-superpowers-processinstruktioner-vs-mal.md) och [omtänkta best practices](claude/2026-12-17-omtankta-claude-code-best-practices.md). Stryk det koden redan visar, skriv mål och klarkriterier i stället för steglistor, behåll de outtalade reglerna. En timme som gör varje /kort-körning bättre.
2. **[Agent-PR:er efter merge](testning/2026-12-18-agent-pr-efter-merge.md)** – billiga regler med stöd i data: PR:er under ca 500 rader, ett test som misslyckas utan ändringen, och att PR:en hänvisar till sitt ärende.
3. **[Claude Approvals](claude/2026-12-10-claude-approvals-kodgranskning.md) + [Go och Oxide om LLM-granskning](arbetssatt/2026-12-15-llm-policy-granskning-go-oxide.md)** – granskningen är flaskhalsen när agenter skriver koden. Färdig checklista och PR-mall.
4. **[Feature management med trafikljus](devops/2026-12-16-feature-management-ai-refactoring.md)** – 🟢/🟡/🔴 på varje PR; auth, betalning och Mongo-migreringar är alltid 🔴.
5. **[Var oenig med AI](arbetssatt/2026-12-17-var-oenig-med-ai.md)** – regel mot onödiga fallbacks, retries och extra validering, ett av de vanligaste problemen i agentskriven kod.
6. **[Tester som data](testning/2026-12-11-tester-som-data.md)** – agenten får inte ändra befintliga testfall, CODEOWNERS bevakar katalogen.
7. **Säkerhetspaketet för CI** – [Redis-intrånget](devops/2026-12-18-redis-ci-intrang-github-tokens.md), [HashiCorp](devops/2026-12-14-hashicorp-ci-incident-iac-pipeline.md), [Snyk](devops/2026-12-17-snyk-software-factory.md), [egna tokens för agenter](devops/2026-12-16-agentidentitet-tailscale-as-itself.md). Pinna actions på commit-SHA, flytta produktionshemligheter till skyddade miljöer, kräv beroendekontroll, ge agenterna egna tokens med minsta behörighet.
8. **[Egna linters och auto-merge](devops/2026-12-10-egna-linters-och-auto-merge.md)** – gör om återkommande granskningskommentarer till ESLint-regler som Claude skriver.
9. **[Angie Jones mognadsmodell](arbetssatt/2026-12-20-angie-jones-ai-agenter-block.md) + [fast.ai om att hitta rätt problem](arbetssatt/2026-12-20-fastai-problem-finding.md)** – delegera hela kort när kravet är tydligt, lägg in ett utforskande steg när det är oklart.
10. **[Claude Code-changeloggarna](claude/2026-12-20-claude-code-changelog.md)** – påverkar verktygen redan nästa vecka (t.ex. att `/code-review` i CI blev tystare den 17 dec).

## Hög nytta – ta när tillfället kommer

- **Next.js-fällor att söka efter i koden:** [`'use cache'` som inte träffar](utveckling/2026-12-11-nextjs-use-cache-remote.md), [Cache-Control efter deploy](utveckling/2026-12-15-http-cache-control-efter-deploy.md), [Response.clone()](utveckling/2026-12-15-response-clone-buffrar-hela-nedladdningen.md).
- **Prestanda i listvyer:** [startTransition och INP](utveckling/2026-12-14-starttransition-inp.md) och [Logfire](utveckling/2026-12-20-logfire-frontend-observability.md).
- **Större refaktoreringar med agenter:** [spärrhaken från Miro](ai/2026-12-14-miro-angularjs-bort-med-agenter.md), [Shopifys verifieringsloop](ai/2026-12-10-shopify-rust-omskrivning-agentflotta.md).
- **[Cloudflares security-audit-skill](claude/2026-12-11-cloudflare-security-audit-skill.md)** – kör en gång per repo.
- **Avslutning på /kort-flödet:** [PR-artifacts med verifieringsrapport](devops/2026-12-16-github-pr-artifacts.md), [Devins lagkamratsregler](ai/2026-12-18-devin-neon-vs-opus-agent-ux.md).
- **Subagenter:** [agentteam-skalning](claude/2026-12-16-agentteam-skalning-anthropic.md), [samarbete slår routing](ai/2026-12-15-samarbete-slar-routing-perplexity.md).
- **[Leverantörsneutral harness](ai/2026-12-10-leverantorsneutral-ai-harness.md)** – aktuell när ADON byter från Codex till Claude.

## Värdefullt först när produkten får AI-funktioner

[evals-skills](claude/2026-12-20-evals-skills-hamel.md), [AI-benchmarks ljuger](ai/2026-12-19-ai-benchmarks-ljuger.md), [Opik](ai/2026-12-19-opik-llm-observability.md), [AI engineering i produktion](ai/2026-12-10-ai-engineering-koncept-produktion.md), [designa AI-avslag](utveckling/2026-12-14-designa-ai-avslag.md), [modeller är mer inställsamma på svenska](ai/2026-12-12-sykofanti-pa-andra-sprak-an-engelska.md), [async tools](claude/2026-12-13-async-tools-messages-api.md), [plattformen ska redovisa vad agenterna gör](devops/2026-12-18-plattformen-maste-redovisa-agenternas-handlingar.md). Hög kvalitet, men ger inget förrän adon-crm får LLM-funktioner – då blir evals-skills och benchmark-artikeln viktigast.

## Lägst nytta på jobbet

- **Bra att känna till, sällan att agera på:** Rust-SDK:t, Meta code-proof (Lean), looped transformers, Cloudflare Artifacts, MiniMax Code, Claude Duet och widgetar, Sign in with Claude, WAG, Explore.
- **Testidéer som kräver insats:** property-based testing ([formella metoder](testning/2026-12-10-formella-metoder-property-based-testing.md), [Ephyra](testning/2026-12-11-ephyra-agentisk-property-based-testing.md)) och [failover-test](devops/2026-12-11-uber-failover-validering-muttloader.md) – värda det för statusflöden och avtalslogik i adon-crm, men inte först.
- **Karriär och reflektion:** forward deployed engineer, podium of errors, build trap, Kent Beck – nyttiga för dig, inte för leveransen.

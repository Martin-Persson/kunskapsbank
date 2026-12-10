---
titel: Välja leverantörsneutral AI-kodharness – CNCF:s checklista i 7 områden
datum: 2026-12-10
kalla: https://www.cncf.io/blog/2026/12/07/choosing-a-vendor-neutral-ai-coding-harness/
nyhetsbrev: TLDR DevOps
taggar: [harness, claude-code, codex, agents-md, mcp, inlasning, verktygsval]
relevans: hög
---

## Sammanfattning

Julien Semaan (VP R&D på Kubex och tech lead i CNCF TAG DevEx) skrev den 7 december 2026 på CNCF-bloggen om hur man väljer ett AI-kodverktyg, en "harness", utan att låsa in sig. En harness kopplar en modell till utvecklarens miljö. Den bestämmer vilken kontext modellen får, vilka verktyg den kan köra, vilka behörigheter den har och om flödet kan köras obevakat i CI. Gruppen jämförde åtta CLI-harnesses: Claude Code, Codex, OpenCode, Pi, Goose CLI, Cline, Cursor CLI och Copilot CLI. Jämförelsen är en ögonblicksbild, ingen rankning.

## Nyckelpunkter

- **Att kunna välja leverantör är inte samma sak som att kunna flytta.** Vissa verktyg ansluter direkt till flera leverantörer, andra kräver proxy eller ett kompatibelt API.
- **Tre separata förmågor:** att köras utan gränssnitt (headless), godkännandekontroller och isolering. Vissa verktyg har dem inbyggda, andra kräver containrar eller extern infrastruktur.
- **Gemensamma konventioner räcker inte.** Två verktyg kan båda stödja AGENTS.md och MCP men ändå kräva olika konfiguration för MCP, credentials och behörigheter.
- **Öppen källkod förutsade inte förmåga.** Både öppna och proprietära verktyg hade styrkor och luckor.
- **Neutralitet är en skala**, inte ja eller nej. Fråga: vad är vi beroende av, och hur svårt är det att byta ut?

## Konkret: exit-plan i 7 områden

1. **Leverantörsoberoende:** kan verktyget ansluta direkt till flera leverantörer?
2. **Modellåtkomst och betalning:** kan befintliga abonnemang användas?
3. **Ägarskap och styrning:** vem styr roadmap, licens och distribution?
4. **Interoperabilitet:** stöd för AGENTS.md och MCP, och hur portabel är konfigurationen?
5. **Exekveringskontroll:** vad får agenten köra, och är isoleringen inbyggd eller extern?
6. **Automation:** kan samma flöde köras headless i CI?
7. **Exitkostnad:** vad måste ändras (konfig, integrationer, arbetsflöden) vid byte?

Bestäm först vilka områden som spelar roll, och skilj på inbyggt stöd och workarounds.

## Begränsningar

- Själva jämförelsematrisen sammanfattades inte i detalj här. Kolla källan för vilket verktyg som klarar vad.
- Verktygen förändras snabbt, så matrisen åldras.

## Så kan Martin använda det

- **ADON byter från Codex till Claude** i och med Team-planen. Kör checklistan som underlag i införandet: vad i nuvarande flöde är Codex-specifikt, till exempel CI-granskningen av PR:er, och vad blir exitkostnaden nästa gång?
- **Håll instruktionerna portabla.** Lägg projektregler i `AGENTS.md` och låt `CLAUDE.md` hänvisa dit, eller tvärtom. Då kan Robert eller Fredrik använda ett annat verktyg utan att reglerna försvinner.
- **Dokumentera MCP- och behörighetskonfigurationen** för /kort-flödet i repot, så att den går att återskapa i ett annat verktyg.

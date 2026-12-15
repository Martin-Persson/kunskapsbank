---
titel: Astryx – Metas öppna React-designsystem med CLI och MCP för kodagenter
datum: 2026-12-15
kalla: https://github.com/meta/astryx
nyhetsbrev: TLDR Dev
taggar: [react, designsystem, stylex, mcp, komponenter, agenter]
relevans: medel
---

Lästa källor: README i repot (<https://raw.githubusercontent.com/meta/astryx/main/README.md>) och Better Stacks guide (<https://betterstack.com/community/guides/ai/astryx-meta-design-system/>). Dokumentationssajten astryx.atmeta.com lästes inte.

## Sammanfattning

Astryx är Metas designsystem som enligt Meta vuxit internt i åtta år och driver över 13 000 appar. Det är öppen källkod (MIT) och i publik beta sedan juni 2026. Det bygger på React 19+ och StyleX, har 150+ tillgängliga komponenter (TLDR säger 200+), teman, mörkt läge, mallar, en CLI och en MCP-server så att kodagenter kan hitta komponenter, mallar och tokens.

## Nyckelpunkter

- Paket: `@astryxdesign/core`, `@astryxdesign/cli`, `@astryxdesign/build` och temapaket `@astryxdesign/theme-*`.
- StyleX används internt; konsumenten behöver inget byggplugin.
- Teman är CSS custom properties och skapas med `defineTheme`. Egen styling går med `className` (Tailwind, CSS modules eller vanlig CSS).
- CLI:n kan skriva ut dokumentation i agentvänligt format (`astryx docs ...`), vilket är tanken med "agent-ready".
- Publikt API kan fortfarande ändras.

## Konkret: kommandon, inställningar, exempel

```bash
npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex
npm install -D @astryxdesign/cli
npx astryx docs styling --dense
```

```ts
import { defineTheme } from '@astryxdesign/core/theme';

export const adonTheme = defineTheme({
  name: 'adon',
  color: { accent: '#04FF00' },
});
```

MCP-serverns exakta konfiguration för Claude Code stod inte i de lästa källorna; se astryx.atmeta.com.

## Begränsningar

- Beta; API och antal teman skiljer sig mellan källorna (README: sju teman, Better Stack: tio).
- Kräver React 19. Hur väl det fungerar med Next.js App Router och Server Components framgår inte av källorna.
- Att byta designsystem i ett befintligt projekt är ett stort jobb.

## Så kan Martin använda det

- Inte aktuellt att byta i adon-infotech eller adon-crm. Idén är däremot värd att låna: **ge Claude Code ett maskinläsbart komponentindex** (en `docs/components.md` eller en liten MCP-server över det egna designsystemet), så att agenten återanvänder befintliga komponenter i stället för att skapa nya.
- Kan prövas i ett nytt sidoprojekt där man vill se hur bra agenter bygger UI med ett MCP-anslutet designsystem.

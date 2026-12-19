---
titel: TanStack Hotkeys 1.0 – kortkommandon som fungerar på alla tangentbordslayouter
datum: 2026-12-19
kalla: https://tanstack.com/blog/announcing-tanstack-hotkeys-v1
nyhetsbrev: TLDR Dev (17 dec, från "Värt att kolla senare")
taggar: [react, kortkommandon, tillganglighet, i18n, tanstack]
relevans: medel
---

Lanseringsinlägget (Kevin Van Cott, 2026-12-16) lästes. API-referenssidan för `useHotkey` gick inte att hämta, så signaturer och options nedan bygger på exemplen i blogginlägget.

## Sammanfattning

TanStack Hotkeys 1.0 är ett typsäkert, tillgänglighetsinriktat bibliotek för kortkommandon på webben, med adaptrar för React, Preact, Vue, Solid, Svelte, Angular, Lit, Alpine och Ember. Det mest intressanta i inlägget är genomgången av varför kortkommandon är svåra. Matchar man bara på `event.key` (det skrivna tecknet) slutar `Mod+K` fungera på ryska och koreanska layouter, där K-tangenten ger л eller ㅏ. Matchar man bara på `event.code` (den fysiska tangentens plats på en amerikansk QWERTY) hamnar genvägarna fel på Dvorak och AZERTY. En naiv fallback från key till code skapar nya fel, t.ex. att AltGr+M på tyska tangentbord utlöser M, eller att Cmd+/Cmd- slår ut webbläsarens zoom.

Biblioteket matchar därför först på tecknet och faller tillbaka på tangentens position bara när tecknet inte kan beskriva en genväg (kyrilliska, koreanska). Det hanterar också IME-komposition, döda tangenter och Safaris extra Enter efter `compositionend` (`keyCode === 229`).

## Nyckelpunkter

- **`Mod`** blir Cmd på macOS och Ctrl på övriga system. Plattformsspecifika genvägar anges som `{ default, mac }`.
- **Fysiska bindningar** skrivs med hakparenteser: `'[KeyW]'` för spel- eller WASD-liknande styrning.
- **Sekvenser** har inget eget API. En genväg är en kord eller en array av kordar, t.ex. `['G', 'H']` med `timeout`.
- **`ignoreInputs: 'auto'`** (standard): Mod-, Escape-, F- och mediatangenter fungerar i textfält, medan enkla tecken, Enter och piltangenter lämnas åt fältet. Öppna `<dialog>`, popovers och ARIA-overlays får Escape först.
- **Scopes** via `HotkeysProvider` (`scope`, `exclusive`) följer komponentträdet, även genom portaler. Inre scope vinner.
- **Central deklaration:** `defineAppHotkeys` ger typade genvägar med metadata. `findAppHotkeyConflicts` hittar krockar och kan köras i enhetstester.
- **Användaren kan byta genvägar** med `useHotkeyRecorder` och `useCustomHotkeys` (bara överskrivningarna sparas).
- **Visning och a11y:** `useFormatForDisplay()` (⇧⌘S på Mac, Ctrl+Shift+S annars), `useFormatForAria()` för `aria-keyshortcuts`, och `suspendCharacterKeys` för WCAG 2.1.4 (enkla tecken som genvägar ska gå att stänga av).
- **Devtools:** `@tanstack/hotkeys-devtools` visar aktiva scopes, krockar och nedtryckta tangenter.
- **Testning:** 132 riktiga OS-layouttabeller, över 2 300 enhets-, property- och fuzz-tester, samt E2E-tester i tre webbläsare på tre OS.
- Storlek: ca 11 kB gzip (ca 12 kB med React). För enkla fall nämns `tinykeys` (ca 1 kB).

## Konkret: kommandon, inställningar, exempel

```bash
npm i @tanstack/react-hotkeys   # paketnamnet syns i exemplens import; kontrollera i quick-start
```

```tsx
import { useHotkey } from '@tanstack/react-hotkeys'

function Editor({ listRef }: { listRef: React.RefObject<HTMLElement> }) {
  useHotkey('Mod+S', () => saveDocument())
  useHotkey('?', () => openHelp())
  useHotkey({ default: 'Mod+Y', mac: 'Mod+Shift+Z' }, () => redo())
  useHotkey(['G', 'H'], () => goHome(), { timeout: 800 })   // sekvens
  useHotkey('Delete', () => removeRow(), { target: listRef }) // bara när listan har fokus
  return null
}
```

Konfliktkontroll i Vitest (skiss utifrån funktionsnamnen i inlägget, kontrollera exakt signatur i docs):

```ts
import { findAppHotkeyConflicts } from '@tanstack/hotkeys'
import { appHotkeys } from './hotkeys'

test('inga krockande kortkommandon', () => {
  expect(findAppHotkeyConflicts(appHotkeys)).toEqual([])
})
```

## Begränsningar

- Inlägget är skrivet av upphovspersonen, och jämförelsediagrammen är egna mätningar.
- API-referensen lästes inte. Exakta typer, standardvärden och paketnamn bör kontrolleras på <https://tanstack.com/hotkeys/latest/docs/overview>.
- Inlägget nämner på ett ställe "2.0", vilket inte stämmer med 1.0-lanseringen. Troligen ett skrivfel.

## Så kan Martin använda det

- **Kommandopalett (Ctrl/Cmd+K) i adon-crm:** använd `Mod+K` via biblioteket i stället för en egen `keydown`-lyssnare som jämför `e.key === 'k'`. Det är exakt den kod som går sönder på andra layouter. Svenska layouter klarar sig oftast, men kollegor och kunder kan ha andra.
- **Centralisera genvägarna** med `defineAppHotkeys` i en `hotkeys.ts` och lägg `findAppHotkeyConflicts` i CI-testerna. Krockar upptäcks då i PR-reviewn i stället för av användarna.
- **Hjälpdialog:** `useAppHotkeyList()` + `useFormatForDisplay()` ger en "?"-ruta med rätt symboler för Mac och Windows utan handskrivna tabeller.
- **Tillgänglighet:** sätt `aria-keyshortcuts` på knappar med `useFormatForAria()` och erbjud `suspendCharacterKeys` som inställning om enkla tecken (t.ex. "j"/"k") används som genvägar.
- Möjlig CLAUDE.md-regel för frontend-repon: "Kortkommandon registreras via TanStack Hotkeys i `hotkeys.ts`. Skriv aldrig egna `keydown`-lyssnare som jämför `event.key`."

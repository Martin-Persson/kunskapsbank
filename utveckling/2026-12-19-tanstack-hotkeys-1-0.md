---
titel: TanStack Hotkeys 1.0 – kortkommandon som fungerar på alla tangentbordslayouter
datum: 2026-12-19
kalla: https://tanstack.com/blog/announcing-tanstack-hotkeys-v1
nyhetsbrev: TLDR Dev (17 dec, från "Värt att kolla senare")
taggar: [react, kortkommandon, tillganglighet, i18n, tanstack]
relevans: medel
---

Lanseringsinlägget (Kevin Van Cott, 2026-12-16) lästes. API-referenssidan för `useHotkey` gav fel två gånger. Vid ett nytt försök samma kväll lästes i stället dokumentationens [overview](https://tanstack.com/hotkeys/latest/docs/overview.md), installation, React quick-start, guiderna "hotkeys", "app-hotkeys" och "cheat-sheet-ui-helpers" samt GitHub-README:n. Installation, options och exempel nedan kommer från dokumentationen. Exakta TypeScript-typer och returvärdet för `useHotkey` står inte på de lästa sidorna.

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
npm i @tanstack/react-hotkeys   # re-exporterar kärnan @tanstack/hotkeys
npm i -D @tanstack/react-devtools @tanstack/react-hotkeys-devtools   # valfritt
```

Krav: React 18+ och TypeScript 5.4+. TypeScript 6.0+ krävs om `defineAppHotkeys` ska ha fler fält än `hotkey`.

```tsx
import { useHotkey, useHotkeys } from '@tanstack/react-hotkeys'

function Editor({ listRef, isDirty }: { listRef: React.RefObject<HTMLElement>; isDirty: boolean }) {
  useHotkey('Mod+S', () => saveDocument(), { enabled: isDirty, preventDefault: 'always' })
  useHotkey('?', () => openHelp())
  useHotkey({ default: 'Mod+Y', mac: 'Mod+Shift+Z' }, () => redo())
  useHotkey(['G', 'H'], () => goHome(), { timeout: 800 })    // sekvens
  useHotkey('Delete', () => removeRow(), { target: listRef }) // bara när listan har fokus
  useHotkey('Mod+K', (event, ctx) => console.log(ctx.hotkey, ctx.kind)) // 'chord' | 'sequence'

  useHotkeys([
    { hotkey: 'Mod+Enter', callback: () => publish() },
    { hotkey: 'Mod+D', callback: () => duplicate() },
  ])
  return null
}
```

Hookarna läser argumenten vid varje render, så callbacken behöver ingen dependency-array. En chord kan också skrivas som objekt, t.ex. `{ key: 'S', mod: true, shift: true }` eller `{ code: 'KeyW' }`.

**Options** (tredje argumentet, eller `defaultOptions` på providern; hookens värden vinner):

| Option | Standard | Betydelse |
|---|---|---|
| `enabled` | `true` | `false` stänger av utan att avregistrera |
| `target` | `document` | ref, element, `document` eller `window` |
| `preventDefault` | `true` | `'always'` = även när genvägen inte körs |
| `stopPropagation` | `true` | |
| `ignoreInputs` | `'auto'` | `false` = gäller även i textfält |
| `eventType` | `'keydown'` | eller `'keyup'` |
| `capture` | `false` | kör före hanterare inuti target |
| `requireReset` | `false` | bara kordar: en gång per tryck, inte vid autorepeat |
| `timeout` | `1000` | bara sekvenser, ms mellan stegen |
| `conflictBehavior` | `'warn'` | `'warn'`, `'error'`, `'replace'`, `'allow'` |
| `scope` | närmaste providers | |
| `platform` | detekteras | `'mac'`, `'windows'`, `'linux'` (styr vad `Mod` betyder) |
| `meta` | – | `{ name, description, group }`, bara metadata |

TypeScript avvisar `timeout` på en enkel kord.

**Central deklaration** (`app-hotkeys.ts`):

```ts
import { defineAppHotkeys } from '@tanstack/react-hotkeys'

export const appHotkeys = defineAppHotkeys({
  'doc.save': { hotkey: 'Mod+S', meta: { name: 'Spara', group: 'Dokument' } },
  'doc.find': { hotkey: 'Mod+F', meta: { name: 'Sök', group: 'Dokument' }, scope: 'editor' },
  'nav.home': { hotkey: ['G', 'H'], meta: { name: 'Till start', group: 'Navigering' }, options: { timeout: 800 } },
  'palette.open': { hotkey: null, meta: { name: 'Kommandopalett' } }, // obunden, användaren kan sätta egen
})

declare module '@tanstack/react-hotkeys' {
  interface Register { appHotkeys: typeof appHotkeys }
}
```

```tsx
// Klientkomponent: <HotkeysProvider appHotkeys={appHotkeys}>
// I Next.js app/layout.tsx (Server Component): använd AppHotkeysProvider i stället
import { useAppHotkeys, useHotkey } from '@tanstack/react-hotkeys'

function DocEditor({ isDirty }: { isDirty: boolean }) {
  const hk = useAppHotkeys()
  useHotkey(hk['doc.save'], () => save(), { enabled: isDirty })
  return null
}
```

Scope för dialoger: `<HotkeysProvider scope="confirm-dialog" exclusive>`. Genvägarna måste registreras i ett **barn** till providern, eftersom hookarna läser närmaste provider ovanför.

`useAppHotkeyList()` ger `{ appHotkey, status, isCustom }`, där `status` är `'active' | 'suspended' | 'disabled' | 'inactive' | 'unbound'`. Det räcker för att bygga en hjälpruta.

Konfliktkontroll i Vitest (skiss: `findAppHotkeyConflicts` nämns i blogginlägget men stod inte på de lästa docs-sidorna, så kontrollera i API-referensen):

```ts
import { findAppHotkeyConflicts } from '@tanstack/hotkeys'
import { appHotkeys } from './hotkeys'

test('inga krockande kortkommandon', () => {
  expect(findAppHotkeyConflicts(appHotkeys)).toEqual([])
})
```

## Begränsningar

- Inlägget är skrivet av upphovspersonen, och jämförelsediagrammen är egna mätningar.
- API-referenssidan för `useHotkey` gick inte att läsa. Exakta typer och returvärde finns troligen på <https://tanstack.com/hotkeys/latest/docs/reference/index>, som inte lästs.
- Källorna är inte helt i fas. GitHub-README:n (lagrad kopia) kallar projektet "pre-alpha" och nämner `useHotkeySequence` men inte `useHotkeys` eller `HotkeysProvider`, och en guide är märkt "v0". Följ dokumentationen för 1.0.
- Inlägget nämner på ett ställe "2.0", vilket inte stämmer med 1.0-lanseringen. Troligen ett skrivfel.

## Så kan Martin använda det

- **Kommandopalett (Ctrl/Cmd+K) i adon-crm:** använd `Mod+K` via biblioteket i stället för en egen `keydown`-lyssnare som jämför `e.key === 'k'`. Det är exakt den kod som går sönder på andra layouter. Svenska layouter klarar sig oftast, men kollegor och kunder kan ha andra.
- **Centralisera genvägarna** med `defineAppHotkeys` i en `hotkeys.ts` och lägg `findAppHotkeyConflicts` i CI-testerna. Krockar upptäcks då i PR-reviewn i stället för av användarna.
- **Hjälpdialog:** `useAppHotkeyList()` + `useFormatForDisplay()` ger en "?"-ruta med rätt symboler för Mac och Windows utan handskrivna tabeller.
- **Tillgänglighet:** sätt `aria-keyshortcuts` på knappar med `useFormatForAria()` och erbjud `suspendCharacterKeys` som inställning om enkla tecken (t.ex. "j"/"k") används som genvägar.
- Möjlig CLAUDE.md-regel för frontend-repon: "Kortkommandon registreras via TanStack Hotkeys i `hotkeys.ts`. Skriv aldrig egna `keydown`-lyssnare som jämför `event.key`."

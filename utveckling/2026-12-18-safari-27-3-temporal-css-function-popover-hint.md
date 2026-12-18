---
titel: Safari 27.3 – Temporal, CSS @function, popover="hint" och dialog closedby
datum: 2026-12-18
kalla: https://webkit.org/blog/18661/webkit-features-for-safari-27-3/
nyhetsbrev: TLDR Dev (15 och 18 dec)
taggar: [safari, webkit, css, javascript, temporal, popover, mobil, frontend]
relevans: medel
---

## Sammanfattning

Safari 27.3 (WebKit-bloggen, 14 dec 2026) är en stor punktrelease med 435 buggfixar. För React/Next.js-utvecklare är tre saker särskilt viktiga: **JavaScripts Temporal-API** finns nu i Safari, **egna CSS-funktioner** (`@function`) och `if()` har landat, och det finns nya, deklarativa sätt att styra överlägg: `popover="hint"` för tooltips, `<dialog closedby>` och `interactive-widget` i viewport-meta för hur mobiltangentbordet påverkar layouten.

## Nyckelpunkter

**JavaScript**
- **Temporal:** `Temporal.PlainDate`, `Temporal.Instant`, `Temporal.ZonedDateTime`, `Temporal.PlainTime` och `Temporal.Duration`. Värdena är oföränderliga, månader är 1–12 och tidszoner hanteras med sommartid. Posten säger inte om `Temporal.Now` ingår.
- Iterator-hjälpare: `includes()`, `join()`, `chunks()`, `windows()`, `Iterator.zip()`, `Iterator.zipKeyed()`.
- Explicit resurshantering (`using`, `Symbol.dispose`), `import defer` och `import ... with { type: "text" }`.
- `fetch()` med strömmande request-body (`duplex: "half"`).

**CSS**
- `@function` med parametrar och standardvärden, `if()` med villkoren `media()`, `supports()` och `style()`.
- Fullt `attr()` med typ (t.ex. `type(<color>)`) i alla egenskaper, samt `random-item()`, `inherit()`, `ident()` och `calc-mix()`.
- `corner-shape` (round, squircle, bevel, scoop, notch, `superellipse()`), `object-view-box`, `outline-offset: inset`, `user-select` utan prefix.
- Fler transform- och opacity-animationer körs utanför huvudtråden, utan kodändring.

**Överlägg**
- `popover="hint"`: för tooltips. Öppnas från dina egna hover/fokus-hanterare, stänger bara andra hints och lämnar `popover="auto"` (t.ex. en öppen meny) öppen.
- `<dialog closedby="any | closerequest | none">`: `any` stänger på klick utanför och Esc, `closerequest` bara på Esc/tillbaka, `none` bara via din egen knapp. Bygger på `CloseWatcher`, som också stöds.
- `interactive-widget` i viewport-meta: `resizes-visual` (standard, tangentbordet täcker nederkanten), `resizes-content` (layouten krymper ovanför tangentbordet, viewport-enheter krymper och fasta bottenlister flyttas upp), `overlays-content` (ingenting ändras).

**Borttaget:** `DataTransferItemList.prototype.item()` (använd indexering) och `-webkit-line-clamp` med procent.

## Konkret: kommandon, inställningar, exempel

Mobilformulär där knappraden ska ligga ovanför tangentbordet (Next.js App Router):

```ts
// app/layout.tsx
import type { Viewport } from "next";

export const viewport: Viewport = {
  width: "device-width",
  initialScale: 1,
  interactiveWidget: "resizes-content",
};
```

Tooltip utan bibliotek:

```tsx
<button
  popoverTarget="tip-save"
  onMouseEnter={() => document.getElementById("tip-save")?.showPopover()}
  onMouseLeave={() => document.getElementById("tip-save")?.hidePopover()}
>
  Spara
</button>
<div id="tip-save" popover="hint">Sparar utkastet utan att skicka</div>
```

Modal som stängs med Esc och klick utanför:

```tsx
<dialog ref={dialogRef} closedby="any">…</dialog>
```

CSS-funktion och `if()`:

```css
@function --tint(--color, --amount: 10%) {
  result: color-mix(in oklch, var(--color) var(--amount), white);
}
.badge { background: --tint(var(--accent)); }
.card  { padding: if(media(width < 600px): 1rem; else: 2rem); }

@supports at-rule(@function) { /* progressiv förbättring */ }
```

Temporal för datum utan tidszonsbuggar:

```ts
const meeting = Temporal.ZonedDateTime.from("2027-03-27T09:00[Europe/Stockholm]");
const nextDay = meeting.add({ days: 1 }); // fortfarande 09:00 trots sommartidsbytet
```

## Begränsningar

- Stödet i andra webbläsare måste kontrolleras separat. `popover="hint"`, `closedby` och `@function` är inte överallt än; använd `@supports` eller en fallback.
- Typerna i React/TypeScript kan sakna `closedby`, `popover="hint"` och `Temporal` beroende på version. Det kan kräva en egen typdeklaration eller `lib: ["esnext"]`.
- Buggfixlistan för CSS lästes inte i sin helhet.

## Så kan Martin använda det

- **Mobilformulär i adon-crm:** testa `interactiveWidget: "resizes-content"` i Next.js-viewporten om fasta knappar eller bottennavigering hamnar bakom tangentbordet på iPhone. Det är en rad i `layout.tsx`.
- **Datum och tidszoner:** för bokningar, deadlines och påminnelser är Temporal på väg att bli det säkra valet framför `Date`. Med Safari på plats är det värt att låta Claude Code utvärdera en polyfill (eller väntan på Node-stöd) för datumlogiken, särskilt kring svensk sommartid.
- **Färre beroenden:** tooltips med `popover="hint"` och modaler med `<dialog closedby="any">` kan ersätta delar av ett UI-bibliotek. Lägg det som idé i ett designsystemkort snarare än att skriva om befintliga komponenter.
- Kopplar till [CSS Wrapped 2026](2026-12-13-css-wrapped-2026.md) och [startTransition och INP](2026-12-14-starttransition-inp.md).

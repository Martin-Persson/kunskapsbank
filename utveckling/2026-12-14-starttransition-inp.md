---
titel: Vad startTransition kan och inte kan göra för INP (React 19)
datum: 2026-12-14
kalla: https://calendar.perfplanet.com/2026/what-starttransition-can-and-cant-do-for-inp
nyhetsbrev: TLDR Dev
taggar: [react, nextjs, prestanda, inp, core-web-vitals]
relevans: hög
---

## Sammanfattning

Tejas Kumar (perfplanet, 13 dec 2026) mätte hur `startTransition` och `useDeferredValue` påverkar INP (Interaction to Next Paint) i React 19.3.1. Testet var ett sökfält som filtrerar en lista vid varje tangenttryckning. Slutsatsen:

- **Transitions hjälper när det långsamma är Reacts renderingsarbete.** React kan dela upp renderingen i avbrytbara bitar.
- **De hjälper knappt när det långsamma är DOM-arbete.** React kan inte dela upp commit-fasen, webbläsarens layout och paint eller städningen efter en stor unmount.
- Citat: "Transitions don't make laying out a huge list any cheaper."

## Nyckelpunkter

- **Uppsättning:**
  - Tre varianter av `onChange`:
    - akut: `setInput` + `setQuery`
    - transition: `setInput`, sedan `startTransition(() => setQuery(value))`
    - `useDeferredValue` på frågan
  - Listan är `memo`-ad.
  - Chrome 158 headless, 4× CPU-strypning och 120 ms mellan tangenttryck.
  - 20 körningar per läge; medianer redovisas.
- **CPU-tung lista** (3 000 rader, 0,1 ms CPU per rad):

  | Läge | INP |
  |---|---|
  | akut | 784 ms |
  | startTransition | 24 ms |
  | useDeferredValue | 24 ms |

  Inga long animation frames med transition.
- **DOM-tung lista** (6 000 rader × 8 `<span>` ≈ 54 000 element):

  | Läge | INP | input delay |
  |---|---|---|
  | akut | 520 ms | – |
  | startTransition | 408 ms | 193 ms |
  | useDeferredValue | 416 ms | – |

  Utfallet var bimodalt, cirka 200 eller cirka 410 ms per körning.
- **Samma DOM-tunga lista med högst 200 monterade rader:** akut 64 ms, transition och deferred 24 ms. Att krympa DOM:en var det enda som hjälpte i DOM-fallet.
- **Varför DOM-arbete blockerar:**
  - Renderingen avbröts fint (43 ms i bitar), men commit var ett enda block på 147 ms som tog bort tusentals rader. Tangenttryck under tiden väntar.
  - Nästa tangenttryck fick också betala för föregående commits städning. React tömmer väntande passiva effekter innan en ny uppdatering, och i 19.3.1 går den igenom varje borttagen fiber. Det syns som "Remaining Effects" och "Update Blocked" i Reacts spår i DevTools Performance.
- **React Profiler underskattar transitions.** Den räknar bara commits och ser inte bortkastat renderingsarbete (55 ms mot 1 649 ms i det akuta läget).

## Konkret: kommandon, inställningar, exempel

```tsx
const [input, setInput] = useState("");
const [query, setQuery] = useState("");

function onChange(e: React.ChangeEvent<HTMLInputElement>) {
  const value = e.target.value;
  setInput(value);                           // akut: fältet uppdateras direkt
  startTransition(() => setQuery(value));    // listan får vänta/avbrytas
}
// eller: const deferredQuery = useDeferredValue(query);
```

Beslutsregel från artikeln:

1. Läs faserna i INP-posten (input delay, processing, presentation) och LoAF-attributionen.
2. Ligger tiden i *processing* och syns komponentkod i LoAF → använd `startTransition` eller `useDeferredValue`.
3. Ligger tiden i style/layout eller i stora commits → krymp DOM:en med virtualisering (t.ex. TanStack Virtual) eller paginering.
4. Leta efter "Remaining Effects" och "Update Blocked" i Reacts spår.

## Begränsningar

- En syntetisk sida, en webbläsare och en maskin. Strypning är inte samma sak som en riktig mobil.
- Event Timing avrundar till 8 ms och tappar poster under 16 ms, så "24 ms" betyder strax över tröskeln.
- Absoluta siffror kunde variera upp till en tredjedel mellan omgångar. Bara listfiltrering testades.
- Repo: github.com/TejasQ/react-transitions-inp (inte läst).

## Så kan Martin använda det

- **Sök- och filterlistor i adon-crm** (kundlistor, aktivitetsloggar): mät först med Chrome DevTools Performance (React-spåren) eller `web-vitals` med attribution. Rör det tusentals rader är virtualisering eller serverpaginering via MongoDB (`limit` + cursor) rätt fix, inte `startTransition`.
- **Next.js App Router:** `useTransition` runt `router.push` vid filterbyten håller fältet responsivt, men en stor serverrenderad lista ger fortfarande en tung commit. Begränsa antalet rader som skickas.
- **CLAUDE.md-regel:** "Vid INP-problem: identifiera fas (processing vs layout/commit) innan du föreslår startTransition. Listor över ~500 rader ska virtualiseras eller pagineras."
- Komplement till [React-ramverk: overhead och Next.js App Router](2026-12-10-react-ramverk-overhead-nextjs.md).

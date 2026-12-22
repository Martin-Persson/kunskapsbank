---
titel: Bun 1.5 – AOT-kompilering till binär, inbyggd typkontroll, linter och formatterare
datum: 2026-12-22
kalla: https://bun.com/blog/bun-v1.5
nyhetsbrev: TLDR Dev
taggar: [bun, typescript, verktyg, prestanda, linter, prettier, claude-code]
relevans: medel
---

Lästa sidor: Bun 1.5-bloggen (ungefär första femtedelen ordagrant, resten via sammanfattning; slutet lästes inte), [AOT-dokumentationen](https://bun.com/docs/compiler/aot.md) och [kompatibilitetssidan](https://bun.com/docs/compiler/compatibility.md). Sidan om bibliotek (Next.js m.m.) lästes inte.

## Sammanfattning

Bun 1.5 har tre stora nyheter. **`bun compile`** kompilerar TypeScript/JavaScript inklusive npm-paket till en maskinkodsbinär i förväg (AOT, experimentellt). En kompilerad Express-server startar 3,5 gånger snabbare än på Buns JIT och använder 39 % mindre minne, men under varm last kan JIT:en vara snabbare (Express 11 % långsammare kompilerad). Claude Code har gått över till AOT-kompilatorn (v2.1.339) med 40 % mindre minne, 40 % mindre CPU och 20 % snabbare start. Dessutom kommer **`bun check`** (typkontroll, port av typescript-go), **`bun lint`** (1 048 regler, läser ESLint- och oxlint-konfig) och **`bun fmt`** (Prettier-kompatibel).

## Nyckelpunkter

- `bun compile` = `bun build --compile --aot`. Typkontrollerar först; typfel stoppar bygget med exit 1.
- Bygger bara för den plattform man kör på. Korskompilering kräver `--no-aot`.
- Start (kompilerad / Bun JIT / Node): Express 22 / 78 / 112 ms, Hono 9 / 22 / 104 ms. Toppminne Express 53 / 88 / 98 MiB.
- `bun check` på 905 filer: 0,86 s mot tsc 3,22 s, och en tredjedel av minnet. Ingen språkserver – editorn använder fortfarande TypeScript.
- `bun lint` har 21 Next.js-regler och `--doctor` som visar vilka ESLint-plugins som kan tas bort. Formateringsregler som `semi`/`quotes` körs inte.
- `bun fmt` matchar Prettier 3.9.9 på 9 648 av 9 731 tester.
- Brytande: `Bun.serve()` och `bun build` är production som standard; asynkrona assertions i `bun test` måste awaitas.

## Konkret: kommandon, inställningar, exempel

```bash
bun upgrade

# AOT-binär
bun compile ./server.ts --outfile server
./server
bun compile ./main.ts --explain          # visar långsammaste raderna och förslag
bun compile ./server.ts --compile-autoload-dotenv   # .env läses annars inte
bun compile ./render.js --asset ./template.html     # filer som läses med fs måste bäddas in

# Typkontroll, lint, format
bun check
bun lint --fix
bun lint --staged --fix && bun fmt --staged   # bra som pre-commit
bun fmt --check
```

package.json-byte enligt bloggen:

```json
"lint": "bun lint",
"format": "bun fmt"
```

Kompatibilitetsfällor: kod som genererar funktioner med `new Function` blir långsam (zod 4, ajv, fast-json-stringify) – för zod 4 finns `z.config({ jitless: true })`. Dynamisk `import()` med beräknad sökväg kan ge `ERR_MODULE_NOT_FOUND`. Inbyggda objekt är skrivskyddade (man kan inte ersätta `Array.prototype.push`). Next.js laddar sidor via dynamiska sökvägar och kräver särskilda kommandon (biblioteksidan, ej läst).

## Begränsningar

- AOT är experimentellt.
- Ingen av de lästa sidorna nämner MongoDB-drivrutinen; om den fungerar med `bun compile` är okänt.
- Att en hel Next.js-app kan kompileras är inte bekräftat i det som lästes.

## Så kan Martin använda det

- **Låg risk först:** prova `bun check` och `bun lint` i adon-crm eller adon-infotech som ett snabbare komplement i pre-commit och i agentens verifieringssteg (Claude Code kan köra `bun check` efter varje ändring snabbare än `tsc`). Behåll `tsc`/ESLint i CI tills resultaten jämförts.
- **`bun compile` passar små fristående verktyg**, t.ex. CLI-skript, MCP-servrar eller workers som pratar med MongoDB – inte Next.js-appen. Testa en liten MCP-server och mät start och minne.
- Om zod används i API-validering: tänk på `jitless` om koden någon gång AOT-kompileras.
- Relaterat: [TypeScript 7.1](2026-12-18-typescript-7-1.md) (samma typescript-go-grund).

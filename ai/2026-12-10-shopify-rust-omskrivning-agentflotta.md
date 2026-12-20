---
titel: Shopify skrev om Storefront Renderer i Rust på 90 dagar med en flotta AI-agenter
datum: 2026-12-10
kalla: https://shopify.engineering/rust
nyhetsbrev: TLDR Dev, TLDR DevOps
taggar: [agenter, migrering, spec-driven, verifiering, rust, ci]
relevans: hög
---

## Sammanfattning

Logan Martel (Shopify Engineering, 8 dec 2026) beskriver hur Shopify ersatte sin Ruby-baserade Storefront Renderer med en Rust-version på 90 dagar före Black Friday. Nästan 20 000 PR:er mergades, i snitt 1,4 miljoner ändrade rader per vecka. Det bärande var inte agenterna i sig utan **verifieringsloopen**: ett bibliotek av språkoberoende specar (sparade request/response-fall) som varje agent-PR måste klara.

Resultat enligt artikeln: medianens svarstid och CPU ungefär halverades, och vissa handlares sidor laddade upp till 3 gånger snabbare. Uppgifterna om Black Friday-volymer kom bara via en sammanfattning av artikelns slut och är inte kontrollerade.

## Nyckelpunkter

- **Specarna är JSON i Given-When-Then-form:** ett baslinjetillstånd i databasen, en patch av rader, `steps` (requesten), `checks` och `effects` (sidoeffekter som metrics). Okända fält får laddningen att fallera.
- **Två källor till specar:**
  1. *Import:* Rubys integrationstester parsades med Prism. Varje assertion blev en check som pekar på sin Ruby-fil och rad. Agenter krympte varje test till minsta möjliga tillstånd som behöll täckningen.
  2. *Discovery:* skuggtrafik spelades upp mot Rust-byggen, och agenter destillerade skillnaderna till nya specar. Bara kandidater som passerar på Ruby och fallerar på Rust behölls.
- **`known_failure` som en spärrhake (strikt xfail).** En spec som plötsligt börjar passera får körningen att fallera, så markeringen måste tas bort i samma ändring. Därefter kan specen aldrig glida tillbaka.
- **Snabb lokal loop.** Den gamla loopen krävde en deploy på över 40 minuter per gissning. Nu körs en spec på en bråkdel av en sekund.
- **Orkestrering:**
  - Agenter tar specar markerade som kända fel, implementerar, tar bort markeringen och öppnar en PR som måste klara alla specar.
  - En andra agent på **en annan modell** granskar innan merge queue.
  - Discovery och fixning delades i separata spår, eftersom en enda loop fick agenterna att stanna upp.
- **Koordination via anslagstavla.** Från vecka 3 användes en intern tavla ("Usenet"). En uppgift är ett inlägg som anger vilka specar den stänger och vilka sökvägar den väntas ändra. Agenterna kollar överlappande anspråk innan de ändrar något. Ett anspråk är ett lån som löper ut om det inte förnyas, och inget låses.
- **Kodkontroll:** deterministiska lints plus ja/nej-frågor till en liten klassificerare, som ställs två gånger (en gång med kommentarerna borttagna). Den blev obligatorisk i vecka 5. Exempel på regel: blockera omimplementation av en rutin som en delad modul redan äger.
- **Arkitekturen som skyddsräcke.** Typade request-steg gör att kod som behöver butiken innan den är upplöst inte kompilerar.
- **Utrullning:**
  - Envoy-spegling av läs-trafik från vecka 5, med över 50 miljoner speglade requests.
  - Feltolerans testades med fault injection, TLA+-modeller, Game Days och lasttester.
  - Canary i vecka 9 med sessionsfäst routing. Båda renderarna delade varukorg och session, så att rollback var säker.

## Fallgropar de nämner

- Specar kan passera på felaktig kod: en Ruby-rutin hoppade över inledande punkter, men agenternas version gjorde det inte.
- Retry-wrappers dolde det verkliga nätverksfelet.
- En connection pool tog slut innan CPU:n gjorde det.

## Begränsningar

- Artikeln beskriver inte i detalj hur arbetet delades upp i PR:er.
- Shopify hade redan ett verifieringsverktyg och stor skuggtrafik. Det mesta av vinsten kommer från den infrastrukturen.
- Lärdomen enligt Shopify själva: en grön spec är **nödvändig men inte tillräcklig**.

## Så kan Martin använda det

- **Bygg verifieringsloopen innan agenterna skriver kod.** Vid större refaktoreringar i adon-crm eller adon-infotech (t.ex. Pages → App Router eller ett nytt datalager mot MongoDB): spela först in request/response-par från nuvarande API-routes som JSON-fixtures. Låt sedan Claude Code implementera tills fixtures passerar.
- **Spärrhake-mönstret går att återskapa i Vitest/Jest** med `test.fails`. Kräv att markeringen tas bort i samma PR som fixen.
- **Låt en annan modell granska.** Om Claude skriver, låt en annan modell eller konfiguration granska. Det minskar delade blinda fläckar.
- **Lättviktig koordinering mellan parallella agenter:** en delad fil eller ett Trello-kort per uppgift, med "vilka sökvägar jag rör" och en tidsgräns på anspråket.

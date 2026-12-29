---
titel: Claude Desktops dolda enhetsskanner (Umber Finch) – vad den samlade in och hur man kontrollerar
datum: 2026-12-29
kalla: https://www.androidauthority.com/claude-desktop-hidden-device-scanner-removed-3750308/
kalla_last: nej
nyhetsbrev: Forward Future
taggar: [claude-desktop, integritet, sakerhet, telemetri]
relevans: medel
---

**Lästa källor:** Det finns ingen förstapartskälla. Allt bygger på andrahandskällor: [Android Authority](https://www.androidauthority.com/claude-desktop-hidden-device-scanner-removed-3750308/) och [Sulat](https://news.sulat.com/2026/12/28/claude-desktop-device-check/) (uppdaterad 29 dec), plus Forward Futures text från 29 dec. BleepingComputer och Tom's Hardware gick inte att hämta. Sulat hänvisar till en kodgranskning på GitHub ([B1anYu/claude-telemetry-audit](https://github.com/B1anYu/claude-telemetry-audit/blob/c0e422cc45d986b1993545eab197e2fb09176716/telemetry/desktop.md)), som inte lästes. Kontrollera siffrorna där innan något viktigt byggs på dem.

## Sammanfattning

I Claude Desktop (Windows och macOS) fanns en odokumenterad komponent, `umber-finch.bin`, som kartlade datorn den kördes på. Den hittades av utvecklaren bakom LiteLoaderCC, en pluginladdare för Claude. Filen låg krypterad i appen, och nyckeln skickades från Anthropics server strax efter inloggning. Anthropics Addy Osmani skrev på X att det var ett test på vissa Desktop-konton för att hitta kontofarmer och återförsäljare. Han skrev också att den aldrig läste chattar och att testet är avslaget. Version 20.3155.2 (28 dec) saknar filen. Version 20.3155.1 (24 dec) har den.

Anthropic har inte sagt hur många konton som ingick, vilka fält som faktiskt skickades eller hur länge de sparas. Enligt källorna gällde det bara Claude Desktop, inte Claude Code.

## Nyckelpunkter

- **Omfattning:** Vid en offlinekörning gjorde komponenten 153 systemfrågor och byggde en rapport med 136 fält. Det enda serversvar som setts offentligt begärde 26 fält. Forward Future skrev "mer än 120 detaljer".
- **Vad som lästes, enligt Sulat:**
  - hårdvara: processor, minne, grafikkort, skärmar och batteri
  - plats: tidszon, landsinställning och de fyra första språken
  - unika ID:n: Windows maskin-ID, säkerhetschipets nycklar och Apples enhetstoken
  - nätverk: lokala adresser, proxy och öppna portar
  - säkerhet: antivirus, diskkryptering och tecken på virtuell maskin
  - antal tangent- och musrörelser under fem sekunder
- **När den körde:** cirka 30 sekunder efter start, högst en gång per dygn och konto, eller vid inloggning.
- **Undantag:** utloggade användare, företag som kör via en annan molnleverantör och HIPAA-organisationer hoppades över, enligt granskningen.
- **Analysinställningen hjälpte inte:** att stänga av analytics stoppade inte kontrollen.
- **Integritetspolicyn** nämner inte tangentbord, mus, hårdvara eller fingeravtryck (Sulat).
- **Reaktioner:** Gergely Orosz kallade det spyware och avinstallerade appen. Osmani skrev i ett andra inlägg att han inte var inblandad i ändringen och vill att Anthropic håller "a higher bar".

## Konkret: kommandon, inställningar, exempel

Kontrollera att din Mac-installation inte har filen (från Sulat):

```bash
npx @electron/asar list "/Applications/Claude.app/Contents/Resources/app.asar" | grep umber
# Ingen utskrift = filen finns inte
```

- Uppdatera till 20.3155.2 eller senare. Versionen syns under *Om Claude*.
- Om ett konto stängts av felaktigt finns överklagandet på [support.claude.com](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals).
- Om du administrerar jobbdatorer: fråga Anthropic skriftligt vilka konton som testades, vilka fält som samlades in och hur länge de sparas.
- Undvik plugins som lovar att kringgå kontrollen. De är själva en risk.

## Begränsningar

- Alla uppgifter kommer från tredjepartsgranskningar och nyhetsartiklar. Anthropic har inte publicerat någon egen redogörelse.
- Det är inte visat att de 136 fälten faktiskt skickades. Det är heller inte visat att datan användes för avstängningar.
- Forward Future kallar Osmani "Anthropic engineer". Andra källor beskriver honom som anställd med Claude Code-ansvar. Rollen påverkar inte sakfrågan.

## Så kan Martin använda det

- **Kolla din egen installation** med kommandot ovan och se att Desktop är uppdaterad. Det tar en minut.
- **Använd Claude Code eller webben för känsligt kundarbete.** Det gäller till exempel kunddata i adon-crm. Ingen källa säger att Claude Code berördes.
- **Lärdom för egna appar:** om adon-infotech eller adon-crm någon gång samlar in enhetsdata mot bedrägerier, dokumentera det i integritetspolicyn och visa det för användaren. Det är just tystnaden som skapade bråket här, mer än själva tekniken.
- **Hör ihop med** [sparade inloggningar och browseruppgifter](2026-12-23-sparade-inloggningar-browseruppgifter.md) och [sandlådor som behörighetsmodell](../devops/2026-12-26-sandlador-som-behorighetsmodell.md): ge desktopagenter så lite åtkomst till datorn som möjligt.

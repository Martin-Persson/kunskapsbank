---
titel: Sparade inloggningar för Claudes webbläsaruppgifter (beta)
datum: 2026-12-23
kalla: https://claude.com/changelog/saved-logins-for-browser-tasks
nyhetsbrev: AlphaSignal
taggar: [claude, webblasare, inloggning, schemalagda-uppgifter, sakerhet]
relevans: medel
---

> Läst: changelog-posten (18 dec) och hjälpartikeln <https://support.claude.com/en/articles/19073289>.

## Sammanfattning

Claude kan nu spara en inloggning per webbplats och själv logga in under webbläsaruppgifter, så att arbetet inte stannar vid inloggningsrutan. Lösenordet skrivs direkt i sajtens formulär och syns aldrig i chatten. Det finns två lägen: *Ask every time* (standard, du godkänner med passkey) och *Always allow* (Claude loggar in själv, även i schemalagda uppgifter). Beta för Pro, Max och Ultra i USA.

## Nyckelpunkter

- **Var:** molnwebbläsaren på webben, Mac (macOS 15+) och iOS, plus inbyggda webbläsaren i Claude för Mac. I Claude och Claude Duet. Inte Android, Windows eller Claude in Chrome ännu. Bara när du befinner dig i USA.
- **Spara:** när inloggningskortet visas, fyll i, kryssa "Save for next time", välj läge. En inloggning per sajt. Går inte att se eller exportera lösenordet – det är ingen lösenordshanterare.
- **Ask every time:** godkänn varje inloggning med passkey (Apple Passwords, 1Password eller Google Password Manager). Lösenordet krypteras dessutom med en nyckel som Anthropic inte har. Schemalagda uppgifter behöver godkännande varje gång.
- **Always allow:** Anthropic håller nyckeln. Schemalagda uppgifter godkänns första gången per uppgift; frågar igen om uppgiften eller inloggningen ändras, om du loggar ut överallt eller inte använt Claude på ca 45 dagar.
- **Kryptering:** AES-256-GCM, egen nyckel per inloggning. Anthropic ser alltid sajt och användarnamn. Används inte för träning.
- **Livslängd:** lösenord raderas 90 dagar efter senaste sparning. Molnwebbläsarens session kan leva upp till sju dagar. Kopior kan finnas i krypterade backuper ca tre veckor.
- **Undantag:** många banker och SSO-leverantörer går inte att spara.
- **Hantera:** Settings → Capabilities → Saved logins. Byt läge, uppdatera lösenord eller ta bort. Misstänkt aktivitet: Settings → Account → Log out of all devices.

## Begränsningar

- Bara USA än så länge – Martin kan inte använda det från Sverige.
- *Always allow* betyder att Claude kan agera som dig på sajten medan du är borta. Använd bara för konton med låg risk.
- SSO (t.ex. Microsoft- eller Google-inloggning) fungerar ofta inte.

## Så kan Martin använda det

- Inte användbart direkt (USA-krav), men värt att bevaka för schemalagda uppgifter som behöver läsa en inloggad sida, t.ex. en leverantörsportal eller en dashboard utan API.
- Principen är bra att låna i egna agentflöden i adon-crm: hemligheten fylls i av verktyget och når aldrig modellens kontext. Jämför [Sign in with Claude](2026-12-17-sign-in-with-claude.md) och [agenter som loggar in som sig själva](../devops/2026-12-16-agentidentitet-tailscale-as-itself.md).
- Regel att ta med: ge aldrig en agent *Always allow* på konton som kan betala, radera data eller ändra behörigheter.

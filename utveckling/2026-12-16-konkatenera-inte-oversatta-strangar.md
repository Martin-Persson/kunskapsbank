---
titel: Konkatenera inte översatta strängar – hela meningen till översättaren, länken som platshållare
datum: 2026-12-16
kalla: https://ivylocalization.com/articles/why-devs-shouldnt-concatenate-translated-strings
nyhetsbrev: TLDR Dev
taggar: [i18n, oversattning, nextjs, react, next-intl, ux]
relevans: medel
---

Källa: "Why Devs Shouldn't Concatenate Translated Strings", Aaron Presley, Ivy, 11 dec 2026. Artikelns exempel är i Laravel/Blade; Next.js-exemplen nedan är egna.

## Sammanfattning

Ett vanligt mönster är att dela upp en mening i fragment och sätta ihop dem i koden: en översatt inledning ("By continuing, you agree to our") följd av en länk med den översatta texten "Privacy Policy". Det ser förnuftigt ut – länktexten återanvänds och URL:en hålls utanför översättningen – men det **tvingar alla språk in i engelsk ordföljd**. Språk ordnar subjekt, verb, objekt och bisatser olika, och översättaren kan inte översätta ett fragment som inte är en hel sats. Lösningen: lägg **hela meningen under en nyckel** med länken inbäddad, och skicka URL:en som en **platshållare**.

## Nyckelpunkter

- Fragment + konkatenering = engelsk struktur i alla språk. Översättaren ser ofullständiga satser utan sammanhang.
- Även inom ett språk kan samma mening formuleras på flera sätt; tekniken får inte låsa ordföljden.
- Hela meningen i en nyckel låter översättaren flytta länken dit den hör hemma.
- URL:en ska fortfarande ligga utanför översättningen – som variabel, inte som hårdkodad text.
- Artikeln visar exempel på olika satsordning i engelska, spanska, tyska och arabiska (granskat av språkgranskare).
- Författaren aviserar en kommande text om att även återanvändning av fraser som "Privacy Policy" är ett felaktigt antagande.

## Konkret: kommandon, inställningar, exempel

Artikelns före/efter (Laravel):

```php
// Före – fragment
'agree_prefix'   => 'By continuing, you agree to our',
'privacy_policy' => 'Privacy Policy',

// Efter – hela meningen, URL som platshållare
'agree_to_privacy_policy' => 'By continuing, you agree to our <a href=":url">Privacy Policy</a>.',
```

```html
<p>{!! __('legal.agree_to_privacy_policy', ['url' => e($url)]) !!}</p>
```

Motsvarighet i Next.js med **next-intl** (eget exempel) – rich text i stället för rå HTML, så att inget behöver köras genom `dangerouslySetInnerHTML`:

```json
// messages/sv.json
{ "Legal": { "agree": "Genom att fortsätta godkänner du vår <link>integritetspolicy</link>." } }
// messages/en.json
{ "Legal": { "agree": "By continuing, you agree to our <link>Privacy Policy</link>." } }
```

```tsx
import Link from "next/link";
import { useTranslations } from "next-intl";

export function AgreeText({ href }: { href: string }) {
  const t = useTranslations("Legal");
  return <p>{t.rich("agree", { link: (chunks) => <Link href={href}>{chunks}</Link> })}</p>;
}
```

Samma idé i **react-i18next** med `<Trans>`:

```tsx
<Trans i18nKey="legal.agree" components={{ link: <a href={url} /> }} />
// "agree": "Genom att fortsätta godkänner du vår <link>integritetspolicy</link>."
```

## Begränsningar

- Artikeln handlar om ordföljd; den går inte in på genus, kasus, plural eller höger-till-vänster-layout. För plural och variabler behövs ICU MessageFormat (som next-intl stöder).
- Laravel-exemplet sätter rå HTML i översättningen och skriver ut den oescapad (`{!! !!}`). Det kräver att översättningsfilerna är betrodda; i React är rich-text-komponenter säkrare.
- Artikeln avslutas med reklam för Ivys översättningstjänst.

## Så kan Martin använda det

- **Granska befintliga texter:** sök i adon-crm efter JSX där `t("...")` står direkt före eller efter en `<Link>` eller `<a>` i samma mening – det är tecknet på fragment. Ersätt med `t.rich` och en hel mening.
- **CLAUDE.md-regel för i18n:** "Dela aldrig upp en mening i flera översättningsnycklar. Använd en nyckel med `t.rich` och taggar (`<link>`, `<b>`) för inbäddade element. URL:er skickas som props, aldrig i översättningsfilen."
- **Kodgranskning:** lägg punkten i PR-checklistan för UI-ändringar i adon-infotech-projektet om det har flera språk.

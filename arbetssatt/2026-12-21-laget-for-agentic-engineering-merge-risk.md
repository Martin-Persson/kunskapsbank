---
titel: Läget för agentic engineering (Kieran Gill) – och Warps merge-risk-skill
datum: 2026-12-21
kalla: https://blog.kierangill.xyz/state-of-agentic-engineering
nyhetsbrev: Leadership in Tech
taggar: [arbetssatt, trunk-based, kodgranskning, merge-risk, skills, molnagenter, teknisk-skuld]
relevans: hög
---

Lästa källor: hela blogginlägget och Warps skill <https://github.com/warpdotdev/common-skills/blob/main/.agents/skills/merge-risk/SKILL.md> (lagrad kopia från 21 okt 2026).

## Sammanfattning

Kieran Gill, ingenjör på Blueberry Pediatrics, beskriver hur de team han respekterar arbetar i slutet av 2026, och vilka mål han satt för sitt eget team 2027. Det är en åsiktstext utan studier och med anonyma källor. Det mest användbara är måldokumentet och länken till Warps **merge-risk**, en färdig skill som bedömer risken med att merga en PR.

## Nyckelpunkter

- **Små commits direkt på main**, feature flags och snabb revert i stället för långa PR-köer.
- **Automatiserad granskning.** Teamet skriver ner sin risktolerans i ett dokument. Agenten avgör om noll, en eller två människor behövs. Den kan också läsa användningsdata, till exempel om en route fortfarande anropas innan den tas bort.
- **Agenter bevakar releaser** med anonymiserad åtkomst till loggar, traces och produktionsdata.
- **Molnagenter** med webbläsare och Docker gör att många inte kör någon lokal dev-server.
- **Högt ägarskap.** Den som promptade fram ett problem städar upp det.
- **Många små egna verktyg**, varav de flesta kastas. Långsamma tester och byggen tolereras inte.
- **Bevis på PR:en:** agenter testar och bifogar video före och efter.

### Hans mål för 2027

1. Fullstack-arbete ska gå att slutföra i molnet, inklusive test av appen.
2. Bakgrundsagenter som bevakar releaser, tar första steget vid allvarliga incidenter och läser interna feedbackkanaler.
3. Merge-risk på varje PR och automatisk granskning av 80 % av PR:erna, testad mot historiken. Det är ett mål, inte ett resultat, och han skriver att det kanske inte blir av under 2027.
4. Betala av teknisk skuld i produktarbetet: ta bort oanvänd kod och kolumner, håll modulgränser med linting, dela upp jättemodeller.

## Konkret: merge-risk

Fem kategorier får 1 (bra), 2 (medel) eller 3 (dåligt):

| Kategori | Fråga | Vikt |
|---|---|---|
| Impact | Hur stor yta påverkas? Auth, behörighet, betalning, persondata, hemligheter, migreringar, beroenden och infra höjer alltid | 2 |
| Verification | Finns skärmbilder/inspelning för UX, profilering för prestanda, testade kantfall? | 2 |
| Rollback cost | Går det att backa, eller är det en envägsdörr? | 1,5 |
| Error detection | Övervakas kritiska flöden? Sväljs fel eller döljs de av fallbacks? | 1 |
| Alignment | Stämmer koden med PR-text och ärende? Är sidoändringar dokumenterade? | 1 |

Poäng = summa(betyg × vikt) / 7,5. **Låg** under 1,5, **medel** 1,5 till under 2,25, **hög** från 2,25.

Utdata är risknivån och korta punkter per kategori om vad som höjer risken. Siffran visas inte. Skillen säger inget om antal granskare.

```bash
npx skills@latest add warpdotdev/common-skills --list
```

Repots exempel installerar för Warp (`--agent warp`). För Claude Code är det enklast att läsa filen och kopiera den till `.claude/skills/merge-risk/SKILL.md`. Repot anger MIT-licens; licensfilen lästes inte.

## Begränsningar

- Urvalet av team är författarens eget och inga företag namnges som källa.
- Agenter kan få PR:er att växa för varje granskningsrunda, en risk han själv nämner.
- Commits direkt på main förutsätter bra tester, flaggor och snabb rollback.
- Merge-risk säger inte hur N/A ska räknas i snittet.

## Så kan Martin använda det

- **Lägg en anpassad merge-risk-skill i adon-crm** och kör den som sista steg i /kort innan PR:en öppnas. Översätt låg/medel/hög till 🟢/🟡/🔴 så att den passar [CLAUDE.md-förslaget](../claude/2026-12-20-claude-md-forslag-adon.md).
- **Testa bakåt först:** kör den på 20 gamla PR:er, varav några ledde till buggar. Hamnar de i hög risk? Justera annars vikterna.
- **MongoDB-tillägg:** schemaändringar, index på stora samlingar och `updateMany` utan rollback räknas som envägsdörr.
- **För adon-infotech:** pröva "tas routen bort säkert?" mot faktiska anropsloggar i stället för att bara söka i koden.
- Se även [Claude Approvals](../claude/2026-12-10-claude-approvals-kodgranskning.md) och [feature management](../devops/2026-12-16-feature-management-ai-refactoring.md).

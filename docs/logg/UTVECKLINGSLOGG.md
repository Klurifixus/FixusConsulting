# Utvecklingslogg — Fixus Consulting (fixusconsulting.se)

Bara-lägg-till: nya poster längst ner, äldre poster ändras aldrig. Läsare:
Pierres assistent och ledningsgruppen. Skrivare: varje Claude-session (mallen
nedan, via `scripts/logg-post.sh`), `.githooks/post-commit` (en rad per commit) och
`scripts/logg-status.sh --snapshot` (automatisk ögonblicksbild från Claude
Code-hooken). Loggen visar även det som bara finns lokalt och inte är pushat.

Aldrig nycklar, lösenord, tokens, personnummer eller kunddata här.

Mall för en sessionspost (max 8 rader):

    ## 2026-10-01 14:05 – session (Claude i VS Code)
    - Gjort: …
    - Beslut: …
    - Öppet / nästa steg: …
    - Git: branch X, N ändrade filer ej committade, M commits ej pushade

Rader som automatiken lägger till:

    - [commit] <kort hash> <branch> <rubrik>
    ## <tid> – automatisk ögonblicksbild   (följt av utdata från scripts/logg-status.sh)

---
- [commit] 381f712 chore/utvecklingslogg Utvecklingslogg för assistenten och ledningsgruppen: loggfil, statusskript, spårade git-hookar och CLAUDE.md-avsnitt

## 2026-09-30 17:03 – automatisk ögonblicksbild

```
Tid:     2026-09-30 17:03
Branch:  chore/utvecklingslogg
Ändrat:  1 filer ej committade
   M docs/logg/UTVECKLINGSLOGG.md
Pushat:  upstream saknas för chore/utvecklingslogg
  1 commits som inte finns på origin/main
  381f712 Utvecklingslogg för assistenten och ledningsgruppen: loggfil, statusskript, spårade git-hookar och CLAUDE.md-avsnitt
Senaste 5 commits:
  381f712 2026-09-30 17:01 Utvecklingslogg för assistenten och ledningsgruppen: loggfil, statusskript, spårade git-hookar och CLAUDE.md-avsnitt
  bccfca1 2026-09-09 22:24 Reposition site as profile + catalogue: person-first hero, three customer-language entries
  e0cff05 2026-06-19 09:10 SEO/AEO: real booking link in HTML, Service schema, title/desc, noindex form
  61b4534 2026-06-18 14:23 Security: self-host fonts + add Content-Security-Policy
  baf7df6 2026-06-18 13:51 Om Pierre: rewrite bio to match the repositioned site
Stash:   tom
```

## 2026-09-30 17:03 – session (Claude i VS Code)
- Gjort: utvecklingsloggen uppsatt: docs/logg/UTVECKLINGSLOGG.md, scripts/logg-status.sh, spårade hookar i .githooks (post-commit loggar varje commit, pre-commit stoppar radering av loggen), .gitattributes (LF + merge=union) och CLAUDE.md med avsnittet "Sessionslogg (obligatoriskt)". Testcommit 381f712 verifierad: commit-raden hamnade i loggen; ögonblicksbilden ovan kommer från samma kommando som Claude Code-hooken kör.
- Läget i dag: sajten är live på fixusconsulting.se; senaste innehållsändring 2026-09-09 (profil + katalog, tre ingångar i kundens språk), allt pushat, inget låg ocommittat före denna session.
- Beslut: loggen gäller FixusConsulting (Hazardlink har en egen, uppsatt av en parallell session i dag). Repot är publikt och GitHub Pages serverar hela roten, så loggen är läsbar på fixusconsulting.se/docs/logg/ – därför aldrig känsligt innehåll här.
- Öppet / nästa steg: Claude Code-hooken (SessionEnd + Stop) i .claude/settings.json väntar på Pierres godkännande av JSON:en; Slack-vidarebefordran bara om Pierre säger ja; sedan merge till main + push. Sajten: BOOKING_URL (kalenderbokning) och CAA-post är fortsatt valfria.
- Git: branch chore/utvecklingslogg, 1 ändrad fil ej committad (loggen), 1 commit ej pushad (upstream saknas), main = origin/main.

## 2026-09-30 17:11 – session (Claude i VS Code)
- Gjort: Claude Code-hooken sparad i .claude/settings.json (SessionEnd + Stop, JSON godkänd av Pierre). Slack-vidarebefordran byggd: scripts/logg-slack.sh (läser FIXUS_LOG_WEBHOOK ur miljön eller .env.local, 5 s timeout, ett fel stoppar aldrig hooken, adressen skrivs aldrig ut), anropad från post-commit, --snapshot och nya scripts/logg-post.sh. Testad mot lokal mottagare: giltig JSON, citat/backslash/tabb/åäö rätt, tyst utan webhook. .gitignore: .env, .env.local.
- Beslut (Pierre): SessionEnd + Stop; Slack ja via FIXUS_LOG_WEBHOOK; merge till main + push trots att loggen blir publikt läsbar på fixusconsulting.se/docs/logg/.
- Öppet / nästa steg: Pierre lägger webhook-adressen i .env.local (aldrig i git). Claude Code-hooken verifieras i nästa session (hookar läses in vid sessionsstart).
- Git: branch chore/utvecklingslogg, 8 ändrade filer ej committade (committas nu, mergas till main och pushas direkt efter), 1 commit ej pushad.
- [commit] f72c059 chore/utvecklingslogg Claude Code-hook (SessionEnd + Stop) för automatisk ögonblicksbild, Slack-vidarebefordran via FIXUS_LOG_WEBHOOK och logg-post.sh för sessionsposter

## 2026-09-30 17:11 – automatisk ögonblicksbild

```
Tid:     2026-09-30 17:11
Branch:  main
Ändrat:  1 filer ej committade
   M docs/logg/UTVECKLINGSLOGG.md
Pushat:  allt (inget före origin/main)
Senaste 5 commits:
  f72c059 2026-09-30 17:11 Claude Code-hook (SessionEnd + Stop) för automatisk ögonblicksbild, Slack-vidarebefordran via FIXUS_LOG_WEBHOOK och logg-post.sh för sessionsposter
  381f712 2026-09-30 17:01 Utvecklingslogg för assistenten och ledningsgruppen: loggfil, statusskript, spårade git-hookar och CLAUDE.md-avsnitt
  bccfca1 2026-09-09 22:24 Reposition site as profile + catalogue: person-first hero, three customer-language entries
  e0cff05 2026-06-19 09:10 SEO/AEO: real booking link in HTML, Service schema, title/desc, noindex form
  61b4534 2026-06-18 14:23 Security: self-host fonts + add Content-Security-Policy
Stash:   tom
```

## 2026-12-29 10:15 – session (Claude i VS Code)
- Gjort: startsidan omgjord (ny första skärm, "Vem jag är", "Så tänker jag", belägg, tre situationer, tre frågor). Formulärets val och sitemap uppdaterade.
- Beslut (Pierre 29/12): nytt innehåll på startsidan godkänt.
- Öppet / nästa steg: Pierre kör commit och push till main, sedan kontrolleras fixusconsulting.se.
- Git: main, ocommittat (index.html, fixus.css, uppdragsbeskrivning.html, sitemap.xml, loggen).

## 2026-12-29 11:22 – session (Claude i VS Code)
- Gjort: startsidan och formuläret testade lokalt i 1440 och 390 px (länkar, meny, formulär, bilder, konsol) utan fel.
- Beslut (Pierre 29/12): publicera.
- Öppet / nästa steg: kontrollera fixusconsulting.se när GitHub Pages har byggt klart.
- Git: main, 5 ändrade filer, committas som "Ny startsida" och pushas direkt efter denna post.
- [commit] 7867b2f main Ny startsida

## 2026-12-29 11:24 – automatisk ögonblicksbild

```
Tid:     2026-12-29 11:24
Branch:  main
Ändrat:  1 filer ej committade
   M docs/logg/UTVECKLINGSLOGG.md
Pushat:  allt (inget före origin/main)
Senaste 5 commits:
  7867b2f 2026-12-29 11:22 Ny startsida
  f72c059 2026-09-30 17:11 Claude Code-hook (SessionEnd + Stop) för automatisk ögonblicksbild, Slack-vidarebefordran via FIXUS_LOG_WEBHOOK och logg-post.sh för sessionsposter
  381f712 2026-09-30 17:01 Utvecklingslogg för assistenten och ledningsgruppen: loggfil, statusskript, spårade git-hookar och CLAUDE.md-avsnitt
  bccfca1 2026-09-09 22:24 Reposition site as profile + catalogue: person-first hero, three customer-language entries
  e0cff05 2026-06-19 09:10 SEO/AEO: real booking link in HTML, Service schema, title/desc, noindex form
Stash:   tom
```

## 2026-12-29 11:24 – session (Claude i VS Code)
- Gjort: mindre textjustering på startsidan (index.html) i två avsnitt och i strukturerad data.
- Beslut: inga nya.
- Öppet / nästa steg: Pierre godkänner texten, sedan commit och push.
- Git: main, index.html och loggen ändrade, ej committade. Inget opushat.

## 2026-12-29 11:25 – automatisk ögonblicksbild

```
Tid:     2026-12-29 11:25
Branch:  main
Ändrat:  2 filer ej committade
   M docs/logg/UTVECKLINGSLOGG.md
   M index.html
Pushat:  allt (inget före origin/main)
Senaste 5 commits:
  7867b2f 2026-12-29 11:22 Ny startsida
  f72c059 2026-09-30 17:11 Claude Code-hook (SessionEnd + Stop) för automatisk ögonblicksbild, Slack-vidarebefordran via FIXUS_LOG_WEBHOOK och logg-post.sh för sessionsposter
  381f712 2026-09-30 17:01 Utvecklingslogg för assistenten och ledningsgruppen: loggfil, statusskript, spårade git-hookar och CLAUDE.md-avsnitt
  bccfca1 2026-09-09 22:24 Reposition site as profile + catalogue: person-first hero, three customer-language entries
  e0cff05 2026-06-19 09:10 SEO/AEO: real booking link in HTML, Service schema, title/desc, noindex form
Stash:   tom
```

## 2026-12-29 10:47 – session (Claude i VS Code)
- Gjort: bytte ut en punkt i avsnittet sa-tanker-jag i index.html.
- Beslut: inga nya.
- Öppet / nästa steg: commit och push från VS Code, sedan kontroll av livesidan.
- Git: main, index.html och loggen ändrade, ej committade.
- [commit] bc0fff0 main Startsidan: textjustering

## 2026-12-29 11:48 – automatisk ögonblicksbild

```
Tid:     2026-12-29 11:48
Branch:  main
Ändrat:  1 filer ej committade
   M docs/logg/UTVECKLINGSLOGG.md
Pushat:  allt (inget före origin/main)
Senaste 5 commits:
  bc0fff0 2026-12-29 11:47 Startsidan: textjustering
  7867b2f 2026-12-29 11:22 Ny startsida
  f72c059 2026-09-30 17:11 Claude Code-hook (SessionEnd + Stop) för automatisk ögonblicksbild, Slack-vidarebefordran via FIXUS_LOG_WEBHOOK och logg-post.sh för sessionsposter
  381f712 2026-09-30 17:01 Utvecklingslogg för assistenten och ledningsgruppen: loggfil, statusskript, spårade git-hookar och CLAUDE.md-avsnitt
  bccfca1 2026-09-09 22:24 Reposition site as profile + catalogue: person-first hero, three customer-language entries
Stash:   tom
```

## 2026-12-29 11:50 – session (Claude i VS Code)
- Gjort: en rubrik på startsidan (index.html) justerad och kontrollerad lokalt i 1440 och 390 px, utan konsolfel.
- Beslut (Pierre 29/12): publicera.
- Öppet / nästa steg: inget från denna ändring.
- Git: main, index.html och loggen ändrade, committas och pushas direkt efter denna post.
- [commit] acb44de main Startsidan: rubrikjustering

## 2026-12-29 11:51 – automatisk ögonblicksbild

```
Tid:     2026-12-29 11:51
Branch:  main
Ändrat:  1 filer ej committade
   M docs/logg/UTVECKLINGSLOGG.md
Pushat:  allt (inget före origin/main)
Senaste 5 commits:
  acb44de 2026-12-29 11:50 Startsidan: rubrikjustering
  bc0fff0 2026-12-29 11:47 Startsidan: textjustering
  7867b2f 2026-12-29 11:22 Ny startsida
  f72c059 2026-09-30 17:11 Claude Code-hook (SessionEnd + Stop) för automatisk ögonblicksbild, Slack-vidarebefordran via FIXUS_LOG_WEBHOOK och logg-post.sh för sessionsposter
  381f712 2026-09-30 17:01 Utvecklingslogg för assistenten och ledningsgruppen: loggfil, statusskript, spårade git-hookar och CLAUDE.md-avsnitt
Stash:   tom
```

## 2026-12-29 12:05 – session (Claude i VS Code)
- Gjort: inget ändrat på sidan.
- Beslut (Pierre 29/12): avsnittet sa-tanker-jag i index.html behålls som det är publicerat.
- Öppet / nästa steg: inget.
- Git: main, allt pushat. Bara loggen ändrad, följer med i nästa commit.

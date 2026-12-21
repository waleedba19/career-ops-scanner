# Source probe — 2026-12-21 11:01 UTC

_Ran from: github-actions · 149 candidates · concurrency 6 · timeout 15s_

| status | count | meaning |
|---|---:|---|
| ok | 41 | responded with parseable jobs → **can be added** |
| empty | 22 | 200 but nothing parsed → wrong parser or no jobs right now |
| blocked | 14 | 403/429/999/captcha → do not scrape from this IP; use an aggregator or ATS route |
| not_found | 60 | 404/410 → slug or endpoint is wrong |
| needs_key | 7 | add the secret and re-run |
| error | 5 | DNS/TLS/timeout |

## Answer: **34 new sources responded with jobs** (+7 baseline references)

## baseline  <sub>ok 7 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `baseline:arbeitnow` | 300 | 200 | 134 | Founding Account Executive (DACH); Ärztin / Arzt in Weiterbildung für Allgemeinm; Verkaufsberater:in im Aussendienst – Krantech |
| ✅ ok | `baseline:wwr` | 100 | 200 | 85 | garden3d: Motion Designer; Code4AI: Python Coding AI Trainer; Grouse Software Labs Inc: Part Time: Growth & |
| ✅ ok | `baseline:remoteok` | 99 | 200 | 409 | Nexthink Experience Delivery Lead; Procurement Excellence and AI Lead; Sr. Manager, Transformation |
| ✅ ok | `baseline:himalayas` | 20 | 200 | 101 | Commercial Marketing Specialist - Americas AV; Talent Specialist; Senior Observability Architect \| Netherlands  |
| ✅ ok | `baseline:freelancer-rss` | 20 | 200 | 80 | Natural Full-Property Landscape Design; Classic Oil-Painting Family Portrait; BDM - ERP &amp; Software Development Projects |
| ✅ ok | `baseline:jobicy` | 14 | 200 | 258 | Account Director; Conceptual Copywriter; Senior Engineering Manager |
| ✅ ok | `baseline:remotive` | 13 | 200 | 79 | Senior React Full-stack Developer; Relentlessly Curious Payments Operations Spec; Tech Lead Full-Stack Rails Engineer |

## precision-queries  <sub>ok 7 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `precision:wwr-all-other` | 395 | 200 | 37 | Code4AI: Python Coding AI Trainer; Oasis Marketing Solutions: Healthcare Sales S; Acera: DeFi Trader |
| ✅ ok | `precision:workingnomads-api` | 38 | 200 | 235 | Relentlessly Curious Payments Operations Spec; Protocol Review Specialist; Appointment Setting Representative |
| ✅ ok | `precision:jobicy-translation` | 36 | 200 | 255 | Alpheratz Project - Valencia (Spain) Translat; Alpheratz Project - Polish (Poland) Translati; Alpheratz Project - Galician (Spain) Translat |
| ✅ ok | `precision:remoteok-writing` | 24 | 200 | 366 | Senior Recruiter; Firearms and Ammunition Specialist; Head of Marketing & Communications |
| ✅ ok | `precision:remotive-translator` | 13 | 200 | 15 | Senior React Full-stack Developer; Relentlessly Curious Payments Operations Spec; Tech Lead Full-Stack Rails Engineer |
| ✅ ok | `precision:remotive-teacher` | 13 | 200 | 27 | Senior React Full-stack Developer; Relentlessly Curious Payments Operations Spec; Tech Lead Full-Stack Rails Engineer |
| ✅ ok | `precision:remotive-writer` | 13 | 200 | 138 | Senior React Full-stack Developer; Relentlessly Curious Payments Operations Spec; Tech Lead Full-Stack Rails Engineer |

## aggregator-keyed  <sub>ok 0 · empty 0 · blocked 0 · not_found 1 · needs_key 7 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| 🔑 needs_key | `jsearch:arabic-translator` | 0 |  |  | missing secret(s): RAPIDAPI_KEY |
| 🔑 needs_key | `adzuna:gb` | 0 |  |  | missing secret(s): ADZUNA_APP_ID, ADZUNA_APP_KEY |
| 🔑 needs_key | `adzuna:us` | 0 |  |  | missing secret(s): ADZUNA_APP_ID, ADZUNA_APP_KEY |
| 🔑 needs_key | `jooble:arabic-translator` | 0 |  |  | missing secret(s): JOOBLE_API_KEY |
| 🔑 needs_key | `careerjet:arabic-translator` | 0 |  |  | missing secret(s): CAREERJET_AFFID |
| 🔑 needs_key | `reliefweb:arabic` | 0 |  |  | missing secret(s): RELIEFWEB_APPNAME |
| 🔑 needs_key | `reed:arabic-translator` | 0 |  |  | missing secret(s): REED_API_KEY_B64 |
| ❓ not_found | `themuse:writing-editing` | 0 | 404 | 116 | HTTP 404 |

## linkedin  <sub>ok 1 · empty 0 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `linkedin:guest-arabic-translator` | 10 | 200 | 253 | Penerjemah Mandarin; Trilingual Translator &amp; Interpreter Speci; Brazilian Portuguese Translator |
| ⛔ blocked | `linkedin:guest-arabic-linguist` | 0 | 429 | 60 | HTTP 429 |
| ⛔ blocked | `linkedin:guest-proofreader` | 0 | 429 | 97 | HTTP 429 |

## freelance  <sub>ok 4 · empty 0 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `freelancer:api-arabic` | 20 | 200 | 122 | Polish Hebrew-English Educational Book; Vietnamese to English Translator Required -- ; English Spanish Marketing Translation |
| ✅ ok | `freelancer:api-proofreading` | 20 | 200 | 111 | Scandinavian Brand Design & 3D Content; Clean YouTube Video Editing; Host Live TikTok Remote Indonesia |
| ✅ ok | `workana:writing-translation` | 2 | 200 | 265 | Freelance Jobs; Writing &amp; Translation |
| ✅ ok | `pph:search-arabic` | 1 | 200 | 349 | Post Project |
| ⛔ blocked | `guru:arabic-translation` | 0 | 403 | 63 | HTTP 403 |
| ⛔ blocked | `truelancer:arabic` | 0 | 429 | 99 | HTTP 429 |

## ats-language-ai  <sub>ok 5 · empty 6 · blocked 0 · not_found 11 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `greenhouse:agency` | 817 | 200 | 404 | 3D Modeling & Python Specialist - Freelance A; Accounting Specialist - Freelance AI Trainer ; Actuarial Science Specialist - Freelance AI T |
| ✅ ok | `html:dataannotation` | 153 | 200 | 145 | Software EngineerCodingUp to $150+ / hr312 hi; GeneralistGeneralUp to $50 / hr452 hired rece; Data ScientistData &amp; MLUp to $150+ / hr92 |
| ✅ ok | `ashby:mercor` | 95 | 200 | 32 | Security Engineer; Strategic Project Lead; Strategic Projects Lead, Deeptune |
| ✅ ok | `greenhouse:turing` | 27 | 200 | 69 | AI Engagement Lead; AI Engagement Lead (Enterprise AI Daniel); Associate Research Partner, Frontier AI |
| ✅ ok | `greenhouse:labelbox` | 14 | 200 | 97 | Cyber Security Intern (contract) ; Director of Marketing; Forward Deployed Engineer, Enterprise Account |
| ⚪ empty | `ashby:deel` | 0 | 200 | 33 | 28 bytes, application/json |
| ⚪ empty | `workable:prolific` | 0 | 200 | 120 | 46 bytes, application/json |
| ⚪ empty | `workable:superannotate` | 0 | 200 | 104 | 53 bytes, application/json |
| ⚪ empty | `workable:toloka` | 0 | 200 | 79 | 46 bytes, application/json |
| ⚪ empty | `smartrecruiters:TELUSInternational` | 0 | 200 | 221 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:Welocalize` | 0 | 200 | 182 | 52 bytes, application/json |
| ❓ not_found | `greenhouse:joinhandshake` | 0 | 404 | 52 | HTTP 404 |
| ❓ not_found | `greenhouse:surgeai` | 0 | 404 | 54 | HTTP 404 |
| ❓ not_found | `ashby:surgeai` | 0 | 404 | 63 | HTTP 404 |
| ❓ not_found | `greenhouse:mercor` | 0 | 404 | 41 | HTTP 404 |
| ❓ not_found | `ashby:micro1` | 0 | 404 | 12 | HTTP 404 |
| ❓ not_found | `ashby:pareto` | 0 | 404 | 35 | HTTP 404 |
| ❓ not_found | `greenhouse:superannotate` | 0 | 404 | 46 | HTTP 404 |
| ❓ not_found | `greenhouse:clickworker` | 0 | 404 | 74 | HTTP 404 |
| ❓ not_found | `lever:welocalize` | 0 | 404 | 409 | HTTP 404 |
| ❓ not_found | `greenhouse:welocalize` | 0 | 404 | 72 | HTTP 404 |
| ❓ not_found | `greenhouse:centific` | 0 | 404 | 47 | HTTP 404 |

## ats-lsp  <sub>ok 4 · empty 5 · blocked 0 · not_found 15 · needs_key 0 · error 2</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `smartrecruiters:KeywordsStudios` | 31 | 200 | 274 | Art Director ; Account Manager - Japan ; Audio Director |
| ✅ ok | `smartrecruiters:TransPerfect` | 18 | 200 | 206 | Account Manager - Client Services; Spanish Quality Manager & Tester; Project Coordinator |
| ✅ ok | `html:tarjama-careers` | 5 | 200 | 331 | 07
Careers; Open on LinkedIn; View all open positions |
| ✅ ok | `html:torjoman-careers` | 2 | 200 | 521 | العربية; Careers |
| ⚪ empty | `smartrecruiters:Acolad` | 0 | 200 | 157 | 52 bytes, application/json |
| ⚪ empty | `html:transperfect-careers` | 0 | 200 | 177 | 5576 bytes, text/html |
| ⚪ empty | `smartrecruiters:Lionbridge` | 0 | 200 | 168 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:RWS` | 0 | 200 | 158 | 52 bytes, application/json |
| ⚪ empty | `html:saudisoft-careers` | 0 | 200 | 2649 | 133428 bytes, text/html |
| ❓ not_found | `lever:unbabel` | 0 | 404 | 346 | HTTP 404 |
| ❓ not_found | `greenhouse:unbabel` | 0 | 404 | 44 | HTTP 404 |
| ❓ not_found | `lever:lilt` | 0 | 404 | 256 | HTTP 404 |
| ❓ not_found | `ashby:lilt` | 0 | 404 | 93 | HTTP 404 |
| ❓ not_found | `greenhouse:phrase` | 0 | 404 | 40 | HTTP 404 |
| ❓ not_found | `greenhouse:crowdin` | 0 | 404 | 44 | HTTP 404 |
| ❓ not_found | `lever:crowdin` | 0 | 404 | 1697 | HTTP 404 |
| ❓ not_found | `greenhouse:keywordsstudios` | 0 | 404 | 44 | HTTP 404 |
| ❓ not_found | `greenhouse:acclaro` | 0 | 404 | 60 | HTTP 404 |
| ❓ not_found | `workable:argosmultilingual` | 0 | 404 | 42 | HTTP 404 |
| ❓ not_found | `workable:alconost` | 0 | 404 | 48 | HTTP 404 |
| ❓ not_found | `workable:straker` | 0 | 404 | 70 | HTTP 404 |
| ❓ not_found | `workable:getblend` | 0 | 404 | 84 | HTTP 404 |
| ❓ not_found | `greenhouse:languageline` | 0 | 404 | 42 | HTTP 404 |
| ❓ not_found | `greenhouse:propio` | 0 | 404 | 73 | HTTP 404 |
| 💥 error | `html:lionbridge-careers` | 0 |  | 129 | ClientResponseError: 400, message='Got more than 8190 bytes when reading: b"default-src \'self\' \'unsafe-inlin |
| 💥 error | `html:futuregroup-careers` | 0 |  | 448 | ServerDisconnectedError: Server disconnected |

## ats-edtech  <sub>ok 0 · empty 1 · blocked 0 · not_found 18 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ⚪ empty | `html:nagwa-careers` | 0 | 200 | 439 | 169512 bytes, text/html |
| ❓ not_found | `greenhouse:preply` | 0 | 404 | 51 | HTTP 404 |
| ❓ not_found | `lever:preply` | 0 | 404 | 64 | HTTP 404 |
| ❓ not_found | `greenhouse:babbel` | 0 | 404 | 47 | HTTP 404 |
| ❓ not_found | `teamtailor:babbel` | 0 | 404 | 424 | HTTP 404 |
| ❓ not_found | `greenhouse:busuu` | 0 | 404 | 54 | HTTP 404 |
| ❓ not_found | `recruitee:lingoda` | 0 | 404 | 530 | HTTP 404 |
| ❓ not_found | `teamtailor:lingoda` | 0 | 404 | 364 | HTTP 404 |
| ❓ not_found | `personio:lingoda` | 0 | 404 | 103 | HTTP 404 |
| ❓ not_found | `greenhouse:cambly` | 0 | 404 | 57 | HTTP 404 |
| ❓ not_found | `lever:cambly` | 0 | 404 | 64 | HTTP 404 |
| ❓ not_found | `recruitee:novakid` | 0 | 404 | 477 | HTTP 404 |
| ❓ not_found | `workable:novakid` | 0 | 404 | 40 | HTTP 404 |
| ❓ not_found | `greenhouse:openenglish` | 0 | 404 | 42 | HTTP 404 |
| ❓ not_found | `greenhouse:engoo` | 0 | 404 | 51 | HTTP 404 |
| ❓ not_found | `workable:abwaab` | 0 | 404 | 83 | HTTP 404 |
| ❓ not_found | `lever:noonacademy` | 0 | 404 | 67 | HTTP 404 |
| ❓ not_found | `html:edraak-careers` | 0 | 404 | 572 | HTTP 404 |
| ❓ not_found | `html:almentor-careers` | 0 | 404 | 1774 | HTTP 404 |

## ats-mena  <sub>ok 1 · empty 0 · blocked 0 · not_found 4 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `workable:tamatem` | 6 | 200 | 312 | Community & Support Intern - UAE Nationals; Freelance Marketing Artist: Video Editor, Mot; Freelance Marketing Artist: Video Editor, Mot |
| ❓ not_found | `lever:anghami` | 0 | 404 | 65 | HTTP 404 |
| ❓ not_found | `recruitee:tamatem` | 0 | 404 | 221 | HTTP 404 |
| ❓ not_found | `html:mawdoo3-careers` | 0 | 404 | 226 | HTTP 404 |
| ❓ not_found | `workable:sarwa` | 0 | 404 | 47 | HTTP 404 |

## remote-boards  <sub>ok 4 · empty 1 · blocked 2 · not_found 0 · needs_key 0 · error 2</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `json:remote1stjobs` | 18827 | 200 | 1756 | Sr. Product Manager, Mobile App; Senior Marketing Designer; Customer Care System |
| ✅ ok | `html:remowork-arabic` | 581 | 200 | 387 | Jobs; Job Tracker; Browse Job Categories |
| ✅ ok | `rss:remotejobleads` | 16 | 200 | 379 | Architectural &#038; Interior Visualization S; Architectural &#038; Interior Visualization S; Piping &#038; Instrumentation Diagram (P&#038 |
| ✅ ok | `html:dailyremote` | 2 | 200 | 110 | Search jobs by job title; Job application tracker |
| ⚪ empty | `html:dynamitejobs` | 0 | 200 | 281 | 214005 bytes, text/html |
| ⛔ blocked | `html:jobgether` | 0 | 403 | 55 | HTTP 403 + challenge page |
| ⛔ blocked | `html:europeremotely` | 0 | 403 | 488 | HTTP 403 |
| 💥 error | `rss:euremotejobs` | 0 | 520 | 444 | HTTP 520 |
| 💥 error | `html:remote-co` | 0 |  | 15811 | timeout >15s |

## translation-boards  <sub>ok 1 · empty 2 · blocked 1 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:translationdirectory` | 2 | 200 | 1929 | Need More Linguistic Jobs?; Do you work for these translation agencies?  |
| ⚪ empty | `html:translatorscafe` | 0 | 200 | 290 | 0 bytes, text/html |
| ⚪ empty | `html:gotranscript` | 0 | 200 | 170 | 394680 bytes, text/html |
| ⛔ blocked | `html:proz-translation-jobs` | 0 | 403 | 62 | HTTP 403 + challenge page |

## un-ngo  <sub>ok 4 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:untalent-arabic` | 179 | 200 | 1097 | Openings; Search; UNDP - United Nations Development Programme |
| ✅ ok | `html:impactpool-arabic` | 16 | 200 | 787 | TRANSLATOR, ARABIC


UNSMIL - United Nations ; Job is closed:
Head of Arabic Language Depart; Interpreter (Arabic)


IOM - International Or |
| ✅ ok | `html:idealist-arabic` | 4 | 200 | 162 | Find a Job; Jobs; Find a Job |
| ✅ ok | `html:unjobs-translation` | 1 | 200 | 869 | Roster - Conference Interpreter, Geneva, Swit |

## mena-boards  <sub>ok 1 · empty 1 · blocked 4 · not_found 1 · needs_key 0 · error 1</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:akhtaboot-translator` | 4 | 200 | 1562 | Jobs in Jordan (59); Jobs in Saudi Arabia (7); Jobs in UAE (5) |
| ⚪ empty | `html:mostaql-writing-translation` | 0 | 202 | 355 | 2387 bytes, text/html |
| ⛔ blocked | `html:bayt-translator` | 0 | 403 | 82 | HTTP 403 + challenge page |
| ⛔ blocked | `html:wuzzuf-translator` | 0 | 403 | 56 | HTTP 403 + challenge page |
| ⛔ blocked | `html:gulftalent-translator` | 0 | 403 | 71 | HTTP 403 + challenge page |
| ⛔ blocked | `html:tanqeeb-translator` | 0 | 403 | 326 | HTTP 403 |
| ❓ not_found | `html:ureed-translation` | 0 | 404 | 921 | HTTP 404 |
| 💥 error | `html:naukrigulf-translator` | 0 |  | 15998 | timeout >15s |

## academic-editing-watchers  <sub>ok 2 · empty 0 · blocked 0 · not_found 1 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `watch:cactus` | 18 | 200 | 1856 | Employer Brand Promise; Life at CACTUS; Open Positions |
| ✅ ok | `watch:scribbr` | 7 | 200 | 61 | Jobs; Jobs; Jobs |
| ❓ not_found | `watch:scribendi` | 0 | 404 | 389 | HTTP 404 |

## ats-new  <sub>ok 0 · empty 6 · blocked 3 · not_found 9 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ⚪ empty | `bamboohr:nagwa` | 0 | 200 | 219 | 695926 bytes, text/html |
| ⚪ empty | `bamboohr:abwaab` | 0 | 200 | 157 | 695926 bytes, text/html |
| ⚪ empty | `bamboohr:noonacademy` | 0 | 200 | 174 | 695926 bytes, text/html |
| ⚪ empty | `jobvite:telus` | 0 | 200 | 558 | 61587 bytes, text/html |
| ⚪ empty | `jobvite:concentrix` | 0 | 200 | 515 | 61587 bytes, text/html |
| ⚪ empty | `jobvite:teleperformance` | 0 | 200 | 320 | 61587 bytes, text/html |
| ⛔ blocked | `rippling:deel` | 0 | 403 | 53 | HTTP 403 + challenge page |
| ⛔ blocked | `rippling:remote` | 0 | 403 | 37 | HTTP 403 + challenge page |
| ⛔ blocked | `rippling:oyster` | 0 | 403 | 27 | HTTP 403 + challenge page |
| ❓ not_found | `breezy:tarjama` | 0 | 404 | 421 | HTTP 404 |
| ❓ not_found | `breezy:saudisoft` | 0 | 404 | 341 | HTTP 404 |
| ❓ not_found | `breezy:careem` | 0 | 404 | 383 | HTTP 404 |
| ❓ not_found | `pinpoint:edraak` | 0 | 404 | 369 | HTTP 404 |
| ❓ not_found | `pinpoint:almentor` | 0 | 404 | 363 | HTTP 404 |
| ❓ not_found | `pinpoint:baims` | 0 | 404 | 428 | HTTP 404 |
| ❓ not_found | `personio:appen` | 0 | 404 | 391 | HTTP 404 |
| ❓ not_found | `personio:centific` | 0 | 404 | 471 | HTTP 404 |
| ❓ not_found | `personio:surgeai` | 0 | 404 | 417 | HTTP 404 |

## Ready-to-paste config (only boards that answered with jobs)

```python
# GREENHOUSE_COMPANIES additions — 3 boards
    ("Invisible Technologies", "agency"),   # 817 jobs
    ("Labelbox / Alignerr", "labelbox"),   # 14 jobs
    ("Turing", "turing"),   # 27 jobs
```

```python
# ASHBY_COMPANIES additions — 1 boards
    ("Mercor", "mercor"),   # 95 jobs
```

```python
# WORKABLE_COMPANIES additions — 1 boards
    ("Tamatem Games", "tamatem"),   # 6 jobs
```

```python
# SMARTRECRUITERS_COMPANIES additions — 2 boards
    ("Keywords Studios", "KeywordsStudios"),   # 31 jobs
    ("TransPerfect", "TransPerfect"),   # 18 jobs
```

```json
// source_registry.json additions
{"url": "https://weworkremotely.com/categories/all-other-remote-jobs.rss", "source_name": "wwr-all-other", "type": "rss"},
{"url": "https://www.workingnomads.com/api/exposed_jobs/", "source_name": "workingnomads-api", "type": "json"},
{"url": "https://www.remotejobleads.com/feed/", "source_name": "remotejobleads", "type": "rss"},
{"url": "https://www.remote1stjobs.com/jobs.json", "source_name": "remote1stjobs", "type": "json"},
```

## Secrets to add for the keyed aggregators

Settings → Secrets and variables → Actions → New repository secret: `ADZUNA_APP_ID`, `ADZUNA_APP_KEY`, `CAREERJET_AFFID`, `JOOBLE_API_KEY`, `RAPIDAPI_KEY`, `REED_API_KEY_B64`, `RELIEFWEB_APPNAME`

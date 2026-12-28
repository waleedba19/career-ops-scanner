# Source probe — 2026-12-28 12:09 UTC

_Ran from: github-actions · 149 candidates · concurrency 6 · timeout 15s_

| status | count | meaning |
|---|---:|---|
| ok | 42 | responded with parseable jobs → **can be added** |
| empty | 20 | 200 but nothing parsed → wrong parser or no jobs right now |
| blocked | 14 | 403/429/999/captcha → do not scrape from this IP; use an aggregator or ATS route |
| not_found | 61 | 404/410 → slug or endpoint is wrong |
| needs_key | 7 | add the secret and re-run |
| error | 5 | DNS/TLS/timeout |

## Answer: **35 new sources responded with jobs** (+7 baseline references)

## baseline  <sub>ok 7 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `baseline:arbeitnow` | 300 | 200 | 149 | AI Engineer (m/w/d); Software Engineer Python (Mid/Senior) (m/f/d); Sachbearbeiter Wertpapierbereich (m/w/d) |
| ✅ ok | `baseline:remoteok` | 100 | 200 | 442 | Content Orchestrator; Director, Federal PPS & Partner Delivery (Rem; Professional Services Associate Project Manag |
| ✅ ok | `baseline:wwr` | 100 | 200 | 125 | Lemon.io: Senior React Full-stack Developer; NetworkTigers, Inc.: Senior PHP Developer, AI; Code4AI: Python Coding AI Trainer |
| ✅ ok | `baseline:himalayas` | 20 | 200 | 85 | Assistant Manager; テクニカルアーティスト; Talent Acquisition Specialist |
| ✅ ok | `baseline:freelancer-rss` | 20 | 200 | 147 | Document Sourcing- Burmese/Myanmar (AI Traini; Document Sourcing- Amharic (AI Training Proje; Create Engaging Ad Banners |
| ✅ ok | `baseline:remotive` | 10 | 200 | 66 | Relentlessly Curious Payments Operations Spec; Tech Lead Full-Stack Rails Engineer; Remote Office Assistant |
| ✅ ok | `baseline:jobicy` | 10 | 200 | 235 | Cloud Engineering Manager; Alliances Field Engineer; Business Development Representative |

## precision-queries  <sub>ok 7 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `precision:wwr-all-other` | 309 | 200 | 885 | Code4AI: Python Coding AI Trainer; Oasis Marketing Solutions: Healthcare Sales S; Contra: Copy Writer |
| ✅ ok | `precision:workingnomads-api` | 34 | 200 | 319 | Senior Data Engineer; Relentlessly Curious Payments Operations Spec; Protocol Review Specialist |
| ✅ ok | `precision:jobicy-translation` | 25 | 200 | 262 | Medical Writing Fellow – Value-Based Care; Sr. Marketing Designer; Clinical Research Associate |
| ✅ ok | `precision:remoteok-writing` | 24 | 200 | 570 | Content Orchestrator; Information Technology Services Support Speci; Senior Recruiter |
| ✅ ok | `precision:remotive-translator` | 10 | 200 | 22 | Relentlessly Curious Payments Operations Spec; Tech Lead Full-Stack Rails Engineer; Remote Office Assistant |
| ✅ ok | `precision:remotive-teacher` | 10 | 200 | 34 | Relentlessly Curious Payments Operations Spec; Tech Lead Full-Stack Rails Engineer; Remote Office Assistant |
| ✅ ok | `precision:remotive-writer` | 10 | 200 | 44 | Relentlessly Curious Payments Operations Spec; Tech Lead Full-Stack Rails Engineer; Remote Office Assistant |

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
| ❓ not_found | `themuse:writing-editing` | 0 | 404 | 193 | HTTP 404 |

## linkedin  <sub>ok 3 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `linkedin:guest-arabic-translator` | 10 | 200 | 475 | TRANSLATER MANDARIN; Arabic Operational Language Analyst; Translator Mandarin |
| ✅ ok | `linkedin:guest-arabic-linguist` | 10 | 200 | 406 | Arabic Operational Language Analyst; Trilingual Support Advisor (Portuguese) - COL; Taal- en cultuurspecialist Russisch |
| ✅ ok | `linkedin:guest-proofreader` | 10 | 200 | 486 | Remote Proofreader; Global Business Learning Content Editor / Eng; QA Specialist (KR&gt;EN) |

## freelance  <sub>ok 4 · empty 0 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `freelancer:api-arabic` | 20 | 200 | 131 | Drive SaaS Paid Customer Growth; Japanese Business Document Translation; Build Multi-Tenant WhatsApp SaaS Platform |
| ✅ ok | `freelancer:api-proofreading` | 20 | 200 | 133 | Academic Science Introduction Proofreading; Medical Education Content Management; Grow B2B Leather Sales in united states |
| ✅ ok | `workana:writing-translation` | 2 | 200 | 314 | Freelance Jobs; Writing &amp; Translation |
| ✅ ok | `pph:search-arabic` | 1 | 200 | 319 | Post Project |
| ⛔ blocked | `guru:arabic-translation` | 0 | 403 | 133 | HTTP 403 |
| ⛔ blocked | `truelancer:arabic` | 0 | 429 | 156 | HTTP 429 |

## ats-language-ai  <sub>ok 5 · empty 5 · blocked 0 · not_found 12 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `greenhouse:agency` | 817 | 200 | 242 | 3D Modeling & Python Specialist - Freelance A; Accounting Specialist - Freelance AI Trainer ; Actuarial Science Specialist - Freelance AI T |
| ✅ ok | `html:dataannotation` | 157 | 200 | 134 | Software EngineerCodingUp to $150+ / hr312 hi; GeneralistGeneralUp to $50 / hr452 hired rece; Data ScientistData &amp; MLUp to $150+ / hr92 |
| ✅ ok | `ashby:mercor` | 97 | 200 | 54 | Security Engineer; Strategic Project Lead; Strategic Projects Lead, Deeptune |
| ✅ ok | `greenhouse:turing` | 31 | 200 | 58 | AI Engagement Lead; AI Engagement Lead (Enterprise AI Daniel); Associate Research Partner, Frontier AI |
| ✅ ok | `greenhouse:labelbox` | 14 | 200 | 98 | Cyber Security Intern (contract) ; Director of Marketing; Forward Deployed Engineer, Enterprise Account |
| ⚪ empty | `workable:prolific` | 0 | 200 | 105 | 46 bytes, application/json |
| ⚪ empty | `workable:superannotate` | 0 | 200 | 83 | 53 bytes, application/json |
| ⚪ empty | `workable:toloka` | 0 | 200 | 98 | 46 bytes, application/json |
| ⚪ empty | `smartrecruiters:TELUSInternational` | 0 | 200 | 587 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:Welocalize` | 0 | 200 | 2922 | 52 bytes, application/json |
| ❓ not_found | `greenhouse:joinhandshake` | 0 | 404 | 104 | HTTP 404 |
| ❓ not_found | `greenhouse:surgeai` | 0 | 404 | 49 | HTTP 404 |
| ❓ not_found | `ashby:surgeai` | 0 | 404 | 102 | HTTP 404 |
| ❓ not_found | `ashby:deel` | 0 | 404 | 92 | HTTP 404 |
| ❓ not_found | `greenhouse:mercor` | 0 | 404 | 53 | HTTP 404 |
| ❓ not_found | `ashby:micro1` | 0 | 404 | 65 | HTTP 404 |
| ❓ not_found | `ashby:pareto` | 0 | 404 | 80 | HTTP 404 |
| ❓ not_found | `greenhouse:superannotate` | 0 | 404 | 55 | HTTP 404 |
| ❓ not_found | `greenhouse:clickworker` | 0 | 404 | 54 | HTTP 404 |
| ❓ not_found | `lever:welocalize` | 0 | 404 | 233 | HTTP 404 |
| ❓ not_found | `greenhouse:welocalize` | 0 | 404 | 49 | HTTP 404 |
| ❓ not_found | `greenhouse:centific` | 0 | 404 | 71 | HTTP 404 |

## ats-lsp  <sub>ok 4 · empty 5 · blocked 0 · not_found 15 · needs_key 0 · error 2</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `smartrecruiters:KeywordsStudios` | 22 | 200 | 563 | Technical Artist; エフェクトアーティスト (VFX); 3D 背景アーティスト |
| ✅ ok | `smartrecruiters:TransPerfect` | 18 | 200 | 1570 | Account Manager - Client Services; Spanish Quality Manager & Tester; Project Coordinator |
| ✅ ok | `html:tarjama-careers` | 5 | 200 | 417 | 07
Careers; Open on LinkedIn; View all open positions |
| ✅ ok | `html:torjoman-careers` | 2 | 200 | 675 | العربية; Careers |
| ⚪ empty | `smartrecruiters:Acolad` | 0 | 200 | 342 | 52 bytes, application/json |
| ⚪ empty | `html:transperfect-careers` | 0 | 200 | 151 | 5576 bytes, text/html |
| ⚪ empty | `smartrecruiters:Lionbridge` | 0 | 200 | 1436 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:RWS` | 0 | 200 | 513 | 52 bytes, application/json |
| ⚪ empty | `html:saudisoft-careers` | 0 | 200 | 2476 | 133427 bytes, text/html |
| ❓ not_found | `lever:unbabel` | 0 | 404 | 931 | HTTP 404 |
| ❓ not_found | `greenhouse:unbabel` | 0 | 404 | 53 | HTTP 404 |
| ❓ not_found | `lever:lilt` | 0 | 404 | 3912 | HTTP 404 |
| ❓ not_found | `ashby:lilt` | 0 | 404 | 94 | HTTP 404 |
| ❓ not_found | `greenhouse:phrase` | 0 | 404 | 47 | HTTP 404 |
| ❓ not_found | `greenhouse:crowdin` | 0 | 404 | 47 | HTTP 404 |
| ❓ not_found | `lever:crowdin` | 0 | 404 | 317 | HTTP 404 |
| ❓ not_found | `greenhouse:keywordsstudios` | 0 | 404 | 50 | HTTP 404 |
| ❓ not_found | `greenhouse:acclaro` | 0 | 404 | 48 | HTTP 404 |
| ❓ not_found | `workable:argosmultilingual` | 0 | 404 | 62 | HTTP 404 |
| ❓ not_found | `workable:alconost` | 0 | 404 | 71 | HTTP 404 |
| ❓ not_found | `workable:straker` | 0 | 404 | 68 | HTTP 404 |
| ❓ not_found | `workable:getblend` | 0 | 404 | 66 | HTTP 404 |
| ❓ not_found | `greenhouse:languageline` | 0 | 404 | 65 | HTTP 404 |
| ❓ not_found | `greenhouse:propio` | 0 | 404 | 50 | HTTP 404 |
| 💥 error | `html:lionbridge-careers` | 0 |  | 247 | ClientResponseError: 400, message='Got more than 8190 bytes when reading: b"default-src \'self\' \'unsafe-inlin |
| 💥 error | `html:futuregroup-careers` | 0 |  | 423 | ServerDisconnectedError: Server disconnected |

## ats-edtech  <sub>ok 0 · empty 1 · blocked 0 · not_found 18 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ⚪ empty | `html:nagwa-careers` | 0 | 200 | 702 | 169511 bytes, text/html |
| ❓ not_found | `greenhouse:preply` | 0 | 404 | 55 | HTTP 404 |
| ❓ not_found | `lever:preply` | 0 | 404 | 69 | HTTP 404 |
| ❓ not_found | `greenhouse:babbel` | 0 | 404 | 51 | HTTP 404 |
| ❓ not_found | `teamtailor:babbel` | 0 | 404 | 431 | HTTP 404 |
| ❓ not_found | `greenhouse:busuu` | 0 | 404 | 54 | HTTP 404 |
| ❓ not_found | `recruitee:lingoda` | 0 | 404 | 210 | HTTP 404 |
| ❓ not_found | `teamtailor:lingoda` | 0 | 404 | 412 | HTTP 404 |
| ❓ not_found | `personio:lingoda` | 0 | 404 | 298 | HTTP 404 |
| ❓ not_found | `greenhouse:cambly` | 0 | 404 | 55 | HTTP 404 |
| ❓ not_found | `lever:cambly` | 0 | 404 | 4905 | HTTP 404 |
| ❓ not_found | `recruitee:novakid` | 0 | 404 | 256 | HTTP 404 |
| ❓ not_found | `workable:novakid` | 0 | 404 | 59 | HTTP 404 |
| ❓ not_found | `greenhouse:openenglish` | 0 | 404 | 52 | HTTP 404 |
| ❓ not_found | `greenhouse:engoo` | 0 | 404 | 50 | HTTP 404 |
| ❓ not_found | `workable:abwaab` | 0 | 404 | 65 | HTTP 404 |
| ❓ not_found | `lever:noonacademy` | 0 | 404 | 55 | HTTP 404 |
| ❓ not_found | `html:edraak-careers` | 0 | 404 | 344 | HTTP 404 |
| ❓ not_found | `html:almentor-careers` | 0 | 404 | 1807 | HTTP 404 |

## ats-mena  <sub>ok 1 · empty 0 · blocked 0 · not_found 4 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `workable:tamatem` | 6 | 200 | 70 | Community & Support Intern - UAE Nationals; Freelance Marketing Artist: Video Editor, Mot; Freelance Marketing Artist: Video Editor, Mot |
| ❓ not_found | `lever:anghami` | 0 | 404 | 15316 | HTTP 404 |
| ❓ not_found | `recruitee:tamatem` | 0 | 404 | 259 | HTTP 404 |
| ❓ not_found | `html:mawdoo3-careers` | 0 | 404 | 256 | HTTP 404 |
| ❓ not_found | `workable:sarwa` | 0 | 404 | 59 | HTTP 404 |

## remote-boards  <sub>ok 4 · empty 1 · blocked 2 · not_found 0 · needs_key 0 · error 2</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `json:remote1stjobs` | 17680 | 200 | 1381 | Freelance Editorial Distribution Specialist; Sr Software Engineer; Technical Recruiting Coordinator and Sourcer |
| ✅ ok | `html:remowork-arabic` | 561 | 200 | 1131 | Jobs; Job Tracker; Browse Job Categories |
| ✅ ok | `rss:remotejobleads` | 16 | 200 | 550 | EU Regulatory Reporting Specialist – AI Evalu; Insurance Underwriting &#038; Claims Expert –; Conduct &#038; Communications Surveillance An |
| ✅ ok | `html:dailyremote` | 2 | 200 | 167 | Search jobs by job title; Job application tracker |
| ⚪ empty | `html:dynamitejobs` | 0 | 200 | 1109 | 213859 bytes, text/html |
| ⛔ blocked | `html:jobgether` | 0 | 403 | 100 | HTTP 403 + challenge page |
| ⛔ blocked | `html:europeremotely` | 0 | 403 | 463 | HTTP 403 |
| 💥 error | `rss:euremotejobs` | 0 | 520 | 475 | HTTP 520 |
| 💥 error | `html:remote-co` | 0 |  | 15197 | timeout >15s |

## translation-boards  <sub>ok 1 · empty 1 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:translationdirectory` | 2 | 200 | 2074 | Need More Linguistic Jobs?; Do you work for these translation agencies?  |
| ⚪ empty | `html:gotranscript` | 0 | 200 | 305 | 394680 bytes, text/html |
| ⛔ blocked | `html:proz-translation-jobs` | 0 | 403 | 77 | HTTP 403 + challenge page |
| ⛔ blocked | `html:translatorscafe` | 0 | 403 | 248 | HTTP 403 |

## un-ngo  <sub>ok 4 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:untalent-arabic` | 174 | 200 | 1424 | Openings; Search; IOM - UN Migration |
| ✅ ok | `html:impactpool-arabic` | 13 | 200 | 544 | Regional Director, ITU Regional Office for Ar; Closing tomorrow:
IT Intern


DRC - Danish Re; Closing today:
Economic Security Generalist

 |
| ✅ ok | `html:idealist-arabic` | 4 | 200 | 213 | Find a Job; Jobs; Find a Job |
| ✅ ok | `html:unjobs-translation` | 1 | 200 | 1092 | Roster - Conference Interpreter, Geneva, Swit |

## mena-boards  <sub>ok 1 · empty 1 · blocked 4 · not_found 1 · needs_key 0 · error 1</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:akhtaboot-translator` | 4 | 200 | 1547 | Jobs in Jordan (71); Jobs in Saudi Arabia (7); Jobs in UAE (5) |
| ⚪ empty | `html:mostaql-writing-translation` | 0 | 202 | 369 | 2387 bytes, text/html |
| ⛔ blocked | `html:bayt-translator` | 0 | 403 | 96 | HTTP 403 + challenge page |
| ⛔ blocked | `html:wuzzuf-translator` | 0 | 403 | 85 | HTTP 403 + challenge page |
| ⛔ blocked | `html:gulftalent-translator` | 0 | 403 | 106 | HTTP 403 + challenge page |
| ⛔ blocked | `html:tanqeeb-translator` | 0 | 403 | 129 | HTTP 403 |
| ❓ not_found | `html:ureed-translation` | 0 | 404 | 1295 | HTTP 404 |
| 💥 error | `html:naukrigulf-translator` | 0 |  | 15091 | timeout >15s |

## academic-editing-watchers  <sub>ok 1 · empty 0 · blocked 1 · not_found 1 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `watch:cactus` | 18 | 200 | 1906 | Employer Brand Promise; Life at CACTUS; Open Positions |
| ⛔ blocked | `watch:scribbr` | 0 | 403 | 253 | HTTP 403 + challenge page |
| ❓ not_found | `watch:scribendi` | 0 | 404 | 318 | HTTP 404 |

## ats-new  <sub>ok 0 · empty 6 · blocked 3 · not_found 9 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ⚪ empty | `bamboohr:nagwa` | 0 | 200 | 291 | 695926 bytes, text/html |
| ⚪ empty | `bamboohr:abwaab` | 0 | 200 | 287 | 695926 bytes, text/html |
| ⚪ empty | `bamboohr:noonacademy` | 0 | 200 | 220 | 695926 bytes, text/html |
| ⚪ empty | `jobvite:telus` | 0 | 200 | 544 | 61587 bytes, text/html |
| ⚪ empty | `jobvite:concentrix` | 0 | 200 | 474 | 61587 bytes, text/html |
| ⚪ empty | `jobvite:teleperformance` | 0 | 200 | 359 | 61587 bytes, text/html |
| ⛔ blocked | `rippling:deel` | 0 | 403 | 39 | HTTP 403 + challenge page |
| ⛔ blocked | `rippling:remote` | 0 | 403 | 29 | HTTP 403 + challenge page |
| ⛔ blocked | `rippling:oyster` | 0 | 403 | 30 | HTTP 403 + challenge page |
| ❓ not_found | `breezy:tarjama` | 0 | 404 | 374 | HTTP 404 |
| ❓ not_found | `breezy:saudisoft` | 0 | 404 | 444 | HTTP 404 |
| ❓ not_found | `breezy:careem` | 0 | 404 | 380 | HTTP 404 |
| ❓ not_found | `pinpoint:edraak` | 0 | 404 | 432 | HTTP 404 |
| ❓ not_found | `pinpoint:almentor` | 0 | 404 | 389 | HTTP 404 |
| ❓ not_found | `pinpoint:baims` | 0 | 404 | 401 | HTTP 404 |
| ❓ not_found | `personio:appen` | 0 | 404 | 495 | HTTP 404 |
| ❓ not_found | `personio:centific` | 0 | 404 | 548 | HTTP 404 |
| ❓ not_found | `personio:surgeai` | 0 | 404 | 473 | HTTP 404 |

## Ready-to-paste config (only boards that answered with jobs)

```python
# GREENHOUSE_COMPANIES additions — 3 boards
    ("Invisible Technologies", "agency"),   # 817 jobs
    ("Labelbox / Alignerr", "labelbox"),   # 14 jobs
    ("Turing", "turing"),   # 31 jobs
```

```python
# ASHBY_COMPANIES additions — 1 boards
    ("Mercor", "mercor"),   # 97 jobs
```

```python
# WORKABLE_COMPANIES additions — 1 boards
    ("Tamatem Games", "tamatem"),   # 6 jobs
```

```python
# SMARTRECRUITERS_COMPANIES additions — 2 boards
    ("Keywords Studios", "KeywordsStudios"),   # 22 jobs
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

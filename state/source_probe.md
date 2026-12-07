# Source probe — 2026-12-07 14:00 UTC

_Ran from: github-actions · 149 candidates · concurrency 6 · timeout 15s_

| status | count | meaning |
|---|---:|---|
| ok | 41 | responded with parseable jobs → **can be added** |
| empty | 23 | 200 but nothing parsed → wrong parser or no jobs right now |
| blocked | 9 | 403/429/999/captcha → do not scrape from this IP; use an aggregator or ATS route |
| not_found | 62 | 404/410 → slug or endpoint is wrong |
| needs_key | 7 | add the secret and re-run |
| error | 7 | DNS/TLS/timeout |

## Answer: **34 new sources responded with jobs** (+7 baseline references)

## baseline  <sub>ok 7 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `baseline:arbeitnow` | 300 | 200 | 341 | Account Executive, Germany; Quereinstieg Vertrieb (m/w/d) - Dein Start im; Junior Account Executive (m/w/d) – Dein Karri |
| ✅ ok | `baseline:wwr` | 100 | 200 | 1050 | Smartkarma: Sales Specialist - EMEA; Intermedia: Senior UI/UX Designer; Intermedia: Project Manager - AI Launch Manag |
| ✅ ok | `baseline:remoteok` | 99 | 200 | 563 | Account Director; Implementation Engineer - Contract; Associate Attorney |
| ✅ ok | `baseline:jobicy` | 20 | 200 | 312 | Head of AI Native Operations; OrioleDB Deployment Engineer; AWS Partner Marketing Manager |
| ✅ ok | `baseline:himalayas` | 20 | 200 | 85 | Profesionales de Business Intelligence; Snowbell Smartphone Shopping Experience Surve; Polish to English Video-Remote Interpreter |
| ✅ ok | `baseline:freelancer-rss` | 20 | 200 | 156 | Creative Writing Portfolio Design; Enhance Tableau Inventory Dashboard; Strategi Cuan Konten TikTok |
| ✅ ok | `baseline:remotive` | 14 | 200 | 170 | US Remote Patient Care Advocate (Customer Ser; Freelance Writer; Freelance Copywriter |

## precision-queries  <sub>ok 6 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 1</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `precision:jobicy-translation` | 42 | 200 | 364 | English to German (Switzerland) Review Lead f; English to Georgian Review Lead for UI, Marke; Artemis AI Data Rater - Swedish |
| ✅ ok | `precision:workingnomads-api` | 37 | 200 | 539 | Senior Blockchain Developer; Personalized Internet Assessor - German; Personalized Internet Assessor - Spanish Spea |
| ✅ ok | `precision:remoteok-writing` | 24 | 200 | 408 | Developer Relations; Senior Software Developer; Technical Lead Norm Compliance |
| ✅ ok | `precision:remotive-translator` | 14 | 200 | 42 | US Remote Patient Care Advocate (Customer Ser; Freelance Writer; Freelance Copywriter |
| ✅ ok | `precision:remotive-teacher` | 14 | 200 | 41 | US Remote Patient Care Advocate (Customer Ser; Freelance Writer; Freelance Copywriter |
| ✅ ok | `precision:remotive-writer` | 14 | 200 | 67 | US Remote Patient Care Advocate (Customer Ser; Freelance Writer; Freelance Copywriter |
| 💥 error | `precision:wwr-all-other` | 0 |  | 15352 | timeout >15s |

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
| ❓ not_found | `themuse:writing-editing` | 0 | 404 | 313 | HTTP 404 |

## linkedin  <sub>ok 2 · empty 0 · blocked 1 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `linkedin:guest-arabic-linguist` | 10 | 200 | 485 | Content Analyst – Bilingual, English + 2nd la; Subject Matter Expert Domain Expert - MENA; Subject Matter Expert Manager, Domain Expert  |
| ✅ ok | `linkedin:guest-proofreader` | 10 | 200 | 626 | Editor [AQ-29972]; Senior Copy Editor; German Proofreader (SEO) |
| ⛔ blocked | `linkedin:guest-arabic-translator` | 0 | 429 | 108 | HTTP 429 |

## freelance  <sub>ok 3 · empty 1 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `freelancer:api-arabic` | 20 | 200 | 184 | Review Arabic Academic Writing; Arabic Spelling and Grammar Revi; MENA Region Sales Representative Needed for L |
| ✅ ok | `freelancer:api-proofreading` | 20 | 200 | 198 | Wikipedia Biography — Existing Draft Review a; DaVinci Resolve Event Editing Mentor; Convert PDFs to Editable Word |
| ✅ ok | `workana:writing-translation` | 2 | 200 | 368 | Freelance Jobs; Writing &amp; Translation |
| ⚪ empty | `pph:search-arabic` | 0 | 202 | 123 | 2371 bytes, text/html |
| ⛔ blocked | `guru:arabic-translation` | 0 | 403 | 103 | HTTP 403 |
| ⛔ blocked | `truelancer:arabic` | 0 | 429 | 127 | HTTP 429 |

## ats-language-ai  <sub>ok 5 · empty 6 · blocked 0 · not_found 11 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `greenhouse:agency` | 827 | 200 | 305 | 3D Modeling & Python Specialist - Freelance A; Accounting Specialist - Freelance AI Trainer ; Actuarial Science Specialist - Freelance AI T |
| ✅ ok | `html:dataannotation` | 133 | 200 | 110 | Software EngineerCodingUp to $150+ / hr312 hi; GeneralistGeneralUp to $50 / hr452 hired rece; Data ScientistData &amp; MLUp to $150+ / hr92 |
| ✅ ok | `ashby:mercor` | 102 | 200 | 94 | Strategic Project Lead; Strategic Projects Lead, Deeptune; Administrative Generalist |
| ✅ ok | `greenhouse:turing` | 31 | 200 | 94 | AI Engagement Lead; Associate Research Partner, Frontier AI; Client Director, Financial Services (BFSI) |
| ✅ ok | `greenhouse:labelbox` | 14 | 200 | 89 | Cyber Security Intern (contract) ; Director of Marketing; Forward Deployed Engineer, Enterprise Account |
| ⚪ empty | `ashby:deel` | 0 | 200 | 30 | 28 bytes, application/json |
| ⚪ empty | `workable:prolific` | 0 | 200 | 215 | 46 bytes, application/json |
| ⚪ empty | `workable:superannotate` | 0 | 200 | 206 | 53 bytes, application/json |
| ⚪ empty | `workable:toloka` | 0 | 200 | 137 | 46 bytes, application/json |
| ⚪ empty | `smartrecruiters:TELUSInternational` | 0 | 200 | 388 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:Welocalize` | 0 | 200 | 608 | 52 bytes, application/json |
| ❓ not_found | `greenhouse:joinhandshake` | 0 | 404 | 58 | HTTP 404 |
| ❓ not_found | `greenhouse:surgeai` | 0 | 404 | 209 | HTTP 404 |
| ❓ not_found | `ashby:surgeai` | 0 | 404 | 93 | HTTP 404 |
| ❓ not_found | `greenhouse:mercor` | 0 | 404 | 99 | HTTP 404 |
| ❓ not_found | `ashby:micro1` | 0 | 404 | 84 | HTTP 404 |
| ❓ not_found | `ashby:pareto` | 0 | 404 | 106 | HTTP 404 |
| ❓ not_found | `greenhouse:superannotate` | 0 | 404 | 66 | HTTP 404 |
| ❓ not_found | `greenhouse:clickworker` | 0 | 404 | 61 | HTTP 404 |
| ❓ not_found | `lever:welocalize` | 0 | 404 | 155 | HTTP 404 |
| ❓ not_found | `greenhouse:welocalize` | 0 | 404 | 110 | HTTP 404 |
| ❓ not_found | `greenhouse:centific` | 0 | 404 | 62 | HTTP 404 |

## ats-lsp  <sub>ok 4 · empty 5 · blocked 0 · not_found 15 · needs_key 0 · error 2</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `smartrecruiters:KeywordsStudios` | 28 | 200 | 272 | Rendering Engineer; シニア3D背景アーティスト; 3D 背景アーティスト |
| ✅ ok | `smartrecruiters:TransPerfect` | 18 | 200 | 289 | Account Manager - Client Services; Spanish Quality Manager & Tester; Project Coordinator |
| ✅ ok | `html:tarjama-careers` | 5 | 200 | 342 | 07
Careers; Open on LinkedIn; View all open positions |
| ✅ ok | `html:torjoman-careers` | 2 | 200 | 894 | العربية; Careers |
| ⚪ empty | `smartrecruiters:Acolad` | 0 | 200 | 420 | 52 bytes, application/json |
| ⚪ empty | `html:transperfect-careers` | 0 | 200 | 169 | 5576 bytes, text/html |
| ⚪ empty | `smartrecruiters:Lionbridge` | 0 | 200 | 283 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:RWS` | 0 | 200 | 255 | 52 bytes, application/json |
| ⚪ empty | `html:saudisoft-careers` | 0 | 200 | 5250 | 133430 bytes, text/html |
| ❓ not_found | `lever:unbabel` | 0 | 404 | 1126 | HTTP 404 |
| ❓ not_found | `greenhouse:unbabel` | 0 | 404 | 93 | HTTP 404 |
| ❓ not_found | `lever:lilt` | 0 | 404 | 898 | HTTP 404 |
| ❓ not_found | `ashby:lilt` | 0 | 404 | 91 | HTTP 404 |
| ❓ not_found | `greenhouse:phrase` | 0 | 404 | 71 | HTTP 404 |
| ❓ not_found | `greenhouse:crowdin` | 0 | 404 | 70 | HTTP 404 |
| ❓ not_found | `lever:crowdin` | 0 | 404 | 363 | HTTP 404 |
| ❓ not_found | `greenhouse:keywordsstudios` | 0 | 404 | 66 | HTTP 404 |
| ❓ not_found | `greenhouse:acclaro` | 0 | 404 | 263 | HTTP 404 |
| ❓ not_found | `workable:argosmultilingual` | 0 | 404 | 92 | HTTP 404 |
| ❓ not_found | `workable:alconost` | 0 | 404 | 101 | HTTP 404 |
| ❓ not_found | `workable:straker` | 0 | 404 | 130 | HTTP 404 |
| ❓ not_found | `workable:getblend` | 0 | 404 | 90 | HTTP 404 |
| ❓ not_found | `greenhouse:languageline` | 0 | 404 | 62 | HTTP 404 |
| ❓ not_found | `greenhouse:propio` | 0 | 404 | 62 | HTTP 404 |
| 💥 error | `html:lionbridge-careers` | 0 |  | 598 | ClientResponseError: 400, message='Got more than 8190 bytes when reading: b"default-src \'self\' \'unsafe-inlin |
| 💥 error | `html:futuregroup-careers` | 0 |  | 173 | ServerDisconnectedError: Server disconnected |

## ats-edtech  <sub>ok 0 · empty 2 · blocked 0 · not_found 17 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ⚪ empty | `html:nagwa-careers` | 0 | 200 | 1035 | 166623 bytes, text/html |
| ⚪ empty | `html:almentor-careers` | 0 | 200 | 259 | 220901 bytes, text/html |
| ❓ not_found | `greenhouse:preply` | 0 | 404 | 60 | HTTP 404 |
| ❓ not_found | `lever:preply` | 0 | 404 | 245 | HTTP 404 |
| ❓ not_found | `greenhouse:babbel` | 0 | 404 | 66 | HTTP 404 |
| ❓ not_found | `teamtailor:babbel` | 0 | 404 | 501 | HTTP 404 |
| ❓ not_found | `greenhouse:busuu` | 0 | 404 | 61 | HTTP 404 |
| ❓ not_found | `recruitee:lingoda` | 0 | 404 | 660 | HTTP 404 |
| ❓ not_found | `teamtailor:lingoda` | 0 | 404 | 428 | HTTP 404 |
| ❓ not_found | `personio:lingoda` | 0 | 404 | 642 | HTTP 404 |
| ❓ not_found | `greenhouse:cambly` | 0 | 404 | 63 | HTTP 404 |
| ❓ not_found | `lever:cambly` | 0 | 404 | 314 | HTTP 404 |
| ❓ not_found | `recruitee:novakid` | 0 | 404 | 687 | HTTP 404 |
| ❓ not_found | `workable:novakid` | 0 | 404 | 121 | HTTP 404 |
| ❓ not_found | `greenhouse:openenglish` | 0 | 404 | 112 | HTTP 404 |
| ❓ not_found | `greenhouse:engoo` | 0 | 404 | 75 | HTTP 404 |
| ❓ not_found | `workable:abwaab` | 0 | 404 | 120 | HTTP 404 |
| ❓ not_found | `lever:noonacademy` | 0 | 404 | 61 | HTTP 404 |
| ❓ not_found | `html:edraak-careers` | 0 | 404 | 757 | HTTP 404 |

## ats-mena  <sub>ok 1 · empty 0 · blocked 0 · not_found 4 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `workable:tamatem` | 6 | 200 | 106 | Community & Support Intern - UAE Nationals; Freelance Marketing Artist: Video Editor, Mot; Freelance Marketing Artist: Video Editor, Mot |
| ❓ not_found | `lever:anghami` | 0 | 404 | 935 | HTTP 404 |
| ❓ not_found | `recruitee:tamatem` | 0 | 404 | 178 | HTTP 404 |
| ❓ not_found | `html:mawdoo3-careers` | 0 | 404 | 384 | HTTP 404 |
| ❓ not_found | `workable:sarwa` | 0 | 404 | 95 | HTTP 404 |

## remote-boards  <sub>ok 5 · empty 1 · blocked 0 · not_found 0 · needs_key 0 · error 3</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `json:remote1stjobs` | 25425 | 200 | 3334 | Tech Lead Engineering Manager, Consumer Facin; Senior Cloud Operations Engineer; Product Marketing Manager - GraphAware Soluti |
| ✅ ok | `html:remowork-arabic` | 525 | 200 | 1301 | Jobs; Job Tracker; Browse Job Categories |
| ✅ ok | `rss:remotejobleads` | 16 | 200 | 735 | Unreal Engine Developer; Portuguese Language Expert (Portugal); French Language Expert (France) |
| ✅ ok | `html:jobgether` | 8 | 200 | 428 | Job search playbook; Job search playbook; Job search playbook |
| ✅ ok | `html:dailyremote` | 2 | 200 | 223 | Search jobs by job title; Job application tracker |
| ⚪ empty | `html:dynamitejobs` | 0 | 200 | 156 | 79792 bytes, text/html |
| 💥 error | `rss:euremotejobs` | 0 | 520 | 582 | HTTP 520 |
| 💥 error | `html:remote-co` | 0 |  | 15843 | timeout >15s |
| 💥 error | `html:europeremotely` | 0 | 439 | 576 | HTTP 439 |

## translation-boards  <sub>ok 1 · empty 1 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:translationdirectory` | 2 | 200 | 2410 | Need More Linguistic Jobs?; Do you work for these translation agencies?  |
| ⚪ empty | `html:gotranscript` | 0 | 200 | 375 | 393941 bytes, text/html |
| ⛔ blocked | `html:proz-translation-jobs` | 0 | 403 | 102 | HTTP 403 + challenge page |
| ⛔ blocked | `html:translatorscafe` | 0 | 403 | 399 | HTTP 403 |

## un-ngo  <sub>ok 4 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:untalent-arabic` | 179 | 200 | 1276 | Openings; Search; UNESCO - United Nations Educational, Scientif |
| ✅ ok | `html:impactpool-arabic` | 14 | 200 | 979 | Head of Arabic Language Department


Interpol; Ortho-prosthetist 2 (800243)


ICRC - Interna; Labour Migration Consultant


IOM - Internati |
| ✅ ok | `html:idealist-arabic` | 4 | 200 | 158 | Find a Job; Jobs; Find a Job |
| ✅ ok | `html:unjobs-translation` | 1 | 200 | 983 | Roster - Conference Interpreter, Geneva, Swit |

## mena-boards  <sub>ok 1 · empty 1 · blocked 4 · not_found 1 · needs_key 0 · error 1</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:akhtaboot-translator` | 3 | 200 | 1575 | Jobs in Jordan (59); Jobs in Saudi Arabia (7); Jobs in UAE (1) |
| ⚪ empty | `html:mostaql-writing-translation` | 0 | 202 | 436 | 2387 bytes, text/html |
| ⛔ blocked | `html:bayt-translator` | 0 | 403 | 135 | HTTP 403 + challenge page |
| ⛔ blocked | `html:wuzzuf-translator` | 0 | 403 | 87 | HTTP 403 + challenge page |
| ⛔ blocked | `html:gulftalent-translator` | 0 | 403 | 223 | HTTP 403 + challenge page |
| ⛔ blocked | `html:tanqeeb-translator` | 0 | 403 | 619 | HTTP 403 |
| ❓ not_found | `html:ureed-translation` | 0 | 404 | 2241 | HTTP 404 |
| 💥 error | `html:naukrigulf-translator` | 0 |  | 15544 | timeout >15s |

## academic-editing-watchers  <sub>ok 2 · empty 0 · blocked 0 · not_found 1 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `watch:cactus` | 18 | 200 | 1803 | Employer Brand Promise; Life at CACTUS; Open Positions |
| ✅ ok | `watch:scribbr` | 7 | 200 | 566 | Jobs; Jobs; Jobs |
| ❓ not_found | `watch:scribendi` | 0 | 404 | 301 | HTTP 404 |

## ats-new  <sub>ok 0 · empty 6 · blocked 0 · not_found 12 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ⚪ empty | `bamboohr:nagwa` | 0 | 200 | 440 | 46386 bytes, text/html |
| ⚪ empty | `bamboohr:abwaab` | 0 | 200 | 806 | 46386 bytes, text/html |
| ⚪ empty | `bamboohr:noonacademy` | 0 | 200 | 354 | 46386 bytes, text/html |
| ⚪ empty | `jobvite:telus` | 0 | 200 | 770 | 56447 bytes, text/html |
| ⚪ empty | `jobvite:concentrix` | 0 | 200 | 755 | 56447 bytes, text/html |
| ⚪ empty | `jobvite:teleperformance` | 0 | 200 | 655 | 56447 bytes, text/html |
| ❓ not_found | `breezy:tarjama` | 0 | 404 | 463 | HTTP 404 |
| ❓ not_found | `breezy:saudisoft` | 0 | 404 | 503 | HTTP 404 |
| ❓ not_found | `breezy:careem` | 0 | 404 | 475 | HTTP 404 |
| ❓ not_found | `pinpoint:edraak` | 0 | 404 | 497 | HTTP 404 |
| ❓ not_found | `pinpoint:almentor` | 0 | 404 | 506 | HTTP 404 |
| ❓ not_found | `pinpoint:baims` | 0 | 404 | 509 | HTTP 404 |
| ❓ not_found | `rippling:deel` | 0 | 404 | 367 | HTTP 404 |
| ❓ not_found | `rippling:remote` | 0 | 404 | 279 | HTTP 404 |
| ❓ not_found | `rippling:oyster` | 0 | 404 | 242 | HTTP 404 |
| ❓ not_found | `personio:appen` | 0 | 404 | 628 | HTTP 404 |
| ❓ not_found | `personio:centific` | 0 | 404 | 583 | HTTP 404 |
| ❓ not_found | `personio:surgeai` | 0 | 404 | 560 | HTTP 404 |

## Ready-to-paste config (only boards that answered with jobs)

```python
# GREENHOUSE_COMPANIES additions — 3 boards
    ("Invisible Technologies", "agency"),   # 827 jobs
    ("Labelbox / Alignerr", "labelbox"),   # 14 jobs
    ("Turing", "turing"),   # 31 jobs
```

```python
# ASHBY_COMPANIES additions — 1 boards
    ("Mercor", "mercor"),   # 102 jobs
```

```python
# WORKABLE_COMPANIES additions — 1 boards
    ("Tamatem Games", "tamatem"),   # 6 jobs
```

```python
# SMARTRECRUITERS_COMPANIES additions — 2 boards
    ("Keywords Studios", "KeywordsStudios"),   # 28 jobs
    ("TransPerfect", "TransPerfect"),   # 18 jobs
```

```json
// source_registry.json additions
{"url": "https://www.workingnomads.com/api/exposed_jobs/", "source_name": "workingnomads-api", "type": "json"},
{"url": "https://www.remotejobleads.com/feed/", "source_name": "remotejobleads", "type": "rss"},
{"url": "https://www.remote1stjobs.com/jobs.json", "source_name": "remote1stjobs", "type": "json"},
```

## Secrets to add for the keyed aggregators

Settings → Secrets and variables → Actions → New repository secret: `ADZUNA_APP_ID`, `ADZUNA_APP_KEY`, `CAREERJET_AFFID`, `JOOBLE_API_KEY`, `RAPIDAPI_KEY`, `REED_API_KEY_B64`, `RELIEFWEB_APPNAME`

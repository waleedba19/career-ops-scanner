# Source probe — 2026-11-30 14:13 UTC

_Ran from: github-actions · 149 candidates · concurrency 6 · timeout 15s_

| status | count | meaning |
|---|---:|---|
| ok | 43 | responded with parseable jobs → **can be added** |
| empty | 23 | 200 but nothing parsed → wrong parser or no jobs right now |
| blocked | 8 | 403/429/999/captcha → do not scrape from this IP; use an aggregator or ATS route |
| not_found | 62 | 404/410 → slug or endpoint is wrong |
| needs_key | 7 | add the secret and re-run |
| error | 6 | DNS/TLS/timeout |

## Answer: **36 new sources responded with jobs** (+7 baseline references)

## baseline  <sub>ok 7 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `baseline:arbeitnow` | 300 | 200 | 320 | Netzwerk- & IT-Security-Spezialist (m/w/d); Senior Grafikdesigner Amazon Visual Content (; Nachwuchsberater Giro/Zahlungsverkehr gewerbl |
| ✅ ok | `baseline:remoteok` | 100 | 200 | 584 | Field Service Engineer - Glasgow; Field Service Engineer - Derby; Field Service Engineers Midlands |
| ✅ ok | `baseline:wwr` | 100 | 200 | 1012 | Snowflake: Account Executive, Latin America; AbbVie: Therapeutic Specialist – Gynecology &; AbbVie: Data Science Program Lead II |
| ✅ ok | `baseline:jobicy` | 20 | 200 | 335 | Cloud Support Engineer; Security Software Engineer; Engineering Manager - MLOps & Analytics |
| ✅ ok | `baseline:himalayas` | 20 | 200 | 198 | Brazil TT Game & Code 3; Legal Expert (Property Law); Senior Full-Stack Software Engineer |
| ✅ ok | `baseline:freelancer-rss` | 20 | 200 | 111 | Creative Video Editor &amp; Visual Storytelle; Casual PC &amp; Mobile Game Testers -- 2; Handwritten Notes to Word |
| ✅ ok | `baseline:remotive` | 15 | 200 | 141 | Produktspezialist:in (German-speaking); WordPress Theme & Plugin Developer; Content Reviewer - United States |

## precision-queries  <sub>ok 7 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `precision:wwr-all-other` | 274 | 200 | 790 | AbbVie: Therapeutic Specialist – Gynecology &; BetterHelp: Psychosociaal Counselor; BetterHelp: Psycholoog |
| ✅ ok | `precision:remoteok-writing` | 36 | 200 | 440 | Senior Software Developer; Technical Lead Norm Compliance; Research Engineer Privacy and Anonymization |
| ✅ ok | `precision:workingnomads-api` | 36 | 200 | 293 | Senior Back-end Developer; Business Development Representative (German S; Senior Analytics Engineer / BI Developer (dbt |
| ✅ ok | `precision:jobicy-translation` | 34 | 200 | 363 | Project Sceptrum - Multilingual AI Coding Eva; Project Sceptrum - Multilingual AI Coding Eva; Project Sceptrum - Multilingual AI Coding Eva |
| ✅ ok | `precision:remotive-translator` | 15 | 200 | 52 | Produktspezialist:in (German-speaking); WordPress Theme & Plugin Developer; Content Reviewer - United States |
| ✅ ok | `precision:remotive-teacher` | 15 | 200 | 122 | Produktspezialist:in (German-speaking); WordPress Theme & Plugin Developer; Content Reviewer - United States |
| ✅ ok | `precision:remotive-writer` | 15 | 200 | 48 | Produktspezialist:in (German-speaking); WordPress Theme & Plugin Developer; Content Reviewer - United States |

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
| ❓ not_found | `themuse:writing-editing` | 0 | 404 | 207 | HTTP 404 |

## linkedin  <sub>ok 3 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `linkedin:guest-arabic-translator` | 10 | 200 | 334 | Translators &amp; Linguistic Reviewers; Translation Executive; Translators &amp; Linguistic Reviewers |
| ✅ ok | `linkedin:guest-arabic-linguist` | 10 | 200 | 341 | Postdoctor in critical sociolinguistics; Translation Executive; Translators &amp; Linguistic Reviewers |
| ✅ ok | `linkedin:guest-proofreader` | 10 | 200 | 535 | Remote Proofreader; Editor; Copy Editor |

## freelance  <sub>ok 3 · empty 1 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `freelancer:api-arabic` | 20 | 200 | 143 | Arabic OTT QA Engineer Needed; Vietnamese-English Language Specialist Needed; Cinematic AI Videos for Arabic Stories |
| ✅ ok | `freelancer:api-proofreading` | 20 | 200 | 166 | Engaging Social Media Videography; Sales Driven Lifestyle Content Manager; Real Estate Ad Graphics Design |
| ✅ ok | `workana:writing-translation` | 2 | 200 | 297 | Freelance Jobs; Writing &amp; Translation |
| ⚪ empty | `pph:search-arabic` | 0 | 202 | 127 | 2371 bytes, text/html |
| ⛔ blocked | `guru:arabic-translation` | 0 | 403 | 155 | HTTP 403 |
| ⛔ blocked | `truelancer:arabic` | 0 | 429 | 149 | HTTP 429 |

## ats-language-ai  <sub>ok 5 · empty 6 · blocked 0 · not_found 11 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `greenhouse:agency` | 827 | 200 | 276 | 3D Modeling & Python Specialist - Freelance A; Accounting Specialist - Freelance AI Trainer ; Actuarial Science Specialist - Freelance AI T |
| ✅ ok | `html:dataannotation` | 133 | 200 | 203 | Software EngineerCodingUp to $150+ / hr312 hi; GeneralistGeneralUp to $50 / hr452 hired rece; Data ScientistData &amp; MLUp to $150+ / hr92 |
| ✅ ok | `ashby:mercor` | 107 | 200 | 125 | Strategic Project Lead; Strategic Projects Lead, Deeptune; Administrative Generalist |
| ✅ ok | `greenhouse:turing` | 31 | 200 | 95 | AI Engagement Lead; Client Director, Financial Services (BFSI); Client Engagement Lead - Pharma & Life Scienc |
| ✅ ok | `greenhouse:labelbox` | 13 | 200 | 113 | Director of Marketing; Forward Deployed Engineer, Enterprise Account; Forward Deployed Engineering Manager |
| ⚪ empty | `ashby:deel` | 0 | 200 | 67 | 28 bytes, application/json |
| ⚪ empty | `workable:prolific` | 0 | 200 | 183 | 46 bytes, application/json |
| ⚪ empty | `workable:superannotate` | 0 | 200 | 171 | 53 bytes, application/json |
| ⚪ empty | `workable:toloka` | 0 | 200 | 117 | 46 bytes, application/json |
| ⚪ empty | `smartrecruiters:TELUSInternational` | 0 | 200 | 228 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:Welocalize` | 0 | 200 | 189 | 52 bytes, application/json |
| ❓ not_found | `greenhouse:joinhandshake` | 0 | 404 | 75 | HTTP 404 |
| ❓ not_found | `greenhouse:surgeai` | 0 | 404 | 61 | HTTP 404 |
| ❓ not_found | `ashby:surgeai` | 0 | 404 | 106 | HTTP 404 |
| ❓ not_found | `greenhouse:mercor` | 0 | 404 | 58 | HTTP 404 |
| ❓ not_found | `ashby:micro1` | 0 | 404 | 50 | HTTP 404 |
| ❓ not_found | `ashby:pareto` | 0 | 404 | 60 | HTTP 404 |
| ❓ not_found | `greenhouse:superannotate` | 0 | 404 | 59 | HTTP 404 |
| ❓ not_found | `greenhouse:clickworker` | 0 | 404 | 59 | HTTP 404 |
| ❓ not_found | `lever:welocalize` | 0 | 404 | 419 | HTTP 404 |
| ❓ not_found | `greenhouse:welocalize` | 0 | 404 | 55 | HTTP 404 |
| ❓ not_found | `greenhouse:centific` | 0 | 404 | 55 | HTTP 404 |

## ats-lsp  <sub>ok 4 · empty 5 · blocked 0 · not_found 15 · needs_key 0 · error 2</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `smartrecruiters:KeywordsStudios` | 28 | 200 | 210 | Rendering Engineer; シニア3D背景アーティスト; 3D 背景アーティスト |
| ✅ ok | `smartrecruiters:TransPerfect` | 18 | 200 | 205 | Account Manager - Client Services; Spanish Quality Manager & Tester; Project Coordinator |
| ✅ ok | `html:tarjama-careers` | 5 | 200 | 536 | 07
Careers; Open on LinkedIn; View all open positions |
| ✅ ok | `html:torjoman-careers` | 2 | 200 | 668 | العربية; Careers |
| ⚪ empty | `smartrecruiters:Acolad` | 0 | 200 | 172 | 52 bytes, application/json |
| ⚪ empty | `html:transperfect-careers` | 0 | 200 | 169 | 5576 bytes, text/html |
| ⚪ empty | `smartrecruiters:Lionbridge` | 0 | 200 | 201 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:RWS` | 0 | 200 | 158 | 52 bytes, application/json |
| ⚪ empty | `html:saudisoft-careers` | 0 | 200 | 3065 | 133430 bytes, text/html |
| ❓ not_found | `lever:unbabel` | 0 | 404 | 226 | HTTP 404 |
| ❓ not_found | `greenhouse:unbabel` | 0 | 404 | 58 | HTTP 404 |
| ❓ not_found | `lever:lilt` | 0 | 404 | 216 | HTTP 404 |
| ❓ not_found | `ashby:lilt` | 0 | 404 | 52 | HTTP 404 |
| ❓ not_found | `greenhouse:phrase` | 0 | 404 | 53 | HTTP 404 |
| ❓ not_found | `greenhouse:crowdin` | 0 | 404 | 51 | HTTP 404 |
| ❓ not_found | `lever:crowdin` | 0 | 404 | 216 | HTTP 404 |
| ❓ not_found | `greenhouse:keywordsstudios` | 0 | 404 | 54 | HTTP 404 |
| ❓ not_found | `greenhouse:acclaro` | 0 | 404 | 55 | HTTP 404 |
| ❓ not_found | `workable:argosmultilingual` | 0 | 404 | 87 | HTTP 404 |
| ❓ not_found | `workable:alconost` | 0 | 404 | 83 | HTTP 404 |
| ❓ not_found | `workable:straker` | 0 | 404 | 79 | HTTP 404 |
| ❓ not_found | `workable:getblend` | 0 | 404 | 97 | HTTP 404 |
| ❓ not_found | `greenhouse:languageline` | 0 | 404 | 58 | HTTP 404 |
| ❓ not_found | `greenhouse:propio` | 0 | 404 | 56 | HTTP 404 |
| 💥 error | `html:lionbridge-careers` | 0 |  | 317 | ClientResponseError: 400, message='Got more than 8190 bytes when reading: b"default-src \'self\' \'unsafe-inlin |
| 💥 error | `html:futuregroup-careers` | 0 |  | 403 | ServerDisconnectedError: Server disconnected |

## ats-edtech  <sub>ok 0 · empty 2 · blocked 0 · not_found 17 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ⚪ empty | `html:nagwa-careers` | 0 | 200 | 1349 | 166623 bytes, text/html |
| ⚪ empty | `html:almentor-careers` | 0 | 200 | 245 | 220845 bytes, text/html |
| ❓ not_found | `greenhouse:preply` | 0 | 404 | 59 | HTTP 404 |
| ❓ not_found | `lever:preply` | 0 | 404 | 58 | HTTP 404 |
| ❓ not_found | `greenhouse:babbel` | 0 | 404 | 52 | HTTP 404 |
| ❓ not_found | `teamtailor:babbel` | 0 | 404 | 456 | HTTP 404 |
| ❓ not_found | `greenhouse:busuu` | 0 | 404 | 53 | HTTP 404 |
| ❓ not_found | `recruitee:lingoda` | 0 | 404 | 644 | HTTP 404 |
| ❓ not_found | `teamtailor:lingoda` | 0 | 404 | 530 | HTTP 404 |
| ❓ not_found | `personio:lingoda` | 0 | 404 | 573 | HTTP 404 |
| ❓ not_found | `greenhouse:cambly` | 0 | 404 | 57 | HTTP 404 |
| ❓ not_found | `lever:cambly` | 0 | 404 | 256 | HTTP 404 |
| ❓ not_found | `recruitee:novakid` | 0 | 404 | 663 | HTTP 404 |
| ❓ not_found | `workable:novakid` | 0 | 404 | 121 | HTTP 404 |
| ❓ not_found | `greenhouse:openenglish` | 0 | 404 | 56 | HTTP 404 |
| ❓ not_found | `greenhouse:engoo` | 0 | 404 | 54 | HTTP 404 |
| ❓ not_found | `workable:abwaab` | 0 | 404 | 83 | HTTP 404 |
| ❓ not_found | `lever:noonacademy` | 0 | 404 | 634 | HTTP 404 |
| ❓ not_found | `html:edraak-careers` | 0 | 404 | 359 | HTTP 404 |

## ats-mena  <sub>ok 1 · empty 0 · blocked 0 · not_found 4 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `workable:tamatem` | 9 | 200 | 95 | AI Artist; AI Artist; AI Artist |
| ❓ not_found | `lever:anghami` | 0 | 404 | 59 | HTTP 404 |
| ❓ not_found | `recruitee:tamatem` | 0 | 404 | 563 | HTTP 404 |
| ❓ not_found | `html:mawdoo3-careers` | 0 | 404 | 525 | HTTP 404 |
| ❓ not_found | `workable:sarwa` | 0 | 404 | 92 | HTTP 404 |

## remote-boards  <sub>ok 5 · empty 1 · blocked 1 · not_found 0 · needs_key 0 · error 2</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `json:remote1stjobs` | 33987 | 200 | 3385 | Community Manager; Business Development Manager (Romania); Assistant VIP Relationship Manager |
| ✅ ok | `html:remowork-arabic` | 473 | 200 | 619 | Jobs; Job Tracker; Browse Job Categories |
| ✅ ok | `rss:remotejobleads` | 16 | 200 | 447 | Medicare Counselor; Passport Acceptance Agent; Student Loan Counselor |
| ✅ ok | `html:jobgether` | 8 | 200 | 278 | Job search playbook; Job search playbook; Job search playbook |
| ✅ ok | `html:dailyremote` | 2 | 200 | 270 | Search jobs by job title; Job application tracker |
| ⚪ empty | `html:dynamitejobs` | 0 | 200 | 347 | 79774 bytes, text/html |
| ⛔ blocked | `html:europeremotely` | 0 | 403 | 466 | HTTP 403 |
| 💥 error | `rss:euremotejobs` | 0 | 520 | 580 | HTTP 520 |
| 💥 error | `html:remote-co` | 0 |  | 15427 | timeout >15s |

## translation-boards  <sub>ok 1 · empty 1 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:translationdirectory` | 2 | 200 | 2100 | Need More Linguistic Jobs?; Do you work for these translation agencies?  |
| ⚪ empty | `html:gotranscript` | 0 | 200 | 302 | 393712 bytes, text/html |
| ⛔ blocked | `html:proz-translation-jobs` | 0 | 403 | 144 | HTTP 403 + challenge page |
| ⛔ blocked | `html:translatorscafe` | 0 | 403 | 264 | HTTP 403 |

## un-ngo  <sub>ok 4 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:untalent-arabic` | 200 | 200 | 1045 | Openings; Search; WHO - World Health Organization |
| ✅ ok | `html:impactpool-arabic` | 15 | 200 | 690 | Arabic Language Interpreter


IRC - Internati; New job:
Head of Arabic Language Department

; Labour Migration Consultant


IOM - Internati |
| ✅ ok | `html:idealist-arabic` | 4 | 200 | 237 | Find a Job; Jobs; Find a Job |
| ✅ ok | `html:unjobs-translation` | 3 | 200 | 1017 | Roster - Conference Interpreter, Geneva, Swit; Register as a Conference and Language Service; Register as Conference Short-term Staff, Rome |

## mena-boards  <sub>ok 1 · empty 1 · blocked 3 · not_found 1 · needs_key 0 · error 2</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:akhtaboot-translator` | 4 | 200 | 1655 | Jobs in Jordan (45); Jobs in Saudi Arabia (7); Jobs in Qatar (3) |
| ⚪ empty | `html:mostaql-writing-translation` | 0 | 202 | 393 | 2387 bytes, text/html |
| ⛔ blocked | `html:wuzzuf-translator` | 0 | 403 | 187 | HTTP 403 + challenge page |
| ⛔ blocked | `html:gulftalent-translator` | 0 | 403 | 140 | HTTP 403 + challenge page |
| ⛔ blocked | `html:tanqeeb-translator` | 0 | 403 | 336 | HTTP 403 |
| ❓ not_found | `html:ureed-translation` | 0 | 404 | 3192 | HTTP 404 |
| 💥 error | `html:bayt-translator` | 0 | 502 | 511 | HTTP 502 |
| 💥 error | `html:naukrigulf-translator` | 0 |  | 15511 | timeout >15s |

## academic-editing-watchers  <sub>ok 2 · empty 0 · blocked 0 · not_found 1 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `watch:cactus` | 18 | 200 | 1635 | Employer Brand Promise; Life at CACTUS; Open Positions |
| ✅ ok | `watch:scribbr` | 7 | 200 | 411 | Jobs; Jobs; Jobs |
| ❓ not_found | `watch:scribendi` | 0 | 404 | 576 | HTTP 404 |

## ats-new  <sub>ok 0 · empty 6 · blocked 0 · not_found 12 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ⚪ empty | `bamboohr:nagwa` | 0 | 200 | 334 | 46385 bytes, text/html |
| ⚪ empty | `bamboohr:abwaab` | 0 | 200 | 321 | 46385 bytes, text/html |
| ⚪ empty | `bamboohr:noonacademy` | 0 | 200 | 239 | 46385 bytes, text/html |
| ⚪ empty | `jobvite:telus` | 0 | 200 | 774 | 56447 bytes, text/html |
| ⚪ empty | `jobvite:concentrix` | 0 | 200 | 778 | 56447 bytes, text/html |
| ⚪ empty | `jobvite:teleperformance` | 0 | 200 | 494 | 56447 bytes, text/html |
| ❓ not_found | `breezy:tarjama` | 0 | 404 | 367 | HTTP 404 |
| ❓ not_found | `breezy:saudisoft` | 0 | 404 | 378 | HTTP 404 |
| ❓ not_found | `breezy:careem` | 0 | 404 | 387 | HTTP 404 |
| ❓ not_found | `pinpoint:edraak` | 0 | 404 | 420 | HTTP 404 |
| ❓ not_found | `pinpoint:almentor` | 0 | 404 | 440 | HTTP 404 |
| ❓ not_found | `pinpoint:baims` | 0 | 404 | 470 | HTTP 404 |
| ❓ not_found | `rippling:deel` | 0 | 404 | 351 | HTTP 404 |
| ❓ not_found | `rippling:remote` | 0 | 404 | 523 | HTTP 404 |
| ❓ not_found | `rippling:oyster` | 0 | 404 | 386 | HTTP 404 |
| ❓ not_found | `personio:appen` | 0 | 404 | 686 | HTTP 404 |
| ❓ not_found | `personio:centific` | 0 | 404 | 679 | HTTP 404 |
| ❓ not_found | `personio:surgeai` | 0 | 404 | 593 | HTTP 404 |

## Ready-to-paste config (only boards that answered with jobs)

```python
# GREENHOUSE_COMPANIES additions — 3 boards
    ("Invisible Technologies", "agency"),   # 827 jobs
    ("Labelbox / Alignerr", "labelbox"),   # 13 jobs
    ("Turing", "turing"),   # 31 jobs
```

```python
# ASHBY_COMPANIES additions — 1 boards
    ("Mercor", "mercor"),   # 107 jobs
```

```python
# WORKABLE_COMPANIES additions — 1 boards
    ("Tamatem Games", "tamatem"),   # 9 jobs
```

```python
# SMARTRECRUITERS_COMPANIES additions — 2 boards
    ("Keywords Studios", "KeywordsStudios"),   # 28 jobs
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

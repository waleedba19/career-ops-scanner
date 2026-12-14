# Source probe — 2026-12-14 19:54 UTC

_Ran from: github-actions · 149 candidates · concurrency 6 · timeout 15s_

| status | count | meaning |
|---|---:|---|
| ok | 43 | responded with parseable jobs → **can be added** |
| empty | 20 | 200 but nothing parsed → wrong parser or no jobs right now |
| blocked | 13 | 403/429/999/captcha → do not scrape from this IP; use an aggregator or ATS route |
| not_found | 62 | 404/410 → slug or endpoint is wrong |
| needs_key | 7 | add the secret and re-run |
| error | 4 | DNS/TLS/timeout |

## Answer: **36 new sources responded with jobs** (+7 baseline references)

## baseline  <sub>ok 7 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `baseline:arbeitnow` | 300 | 200 | 472 | Chief of Staff; UAV System Engineer - Data Operations (All ge; (Senior) Robotics Software Engineer (All gend |
| ✅ ok | `baseline:remoteok` | 100 | 200 | 627 | Regional Sales Director - Commercial, New Yor; Staff Backend Engineer, Unified Search and Qu; Senior Backend Engineer, GitLab Orbit |
| ✅ ok | `baseline:wwr` | 100 | 200 | 64 | Formidable: General Counsel; Acera: DeFi Trader; Contra: Copy Writer |
| ✅ ok | `baseline:jobicy` | 20 | 200 | 284 | Product Manager - Administration & Governance; Software Engineer - AI Tooling Infrastructure; Software Engineer - Turso |
| ✅ ok | `baseline:himalayas` | 20 | 200 | 185 | Senior Construction Supervisor (Open to Remot; Inbound Sales Development Representative \| Br; Employee Referral Program (Internal Referral  |
| ✅ ok | `baseline:freelancer-rss` | 20 | 200 | 14 | Automotive Business Rebrand; Website or App Development; Customer Support and Order Assistant |
| ✅ ok | `baseline:remotive` | 12 | 200 | 198 | Remote Office Assistant; Customer Service Representative; Inside Sales Contractor |

## precision-queries  <sub>ok 7 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `precision:wwr-all-other` | 412 | 200 | 38 | Formidable: General Counsel; Acera: DeFi Trader; Contra: Copy Writer |
| ✅ ok | `precision:jobicy-translation` | 50 | 200 | 294 | Marketing Demand Generation Manager, Europe; Head of Risk; English to Portuguese (Brazil) Linguist for P |
| ✅ ok | `precision:workingnomads-api` | 38 | 200 | 73 | Senior Magento Developer; Senior Vue Developer; Senior C++ Developer |
| ✅ ok | `precision:remoteok-writing` | 23 | 200 | 557 | Content Marketer; Business Operations & Admin Coordinator; Senior Software Developer |
| ✅ ok | `precision:remotive-translator` | 12 | 200 | 21 | Remote Office Assistant; Customer Service Representative; Inside Sales Contractor |
| ✅ ok | `precision:remotive-teacher` | 12 | 200 | 17 | Remote Office Assistant; Customer Service Representative; Inside Sales Contractor |
| ✅ ok | `precision:remotive-writer` | 12 | 200 | 12 | Remote Office Assistant; Customer Service Representative; Inside Sales Contractor |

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
| ❓ not_found | `themuse:writing-editing` | 0 | 404 | 46 | HTTP 404 |

## linkedin  <sub>ok 2 · empty 0 · blocked 1 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `linkedin:guest-arabic-linguist` | 10 | 200 | 432 | Arabic Linguist; Traducteur / Producteur de contenus en langue; Experte/Expertin (m/w/d) für die Informations |
| ✅ ok | `linkedin:guest-proofreader` | 10 | 200 | 472 | Document Review Specialist - 3rd Shift; Remote Proofreader; Credit Marketing &amp; Communications – Copy  |
| ⛔ blocked | `linkedin:guest-arabic-translator` | 0 | 429 | 64 | HTTP 429 |

## freelance  <sub>ok 4 · empty 0 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `freelancer:api-arabic` | 20 | 200 | 136 | AVEVA E3D Tank Farm Modeling; Legal Translation of Will; Literal French Book Translation Needed |
| ✅ ok | `freelancer:api-proofreading` | 20 | 200 | 119 | Creative Content Strategist & Reels Editor – ; Build Monday.com Media Workflow; Creative Marketing & Content Executive |
| ✅ ok | `workana:writing-translation` | 2 | 200 | 373 | Freelance Jobs; Writing &amp; Translation |
| ✅ ok | `pph:search-arabic` | 1 | 200 | 206 | Post Project |
| ⛔ blocked | `guru:arabic-translation` | 0 | 403 | 28 | HTTP 403 |
| ⛔ blocked | `truelancer:arabic` | 0 | 429 | 40 | HTTP 429 |

## ats-language-ai  <sub>ok 5 · empty 6 · blocked 0 · not_found 11 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `greenhouse:agency` | 820 | 200 | 137 | 3D Modeling & Python Specialist - Freelance A; Accounting Specialist - Freelance AI Trainer ; Actuarial Science Specialist - Freelance AI T |
| ✅ ok | `html:dataannotation` | 153 | 200 | 67 | Software EngineerCodingUp to $150+ / hr312 hi; GeneralistGeneralUp to $50 / hr452 hired rece; Data ScientistData &amp; MLUp to $150+ / hr92 |
| ✅ ok | `ashby:mercor` | 100 | 200 | 52 | Strategic Project Lead; Strategic Projects Lead, Deeptune; Administrative Generalist |
| ✅ ok | `greenhouse:turing` | 30 | 200 | 30 | AI Engagement Lead; AI Engagement Lead (Enterprise AI Daniel); Associate Research Partner, Frontier AI |
| ✅ ok | `greenhouse:labelbox` | 15 | 200 | 51 | Cyber Security Intern (contract) ; Director of Marketing; Forward Deployed Engineer, Enterprise Account |
| ⚪ empty | `ashby:deel` | 0 | 200 | 30 | 28 bytes, application/json |
| ⚪ empty | `workable:prolific` | 0 | 200 | 56 | 46 bytes, application/json |
| ⚪ empty | `workable:superannotate` | 0 | 200 | 74 | 53 bytes, application/json |
| ⚪ empty | `workable:toloka` | 0 | 200 | 53 | 46 bytes, application/json |
| ⚪ empty | `smartrecruiters:TELUSInternational` | 0 | 200 | 151 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:Welocalize` | 0 | 200 | 164 | 52 bytes, application/json |
| ❓ not_found | `greenhouse:joinhandshake` | 0 | 404 | 28 | HTTP 404 |
| ❓ not_found | `greenhouse:surgeai` | 0 | 404 | 26 | HTTP 404 |
| ❓ not_found | `ashby:surgeai` | 0 | 404 | 39 | HTTP 404 |
| ❓ not_found | `greenhouse:mercor` | 0 | 404 | 31 | HTTP 404 |
| ❓ not_found | `ashby:micro1` | 0 | 404 | 21 | HTTP 404 |
| ❓ not_found | `ashby:pareto` | 0 | 404 | 42 | HTTP 404 |
| ❓ not_found | `greenhouse:superannotate` | 0 | 404 | 24 | HTTP 404 |
| ❓ not_found | `greenhouse:clickworker` | 0 | 404 | 21 | HTTP 404 |
| ❓ not_found | `lever:welocalize` | 0 | 404 | 1341 | HTTP 404 |
| ❓ not_found | `greenhouse:welocalize` | 0 | 404 | 24 | HTTP 404 |
| ❓ not_found | `greenhouse:centific` | 0 | 404 | 26 | HTTP 404 |

## ats-lsp  <sub>ok 4 · empty 4 · blocked 1 · not_found 15 · needs_key 0 · error 2</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `smartrecruiters:KeywordsStudios` | 29 | 200 | 182 | Audio Director; Rendering Engineer; シニア3D背景アーティスト |
| ✅ ok | `smartrecruiters:TransPerfect` | 18 | 200 | 174 | Account Manager - Client Services; Spanish Quality Manager & Tester; Project Coordinator |
| ✅ ok | `html:tarjama-careers` | 5 | 200 | 116 | 07
Careers; Open on LinkedIn; View all open positions |
| ✅ ok | `html:torjoman-careers` | 2 | 200 | 304 | العربية; Careers |
| ⚪ empty | `smartrecruiters:Acolad` | 0 | 200 | 148 | 52 bytes, application/json |
| ⚪ empty | `html:transperfect-careers` | 0 | 200 | 61 | 5576 bytes, text/html |
| ⚪ empty | `smartrecruiters:Lionbridge` | 0 | 200 | 155 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:RWS` | 0 | 200 | 159 | 52 bytes, application/json |
| ⛔ blocked | `html:futuregroup-careers` | 0 | 202 | 203 | HTTP 202 + challenge page |
| ❓ not_found | `lever:unbabel` | 0 | 404 | 284 | HTTP 404 |
| ❓ not_found | `greenhouse:unbabel` | 0 | 404 | 23 | HTTP 404 |
| ❓ not_found | `lever:lilt` | 0 | 404 | 488 | HTTP 404 |
| ❓ not_found | `ashby:lilt` | 0 | 404 | 11 | HTTP 404 |
| ❓ not_found | `greenhouse:phrase` | 0 | 404 | 26 | HTTP 404 |
| ❓ not_found | `greenhouse:crowdin` | 0 | 404 | 24 | HTTP 404 |
| ❓ not_found | `lever:crowdin` | 0 | 404 | 266 | HTTP 404 |
| ❓ not_found | `greenhouse:keywordsstudios` | 0 | 404 | 24 | HTTP 404 |
| ❓ not_found | `greenhouse:acclaro` | 0 | 404 | 41 | HTTP 404 |
| ❓ not_found | `workable:argosmultilingual` | 0 | 404 | 61 | HTTP 404 |
| ❓ not_found | `workable:alconost` | 0 | 404 | 39 | HTTP 404 |
| ❓ not_found | `workable:straker` | 0 | 404 | 44 | HTTP 404 |
| ❓ not_found | `workable:getblend` | 0 | 404 | 45 | HTTP 404 |
| ❓ not_found | `greenhouse:languageline` | 0 | 404 | 28 | HTTP 404 |
| ❓ not_found | `greenhouse:propio` | 0 | 404 | 34 | HTTP 404 |
| 💥 error | `html:lionbridge-careers` | 0 |  | 146 | ClientResponseError: 400, message='Got more than 8190 bytes when reading: b"default-src \'self\' \'unsafe-inlin |
| 💥 error | `html:saudisoft-careers` | 0 |  | 15880 | timeout >15s |

## ats-edtech  <sub>ok 0 · empty 2 · blocked 0 · not_found 17 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ⚪ empty | `html:nagwa-careers` | 0 | 200 | 2444 | 166618 bytes, text/html |
| ⚪ empty | `html:almentor-careers` | 0 | 200 | 40 | 220903 bytes, text/html |
| ❓ not_found | `greenhouse:preply` | 0 | 404 | 23 | HTTP 404 |
| ❓ not_found | `lever:preply` | 0 | 404 | 66 | HTTP 404 |
| ❓ not_found | `greenhouse:babbel` | 0 | 404 | 25 | HTTP 404 |
| ❓ not_found | `teamtailor:babbel` | 0 | 404 | 285 | HTTP 404 |
| ❓ not_found | `greenhouse:busuu` | 0 | 404 | 25 | HTTP 404 |
| ❓ not_found | `recruitee:lingoda` | 0 | 404 | 118 | HTTP 404 |
| ❓ not_found | `teamtailor:lingoda` | 0 | 404 | 275 | HTTP 404 |
| ❓ not_found | `personio:lingoda` | 0 | 404 | 18 | HTTP 404 |
| ❓ not_found | `greenhouse:cambly` | 0 | 404 | 29 | HTTP 404 |
| ❓ not_found | `lever:cambly` | 0 | 404 | 70 | HTTP 404 |
| ❓ not_found | `recruitee:novakid` | 0 | 404 | 119 | HTTP 404 |
| ❓ not_found | `workable:novakid` | 0 | 404 | 34 | HTTP 404 |
| ❓ not_found | `greenhouse:openenglish` | 0 | 404 | 23 | HTTP 404 |
| ❓ not_found | `greenhouse:engoo` | 0 | 404 | 28 | HTTP 404 |
| ❓ not_found | `workable:abwaab` | 0 | 404 | 45 | HTTP 404 |
| ❓ not_found | `lever:noonacademy` | 0 | 404 | 78 | HTTP 404 |
| ❓ not_found | `html:edraak-careers` | 0 | 404 | 190 | HTTP 404 |

## ats-mena  <sub>ok 1 · empty 0 · blocked 0 · not_found 4 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `workable:tamatem` | 6 | 200 | 57 | Community & Support Intern - UAE Nationals; Freelance Marketing Artist: Video Editor, Mot; Freelance Marketing Artist: Video Editor, Mot |
| ❓ not_found | `lever:anghami` | 0 | 404 | 94 | HTTP 404 |
| ❓ not_found | `recruitee:tamatem` | 0 | 404 | 108 | HTTP 404 |
| ❓ not_found | `html:mawdoo3-careers` | 0 | 404 | 606 | HTTP 404 |
| ❓ not_found | `workable:sarwa` | 0 | 404 | 34 | HTTP 404 |

## remote-boards  <sub>ok 4 · empty 1 · blocked 3 · not_found 0 · needs_key 0 · error 1</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `json:remote1stjobs` | 16364 | 200 | 1719 | Lead Energy Trading & Risk Architect 12 month; Salesforce Technical Lead - 6 month FTC; CUSTOMER SUPPORT ASSOCIATE |
| ✅ ok | `html:remowork-arabic` | 504 | 200 | 528 | Jobs; Job Tracker; Browse Job Categories |
| ✅ ok | `rss:remotejobleads` | 16 | 200 | 623 | Veterans Service Officer; VA Eligibility Specialist; Passport Specialist |
| ✅ ok | `html:dailyremote` | 2 | 200 | 117 | Search jobs by job title; Job application tracker |
| ⚪ empty | `html:dynamitejobs` | 0 | 200 | 509 | 79792 bytes, text/html |
| ⛔ blocked | `rss:euremotejobs` | 0 | 202 | 611 | HTTP 202 + challenge page |
| ⛔ blocked | `html:jobgether` | 0 | 403 | 21 | HTTP 403 + challenge page |
| ⛔ blocked | `html:europeremotely` | 0 | 403 | 664 | HTTP 403 |
| 💥 error | `html:remote-co` | 0 |  | 15316 | timeout >15s |

## translation-boards  <sub>ok 1 · empty 1 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:translationdirectory` | 2 | 200 | 1517 | Need More Linguistic Jobs?; Do you work for these translation agencies?  |
| ⚪ empty | `html:gotranscript` | 0 | 200 | 95 | 394584 bytes, text/html |
| ⛔ blocked | `html:proz-translation-jobs` | 0 | 403 | 118 | HTTP 403 + challenge page |
| ⛔ blocked | `html:translatorscafe` | 0 | 403 | 216 | HTTP 403 |

## un-ngo  <sub>ok 3 · empty 0 · blocked 1 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:untalent-arabic` | 193 | 200 | 1029 | Openings; Search; UNHCR - UN High Commissioner for Refugees |
| ✅ ok | `html:impactpool-arabic` | 19 | 200 | 680 | Closing tomorrow:
TRANSLATOR, ARABIC


UNSMIL; Head of Arabic Language Department


Interpol; Closing today:
Interpreter (Arabic-French)


 |
| ✅ ok | `html:idealist-arabic` | 4 | 200 | 16 | Find a Job; Jobs; Find a Job |
| ⛔ blocked | `html:unjobs-translation` | 0 | 403 | 95 | HTTP 403 + challenge page |

## mena-boards  <sub>ok 3 · empty 0 · blocked 3 · not_found 1 · needs_key 0 · error 1</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:mostaql-writing-translation` | 9 | 200 | 388 | مشاريع أعمال; مشاريع برمجة; مشاريع ذكاء اصطناعي |
| ✅ ok | `html:tanqeeb-translator` | 7 | 200 | 342 | إدارة وظائفي; وظائف برواتب; صاحب عمل؟
                                    |
| ✅ ok | `html:akhtaboot-translator` | 3 | 200 | 1309 | Jobs in Jordan (62); Jobs in Saudi Arabia (7); Jobs in UAE (1) |
| ⛔ blocked | `html:bayt-translator` | 0 | 403 | 149 | HTTP 403 + challenge page |
| ⛔ blocked | `html:wuzzuf-translator` | 0 | 403 | 59 | HTTP 403 + challenge page |
| ⛔ blocked | `html:gulftalent-translator` | 0 | 403 | 30 | HTTP 403 + challenge page |
| ❓ not_found | `html:ureed-translation` | 0 | 404 | 1498 | HTTP 404 |
| 💥 error | `html:naukrigulf-translator` | 0 |  | 15182 | timeout >15s |

## academic-editing-watchers  <sub>ok 2 · empty 0 · blocked 0 · not_found 1 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `watch:cactus` | 18 | 200 | 1240 | Employer Brand Promise; Life at CACTUS; Open Positions |
| ✅ ok | `watch:scribbr` | 7 | 200 | 57 | Jobs; Jobs; Jobs |
| ❓ not_found | `watch:scribendi` | 0 | 404 | 252 | HTTP 404 |

## ats-new  <sub>ok 0 · empty 6 · blocked 0 · not_found 12 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ⚪ empty | `bamboohr:nagwa` | 0 | 200 | 337 | 46386 bytes, text/html |
| ⚪ empty | `bamboohr:abwaab` | 0 | 200 | 141 | 46386 bytes, text/html |
| ⚪ empty | `bamboohr:noonacademy` | 0 | 200 | 124 | 46386 bytes, text/html |
| ⚪ empty | `jobvite:telus` | 0 | 200 | 175 | 56447 bytes, text/html |
| ⚪ empty | `jobvite:concentrix` | 0 | 200 | 253 | 56447 bytes, text/html |
| ⚪ empty | `jobvite:teleperformance` | 0 | 200 | 148 | 56447 bytes, text/html |
| ❓ not_found | `breezy:tarjama` | 0 | 404 | 240 | HTTP 404 |
| ❓ not_found | `breezy:saudisoft` | 0 | 404 | 251 | HTTP 404 |
| ❓ not_found | `breezy:careem` | 0 | 404 | 246 | HTTP 404 |
| ❓ not_found | `pinpoint:edraak` | 0 | 404 | 329 | HTTP 404 |
| ❓ not_found | `pinpoint:almentor` | 0 | 404 | 320 | HTTP 404 |
| ❓ not_found | `pinpoint:baims` | 0 | 404 | 314 | HTTP 404 |
| ❓ not_found | `rippling:deel` | 0 | 404 | 314 | HTTP 404 |
| ❓ not_found | `rippling:remote` | 0 | 404 | 392 | HTTP 404 |
| ❓ not_found | `rippling:oyster` | 0 | 404 | 401 | HTTP 404 |
| ❓ not_found | `personio:appen` | 0 | 404 | 318 | HTTP 404 |
| ❓ not_found | `personio:centific` | 0 | 404 | 341 | HTTP 404 |
| ❓ not_found | `personio:surgeai` | 0 | 404 | 309 | HTTP 404 |

## Ready-to-paste config (only boards that answered with jobs)

```python
# GREENHOUSE_COMPANIES additions — 3 boards
    ("Invisible Technologies", "agency"),   # 820 jobs
    ("Labelbox / Alignerr", "labelbox"),   # 15 jobs
    ("Turing", "turing"),   # 30 jobs
```

```python
# ASHBY_COMPANIES additions — 1 boards
    ("Mercor", "mercor"),   # 100 jobs
```

```python
# WORKABLE_COMPANIES additions — 1 boards
    ("Tamatem Games", "tamatem"),   # 6 jobs
```

```python
# SMARTRECRUITERS_COMPANIES additions — 2 boards
    ("Keywords Studios", "KeywordsStudios"),   # 29 jobs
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

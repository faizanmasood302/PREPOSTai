# PREPOST project documentation v2.1

_Last updated 19 Dec 2026. Diagrams are drawn in Mermaid, which GitHub renders. The editable source document is [here](https://claude.ai/artifact/3XJLEvXz7WPRyo2RiPZjP9)._

PREPOST checks a short video before it is posted and returns a finished, trimmed and captioned version with the fixes ready to use. This document is the single reference for what is built, how, and how the project is run.

## 1 Document control

Version 2.1 applies an external engineering review of v2.0 (19 Dec 2026). It keeps the architecture, completes the scoring and reliability specification, re-baselines the schedule, and defines team roles and an AI agent harness. Version 2.0 applied the five-advisor council audit of v1.0. The document combines a project charter, a software requirements specification and a software design description, so a two-person team can keep one living document.

### Revision history

| Version | Date | Change | Status |
| --- | --- | --- | --- |
| 2.1 | 19 Dec 2026 | External review applied: full scoring calculation, one platform per review, cache key and credit reservation, worker recovery, silence-only trim with safeguards, 60 s upload limit, deletion of derived data, model fallback named, schedule re-baselined to a 28 Feb launch, roles and AI agent harness defined; library details checked against current docs | Draft for review |
| 2.0 | 19 Dec 2026 | Council audit applied: paid concierge test before code, narrower MVP, capacity re-baselined, YouTube pre-publish feedback added, verdict-first output, auto-trim, version lineage and enquiry outcomes, credit pricing | Superseded |
| 1.0 | 15 Dec 2026 | Full project documentation | Superseded |
| 0.1–0.3 | 15 Dec 2026 | Idea review, market audit, architecture draft, global repositioning | Superseded |

### Approvals

| Role | Responsibility | Sign-off |
| --- | --- | --- |
| Product owner | Scope, priorities, pricing, gate decisions | Pending |
| Technical lead | Architecture, model selection, quality gates | Pending |

### Standards this document follows

| Standard | What it governs here | Where |
| --- | --- | --- |
| ISO/IEC/IEEE 29148 (requirements engineering) | Each requirement is singular, verifiable and traceable, with an ID, a “shall” statement, priority, release, verification method and source | §6 |
| IEEE 1016 (software design descriptions) | Design viewpoints: context, composition, logical (data), interaction, state, interface and deployment, plus design rationale | §7 |
| arc42 (architecture documentation) | Context and scope, solution strategy, building blocks, runtime, deployment, cross-cutting concepts, architecture decisions, quality scenarios, risks and glossary | §7, §12, §16 |
| PMBOK-style charter and plan | Objectives, scope, stakeholders, WBS, schedule, gates, RACI | §3, §10 |

### Conventions

- Requirement priority uses MoSCoW: Must, Should, Could, Won’t.
- Verification methods follow 29148: Test (T), Demonstration (D), Inspection (I), Analysis (A).
- Money is in US dollars unless stated. Third-party prices were checked in December 2026 and are estimates until measured.
- Releases: Concierge (manual, weeks 1–2), MVP (weeks 3–7), Paid launch (week 10, 28 Feb 2027), v1.1 and later.

## 2 Executive summary

PREPOST helps local businesses post better short videos. The owner uploads a draft and gets back a clear verdict, three specific fixes, a new opening line and a trimmed, captioned video ready to post. We first prove that owners will pay for this by selling it by hand for two weeks. We build the product only if they do.

| Measure | Value |
| --- | --- |
| Paid launch | 28 Feb 2027, with go/no-go gates on 3 Jan and 7 Feb |
| Build effort | 42.5 person-days against 56 available (76%) |
| Variable cost per review | About $0.065 for a 30 s draft, about $0.072 at the 60 s limit (estimates, measured in week 3) |
| Break-even | About 6 Business accounts at full use cover $120 a month of fixed costs |
| First market | Local businesses posting in Roman Urdu + English (Pakistan); a second language only after it passes the language gate |

### Key decisions

1. **Promise:** “Know what to fix before you post, and get the fixed file back.” The result separates what PREPOST applied automatically (trim, captions), what the owner can do in an edit (new hook, offer) and what needs new footage. We never predict virality.
2. **Output first, score second:** a Post / Fix first / Re-shoot verdict leads; the 0–100 score is computed in code from a fully specified rubric (§7.6).
3. **A finished file:** silence is trimmed with safeguards and captions are burned in. Cutting visual “dead time” waits until it is proven on real clips.
4. **Validate before building:** a paid concierge test (weeks 1–2) must pass Gate A before any product code is written.
5. **One segment, one language mix, one platform per review:** local businesses, Roman Urdu + English. Each review targets one platform and gets its own score.
6. **Reliable by design:** credits are reserved atomically before a job is queued; caching uses every input that changes the result; the worker resumes safely after a crash.
7. **One model call, a named fallback:** Gemini 3.8 Flash observes the video; GPT-6.3 Astra is the costlier fallback behind the same interface. Code measures and decides.
8. **Agents for engineering, people for decisions:** four supervised coding agents with a shared harness build the product; product, pricing, scoring labels and gate decisions stay human (§10.4).

### What changed from v1.0

| Area | v1.0 | v2.0 |
| --- | --- | --- |
| First step | One-week model bake-off | Two-week paid concierge test |
| Capacity | 80 person-days (5-day weeks) | 56 person-days for the build over 8 weeks (3.5 days per person per week) |
| Scope | 3 personas, 3 platforms, every language, agency mode, deep review | 1 segment, 1 language mix; the rest moves to v1.1+ |
| Output | 0–100 score | Verdict, then score; auto-trim and captions are Musts |
| Outcomes | Views, saves, shares | Plus DMs, calls and bookings; fixes linked to versions |
| Market | YouTube native check treated as a future risk | YouTube Shorts “Get feedback” is a live competitor |
| Pricing | $9 / $29 / $99 subscriptions | Credit packs plus one Business plan |

### What changed in v2.1

| Area | v2.0 | v2.1 |
| --- | --- | --- |
| Launch | 14 Feb 2027 at 88% load | 28 Feb 2027 at 76% load; the extra work below added 5.5 person-days |
| Scoring | Weights and judgements only | Full calculation: check values, missing evidence, critical overrides, one score per platform |
| Platforms | Several per check | One per review; a second platform is a second review |
| Cache | File hash + rubric version | Key over every input that changes the result, scoped to the workspace |
| Credits | Deducted on completion | Reserved atomically at queue time, charged on completion, released on failure |
| Trimming | Silence and dead time | Silence only, with safeguards; dead time later |
| Upload limit | 90 s | 60 s |
| Model fallback | None named | GPT-6.3 Astra behind the same adapter, with a contract test |
| Outcome follow-up | Automated reminder | Manual WhatsApp follow-up; 250 reviews needed for 100 outcomes |
| Team | Two founders | Defined roles, outside reviewers, and four supervised coding agents with a harness |

## 3 Project charter

### 3.1 Problem statement

Small businesses post short videos that underperform for fixable reasons: a slow opening, no on-screen text, dead time, an unclear message, or no offer or call to action. Free platform tools now point out some of these problems, but the owner still has to re-edit the video and write the copy. Most tools are built English-first, while many owners post in a mix of languages.

### 3.2 Vision

Know what to fix before you post, and get the fixed file back in the language your customers speak.

### 3.3 Objectives (SMART)

| ID | Objective | Measure | Target date |
| --- | --- | --- | --- |
| O1 | Prove owners pay for pre-post fixes | Concierge test: ≥ 5 of 20 businesses pay, ≥ 5 post the fixed version, outcome-logging rate measured | 3 Jan 2027 |
| O2 | Prove the engine matches outside experts | Verdict matches two paid outside editors on ≥ 80% of 30 drafts; three independent runs of the same file vary ≤ 3 points; 60 s review cost ≤ $0.08 | 10 Jan 2027 |
| O3 | Ship the MVP to pilot users | 20 accounts process drafts end to end, p95 ≤ 2 minutes; ≥ 40% run a second review; auto-trim approved on ≥ 90% of pilot videos | 7 Feb 2027 |
| O4 | Launch paid | 10 paying accounts, at least 5 of them strangers; no billing error in a concurrency test | 28 Feb 2027 |
| O5 | Start the outcome dataset | ≥ 250 reviews, of which ≥ 100 have 7-day results including enquiries | 31 Mar 2027 |

### 3.4 Scope

| In scope (Concierge to paid launch) | Out of scope (this plan) |
| --- | --- |
| Upload a draft from the phone (PWA) and choose the platform | Virality probability or guaranteed growth |
| Verdict, 0–100 score over 7 criteria, 3 timestamped fixes | Scraping or downloading videos from links |
| 3 new hooks, a caption and hashtags in Roman Urdu + English | Auto-posting to social platforms |
| Automatic trim of silence and dead time; burned-in captions | Fully AI-generated videos and avatars |
| Re-check of the fixed version, linked to its draft | Native mobile apps |
| Outcome log: views, DMs, calls, bookings | Agency mode, white-label reports (v1.1) |
| Credit packs, one Business plan, consent and data deletion | Script generator, deep review, other languages (v1.1+) |

### 3.5 Stakeholders

| Stakeholder | Interest | Influence | Engagement |
| --- | --- | --- | --- |
| Founding team (2) | Product success, revenue | High | Daily |
| Pilot businesses (20) | More enquiries, time saved | High | Every review; weekly check-in |
| Outside editors (2, paid) | Fair pay for scoring | Medium | Golden set in week 3; monthly re-check |
| People filmed in drafts | Consent, privacy | Medium | Consent captured by the uploader |
| Model and platform providers | API usage, terms compliance | Medium | Monitor terms and prices |
| Merchant of record | Compliant sales | High for launch | Application in week 1 |

### 3.6 Assumptions, constraints and dependencies

| Type | Statement | How it is checked |
| --- | --- | --- |
| Assumption | Each founder gives about 30 hours a week (3.5 effective days); holiday weeks give half | Weekly burn-down |
| Assumption | Owners will pay a small fee for a done-for-them fix | Gate A |
| Assumption | Owners will log results a week after posting | Logging rate in the concierge test; ≥ 40% to rely on it |
| Assumption | Owners will use a web upload step instead of posting straight from CapCut or Edits | Concierge and MVP pilot behaviour |
| Assumption | Model prices stay within 2× of December 2026 levels | Cost per review tracked per job |
| Constraint | Card billing needs a registered company and a merchant of record that accepts a Pakistan seller | Applications filed in week 1, with a backup provider |
| Constraint | Platform terms forbid scraping; drafts and results come from the user | Design (ADR-01) |
| Constraint | Gemini 3.8 Flash’s introductory price ends 31 Dec 2026; plans use the 2027 rate | Pricing model |
| Dependency | Gemini API, a speech-to-text API, Supabase, Vercel, a merchant of record | Provider-neutral interfaces |

## 4 Market and competitive analysis

Pre-post feedback is no longer a gap. YouTube and Instagram now give it away free, at least in the US. PREPOST competes on what they don’t do: return a finished file, check one video for every platform, and write copy in mixed languages.

### 4.1 Competitors

| Product | Input | What it does | Price (Dec 2026) |
| --- | --- | --- | --- |
| [YouTube Shorts “Get feedback”](https://www.searchenginejournal.com/youtube-gives-you-feedback-on-shorts-before-publishing/589088/) | Draft in the Shorts upload flow | Reviews the hook, pacing and more before publishing; suggests changes, edits nothing | Free; expanding to all US creators over 18 |
| [YouTube Ask Studio draft feedback](https://techcrunch.com/2026/09/23/youtube-releases-new-ai-features-for-creators-within-its-studio-app/) | Unpublished long video | Notes on pacing, structure and storytelling | Free |
| [Instagram Edits assistant](https://nowbam.com/new-instagram-edits-assistant-gives-personalized-feedback-on-your-reels/) | Own account data | Explains performance; suggests ideas, hooks, captions and scripts | Free with a daily limit; US since 30 Sep 2026 |
| [TikTok Symphony](https://ads.tiktok.com/business/en/blog/tiktok-symphony-ai-creative-suite) | Brief or product | Generates ad videos for advertisers | Part of TikTok for Business |
| Reelyze | Upload before posting | Frame-by-frame checks, competitors | $19 / $49 / $149 a month (v1.0 scan) |
| TikAlyzer | Upload or link | 0–100 viral score, swipe-away points | $9.99–$49.99 a month (v1.0 scan) |
| VideoToTextAI, VidScore AI, ViralRadar, Colecta.ai | Link or upload | Hook scores, pre-post analysis, rubrics | Free to about $20 a month (v1.0 scan) |

### 4.2 What the market tells us

- **A score is free.** Platforms give one away, and third-party tools charge $10–20 for one.
- **Platforms advise; nobody delivers the fix.** Every tool above leaves the re-edit and the copywriting to the user.
- **Each platform checks only its own videos,** while a business usually posts the same video to two or three platforms.
- **The native tools launched in the US and in English.** Mixed-language owners in South Asia and the Gulf are served last.
- **Local businesses measure success in enquiries, not views.** No tool above tracks DMs, calls or bookings.

### 4.3 Positioning and unique selling points

| USP | What the customer gets | Why it is hard to copy |
| --- | --- | --- |
| The fixed file, not advice | A trimmed, captioned video plus a new hook and caption | Needs a rendering pipeline; platform assistants are built to advise only |
| Your customers’ language | Hooks, captions and subtitles that read naturally in Roman Urdu + English, then Arabic + English | Needs a native-reviewed evaluation set that US-first tools have no reason to build |
| One check, every platform | Safe zones and length rules for Reels, TikTok and Shorts in one review | No platform will check a video for its rivals |
| Fix-to-enquiry data | Over time, which fixes brought customers for businesses like yours | Requires seeing the draft, the applied fix and the enquiries; it is a moat only if owners log results |

Claims we will not make: “predicts virality”, “guaranteed growth”, “learns your account” (until there are 200 or more outcomes).

## 5 Users and personas

The MVP serves one buyer, the local business owner. The other two personas are kept because they shape later releases, but nothing in the MVP is built only for them.

| Persona | Who | Needs | Pays for | Release |
| --- | --- | --- | --- | --- |
| A · Business owner (primary) | Runs a clinic, salon, shop or restaurant; films on a phone between customers; posts in Roman Urdu + English | A quick answer before posting, the fix done for them, more enquiries | Trimmed and captioned files, new hooks, re-checks | MVP |
| B · Social media manager | Manages 5–20 client accounts; reviews dozens of drafts a week; must justify changes to clients | Fast QA, consistent standards, client approval | Per-brand pricing, client-approval link, white-label reports | v1.1 |
| C · New creator | Few views, little budget, mixed languages | What to film, how to open | Free tier; may buy a credit pack | MVP free tier only |

### 5.1 Core journey (Persona A)

1. **Film** the reel on the phone as usual.
2. **Upload** the draft from the phone’s gallery or share sheet to the PREPOST web app, and pick one platform.
3. **Read the verdict** within 2 minutes: Post, Fix first or Re-shoot, with the three most important fixes and their timestamps, each marked as applied automatically, do it in an edit, or needs new footage.
4. **Take the fixed file:** download the trimmed, captioned video, and copy the new hook, caption and hashtags.
5. **Re-check (optional):** upload the re-shot or edited version. It links to the draft, and the score difference is shown.
6. **Post** on the platform as usual.
7. **Log results** after 7 days, when a founder follows up on WhatsApp (manual in the MVP): views, plus DMs, calls or bookings.

### 5.2 Concierge journey (weeks 1–2, no product)

The owner sends the draft on WhatsApp. A founder runs the review in a notebook (Gemini plus the rubric), trims and captions the video by hand or with a script, and sends back the verdict, the fixes and the file within 24 hours. Payment is by bank transfer or mobile wallet. A follow-up message 7 days later asks for results.

## 6 Requirements specification

The MVP has 14 Must requirements, all serving one loop: upload, verdict, fixes, fixed file, re-check, outcome. Requirements follow ISO/IEC/IEEE 29148. Each one is a single “shall” statement with a priority, a release, a verification method (T test, D demonstration, I inspection, A analysis) and the objective it traces to.

### 6.1 Functional requirements

| ID | Requirement | Priority | Release | Verify | Traces to |
| --- | --- | --- | --- | --- | --- |
| FR-01 | The system shall let a user sign in with Google or an email one-time code. | Must | MVP | T | O3 |
| FR-02 | The system shall let a user create a brand with niche, language mix and target platforms. | Must | MVP | T | O3 |
| FR-03 | The system shall accept MP4 or MOV drafts up to 60 s and 150 MB by resumable upload from a mobile browser, including the phone’s share sheet, and reject other files after an ffprobe check. | Must | MVP | T | O3 |
| FR-04 | The system shall record the uploader’s confirmation of rights and consent for the people shown before any analysis starts. | Must | MVP | D | O3 |
| FR-05 | The system shall analyse each review for exactly one target platform (Reels, TikTok or Shorts); a second platform is a separate review with its own score. | Must | MVP | T | O3 |
| FR-06 | The system shall return a verdict of Post, Fix first or Re-shoot, using the rules in §7.6. | Must | MVP | T | O2 |
| FR-07 | The system shall return a 0–100 score computed by the calculation in §7.6, with a breakdown over seven criteria and any criterion without evidence marked “not checked”. | Must | MVP | T | O2 |
| FR-08 | The system shall list the three highest-impact fixes, each with a timestamp, the problem, the fix, and whether it was applied automatically, can be done in an edit, or needs new footage. | Must | MVP | T | O3 |
| FR-09 | The system shall write three alternative hooks, a caption and hashtags in the brand’s language mix. | Must | MVP | D | O3 |
| FR-10 | The system shall render a version with silences longer than 1.2 s shortened, never cutting inside detected speech, keeping the original file unchanged, and letting the user switch trimming off. | Must | MVP | T | O3 |
| FR-11 | The system shall burn captions in the brand’s language into the platform’s safe zone. | Must | MVP | T | O3 |
| FR-12 | The system shall accept a re-check upload linked to its parent draft and show the score difference for the same platform. | Must | MVP | T | O5 |
| FR-13 | The system shall record, for each fix, whether the user applied it. | Must | MVP | T | O5 |
| FR-14 | The system shall provide a form for 7-day results (views, DMs, calls, bookings) for each posted video; follow-up messages are sent manually in the MVP. | Must | MVP | T | O5 |
| FR-15 | The system shall sell credit packs and a Business plan through a merchant of record, reserve one credit atomically when a review is queued, charge it on completion, and release it on failure or rejection. | Must | Paid launch | T | O4 |
| FR-16 | The system shall let an account owner export all data and delete the account, including linked versions, transcripts and renders. | Must | Paid launch | T | O4 |
| FR-17 | The system shall give admins usage, cost per workspace and flagged content. | Should | Paid launch | D | O4 |
| FR-18 | The system shall generate a script and shot list from a topic. | Could | v1.1 | D | — |
| FR-19 | The system shall support several brands per workspace, member roles and a client-approval link. | Should | v1.1 | T | — |
| FR-20 | The system shall export a white-label PDF review. | Could | v1.1 | D | — |
| FR-21 | The system shall offer a deep review using a second video model. | Could | v1.1 | A | — |
| FR-22 | The system shall post videos to social platforms automatically. | Won't | Not planned | — | — |

### 6.2 Non-functional requirements

| ID | Quality attribute (ISO 25010) | Requirement | Target | Verify |
| --- | --- | --- | --- | --- |
| NFR-01 | Performance efficiency | End-to-end time for a 60 s review (the upload limit) | p95 ≤ 120 s at 20 concurrent reviews | T |
| NFR-02 | Performance efficiency | Upload and result pages on a mid-range phone over 4G | LCP ≤ 2.5 s | T |
| NFR-03 | Reliability | Availability of web app and API; job durability | ≥ 99% monthly in MVP; no accepted job lost | A |
| NFR-04 | Capacity | Load handled without redesign | 300 reviews a day; workers scale out | T |
| NFR-05 | Reliability | Same file analysed 3 times | Three independent runs, cache bypassed, vary ≤ 3 points and give the same verdict | T |
| NFR-06 | Functional correctness | Verdict agreement with two outside editors on the golden set | ≥ 80% | A |
| NFR-07 | Cost | Variable cost of one review | ≤ $0.08; alert at $0.12 | A |
| NFR-08 | Security | Application security baseline | OWASP ASVS level 1; row-level security on all tables; TLS everywhere | I |
| NFR-09 | Privacy | Raw video retention and data requests | Raw video, transcripts and renders deleted 14 days after the last review unless the user opts in to 90 days; export or erase within 30 days | T |
| NFR-10 | Usability | First review without help | 4 of 5 pilot owners complete it unaided | D |
| NFR-11 | Portability (language) | Interface and outputs | Interface in English and Urdu; all strings externalised; outputs in the brand’s language mix | I |
| NFR-12 | Maintainability | Observability of model calls and jobs | Every call traced with tokens and cost; failed-job alert within 5 minutes | D |
| NFR-13 | Maintainability | Scoring code and prompts | Rubric and prompts versioned; ≥ 70% unit-test coverage on scoring code | I |

### 6.3 Key user stories and acceptance criteria

**US-01 Pre-post check.** As a business owner, I want to check my draft before posting so that I fix problems while I still can. *Given* a signed-in owner with credits and a 45 s MP4 in Roman Urdu + English, *when* they upload it from the phone and choose Reels, *then* within 2 minutes they see a verdict, three timestamped fixes, three hooks and a download link for the trimmed, captioned file.

**US-02 Re-check.** As a business owner, I want to see whether my fixed version is better. *Given* a reviewed draft, *when* the owner uploads a new version from the draft’s page, *then* it is stored with `parent_version_id`, scored with the same rubric version, and shown with the score difference and the fixes marked applied.

**US-03 Repeatable result.** As an owner, I want the same video to get the same result. *Given* a file already analysed under rubric v2, *when* the identical file is uploaded again in the same workspace, for the same platform and brand settings, *then* the cached result is returned, no model call is made and no credit is used.

**US-04 Fair billing.** As a user, I want failed jobs not to cost me. *Given* a job that fails after three attempts, *when* it is marked failed, *then* the user is told why, the reserved credit is released and no partial result is shown. Two reviews started at once with one credit left queue exactly one job.

### 6.4 Traceability

| Objective | Requirements | Gate |
| --- | --- | --- |
| O1 Owners pay | None: the manual concierge process (§5.2) | A, 3 Jan |
| O2 Engine matches experts | FR-06, FR-07, NFR-05, NFR-06 | M2, 10 Jan |
| O3 MVP shipped | FR-01 to FR-11, NFR-01, NFR-02, NFR-10 | B, 7 Feb |
| O4 Paid launch | FR-15 to FR-17, NFR-07, NFR-08, NFR-09 | C, 28 Feb |
| O5 Outcome dataset | FR-12, FR-13, FR-14 | 31 Mar |

## 7 System design

PREPOST is a web app plus one queue-fed video worker. Code measures the video and computes every score and verdict, AI models only describe, judge and write, and FFmpeg produces the fixed file. The design follows IEEE 1016 viewpoints in arc42 order: context, strategy, building blocks, runtime, states, scoring, data, interfaces, deployment, cross-cutting concepts, decisions and quality scenarios.

### 7.1 Context and scope

| Neighbour | Interface | Data exchanged |
| --- | --- | --- |
| Business owner (phone browser) | HTTPS, PWA share target | Drafts in; verdict, fixes, fixed file, outcome forms out |
| Gemini API (Google) | HTTPS, paid tier | Video file and measurements in; observations, judgements and copy as JSON out |
| Speech-to-text API | HTTPS | Audio in; words with timestamps out |
| Merchant of record | Checkout overlay, signed webhooks | Purchases, subscriptions, refunds |
| Email service | HTTPS | Sign-in codes, “result ready”, 7-day reminders |
| Social platforms | None: the user posts manually | Nothing (no scraping, no auto-posting) |

### 7.2 Solution strategy

1. **Measure before judging.** Anything code can measure (cuts, silence, loudness, time to first word, text position, aspect ratio) is measured, not asked of a model.
2. **Models describe and judge; code decides.** The score and the verdict are always computed in code from typed answers.
3. **Deliver the fix where code can.** Trimming and captions are deterministic FFmpeg steps, not AI generation.
4. **Provider-neutral.** Every model sits behind two internal calls, `observe` and `write`, so a provider can change without touching the pipeline.
5. **Reproducible.** Every result stores the rubric version, model IDs and raw measurements, so it can be recomputed.
6. **Asynchronous by default.** Video work runs in a queue-fed worker; the web app never blocks on it.
7. **Least data.** Raw video is deleted 14 days after the last review unless the owner opts in to 90 days; measurements and scores are kept.

### 7.3 Building blocks

```mermaid
flowchart TB
    owner["Business owner<br/><small>phone browser (PWA), uploads drafts</small>"]
    web["Web app<br/><small>Next.js PWA on Vercel<br/>credits, consent, API</small>"]
    mor["Merchant of record<br/><small>checkout, webhooks, credit grants</small>"]
    owner <--> web
    web <--> mor

    subgraph supabase["Supabase (managed platform)"]
        direction LR
        auth["Auth<br/><small>Google, email code</small>"]
        pg["Postgres + RLS<br/><small>versions, outcomes</small>"]
        storage["Storage<br/><small>drafts, fixed files</small>"]
        queues["Queues (pgmq)<br/><small>review jobs, retries</small>"]
    end
    web -- "rows, signed URLs, jobs" --> supabase

    subgraph worker["Video worker (Python container, scales out)"]
        direction LR
        measure["Measure<br/><small>FFmpeg, scenes, OCR, speech</small>"]
        observe["Observe<br/><small>Gemini call: facts, answers</small>"]
        score["Score<br/><small>code: total, verdict, fixes</small>"]
        write["Write<br/><small>Gemini call: hooks, caption</small>"]
        render["Render<br/><small>FFmpeg: trim, burn captions</small>"]
        measure --> observe --> score --> write --> render
    end
    queues -- job --> worker
    worker -- "results, fixed file" --> storage

    stt["Speech-to-text API<br/><small>words with timestamps</small>"]
    gemini["Gemini 3.8 Flash API<br/><small>paid tier, via gateway</small>"]
    measure --> stt
    observe --> gemini
    write --> gemini

    classDef main fill:#d97757,fill-opacity:0.15,stroke:#d97757,stroke-width:2px
    class score main
```

*Diagram: Code decides; AI models only describe and write (building blocks · web app, Supabase, worker stages, external APIs)*

Drafts go straight from the phone to storage through a signed URL. The web app only checks credits and consent and queues the job. The worker writes results and the fixed file back, and they reach the phone over realtime.

| Building block | Responsibility | Technology | Scales by |
| --- | --- | --- | --- |
| Web app | Screens, API routes, auth checks, credits, consent | Next.js PWA on Vercel | Serverless, automatic |
| Auth | Sign-in, sessions | Supabase Auth | Managed |
| Database | All records, row-level security, realtime updates | Supabase Postgres | Compute tier |
| Object storage | Drafts, fixed files; signed URLs | Supabase Storage | Managed |
| Queue | Durable jobs with retries and visibility timeout | Supabase Queues (pgmq) | Managed |
| Video worker | Measure, transcribe, observe, score, write, render | Python 3.12, FFmpeg, PySceneDetect, OCR | More containers |
| Model gateway | One interface to model providers; tracing and cost per call | Internal module in the worker | With the worker |
| Billing adapter | Checkout, credit grants, webhooks | Merchant of record (Paddle or backup) | Managed |

### 7.4 Runtime view: a standard review

```mermaid
sequenceDiagram
    autonumber
    participant O as Owner
    participant W as Web app
    participant D as Database
    participant S as Storage
    participant Q as Queue
    participant K as Worker
    participant G as Gemini
    O->>W: request upload
    W-->>O: signed URL
    O->>S: upload draft
    O->>W: analyze
    W->>D: check cache key
    W->>Q: reserve, enqueue
    Q->>K: deliver job
    K->>S: fetch draft
    K->>K: measure (code)
    K->>G: observe + judge
    K->>K: score, verdict
    K->>G: write copy
    K->>S: save fixed file
    K->>D: save results
    D-->>O: result ready
```

*Diagram: Uploads skip the web app; the worker does all the slow work (standard review · 15 messages from upload to result)*

If the cache key (file hash, platform, brand language, rubric, prompt, model and processing versions) matches a stored result in the same workspace, the web app returns it at step 5 and nothing is queued. The worker measures the video before the first Gemini call, and code computes the score and verdict between the two model calls. The result reaches the phone through realtime.

### 7.5 Job states

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Queued
    Queued --> Completed: cached (same file)
    state "Processing stages" as Processing {
        direction LR
        Measuring --> Observing
        Observing --> Scoring
        Scoring --> Writing
        Writing --> Rendering
    }
    Queued --> Measuring
    Rendering --> Completed
    Queued --> Rejected: unsafe content
    Processing --> Retrying: any stage error
    Retrying --> Processing: resume at failed stage
    Retrying --> Failed: 3rd failure
    Retrying: Retrying (backoff, 3 tries)
    Failed: Failed (credit refunded, owner told why)
    Completed --> [*]
    Rejected --> [*]
    Failed --> [*]
```

*Diagram: Failed stages retry where they stopped; a third failure refunds the credit (job states · 6 processing stages, retry, fail, reject, cache)*

Each stage saves its output before it acknowledges, so a retry resumes at the stage that failed instead of starting over. A credit is reserved when the job is queued, charged only when it reaches Completed, and released on Failed or Rejected.

### 7.6 Scoring engine and verdict

The score is built in four layers, and only layer 2 uses AI. Rubric v2 adds an Offer and call-to-action criterion for business owners, and lowers visual quality to 5 points.

| Layer | Runs on | Output |
| --- | --- | --- |
| 1 Measure | FFmpeg, PySceneDetect, OCR, speech-to-text | Numbers: duration, cuts per second, loudness, silence ratio, time to first word, text and safe-zone checks, aspect ratio |
| 2 Observe and judge | One Gemini 3.8 Flash call with the video and layer-1 numbers | Schema-checked JSON: timestamped facts, and a yes / partly / no answer with evidence for each criterion |
| 3 Score and verdict | Code | Weighted total, verdict, top three fixes ranked by points lost |
| 4 Write | One Gemini text call | Three hooks, a caption and hashtags in the brand’s language mix |

| Criterion | Weight | Measured by code | Judged by model | Critical when |
| --- | --- | --- | --- | --- |
| Hook (0–3 s) | 25 | Time to first word, text in first frame, motion in first second | Is there a reason to keep watching? | No speech, text or motion in the first 3 s |
| Retention and pacing | 20 | Cuts per second, longest gap without a cut or speech, silence ratio | Does any part drag? | A gap longer than 4 s |
| Clarity of message | 15 | — | Can the point be said in one sentence? | — |
| Offer and call to action | 15 | Text or speech in the last 3 s | Is there an offer and a way to contact (DM, call, visit)? | No offer or contact route anywhere |
| On-screen text | 10 | Presence, platform safe zone, size | Readable and in sync with speech? | — |
| Audio | 10 | Loudness (EBU R128), clipping, silence ratio | Voice clear over music? | Speech inaudible |
| Visual quality | 5 | Resolution, aspect ratio, black frames | Lighting, framing, stability | Wrong aspect ratio for the platform |

**Verdict rules (starting values, set on the golden set in week 3):**

- **Post:** score ≥ 75 and no critical issue.
- **Fix first:** score 50–74, or any critical issue that the trim, the captions or a new hook can fix.
- **Re-shoot:** score below 50, or a critical issue that needs new footage (inaudible speech, wrong aspect ratio, no hook motion or speech at all).

Weights stay fixed until there are at least 200 logged outcomes. They are then reviewed against enquiries, not views, comparing videos within the same account. A criterion without evidence is marked “not checked”, never guessed.

**Scoring calculation (rubric v2.1).** Every step is code, so the same inputs always give the same score.

1. **Checks.** Each criterion has one to three checks: code measurements against thresholds, and model judgements. Every check resolves to pass = 1.0, partly = 0.5 or fail = 0.0. A model’s yes / partly / no maps to the same values. Thresholds live in the versioned rubric file, for example time to first word ≤ 1.5 s pass, ≤ 3 s partly, more fail.
2. **Criterion score** = weight × the mean of its checks. For example, Hook: first word at 1.2 s (1.0), no text in the first frame (0.0), model says partly (0.5) gives 25 × 0.5 = 12.5.
3. **Missing evidence.** A check without evidence is “not checked” and leaves the mean. If a whole criterion is not checked, its weight is removed and the total is rescaled to 100 (score = points earned ÷ weight checked × 100). The result is labelled “partial” and the verdict cannot be Post.
4. **Critical issues** are evaluated separately. They override the verdict, never the score, so a high score with a critical issue still shows Fix first or Re-shoot.
5. **One platform per review.** Platform rules (safe zone, length, aspect ratio) change only the code checks. Each platform gets its own score; there is no combined score.
6. **Rounding and storage.** The total is rounded to a whole number and stored with the rubric version, every check value and every input, so it can be recomputed.

### 7.7 Model strategy

| Role | Model | Price | Estimated cost per review (30 s / 60 s) |
| --- | --- | --- | --- |
| Observe and judge (video) | [Gemini 3.8 Flash](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/3-8-flash) | [$1.50 in / $7.50 out per 1M tokens from 1 Jan 2027](https://apidog.com/jp/blog/gemini-3-8-flash-pricing) | $0.047 / $0.051 (6,000–8,700 in; up to 5,000 out including thinking) |
| Write (text) | Gemini 3.8 Flash | Same | $0.014 (2,000 in; 1,500 out) |
| Speech to text | Managed API chosen in week 3 (Soniox, Azure, or self-hosted Whisper) | [About $0.10 per hour for Soniox](https://soniox.com/speech-to-text/urdu) | Under $0.002 |
| Fallback observer | GPT-6.3 Astra through the same `observe` adapter | $8 in / $40 out per 1M | Unmeasured; used only when Gemini is down |
| Bake-off challenger only | [Jev](https://developers.cloudflare.com/ai/models/typesafe/jev/) as judge on layer-2 JSON | $0.042 per 1M input | Under $0.001 |

Video costs about [70 tokens per frame plus 25 per second of audio](https://ai.google.dev/gemini-api/docs/media-resolution?hl=en) at Gemini’s default resolution, so a 60 s draft is about 5,700 input tokens before the prompt. Thinking tokens are billed as output, so each call sets a thinking budget through the SDK’s `thinking_config`. Responses are requested as JSON with `response_json_schema` and validated before scoring ([google-genai SDK](https://github.com/googleapis/python-genai)). Only paid API tiers are used, so customer videos are not used to train provider models. A gateway makes switching providers easy, but it doesn’t guarantee a working alternative. That is why Astra is wired in as a tested fallback, and intake pauses with a notice if both are unavailable.

### 7.8 Data model

```mermaid
erDiagram
    workspaces ||--o{ members : has
    workspaces ||--o{ credit_ledger : records
    workspaces ||--o{ brands : owns
    brands ||--o{ videos : has
    videos ||--o{ videos : "parent_version_id"
    videos ||--|| consents : "1-1"
    videos ||--o{ jobs : runs
    videos ||--o{ analyses : gets
    videos ||--o{ outcomes : logs
    jobs ||--o{ credit_ledger : "holds credit"
    analyses ||--o{ fixes : lists
    analyses ||--o{ renders : produces

    workspaces {
        uuid id PK
        text name
        text plan
        int credits_balance
    }
    members {
        uuid workspace_id FK
        uuid user_id FK
        text role "owner, editor, viewer"
        timestamptz created_at
    }
    credit_ledger {
        uuid workspace_id FK
        uuid job_id FK
        int delta
        text reason
        text status "held, charged, freed"
    }
    brands {
        uuid id PK
        uuid workspace_id FK
        text niche
        text language_mix
        text_array platforms
    }
    videos {
        uuid id PK
        uuid brand_id FK
        uuid parent_version_id FK "new in v2"
        text sha256
        numeric duration_s
        text platform
        text status
        timestamptz retain_until "new in v2"
    }
    consents {
        uuid id PK
        uuid video_id FK
        uuid uploader_id
        timestamptz confirmed_at
        text consent_text_version
    }
    outcomes {
        uuid id PK
        uuid video_id FK
        timestamptz posted_at
        int views_7d
        int dms "new in v2"
        int calls "new in v2"
        int bookings "new in v2"
        text source "manual"
    }
    jobs {
        uuid id PK
        uuid video_id FK
        text stage
        int attempts
        text error
        numeric cost_usd
    }
    analyses {
        uuid id PK
        uuid video_id FK
        text rubric_version
        text model_ids
        jsonb measurements
        jsonb observations
        jsonb answers
        numeric score
        text verdict "new in v2"
    }
    fixes {
        uuid id PK
        uuid analysis_id FK
        text criterion
        numeric timestamp_s
        text problem
        text fix
        int rank
        bool applied "new in v2"
        timestamptz applied_at "new in v2"
    }
    renders {
        uuid id PK
        uuid analysis_id FK
        text kind "trim or captions"
        text storage_path
        numeric duration_s
    }
```

*Diagram: v2 links each draft to its fixed version, applied fixes and enquiries (data model · 11 tables, 6 changed or new in v2)*

The self-link on `videos` (`parent_version_id`) connects a re-shot or re-edited version to its draft. Together with `fixes.applied` and the enquiry columns on `outcomes`, it records which fix led to which result. Every table carries `created_at` and `updated_at`, and row-level security keys on workspace membership.

### 7.9 Interfaces (API v1)

| Method and path | Purpose | Auth | Notes |
| --- | --- | --- | --- |
| POST /api/uploads | Get a signed resumable upload URL | User | Checks credits, size and type first |
| POST /api/consents | Record rights and consent for a draft | User | Required before analysis |
| POST /api/videos/{id}/analyze | Queue a review | User | Body: platform, parent\_version\_id?; Idempotency-Key header; reserves one credit atomically; returns the cached result on a cache-key match |
| GET /api/analyses/{id} | Status and result | User | Also pushed over realtime |
| PATCH /api/fixes/{id} | Mark a fix applied or not | User | Feeds the fix-to-outcome dataset |
| POST /api/videos/{id}/outcome | Log 7-day results | User | Views, DMs, calls, bookings; idempotent per period |
| POST /api/billing/webhook | Purchase and subscription events | Signature | Verifies the provider’s signature; idempotent |
| GET /api/export, DELETE /api/account | Data portability and erasure | Owner | Completed within 30 days |

All endpoints return JSON with a stable error shape `{code, message, retryable}`, are versioned under `/api`, and are covered by contract tests.

### 7.10 Deployment view

| Node | Hosts | Notes |
| --- | --- | --- |
| Vercel (edge and serverless) | Web app and API routes | Preview deployment per pull request |
| Supabase project (region nearest Pakistan and the Gulf) | Auth, Postgres, Storage, Queues, Realtime | Separate projects for preview and production |
| Managed container host | 1–3 worker containers | Scale out when queue age exceeds 60 s |
| Gemini API, speech-to-text API | Model calls | Spend caps per provider; alerts at 50% and 80% |
| Merchant of record | Checkout and webhooks | Backup provider applied for in week 1 |

Environments are local, preview and production. A separate staging environment waits until after launch.

### 7.11 Cross-cutting concepts

| Concept | Design |
| --- | --- |
| Security | Row-level security on every table keyed on workspace membership; storage policies per workspace folder; secrets only on server and worker; signed URLs that expire in minutes |
| Consent | No analysis without a consent record; the uploader confirms rights to the footage and the people in it |
| Caching | Key = SHA-256 of (video hash, platform, brand language mix, rubric version, prompt version, model ID, processing version). Results are looked up only inside the same workspace, never across workspaces. A hit returns the stored result with no model call and no credit |
| Idempotency | Separate from caching. The analyze call takes an `Idempotency-Key` header, so a resent request returns the same job. Jobs are unique on (video, cache key); each stage writes its output before acknowledging |
| Credits | One transaction locks the workspace balance (`SELECT … FOR UPDATE`), inserts a `held` ledger row and the job, then queues it. Completed turns `held` into `charged`; Failed or Rejected turns it into `released`. A unique constraint on (job, status) prevents double charges |
| Worker recovery | The worker reads a message with a 120 s visibility timeout (`pgmq.read`), extends it every 30 s during long stages (`pgmq.set_vt`) and archives it when done (`pgmq.archive`). If the worker dies, the message reappears and the next worker resumes at the last saved stage. After 3 reads the job is Failed ([Supabase Queues](https://supabase.com/docs/guides/queues/pgmq)) |
| Media sandboxing | ffprobe validates container, codec, duration and size before processing; FFmpeg runs with CPU and 120 s time limits per job; temporary files are deleted after each job; the worker reaches only storage and the model APIs |
| Deletion | Raw video, transcript, renders and frame snapshots share one `retain_until` and are deleted together. Account deletion removes linked versions. Observations are kept as text only. Logs expire after 30 days; backups roll off after 7 days |
| Model output | JSON requested against a schema and validated before scoring; invalid output is retried once, then the job fails with the credit released |
| Language | Interface strings externalised (English, Urdu); output language taken from the brand |
| Observability | LLM tracing with tokens and cost per call; error tracking; product analytics funnel |
| Cost guardrails | Thinking budget per call; hard monthly spend caps; cost stored on every job; alert at $0.12 per review |

### 7.12 Architecture decisions

| ID | Decision | Reason | Consequence |
| --- | --- | --- | --- |
| ADR-01 | Upload before posting; no link downloads or scraping | Platform terms; feedback is only useful before posting | Users take an extra upload step, which the pilot tests |
| ADR-02 | Code computes the score and verdict; models only observe, judge and write | Repeatable, explainable, cheap | Rubric changes need versioning and the eval harness |
| ADR-03 | Gemini 3.8 Flash for the MVP; GPT-6.3 Astra as a tested fallback behind the same `observe` adapter; Jev only as a challenger | A gateway alone doesn’t make a second provider work | Adapter contract test in CI; Astra costs more, so it runs only during Gemini outages |
| ADR-04 | Supabase Queues instead of a separate queue service | One managed platform for a two-person team | Throughput reviewed at 300 reviews a day |
| ADR-05 | Trim and captions with FFmpeg in the worker | Deterministic, no per-use fees, makes “the fixed file” true | Only edit-level fixes; re-shoots stay with the user |
| ADR-06 | Managed speech-to-text for mixed-language captions, if it wins the week-3 test | Self-hosted Whisper handles code-switching poorly | A per-minute fee and another sub-processor |
| ADR-07 | Credit packs plus one Business plan | Businesses post 2–3 reels a week; a checklist teaches itself, so pay-per-use fits | Less predictable revenue |
| ADR-08 | Raw video and derived media deleted after 14 days by default, 90-day opt-in | Least data, while keeping version history possible | The dataset keeps measurements and text observations, not footage |
| ADR-09 | PWA, no native apps | Upload from the phone without app-store work | No background upload on some phones |
| ADR-10 | Cache key over every input that changes the result, scoped to the workspace | file hash + rubric version returned wrong results across platforms and could leak across workspaces | Prompt or model changes invalidate the cache |
| ADR-11 | Atomic credit reservation at queue time | Two simultaneous reviews could both spend the last credit | One extra ledger state; concurrency test in CI |
| ADR-12 | One platform per review | Platform rules differ; a combined score would mislead | A second platform costs a second credit |
| ADR-13 | Trim silence only, with safeguards; visual dead time later | A quiet shot of food being prepared may be the point of the video | Smaller fix in the MVP; dead-time cutting needs its own validation |
| ADR-14 | AI agents for engineering work, people for product and scoring decisions | Accountability, customer contact and an uncontaminated golden set | Agents never merge or label; humans review every pull request |

### 7.13 Quality scenarios

| Quality | Scenario | Expected response |
| --- | --- | --- |
| Performance | An owner uploads a 60 s draft at a busy time | Verdict and fixed file within 120 s (p95) |
| Reliability | Gemini times out on the observe stage | Retry with backoff from that stage; after 3 failures the credit is refunded |
| Consistency | The same file is uploaded twice | Cached result returned; no credit or model call |
| Cost | Gemini’s price doubles | Alert at $0.12 per review; switch the observe call to a cheaper model through the gateway |
| Privacy | An owner asks to delete everything | Account, files and records erased within 30 days |

## 8 Technology stack

The stack is unchanged from v1.0 except for three choices: speech to text is tested against managed APIs, GPT-6.3 Astra is deferred, and staging is dropped until after launch.

### 8.1 Product stack

| Layer | Choice | Reason |
| --- | --- | --- |
| Frontend | Next.js, TypeScript, Tailwind, PWA with share target | Team expertise; upload from the phone without an app store |
| Web hosting | Vercel Pro | Preview deployment per pull request |
| Backend platform | Supabase Pro (Postgres, Auth, Storage, Queues, Realtime) | One managed service for data, files, jobs and live updates |
| Worker | Python 3.12 container on a managed container host | Mature video tooling in Python |
| Media | FFmpeg, PySceneDetect, PaddleOCR | Open source; measurement, trim and caption burn-in with no per-use fees |
| Speech to text | Winner of a week-3 test: [Soniox](https://soniox.com/speech-to-text/urdu), [Azure LLM Speech](https://devblogs.microsoft.com/foundry/announcing-azure-ai-speech-llm-09-2026) or faster-whisper | Word timestamps and Roman Urdu + English code-switching |
| AI model | Gemini 3.8 Flash (observe, judge, write) | Native video input at low cost |
| Billing | Paddle, with a second merchant of record as backup | Global tax handled; no monthly fee |
| Email | Transactional email service | Sign-in codes, result ready, 7-day reminders |
| Observability | LLM tracing (Langfuse or Helicone), Sentry, PostHog | Cost per call, errors, product funnel |

### 8.2 Engineering stack

| Area | Choice |
| --- | --- |
| Source control | GitHub, trunk-based, protected main branch |
| CI/CD | GitHub Actions: lint, type-check, unit tests, preview deploy, migrations |
| Code quality | ESLint, Prettier, Ruff, mypy, pre-commit hooks |
| Database changes | Versioned SQL migrations, reviewed like code |
| Coding agent | Documentation, GitHub and Supabase MCP servers; a project rules file holding the rubric, verdict rules and conventions |
| Evaluation | A golden-set script run before any rubric, prompt or model change (a CI gate after launch) |
| Project tracking | GitHub Projects: backlog, this week, in review, done |

## 9 Quality assurance

Quality effort goes where a mistake reaches the owner: the verdict, the fixed file and billing. Load, accessibility and coverage targets are kept light until after launch.

### 9.1 Test strategy

| Level | Scope | Tooling | Gate |
| --- | --- | --- | --- |
| Unit | Scoring calculation, verdict rules, measurement parsers, cache key, credit logic | pytest, Vitest | ≥ 70% coverage on scoring, verdict and credit code |
| Integration | Worker stages with recorded model responses; RLS and storage policies; queue retry and visibility timeout | pytest, Supabase local | All pass on every pull request |
| Concurrency | Two analyze calls at once with one credit left; worker killed mid-stage | pytest with parallel clients | Exactly one job queued; no double charge; killed job resumes at its stage |
| Adapter contract | Gemini and Astra `observe` adapters on 5 reference clips | pytest | Both return schema-valid observations |
| Render checks | Trim and caption output on 30 real pilot clips | FFmpeg + frame snapshots, editor review | No cut inside speech; captions within 200 ms; editor approves ≥ 90% of trims |
| Contract | API request and response shapes | Schema tests | No breaking change without a version bump |
| End to end | Sign in → consent → upload → result → download → re-check → outcome | Playwright on a phone viewport | Before each release |
| AI evaluation | Golden-set agreement; three independent runs per draft with the cache bypassed; language quality | Eval script | Agreement ≥ 80%; runs vary ≤ 3 points with the same verdict |
| Load (light) | 20 concurrent 60 s reviews; queue drain time | k6 | p95 ≤ 120 s |
| Security | Dependency scan, RLS policy tests, secret scan | Dependabot, policy tests | No high-severity finding open |

### 9.2 Evaluation harness

The golden set has 30 real drafts from concierge users (10 strong, 10 average, 10 weak), all in Roman Urdu + English and spread across at least three business niches. Two paid outside editors score each draft and give a verdict independently, then agree a final answer. The founders don’t score the golden set. The harness reports verdict agreement, score agreement within 10 points, run-to-run variance, cost and latency per pipeline. Any change to the rubric, prompts or model must pass it before release. A second language is added only after 20 drafts in that language pass a native review.

Consistency is measured on independent model runs with the cache bypassed: serving a cached result proves nothing about repeatability. The trim validation set holds 30 real pilot clips, including quiet but meaningful shots (food being prepared, a product being turned), so the silence rule is tested where it is most likely to do harm.

### 9.3 Definition of done

- [ ] Acceptance criteria met and demonstrated on a preview deployment
- [ ] Unit and integration tests written and passing
- [ ] Eval script passing, when scoring, prompts or models change
- [ ] Reviewed by the other founder
- [ ] No new high-severity security finding
- [ ] Telemetry, cost tracking and error handling in place
- [ ] User-facing strings externalised
- [ ] Changelog updated

## 10 Project management plan

The plan runs 10 weeks, from 21 Dec 2026 to 28 Feb 2027, with three go/no-go gates. The build is estimated at 42.5 person-days against 56 available (76%). The 24% buffer is deliberate: the review found the media pipeline and billing to be the likeliest places for first integrations to fail. Failing a gate changes the scope, the segment or the offer; it never moves a date silently.

### 10.1 Capacity

| Period | People | Days per person per week | Weeks | Person-days |
| --- | --- | --- | --- | --- |
| Weeks 1–2, concierge (holidays) | 2 | 2.5 | 2 | 10 |
| Weeks 3–10, build, pilot and launch | 2 | 3.5 | 8 | 56 |

If the buffer is used up, cut scope in this order: the admin console (FR-17), the light load test, the Business plan (launch with packs only), then the re-check score comparison view. The concierge and pilot dates do not move.

### 10.2 Way of working

One-week cycles. Monday: a 20-minute plan for the week. Friday: a demo on a preview deployment and a 10-minute retro. Decisions go in a decision log in the repository: date, decision, options, owner. Scrum ceremonies, SEV levels and SLO reviews start after launch.

### 10.3 Roles and responsibilities

Two founders hold all accountable roles. Paid outside reviewers keep the scoring honest, and supervised coding agents do most of the typing. Every role has one owner, even when one person holds two roles.

| Role | Held by | Owns | Decides | Time |
| --- | --- | --- | --- | --- |
| Product and growth lead | Founder 1 | Concierge test, customer recruiting and interviews, pricing, merchant-of-record and company registration, pilot operations, go-to-market, this document | Scope and priorities; accountable for every gate decision | About 30 h a week |
| Tech lead | Founder 2 | Architecture, video worker, scoring engine, evaluation, security and privacy, operations, the AI agent harness | Technical design, model choice, releases; reviews and merges every pull request | About 30 h a week |
| Outside editors (2, paid) | Freelance video editors | Golden-set scores and verdicts; trim approval on the 30-clip set; a monthly re-check | Labels only; never see model output before scoring | About 6 h each, one-off, then 2 h a month |
| Native language reviewer (paid) | Freelance copywriter | Review of hooks, captions and subtitles in Roman Urdu + English before release; later the second language | Pass or fail of the language gate | 2–3 h per batch of 20 |
| Coding agents (supervised) | Claude Code subagents (§10.4) | Code changes inside one assigned work package | Nothing: they open pull requests; a founder reviews and merges | On demand |

**RACI** (R = responsible, A = accountable, C = consulted, I = informed)

| Activity | Product lead | Tech lead | Coding agents | Outside reviewers |
| --- | --- | --- | --- | --- |
| Concierge recruiting, reviews and payments | A, R | C | — | — |
| Requirements and priorities | A, R | C | — | — |
| Architecture and model choice | C | A, R | — | — |
| Golden set and scoring labels | R | A | — | R |
| Video worker and rendering | I | A | R | — |
| Web interface | A | C | R | — |
| Evaluation runs and reports | I | A | R | — |
| Security, credits and privacy review | C | A, R | R (reviewer agent) | — |
| Language gate | A | I | — | R |
| Billing setup and company registration | A, R | C | — | — |
| Gate decisions | A | R | — | — |

### 10.4 AI agents and harness

Build agents for engineering work packages, not one agent per role. The product lead’s job is talking to customers, setting prices and making gate calls, which need a person who is accountable. The outside reviewers must stay human, or the golden set would grade the models with themselves. The product itself stays a deterministic pipeline (ADR-02), not an agent.

| Work | Agent? | Reason |
| --- | --- | --- |
| Product and growth lead | No | Customer conversations, pricing and gate decisions need accountability; an assistant can draft messages and summaries, but doesn’t own the role |
| Tech lead | No: supervises the agents | Reviews and merges every change; owns the architecture decisions |
| Outside editors, language reviewer | No | Labels must be independent of the models they judge |
| Web app and database | Yes: `web-engineer` | Well-bounded, test-checkable work |
| Video worker and media | Yes: `worker-engineer` | The largest work package (15 person-days); FFmpeg recipes benefit from a dedicated skill |
| Evaluation runs | Yes: `eval-runner` | Repetitive and must be done before every prompt, rubric or model change |
| Security and billing review | Yes: `security-reviewer` | A second, read-only look at RLS, credits, storage policies and deletion |
| Runtime product | No | Scores and verdicts are computed in code |

| Agent | Scope | Tools and MCP servers | Guardrails | Model |
| --- | --- | --- | --- | --- |
| `web-engineer` | Next.js screens, API routes, SQL migrations on the development Supabase project | Read, Edit, Write, Bash; Supabase MCP (dev project only), Playwright MCP, Context7 | PostToolUse hook runs ESLint, tsc and Vitest on edited files; denied: production project, `.env*`, `git push` | sonnet |
| `worker-engineer` | Python worker stages, FFmpeg trim and caption recipes, queue handling | Read, Edit, Write, Bash; Context7; skills `prepost-rubric`, `ffmpeg-recipes` | PostToolUse hook runs Ruff, mypy and pytest; runs in an isolated git worktree; Stop hook runs render checks on reference clips | sonnet, high effort |
| `eval-runner` | Runs the golden-set script and writes a report: agreement, consistency, cost and latency against targets | Read, Bash (eval script only) | PreToolUse hook blocks edits to prompts and the rubric; it reports and never changes them | haiku |
| `security-reviewer` | Reviews pull requests that touch RLS, storage policies, credits or deletion | Read, Grep, Glob; skill `supabase-patterns` | Read-only tools; posts findings as review comments | opus |

**The harness**, set up in week 3 (WBS 3.2, 1 person-day):

| Component | Contents |
| --- | --- |
| `CLAUDE.md` | Architecture summary, the ADR list, coding conventions, “code computes every score”, never touch production |
| Agents (`.claude/agents/*.md`) | The four agents above; frontmatter sets name, description, tools, model, skills, MCP servers, hooks and worktree isolation ([Claude Code subagents](https://code.claude.com/docs/en/sub-agents)) |
| Skills (`.claude/skills/`) | `prepost-rubric` (criteria, check thresholds, calculation, verdict rules); `ffmpeg-recipes` (silence trim safeguards, caption burn-in, safe zones); `supabase-patterns` (RLS, credit reservation SQL, `pgmq` read, `set_vt` and `archive`) |
| Hooks | Lint and tests after every edit; block reads of secrets and any production connection string; tests before an agent reports done |
| Permissions (`settings.json`) | Deny `.env*`, `git push`, the production database URL; allow test and build commands |
| MCP servers | Context7 (current library docs), GitHub, Supabase (development project only), Playwright |
| Evaluation | The golden-set script gates prompt, rubric and model changes; agents are measured by the share of pull requests merged without rework |

Example agent definition:

```markdown
---
name: worker-engineer
description: Builds and fixes the Python video worker (measure, observe, score, write, render). Use for any change under worker/.
tools: Read, Edit, Write, Bash, Grep, Glob
model: sonnet
effort: high
isolation: worktree
skills: [prepost-rubric, ffmpeg-recipes]
mcpServers: [context7]
hooks:
  PostToolUse:
    - matcher: "Edit|Write"
      hooks:
        - type: command
          command: "./scripts/check-worker.sh"
---
You build the PREPOST video worker. Code computes every score and verdict;
models only observe and write. Never cut inside detected speech. Never connect
to production. Finish only when ruff, mypy and pytest pass.
```

Start with these four agents. Add another only when the existing ones get at least 70% of their pull requests merged without rework.

### 10.5 Work breakdown structure

| WBS | Work package | Person-days |
| --- | --- | --- |
| **1** | **Validation (weeks 1–2)** | **8** |
| 1.1 | Recruit 20 businesses outside the founders’ circle | 2 |
| 1.2 | Run hand reviews with the notebook; deliver fixes and files | 4 |
| 1.3 | Company registration; merchant-of-record applications | 1 |
| 1.4 | Analyse results; Gate A decision | 1 |
| **2** | **Evaluation (week 3)** | **6** |
| 2.1 | Golden set: 30 drafts scored by two outside editors | 2 |
| 2.2 | Bake-off script: one Gemini call vs Gemini + Jev; 60 s cost benchmark | 2 |
| 2.3 | Speech-to-text test on 10 mixed-language clips | 1 |
| 2.4 | Trim validation set: 30 real clips with editor approval | 1 |
| **3** | **Foundation** | **7** |
| 3.1 | Repo, CI, preview and production environments | 1 |
| 3.2 | AI agent harness: CLAUDE.md, four agents, three skills, hooks, permissions | 1 |
| 3.3 | Auth, workspace, brand, consent | 1.5 |
| 3.4 | Schema, RLS, storage policies, migrations | 1.5 |
| 3.5 | Resumable upload from the phone (PWA share target), ffprobe validation | 2 |
| **4** | **Video worker** | **15** |
| 4.1 | Measure stage | 3 |
| 4.2 | Observe and judge (Gemini adapter, schema validation, Astra fallback adapter) | 3 |
| 4.3 | Score and verdict per the §7.6 calculation | 1.5 |
| 4.4 | Write stage | 1.5 |
| 4.5 | Silence trim with safeguards | 2.5 |
| 4.6 | Captions: speech to text and burn-in | 2 |
| 4.7 | Queue reads, heartbeat, retries, cache key, sandbox limits | 1.5 |
| **5** | **Interface** | **5** |
| 5.1 | Upload and platform choice | 1 |
| 5.2 | Result page: verdict, fixes grouped by who applies them, hooks, download | 2.5 |
| 5.3 | Re-check and version link | 1 |
| 5.4 | Outcome form (follow-up is manual) | 0.5 |
| **6** | **Pilot on the product** | **2.5** |
| 6.1 | Onboard concierge users plus 10 new businesses | 1.5 |
| 6.2 | Analysis; Gate B decision | 1 |
| **7** | **Monetisation** | **4** |
| 7.1 | Credit ledger with atomic reservation; concurrency test | 1.5 |
| 7.2 | Merchant-of-record checkout and webhooks | 2 |
| 7.3 | Packs and plan quota | 0.5 |
| **8** | **Compliance and operations** | **3** |
| 8.1 | Privacy policy, terms, consent text | 1.5 |
| 8.2 | Deletion across raw, derived and linked data | 0.5 |
| 8.3 | Monitoring, spend caps and alerts | 1 |
|  | **Build total (packages 2–8)** | **42.5** |

### 10.6 Schedule and gates

```mermaid
gantt
    title PREPOST plan, 21 Dec 2026 to 28 Feb 2027 (diamonds are go/no-go gates)
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    section Validate
    Concierge test (weeks 1-2)        :active, concierge, 2026-12-21, 2027-01-03
    Gate A - at least 5 pay, 5 post   :crit, milestone, gatea, 2027-01-03, 0d
    section Build
    Bake-off and foundation           :eval, 2027-01-04, 2027-01-10
    M2 - verdicts agree at least 80%  :milestone, m2, 2027-01-10, 0d
    Core loop build                   :core, 2027-01-11, 2027-01-31
    section Pilot
    Pilot on the product              :pilot, 2027-02-01, 2027-02-07
    Gate B - at least 40% repeat use  :milestone, gateb, 2027-02-07, 0d
    section Launch
    Billing, hardening, launch prep   :money, 2027-02-08, 2027-02-28
    Gate C - 10 paying, launch        :milestone, gatec, 2027-02-28, 0d
```

*Chart: Two weeks of paid hand reviews come before any product code (10-week schedule · 5 phases, 4 gates)*

Gate A on 3 Jan decides whether any product code is written. Gate B on 7 Feb checks the product with real owners before billing goes live, and launch is on 28 Feb.

| Gate | Date | Pass criteria | If it fails |
| --- | --- | --- | --- |
| A Demand | 3 Jan 2027 | ≥ 5 of 20 businesses paid; ≥ 5 posted the fixed version; outcome-logging rate measured | Change the segment or offer and run one more concierge week. If it fails again, stop. |
| M2 Engine | 10 Jan 2027 | Verdict agreement ≥ 80% with outside editors; independent runs vary ≤ 3 points; 60 s review cost ≤ $0.08; Roman Urdu captions pass native review | Change the rubric, prompts or speech-to-text provider; repeat for up to 3 days |
| B Product | 7 Feb 2027 | 20 accounts processed end to end; ≥ 40% ran a second review; p95 ≤ 2 min; editor approves ≥ 90% of trims | Interview drop-offs; fix the top blocker before billing; switch trimming off by default if it fails |
| C Launch | 28 Feb 2027 | 10 paying accounts, at least 5 of them strangers; concurrency test passed; no open high-severity issue; merchant of record approved | Extend the pilot two weeks; invoice manually; adjust pricing |

### 10.7 Change control

Change requests are raised as GitHub issues with their impact on scope, effort, cost and risk. The product owner approves them at the Monday plan. A scope change after a gate is recorded as a new document version.

## 11 Cost, pricing and unit economics

A review costs about $0.065 to run for a 30 s draft and about $0.072 at the 60 s limit, and every paid option keeps at least 72% margin at full use. About 6 Business accounts cover fixed running costs. The product is limited by demand, not by cost, which is why Gate A tests payment before anything is built. All model costs are estimates until week 3 measures them.

### 11.1 Variable cost per review (estimate)

| Component | Basis | 30 s draft (USD) | 60 s draft, the limit (USD) |
| --- | --- | --- | --- |
| Observe and judge call | 6,000–8,700 input tokens × $1.50/1M + 5,000 output × $7.50/1M | 0.047 | 0.051 |
| Write call | 2,000 input × $1.50/1M + 1,500 output × $7.50/1M | 0.014 | 0.014 |
| Speech to text | About $0.10 per hour | 0.001 | 0.002 |
| Worker time, render and storage | Estimate | 0.004 | 0.005 |
| **Total per review** |  | **0.065** | **0.072** |

A re-check of a changed file is a new review. An identical file is served from cache at no cost.

### 11.2 Fixed monthly running costs at launch

| Item | Monthly (USD) | Basis |
| --- | --- | --- |
| Vercel Pro, 2 seats | 40 | $20 per user per month (v1.0 reference) |
| Supabase Pro | 25 | Base plan (v1.0 reference) |
| Worker container host | About 30 | Estimate; scales with volume |
| Evaluation runs, speech-to-text tests | About 15 | Estimate |
| Domain, email, monitoring free tiers | About 10 | Estimate |
| **Total** | **About 120** | Excludes founders’ time, company registration and marketing |

One-off costs: about $100 for two outside editors to score the golden set (estimate), plus company registration fees.

### 11.3 Pricing

Payment fees use the merchant of record’s rate of 5% + $0.50 per transaction (v1.0 reference). Margin assumes every review in the pack or plan is used.

| Option | Price | Includes | Max variable cost | Payment fee | Margin at full use |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | 2 reviews a month | $0.13 | — | Acquisition cost |
| Starter pack | $5 one-off | 10 reviews, valid 90 days | $0.65 | $0.75 | 72% |
| Growth pack | $12 one-off | 30 reviews, valid 90 days | $1.95 | $1.10 | 75% |
| Business plan | $29 a month | 60 reviews, brand settings, priority queue | $3.90 | $1.95 | 80% |

No pack is sold below $5, because the fixed $0.50 fee would take more than 10% of the price. Agency pricing (per brand, $15–20) is set in v1.1.

### 11.4 Price testing

During the concierge test, three price levels are offered per reviewed video, about $3, $9 and $18, charged in local currency by bank transfer or mobile wallet. The level with the best paid-to-asked ratio sets the launch prices above. Prices are shown in local currency at checkout.

### 11.5 Break-even and scale scenario

| Scenario | Assumptions | Result |
| --- | --- | --- |
| Break-even | Business plans at full use contribute $23.15 each; fixed costs $120 a month | About 6 Business accounts |
| 100 paying accounts | 30 Business at 50% use; 70 buyers of one Growth pack a month; 1,000 free users; extra worker capacity $60 | Revenue $1,710 a month; total costs about $641; gross margin about 62% |

These figures exclude salaries, marketing and company registration.

## 12 Risk management

The largest risks are commercial: owners may not pay, and platforms already give pre-post feedback away free. Both are tested in the first two weeks, before money is spent on building. Score = likelihood (1–5) × impact (1–5). A risk that reaches 15 or more triggers a decision at the next Monday plan.

| ID | Risk | L | I | Score | Mitigation | Owner |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | Owners don’t pay for pre-post fixes | 4 | 5 | 20 | Gate A concierge test with real payment before any code | Product lead |
| R2 | Free platform feedback (YouTube Get feedback, Instagram Edits) reaches our market | 4 | 4 | 16 | Compete on the fixed file, one check for every platform and mixed-language copy; review platform rollouts monthly | Product lead |
| R3 | Team capacity is split with study and client work | 4 | 4 | 16 | Plan at 3.5 days a week with a 24% buffer; fixed cut order (§10.1) | Product lead |
| R4 | Owners don’t log results, so the data moat never forms | 4 | 3 | 12 | Measure the logging rate in the concierge test; manual follow-up; below 40%, rest the moat on language quality instead | Product lead |
| R5 | Company registration or merchant-of-record onboarding is delayed or refused | 3 | 4 | 12 | Apply in week 1; backup provider; manual invoicing until approved | Product lead |
| R6 | Verdicts disagree with experts or with real results | 3 | 4 | 12 | Outside editors, eval script before every change, outcomes tracked as enquiries | Tech lead |
| R7 | The separate upload step is too much friction for owners who post from CapCut or Edits | 3 | 4 | 12 | PWA share target; measure drop-off in the pilot; WhatsApp intake considered for v1.1 | Product lead |
| R8 | Auto-trim removes footage that mattered | 3 | 4 | 12 | Silence only; never cut inside speech; minimum and maximum trim lengths; original kept; trim switch; 30-clip validation with editor approval | Tech lead |
| R9 | Privacy complaint over people filmed in drafts | 2 | 5 | 10 | Consent record before analysis; raw and derived media deleted together; data processing agreement for businesses | Tech lead |
| R10 | Gemini price rise, outage or retirement (Flash doubles on 1 Jan 2027) | 3 | 3 | 9 | Thinking budget, spend caps, plans priced at the 2027 rate; tested Astra fallback; pause intake with a notice if both fail | Tech lead |
| R11 | Weak captions or copy in Roman Urdu + English | 3 | 3 | 9 | Speech-to-text test in week 3; native review before any language launches | Tech lead |
| R12 | Owners learn the rubric and stop paying | 3 | 3 | 9 | Credits instead of a subscription; the fixed file keeps value after the advice is learned | Product lead |
| R13 | Billing race or double charge | 2 | 4 | 8 | Atomic credit reservation, unique constraints, concurrency test in CI | Tech lead |
| R14 | Copycats ship the same feature set | 4 | 2 | 8 | Speed, language quality and the outcome data | Product lead |
| R15 | Coding agents introduce subtle bugs in billing or security code | 2 | 4 | 8 | Read-only security reviewer agent, human review of every pull request, tests required by hooks | Tech lead |

## 13 Security, privacy and compliance

Drafts from clinics, salons and shops often show customers, so consent comes before analysis, and raw footage is kept for as short a time as the product allows.

### 13.1 Security controls

| Area | Control |
| --- | --- |
| Identity | Managed auth, short sessions, sign-in by Google or one-time code |
| Authorisation | Row-level security on every table keyed on workspace membership; role checks in the API |
| Data in transit and at rest | TLS everywhere; provider encryption at rest; signed URLs that expire in minutes |
| Secrets | Server and worker only, never in the browser; rotated quarterly |
| Supply chain | Pinned dependencies, automated updates, secret scanning |
| Abuse | Rate limits on uploads and reviews; sign-up verification; content-policy rejection before analysis |
| Audit | Admin actions, consents and data exports logged |

### 13.2 Privacy and consent

- **Consent before analysis:** the uploader confirms they own the footage and that the people shown agreed to appear. The confirmation is stored with the video (FR-04).
- **Retention:** raw video, its transcript, renders and frame snapshots are deleted together 14 days after the last review. Account deletion also removes linked versions; logs expire after 30 days and backups roll off after 7. The owner can opt in to 90 days to keep version history; measurements, observations and scores are kept.
- **Training:** footage is never used to train any model. Use for calibration needs a separate opt-in.
- **Sub-processors:** only paid API tiers are used (Gemini, speech to text), and each provider is listed as a sub-processor.
- **Rights:** export or erasure on request within 30 days. The design aims to meet strict regimes such as the EU GDPR, and Pakistan’s data protection rules are reviewed before launch.
- **Health and regulated claims:** captions that make medical or financial claims are flagged for the owner to review, not rewritten automatically.

### 13.3 Platform terms

No scraping and no downloading of videos from links (ADR-01). Performance data comes from the owner. Official platform APIs, used with the owner’s own authorisation, are a v2 option.

## 14 Operations and release management

Until launch, operations stay minimal: alerts on failed jobs and spend, and one way to roll back. Formal SLOs and severity levels apply from the paid launch.

### 14.1 Service level objectives (from 28 Feb 2027)

| SLO | Target | Measured by |
| --- | --- | --- |
| Availability of web app and API | ≥ 99% monthly | Uptime checks |
| Review latency | p95 ≤ 120 s for a 60 s video | Job timestamps |
| Job success after retries | ≥ 98% | Job table |
| Cost per review | ≤ $0.08 | Tracing and job cost |
| Support first response | ≤ 1 business day (WhatsApp and email) | Help inbox |

### 14.2 Incidents

| Severity | Definition | Response |
| --- | --- | --- |
| SEV1 | Service down, data exposure or billing broken | Immediate; owners told within 1 hour; post-mortem within 3 days |
| SEV2 | Reviews failing or very slow for many users | Same day; pause intake or lower the thinking budget |
| SEV3 | One feature degraded | Next weekly cycle |

### 14.3 Release process

1. Pull request with tests; a preview deployment is created automatically.
2. The other founder reviews it; CI passes, and the eval script passes when scoring, prompts or models change.
3. Merge to main deploys to production. Database migrations run first and are backward compatible.
4. Risky changes ship behind a feature flag; rollback is a redeploy of the previous build.

## 15 Go-to-market and success metrics

The first 20 customers come from direct outreach to local businesses outside the founders’ circle. Channels that don’t need the founders’ time are tested from week 7, because founder-led sales can’t scale beyond the pilot.

### 15.1 Launch plan

| Phase | When | Channel | Target |
| --- | --- | --- | --- |
| Concierge | Weeks 1–2 | Direct messages on Instagram and WhatsApp to local businesses that already post reels; walk-ins in one market area | 20 businesses, at least 10 of them strangers |
| Product pilot | Week 7 | Concierge users plus 10 new businesses; before/after posts made from pilot results (with permission) | 30 accounts |
| Paid launch | Weeks 8–10 | Before/after content; referral credits (5 free reviews for each paying referral); local freelance social media managers as resellers | 10 paying accounts |
| After launch | Feb–Mar 2027 | The two best channels by cost per paying account; a second language (Arabic + English, Gulf pilot) only after it passes the language gate in §9.2 | Customer acquisition cost known per channel |

### 15.2 Metrics

| Metric | Definition | Target (first 90 days) |
| --- | --- | --- |
| North star | Fixed videos posted per week (a fix applied and the video posted) | Growing week on week |
| Activation | New accounts that finish a first review within 24 hours | ≥ 60% |
| Repeat use | Accounts that run a second review within 14 days | ≥ 40% |
| Conversion | Free accounts that buy a pack or plan within 30 days | 5% (hypothesis) |
| Outcome logging | Reviewed videos with 7-day results logged (at 40%, about 250 reviews give 100 outcomes) | ≥ 40% |
| Enquiry lift | Median change in DMs, calls or bookings, fixed video vs the owner’s previous 3 | Measured, no target until 100 outcomes |
| Acquisition cost | Spend and founder hours per paying account, by channel | Measured from week 7 |
| Quality | Verdict agreement with outside editors on the golden set | ≥ 80% |
| Unit cost | Variable cost per review | ≤ $0.08 |

## 16 Appendices

### A. Glossary

| Term | Meaning |
| --- | --- |
| Pre-post check | A review of a draft video before it is posted, not a before/after comparison |
| Hook | The first 3 seconds of a video, which decide whether a viewer keeps watching |
| CTA | Call to action: what the viewer should do next (DM, call, visit, book) |
| Verdict | Post, Fix first or Re-shoot, computed from the score and critical issues |
| Dead time | A stretch with no speech, cut or meaningful motion |
| Safe zone | The screen area not covered by platform buttons and captions |
| Concierge test | Delivering the service by hand before software exists, to test demand |
| Golden set | Drafts with agreed scores from outside editors, used to evaluate the system |
| Bake-off | A side-by-side test of candidate model pipelines on the golden set |
| Observe / judge / write | The model roles: describe the video, answer rubric questions, write copy |
| RLS | Row-level security: database rules that limit each user to their own rows |
| Merchant of record | A company that sells on your behalf and handles sales tax and payments |
| MoSCoW | Prioritisation: Must, Should, Could, Won’t |
| ADR | Architecture decision record |

### B. Open questions

- [ ] Which price level wins the concierge test: about $3, $9 or $18 per reviewed video?
- [ ] Will owners log 7-day results, and at what rate?
- [ ] Will the merchant of record onboard a Pakistan-registered seller, and how long does it take?
- [ ] Which speech-to-text service handles Roman Urdu + English code-switching best?
- [ ] What do Gemini 3.8 Flash calls actually cost for 30 s and 60 s drafts once thinking tokens are counted?
- [ ] Does Jev agree with outside editors better than Gemini’s own judgement?
- [ ] What silence threshold and trim limits do editors approve on the 30-clip set?
- [ ] What does an Astra fallback review actually cost?
- [ ] When does YouTube’s “Get feedback” reach Pakistan and the Gulf?
- [ ] Which two acquisition channels have the lowest cost per paying account?

### C. References

1. [Gemini 3.8 Flash model page (Google Cloud)](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/3-8-flash)
2. [Gemini 3.8 Flash pricing, introductory and 2027 rates (Apidog)](https://apidog.com/jp/blog/gemini-3-8-flash-pricing)
3. [Gemini API media resolution and video token counts](https://ai.google.dev/gemini-api/docs/media-resolution?hl=en)
4. [GPT-6.3 Astra launch and API pricing (Let’s Data Science)](https://letsdatascience.com/news/openai-launches-gpt-63-astra-with-native-audio-and-video-5ec27373)
5. [Jev model page (Cloudflare)](https://developers.cloudflare.com/ai/models/typesafe/jev/)
6. [Soniox Urdu speech to text](https://soniox.com/speech-to-text/urdu)
7. [Azure AI Speech LLM 09-2026](https://devblogs.microsoft.com/foundry/announcing-azure-ai-speech-llm-09-2026)
8. [YouTube Shorts “Get feedback” (Search Engine Journal)](https://www.searchenginejournal.com/youtube-gives-you-feedback-on-shorts-before-publishing/589088/)
9. [YouTube draft feedback in Studio (TechCrunch)](https://techcrunch.com/2026/09/23/youtube-releases-new-ai-features-for-creators-within-its-studio-app/)
10. [Instagram Edits assistant rollout (BAM)](https://nowbam.com/new-instagram-edits-assistant-gives-personalized-feedback-on-your-reels/)
11. [TikTok Symphony](https://ads.tiktok.com/business/en/blog/tiktok-symphony-ai-creative-suite)
12. [Paddle supported countries](https://developer.paddle.com/concepts/sell/supported-countries-locales)
13. PREPOST Project Documentation v1.0, 15 Dec 2026: competitor scan, Vercel, Supabase and Paddle prices

Library details in v2.1 were checked through Context7 against current documentation: [Supabase Queues (pgmq read, set\_vt, archive)](https://supabase.com/docs/guides/queues/pgmq), the [Google Gen AI Python SDK](https://github.com/googleapis/python-genai) (structured JSON output and thinking configuration), and [Claude Code subagents](https://code.claude.com/docs/en/sub-agents) (agent frontmatter, hooks, skills, worktree isolation).

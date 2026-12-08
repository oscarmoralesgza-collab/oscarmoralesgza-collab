# Oscar Morales

**Operations and automation. I ship the systems I spec.**

Monterrey, Mexico · U.S. Central Time · English C1

I find the manual process, build the pipeline that replaces it, deploy it, and then measure whether
the promised benefit actually happened. Currently Performance Manager at Avasant, a global
technology advisory firm. Licensed Public Accountant. Completing a Master's in Engineering with a
specialization in Artificial Intelligence, GPA 93.4/100.

Not a strategy person who writes requirements. The things below are mine from the first commit to
the monitoring dashboard.

---

## Klovex Engine
**Client acquisition and outreach system. Running in production.**

`TypeScript` `Node.js` `PostgreSQL` `OpenAI API` `HubSpot API` `Gmail API` `n8n` `Railway`

A full lead-to-client pipeline: source capture, deduplication against the CRM *before* paid
enrichment is triggered, routing, scheduled outreach and follow-up, and LLM classification of
inbound replies to decide the next step. Ten scheduled jobs, multi-inbox, business-hours aware.

The parts I actually care about:

- **Retry logic and a circuit breaker on every external call**, so one vendor outage degrades the
  workflow instead of taking it down
- **A status re-check at the moment of execution**, so no contact is ever actioned twice and no
  enrichment credit is burned on a record already held
- Structured logging, a health endpoint, and a global pause switch for safe deploys
- **Automated test suite held at 100% pass rate**
- Per-client configuration in version-controlled files with a validated schema, so the system can
  be read instead of explained

**The decision I am most proud of:** I had a generative text feature planned and partly built.
Measured head to head against fixed templates, it performed worse. So I cut it and redirected the
model to classification, where it won. I ship what measures better, not what sounds more advanced.

*Private repository. Happy to walk through the architecture.*

---

## PrintLab
**Image preparation pipeline for large-format printing, with an automated quality gate.**

`Python` `FastAPI` `ComfyUI` `Real-ESRGAN` `Pillow`

A local web application that takes a source image and produces a print-ready file for acrylic and
aluminium: upscaling with local models, orientation and aspect handling, print compensation, and
PDF output at exact physical dimensions.

- **The quality gate is the point.** Review used to depend on one person's judgment, so defects
  surfaced *after* the irreversible, expensive step and the material was already paid for. Now
  validation runs against defined rules, names the specific defect, explains it in plain language
  for a non-technical user, and stops the job before anything is committed.
- **Measured, not guessed.** I benchmarked local Real-ESRGAN upscalers against a hosted commercial
  model on the same source images and kept the local ones, because they won on both colour accuracy
  and sharpness. Print compensation is calibrated against physical test charts rather than against
  what a monitor shows, because two monitors in the same room do not agree.
- A backlit module that simulates how an image will look with an LED strip behind it, including a
  map of the zones that will lose luminance.

---

## Noxis
**Acrylic print brand. Live at [noxismx.com](https://noxismx.com).**

`HTML` `CSS` `JavaScript` `Cloudflare Pages` `R2`

The public site, the product catalogue and a self-service custom order flow: the customer picks a
size, uploads a photo, positions the crop and submits the order without going through a WhatsApp
conversation. Built because every order previously required a human to collect the same five pieces
of information by hand.

---

## Also built

| Project | What it does | Stack |
|---|---|---|
| **Autom Bookkeeper** | Automated extraction and classification of invoice data, so monthly bookkeeping stops being manual transcription | Python, LLM extraction |
| **QuoteShot** | Quote builder for contractors, cleaning and auto repair: structured pricing instead of a number improvised over the phone | TypeScript, React |
| **SubTracker** | Subscription and renewal tracking, surfacing spend against actual usage before the charge lands | TypeScript, PostgreSQL |
| **Content production pipeline** | Narrative video assembly end to end: script, voice, timing and render, run as a scheduled pipeline rather than by hand | Python, FFmpeg, TTS APIs |

---

## At work

**Performance Manager**, Avasant — global technology advisory firm
*2023 to present. Promoted from Analyst in under 20 months.*

- Process efficiency **+40%**, reporting turnaround **-30%**, after retiring manual period-end
  consolidation and rebuilding the reporting layer in Power BI and SQL
- Built automated validation of vendor-submitted performance data against its original source, so
  decisions rest on verified numbers instead of a submitted claim
- Service level governance, license spend measured against actual usage, and build-versus-buy

---

## Stack

| | |
|---|---|
| **Languages** | TypeScript / JavaScript (Node.js), Python, SQL |
| **Data** | PostgreSQL, Power BI |
| **Automation** | n8n, Make, Zapier, REST APIs, webhooks, OAuth and refresh-token flows |
| **AI** | OpenAI API and local models — classification and extraction in production, with output validation and fallbacks |
| **Platforms** | HubSpot (sole administrator), Gmail API, Cloudflare, Railway, Google Workspace |

---

**oscarmoralesgza@gmail.com**

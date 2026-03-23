# Autoresearch Opportunity Map For Rajeev

## Purpose

This memo turns the upgraded `autoresearch` guidance into a ranked list of:

- `10` concrete businesses
- `10` concrete personal automations

The rankings are tailored to the assets already visible in your workspace, not to a hypothetical founder profile.

## Evidence Base

### Local repos and operating habits I weighted heavily

- [property-search](/Users/rajeev/Code/property-search/README.md): local-first property ingestion, evidence-backed extraction, search, and site profiling
- [sitegeist-src](/Users/rajeev/Code/sitegeist-src/README.md): browser sidebar assistant for extraction, form fill, research, and repetitive web tasks
- [sitegeist-openrouter](/Users/rajeev/Code/sitegeist-openrouter): provider wiring and proof tooling around Sitegeist
- [auto-audit-harness](/Users/rajeev/Code/auto-audit-harness/README.md): proof-backed analytics and tag auditing with persisted evidence bundles
- [openrouter-model-workbook-maintainer-v2](/Users/rajeev/Code/openrouter-model-workbook-maintainer-v2/README.md): deterministic model intelligence dataset, workbook, and static guide
- [workflow-garden](/Users/rajeev/Code/workflow-garden/README.md): public education, diary generation, and issue-driven workflow storytelling
- [Daily summary heartbeat](/Users/rajeev/Code/automation-reports/daily-summary/latest.md)
- [Rig research heartbeat](/Users/rajeev/Code/automation-reports/rig-research/latest.md)
- [Docs freshness heartbeat](/Users/rajeev/Code/automation-reports/docs-freshness/latest.md)
- [QMD memory system](/Users/rajeev/.codex/docs/qmd-memory-system.md)

### External references I used to keep this defensible

- [karpathy/autoresearch](https://github.com/karpathy/autoresearch)
- [miolini/autoresearch-macos](https://github.com/miolini/autoresearch-macos)
- [trevin-creator/autoresearch-mlx](https://github.com/trevin-creator/autoresearch-mlx)
- [SkyworkAI/DeepResearchAgent](https://github.com/SkyworkAI/DeepResearchAgent)
- [K-Dense-AI/agentic-data-scientist](https://github.com/K-Dense-AI/agentic-data-scientist)
- [MLSysOps/MLE-agent](https://github.com/MLSysOps/MLE-agent)
- [HazyResearch/minions](https://github.com/HazyResearch/minions)
- [ltjed/freephdlabor](https://github.com/ltjed/freephdlabor)
- [FreePhDLabor site](https://freephdlabor.github.io/)
- [Sitegeist site](https://sitegeist.ai/)
- [Artificial Analysis](https://artificialanalysis.ai/)
- [Vals AI](https://www.vals.ai/)
- [LiveBench](https://livebench.ai/)

## How I Ranked These

I weighted each idea against five criteria:

1. existing asset fit: how much of the product wedge is already latent in your repos
2. proof advantage: whether you can show evidence, screenshots, audits, or deterministic artifacts instead of making vague claims
3. path to money or time saved: how quickly the thing can create revenue or reduce your own workload
4. defensibility: whether your repo mix, durable-memory habits, or evaluation discipline make you unusually credible
5. execution drag: lower score if the idea needs a lot of distribution, capital, or permissions before it becomes real

The main bias in this ranking is deliberate:

- I favored ideas you could actually start from this machine with your current stack
- I penalized broad “agent platform” ideas that sound large but have weak first-customer stories

## Ranked Businesses

| Rank | Business | Why it ranks this high | Revenue shape | Defensibility | Core assets |
|---|---|---|---|---|---|
| 1 | Analytics QA and consent audit service | You already have the hardest part: evidence-backed auditing and operator proof | services first, then productized audits | strong because screenshots, traces, decoded hits, and findings are hard to fake | `auto-audit-harness`, `sitegeist-src` |
| 2 | UK property opportunity intelligence | You already have ingestion, normalization, and search instincts for messy listing data | subscription plus lead packs plus bespoke research | strong if you own the coverage, freshness, and scoring layer | `property-search`, `get-estate-agent-urls-uk`, `get-rtm-flats` |
| 3 | Browser automation concierge for operations teams | Sitegeist plus your proof culture is a real wedge for repetitive browser workflows | setup fees plus retainer | medium-high because browser automation is valuable but trust-sensitive | `sitegeist-src`, `sitegeist-openrouter` |
| 4 | Model selection intelligence and advisory | You already maintain auditable model data and can turn confusion into decisions | subscription, consulting, sponsored reports | strong on data credibility, weaker on distribution | `openrouter-model-workbook-maintainer-v2` |
| 5 | Engineering knowledge-ops digest for software teams | Your issue-driven workflow and durable markdown habits map directly to manager pain | retainer or per-seat | medium-high because most teams are drowning in GitHub, Linear, docs, and PR noise | `workflow-garden`, automation reports, QMD |
| 6 | Website change, docs drift, and operational freshness monitoring | You already run docs-freshness style checks and can turn drift into action | retainer or internal tooling sale | medium because many teams feel this pain but buy late | automation heartbeats, QMD, proof flows |
| 7 | Founder and investor research briefing service | The autoresearch pattern maps well to market-watch briefs with revisions and scoring | subscription plus custom brief upsells | medium because differentiation comes from niche focus and speed | `sitegeist-src`, QMD, workflow publishing |
| 8 | Sales research and personalized outbound copilot | Browser automation plus research plus model routing fits this well | retainers, per-campaign, or per-seat | medium because competition is crowded, but niche specialization helps | `sitegeist-src`, model workbook |
| 9 | AI workflow education and implementation studio | Workflow Garden gives you a public trust surface, not just private scripts | consulting, workshops, templates, cohorts | medium because authority compounds through proof and public artifacts | `workflow-garden`, repo docs, proof outputs |
| 10 | Agent-rig audit and optimization service | Your rig-research and readiness habits are useful, but buyer urgency is less universal | consulting and audits | medium-low because it is meta-work unless attached to a bigger outcome | rig research, QMD, readiness scripts |

### 1. Analytics QA and Consent Audit Service

#### Why this is the strongest business

This is the cleanest match between your current code and a buyer pain that is already budgeted:

- marketing teams lose money when tags are broken
- analytics leads fear silent data corruption
- privacy and consent mistakes create reputational and legal risk
- agencies and in-house growth teams already pay for audits, implementation QA, and debugging help

Your advantage is not “AI audits websites.”
Your advantage is:

- evidence bundles
- decoded network hits
- reproducible screenshots
- consent-mode and tag findings
- a console that can show the buyer what happened

That is much more sellable than vague automation.

#### Best first offer

- one-off “tracking confidence audit” for a marketing site or product funnel
- deliverable: issues, screenshots, decoded-hit evidence, severity, likely impact, and fix guidance
- upsell: weekly monitoring on key pages and events

#### Why it is defensible

- many competitors stop at screenshots or a checklist
- your harness already points toward deeper proof: request traces, event validation, consent evidence, and operator review
- this is exactly the kind of narrow worker that benefits from `autoresearch`: keep score fixed and improve prompt, routing, browser strategy, and heuristics over time

#### What could make it real in `14` days

- package `auditor-lab` learnings into `3` paid audit templates: ecommerce, lead-gen, SaaS signup funnel
- generate a buyer-facing PDF or markdown report automatically from the evidence bundle
- build a tiny “submit URL, get audit slot” flow

#### Main risks

- trust and buyer education matter
- live-site breadth is still narrower than the eventual vision
- you need a crisp scope boundary so the first offer does not become open-ended analytics consulting

### 2. UK Property Opportunity Intelligence

#### Why this ranks second

`property-search` is unusually concrete. It is already framed around:

- messy, changing websites
- evidence-backed extraction
- source registries
- canonical normalization
- search-ready indexing

That combination is exactly what niche intelligence products are built on.

#### Strongest business wedges

- investor opportunity feed: “new listings matching my buy box”
- sourcing product for small agencies or deal sourcers
- neighborhood watch service: price changes, relists, stale inventory, and likely motivated sellers
- bespoke acquisition research for developers, landlords, or relocation buyers

#### Why it is defensible

- the hard part is not the UI; it is reliable ingestion from ugly long-tail sites
- your repo is already designed around layered extraction, artifacts, and fixtures
- a local-first evidence trail is especially useful when source quality is inconsistent

#### Revenue shape

- high-ticket bespoke sourcing first
- then recurring subscription for filtered alerts and research packs

#### Main risks

- rights, terms, and crawl etiquette need real care
- distribution is niche and geography-specific
- you need one clearly defined buyer before broadening

### 3. Browser Automation Concierge For Operations Teams

#### Why this is strong

`sitegeist-src` is already positioned around repetitive browser work:

- navigation
- extraction
- form filling
- research
- transforming results into documents or spreadsheets

That maps directly to operations pain in recruiting, sales ops, finance ops, founder support, and executive assistance.

#### Best first market

- boutique agencies
- small ops-heavy businesses
- solo founders with too many browser chores

#### Defensible wedge

Do not sell “general browser agent.”
Sell a menu of fixed workflows:

- pull data from vendor portals into a sheet
- prep renewal, pricing, or competitor comparison packets
- submit repetitive forms with human review
- turn a list of websites into structured records

#### Why the ranking is not higher

- browser automation is valuable, but trust, permissions, and edge cases can eat time
- this becomes much stronger when attached to one vertical instead of being horizontal from day one

### 4. Model Selection Intelligence And Advisory

#### Why it is real

The model market is messy and moving fast. Buyers constantly ask:

- which model is best for my workload?
- which one is cheaper without quality collapse?
- which provider coverage is real?
- how do public benchmarks relate to application quality?

Your workbook repo already turns this into an auditable data product instead of hot takes.

#### Strongest offers

- paid team access to the guide plus workbook
- monthly model change brief for AI teams
- custom recommendation packs for specific workloads
- internal procurement support for companies standardizing on model choices

#### Defensibility

- deterministic datasets and explicit source coverage are more trustworthy than “I tried some prompts”
- this is one of the best places to apply `autoresearch` indirectly: optimize recommendations, clustering, scenario weights, and evaluation rubrics over time

#### Why it is not top three

- distribution is harder than the analytics and property wedges
- many people want this information but fewer pay without a sharp use case

### 5. Engineering Knowledge-Ops Digest For Software Teams

#### Why it fits your habits

Your environment already revolves around:

- issue-driven delivery
- durable markdown memory
- automation heartbeats
- proof-backed completion
- repo activity distillation

That is exactly what engineering managers and technical leads struggle to maintain manually.

#### Product shape

- daily digest across GitHub, Linear, docs, and validation state
- “what changed, what shipped, what is blocked, where proof is missing”
- optional action recommendations and follow-up drafts

#### Defensibility

- you are not inventing this from scratch; your own system already produces pieces of it
- the workflow-garden diary model suggests a public-facing demonstration surface for the same backend idea

#### Risk

- buyers often think they want this but resist setup unless it plugs into tools they already use

### 6. Website Change, Docs Drift, And Operational Freshness Monitoring

#### Why it is ranked here

Your docs-freshness and qmd-sync habits point toward a broader service:

- what changed in the product
- what docs are now stale
- what workflows drifted
- what automations are failing silently

This is useful for teams with many repos, many automations, and weak internal documentation discipline.

#### Where it wins

- devtools teams
- internal platform teams
- small AI-native companies moving too fast for their docs

#### Why it is lower than the top five

- the pain is real, but it often gets prioritized only after other chaos becomes expensive
- it may be better as an upsell attached to knowledge-ops or agent-rig work

### 7. Founder And Investor Research Briefing Service

#### Why it deserves a place

The broader autoresearch ecosystem points toward continuously improving research workers, and your repo mix already supports:

- web extraction
- structured synthesis
- public writing
- durable note memory

#### Good wedge

- weekly market brief for one niche you care about
- startup, devtools, or AI tooling watch
- founder account brief before outreach or meetings

#### Defensibility

- defensibility comes from niche selection, speed, and the quality of the recurring brief
- weaker if it stays generic “deep research as a service”

### 8. Sales Research And Personalized Outbound Copilot

#### Why it can work

This is a natural combination of:

- browser automation
- account research
- model selection and routing
- durable edits that become evaluation data

#### Why it ranks below research briefs

- crowded market
- hard to prove durable ROI without a sharp niche
- quality bar is high because bad personalization is immediately obvious

#### Best version

- one vertical only
- one buyer type only
- one output pack: account brief, opening angle, draft message, and follow-up prompts

### 9. AI Workflow Education And Implementation Studio

#### Why it is a real business, not just content

`workflow-garden` gives you a way to teach and demonstrate:

- issue-driven delivery
- proof discipline
- durable memory
- validation habits

That can support:

- workshops
- repo setup packages
- team onboarding
- implementation retainers

#### Why it is not higher

- excellent for credibility and top-of-funnel
- less direct and repeatable than the top operational wedges unless paired with a productized service

### 10. Agent-Rig Audit And Optimization Service

#### Why it is still worth listing

You clearly care about:

- orchestration quality
- proof harnesses
- transcript compression
- readiness and drift

Some teams do need that help.

#### Why it is last

- it is meta-work
- the buyer usually wants a business result, not a nicer agent rig
- strongest as an add-on once you already own a higher-value workflow

## Ranked Personal Automations

| Rank | Automation | Why it ranks this high | Key inputs | Main output | Build from |
|---|---|---|---|---|---|
| 1 | Daily operator brief | Closest match to your existing habits and highest daily leverage | repos, automations, tasks, notes, calendar, inbox | one morning brief with priorities and drafts | automation reports, QMD, workflow habits |
| 2 | Docs drift to action plan | You already detect drift; this closes the loop into fixes | docs-freshness, git activity, repo status | ranked remediation queue and draft issue text | docs-freshness, workflow-garden |
| 3 | Property opportunity radar | Highest money-adjacent personal automation if property remains a real interest | property feeds, estate-agent sites, saved filters | ranked alerts and research packs | property-search |
| 4 | Model and pricing change watch | Helps every AI project you run | OpenRouter, AA, Vals, LiveBench deltas | “what changed and what to switch” memo | model workbook repo |
| 5 | Browser task macro library with evidence | Sitegeist becomes more useful when fixed workflows are reusable | repeated browser chores | completed task plus artifact trail | Sitegeist |
| 6 | Personal CRM and follow-up engine | Turns outreach, meetings, and loose promises into a manageable queue | email, notes, calendar, docs | follow-up drafts and reminders | QMD, Gmail and Tasks skills |
| 7 | Repo portfolio health board | High leverage because you operate across many active repos | tests, proof, docs drift, deploy state | one ranked portfolio dashboard | automation reports, proof repos |
| 8 | Publishable diary and content distiller | You already have the machinery and public surface | repo activity, notes, research | post ideas, summaries, and drafts | workflow-garden |
| 9 | Automation watchdog with self-healing playbooks | Good hygiene multiplier as automation count grows | heartbeat reports, errors, stale runs | alerts plus first-fix suggestions | automation-watchdog, qmd-sync |
| 10 | Opportunity radar for new products and services | Useful, but easier to indulge than monetize unless constrained | GitHub, HN, niche sources, your notes | ranked problem/opportunity list | autoresearch pattern, QMD |

### 1. Daily Operator Brief

This should be your first serious personal automation because it matches your actual operating style:

- many repos
- many automations
- durable markdown
- proof and drift checks

The brief should answer, in one screen:

- what needs attention today
- which automation is stale or failing
- which repo changed without proof or docs
- which open threads deserve a follow-up
- what replies, tickets, or briefs can be drafted now

#### Why it is defensible

You already have heartbeat surfaces.
The missing piece is orchestration and ranking, not data collection.

#### Success metric

- fewer missed follow-ups
- faster context reload each morning
- fewer “what was I doing?” loops

### 2. Docs Drift To Action Plan

You already have detection.
Turn it into action.

The automation should:

- ingest docs-freshness findings
- cluster by repo and severity
- propose the smallest durable markdown update
- draft issue text or commit plan

This is especially aligned with your “durable markdown is source of truth” contract.

### 3. Property Opportunity Radar

If property remains a real personal or business interest, this is the strongest money-adjacent automation:

- monitor relevant estate-agent sources
- dedupe and normalize
- score by your actual buy box
- surface anomalies: price drops, stale inventory, relists, unusual descriptions

This is the personal version of business idea `#2`.

### 4. Model And Pricing Change Watch

Because you touch multiple AI projects, model drift matters continuously.

The automation should produce:

- important new models
- price/performance moves
- likely defaults to reconsider
- project-specific recommendations: “switch this workload, keep that one”

This is one of the rare automations that compounds across nearly every repo you run.

### 5. Browser Task Macro Library With Evidence

Instead of asking Sitegeist to do everything ad hoc, create named repeatable workflows for:

- grant applications
- vendor comparisons
- directory research
- repetitive portal downloads
- structured form submission with human review

Store:

- prompt
- expected output schema
- proof screenshot or artifact
- post-run notes

This turns scattered browser usage into a compounding asset.

### 6. Personal CRM And Follow-Up Engine

You do enough project, research, and tool-building work that lightweight relationship management matters.

This automation should:

- extract commitments from notes and email
- detect stale conversations
- draft follow-ups
- tie people to projects and opportunities

It is boring, which is why it is valuable.

### 7. Repo Portfolio Health Board

Across your repos, you already care about:

- proof
- docs freshness
- automation status
- deployability
- model or vendor drift

Put that into one ranked daily or weekly board:

- green: safe to ignore
- yellow: needs a maintenance pass
- red: broken proof, stale docs, or dead automation

### 8. Publishable Diary And Content Distiller

`workflow-garden` already hints at this.
The improved automation would turn local work into:

- public diary entries
- article ideas
- explainers
- examples of proof-backed AI development

This is not just vanity content.
It supports distribution for several of the business ideas above.

### 9. Automation Watchdog With Self-Healing Playbooks

As the automation surface grows, you need:

- heartbeat checks
- stale-run detection
- auth-failure detection
- suggested or automatic recovery steps

This is especially useful because your stack spans local docs, browser proof, scheduled jobs, and external providers.

### 10. Opportunity Radar

This is the broadest and most tempting automation:

- watch GitHub, product launches, benchmark sites, and niche communities
- cluster recurring pains
- rank opportunities by fit with your repo assets
- suggest service or product wedges

It is worth doing, but it should stay constrained.
Otherwise it becomes productive procrastination.

## What I Would Actually Do First

If the goal is money, I would prioritize:

1. analytics QA and consent audit service
2. UK property opportunity intelligence
3. browser automation concierge for one narrow ops-heavy niche

If the goal is personal leverage, I would prioritize:

1. daily operator brief
2. docs drift to action plan
3. model and pricing change watch

## The Main Strategic Point

The highest-value use of the `autoresearch` pattern in your world is not:

- train a better general model

It is:

- choose a valuable worker
- define a fixed score
- keep the inputs and outputs narrow
- log your corrections
- let the system improve overnight

That pattern is strongest when attached to:

- evidence-heavy audits
- changing web data
- recurring operational briefs
- recommendation systems where your edits become eval data

## Final Recommendation

If you want the shortest path to real money, build from your proof advantage:

- audits
- evidence
- browser traces
- reproducible reports

If you want the shortest path to automating your life, build from your memory advantage:

- durable markdown
- daily ranking
- recurring heartbeats
- context distillation

Those are the two places where your existing repos are already unusually coherent.

# autoresearch Report

## What It Is

`autoresearch` is Karpathy's autonomous training-loop idea: let an agent mutate the training code, run a fixed-time experiment, evaluate, and iterate.

It is less about chatting directly with a model and more about building an automated research worker.

## Status

- Upstream repo: `/Users/rajeev/Code/karpathy-projects/autoresearch`
- Mac-compatible fork used for real execution: `/Users/rajeev/Code/karpathy-projects/autoresearch-macos`
- Device used: `mps`
- Result: upstream repo did not install on this machine; Mac fork completed prep and a full 5-minute training run

## Screenshot

![autoresearch proof](/Users/rajeev/Code/karpathy-projects/artifacts/autoresearch/autoresearch-proof.png)

## Upstream Reality On This Machine

The upstream Karpathy repo is pinned to CUDA-only PyTorch in `pyproject.toml`, so the direct install failed on Apple Silicon:

```text
error: Distribution `torch==2.9.1+cu128 ...` can't be installed because it doesn't have a source distribution or wheel for the current platform
```

That means the honest answer is:

- `karpathy/autoresearch` itself is not directly runnable on this Mac as shipped
- the linked Mac fork is runnable and demonstrates the intended workflow on this machine

## Setup I Used

Upstream failure reproduction:

```bash
cd /Users/rajeev/Code/karpathy-projects/autoresearch
uv sync
```

Runnable fork path:

```bash
cd /Users/rajeev/Code/karpathy-projects/autoresearch-macos
uv venv
uv sync
source .venv/bin/activate
python prepare.py --num-shards 1 --download-workers 2
python train.py
```

## What Happened

Fork prep:

- downloaded one training shard plus the pinned validation shard
- trained tokenizer in `6.6s`
- built token-byte lookup

Fork training:

- completed the full fixed training budget
- final `val_bpb` was `1.406771`
- training time was `301.2s`
- total run time was `447.8s`
- model size was `11.5M` params at depth `4`

## Logs And Artifacts

- Upstream install failure log: `/Users/rajeev/Code/karpathy-projects/artifacts/autoresearch/upstream-install-failure.log`
- Fork prep log: `/Users/rajeev/Code/karpathy-projects/artifacts/autoresearch/prepare-macos-fork.log`
- Fork train log: `/Users/rajeev/Code/karpathy-projects/artifacts/autoresearch/train-macos-fork.log`
- Screenshot: `/Users/rajeev/Code/karpathy-projects/artifacts/autoresearch/autoresearch-proof.png`

## How It Works

1. `prepare.py` downloads data and trains the tokenizer.
2. `train.py` runs a fixed-budget experiment.
3. An agent edits `train.py`.
4. The agent compares metrics, keeps good changes, and repeats.

The important interface is not the chat UI. It is the experiment loop plus the `program.md` instructions you give your coding agent.

## How To Use It For Coding Work

- Run an autonomous optimization loop on tiny local models while you sleep.
- Search for better hyperparameters or architectural tweaks automatically.
- Turn an agent into a small-scale ML research collaborator rather than a text assistant.

## How To Use It For Office Work

Directly, it is not a great fit for office productivity.

Indirectly, it can help if you want to:

- automate experiments on internal writing or classification models
- search for cheaper local models for internal workflows
- benchmark agent-generated model changes without hand-driving every run

## Recommendation

Use `autoresearch` if your goal is autonomous experimentation, not chat quality. On this Mac, the right practical path is the Mac fork, while keeping the upstream repo as the conceptual source of truth.

## Researched Ecosystem

The most relevant repos and projects I found are:

- [karpathy/autoresearch](https://github.com/karpathy/autoresearch): the original tiny fixed-budget autonomous experiment loop. It had `50,194` stars and `7,003` forks when I checked it.
- [miolini/autoresearch-macos](https://github.com/miolini/autoresearch-macos): the most directly useful fork for your machine. It had `1475` stars and `216` forks when I checked it.
- [trevin-creator/autoresearch-mlx](https://github.com/trevin-creator/autoresearch-mlx): MLX-based Apple Silicon port. It had `964` stars and `188` forks when I checked it.
- [jlippp/litesearch](https://github.com/jlippp/litesearch): a low-VRAM variant aimed at smaller NVIDIA cards. It had `10` stars when I checked it, but it is notable because it points toward cheaper commodity-hardware search loops.
- [SkyworkAI/DeepResearchAgent](https://github.com/SkyworkAI/DeepResearchAgent): a larger multi-agent planning and execution framework. It had `3273` stars.
- [K-Dense-AI/agentic-data-scientist](https://github.com/K-Dense-AI/agentic-data-scientist): a concrete example of turning iterative agent loops into business analytics and decision support. It had `584` stars.
- [MLSysOps/MLE-agent](https://github.com/MLSysOps/MLE-agent): an ML engineering and research copilot that wraps planning, papers, and code retrieval together. It had `1525` stars.
- [HazyResearch/minions](https://github.com/HazyResearch/minions): a strong “big model plans, small model executes” pattern, which is very relevant to your setup because it suggests using premium reasoning sparingly and cheap local loops aggressively.
- [ltjed/freephdlabor](https://github.com/ltjed/freephdlabor) and the related [project site](https://freephdlabor.github.io/): a customizable 24/7 research-lab pattern that is philosophically very close to what `autoresearch` becomes when expanded beyond a single `train.py`.

My read is that `autoresearch` is turning into a broader pattern:

- keep one metric fixed
- let agents mutate the system
- run many cheap trials
- keep only what improves the score

That pattern is spreading from tiny-model training into:

- data science
- research automation
- autonomous coding workers
- niche business-process optimization

## The Important Reframe

If your question is "how do I get rich or automate my life with this?", the winning move is probably not:

- pretraining general models from scratch

The winning move is more likely:

- use the `autoresearch` pattern on narrow tasks where better outputs clearly make or save money

In other words, treat `autoresearch` as a search-and-optimization engine for workers, not as a chatbot project.

## Best Practical Plays For You

### 1. Build A Revenue Worker Instead Of A General AI Product

Good targets have three properties:

- clear input and output
- clear score
- high enough business value that small quality gains matter

Examples:

- lead qualification for one niche
- outbound email personalization for one niche
- proposal or RFP triage
- invoice or expense categorization
- customer-support drafting for one vertical
- contract-risk extraction
- meeting-note to action-plan conversion
- code-review or PR summarization for engineering teams

This is where the pattern becomes monetizable:

- define the task
- define the metric
- let the agent improve prompts, routing, retrieval, model size, decoding, or fine-tuning settings
- keep the best-performing worker

### 2. Use Big Models Sparingly, Small Models Repeatedly

The most compelling architecture across the repos I looked at is:

- large model for planning, spec-writing, and judging
- smaller or local model for repeated execution

That is especially relevant to you because you already have a strong laptop and a coding-agent workflow. A realistic profitable setup is:

- cloud model writes the rubric and evaluates outputs
- local model or cheap API model handles the repeated work
- `autoresearch` tunes the local worker over time

That gives you:

- lower marginal cost
- privacy for some workloads
- better leverage from overnight search loops

### 3. Sell A Narrow Outcome, Not “An AI Agent”

If you want money, productize outcomes like:

- “turn inbox chaos into a prioritized action brief every morning”
- “turn sales calls into CRM updates and next-step emails”
- “turn GitHub/Linear/Slack noise into an engineering manager daily digest”
- “turn client docs into a first-draft proposal pack”
- “turn research notes into a weekly market memo”

People do not reliably pay for “autonomous research loops.”
They do pay for:

- more pipeline
- less admin
- faster delivery
- fewer missed follow-ups

## Strongest “Get Rich” Directions

### Agency First

The fastest path is probably a service business, not a standalone SaaS.

Why:

- you can manually close quality gaps
- you can start with one client
- you can collect real eval data quickly
- you can charge before the system is fully generalized

Best fit offers:

- AI-assisted market research for founders and investors
- sales research + personalized outbound generation
- engineering knowledge ops for software teams
- executive inbox and meeting automation
- vertical-specific document intake and drafting

Use `autoresearch` behind the scenes to improve your internal worker.

### Internal Tool For Your Own Deal Flow

If you want a solo-operator path, use it on your own funnel first:

- scrape or ingest opportunities
- score them
- summarize them
- draft outreach
- follow up automatically

Then sell the exact system once it is already making or saving you money.

### Data/Research Subscription

This is a better fit than generic “AI SaaS” if you like automation:

- pick one niche with changing information
- build a continuously improving research and synthesis loop
- deliver weekly or daily reports
- charge for the insight feed or premium custom alerts

Good examples:

- devtools market watch
- AI tooling watch
- procurement/RFP watch
- legal/regulatory watch for a niche
- startup ecosystem watch by sector

This lines up well with `freephdlabor` and `DeepResearchAgent` style workflows.

## Strongest “Automate My Life” Directions

### Personal Chief Of Staff

Use the pattern to optimize a worker that:

- reads calendar, notes, tasks, and email
- creates a daily brief
- drafts replies
- tracks commitments
- nags you on stale follow-ups

Score it on:

- tasks captured
- commitments correctly extracted
- draft usefulness
- false positive rate

This is one of the best practical home uses because the metric is measurable and the time savings are immediate.

### Personal Knowledge Distillation

Build a system that continuously turns your digital mess into:

- short summaries
- reusable notes
- next actions
- reusable templates

The money angle here is indirect but real: better retrieval and less context switching make you faster in every other income-generating project.

### Opportunity Radar

If your goal is wealth, automate the front end of opportunity finding:

- monitor GitHub, Reddit, HN, product launches, and niche communities
- cluster recurring pains
- estimate commercial potential
- draft service or product responses

This is the “agent factory” idea in a realistic form. Not “spawn startups automatically,” but:

- continuously detect pains
- rank them
- produce first drafts of solutions

## How I’d Use Your Current Setup

### Best immediate stack

- `nanochat` for a local assistant interface you can actually talk to
- `autoresearch-macos` or `autoresearch-mlx` for overnight optimization loops
- your coding agent for orchestration, eval design, and integration

### Best first monetizable project

I would not start with training a better general-purpose chat model.

I would start with one of these:

- engineering daily digest for GitHub + Linear + Slack + docs
- founder research assistant that turns raw company/account data into outreach briefs
- investor or operator market-watch reports for a narrow niche
- inbox-to-actions executive assistant

### Best first personal automation project

Build a worker that produces a daily operating brief with:

- today’s meetings
- open commitments from recent notes and email
- highest-leverage follow-ups
- draft replies
- blockers across your projects

Then use the `autoresearch` pattern to improve that brief over time based on your edits.

## A Concrete Plan If The Goal Is Money

1. Pick one narrow workflow worth at least `$500-$5000/month` to a real buyer.
2. Define a rubric with 3-5 scores, such as accuracy, usefulness, speed, and conversion impact.
3. Build the dumb first version with your coding agent and APIs you already trust.
4. Log every result and every manual correction.
5. Use the `autoresearch` pattern to search for better prompts, retrieval, routing, and small-model settings.
6. Sell the service before trying to generalize it.
7. Only productize once one narrow workflow is reliably valuable.

## A Concrete Plan If The Goal Is Life Automation

1. Pick one annoying recurring loop in your own life.
2. Make it measurable.
3. Build one worker that handles it end to end.
4. Review its output daily for two weeks.
5. Turn your corrections into an eval set.
6. Use the `autoresearch` pattern to improve the worker every night.

## Bottom Line

The clever play is not to ask:

- “How do I make money from small-model training?”

It is to ask:

- “Which valuable workflow can I score, optimize, and continuously improve with an agentic loop?”

That is where `autoresearch` becomes a business tool and a life-automation tool instead of just an interesting ML repo.

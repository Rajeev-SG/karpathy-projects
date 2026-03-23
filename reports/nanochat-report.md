# nanochat Report

## What It Is

`nanochat` is the most complete local stack of the three. It covers:

- dataset download
- tokenizer training
- base pretraining
- chat inference
- a local web UI

On this machine, I ran a reduced MPS demo and verified both CLI and browser flows.

## Status

- Repo: `/Users/rajeev/Code/karpathy-projects/nanochat`
- Environment: repo-local `uv` venv with `--extra cpu`
- Device used: `mps`
- Result: successful tokenizer training, base-model training, CLI inference, and web UI proof

## Screenshot

![nanochat UI proof](/Users/rajeev/Code/karpathy-projects/artifacts/nanochat/nanochat-web-ui.png)

## Setup I Used

```bash
cd /Users/rajeev/Code/karpathy-projects/nanochat
uv venv
uv sync --extra cpu
source .venv/bin/activate
export NANOCHAT_BASE_DIR=/Users/rajeev/Code/karpathy-projects/artifacts/nanochat/base
export WANDB_MODE=offline
export PYTORCH_ENABLE_MPS_FALLBACK=1
```

## Commands I Tested

Dataset bootstrap:

```bash
python -m nanochat.dataset -n 1 -w 2
python -m scripts.tok_train --max-chars=5000000 --doc-cap=4000 --vocab-size=4096
```

Reduced base training:

```bash
python -m scripts.base_train \
  --run=demo-mps \
  --device-type=mps \
  --depth=4 \
  --aspect-ratio=32 \
  --head-dim=32 \
  --window-pattern=L \
  --max-seq-len=128 \
  --device-batch-size=4 \
  --total-batch-size=1024 \
  --eval-every=10 \
  --eval-tokens=4096 \
  --core-metric-every=-1 \
  --sample-every=10 \
  --num-iterations=20 \
  --save-every=-1 \
  --model-tag=demo-d4
```

CLI chat proof:

```bash
python -m scripts.chat_cli -i base -g demo-d4 --device-type=mps -p 'Hello, who are you?'
```

Web UI proof:

```bash
python -m scripts.chat_web -i base -g demo-d4 --device-type=mps --host 127.0.0.1 -p 8010
```

## What Happened

- Dataset bootstrap succeeded with one training shard plus the validation shard.
- Tokenizer training succeeded with a reduced `4096` vocab.
- Base training completed and saved a checkpoint at step `20`.
- CLI chat inference worked.
- The local web UI loaded and answered a prompt in-browser.

The base model is still very undertrained, so responses are mostly garbage text. That is expected for this tiny proof run.

## Notes On SFT

I also started a tiny SFT pass. Dataset hydration worked, but the first MPS compile path was too slow for the value of this demo, so I stopped there and used `base` source for the UI proof instead.

That means:

- browser proof is real
- chat stack is real
- model quality is demo-grade, not useful-grade

## Logs And Artifacts

- Dataset log: `/Users/rajeev/Code/karpathy-projects/artifacts/nanochat/dataset.log`
- Tokenizer log: `/Users/rajeev/Code/karpathy-projects/artifacts/nanochat/tok_train.log`
- Base train log: `/Users/rajeev/Code/karpathy-projects/artifacts/nanochat/base_train.log`
- CLI log: `/Users/rajeev/Code/karpathy-projects/artifacts/nanochat/chat_cli.log`
- Web log: `/Users/rajeev/Code/karpathy-projects/artifacts/nanochat/chat_web.log`
- Screenshot: `/Users/rajeev/Code/karpathy-projects/artifacts/nanochat/nanochat-web-ui.png`

## How It Works

1. `nanochat.dataset` downloads parquet shards.
2. `scripts.tok_train` builds the tokenizer and token-byte lookup.
3. `scripts.base_train` trains a base model checkpoint.
4. `scripts.chat_cli` and `scripts.chat_web` load a checkpoint and generate responses.

This is the closest repo here to a real local assistant product.

## How To Use It For Coding Work

- Build a local coding assistant tuned to your codebase vocabulary and conventions.
- Fine-tune on internal code-review language, bug triage phrasing, or repetitive support replies.
- Experiment with retrieval-light local assistants where privacy matters more than model quality.

## How To Use It For Office Work

- Build a private local assistant for recurring response drafts, internal FAQ, or meeting-note phrasing.
- Fine-tune identity and tone for internal helpers or persona-driven assistants.
- Use the web UI as a simple local chat surface for narrow-domain knowledge.

## Recommendation

Use `nanochat` if you want the most practical starting point for a local assistant you can actually talk to. It is the best fit of the three for coding help, internal knowledge helpers, and office-task experimentation.

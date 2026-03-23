# nanoGPT Report

## What It Is

`nanoGPT` is Karpathy's minimal GPT training repo. It is best for:

- learning the training loop end to end
- small local experiments
- quick fine-tuning or toy-model prototyping

On this machine, I ran a reduced Shakespeare character-level training demo on Apple Silicon via `mps`.

## Status

- Repo: `/Users/rajeev/Code/karpathy-projects/nanoGPT`
- Environment: local `uv` venv in repo
- Device used: `mps`
- Result: successful local training and sampling

## Screenshot

![nanoGPT proof](/Users/rajeev/Code/karpathy-projects/artifacts/nanogpt/nanogpt-proof.png)

## Setup I Used

```bash
cd /Users/rajeev/Code/karpathy-projects/nanoGPT
uv venv
source .venv/bin/activate
uv pip install torch numpy transformers datasets tiktoken wandb tqdm
PYTORCH_ENABLE_MPS_FALLBACK=1 python data/shakespeare_char/prepare.py
```

## Commands I Tested

Training:

```bash
cd /Users/rajeev/Code/karpathy-projects/nanoGPT
source .venv/bin/activate
PYTORCH_ENABLE_MPS_FALLBACK=1 python train.py config/train_shakespeare_char.py \
  --device='mps' \
  --compile=False \
  --eval_iters=20 \
  --eval_interval=50 \
  --log_interval=10 \
  --block_size=64 \
  --batch_size=12 \
  --n_layer=4 \
  --n_head=4 \
  --n_embd=128 \
  --max_iters=200 \
  --lr_decay_iters=200 \
  --dropout=0.0 \
  --out_dir='out-shakespeare-char-mps-demo'
```

Sampling:

```bash
cd /Users/rajeev/Code/karpathy-projects/nanoGPT
source .venv/bin/activate
PYTORCH_ENABLE_MPS_FALLBACK=1 python sample.py \
  --out_dir='out-shakespeare-char-mps-demo' \
  --device='mps' \
  --dtype='float32' \
  --compile=False \
  --num_samples=3 \
  --max_new_tokens=180 \
  --start='ROMEO:'
```

## What Happened

- Dataset prep succeeded.
- Training reached `val loss 2.4530` at step `200`.
- Sampling succeeded from the saved checkpoint.
- Output quality was still toy-level, but coherent enough to prove the loop works.

## Logs And Artifacts

- Train log: `/Users/rajeev/Code/karpathy-projects/artifacts/nanogpt/train.log`
- Sample log: `/Users/rajeev/Code/karpathy-projects/artifacts/nanogpt/sample.log`
- Screenshot: `/Users/rajeev/Code/karpathy-projects/artifacts/nanogpt/nanogpt-proof.png`

## How It Works

1. `prepare.py` converts raw text into token binaries.
2. `train.py` runs a straightforward GPT training loop.
3. `sample.py` loads the checkpoint and generates text.

This repo is the easiest of the three to understand by reading the code directly.

## How To Use It For Coding Work

- Fine-tune a tiny code model on internal style guides, snippets, or DSLs.
- Learn exactly how checkpointing, batching, and sampling fit together before moving to larger stacks.
- Prototype a custom local autocomplete or code-suggestion model without a large framework.

## How To Use It For Office Work

- Train tiny style experiments on meeting notes, template responses, or internal vocabulary.
- Use it as a teaching/demo artifact for how LLMs are trained rather than as a production office assistant.
- Create tiny domain-specific text generators for narrow tasks where quality demands are modest.

## Recommendation

Use `nanoGPT` when you want the clearest training code and the least abstraction. It is not the best repo here for a polished assistant experience, but it is the best one for learning and controlled experimentation.

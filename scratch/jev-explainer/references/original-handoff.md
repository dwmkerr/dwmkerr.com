# Handoff — "Forward pass" explainer for dwmkerr.com

Pick this up in local Claude Code by pasting this file in and saying
"continue from this handoff; the animation is in forward-pass.html".

## What this is
An animated, diagrammatic explainer for a blog post on **forward-pass
(decision) models vs generative LLMs** — why a classifier is cheap, and why
it's a modern take on BERT+head. Companion to the prose notes below.

## Deliverable
`forward-pass.html` — a single self-contained file (inline CSS + JS, no build
step; only external dep is IBM Plex from Google Fonts). Currently published as
a Claude artifact (v2): https://claude.ai/artifact/14Kqp7sD7kw34ZNjNPvt2X

## Design decisions (settled)
- **One** left→right transformer block, not two panels. (v1 had dual panels +
  KV meter + compare strip — rejected as too complex.)
- A **sweep crossing the block = one forward pass**. This is the core metaphor.
- A **Generate / Classify toggle** reuses the same block:
  - Generate: each sweep emits one token, token appends to input (dashed
    "append & repeat" loop arrow), counter climbs → ends at **500 passes**.
  - Classify: one sweep → label-logit readout (`allow 0.96 / block 0.04`),
    counter stays **1**.
- Big passes counter + one caption line carry the punchline.
- Accent shifts amber (generate) ↔ teal (classify).
- IBM Plex Sans/Mono; full light+dark theming via CSS tokens; respects
  prefers-reduced-motion; auto-plays on scroll-into-view with a pause button.

## Open questions / next steps
1. **Layer detail**: layers are abstract columns. Could draw them as stacked
   attention/FFN rows — but that pushes back toward "complex". Decide.
2. **Blog embed**: artifact isn't directly embeddable. Need a blog-ready
   version matched to the dwmkerr.com stack (Jekyll/Hugo/Astro — TBD). Likely
   an inline `{% raw %}`/partial, or an `<iframe>` to a standalone page.
3. **Augment the notes**: add a one-line tl;dr at top + drop the explainer
   after the "Why generation is expensive" section.

## Source notes (the prose this is built from)
"Forward pass only" = the model reads the input once and outputs a decision,
no token-by-token generation. Cheap and parallel; essentially a classic
classifier on a modern backbone.

- **Prefill**: whole prompt processed in one parallel pass (GPUs good at this).
- **Decode**: one forward pass per output token, sequential (token N needs
  N−1). 500-token answer = 500 passes + growing KV cache + sampling.
- **Decision model**: skips decode. One pass, read the last position — small
  classification head or logits of label tokens (Yes/No, A/B/C). Cost ≈ prefill
  alone; compute-bound, batches well → thousands scored in parallel at ms
  latency. Often small/distilled → cheaper still.
- **Like an older classifier?** Yes — BERT+head / cross-encoder reranker. What
  changed: stronger pretrained backbone (less labelled data); policy/criteria
  in the prompt (one model, many decision types — Llama Guard-style); label-
  token logits give a calibratable confidence score.
- **Uses**: guardrails, routers, rerankers, reward models (RL), LLM-as-judge
  with constrained output.
- **Trade-off**: can't reason step by step first; fixed label set; accuracy
  drops on multi-step decisions. Pattern: cheap classifier on everything,
  escalate low-confidence cases to a full generative model.

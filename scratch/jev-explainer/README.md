# Jev article: visual explainer ideas

Collected on 14 October 2026. This folder contains the prototypes, references and thinking from the discussion about improving the [Jev article](../../dwmkerr.com/content/post/2026/decision-models-understanding-jev/index.md).

## Intent

Help a reader who is not close to AI understand enough to follow the difference between generating text and producing a decision. Start with a familiar example and an observable change. Introduce technical names after the reader has seen the idea they describe.

The latest direction is to work from the reader's needs and first principles. The first gallery's writing and visuals were too complex and too reminiscent of Claude artifacts. Keep that work for comparison, but do not treat its aesthetic or architectural diagrams as the target.

## Open the work

| File | What it contains | Status |
| --- | --- | --- |
| [Typewriter vs stamp](typewriter/index.html) | The second diagram: side by side, same shared fraud input (state plus three transactions with the QuickCoin near-miss), a coaxed completion model typing JSON character by character over three calls versus a decision model stamping all answers in one pass with probability bars. Counters show calls/passes/tokens, no ms or prices; both sides reach the same verdicts. Spec in [typewriter/BRIEF7.md](typewriter/BRIEF7.md). | Latest, 15 Oct. Awaiting a pick between sb01 (restrained) and sb02 (bolder). |
| [Galaxy round 6](galaxy/round6/index.html) | Two variants on the round-5 winner z02: solid dark buttons everywhere, hover on any sentence word (including future ones) plays its step, weights sparkle with no travelling wave, and a classic icon transport bar (back to start, step back, play/pause, step forward) around the step dots. za01 restrained, za02 bolder pill bar. Spec in [galaxy/round6/BRIEF6.md](galaxy/round6/BRIEF6.md). | za02 chosen, 15 Oct: the current final. Copied to the llms-visualised repo as draft/word-galaxy.html with a one-shot prompt beside it. |
| [Galaxy round 5](galaxy/round5/index.html) | Two variants on the round-4 winner y01, fixing the galaxy hole: the sphere's centre is the most visibly populated region, directly behind the model box, with the idle weights shimmer removed. z01 makes the box semi-opaque so dots show through it; z02 keeps the box solid with dots dense up to its border. Spec in [galaxy/round5/BRIEF5.md](galaxy/round5/BRIEF5.md). | z02 chosen, 15 Oct: tracked as current direction. |
| [Galaxy round 4](galaxy/round4/index.html) | Three iterations on the round-3 winner x01, each combining all three notes: spherical galaxy densest behind the diagram's centre, mouseover highlighting a word in the exact step style, and the causal chain word, weights fire, weights reach into the galaxy, the lit words interconnect and relate back to the origin word, attention arrows unchanged; plus a scrubber beneath the diagram (Previous, one dot per step, Next). Spec in [galaxy/round4/BRIEF4.md](galaxy/round4/BRIEF4.md). | y01 chosen, 15 Oct: tracked as current direction. |
| [Galaxy round 3](galaxy/round3/index.html) | Three iterations on the round-2 winner w10: x01 centre-dense galactic core, x02 active words fly in front of the model box above the context dots, x03 the weights/words relation made visible (green vector passes through the static blue lattice, which lights but never moves). Conceptual framing in [galaxy/round3/BRIEF3.md](galaxy/round3/BRIEF3.md). | x01 chosen, 15 Oct: tracked as current direction. |
| [Galaxy round 2](galaxy/round2/index.html) | Ten refinements of the round-1 winner v06: boxed input words, galaxy hugging the diagram, spin that swings the active word's cluster above the sentence, hover step-replay, blue weights-dot matrix in the model box, wrapping context row. Spec in [galaxy/round2/BRIEF2.md](galaxy/round2/BRIEF2.md). | Latest, 14 Oct. Awaiting feedback. |
| [Galaxy gallery](galaxy/index.html) | Ten iterations of the galaxy concept: sentence with the ambiguous word "free" stepping left to right, backwards attention arrows, faint lines into a particle galaxy of words whose freedom cluster lights up, context blocks filling the model box, continuation generated below. Spec in [galaxy/BRIEF.md](galaxy/BRIEF.md). | Latest, 14 Oct. Awaiting feedback. |
| [Pipeline prototype](pipeline/index.html) | First working animation in the chosen register (Transformer Explainer > FT > TF Playground): input token chips, model block, sankey ribbons, generate/decide toggle, pass counter. Generate loops the winning candidate back into the input; decide scores allow/review/block in one pass. Site palette. | Latest, 14 Oct. Awaiting feedback; byte-model retrofit is the second application of this language. |
| [Exemplar diagrams](exemplars/index.html) | Thirty-four real diagrams captured from the web (48 screenshots with source links): AI/ML explainers, systems/infrastructure, interactive classics and comics, editorial and engineering blogs. Most animated or interactive; stills link to the live pages. Rebuilt with `exemplars/build.py` from the per-agent `*.jsonl` files. | Latest, 14 Oct. Feedback round: pick favourites; next step is to translate the winners into the Jev generate-versus-decide animation. |
| [Style gallery round 2](style-gallery/index.html) | Twenty-six tiles built around the round-1 survivors: terminal family (paper terminal on the site palette is the priority tile), retro technical recoloured to the site palette, product grammar evolved (Anthropic/Stripe/Excalidraw/sankey/fine-liner/Linear), and eight research wildcards from acclaimed explainer authors. External research specs and screenshots in [style-gallery/research/](style-gallery/research/). | Latest, 14 Oct. Awaiting a style pick. |
| [Style gallery round 1](style-gallery/round1.html) | Thirty tiles: six diagram grammars in a neutral skin plus editorial, engineering, digital and illustrative styles. Feedback: too basic overall; survivors were terminal, mid-century Scientific American (palette too close to Anthropic) and the Anthropic grammar. | Preserved. |
| [Comparison gallery](comparison-gallery/index.html) | Three word-heavy treatments of the payoff animation. Feedback: all rejected; too wordy, should be abstract left-to-right boxes. | Superseded by the style gallery. See [PROPOSAL.md](PROPOSAL.md) for the research and principles (still valid apart from the word-first framing). |
| [Start with the words](transformer-first-principles/index.html) | Ten short studies, four frames each: context, sentence completion, pronouns, useful clues, word order, learned patterns, tokens, growing text, supplied versus generated text, and categories versus sentences. | Prerequisite lessons; no direction has been selected yet. |
| [Original gallery](transformer-explorations/index.html) | Twelve interactive visual approaches, with source variants, metadata, a template and an assembly script. | Preserved; feedback was that both presentation and explanations were too complex and Claude-styled. |
| [Inside a Byte Model](references/inside-a-byte-model.html) | The actual reference supplied in Downloads, showing specific objects changing through a step-by-step explanation. | Reference for the teaching interaction; not a style to copy wholesale. |
| [Original forward-pass sketch](references/original-forward-pass.html) | The Generate / Classify animation from the initial handoff. | Earlier reference; too abstract for the intended starting point. |
| [Original handoff](references/original-handoff.md) | Initial thinking about forward-pass classifiers and possible article integration. | Archived context; later reader-first guidance takes precedence. |

The HTML files are self-contained and can be opened directly in a browser. Copies previously placed in Downloads have been left alone.

## Briefs and research

- [Reader brief](transformer-first-principles/READER-BRIEF.md): audience, essential takeaway, omissions and a 30-second comprehension test.
- [Visual brief](transformer-first-principles/VISUAL-BRIEF.md): ten simple interactions and a limit on how much to show at once.
- [Accuracy notes](transformer-first-principles/ACCURACY-NOTES.md): safe simplifications, misleading shortcuts to avoid, and the eventual bridge to Jev.
- First-round research: [FT and editorial examples](transformer-explorations/research-editorial.md), [Anthropic and model mechanics](transformer-explorations/research-mechanism.md), and [spatial explanations](transformer-explorations/research-spatial.md).
- [Related graphics-tooling research](../research/webgpu-explainers/recommendation.md) already exists elsewhere in scratch. It is a separate implementation resource, not a requirement to introduce 3D or more machinery into the opening explanation.

## What the article could gain

- A concrete explanation of why repeatedly generating text differs from returning category scores.
- Context on older classifiers and modern pretrained language models, with clear limits on what is known about Jev's own implementation.
- A distinction between avoiding generation and sharing context across many questions through fan-out.
- A clearer account of confidence, calibration and escalation for uncertain decisions.
- More precise performance comparisons: the current sample harness runs ordinary LLM requests sequentially, so the timing table does not isolate an architectural advantage. A long answer versus one decision also does not establish a universal speed ratio.

These remain ideas for the article. The article itself was not edited during this exploration.

## Continue from here

Review the latest studies as someone with no architecture background. The strongest candidate starting points from the brief are 1, “Which bank?”, and 8, “How does an answer grow?”. Neither has been selected by the user yet.

Choose a small lesson based on what the reader can explain after watching it. Then build the bridge to direct decisions and decide where it belongs in the article. Avoid making the reader learn a transformer component diagram before understanding the useful distinction.

The original upstream handoff and sketch came from `dwmkerr/dwmkerr`, branch [`forward-pass-explainer`](https://github.com/dwmkerr/dwmkerr/tree/forward-pass-explainer/writing-professional/forward-pass-classifiers), commit `20b29fd229e2acb1ffab0e548ebaf6c30afd4d2e`. The archived copies use that exact commit.

To regenerate the first gallery after editing its source variants, run from the repository root:

```sh
python3 scratch/jev-explainer/transformer-explorations/build.py
```

The latest gallery is edited directly in `transformer-first-principles/index.html`. Its 40 frames, controls and desktop/mobile layouts were checked before this move. Both prototype folders were moved from `_wip/` and verified file-for-file without content changes.

This repository ignores `scratch/` in Git. Everything here is local unless explicitly added to version control later.

# Proposal: the generate-versus-decide visual

Written 14 October 2026, after a research pass over the FT transformer explainer, Anthropic's engineering diagrams, the llms-visualised repo and the existing briefs in this folder. The new prototype is [comparison-gallery/index.html](comparison-gallery/index.html).

## What the research found

**FT, "Generative AI exists because of the transformer".** The prompt stays fixed on screen; candidates for the next word appear as chips colored by score on a single heat ramp (`#ffcd7f` to `#94310c`); the winner joins the sentence and the process repeats. Scroll drives the steps. The credits state that the probabilities are conceptual. The lesson: persist the state, move only the candidates, and let repetition carry the explanation.

**Anthropic engineering diagrams** (Building Effective Agents and related posts, verified by sampling the published PNGs). One rounded box per role, no internals, ever. Color means role: the LLM is always the same green box (`#eff5eb` fill, `#b0d993` border), endpoints are clay pills, infrastructure is lavender. Loops are drawn as two opposing curved arcs, not a flowchart back-edge. Dashed means optional or repeated. Fewer than ten words of labels; the explanation lives in prose. Diagrams sit in generous whitespace on a white canvas.

**llms-visualised** (dwmkerr.github.io/llms-visualised). Stage-stepped, one new idea per stage, question-as-title. A five-color concept palette is shared between inline text chips and the 3D scene, so prose and picture reinforce each other. The unpublished `wip/autoregressive` chapter already contains the loop grammar: tokens flow into a model cube, a distribution appears, the chosen token arcs back, the sequence grows. The palette, chip style and staging transfer to 2D; the fog, glow and camera work do not.

**Existing briefs here.** The reader brief, visual brief and accuracy notes remain the constraint set: words before machinery, one change per frame, no invented speed ratios, a decision output is a different trained readout rather than a compressed sentence.

## Design principles for the series

1. **White page; the words are the diagram.** Dark text, Arial or the site's sans, no cards, chrome or panels. Matches the blog and the latest studies.
2. **Color means role, never decoration.** Ink for given text, blue `#075bde` for what the model writes, green `#1a7f4b` for decision scores, grey for alternatives, one heat ramp when scores need comparing. The same mapping in prose and picture.
3. **The model is one box, always the same box.** A plain rounded rectangle labelled "model", never internals. Reuse it across every post so familiarity accumulates.
4. **Repetition is a circle; a decision is a straight line.** The generate loop is drawn as a return arc; the classifier is a single pass through. That visual contrast is the whole argument, so nothing else should compete with it.
5. **State persists and grows in place.** The input is never redrawn; new words join it visibly, so the reader sees output become input.
6. **One change per frame, one short caption.** Next and Play, legible when paused, reduced motion gets the same states instantly.
7. **Honest numbers.** Count passes, not milliseconds. Label scores illustrative. No universal speed ratios.

## Recommended article structure

1. A small prerequisite lesson in the "Refresher - Completion Models" section: a sentence growing one word per pass (treatment A, or study 4 from the first-principles set). No box yet; the reader just sees the loop in words.
2. The payoff visual at the top of "Decision Models vs Completion Models": the box-and-loop comparison (treatment B). The box is earned because the reader has already seen the loop.
3. Embed as a GIF in the post, linking to the interactive page, the same pattern as `llms-visualised.gif`. The interactive version could live as a new llms-visualised chapter or a page on dwmkerr.com.

## The three treatments in the gallery

- **A, Just the words.** Two columns, same input: an answer grows word by word with a pass counter, a decision returns three scored categories in one pass. Lowest risk, weakest as a reusable diagram language.
- **B, Box and loop.** Anthropic grammar adapted to the blog style: input box, model box, output; a dashed return arc for generation; the arc disappears and score bars appear for the decision. Strongest candidate for the series style.
- **C, Scored candidates.** FT grammar: persistent reply, heat-colored candidate chips, chosen word appends; the final frame scores the three categories once. Best at explaining *why* each pass exists; heavier than A or B.

Recommendation: **B for the article's payoff visual**, with A's pass counters folded into it, and C held back as the mechanism deep-dive if a later post needs it.

## Tooling

Plain HTML, SVG and CSS in this repo is sufficient; nothing here needs Claude Design, 3D or another frontier model for the drawing. The editor skill (GPT via Codex) reviewed the gallery copy and its fixes are applied. GIF capture for the post can reuse the existing article pattern.

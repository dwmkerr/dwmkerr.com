# Galaxy concept brief

Dave's spec, 14 Oct 2026. Ten parallel iterations, each in `galaxy/vNN-slug/index.html`, self-contained.

## The concept

A single screen, three horizontal bands, with a particle "galaxy" of words behind everything:

1. **Top band: the input sentence.** A short sentence reading left to right, FT-explainer style. It must contain the word **"free"** because "free" is ambiguous (freedom vs no-cost). Suggested sentence: `The prisoner was finally set free` (adjust phrasing if needed, keep "free").
2. **Middle band: the model.** One rounded-edge box representing the LLM. As the animation steps through each word of the sentence, a small block for that word appears inside the box (context accumulating). Words are the tokens; never say "token" without need.
3. **Bottom band: generation.** After the sentence is consumed, the model generates a continuation word by word below the box (e.g. `after ten years inside.`). Each generated word also joins the context blocks in the middle.

## The galaxy

Behind the whole diagram: a cloud of very tiny faint words, fainter with distance, slowly drifting. Like a particle system / 3D point cloud / galaxy of all the words the model knows. It must contain two visible semantic clusters among the noise:

- liberty cluster: freedom, release, escape, liberty, parole, unchained...
- price cluster: gratis, $0, no-cost, discount, bargain, complimentary...

## The animation, step by step

1. Words of the sentence highlight one at a time, left to right.
2. When a word highlights, **green arrows** pop out from it to the **previous** words in the sentence (attention is causal/backwards only — never draw arrows to later words). Arrow strength can vary (e.g. "free" attends strongly to "prisoner" and "set").
3. At the same time, **incredibly faint lines** reach from the highlighted word into the galaxy: the semantic network lighting up. When "free" is processed, the liberty cluster brightens strongly and the price cluster only faintly — that is the money shot: attention to previous words disambiguates meaning.
4. A block for the word drops into the model box.
5. After the last input word: generation begins. Each output word appears bottom band, lights its own galaxy region, joins the context blocks, and the next word follows (the loop).

## Constraints (from ACCURACY-NOTES)

- Attention arrows backwards only.
- No speed claims, no timings. Pass/step counts fine.
- Label any scores illustrative.
- Words stand in for tokens.

## Craft requirements

- Self-contained single `index.html`. CDN scripts allowed (cdnjs/jsdelivr, exact pinned versions) e.g. three.js if you use WebGL. Canvas 2D is equally welcome; choose per your variation.
- Play / Step / Reset controls. `prefers-reduced-motion`: show final state, skip motion.
- Must run smoothly when opened via file:// or localhost. Target ~60fps; cap particle counts sensibly.
- Site palette as the base unless your variation says dark: `--bg:#faf9f6; --ink:#24292f; --muted:#6e7681; --faint:#d8d5cd; --accent:#1a7f37` (green = attention arrows). Mono stack: ui-monospace, SF Mono, Menlo. Sans: -apple-system stack.
- FT heat ramp available for scores if needed: #ffcd7f → #e8871e → #b74106 → #94310c.
- No em dashes in any on-page copy. Keep copy minimal; the diagram carries the explanation.
- Design DNA (winners Dave picked): Transformer Explainer (Georgia Tech), FT "Generative AI exists because of the transformer", TensorFlow Playground. Concrete data flowing through a visible process; motion IS the process.

## Verification

Do NOT use browser tools or MCP servers; just write the file. The orchestrator screenshots everything afterwards. Re-read your own JS for syntax errors before finishing.

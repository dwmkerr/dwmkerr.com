# Galaxy round 5 brief

Dave's feedback, 15 Oct 2026. Round 4 winner: **y01** (faithful heir). It is the base: read `../round4/y01/index.html` and keep everything it does (engine, causal chain phases, hover replay, scrubber, Play/Reset, reduced motion, accuracy rules from `../BRIEF.md`, no em dashes, self-contained HTML, three.js r128 UMD pinned via classic script tag).

Two fixes apply to BOTH iterations:

1. **No idle shimmer.** Remove the wave/shimmer the blue weights dots run before any step has fired. Weights are completely dormant (base faint state) until a step actually fires. Firing behaviour during steps is unchanged.

2. **No hole in the galaxy (the misunderstanding to fix).** The galaxy is a sphere whose centre sits behind the model box, so the MOST VISIBLY POPULATED region of the page must be directly behind the main diagram (model box and its surroundings). y01 currently dims particles over the diagram so hard that the centre reads as an empty ring: exactly wrong. Remove (or nearly remove) the over-diagram legibility mask. Legibility comes from each core dot being individually small and faint, not from masking a region. Density carries the read: dense and faint in the middle, sparser outward. Word quads (readable words in the galaxy) may still avoid sitting directly over text, but the dot field must visibly continue behind the diagram with NO hole.

## The two iterations (one difference)

### z01-through-box
The model box becomes semi-opaque paper (background roughly 88 to 92 percent opacity) so the dot field shows faintly THROUGH the box. The sphere visibly continues behind it. Text, chips, weights dots and borders keep full contrast on top; tune dot alpha under the box so copy stays perfectly readable.

### z02-solid-box
The model box stays fully opaque paper. Dots are dense right up to its border on every side (and dense in the gaps between sentence, box and output line) so the sphere reads as passing behind a solid card. No dimming band around the box edges.

## Output

One self-contained index.html per iteration:
`galaxy/round5/z01-through-box/index.html`
`galaxy/round5/z02-solid-box/index.html`

## Verification

No browser tools or MCP servers. `node --check` the extracted JS. Orchestrator screenshots afterwards. Report file path + 2-line description.

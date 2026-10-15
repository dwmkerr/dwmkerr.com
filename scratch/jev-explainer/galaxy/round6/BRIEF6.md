# Galaxy round 6 brief

Dave's feedback, 15 Oct 2026. Round 5 winner: **z02-solid-box**. It is the base: read `../round5/z02-solid-box/index.html` and keep everything it does (engine, dense sphere centre with no hole, solid box, dormant weights at idle, causal chain, scrubber state machine, reduced motion, accuracy rules from `../BRIEF.md`, no em dashes, self-contained HTML, three.js r128 UMD pinned via classic script tag).

Five notes apply to BOTH iterations:

1. **All buttons solid.** Every control is a solid dark button in the style of the current Next button (dark fill, light text). No bordered/outline chips.

2. **Hover on ALL sentence words.** Hovering ANY word in the top sentence plays its step animation, whether or not the timeline has reached it yet. Today hover only works on already-processed words (on "was" you can hover "The" and "prisoner" but not the following words). Hovering a future word shows what its step WILL look like (its attention arrows to the words before it, its weights firing, its cluster swinging overhead); mouse out restores the real current state. Pointer devices only, as today.

3. **No waves in the weights.** Remove the travelling wave through the blue weights dots when a step fires. Keep only the sparkling: the random lit subset flickering/sparkling alive. Firing = the subset sparkles up; no sweep across the matrix.

4. **Classic transport controls.** Replace the current control set (Previous / Next word-labelled buttons plus the separate Play and Reset row) with one classic transport bar, icon buttons, no word labels: back to start (restart, also serves as reset), step back, play/pause toggle, step forward. Keep the step dots in the centre of the bar (clickable, as today). Solid dark buttons per note 1. Use clean inline SVG or text glyphs for icons; include aria-labels. Layout: one row, icons left or flanking the dots, your craft call, but one coherent bar.

5. **Everything else of z02 unchanged.** Galaxy density, solid box, context chips, generation, legibility.

## The two iterations

Same spec, two interpretations: y01-style restraint vs slightly bolder craft. Differ where the spec leaves room (icon design, bar layout, hover-on-future-word choreography, sparkle character). Both excellent.

### za01-transport
### za02-transport-bold

## Output

One self-contained index.html per iteration:
`galaxy/round6/za01-transport/index.html`
`galaxy/round6/za02-transport-bold/index.html`

## Verification

No browser tools or MCP servers. `node --check` the extracted JS. Orchestrator screenshots afterwards. Report file path + 2-line description.

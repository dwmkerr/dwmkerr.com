# Galaxy round 4 brief

Dave's feedback, 15 Oct 2026. Round 3 winner: **x01-core-galaxy**. It is the base for everything here: read `../round3/x01-core-galaxy/index.html` and keep its engine, mechanics and feel (three.js r128 UMD pinned via classic script tag, shader dots + atlas word quads, centre-weighted galaxy, slerp cluster swing, hover replay, DOM diagram with boxed input words, blue weights matrix, wrapping CONTEXT row, Play/Step/Reset, reduced motion, accuracy rules from `../BRIEF.md`, no em dashes, self-contained HTML).

Unlike round 3, every iteration applies ALL FOUR notes below. The three iterations are three interpretations of the same spec: same requirements, different craft choices (choreography, timing, density tuning, visual treatment). Make each genuinely different where the spec leaves room, and excellent everywhere.

## The four notes (all apply to every iteration)

1. **Spherical core density.** The galaxy must be denser in the middle: not just a band surrounding the diagram, but dots genuinely BEHIND the diagram, like a 3D sphere most dense at its centre. The centre of that sphere sits behind the centre of the diagram. Density falls off radially in all three axes. Keep the diagram legible: the deepest/densest particles are the faintest (x01 already dims core particles and pushes them deep in z; push the spherical read further, visible dots directly behind the model box and sentence, not an empty hole).

2. **Mouseover = step style.** Hovering a processed word must highlight it in EXACTLY the same style as when Step reaches it: same word highlight treatment (colour, border, lift), same backwards attention arrows, same cluster swing overhead, same galaxy lines, same weights firing. Today's hover replay is close; make it visually identical to the live step so hover is a true replay, not a paler echo. Mouse out restores current state. Pointer devices only.

3. **The causal chain (the headline feature).** When a word is picked (step or hover), the order of events makes causality readable:
   a. The word highlights.
   b. A random-looking subset of the blue weights dots in the model box lights up (the parameters that touch this word).
   c. Lines reach FROM those lit weights INTO the galaxy, to the word's cluster: the weights trigger the cloud of words.
   d. Within that lit set of galaxy words, a few random pairs connect to each other with faint lines (the related words interrelate, a little semantic subgraph lighting up).
   e. Lines also connect the lit galaxy words back to the origin word in the sentence (they relate to the word being processed).
   f. Backwards attention arrows to earlier sentence words remain exactly as before, alongside all of this.
   The story: choose a word, the weights fire, the weights light up a region of word space, that region is interconnected and tied back to the origin word. Keep each phase readable (stagger them, roughly 150 to 400 ms apart); do not dump all lines at once. Lines into the galaxy stay faint; green is for attention; blue for weights; galaxy connections can be a faint ink or dim green, pick one and be consistent.

4. **Scrubber.** Beneath the diagram, a scrubber like a slide-deck pager: a `Previous` button (left, bordered chip, disabled at start), one small dot per step (centre; filled dot = current step, grey = the rest; clicking a dot jumps to that step's state), and a `Next` button (right, solid dark, arrow). Steps = each input word consumed plus each generated word. Next advances one step (same as Step today), Previous rewinds one step: the galaxy, weights, context row and sentence highlights must all restore to that step's state, so state per step must be reconstructable (re-run the timeline to step N or keep per-step snapshots). Keep Play and Reset working with the scrubber in sync; the existing Step button can be dropped if Next replaces it cleanly. Style it on the site palette (paper background, ink text, muted borders), not the screenshot's pure black, but same layout grammar: Previous left, dots centre, Next right.

## Output

One self-contained index.html per iteration at:
`galaxy/round4/y01/index.html`
`galaxy/round4/y02/index.html`
`galaxy/round4/y03/index.html`

(Agent assigns its own folder; see task prompt.)

## Verification

No browser tools or MCP servers. `node --check` the extracted JS. Orchestrator screenshots afterwards. Report file path + 2-line description.

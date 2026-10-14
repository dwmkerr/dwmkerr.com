# Galaxy round 3 brief

Dave's feedback, 14 Oct 2026. Round 2 winner: **w10-threejs-max** ("absurdly cool"). It is the base for everything here: read `../round2/w10-threejs-max/index.html` and keep its engine, mechanics and feel (three.js r128 UMD pinned, shader dots + atlas word quads, slerp swing, hover replay, DOM diagram, weights matrix, wrapping context, Play/Step/Reset, reduced motion, accuracy rules from `../BRIEF.md`, no em dashes). Each iteration changes ONE thing well.

## The conceptual model (applies to all three, especially x03)

- The galaxy is the model's word space (embedding space). Every word is a point, a vector, in that space. Green = vectors currently in play.
- The blue dot matrix is the model's parameters: a fixed lattice. It NEVER moves or rearranges. It was shaped by training and is frozen at inference.
- A forward pass is the static lattice transforming the moving points: a word's vector enters the lattice, the blue dots light along the path it takes (which parameters touched it), and the vector leaves repositioned in word space. The model does not store sentences; it bends the space that words move through.
- Attention is the lattice deciding how much of each earlier word's vector to mix in before transforming.
- So: green is state, dynamic, it flows and moves. Blue is machinery, static, it lights but never moves. Their relation is throughput: green passes through blue; blue glow shows how much it is used; the change in the green trajectory IS the computation.

## The three iterations

### x01-core-galaxy
Density gradient instead of the annular band: the galaxy is densest directly BEHIND the centre of the diagram (behind the model box), a galactic core, thinning radially and in depth toward the edges. The core must sit deep (far z) and faint enough that the diagram stays fully legible: density up, per-particle opacity down at the centre. The active cluster still swings ABOVE the sentence as in w10. Nothing else changes.

### x02-words-forward
When a word is processed, its cluster's green words come to the FRONT: they fly forward in z, in front of the model box plane, and hover as a loose group just above the CONTEXT dots (slightly larger, slightly transparent so the box reads through them), then recede into the galaxy when the next step fires. Backwards attention arrows unchanged. Galaxy distribution as w10 (or mildly centre-weighted). The idea: the words the model is "thinking with" literally come to hand.

### x03-weights-transform
Make the blue/green relationship visible using the conceptual model above:
- The lattice is drawn as a strictly static grid; a one-line caption near it says the weights never move, only light.
- On each step, a green vector-dot detaches from the highlighted word, flies into the top of the lattice, and a blue ripple traces its diagonal path through the dots (the parameters touching it); a thin green thread can trace the route.
- The dot exits the bottom of the lattice visibly transformed (eased colour or size shift) and lands in the CONTEXT row as the word's chip, while the galaxy cluster where the transformed vector points swings overhead and lights: entry = raw word, exit = word placed in meaning space.
- For attention, faint green threads from earlier context chips merge into the entering dot before it enters the lattice (mixing in earlier words).
Keep it legible; the sequence can be ~1.5s per step. This is the thesis iteration: static machinery, moving space.

## Output

One self-contained index.html per iteration at:
`galaxy/round3/x01-core-galaxy/index.html`
`galaxy/round3/x02-words-forward/index.html`
`galaxy/round3/x03-weights-transform/index.html`

## Verification

No browser tools or MCP servers. `node --check` the extracted JS. Orchestrator screenshots afterwards. Report file path + 2-line description.

# Galaxy round 2 brief

Dave's feedback, 14 Oct 2026. Round 1 winner: **v06-parallax-depth** ("the closest one"). Read `../BRIEF.md` for the base concept and constraints (all still apply: sentence with "free", backwards-only attention, accuracy rules, Play/Step/Reset, reduced motion, no em dashes, self-contained HTML). Read `../v06-parallax-depth/index.html` as the starting reference. Build the refinement below.

## Changes from round 1

1. **Input band.** Remove the "one word at a time" style label. Draw a box around each input word (bordered chip, like the context chips), still reading left to right as a sentence.

2. **Galaxy hugs the diagram.** Denser, and pulled in close: the word cloud forms a band around the central diagram, roughly 60 to 150 px beyond the diagram's edges, NOT spread to the canvas corners. Keep depth (perspective/parallax). It should feel alive and rapidly moving, like Dave's llms-visualised 3D work.

3. **The spin (the headline feature).** The galaxy rotates continuously. When a word is processed, the galaxy spins so that word's semantic cluster arrives ABOVE the sentence. Then two kinds of lines appear from the highlighted word: green attention arrows backwards to earlier sentence words, and faint lines up to the cluster now sitting overhead. Example: on "finally" you see arrows back to "prisoner" and also lines to a time/at-last cluster overhead. On "free" the liberty cluster swings overhead and lights strongly; the price cluster stays off to the side, dim. Every step re-spins the galaxy to bring the new word's cluster overhead. Give every input AND generated word its own small cluster or region so each step has something to swing in.

4. **Hover replays a step.** After a word has been processed, hovering it replays its step statically: its backwards arrows appear, its cluster spins overhead, its faint lines light. Mouse out restores the current state. (Pointer devices only; harmless no-op on touch.)

5. **The model box.** Fixed width, centred, never widens. Two-line heading: title `THE MODEL`, subtitle `a large language model`. Inside it, a matrix of small blue dots: the weights. When a step fires (a word is consumed or generated), the dots light up in blue waves or flickers, weights being used. Below the dots, a `CONTEXT` subtitle with the accumulated word chips, wrapping over multiple lines. A chip flashes blue as it joins. Context accumulates only when a step runs, i.e. when the weights fire.

6. **Generation** as before: continuation generated word by word below the box; each generated word fires the weights, swings its own galaxy region overhead, then joins the context.

7. **Colour.** Paper palette base (`--bg:#faf9f6; --ink:#24292f; --muted:#6e7681; --faint:#d8d5cd`). Green `#1a7f37` = attention arrows. Blue (pick one tasteful blue, e.g. #0969da) = weights matrix and context-accumulation flashes. Galaxy words ink-grey, clusters tint green/amber when lit.

8. **Engine.** WebGL (three.js, pinned version, non-module build or import that works from file://) is welcome and encouraged for the dense spinning galaxy; canvas 2D acceptable if it demonstrably holds 60 fps with the density and spin.

## Verification

Do NOT use browser tools or MCP servers. Write the file, run `node --check` on extracted JS. Orchestrator screenshots afterwards. Report file path + 2-line description.

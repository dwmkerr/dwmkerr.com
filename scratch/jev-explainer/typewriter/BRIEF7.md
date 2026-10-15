# Typewriter vs stamp brief (round 7)

Dave's direction, 15 Oct 2026. A NEW companion diagram to the finished word-galaxy explainer (`../galaxy/round6/za02-transport-bold/index.html`, also at `llms-visualised/draft/word-galaxy.html`). This one shows the difference between coaxing a completion LLM into a decision versus a purpose-built decision model (Jev). Source material: the article at `dwmkerr.com/content/post/2026/decision-models-understanding-jev/index.md`, especially the fraud example and the whynotllm footnote.

## The idea

Side-by-side comparison, same input, two output behaviours:

- LEFT (a completion LLM, label it "COMPLETION MODEL / a large language model"): output is typed character by character, rapid typewriter JSON. Every character is another full pass through the weights, so the weights sparkle CONTINUOUSLY the whole time it types. Three answer blocks arrive sequentially (one per transaction question, matching one call per question).
- RIGHT (a decision model, label it "DECISION MODEL / e.g. Jev, a System 1 model"): the weights sparkle ONCE, then the whole JSON answer block stamps in at once, all three answers simultaneously, with small probability bars.

The typewriter versus the stamp is the architecture, not theatre: N output tokens = N forward passes versus one pass for everything (fan-out). Show passes/calls/tokens, never milliseconds.

## Layout

1. Title: "One answer at a time, or all at once". Subtitle one line, e.g. "Two ways to get a judgement from a model. Same input, same question; what differs is how the answer comes out."
2. SHARED INPUT, rendered once at the top, centred, visually feeding BOTH sides (e.g. two faint connector lines down to the two model boxes):
   - A STATE card, collapsed and dim, two one-line chips: `scam patterns (2)` and `flagged payees: QuickCoin Ltd, J. Marku`.
   - Three transaction chips, one line each, mono:
     - `txn_1  £14,900 · Quick Coin Limited · new payee · 23:40 · "private car sale"`
     - `txn_2  £42 · Tesco · regular payee · "weekly shop"`
     - `txn_3  £880 · GymFlex refund · known payee`
3. Below the shared input, TWO COLUMNS. Each column: one differing instruction chip, then a model box, then an output area, then a small counter row.
   - Left instruction chip (the coercion, visibly bolted on, slightly awkward): `"Rank each transaction as safe, low or high risk. Reply ONLY with JSON in this exact format: {...}"`
   - Right instruction chip (typed schema, clean): `questions: txn_1..3 · type: choice · criteria: safe | low | high`
4. Model boxes in the word-galaxy style: rounded paper card, two-line heading, blue weights-dot matrix inside (smaller than word-galaxy's, this page has two). Weights dormant until running; sparkle only, no travelling wave.
5. Output areas: mono JSON.
   - Left: types character by character at a brisk clip (roughly 25-40 chars/s), three blocks sequentially: `{"txn_1": {"choice": "high"}}` then txn_2 `"safe"`, txn_3 `"safe"`. Caret visible while typing. Weights sparkle for the entire duration of typing, pause briefly between blocks (new call).
   - Right: after one sparkle burst (~400-600ms), the full answers object appears in ONE frame, all three answers, each with probabilities rendered as three tiny horizontal bars (safe/low/high) next to the JSON line, e.g. txn_1 high 0.80. A single subtle stamp animation (scale 1.03 to 1, one frame flash) is fine; no per-character reveal.
6. Counter row under each side, mono, counting up live:
   - Left: `calls: 3 · passes: ~160 (one per output token) · output tokens: ~160`
   - Right: `calls: 1 · passes: 1 (fan-out) · output tokens: 0 (typed scores)`
   Counts may be approximate but must be labelled as what they are; NO milliseconds, NO cost figures.
7. Verdict payoff: txn_1 comes back `high` on BOTH sides (same brain, different mouth): a small shared caption under the columns notes the near-miss: "both catch 'Quick Coin Limited': a fuzzy match to yesterday's flagged 'QuickCoin Ltd'. The difference is not the judgement, it is how it is delivered."
8. Controls: one transport bar in the word-galaxy style (solid dark icon buttons: back to start, play/pause, step forward if steps exist), centred below. Play runs both sides together from the same moment: the right side finishes almost immediately, then holds while the left side keeps typing. That contrast IS the money shot.

## Style

Exactly the word-galaxy language: paper palette (`--bg:#faf9f6; --ink:#24292f; --muted:#6e7681; --faint:#d8d5cd`), green #1a7f37 for state/verdict accents, blue #0969da for weights and typed-schema accents, mono ui-monospace/SF Mono/Menlo for chips and JSON, system sans for copy. All buttons solid dark. No galaxy needed on this page (keep it clean); a very faint dot texture background is allowed but optional. Responsive: columns stack on narrow screens. `prefers-reduced-motion`: render both final states instantly.

## Accuracy rules

- No millisecond or price claims anywhere on the page.
- Pass/token counts labelled approximate ("~" and "one per output token").
- Both sides reach the same verdicts: the contrast is delivery, not quality.
- The left side is not mocked: it is a capable model doing an unnatural job. Keep the tone neutral.
- Words stand in for tokens where relevant. No em dashes anywhere.

## Output

Two iterations, same spec, different craft (restrained vs bolder choreography; layout detail; counter treatment):
`typewriter/sb01/index.html`
`typewriter/sb02/index.html`
Self-contained HTML, no external dependencies at all (no three.js needed), works from file://.

## Amendment, 15 Oct (round 7b)

Dave's feedback on sb01/sb02: drop the shared-input card and the separate instruction chips. Instead show the FULL text input above EACH column, because seeing the two inputs side by side already tells the story: the left one reads as regular prose text with embedded JSON-ish bits, the right one reads as structured JSON. The two inputs must be visibly comparable (same facts, similar length, roughly aligned). Both in monospace. Use `...` ellipses inside JSON wherever detail would add noise.

Left input block (prose prompt, mono):

```
Today's scam patterns: "safe account" calls; private car
sales demanding same-day payment. Flagged payees:
QuickCoin Ltd, J. Marku.

Rank each transaction as safe, low or high risk.
Reply ONLY with JSON: {"txn_1": {"choice": ...}, ...}

1. £14,900 to "Quick Coin Limited", new payee, 23:40,
   "private car sale"
2. £42 to "Tesco", regular payee, "weekly shop"
3. £880 refund from "GymFlex", known payee
```

Right input block (typed request, mono JSON):

```
{
  "state": {
    "scam_patterns": ["safe account calls", "private car sales..."],
    "flagged_payees": ["QuickCoin Ltd", "J. Marku"]
  },
  "questions": {
    "txn_1": { "type": "choice", "criteria": ["safe","low","high"],
               "instructions": "£14,900 to 'Quick Coin Limited', new payee, 23:40..." },
    "txn_2": { ..., "instructions": "£42 to 'Tesco', regular payee..." },
    "txn_3": { ..., "instructions": "£880 refund from 'GymFlex'..." }
  }
}
```

Connector lines from a shared card are no longer needed (remove them and any dispatch phase tied to them). Everything else stays: model boxes, typewriter vs stamp, counters, near-miss caption, transport bar, accuracy rules. Keep the QuickCoin Ltd / Quick Coin Limited near-miss visible in BOTH inputs.

## Amendment, 15 Oct (round 7c): same data, two packagings

Applies to sb02 (chosen base). Goal: make it unmistakable that the two inputs are the SAME DATA, differently structured. Four devices, combined:

1. **Ink vs scaffold.** The shared data substrings are rendered VERBATIM IDENTICAL on both sides and in full ink. Everything else is faint (`--muted` or lighter): on the left the prose glue ("Today's scam patterns:", "Flagged payees:", list numbers), on the right the JSON scaffolding (braces, quotes, keys, commas). The reader pairs the dark text across columns by eye.

2. **Strict row pairing.** Both input cards become the same logical rows at the same y positions: state / flagged payees / question-criteria / txn 1 / txn 2 / txn 3. Same line heights. A row may wrap to two visual lines, but its twin must occupy the same vertical band (fix row heights to the taller twin).

3. **Row-top alignment tweak (Dave).** The LEFT card starts with one blank line, so the right side's faint opening scaffold line (`{` + `"state": {`) pairs with whitespace on the left, and every subsequent row lines up exactly.

4. **Hover twin-highlight.** Pointer-fine only: hovering a row on either side tints BOTH twins softly (paper-blue, e.g. rgba(9,105,218,.07)) and dims the other rows slightly; mouse out restores. No layout shift.

5. **The unpaired row.** The left's "Reply ONLY with JSON: {...}" line has no counterpart on the right: its right-hand slot holds a faint ghost note `(not needed: output is typed)`. On hover of that left row, the ghost note is what highlights. This is the teaching beat: the one row with no twin IS the difference.

Keep ellipses everywhere detail would add noise. Keep the QuickCoin Ltd / Quick Coin Limited near-miss in green on both sides (green beats faint: the near-miss stays green even inside scaffolding). Everything else of sb02 unchanged (typewriter, stamp, sparkle, counters, caption, transport, reduced motion, stacking).

## Verification

No browser tools or MCP servers. `node --check` the extracted JS. Orchestrator screenshots afterwards. Report file path + 2-line description.

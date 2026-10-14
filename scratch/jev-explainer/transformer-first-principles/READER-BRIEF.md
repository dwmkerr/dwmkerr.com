# Start with a sentence

The reader came to the Jev article to understand a useful difference between making a decision and writing an answer. They did not come to learn a neural-network diagram. This visual should give them one piece of understanding that the article can build on.

## Where the reader starts

They have probably used a chatbot and watched its answer appear. They know that the same word can mean different things in different sentences. They may think the computer either searches for an answer or writes the whole answer at once. Assume no knowledge of tokens, vectors, layers, attention or transformer architecture.

## The one essential takeaway

**Changing the earlier words can change how the model interprets the same word.**

Show that happening before discussing what is inside the model. This is the foundation for later showing the difference between repeatedly adding text and producing a decision.

## Before the word “transformer”

Let the reader see a word whose meaning is unclear, read the few words before it, and watch its meaning become clear. Then show a sentence gaining one new word. Only after that should the article name the transformer: a design that helps a model use context. That name does not need a diagram of the entire architecture attached to it.

The reader needs an answer to “what useful thing happens here?” before “what are the parts called?”

## Leave out of the first visual

- Token IDs, coordinate bars, matrices, dimensions, heads and layer counts.
- Invented percentages and rankings that the reader does not need to make a comparison.
- Boxes called “input”, “processing” and “output” that merely rename what is happening.
- Several control modes, a second explanatory paragraph, or a legend needed to read the sentence.
- Speed ratios, model internals attributed to Jev, and claims that a fluent answer is a correct answer.

Use one short sentence, one visible change at a time, and at most one line explaining that change. Text in the sentence should be the main moving object. Play and Next are enough.

## A 30-second success test

Show the first storyboard once without explaining it. The reader should then be able to point to the words that changed the meaning of “bank” and say, in their own words: **“The earlier words help it make sense of this word.”**

If they instead remember a color key, a list of component names, or only that “AI is complicated”, the visual has failed. It should also make sense when paused on any step.

## Three simple storyboards

### 1. What does “bank” mean here?

1. Show the word **bank**, large, in an otherwise quiet space. One line: “Which kind of bank?”
2. The earlier words appear to its left: “We sat by the river **bank**.” Underline “river”. One line: “The earlier words give us a clue.”
3. Keep **bank** in the same place. Replace the earlier words with “We put our money in the **bank**.” Underline “money”. One line: “Change the context. Change the meaning.”
4. Return to the two sentences, one above the other, with only “river”, “money” and “bank” emphasized. One line: “A model uses context too.”

The meanings are for the reader to recognize; do not add an imaginary measured meaning-score or pretend to expose a real model's internal thought. The surrounding article can introduce attention after this example.

### 2. The sentence grows one choice at a time

1. Show “She poured tea into a” with space at the end. One line: “What could come next?”
2. Show “cup” lightly in that space, then let it become part of the sentence. One line: “Choose a word. Add it.”
3. Append “and”. Pause. Append “sat”. Pause. Append “down.” The sentence remains the same object throughout. One line: “Each new choice uses the longer sentence.”
4. Stop on “She poured tea into a cup and sat down.” One line: “Writing an answer repeats this step.”

Words stand in for the chunks a real model generates. Do not complicate this first demonstration with token boundaries. These are plausible continuations, not a factual claim or a record of actual model outputs.

### 3. Sometimes we only need a decision

1. Show the report “My card was stolen.” Then ask, below it, “Send this for review?”
2. One path begins writing “Yes, this should be reviewed.” Let the words arrive one at a time.
3. Reset to the same report and question. This time reveal only “Yes”. One line: “If we only need a decision, we can train a model to return one.”
4. Show the two finished results as plain text on two lines: the sentence and the decision. One line: “Different outputs for different jobs.”

Use this only after the reader understands the sentence-growing loop. A direct decision is a different trained readout, not simply an instruction to make the chatbot terse. Explain that distinction in the article, without introducing internal architecture into this first comparison. Do not claim that the decision is necessarily faster or more accurate, or that this diagram establishes how Jev is built.

## Recommendation

**Start with storyboard 1 alone.** It asks the reader to notice something they already understand, then connects that observation to the model. Storyboard 2 is the next small lesson. Storyboard 3 belongs at the article's decision-versus-generation comparison. Three short lessons will do more work than one diagram trying to contain all three.

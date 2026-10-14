# Ten first-principles visual studies

The reader has heard of an AI model. They may not know what a transformer, token, embedding, or forward pass is. Begin with something they can see and understand themselves. Let the motion explain a change before giving that change a name.

These are ten small teaching experiments, not ten skins for the same diagram. Each answers one reader question in three or four frames. None should imply that it explains the whole transformer by itself.

## Visual-density budget

- Use a plain white or nearly white page, dark sans-serif text, and one strong accent when it identifies the thing changing. No pastel fills, decorative grids, panels, cards, badges, or serif display headings.
- Give each study one scene. Start with at most 12 words in that scene; allow up to 24 only when the example needs its context. Do not add a miniature legend.
- Use one size for example text: approximately 30–36px on a wide screen and 24–28px on a phone. Supporting prose should remain at least 16px. Nothing should need zooming.
- Put at most three alternatives on screen. Show one active change at a time. A moving underline, a word moving, or a newly written word is enough.
- Give every frame one sentence of explanation, ideally 8–16 words. The caption explains what changed, not everything about the topic.
- Use three or four frames. No introductory frame that merely says what the reader will eventually learn.
- Default to a still, legible first frame. Let the reader advance with a plain “Next” control and return with “Again”. Where the concept needs a choice, make that the main interaction.
- Animate only the concept: a swap, cut, connection, selection, or addition. Aim for 400–700ms. Avoid floating, glowing, bouncing, and perpetual motion. Reduced motion should produce the same states instantly.
- Target a complete study around 350–430px tall, including its title, example, caption, and controls. On a phone, allow more height for readable text instead of shrinking it.
- The eventual gallery should be one continuous document, with ten clear headings and generous space between examples. No enclosing tiles, dashboard chrome, or ten sets of instructions. Explain the shared controls once.

## 1. Change the clue, keep the word

**Reader question:** Why does a word need context?

**Interaction:** Replace the beginning of a sentence while keeping its final word in exactly the same place.

1. Show just **bank**. Caption: “This word could mean more than one thing.”
2. Add **After depositing cash, I left the** before it. Caption: “The earlier words suggest a place that handles money.”
3. Replace that beginning with **Beside the river, I sat on the**. Keep **bank** still. Caption: “Different earlier words suggest the edge of a river.”
4. Offer the two beginnings as plain text choices. Caption: “The word stays the same. Its context changes how we read it.”

**What the visual earns:** An intuitive need for contextual representations, before introducing that phrase.

**Keep honest:** This demonstrates a language problem. It does not yet show how a model solves it.

## 2. Follow “it” back

**Reader question:** Why might one part of a sentence need information from another?

**Interaction:** A single underline travels from a pronoun back to its likely referent.

1. Show **Maya dropped the glass. It broke.** Caption: “You probably know what broke.”
2. Underline **It**. Caption: “This little word does not tell the whole story by itself.”
3. Move the underline to **the glass**, leaving a thin connecting line behind. Caption: “Earlier words help us work out what ‘it’ refers to.”
4. Change the ending to **She gasped.** Move the connection to **Maya**. Caption: “Change the ending, and a different earlier word becomes useful.”

**What the visual earns:** A reason for information to move between positions in text.

**Keep honest:** Call this a reading example. A real attention mechanism does not simply identify one correct referent and draw this line.

## 3. Leave a blank

**Reader question:** What does predicting the next word mean?

**Interaction:** The reader chooses a continuation before seeing a plausible model preference.

1. Show **She spread butter on the ___**. Caption: “What could come next?”
2. Show three ordinary text choices: **toast**, **wall**, **moon**. Caption: “Several words fit the space. They are not equally plausible.”
3. Move **toast** into the blank; leave the alternatives readable below. Caption: “A language model gives possible continuations different scores.”
4. Replace **butter** with **paint**, clear the blank, and offer **wall**, **toast**, **moon**. Caption: “Change the text, and a different continuation becomes plausible.”

**What the visual earns:** Next-token prediction as a familiar completion task.

**Keep honest:** Whole words stand in for tokens. Do not present invented probabilities as measurements, or plausibility as factual correctness.

## 4. Watch a sentence grow

**Reader question:** How can choosing one next piece produce a whole answer?

**Interaction:** Append one word at a time. The insertion point moves with the growing text.

1. Show **Please bring** followed by an insertion point. Caption: “Start with the text already there.”
2. Append **a**. Caption: “Choose the next piece and add it to the text.”
3. Append **coat**. Caption: “Now use the longer text to choose another piece.”
4. Append **.** and remove the insertion point. Caption: “Repeat until the answer is finished.”

**What the visual earns:** The generation loop without a circular arrow, machinery, or architecture vocabulary.

**Keep honest:** This is a simplified token sequence. Do not imply that every step recomputes everything or takes equal time.

## 5. Say it, or label it

**Reader question:** Does every useful model output need to be a written answer?

**Interaction:** Keep one short report visible and switch the requested output.

1. Show **The delivery arrived two days late.** Caption: “Here is the information we have.”
2. Add the question **Was it on time?** and reveal **Late** underneath. Caption: “For this task, a label is enough.”
3. Replace the question with **Explain what happened.** Reveal **The delivery missed its expected arrival date.** Caption: “For another task, we want a sentence.”
4. Let the reader switch between the questions. Caption: “Choose the kind of output the task actually needs.”

**What the visual earns:** A reason to care about decisions versus generated prose.

**Keep honest:** This compares useful output forms. It does not by itself prove that the label used a classifier, that the sentence used a transformer, or that one took less computation.

## 6. Cut a word into pieces

**Reader question:** Does a model always receive one whole word at a time?

**Interaction:** A simple cut separates one printed word into a few still-readable pieces.

1. Show **unbelievable**. Caption: “We see one word.”
2. Introduce two cut marks: **un | believ | able**. Caption: “A tokenizer can split text into smaller pieces.”
3. Let the pieces move slightly apart, retaining their order. Caption: “Those pieces are called tokens.”
4. Join them again. Caption: “The pieces still represent the original text.”

**What the visual earns:** One definition, attached to a visible operation.

**Keep honest:** Mark the example as an illustrative split. Tokenizers differ; the cuts do not necessarily follow syllables or meaningful word parts. Use no numbers or vectors here.

## 7. Swap two words

**Reader question:** Why does word order matter?

**Interaction:** Two words visibly exchange places.

1. Show **The dog chased the cat.** Caption: “The dog is doing the chasing.”
2. Move **dog** and **cat** past each other; keep the other words fixed. Caption: “Keep the words. Change their order.”
3. Settle on **The cat chased the dog.** Caption: “Now the same words tell a different story.”
4. Allow the reader to swap them back. Caption: “A model needs information about position, as well as the words.”

**What the visual earns:** The need for position information, with no numerical position encodings on screen.

**Keep honest:** This motivates position information; it does not explain one specific encoding technique.

## 8. Notice a repeated pattern

**Reader question:** Where could a model’s expectations come from?

**Interaction:** Repeated phrases pass through the same visual location; their common part remains.

1. Show **a cup of tea**. Caption: “Imagine seeing this phrase in some training text.”
2. Replace **tea** with **coffee**, then **water**, leaving **a cup of** still. Caption: “Other examples have a similar pattern.”
3. Remove the final word. Show **a cup of ___**. Caption: “Repeated examples can help a model learn what tends to follow.”
4. Reveal **tea**, **coffee**, and **water** as three plain alternatives. Caption: “It learns expectations, rather than one compulsory answer.”

**What the visual earns:** A first distinction between learning patterns from examples and following a hand-written rule.

**Keep honest:** Three examples are an illustration, not sufficient training. Real training adjusts model parameters across many examples; it is not merely saving this short list.

## 9. Separate the given text from the new text

**Reader question:** Which words did the user provide, and which did the model produce?

**Interaction:** The supplied sentence appears together; the continuation is written into its open end.

1. Show **It is raining. Bring a** in ordinary dark text. Caption: “All these words were supplied to the model.”
2. Underline that whole supplied passage once. Caption: “The model uses the supplied text as context.”
3. Append **coat** in the one accent color. Caption: “This is the first new piece it writes.”
4. Append **.** in the same accent, and offer **Again**. Caption: “Its own output becomes part of the context for what follows.”

**What the visual earns:** A clear boundary between input and generated output. This could later support an explanation of processing a prompt versus generating its continuation.

**Keep honest:** Do not claim that the underline demonstrates parallel computation. That is a separate lesson; these frames explain provenance and sequence.

## 10. Look up a number

**Reader question:** How can a computer refer to a piece of text using a number?

**Interaction:** A word finds its entry in a small, familiar printed index.

1. Show **hello** beside three lines: **cat — 12**, **hello — 37**, **rain — 58**. Caption: “Imagine a vocabulary where every text piece has a lookup number.”
2. Underline **hello — 37**. Caption: “Find the entry for this piece.”
3. Move **37** next to the original **hello**. Caption: “The number identifies the entry. It does not describe its meaning.”
4. Switch the original word to **rain** and repeat with **58**. Caption: “Another piece has another identifier.”

**What the visual earns:** A token ID as a lookup reference, before explaining learned representations.

**Keep honest:** These IDs are invented. Stop here: adding a vector diagram would turn one approachable lesson into two unfamiliar ones.

## Strongest two to prototype first

**1. Change the clue, keep the word** is the strongest opening. The reader can do the task without instructions, the animation has a single visible purpose, and it establishes why context matters before we name any machinery. Its limitation is useful: it creates the question that a later attention explanation must answer.

**4. Watch a sentence grow** is the strongest bridge to the Jev article. Four ordinary states make repeated generation tangible. It supplies the missing foundation for asking when a task needs that repeated writing process and when a direct decision output would be useful. It makes no unsupported speed claim.

Build all ten in the eventual single gallery, but use these two as the standard for restraint. If a study needs a legend, several new terms, or a paragraph explaining where to look, simplify it before implementation.

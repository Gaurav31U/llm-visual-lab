# LLM Visual Lab

Follow one number through a matrix multiplication, then use the same operation to explore how a language model pays attention to words.

**[Open the diagrams](https://gaurav31u.github.io/llm-visual-lab/#diagram)** · [Follow a sentence](https://gaurav31u.github.io/llm-visual-lab/#flow) · [Matrix lessons](https://gaurav31u.github.io/llm-visual-lab/) · [Adjust parameters](https://gaurav31u.github.io/llm-visual-lab/#parameters) · [Download the offline file](https://github.com/Gaurav31U/llm-visual-lab/raw/refs/heads/main/index.html)

## Watch the numbers move

Open **Model diagrams**, type `The sky is`, choose **Whole model** and press **Play**. Follow the last word through every block. The diagram follows selected entries from the current head, while the prediction uses all the entries and heads. With the default settings you can follow 27 calculations from the first token to “blue”.

![Paused during attention mixing. The share for sky multiplies its first value, and the product joins a running total.](diagram.png)

- **Pause** freezes the moving numbers. **Resume** continues from the same point.
- Change **Speed** from 0.25× to 3× at any time. Try **0.5×** for your first run.
- Drag the timeline or use the step buttons beside Play to review one calculation at a time. The circular arrow replays from the beginning.
- Select a diagram box to inspect that stage. Choose **See calculation** for the detailed tables in Sentence flow.

When the player has focus, use the left and right arrows to step, Home or End to jump and R to replay. With reduced motion enabled, the calculations advance without moving labels. The [four-page printable guide](llm-diagrams.pdf) uses the same example.

## Explore four animated diagrams

| Diagram | What to look for |
| --- | --- |
| Whole model | Follow the numbered arrows from token IDs to the most likely next word. |
| Multiply | Match the teal row with a purple column. The three products add up to about 0.3565 for column 1. Switch to column 2 and see which numbers change. |
| Attention | Watch how the query and keys set the shares. Follow the gold line to see where the values enter the mix. |
| Block | Follow the two purple shortcuts to see why each update gets added to an earlier row. |

In the example, “is” gives “sky” 42.2% of its attention. The model assigns “blue” an 11.9% chance of coming next. The first percentage describes how input words share information. The second compares possible outputs.

Choose **Adjust** to change the sentence, context length, embedding size, attention width, heads or blocks. Return with **Diagrams**. All four views use the same calculation. **Save SVG** downloads the complete static diagram, including a preview of the active text. Save the HTML file for offline playback.

## See a complete prediction

Open **Sentence flow**, type `The sky is` and press **Play flow**. Use **Next**, **Back**, the arrow keys or any of the eight steps to move at your own pace.

![Sentence flow showing a six-word input, token IDs and all eight steps](flow.png)

1. **Tokens** splits your text and identifies the words inside the context window.
2. **Embeddings** looks up one row per word. You can add position signals here.
3. **Q, K, V** shows three matrix products. Choose a head, vector and feature to inspect the arithmetic.
4. **Attention** compares each key with the query. Inspect an earlier position to see why later words receive zero attention.
5. **Mix values** adds weighted contributions and joins the heads.
6. **Block** shows the projection, shortcut additions and feed-forward update.
7. **Scores** turns the last token’s final state into one logit per candidate.
8. **Next word** filters by top-k and converts scores to probabilities. Change the temperature, sample a word, then use **Append & continue** to make another prediction.

**View code** exports a reproducible PyTorch forward pass with the current inputs and weights. Open **Practice sentences** to see the examples used to fit the model.

### How the small model works

The walkthrough runs a small causal decoder in your browser. It uses the live input settings, including any embedding edits. You can set 1–4 blocks and a feed-forward expansion of 1–4. The first block uses the same projections as the attention lessons. With positions off, the first block’s last row matches the projected attention example for the same head and input.

The decoder uses fixed example projections, residual additions and GELU. It omits layer normalization. For each architecture, the lab fits a linear output layer from the standardized final states of practice prompts. Each candidate has a center, the average state of its prompts. Its score is proportional to the dot product with that center minus half the center’s squared length. The highest score corresponds to the closest center. Input edits affect the prediction without changing those centers.

The output vocabulary contains 63 practice words. Predictions for unfamiliar inputs can sound odd. No model downloads, accounts or API calls are needed. Input stays on the page and is cleared on reload.

## Explore the matrix lessons

![First lesson showing a highlighted row and column that produce the result 58](preview.png)

### Try this first

1. Press **Play**. The first row of A pairs with the first column of B. Watch the three products appear.
2. Pause and use the left and right arrow keys to move one step at a time.
3. The first answer is **58** because `1 × 7 + 2 × 9 + 3 × 11 = 7 + 18 + 33`.
4. Select the bottom-right result cell. Can you explain why it contains **154**?
5. Choose **Edit values** and change the top-left 1 to a 0. The first answer drops to **51**. Both answers in the second row stay the same.

Each lesson has a short quiz and a **View code** panel. The glossary explains terms like *vector*, *logit* and *loss*.

## Change the model inputs

Select **Parameters** at the top of any lesson. The two tabs cover different scales.

### Live example

Enter a sentence, then set **Context length** to 4 and **Embedding size** to 8. With at least four words, the matrix now has four rows of eight numbers, or 32 entries. Click any entry and move the gold slider. Repeated words share their vector.

Select **Try 2 heads**. Eight attention features split into two groups of four. Switch between heads, select a word and toggle **Hide future words**. Follow the example into Lessons 02–07 to see the calculations and updated Python snippets.

The small example uses one token per whitespace-separated word, up to 12 active tokens and 16 features. If the text is longer, the most recent words stay in the window. Extra words, features and projections use deterministic sample values. Select **Sentence flow** to predict using these settings. The large GPT dimensions calculator is a separate shape exercise. **Reset** restores the original example.

![Editable context and embedding matrix](parameters.png)

### GPT dimensions

Change the context capacity, actual input length, embedding width, number of heads, batch size, layers, feed-forward expansion and vocabulary size. The calculator updates the tensor shapes, full attention score count and parameter count without allocating a model. Lesson 08 follows these settings. **Copy live sizes** maps the small example to an equal-width GPT block. The two tabs otherwise keep separate settings.

Try increasing **Tokens per sequence** from 4 to 8. For a batch of 2 with 12 heads, the score count grows from 384 to 1,536. Doubling the sequence length quadruples the number of token pairs.

## Lessons

| Lesson | Try it |
| --- | --- |
| 01 · Matrix multiplication | Follow a row and column into one output cell. |
| 02 · Tokens & IDs | Pick a word and see what the next training target would be. |
| 03 · Embeddings | Look up an ID and copy the matching row of numbers. |
| 04 · Queries, keys & values | Change a projection or select a different output column. |
| 05 · Attention scores | Select any pair in the current context and inspect its dot product. |
| 06 · Softmax & masking | Hide future words and see which attention shares become zero. |
| 07 · Context vectors | Trace a weighted sum for one component at a time. |
| 08 · Transformer block | Step through normalization, attention, shortcuts and the feed-forward network. |
| 09 · Next-token prediction | Change temperature and top-k, then sample a word. |
| 10 · Training & fine-tuning | Watch the loss change after an update for three different tasks. |

## Run offline

Save [index.html](index.html) and open it in a current browser with JavaScript enabled. All styles, calculations, icons and the font are embedded in the file. No installation, server, API key or model download is needed. Only the optional Python examples use PyTorch. The transformer block snippet is pseudocode.

## About the examples

This guide covers selected concepts from an LLM study notebook. Its six-word attention example and nine-token sampling example follow Sebastian Raschka’s [Build a Large Language Model (From Scratch)](https://github.com/rasbt/LLMs-from-scratch). The animations and lesson text were made for this guide.

The small word vocabulary illustrates how lookup works. The attention scores use editable inputs and reproducible projection matrices. The final lesson updates a few example scores directly to demonstrate cross-entropy. It does not train or download a language model.

For a numerical check, choose **journey** in simple attention with future words visible. The context vector rounds to `[0.4419, 0.6515, 0.5683]`. The lab uses unrounded values internally.

Inter is embedded under the SIL Open Font License 1.1. Its copyright and license are included in the document.

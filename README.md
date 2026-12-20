# LLM Visual Lab

Follow one number through a matrix multiplication, then use the same operation to explore how a language model pays attention to words.

**[Open the interactive guide](https://gaurav31u.github.io/llm-visual-lab/)** · **[Adjust parameters](https://gaurav31u.github.io/llm-visual-lab/#parameters)** · [Download the offline file](https://github.com/Gaurav31U/llm-visual-lab/raw/refs/heads/main/index.html)

![First lesson showing a highlighted row and column that produce the result 58](preview.png)

## Try this first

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

The small example uses one token per whitespace-separated word, up to 12 active tokens and 16 features. If the text is longer, the most recent words stay in the window. Extra words, features and projections use deterministic sample values. Edits stay in the current browser page and disappear when you reload it. **Reset** restores the original example.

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

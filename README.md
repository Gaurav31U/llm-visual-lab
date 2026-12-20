# LLM Visual Lab

Follow one number through a matrix multiplication, then use the same operation to explore how a language model pays attention to words.

**[Open the interactive guide](https://gaurav31u.github.io/llm-visual-lab/)** · [Download the offline file](https://github.com/Gaurav31U/llm-visual-lab/raw/refs/heads/main/index.html)

![First lesson showing a highlighted row and column that produce the result 58](preview.png)

## Try this first

1. Press **Play**. The first row of A pairs with the first column of B. Watch the three products appear.
2. Pause and use the left and right arrow keys to move one step at a time.
3. The first answer is **58** because `1 × 7 + 2 × 9 + 3 × 11 = 7 + 18 + 33`.
4. Select the bottom-right result cell. Can you explain why it contains **154**?
5. Choose **Edit values** and change the top-left 1 to a 0. The first answer drops to **51**. Both answers in the second row stay the same.

Each lesson has a short quiz and a **View code** panel. The glossary explains terms like *vector*, *logit* and *loss*.

## Lessons

| Lesson | Try it |
| --- | --- |
| 01 · Matrix multiplication | Follow a row and column into one output cell. |
| 02 · Tokens & IDs | Pick a word and see what the next training target would be. |
| 03 · Embeddings | Look up an ID and copy the matching row of numbers. |
| 04 · Queries, keys & values | Change a projection or select a different output column. |
| 05 · Attention scores | Select any of 36 word pairs and inspect its dot product. |
| 06 · Softmax & masking | Hide future words and see which attention shares become zero. |
| 07 · Context vectors | Trace a weighted sum for one component at a time. |
| 08 · Transformer block | Step through normalization, attention, shortcuts and the feed-forward network. |
| 09 · Next-token prediction | Change temperature and top-k, then sample a word. |
| 10 · Training & fine-tuning | Watch the loss change after an update for three different tasks. |

## Run offline

Save [index.html](index.html) and open it in a current browser with JavaScript enabled. All styles, calculations, icons and the font are embedded in the file. No installation, server, API key or model download is needed. Only the optional Python examples use PyTorch. The transformer block snippet is pseudocode.

## About the examples

This guide covers selected concepts from an LLM study notebook. Its six-word attention example and nine-token sampling example follow Sebastian Raschka’s [Build a Large Language Model (From Scratch)](https://github.com/rasbt/LLMs-from-scratch). The animations and lesson text were made for this guide.

The small word vocabulary illustrates how lookup works. The attention scores use fixed inputs and reproducible projection matrices. The final lesson updates a few example scores directly to demonstrate cross-entropy. It does not train or download a language model.

For a numerical check, choose **journey** in simple attention with future words visible. The context vector rounds to `[0.4419, 0.6515, 0.5683]`. The lab uses unrounded values internally.

Inter is embedded under the SIL Open Font License 1.1. Its copyright and license are included in the document.

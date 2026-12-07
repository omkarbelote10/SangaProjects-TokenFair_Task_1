# TokenFair Task 1: Tokenizer Baseline Measurement

Measures how many tokens the original Qwen2.5-0.5B tokenizer needs for English and five Indian languages (Hindi, Marathi, Gujarati, Kannada, Tamil), using the same 200 FLORES+ `devtest` sentences in every language. Metrics: tokens per sentence, fertility, bytes per token, fragment share, and ratio vs English. My strongest language for the inspection step is Marathi.

## How to run

1. Open `notebook.ipynb` in Google Colab.
2. Create a Hugging Face access token and accept the license on the FLORES+ dataset page (`openlanguagedata/flores_plus`), because the dataset is gated.
3. Run **Runtime > Restart session and run all**. Paste your token when `login()` asks.
4. Outputs are written to `results/`.

## Files

- `results.ipynb`: the notebook
- `NOTE.md`: half-page analysis
- `results/metrics.csv`: all metrics, one row per language
- `results/tokens_per_sentence.png`: bar chart
- `results/fragments_examples.md`: 5 inspected Marathi sentences


## What I learned

1. Tokenizers do not necessarily handle every language equally well. In my experiment, English required 28.26 tokens per sentence on average, while Marathi required 130.92 tokens, approximately 4.63 times more.

2. I learned that a token does not always represent a complete word or even a complete character. In Marathi, many Devanagari characters are split into smaller byte-level fragments. This is visible through the replacement characters (�) when individual tokens are decoded separately.

3. Sharing a script does not guarantee similar tokenizer efficiency. Hindi and Marathi both use Devanagari, but their fertility values were 4.75 and 6.73 respectively. This shows that language-specific vocabulary and text patterns also influence tokenization.

## One thing I did not understand

I initially found it confusing why decoding individual tokens sometimes produced replacement characters (�), even though decoding the complete token sequence produced readable Marathi text. I learned that some tokens represent only partial byte sequences of a character, so they cannot be decoded independently. When the complete sequence is decoded together, those bytes can be combined to reconstruct the original text.
# Exploring Multilingual Tokenization

This LING3000 Honors conversion notebook compares seven methods on all 1,012 aligned FLORES-200 devtest rows and the original seed-42 sample of 1,000 English–Hindi Tatoeba pairs. The original full results, including all ten methods and the wider language coverage, are preserved unchanged in [`outputs/full/`](outputs/full/).

## Run in Google Colab

1. Download `multilingual_tokenization.ipynb` and open it with **File → Upload notebook** in [Google Colab](https://colab.research.google.com/).
2. Choose **Runtime → Change runtime type → CPU**, then **Runtime → Run all**.
3. Download the CSVs, PNGs, and Markdown from **Files → outputs** before the runtime ends. The full-results appendix is part of the project folder. Running the notebook in Colab regenerates the main report.

The first run needs internet access for packages and public downloads. It needs no GPU, paid API, API key, Hugging Face login, or model weights.

## Run locally

From this folder, open the notebook in a Python 3.12 environment. For example, on macOS or Linux:

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab
jupyter lab multilingual_tokenization.ipynb
```

On Windows, activate a Python 3.12 virtual environment with `.venv\Scripts\Activate.ps1` in PowerShell. Select its Python kernel in Jupyter and run every cell. The setup cell installs the study packages. Reruns write the main files under `outputs/`.

## Main settings

- **TOKENIZERS** · Whitespace words, Unicode code points, GPT-2 BPE, mBERT WordPiece, XLM-R Unigram, o200k_base, and BLOOM.
- **LANGUAGES** · English, Hindi, Hindi (romanized, rule-based), Marathi, and German.
- **DATASETS** · FLORES-200 for all selected languages, and Tatoeba for English, Hindi, and Hindi (romanized, rule-based).

Edit the lists at the top of the notebook to narrow the report. English supplies the denominator, and the romanized condition requires Hindi. The full FLORES-200 complete-row filter is applied before projecting onto selected languages to preserve the original comparison cohort.

The verified Tatoeba source is the official Helsinki-NLP GitHub release’s pinned v2023-09-26 test file. The first Hugging Face source required authentication. The original Hugging Face source used a loading script unsupported by the pinned Datasets version. The main run uses the same cleaned English–Hindi pairs and the same seed-42 sample as the full appendix. [Official release files](https://github.com/Helsinki-NLP/Tatoeba-Challenge/tree/bd05f087e91e359a88594bd6d6c99a079e0ac621/data/release/test/v2023-09-26)

The notebook reports the mean and median of ratios to each sentence’s own English partner. Absolute-count figures use FLORES-200. Absolute counts for Tatoeba remain available within the English–Hindi result tables. Hindi (romanized, rule-based) uses local IAST rules through `indic-transliteration` 2.3.75. The rules retain written distinctions and diacritics, while natural Hinglish often uses variable spellings and may include code-switching.

## Main output files

| File in `outputs/` | Contents |
| --- | --- |
| `sampled_pairs.csv` | Complete FLORES-200 rows and sampled English–Hindi Tatoeba text for the selected conditions. |
| `tatoeba_sampled_pairs.csv` | Tatoeba text and its derived Hindi condition, with each matched English reference. |
| `tatoeba_pair_availability.csv` | English–Hindi source, split, usable count, and sampling decision. |
| `tatoeba_source_attempts.csv` | Failed source attempts and reasons for English–Hindi. |
| `tokenizer_info.csv` | Selected methods’ algorithms, measured vocabulary sizes, pinned revisions, and documented training data. |
| `tokenizer_load_status.csv` | Load status and reason for each attempted method. |
| `sentence_token_counts.csv` | Sentence-level token and whitespace counts, tokens per word, and applicable unknown counts. |
| `tokenization_summary.csv` | Aggregate counts, mean counts, and applicable unknown rates. |
| `pair_token_ratios.csv` | Token counts and ratios to paired English for each sentence. |
| `ratio_summary.csv` | Mean, median, range, and valid pair counts by language and method. |
| `ratios_to_english.png` | Main comparison of Hindi, Marathi, and German on FLORES-200. |
| `hindi_to_english_ratios.png` | FLORES-200 comparison of Hindi and Hindi (romanized, rule-based). |
| `hindi_flores_vs_tatoeba.png` | Hindi ratios to paired English in FLORES-200 and Tatoeba. |
| `average_tokens_per_sentence.png` | Single-panel FLORES-200 mean token counts. |
| `average_tokens_per_word.png` | Single-panel FLORES-200 mean tokens per whitespace word. |
| `results_tables.md` | Paste-ready Markdown tables from the reduced run. |

The [full appendix](outputs/full/) contains the 17 original exports with their original names and contents, including the full language availability tables and the original figures.

## Data attribution and licenses

**FLORES-200** is from Meta AI’s No Language Left Behind project and distributed under CC BY-SA 4.0. This notebook uses the devtest Parquet mirror by yash9439. Changes include language selection, removal of incomplete rows, NFC normalization, and derivation of **Hindi (romanized, rule-based)**. [Original FLORES-200 documentation and citation](https://github.com/facebookresearch/flores/blob/main/flores200/README.md) · [NLLB Team et al. (2022)](https://arxiv.org/abs/2207.04672) · [Hugging Face mirror](https://huggingface.co/datasets/yash9439/flores200) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

**Tatoeba** sentences are credited to Tatoeba.org and its contributors under CC BY 2.0. Changes include selection of pairs, NFC normalization, removal of incomplete and duplicate pairs, sampling, and derivation of **Hindi (romanized, rule-based)**. [Tatoeba.org terms of use](https://tatoeba.org/en/terms_of_use) · [Challenge dataset card and license statement](https://huggingface.co/datasets/Helsinki-NLP/tatoeba_mt#licensing-information) · [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/)

Jörg Tiedemann. 2020. *The Tatoeba Translation Challenge – Realistic Data Sets for Low Resource and Multilingual MT*. In *Proceedings of the Fifth Conference on Machine Translation*, pages 1174–1182, Online. Association for Computational Linguistics. [ACL Anthology](https://aclanthology.org/2020.wmt-1.139/)

Keep the applicable attribution and license with any redistributed sampled sentences or adapted excerpts.

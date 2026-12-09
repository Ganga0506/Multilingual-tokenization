# Multilingual tokenization results

This report uses the notebook’s selected settings. The unchanged full results are archived in `outputs/full/`. Vocabulary sizes count assigned entries. Ratios use each sentence’s own paired English.

## Tatoeba source and pair availability

| dataset   | language   | config   | split   | found   |   usable_pairs |   selected_pairs | decision   | source                                                                                                                                                                          |
|:----------|:-----------|:---------|:--------|:--------|---------------:|-----------------:|:-----------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Tatoeba   | Hindi      | eng-hin  | test    | True    |           4999 |             1000 | Kept       | https://raw.githubusercontent.com/Helsinki-NLP/Tatoeba-Challenge/bd05f087e91e359a88594bd6d6c99a079e0ac621/data/release/test/v2023-09-26/tatoeba-test-v2023-09-26.eng-hin.txt.gz |

## Tokenizer vocabulary and coverage

| dataset      | language      | tokenizer           | algorithm                    | vocabulary_size   | tokenizer_training_data                           | source                                                                                                |
|:-------------|:--------------|:--------------------|:-----------------------------|:------------------|:--------------------------------------------------|:------------------------------------------------------------------------------------------------------|
| All datasets | All languages | Whitespace words    | Whitespace splitting         | n/a               | n/a                                               | https://docs.python.org/3/library/stdtypes.html#str.split                                             |
| All datasets | All languages | Unicode code points | Unicode code-point iteration | n/a               | n/a                                               | https://docs.python.org/3/howto/unicode.html                                                          |
| All datasets | All languages | GPT-2 BPE           | Byte-level BPE               | 50257             | not documented                                    | https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf |
| All datasets | All languages | mBERT WordPiece     | WordPiece                    | 119547            | Smoothed multilingual Wikipedia word counts       | https://github.com/google-research/bert/blob/master/multilingual.md#data-source-and-sampling          |
| All datasets | All languages | XLM-R Unigram       | SentencePiece Unigram        | 250002            | Multilingual filtered Common Crawl text           | https://aclanthology.org/2020.acl-main.747.pdf                                                        |
| All datasets | All languages | o200k_base          | Byte-level BPE               | 200000            | not documented                                    | https://github.com/openai/tiktoken/blob/0.12.0/tiktoken_ext/openai_public.py                          |
| All datasets | All languages | BLOOM               | Byte-level BPE               | 250680            | Deduplicated subset of ROOTS, sampled by language | https://arxiv.org/html/2211.05100#S3.SS3                                                              |

## FLORES-200 sentence metrics

| dataset    | language                      | tokenizer           | vocabulary_size   |   sentences |   mean_whitespace_words |   mean_tokens_per_sentence |   mean_tokens_per_word | unknown_token_pct    |
|:-----------|:------------------------------|:--------------------|:------------------|------------:|------------------------:|---------------------------:|-----------------------:|:---------------------|
| FLORES-200 | English                       | Whitespace words    | n/a               |        1012 |                  21.641 |                     21.641 |                  1.000 | n/a                  |
| FLORES-200 | Hindi                         | Whitespace words    | n/a               |        1012 |                  25.339 |                     25.339 |                  1.000 | n/a                  |
| FLORES-200 | Marathi                       | Whitespace words    | n/a               |        1012 |                  18.820 |                     18.820 |                  1.000 | n/a                  |
| FLORES-200 | German                        | Whitespace words    | n/a               |        1012 |                  21.502 |                     21.502 |                  1.000 | n/a                  |
| FLORES-200 | Hindi (romanized, rule-based) | Whitespace words    | n/a               |        1012 |                  25.339 |                     25.339 |                  1.000 | n/a                  |
| FLORES-200 | English                       | Unicode code points | n/a               |        1012 |                  21.641 |                    109.760 |                  5.108 | n/a                  |
| FLORES-200 | Hindi                         | Unicode code points | n/a               |        1012 |                  25.339 |                    105.280 |                  4.178 | n/a                  |
| FLORES-200 | Marathi                       | Unicode code points | n/a               |        1012 |                  18.820 |                    113.573 |                  6.072 | n/a                  |
| FLORES-200 | German                        | Unicode code points | n/a               |        1012 |                  21.502 |                    131.475 |                  6.169 | n/a                  |
| FLORES-200 | Hindi (romanized, rule-based) | Unicode code points | n/a               |        1012 |                  25.339 |                    127.876 |                  5.070 | n/a                  |
| FLORES-200 | English                       | GPT-2 BPE           | 50257             |        1012 |                  21.641 |                     26.723 |                  1.244 | n/a                  |
| FLORES-200 | Hindi                         | GPT-2 BPE           | 50257             |        1012 |                  25.339 |                    198.308 |                  7.867 | n/a                  |
| FLORES-200 | Marathi                       | GPT-2 BPE           | 50257             |        1012 |                  18.820 |                    209.952 |                 11.225 | n/a                  |
| FLORES-200 | German                        | GPT-2 BPE           | 50257             |        1012 |                  21.502 |                     57.238 |                  2.685 | n/a                  |
| FLORES-200 | Hindi (romanized, rule-based) | GPT-2 BPE           | 50257             |        1012 |                  25.339 |                     87.961 |                  3.500 | n/a                  |
| FLORES-200 | English                       | mBERT WordPiece     | 119547            |        1012 |                  21.641 |                     28.526 |                  1.328 | 0.16281003186919774  |
| FLORES-200 | Hindi                         | mBERT WordPiece     | 119547            |        1012 |                  25.339 |                     50.611 |                  2.019 | 0.30458042094576127  |
| FLORES-200 | Marathi                       | mBERT WordPiece     | 119547            |        1012 |                  18.820 |                     56.223 |                  3.013 | 0.014060248163380083 |
| FLORES-200 | German                        | mBERT WordPiece     | 119547            |        1012 |                  21.502 |                     35.890 |                  1.686 | 0.2257647091214449   |
| FLORES-200 | Hindi (romanized, rule-based) | mBERT WordPiece     | 119547            |        1012 |                  25.339 |                     67.828 |                  2.699 | 0.757553684333207    |
| FLORES-200 | English                       | XLM-R Unigram       | 250002            |        1012 |                  21.641 |                     30.297 |                  1.413 | 0.0                  |
| FLORES-200 | Hindi                         | XLM-R Unigram       | 250002            |        1012 |                  25.339 |                     37.768 |                  1.506 | 0.0                  |
| FLORES-200 | Marathi                       | XLM-R Unigram       | 250002            |        1012 |                  18.820 |                     36.887 |                  1.976 | 0.0                  |
| FLORES-200 | German                        | XLM-R Unigram       | 250002            |        1012 |                  21.502 |                     35.495 |                  1.666 | 0.0                  |
| FLORES-200 | Hindi (romanized, rule-based) | XLM-R Unigram       | 250002            |        1012 |                  25.339 |                     64.380 |                  2.559 | 0.0368363697757586   |
| FLORES-200 | English                       | o200k_base          | 200000            |        1012 |                  21.641 |                     26.554 |                  1.236 | n/a                  |
| FLORES-200 | Hindi                         | o200k_base          | 200000            |        1012 |                  25.339 |                     41.746 |                  1.670 | n/a                  |
| FLORES-200 | Marathi                       | o200k_base          | 200000            |        1012 |                  18.820 |                     48.205 |                  2.585 | n/a                  |
| FLORES-200 | German                        | o200k_base          | 200000            |        1012 |                  21.502 |                     34.806 |                  1.635 | n/a                  |
| FLORES-200 | Hindi (romanized, rule-based) | o200k_base          | 200000            |        1012 |                  25.339 |                     67.686 |                  2.691 | n/a                  |
| FLORES-200 | English                       | BLOOM               | 250680            |        1012 |                  21.641 |                     27.091 |                  1.262 | n/a                  |
| FLORES-200 | Hindi                         | BLOOM               | 250680            |        1012 |                  25.339 |                     34.624 |                  1.382 | n/a                  |
| FLORES-200 | Marathi                       | BLOOM               | 250680            |        1012 |                  18.820 |                     33.019 |                  1.772 | n/a                  |
| FLORES-200 | German                        | BLOOM               | 250680            |        1012 |                  21.502 |                     45.594 |                  2.141 | n/a                  |
| FLORES-200 | Hindi (romanized, rule-based) | BLOOM               | 250680            |        1012 |                  25.339 |                     67.309 |                  2.675 | n/a                  |

## Tatoeba sentence metrics within bilingual groups

### English–Hindi

| dataset   | language                      | tokenizer           | vocabulary_size   |   sentences |   mean_whitespace_words |   mean_tokens_per_sentence |   mean_tokens_per_word | unknown_token_pct   |
|:----------|:------------------------------|:--------------------|:------------------|------------:|------------------------:|---------------------------:|-----------------------:|:--------------------|
| Tatoeba   | English                       | Whitespace words    | n/a               |        1000 |                   5.623 |                      5.623 |                  1.000 | n/a                 |
| Tatoeba   | Hindi                         | Whitespace words    | n/a               |        1000 |                   6.235 |                      6.235 |                  1.000 | n/a                 |
| Tatoeba   | Hindi (romanized, rule-based) | Whitespace words    | n/a               |        1000 |                   6.235 |                      6.235 |                  1.000 | n/a                 |
| Tatoeba   | English                       | Unicode code points | n/a               |        1000 |                   5.623 |                     23.393 |                  4.260 | n/a                 |
| Tatoeba   | Hindi                         | Unicode code points | n/a               |        1000 |                   6.235 |                     23.408 |                  3.831 | n/a                 |
| Tatoeba   | Hindi (romanized, rule-based) | Unicode code points | n/a               |        1000 |                   6.235 |                     29.048 |                  4.745 | n/a                 |
| Tatoeba   | English                       | GPT-2 BPE           | 50257             |        1000 |                   5.623 |                      7.092 |                  1.324 | n/a                 |
| Tatoeba   | Hindi                         | GPT-2 BPE           | 50257             |        1000 |                   6.235 |                     44.517 |                  7.264 | n/a                 |
| Tatoeba   | Hindi (romanized, rule-based) | GPT-2 BPE           | 50257             |        1000 |                   6.235 |                     21.192 |                  3.524 | n/a                 |
| Tatoeba   | English                       | mBERT WordPiece     | 119547            |        1000 |                   5.623 |                      7.650 |                  1.444 | 0.0                 |
| Tatoeba   | Hindi                         | mBERT WordPiece     | 119547            |        1000 |                   6.235 |                     13.146 |                  2.219 | 0.0                 |
| Tatoeba   | Hindi (romanized, rule-based) | mBERT WordPiece     | 119547            |        1000 |                   6.235 |                     15.995 |                  2.656 | 0.6939668646452016  |
| Tatoeba   | English                       | XLM-R Unigram       | 250002            |        1000 |                   5.623 |                      7.699 |                  1.445 | 0.0                 |
| Tatoeba   | Hindi                         | XLM-R Unigram       | 250002            |        1000 |                   6.235 |                      9.031 |                  1.519 | 0.0                 |
| Tatoeba   | Hindi (romanized, rule-based) | XLM-R Unigram       | 250002            |        1000 |                   6.235 |                     15.176 |                  2.520 | 0.03294675803900896 |
| Tatoeba   | English                       | o200k_base          | 200000            |        1000 |                   5.623 |                      6.861 |                  1.273 | n/a                 |
| Tatoeba   | Hindi                         | o200k_base          | 200000            |        1000 |                   6.235 |                     10.251 |                  1.746 | n/a                 |
| Tatoeba   | Hindi (romanized, rule-based) | o200k_base          | 200000            |        1000 |                   6.235 |                     15.901 |                  2.640 | n/a                 |
| Tatoeba   | English                       | BLOOM               | 250680            |        1000 |                   5.623 |                      6.945 |                  1.293 | n/a                 |
| Tatoeba   | Hindi                         | BLOOM               | 250680            |        1000 |                   6.235 |                      8.575 |                  1.456 | n/a                 |
| Tatoeba   | Hindi (romanized, rule-based) | BLOOM               | 250680            |        1000 |                   6.235 |                     15.840 |                  2.624 | n/a                 |

## FLORES-200 · ratios to paired English

| dataset    | pair_language   | language                      | tokenizer           | vocabulary_size   |   valid_pairs |   mean_ratio |   median_ratio |
|:-----------|:----------------|:------------------------------|:--------------------|:------------------|--------------:|-------------:|---------------:|
| FLORES-200 | All languages   | English                       | Whitespace words    | n/a               |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | Whitespace words    | n/a               |          1012 |        1.179 |          1.167 |
| FLORES-200 | All languages   | Marathi                       | Whitespace words    | n/a               |          1012 |        0.879 |          0.866 |
| FLORES-200 | All languages   | German                        | Whitespace words    | n/a               |          1012 |        0.997 |          1.000 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | Whitespace words    | n/a               |          1012 |        1.179 |          1.167 |
| FLORES-200 | All languages   | English                       | Unicode code points | n/a               |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | Unicode code points | n/a               |          1012 |        0.964 |          0.960 |
| FLORES-200 | All languages   | Marathi                       | Unicode code points | n/a               |          1012 |        1.040 |          1.029 |
| FLORES-200 | All languages   | German                        | Unicode code points | n/a               |          1012 |        1.200 |          1.188 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | Unicode code points | n/a               |          1012 |        1.171 |          1.162 |
| FLORES-200 | All languages   | English                       | GPT-2 BPE           | 50257             |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | GPT-2 BPE           | 50257             |          1012 |        7.513 |          7.403 |
| FLORES-200 | All languages   | Marathi                       | GPT-2 BPE           | 50257             |          1012 |        7.943 |          7.830 |
| FLORES-200 | All languages   | German                        | GPT-2 BPE           | 50257             |          1012 |        2.163 |          2.127 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | GPT-2 BPE           | 50257             |          1012 |        3.330 |          3.276 |
| FLORES-200 | All languages   | English                       | mBERT WordPiece     | 119547            |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | mBERT WordPiece     | 119547            |          1012 |        1.793 |          1.767 |
| FLORES-200 | All languages   | Marathi                       | mBERT WordPiece     | 119547            |          1012 |        1.992 |          1.949 |
| FLORES-200 | All languages   | German                        | mBERT WordPiece     | 119547            |          1012 |        1.265 |          1.250 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | mBERT WordPiece     | 119547            |          1012 |        2.408 |          2.387 |
| FLORES-200 | All languages   | English                       | XLM-R Unigram       | 250002            |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | XLM-R Unigram       | 250002            |          1012 |        1.254 |          1.250 |
| FLORES-200 | All languages   | Marathi                       | XLM-R Unigram       | 250002            |          1012 |        1.223 |          1.212 |
| FLORES-200 | All languages   | German                        | XLM-R Unigram       | 250002            |          1012 |        1.174 |          1.160 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | XLM-R Unigram       | 250002            |          1012 |        2.144 |          2.118 |
| FLORES-200 | All languages   | English                       | o200k_base          | 200000            |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | o200k_base          | 200000            |          1012 |        1.586 |          1.567 |
| FLORES-200 | All languages   | Marathi                       | o200k_base          | 200000            |          1012 |        1.831 |          1.800 |
| FLORES-200 | All languages   | German                        | o200k_base          | 200000            |          1012 |        1.316 |          1.300 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | o200k_base          | 200000            |          1012 |        2.575 |          2.545 |
| FLORES-200 | All languages   | English                       | BLOOM               | 250680            |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | BLOOM               | 250680            |          1012 |        1.288 |          1.273 |
| FLORES-200 | All languages   | Marathi                       | BLOOM               | 250680            |          1012 |        1.226 |          1.222 |
| FLORES-200 | All languages   | German                        | BLOOM               | 250680            |          1012 |        1.694 |          1.667 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | BLOOM               | 250680            |          1012 |        2.508 |          2.474 |

## Tatoeba · ratios to paired English

| dataset   | pair_language   | language                      | tokenizer           | vocabulary_size   |   valid_pairs |   mean_ratio |   median_ratio |
|:----------|:----------------|:------------------------------|:--------------------|:------------------|--------------:|-------------:|---------------:|
| Tatoeba   | Hindi           | English                       | Whitespace words    | n/a               |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | Whitespace words    | n/a               |          1000 |        1.145 |          1.091 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | Whitespace words    | n/a               |          1000 |        1.145 |          1.091 |
| Tatoeba   | Hindi           | English                       | Unicode code points | n/a               |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | Unicode code points | n/a               |          1000 |        1.028 |          1.000 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | Unicode code points | n/a               |          1000 |        1.279 |          1.231 |
| Tatoeba   | Hindi           | English                       | GPT-2 BPE           | 50257             |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | GPT-2 BPE           | 50257             |          1000 |        6.267 |          6.143 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | GPT-2 BPE           | 50257             |          1000 |        3.026 |          3.000 |
| Tatoeba   | Hindi           | English                       | mBERT WordPiece     | 119547            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | mBERT WordPiece     | 119547            |          1000 |        1.758 |          1.667 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | mBERT WordPiece     | 119547            |          1000 |        2.126 |          2.074 |
| Tatoeba   | Hindi           | English                       | XLM-R Unigram       | 250002            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | XLM-R Unigram       | 250002            |          1000 |        1.199 |          1.162 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | XLM-R Unigram       | 250002            |          1000 |        2.007 |          2.000 |
| Tatoeba   | Hindi           | English                       | o200k_base          | 200000            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | o200k_base          | 200000            |          1000 |        1.530 |          1.500 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | o200k_base          | 200000            |          1000 |        2.350 |          2.286 |
| Tatoeba   | Hindi           | English                       | BLOOM               | 250680            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | BLOOM               | 250680            |          1000 |        1.261 |          1.200 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | BLOOM               | 250680            |          1000 |        2.307 |          2.250 |

## Hindi in two scripts · matched with English

| dataset    | pair_language   | language                      | tokenizer           | vocabulary_size   |   valid_pairs |   mean_ratio |   median_ratio |
|:-----------|:----------------|:------------------------------|:--------------------|:------------------|--------------:|-------------:|---------------:|
| FLORES-200 | All languages   | English                       | Whitespace words    | n/a               |          1012 |        1.000 |          1.000 |
| Tatoeba    | Hindi           | English                       | Whitespace words    | n/a               |          1000 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | Whitespace words    | n/a               |          1012 |        1.179 |          1.167 |
| Tatoeba    | Hindi           | Hindi                         | Whitespace words    | n/a               |          1000 |        1.145 |          1.091 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | Whitespace words    | n/a               |          1012 |        1.179 |          1.167 |
| Tatoeba    | Hindi           | Hindi (romanized, rule-based) | Whitespace words    | n/a               |          1000 |        1.145 |          1.091 |
| FLORES-200 | All languages   | English                       | Unicode code points | n/a               |          1012 |        1.000 |          1.000 |
| Tatoeba    | Hindi           | English                       | Unicode code points | n/a               |          1000 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | Unicode code points | n/a               |          1012 |        0.964 |          0.960 |
| Tatoeba    | Hindi           | Hindi                         | Unicode code points | n/a               |          1000 |        1.028 |          1.000 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | Unicode code points | n/a               |          1012 |        1.171 |          1.162 |
| Tatoeba    | Hindi           | Hindi (romanized, rule-based) | Unicode code points | n/a               |          1000 |        1.279 |          1.231 |
| FLORES-200 | All languages   | English                       | GPT-2 BPE           | 50257             |          1012 |        1.000 |          1.000 |
| Tatoeba    | Hindi           | English                       | GPT-2 BPE           | 50257             |          1000 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | GPT-2 BPE           | 50257             |          1012 |        7.513 |          7.403 |
| Tatoeba    | Hindi           | Hindi                         | GPT-2 BPE           | 50257             |          1000 |        6.267 |          6.143 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | GPT-2 BPE           | 50257             |          1012 |        3.330 |          3.276 |
| Tatoeba    | Hindi           | Hindi (romanized, rule-based) | GPT-2 BPE           | 50257             |          1000 |        3.026 |          3.000 |
| FLORES-200 | All languages   | English                       | mBERT WordPiece     | 119547            |          1012 |        1.000 |          1.000 |
| Tatoeba    | Hindi           | English                       | mBERT WordPiece     | 119547            |          1000 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | mBERT WordPiece     | 119547            |          1012 |        1.793 |          1.767 |
| Tatoeba    | Hindi           | Hindi                         | mBERT WordPiece     | 119547            |          1000 |        1.758 |          1.667 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | mBERT WordPiece     | 119547            |          1012 |        2.408 |          2.387 |
| Tatoeba    | Hindi           | Hindi (romanized, rule-based) | mBERT WordPiece     | 119547            |          1000 |        2.126 |          2.074 |
| FLORES-200 | All languages   | English                       | XLM-R Unigram       | 250002            |          1012 |        1.000 |          1.000 |
| Tatoeba    | Hindi           | English                       | XLM-R Unigram       | 250002            |          1000 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | XLM-R Unigram       | 250002            |          1012 |        1.254 |          1.250 |
| Tatoeba    | Hindi           | Hindi                         | XLM-R Unigram       | 250002            |          1000 |        1.199 |          1.162 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | XLM-R Unigram       | 250002            |          1012 |        2.144 |          2.118 |
| Tatoeba    | Hindi           | Hindi (romanized, rule-based) | XLM-R Unigram       | 250002            |          1000 |        2.007 |          2.000 |
| FLORES-200 | All languages   | English                       | o200k_base          | 200000            |          1012 |        1.000 |          1.000 |
| Tatoeba    | Hindi           | English                       | o200k_base          | 200000            |          1000 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | o200k_base          | 200000            |          1012 |        1.586 |          1.567 |
| Tatoeba    | Hindi           | Hindi                         | o200k_base          | 200000            |          1000 |        1.530 |          1.500 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | o200k_base          | 200000            |          1012 |        2.575 |          2.545 |
| Tatoeba    | Hindi           | Hindi (romanized, rule-based) | o200k_base          | 200000            |          1000 |        2.350 |          2.286 |
| FLORES-200 | All languages   | English                       | BLOOM               | 250680            |          1012 |        1.000 |          1.000 |
| Tatoeba    | Hindi           | English                       | BLOOM               | 250680            |          1000 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | BLOOM               | 250680            |          1012 |        1.288 |          1.273 |
| Tatoeba    | Hindi           | Hindi                         | BLOOM               | 250680            |          1000 |        1.261 |          1.200 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | BLOOM               | 250680            |          1012 |        2.508 |          2.474 |
| Tatoeba    | Hindi           | Hindi (romanized, rule-based) | BLOOM               | 250680            |          1000 |        2.307 |          2.250 |

## Observations

**FLORES-200.** The mean ratio was lower for Hindi (romanized, rule-based) in **1 of 7 comparable methods**.

- GPT-2 BPE averaged **7.51×** for Hindi and **3.33×** for Hindi (romanized, rule-based).

- o200k_base averaged **1.59×** for Hindi and **2.58×** for Hindi (romanized, rule-based).

- BLOOM averaged **1.29×** for Hindi and **2.51×** for Hindi (romanized, rule-based).

**Tatoeba.** The mean ratio was lower for Hindi (romanized, rule-based) in **1 of 7 comparable methods**.

- GPT-2 BPE averaged **6.27×** for Hindi and **3.03×** for Hindi (romanized, rule-based).

- o200k_base averaged **1.53×** for Hindi and **2.35×** for Hindi (romanized, rule-based).

- BLOOM averaged **1.26×** for Hindi and **2.31×** for Hindi (romanized, rule-based).

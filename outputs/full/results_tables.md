# Multilingual tokenization results

Vocabulary sizes are assigned entries. Ratios are summarized across aligned pairs. Compare Tatoeba languages using ratios to their own paired English.

## Tatoeba source and pair availability

| dataset   | language   | config   | split   | found   |   usable_pairs |   selected_pairs | decision                            | source                                                                                                                                                                          |
|:----------|:-----------|:---------|:--------|:--------|---------------:|-----------------:|:------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Tatoeba   | Hindi      | eng-hin  | test    | True    |           4999 |             1000 | Kept                                | https://raw.githubusercontent.com/Helsinki-NLP/Tatoeba-Challenge/bd05f087e91e359a88594bd6d6c99a079e0ac621/data/release/test/v2023-09-26/tatoeba-test-v2023-09-26.eng-hin.txt.gz |
| Tatoeba   | German     | deu-eng  | test    | True    |          32565 |             1000 | Kept                                | https://raw.githubusercontent.com/Helsinki-NLP/Tatoeba-Challenge/bd05f087e91e359a88594bd6d6c99a079e0ac621/data/release/test/v2023-09-26/tatoeba-test-v2023-09-26.deu-eng.txt.gz |
| Tatoeba   | Spanish    | eng-spa  | test    | True    |          24514 |             1000 | Kept                                | https://raw.githubusercontent.com/Helsinki-NLP/Tatoeba-Challenge/bd05f087e91e359a88594bd6d6c99a079e0ac621/data/release/test/v2023-09-26/tatoeba-test-v2023-09-26.eng-spa.txt.gz |
| Tatoeba   | Marathi    | eng-mar  | test    | True    |          11026 |             1000 | Kept                                | https://raw.githubusercontent.com/Helsinki-NLP/Tatoeba-Challenge/bd05f087e91e359a88594bd6d6c99a079e0ac621/data/release/test/v2023-09-26/tatoeba-test-v2023-09-26.eng-mar.txt.gz |
| Tatoeba   | Bengali    | ben-eng  | test    | True    |           2497 |             1000 | Kept                                | https://raw.githubusercontent.com/Helsinki-NLP/Tatoeba-Challenge/bd05f087e91e359a88594bd6d6c99a079e0ac621/data/release/test/v2023-09-26/tatoeba-test-v2023-09-26.ben-eng.txt.gz |
| Tatoeba   | Tamil      | eng-tam  | test    | True    |            356 |                0 | Dropped: fewer than 500 usable rows | https://raw.githubusercontent.com/Helsinki-NLP/Tatoeba-Challenge/bd05f087e91e359a88594bd6d6c99a079e0ac621/data/release/test/v2023-09-26/tatoeba-test-v2023-09-26.eng-tam.txt.gz |
| Tatoeba   | Urdu       | eng-urd  | test    | True    |           1663 |             1000 | Kept                                | https://raw.githubusercontent.com/Helsinki-NLP/Tatoeba-Challenge/bd05f087e91e359a88594bd6d6c99a079e0ac621/data/release/test/v2023-09-26/tatoeba-test-v2023-09-26.eng-urd.txt.gz |

## Tokenizer vocabulary and coverage

| dataset      | language      | tokenizer           | algorithm                    | vocabulary_size   | tokenizer_training_data                                     | source                                                                                                |
|:-------------|:--------------|:--------------------|:-----------------------------|:------------------|:------------------------------------------------------------|:------------------------------------------------------------------------------------------------------|
| All datasets | All languages | Whitespace words    | Whitespace splitting         | n/a               | n/a                                                         | https://docs.python.org/3/library/stdtypes.html#str.split                                             |
| All datasets | All languages | Unicode code points | Unicode code-point iteration | n/a               | n/a                                                         | https://docs.python.org/3/howto/unicode.html                                                          |
| All datasets | All languages | GPT-2 BPE           | Byte-level BPE               | 50257             | not documented                                              | https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf |
| All datasets | All languages | mBERT WordPiece     | WordPiece                    | 119547            | Smoothed multilingual Wikipedia word counts                 | https://github.com/google-research/bert/blob/master/multilingual.md#data-source-and-sampling          |
| All datasets | All languages | XLM-R Unigram       | SentencePiece Unigram        | 250002            | Multilingual filtered Common Crawl text                     | https://aclanthology.org/2020.acl-main.747.pdf                                                        |
| All datasets | All languages | cl100k_base         | Byte-level BPE               | 100261            | not documented                                              | https://github.com/openai/tiktoken/blob/0.12.0/tiktoken_ext/openai_public.py                          |
| All datasets | All languages | o200k_base          | Byte-level BPE               | 200000            | not documented                                              | https://github.com/openai/tiktoken/blob/0.12.0/tiktoken_ext/openai_public.py                          |
| All datasets | All languages | Qwen3-0.6B          | Byte-level BPE               | 151669            | not documented                                              | https://arxiv.org/html/2505.09388v1#S2                                                                |
| All datasets | All languages | BLOOM               | Byte-level BPE               | 250680            | Deduplicated subset of ROOTS, sampled by language           | https://arxiv.org/html/2211.05100#S3.SS3                                                              |
| All datasets | All languages | MuRIL               | WordPiece                    | 197285            | Upsampled multilingual and transliterated pre-training data | https://arxiv.org/html/2103.10730#S2.SS1                                                              |

## FLORES-200 sentence metrics

| dataset    | language                      | tokenizer           | vocabulary_size   |   sentences |   mean_whitespace_words |   mean_tokens_per_sentence |   mean_tokens_per_word | unknown_token_pct     |
|:-----------|:------------------------------|:--------------------|:------------------|------------:|------------------------:|---------------------------:|-----------------------:|:----------------------|
| FLORES-200 | English                       | Whitespace words    | n/a               |        1012 |                  21.641 |                     21.641 |                  1.000 | n/a                   |
| FLORES-200 | Hindi                         | Whitespace words    | n/a               |        1012 |                  25.339 |                     25.339 |                  1.000 | n/a                   |
| FLORES-200 | German                        | Whitespace words    | n/a               |        1012 |                  21.502 |                     21.502 |                  1.000 | n/a                   |
| FLORES-200 | Spanish                       | Whitespace words    | n/a               |        1012 |                  25.772 |                     25.772 |                  1.000 | n/a                   |
| FLORES-200 | Marathi                       | Whitespace words    | n/a               |        1012 |                  18.820 |                     18.820 |                  1.000 | n/a                   |
| FLORES-200 | Bengali                       | Whitespace words    | n/a               |        1012 |                  19.275 |                     19.275 |                  1.000 | n/a                   |
| FLORES-200 | Tamil                         | Whitespace words    | n/a               |        1012 |                  16.576 |                     16.576 |                  1.000 | n/a                   |
| FLORES-200 | Urdu                          | Whitespace words    | n/a               |        1012 |                  27.325 |                     27.325 |                  1.000 | n/a                   |
| FLORES-200 | Hindi (romanized, rule-based) | Whitespace words    | n/a               |        1012 |                  25.339 |                     25.339 |                  1.000 | n/a                   |
| FLORES-200 | English                       | Unicode code points | n/a               |        1012 |                  21.641 |                    109.760 |                  5.108 | n/a                   |
| FLORES-200 | Hindi                         | Unicode code points | n/a               |        1012 |                  25.339 |                    105.280 |                  4.178 | n/a                   |
| FLORES-200 | German                        | Unicode code points | n/a               |        1012 |                  21.502 |                    131.475 |                  6.169 | n/a                   |
| FLORES-200 | Spanish                       | Unicode code points | n/a               |        1012 |                  25.772 |                    130.364 |                  5.091 | n/a                   |
| FLORES-200 | Marathi                       | Unicode code points | n/a               |        1012 |                  18.820 |                    113.573 |                  6.072 | n/a                   |
| FLORES-200 | Bengali                       | Unicode code points | n/a               |        1012 |                  19.275 |                    110.491 |                  5.787 | n/a                   |
| FLORES-200 | Tamil                         | Unicode code points | n/a               |        1012 |                  16.576 |                    136.628 |                  8.314 | n/a                   |
| FLORES-200 | Urdu                          | Unicode code points | n/a               |        1012 |                  27.325 |                    102.047 |                  3.757 | n/a                   |
| FLORES-200 | Hindi (romanized, rule-based) | Unicode code points | n/a               |        1012 |                  25.339 |                    127.876 |                  5.070 | n/a                   |
| FLORES-200 | English                       | GPT-2 BPE           | 50257             |        1012 |                  21.641 |                     26.723 |                  1.244 | n/a                   |
| FLORES-200 | Hindi                         | GPT-2 BPE           | 50257             |        1012 |                  25.339 |                    198.308 |                  7.867 | n/a                   |
| FLORES-200 | German                        | GPT-2 BPE           | 50257             |        1012 |                  21.502 |                     57.238 |                  2.685 | n/a                   |
| FLORES-200 | Spanish                       | GPT-2 BPE           | 50257             |        1012 |                  25.772 |                     52.901 |                  2.066 | n/a                   |
| FLORES-200 | Marathi                       | GPT-2 BPE           | 50257             |        1012 |                  18.820 |                    209.952 |                 11.225 | n/a                   |
| FLORES-200 | Bengali                       | GPT-2 BPE           | 50257             |        1012 |                  19.275 |                    256.689 |                 13.438 | n/a                   |
| FLORES-200 | Tamil                         | GPT-2 BPE           | 50257             |        1012 |                  16.576 |                    415.189 |                 25.251 | n/a                   |
| FLORES-200 | Urdu                          | GPT-2 BPE           | 50257             |        1012 |                  27.325 |                    166.714 |                  6.124 | n/a                   |
| FLORES-200 | Hindi (romanized, rule-based) | GPT-2 BPE           | 50257             |        1012 |                  25.339 |                     87.961 |                  3.500 | n/a                   |
| FLORES-200 | English                       | mBERT WordPiece     | 119547            |        1012 |                  21.641 |                     28.526 |                  1.328 | 0.16281003186919774   |
| FLORES-200 | Hindi                         | mBERT WordPiece     | 119547            |        1012 |                  25.339 |                     50.611 |                  2.019 | 0.30458042094576127   |
| FLORES-200 | German                        | mBERT WordPiece     | 119547            |        1012 |                  21.502 |                     35.890 |                  1.686 | 0.2257647091214449    |
| FLORES-200 | Spanish                       | mBERT WordPiece     | 119547            |        1012 |                  25.772 |                     36.705 |                  1.433 | 0.0026921523758244715 |
| FLORES-200 | Marathi                       | mBERT WordPiece     | 119547            |        1012 |                  18.820 |                     56.223 |                  3.013 | 0.014060248163380083  |
| FLORES-200 | Bengali                       | mBERT WordPiece     | 119547            |        1012 |                  19.275 |                     55.738 |                  2.931 | 0.019501125746804474  |
| FLORES-200 | Tamil                         | mBERT WordPiece     | 119547            |        1012 |                  16.576 |                     60.075 |                  3.657 | 0.009869070333574577  |
| FLORES-200 | Urdu                          | mBERT WordPiece     | 119547            |        1012 |                  27.325 |                     48.563 |                  1.794 | 0.12208521548040532   |
| FLORES-200 | Hindi (romanized, rule-based) | mBERT WordPiece     | 119547            |        1012 |                  25.339 |                     67.828 |                  2.699 | 0.757553684333207     |
| FLORES-200 | English                       | XLM-R Unigram       | 250002            |        1012 |                  21.641 |                     30.297 |                  1.413 | 0.0                   |
| FLORES-200 | Hindi                         | XLM-R Unigram       | 250002            |        1012 |                  25.339 |                     37.768 |                  1.506 | 0.0                   |
| FLORES-200 | German                        | XLM-R Unigram       | 250002            |        1012 |                  21.502 |                     35.495 |                  1.666 | 0.0                   |
| FLORES-200 | Spanish                       | XLM-R Unigram       | 250002            |        1012 |                  25.772 |                     36.249 |                  1.417 | 0.0                   |
| FLORES-200 | Marathi                       | XLM-R Unigram       | 250002            |        1012 |                  18.820 |                     36.887 |                  1.976 | 0.0                   |
| FLORES-200 | Bengali                       | XLM-R Unigram       | 250002            |        1012 |                  19.275 |                     41.619 |                  2.188 | 0.0                   |
| FLORES-200 | Tamil                         | XLM-R Unigram       | 250002            |        1012 |                  16.576 |                     40.864 |                  2.485 | 0.0                   |
| FLORES-200 | Urdu                          | XLM-R Unigram       | 250002            |        1012 |                  27.325 |                     37.067 |                  1.366 | 0.0                   |
| FLORES-200 | Hindi (romanized, rule-based) | XLM-R Unigram       | 250002            |        1012 |                  25.339 |                     64.380 |                  2.559 | 0.0368363697757586    |
| FLORES-200 | English                       | cl100k_base         | 100261            |        1012 |                  21.641 |                     26.860 |                  1.250 | n/a                   |
| FLORES-200 | Hindi                         | cl100k_base         | 100261            |        1012 |                  25.339 |                    128.037 |                  5.085 | n/a                   |
| FLORES-200 | German                        | cl100k_base         | 100261            |        1012 |                  21.502 |                     42.592 |                  2.003 | n/a                   |
| FLORES-200 | Spanish                       | cl100k_base         | 100261            |        1012 |                  25.772 |                     41.435 |                  1.620 | n/a                   |
| FLORES-200 | Marathi                       | cl100k_base         | 100261            |        1012 |                  18.820 |                    135.600 |                  7.253 | n/a                   |
| FLORES-200 | Bengali                       | cl100k_base         | 100261            |        1012 |                  19.275 |                    157.992 |                  8.278 | n/a                   |
| FLORES-200 | Tamil                         | cl100k_base         | 100261            |        1012 |                  16.576 |                    205.304 |                 12.482 | n/a                   |
| FLORES-200 | Urdu                          | cl100k_base         | 100261            |        1012 |                  27.325 |                    116.558 |                  4.293 | n/a                   |
| FLORES-200 | Hindi (romanized, rule-based) | cl100k_base         | 100261            |        1012 |                  25.339 |                     89.166 |                  3.552 | n/a                   |
| FLORES-200 | English                       | o200k_base          | 200000            |        1012 |                  21.641 |                     26.554 |                  1.236 | n/a                   |
| FLORES-200 | Hindi                         | o200k_base          | 200000            |        1012 |                  25.339 |                     41.746 |                  1.670 | n/a                   |
| FLORES-200 | German                        | o200k_base          | 200000            |        1012 |                  21.502 |                     34.806 |                  1.635 | n/a                   |
| FLORES-200 | Spanish                       | o200k_base          | 200000            |        1012 |                  25.772 |                     34.954 |                  1.365 | n/a                   |
| FLORES-200 | Marathi                       | o200k_base          | 200000            |        1012 |                  18.820 |                     48.205 |                  2.585 | n/a                   |
| FLORES-200 | Bengali                       | o200k_base          | 200000            |        1012 |                  19.275 |                     45.465 |                  2.394 | n/a                   |
| FLORES-200 | Tamil                         | o200k_base          | 200000            |        1012 |                  16.576 |                     52.564 |                  3.199 | n/a                   |
| FLORES-200 | Urdu                          | o200k_base          | 200000            |        1012 |                  27.325 |                     43.888 |                  1.625 | n/a                   |
| FLORES-200 | Hindi (romanized, rule-based) | o200k_base          | 200000            |        1012 |                  25.339 |                     67.686 |                  2.691 | n/a                   |
| FLORES-200 | English                       | Qwen3-0.6B          | 151669            |        1012 |                  21.641 |                     27.293 |                  1.271 | n/a                   |
| FLORES-200 | Hindi                         | Qwen3-0.6B          | 151669            |        1012 |                  25.339 |                    120.511 |                  4.778 | n/a                   |
| FLORES-200 | German                        | Qwen3-0.6B          | 151669            |        1012 |                  21.502 |                     42.547 |                  2.001 | n/a                   |
| FLORES-200 | Spanish                       | Qwen3-0.6B          | 151669            |        1012 |                  25.772 |                     41.511 |                  1.623 | n/a                   |
| FLORES-200 | Marathi                       | Qwen3-0.6B          | 151669            |        1012 |                  18.820 |                    125.964 |                  6.730 | n/a                   |
| FLORES-200 | Bengali                       | Qwen3-0.6B          | 151669            |        1012 |                  19.275 |                    137.168 |                  7.170 | n/a                   |
| FLORES-200 | Tamil                         | Qwen3-0.6B          | 151669            |        1012 |                  16.576 |                    166.826 |                 10.136 | n/a                   |
| FLORES-200 | Urdu                          | Qwen3-0.6B          | 151669            |        1012 |                  27.325 |                     85.930 |                  3.162 | n/a                   |
| FLORES-200 | Hindi (romanized, rule-based) | Qwen3-0.6B          | 151669            |        1012 |                  25.339 |                     76.590 |                  3.045 | n/a                   |
| FLORES-200 | English                       | BLOOM               | 250680            |        1012 |                  21.641 |                     27.091 |                  1.262 | n/a                   |
| FLORES-200 | Hindi                         | BLOOM               | 250680            |        1012 |                  25.339 |                     34.624 |                  1.382 | n/a                   |
| FLORES-200 | German                        | BLOOM               | 250680            |        1012 |                  21.502 |                     45.594 |                  2.141 | n/a                   |
| FLORES-200 | Spanish                       | BLOOM               | 250680            |        1012 |                  25.772 |                     32.692 |                  1.277 | n/a                   |
| FLORES-200 | Marathi                       | BLOOM               | 250680            |        1012 |                  18.820 |                     33.019 |                  1.772 | n/a                   |
| FLORES-200 | Bengali                       | BLOOM               | 250680            |        1012 |                  19.275 |                     31.641 |                  1.666 | n/a                   |
| FLORES-200 | Tamil                         | BLOOM               | 250680            |        1012 |                  16.576 |                     34.788 |                  2.118 | n/a                   |
| FLORES-200 | Urdu                          | BLOOM               | 250680            |        1012 |                  27.325 |                     36.719 |                  1.358 | n/a                   |
| FLORES-200 | Hindi (romanized, rule-based) | BLOOM               | 250680            |        1012 |                  25.339 |                     67.309 |                  2.675 | n/a                   |
| FLORES-200 | English                       | MuRIL               | 197285            |        1012 |                  21.641 |                     27.254 |                  1.269 | 0.01812842173960335   |
| FLORES-200 | Hindi                         | MuRIL               | 197285            |        1012 |                  25.339 |                     31.545 |                  1.254 | 0.0031324395439168025 |
| FLORES-200 | German                        | MuRIL               | 197285            |        1012 |                  21.502 |                     55.110 |                  2.585 | 0.6132219253734019    |
| FLORES-200 | Spanish                       | MuRIL               | 197285            |        1012 |                  25.772 |                     54.062 |                  2.109 | 0.023761218036592275  |
| FLORES-200 | Marathi                       | MuRIL               | 197285            |        1012 |                  18.820 |                     28.984 |                  1.552 | 0.0                   |
| FLORES-200 | Bengali                       | MuRIL               | 197285            |        1012 |                  19.275 |                     27.286 |                  1.427 | 0.007242965269981531  |
| FLORES-200 | Tamil                         | MuRIL               | 197285            |        1012 |                  16.576 |                     28.858 |                  1.751 | 0.0                   |
| FLORES-200 | Urdu                          | MuRIL               | 197285            |        1012 |                  27.325 |                     34.226 |                  1.262 | 0.005774172128071138  |
| FLORES-200 | Hindi (romanized, rule-based) | MuRIL               | 197285            |        1012 |                  25.339 |                     51.239 |                  2.027 | 12.693331276275698    |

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
| Tatoeba   | English                       | cl100k_base         | 100261            |        1000 |                   5.623 |                      7.094 |                  1.324 | n/a                 |
| Tatoeba   | Hindi                         | cl100k_base         | 100261            |        1000 |                   6.235 |                     30.023 |                  4.933 | n/a                 |
| Tatoeba   | Hindi (romanized, rule-based) | cl100k_base         | 100261            |        1000 |                   6.235 |                     20.804 |                  3.463 | n/a                 |
| Tatoeba   | English                       | o200k_base          | 200000            |        1000 |                   5.623 |                      6.861 |                  1.273 | n/a                 |
| Tatoeba   | Hindi                         | o200k_base          | 200000            |        1000 |                   6.235 |                     10.251 |                  1.746 | n/a                 |
| Tatoeba   | Hindi (romanized, rule-based) | o200k_base          | 200000            |        1000 |                   6.235 |                     15.901 |                  2.640 | n/a                 |
| Tatoeba   | English                       | Qwen3-0.6B          | 151669            |        1000 |                   5.623 |                      7.103 |                  1.325 | n/a                 |
| Tatoeba   | Hindi                         | Qwen3-0.6B          | 151669            |        1000 |                   6.235 |                     27.472 |                  4.477 | n/a                 |
| Tatoeba   | Hindi (romanized, rule-based) | Qwen3-0.6B          | 151669            |        1000 |                   6.235 |                     17.698 |                  2.928 | n/a                 |
| Tatoeba   | English                       | BLOOM               | 250680            |        1000 |                   5.623 |                      6.945 |                  1.293 | n/a                 |
| Tatoeba   | Hindi                         | BLOOM               | 250680            |        1000 |                   6.235 |                      8.575 |                  1.456 | n/a                 |
| Tatoeba   | Hindi (romanized, rule-based) | BLOOM               | 250680            |        1000 |                   6.235 |                     15.840 |                  2.624 | n/a                 |
| Tatoeba   | English                       | MuRIL               | 197285            |        1000 |                   5.623 |                      7.344 |                  1.381 | 0.0                 |
| Tatoeba   | Hindi                         | MuRIL               | 197285            |        1000 |                   6.235 |                      7.892 |                  1.327 | 0.0                 |
| Tatoeba   | Hindi (romanized, rule-based) | MuRIL               | 197285            |        1000 |                   6.235 |                     13.192 |                  2.177 | 10.354760460885386  |

### English–German

| dataset   | language   | tokenizer           | vocabulary_size   |   sentences |   mean_whitespace_words |   mean_tokens_per_sentence |   mean_tokens_per_word | unknown_token_pct   |
|:----------|:-----------|:--------------------|:------------------|------------:|------------------------:|---------------------------:|-----------------------:|:--------------------|
| Tatoeba   | English    | Whitespace words    | n/a               |        1000 |                   7.679 |                      7.679 |                  1.000 | n/a                 |
| Tatoeba   | German     | Whitespace words    | n/a               |        1000 |                   7.564 |                      7.564 |                  1.000 | n/a                 |
| Tatoeba   | English    | Unicode code points | n/a               |        1000 |                   7.679 |                     33.050 |                  4.350 | n/a                 |
| Tatoeba   | German     | Unicode code points | n/a               |        1000 |                   7.564 |                     38.431 |                  5.104 | n/a                 |
| Tatoeba   | English    | GPT-2 BPE           | 50257             |        1000 |                   7.679 |                      9.639 |                  1.281 | n/a                 |
| Tatoeba   | German     | GPT-2 BPE           | 50257             |        1000 |                   7.564 |                     18.165 |                  2.421 | n/a                 |
| Tatoeba   | English    | mBERT WordPiece     | 119547            |        1000 |                   7.679 |                     10.586 |                  1.419 | 0.08501794823351597 |
| Tatoeba   | German     | mBERT WordPiece     | 119547            |        1000 |                   7.564 |                     11.981 |                  1.615 | 0.4674067273182539  |
| Tatoeba   | English    | XLM-R Unigram       | 250002            |        1000 |                   7.679 |                     10.656 |                  1.428 | 0.0                 |
| Tatoeba   | German     | XLM-R Unigram       | 250002            |        1000 |                   7.564 |                     11.257 |                  1.510 | 0.0                 |
| Tatoeba   | English    | cl100k_base         | 100261            |        1000 |                   7.679 |                      9.590 |                  1.277 | n/a                 |
| Tatoeba   | German     | cl100k_base         | 100261            |        1000 |                   7.564 |                     13.021 |                  1.752 | n/a                 |
| Tatoeba   | English    | o200k_base          | 200000            |        1000 |                   7.679 |                      9.265 |                  1.225 | n/a                 |
| Tatoeba   | German     | o200k_base          | 200000            |        1000 |                   7.564 |                     11.071 |                  1.491 | n/a                 |
| Tatoeba   | English    | Qwen3-0.6B          | 151669            |        1000 |                   7.679 |                      9.610 |                  1.280 | n/a                 |
| Tatoeba   | German     | Qwen3-0.6B          | 151669            |        1000 |                   7.564 |                     12.964 |                  1.743 | n/a                 |
| Tatoeba   | English    | BLOOM               | 250680            |        1000 |                   7.679 |                      9.509 |                  1.262 | n/a                 |
| Tatoeba   | German     | BLOOM               | 250680            |        1000 |                   7.564 |                     14.360 |                  1.931 | n/a                 |
| Tatoeba   | English    | MuRIL               | 197285            |        1000 |                   7.679 |                     10.136 |                  1.355 | 0.0                 |
| Tatoeba   | German     | MuRIL               | 197285            |        1000 |                   7.564 |                     17.482 |                  2.336 | 0.7207413339434847  |

### English–Spanish

| dataset   | language   | tokenizer           | vocabulary_size   |   sentences |   mean_whitespace_words |   mean_tokens_per_sentence |   mean_tokens_per_word | unknown_token_pct   |
|:----------|:-----------|:--------------------|:------------------|------------:|------------------------:|---------------------------:|-----------------------:|:--------------------|
| Tatoeba   | English    | Whitespace words    | n/a               |        1000 |                   8.109 |                      8.109 |                  1.000 | n/a                 |
| Tatoeba   | Spanish    | Whitespace words    | n/a               |        1000 |                   8.014 |                      8.014 |                  1.000 | n/a                 |
| Tatoeba   | English    | Unicode code points | n/a               |        1000 |                   8.109 |                     35.899 |                  4.413 | n/a                 |
| Tatoeba   | Spanish    | Unicode code points | n/a               |        1000 |                   8.014 |                     37.966 |                  4.860 | n/a                 |
| Tatoeba   | English    | GPT-2 BPE           | 50257             |        1000 |                   8.109 |                     10.227 |                  1.284 | n/a                 |
| Tatoeba   | Spanish    | GPT-2 BPE           | 50257             |        1000 |                   8.014 |                     17.219 |                  2.263 | n/a                 |
| Tatoeba   | English    | mBERT WordPiece     | 119547            |        1000 |                   8.109 |                     11.286 |                  1.429 | 0.06202374623427255 |
| Tatoeba   | Spanish    | mBERT WordPiece     | 119547            |        1000 |                   8.014 |                     12.391 |                  1.644 | 0.0                 |
| Tatoeba   | English    | XLM-R Unigram       | 250002            |        1000 |                   8.109 |                     11.421 |                  1.436 | 0.0                 |
| Tatoeba   | Spanish    | XLM-R Unigram       | 250002            |        1000 |                   8.014 |                     11.861 |                  1.565 | 0.0                 |
| Tatoeba   | English    | cl100k_base         | 100261            |        1000 |                   8.109 |                     10.215 |                  1.283 | n/a                 |
| Tatoeba   | Spanish    | cl100k_base         | 100261            |        1000 |                   8.014 |                     13.281 |                  1.752 | n/a                 |
| Tatoeba   | English    | o200k_base          | 200000            |        1000 |                   8.109 |                      9.866 |                  1.231 | n/a                 |
| Tatoeba   | Spanish    | o200k_base          | 200000            |        1000 |                   8.014 |                     11.328 |                  1.493 | n/a                 |
| Tatoeba   | English    | Qwen3-0.6B          | 151669            |        1000 |                   8.109 |                     10.240 |                  1.284 | n/a                 |
| Tatoeba   | Spanish    | Qwen3-0.6B          | 151669            |        1000 |                   8.014 |                     13.221 |                  1.744 | n/a                 |
| Tatoeba   | English    | BLOOM               | 250680            |        1000 |                   8.109 |                     10.097 |                  1.263 | n/a                 |
| Tatoeba   | Spanish    | BLOOM               | 250680            |        1000 |                   8.014 |                     10.806 |                  1.421 | n/a                 |
| Tatoeba   | English    | MuRIL               | 197285            |        1000 |                   8.109 |                     10.748 |                  1.353 | 0.0                 |
| Tatoeba   | Spanish    | MuRIL               | 197285            |        1000 |                   8.014 |                     17.297 |                  2.249 | 1.1851766202231602  |

### English–Marathi

| dataset   | language   | tokenizer           | vocabulary_size   |   sentences |   mean_whitespace_words |   mean_tokens_per_sentence |   mean_tokens_per_word | unknown_token_pct   |
|:----------|:-----------|:--------------------|:------------------|------------:|------------------------:|---------------------------:|-----------------------:|:--------------------|
| Tatoeba   | English    | Whitespace words    | n/a               |        1000 |                   5.429 |                      5.429 |                  1.000 | n/a                 |
| Tatoeba   | Marathi    | Whitespace words    | n/a               |        1000 |                   4.809 |                      4.809 |                  1.000 | n/a                 |
| Tatoeba   | English    | Unicode code points | n/a               |        1000 |                   5.429 |                     22.965 |                  4.303 | n/a                 |
| Tatoeba   | Marathi    | Unicode code points | n/a               |        1000 |                   4.809 |                     23.770 |                  4.965 | n/a                 |
| Tatoeba   | English    | GPT-2 BPE           | 50257             |        1000 |                   5.429 |                      7.003 |                  1.324 | n/a                 |
| Tatoeba   | Marathi    | GPT-2 BPE           | 50257             |        1000 |                   4.809 |                     43.556 |                  9.079 | n/a                 |
| Tatoeba   | English    | mBERT WordPiece     | 119547            |        1000 |                   5.429 |                      7.588 |                  1.451 | 0.03953610964681075 |
| Tatoeba   | Marathi    | mBERT WordPiece     | 119547            |        1000 |                   4.809 |                     13.877 |                  2.931 | 0.0                 |
| Tatoeba   | English    | XLM-R Unigram       | 250002            |        1000 |                   5.429 |                      7.599 |                  1.449 | 0.0                 |
| Tatoeba   | Marathi    | XLM-R Unigram       | 250002            |        1000 |                   4.809 |                      8.930 |                  1.898 | 0.0                 |
| Tatoeba   | English    | cl100k_base         | 100261            |        1000 |                   5.429 |                      6.990 |                  1.321 | n/a                 |
| Tatoeba   | Marathi    | cl100k_base         | 100261            |        1000 |                   4.809 |                     28.742 |                  6.001 | n/a                 |
| Tatoeba   | English    | o200k_base          | 200000            |        1000 |                   5.429 |                      6.731 |                  1.265 | n/a                 |
| Tatoeba   | Marathi    | o200k_base          | 200000            |        1000 |                   4.809 |                     12.105 |                  2.575 | n/a                 |
| Tatoeba   | English    | Qwen3-0.6B          | 151669            |        1000 |                   5.429 |                      7.005 |                  1.323 | n/a                 |
| Tatoeba   | Marathi    | Qwen3-0.6B          | 151669            |        1000 |                   4.809 |                     26.765 |                  5.576 | n/a                 |
| Tatoeba   | English    | BLOOM               | 250680            |        1000 |                   5.429 |                      6.838 |                  1.290 | n/a                 |
| Tatoeba   | Marathi    | BLOOM               | 250680            |        1000 |                   4.809 |                      8.531 |                  1.832 | n/a                 |
| Tatoeba   | English    | MuRIL               | 197285            |        1000 |                   5.429 |                      7.281 |                  1.385 | 0.0                 |
| Tatoeba   | Marathi    | MuRIL               | 197285            |        1000 |                   4.809 |                      7.663 |                  1.638 | 0.0                 |

### English–Bengali

| dataset   | language   | tokenizer           | vocabulary_size   |   sentences |   mean_whitespace_words |   mean_tokens_per_sentence |   mean_tokens_per_word | unknown_token_pct   |
|:----------|:-----------|:--------------------|:------------------|------------:|------------------------:|---------------------------:|-----------------------:|:--------------------|
| Tatoeba   | English    | Whitespace words    | n/a               |        1000 |                   4.559 |                      4.559 |                  1.000 | n/a                 |
| Tatoeba   | Bengali    | Whitespace words    | n/a               |        1000 |                   4.443 |                      4.443 |                  1.000 | n/a                 |
| Tatoeba   | English    | Unicode code points | n/a               |        1000 |                   4.559 |                     19.181 |                  4.368 | n/a                 |
| Tatoeba   | Bengali    | Unicode code points | n/a               |        1000 |                   4.443 |                     20.050 |                  4.630 | n/a                 |
| Tatoeba   | English    | GPT-2 BPE           | 50257             |        1000 |                   4.559 |                      5.976 |                  1.387 | n/a                 |
| Tatoeba   | Bengali    | GPT-2 BPE           | 50257             |        1000 |                   4.443 |                     46.468 |                 10.640 | n/a                 |
| Tatoeba   | English    | mBERT WordPiece     | 119547            |        1000 |                   4.559 |                      6.685 |                  1.575 | 0.0                 |
| Tatoeba   | Bengali    | mBERT WordPiece     | 119547            |        1000 |                   4.443 |                     12.282 |                  2.919 | 0.0                 |
| Tatoeba   | English    | XLM-R Unigram       | 250002            |        1000 |                   4.559 |                      6.636 |                  1.566 | 0.0                 |
| Tatoeba   | Bengali    | XLM-R Unigram       | 250002            |        1000 |                   4.443 |                      8.424 |                  2.018 | 0.0                 |
| Tatoeba   | English    | cl100k_base         | 100261            |        1000 |                   4.559 |                      5.966 |                  1.382 | n/a                 |
| Tatoeba   | Bengali    | cl100k_base         | 100261            |        1000 |                   4.443 |                     30.029 |                  6.957 | n/a                 |
| Tatoeba   | English    | o200k_base          | 200000            |        1000 |                   4.559 |                      5.709 |                  1.313 | n/a                 |
| Tatoeba   | Bengali    | o200k_base          | 200000            |        1000 |                   4.443 |                      9.303 |                  2.243 | n/a                 |
| Tatoeba   | English    | Qwen3-0.6B          | 151669            |        1000 |                   4.559 |                      5.977 |                  1.384 | n/a                 |
| Tatoeba   | Bengali    | Qwen3-0.6B          | 151669            |        1000 |                   4.443 |                     24.825 |                  5.676 | n/a                 |
| Tatoeba   | English    | BLOOM               | 250680            |        1000 |                   4.559 |                      5.854 |                  1.357 | n/a                 |
| Tatoeba   | Bengali    | BLOOM               | 250680            |        1000 |                   4.443 |                      7.023 |                  1.698 | n/a                 |
| Tatoeba   | English    | MuRIL               | 197285            |        1000 |                   4.559 |                      6.310 |                  1.478 | 0.0                 |
| Tatoeba   | Bengali    | MuRIL               | 197285            |        1000 |                   4.443 |                      6.405 |                  1.532 | 0.0                 |

### English–Urdu

| dataset   | language   | tokenizer           | vocabulary_size   |   sentences |   mean_whitespace_words |   mean_tokens_per_sentence |   mean_tokens_per_word | unknown_token_pct    |
|:----------|:-----------|:--------------------|:------------------|------------:|------------------------:|---------------------------:|-----------------------:|:---------------------|
| Tatoeba   | English    | Whitespace words    | n/a               |        1000 |                   6.179 |                      6.179 |                  1.000 | n/a                  |
| Tatoeba   | Urdu       | Whitespace words    | n/a               |        1000 |                   7.333 |                      7.333 |                  1.000 | n/a                  |
| Tatoeba   | English    | Unicode code points | n/a               |        1000 |                   6.179 |                     25.658 |                  4.245 | n/a                  |
| Tatoeba   | Urdu       | Unicode code points | n/a               |        1000 |                   7.333 |                     25.029 |                  3.467 | n/a                  |
| Tatoeba   | English    | GPT-2 BPE           | 50257             |        1000 |                   6.179 |                      7.646 |                  1.286 | n/a                  |
| Tatoeba   | Urdu       | GPT-2 BPE           | 50257             |        1000 |                   7.333 |                     42.965 |                  5.938 | n/a                  |
| Tatoeba   | English    | mBERT WordPiece     | 119547            |        1000 |                   6.179 |                      8.299 |                  1.414 | 0.0                  |
| Tatoeba   | Urdu       | mBERT WordPiece     | 119547            |        1000 |                   7.333 |                     12.668 |                  1.786 | 0.015787811809283233 |
| Tatoeba   | English    | XLM-R Unigram       | 250002            |        1000 |                   6.179 |                      8.322 |                  1.416 | 0.0                  |
| Tatoeba   | Urdu       | XLM-R Unigram       | 250002            |        1000 |                   7.333 |                      9.180 |                  1.281 | 0.0                  |
| Tatoeba   | English    | cl100k_base         | 100261            |        1000 |                   6.179 |                      7.638 |                  1.284 | n/a                  |
| Tatoeba   | Urdu       | cl100k_base         | 100261            |        1000 |                   7.333 |                     31.856 |                  4.457 | n/a                  |
| Tatoeba   | English    | o200k_base          | 200000            |        1000 |                   6.179 |                      7.422 |                  1.240 | n/a                  |
| Tatoeba   | Urdu       | o200k_base          | 200000            |        1000 |                   7.333 |                     11.374 |                  1.608 | n/a                  |
| Tatoeba   | English    | Qwen3-0.6B          | 151669            |        1000 |                   6.179 |                      7.655 |                  1.287 | n/a                  |
| Tatoeba   | Urdu       | Qwen3-0.6B          | 151669            |        1000 |                   7.333 |                     22.745 |                  3.151 | n/a                  |
| Tatoeba   | English    | BLOOM               | 250680            |        1000 |                   6.179 |                      7.527 |                  1.262 | n/a                  |
| Tatoeba   | Urdu       | BLOOM               | 250680            |        1000 |                   7.333 |                      9.585 |                  1.354 | n/a                  |
| Tatoeba   | English    | MuRIL               | 197285            |        1000 |                   6.179 |                      7.909 |                  1.342 | 0.012643823492224048 |
| Tatoeba   | Urdu       | MuRIL               | 197285            |        1000 |                   7.333 |                      9.139 |                  1.282 | 0.0328263486158223   |

## FLORES-200 · ratios to paired English

| dataset    | pair_language   | language                      | tokenizer           | vocabulary_size   |   valid_pairs |   mean_ratio |   median_ratio |
|:-----------|:----------------|:------------------------------|:--------------------|:------------------|--------------:|-------------:|---------------:|
| FLORES-200 | All languages   | English                       | Whitespace words    | n/a               |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | Whitespace words    | n/a               |          1012 |        1.179 |          1.167 |
| FLORES-200 | All languages   | German                        | Whitespace words    | n/a               |          1012 |        0.997 |          1.000 |
| FLORES-200 | All languages   | Spanish                       | Whitespace words    | n/a               |          1012 |        1.207 |          1.188 |
| FLORES-200 | All languages   | Marathi                       | Whitespace words    | n/a               |          1012 |        0.879 |          0.866 |
| FLORES-200 | All languages   | Bengali                       | Whitespace words    | n/a               |          1012 |        0.897 |          0.889 |
| FLORES-200 | All languages   | Tamil                         | Whitespace words    | n/a               |          1012 |        0.774 |          0.765 |
| FLORES-200 | All languages   | Urdu                          | Whitespace words    | n/a               |          1012 |        1.272 |          1.261 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | Whitespace words    | n/a               |          1012 |        1.179 |          1.167 |
| FLORES-200 | All languages   | English                       | Unicode code points | n/a               |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | Unicode code points | n/a               |          1012 |        0.964 |          0.960 |
| FLORES-200 | All languages   | German                        | Unicode code points | n/a               |          1012 |        1.200 |          1.188 |
| FLORES-200 | All languages   | Spanish                       | Unicode code points | n/a               |          1012 |        1.199 |          1.185 |
| FLORES-200 | All languages   | Marathi                       | Unicode code points | n/a               |          1012 |        1.040 |          1.029 |
| FLORES-200 | All languages   | Bengali                       | Unicode code points | n/a               |          1012 |        1.012 |          1.000 |
| FLORES-200 | All languages   | Tamil                         | Unicode code points | n/a               |          1012 |        1.256 |          1.247 |
| FLORES-200 | All languages   | Urdu                          | Unicode code points | n/a               |          1012 |        0.936 |          0.930 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | Unicode code points | n/a               |          1012 |        1.171 |          1.162 |
| FLORES-200 | All languages   | English                       | GPT-2 BPE           | 50257             |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | GPT-2 BPE           | 50257             |          1012 |        7.513 |          7.403 |
| FLORES-200 | All languages   | German                        | GPT-2 BPE           | 50257             |          1012 |        2.163 |          2.127 |
| FLORES-200 | All languages   | Spanish                       | GPT-2 BPE           | 50257             |          1012 |        2.012 |          1.967 |
| FLORES-200 | All languages   | Marathi                       | GPT-2 BPE           | 50257             |          1012 |        7.943 |          7.830 |
| FLORES-200 | All languages   | Bengali                       | GPT-2 BPE           | 50257             |          1012 |        9.725 |          9.569 |
| FLORES-200 | All languages   | Tamil                         | GPT-2 BPE           | 50257             |          1012 |       15.767 |         15.597 |
| FLORES-200 | All languages   | Urdu                          | GPT-2 BPE           | 50257             |          1012 |        6.311 |          6.274 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | GPT-2 BPE           | 50257             |          1012 |        3.330 |          3.276 |
| FLORES-200 | All languages   | English                       | mBERT WordPiece     | 119547            |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | mBERT WordPiece     | 119547            |          1012 |        1.793 |          1.767 |
| FLORES-200 | All languages   | German                        | mBERT WordPiece     | 119547            |          1012 |        1.265 |          1.250 |
| FLORES-200 | All languages   | Spanish                       | mBERT WordPiece     | 119547            |          1012 |        1.304 |          1.280 |
| FLORES-200 | All languages   | Marathi                       | mBERT WordPiece     | 119547            |          1012 |        1.992 |          1.949 |
| FLORES-200 | All languages   | Bengali                       | mBERT WordPiece     | 119547            |          1012 |        1.977 |          1.935 |
| FLORES-200 | All languages   | Tamil                         | mBERT WordPiece     | 119547            |          1012 |        2.134 |          2.086 |
| FLORES-200 | All languages   | Urdu                          | mBERT WordPiece     | 119547            |          1012 |        1.721 |          1.700 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | mBERT WordPiece     | 119547            |          1012 |        2.408 |          2.387 |
| FLORES-200 | All languages   | English                       | XLM-R Unigram       | 250002            |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | XLM-R Unigram       | 250002            |          1012 |        1.254 |          1.250 |
| FLORES-200 | All languages   | German                        | XLM-R Unigram       | 250002            |          1012 |        1.174 |          1.160 |
| FLORES-200 | All languages   | Spanish                       | XLM-R Unigram       | 250002            |          1012 |        1.209 |          1.192 |
| FLORES-200 | All languages   | Marathi                       | XLM-R Unigram       | 250002            |          1012 |        1.223 |          1.212 |
| FLORES-200 | All languages   | Bengali                       | XLM-R Unigram       | 250002            |          1012 |        1.380 |          1.370 |
| FLORES-200 | All languages   | Tamil                         | XLM-R Unigram       | 250002            |          1012 |        1.357 |          1.347 |
| FLORES-200 | All languages   | Urdu                          | XLM-R Unigram       | 250002            |          1012 |        1.229 |          1.217 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | XLM-R Unigram       | 250002            |          1012 |        2.144 |          2.118 |
| FLORES-200 | All languages   | English                       | cl100k_base         | 100261            |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | cl100k_base         | 100261            |          1012 |        4.830 |          4.762 |
| FLORES-200 | All languages   | German                        | cl100k_base         | 100261            |          1012 |        1.599 |          1.570 |
| FLORES-200 | All languages   | Spanish                       | cl100k_base         | 100261            |          1012 |        1.565 |          1.538 |
| FLORES-200 | All languages   | Marathi                       | cl100k_base         | 100261            |          1012 |        5.107 |          5.012 |
| FLORES-200 | All languages   | Bengali                       | cl100k_base         | 100261            |          1012 |        5.961 |          5.872 |
| FLORES-200 | All languages   | Tamil                         | cl100k_base         | 100261            |          1012 |        7.761 |          7.685 |
| FLORES-200 | All languages   | Urdu                          | cl100k_base         | 100261            |          1012 |        4.402 |          4.364 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | cl100k_base         | 100261            |          1012 |        3.362 |          3.299 |
| FLORES-200 | All languages   | English                       | o200k_base          | 200000            |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | o200k_base          | 200000            |          1012 |        1.586 |          1.567 |
| FLORES-200 | All languages   | German                        | o200k_base          | 200000            |          1012 |        1.316 |          1.300 |
| FLORES-200 | All languages   | Spanish                       | o200k_base          | 200000            |          1012 |        1.331 |          1.312 |
| FLORES-200 | All languages   | Marathi                       | o200k_base          | 200000            |          1012 |        1.831 |          1.800 |
| FLORES-200 | All languages   | Bengali                       | o200k_base          | 200000            |          1012 |        1.727 |          1.706 |
| FLORES-200 | All languages   | Tamil                         | o200k_base          | 200000            |          1012 |        2.001 |          1.962 |
| FLORES-200 | All languages   | Urdu                          | o200k_base          | 200000            |          1012 |        1.668 |          1.651 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | o200k_base          | 200000            |          1012 |        2.575 |          2.545 |
| FLORES-200 | All languages   | English                       | Qwen3-0.6B          | 151669            |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | Qwen3-0.6B          | 151669            |          1012 |        4.490 |          4.444 |
| FLORES-200 | All languages   | German                        | Qwen3-0.6B          | 151669            |          1012 |        1.575 |          1.545 |
| FLORES-200 | All languages   | Spanish                       | Qwen3-0.6B          | 151669            |          1012 |        1.546 |          1.516 |
| FLORES-200 | All languages   | Marathi                       | Qwen3-0.6B          | 151669            |          1012 |        4.686 |          4.627 |
| FLORES-200 | All languages   | Bengali                       | Qwen3-0.6B          | 151669            |          1012 |        5.104 |          5.040 |
| FLORES-200 | All languages   | Tamil                         | Qwen3-0.6B          | 151669            |          1012 |        6.232 |          6.203 |
| FLORES-200 | All languages   | Urdu                          | Qwen3-0.6B          | 151669            |          1012 |        3.198 |          3.188 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | Qwen3-0.6B          | 151669            |          1012 |        2.849 |          2.821 |
| FLORES-200 | All languages   | English                       | BLOOM               | 250680            |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | BLOOM               | 250680            |          1012 |        1.288 |          1.273 |
| FLORES-200 | All languages   | German                        | BLOOM               | 250680            |          1012 |        1.694 |          1.667 |
| FLORES-200 | All languages   | Spanish                       | BLOOM               | 250680            |          1012 |        1.219 |          1.200 |
| FLORES-200 | All languages   | Marathi                       | BLOOM               | 250680            |          1012 |        1.226 |          1.222 |
| FLORES-200 | All languages   | Bengali                       | BLOOM               | 250680            |          1012 |        1.177 |          1.163 |
| FLORES-200 | All languages   | Tamil                         | BLOOM               | 250680            |          1012 |        1.293 |          1.267 |
| FLORES-200 | All languages   | Urdu                          | BLOOM               | 250680            |          1012 |        1.366 |          1.357 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | BLOOM               | 250680            |          1012 |        2.508 |          2.474 |
| FLORES-200 | All languages   | English                       | MuRIL               | 197285            |          1012 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | MuRIL               | 197285            |          1012 |        1.166 |          1.150 |
| FLORES-200 | All languages   | German                        | MuRIL               | 197285            |          1012 |        2.043 |          2.000 |
| FLORES-200 | All languages   | Spanish                       | MuRIL               | 197285            |          1012 |        2.017 |          2.000 |
| FLORES-200 | All languages   | Marathi                       | MuRIL               | 197285            |          1012 |        1.069 |          1.048 |
| FLORES-200 | All languages   | Bengali                       | MuRIL               | 197285            |          1012 |        1.005 |          1.000 |
| FLORES-200 | All languages   | Tamil                         | MuRIL               | 197285            |          1012 |        1.065 |          1.044 |
| FLORES-200 | All languages   | Urdu                          | MuRIL               | 197285            |          1012 |        1.266 |          1.259 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | MuRIL               | 197285            |          1012 |        1.895 |          1.871 |

## Tatoeba · ratios to paired English

| dataset   | pair_language   | language                      | tokenizer           | vocabulary_size   |   valid_pairs |   mean_ratio |   median_ratio |
|:----------|:----------------|:------------------------------|:--------------------|:------------------|--------------:|-------------:|---------------:|
| Tatoeba   | Hindi           | English                       | Whitespace words    | n/a               |          1000 |        1.000 |          1.000 |
| Tatoeba   | German          | English                       | Whitespace words    | n/a               |          1000 |        1.000 |          1.000 |
| Tatoeba   | Spanish         | English                       | Whitespace words    | n/a               |          1000 |        1.000 |          1.000 |
| Tatoeba   | Marathi         | English                       | Whitespace words    | n/a               |          1000 |        1.000 |          1.000 |
| Tatoeba   | Bengali         | English                       | Whitespace words    | n/a               |          1000 |        1.000 |          1.000 |
| Tatoeba   | Urdu            | English                       | Whitespace words    | n/a               |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | Whitespace words    | n/a               |          1000 |        1.145 |          1.091 |
| Tatoeba   | German          | German                        | Whitespace words    | n/a               |          1000 |        1.008 |          1.000 |
| Tatoeba   | Spanish         | Spanish                       | Whitespace words    | n/a               |          1000 |        0.983 |          1.000 |
| Tatoeba   | Marathi         | Marathi                       | Whitespace words    | n/a               |          1000 |        0.923 |          1.000 |
| Tatoeba   | Bengali         | Bengali                       | Whitespace words    | n/a               |          1000 |        1.019 |          1.000 |
| Tatoeba   | Urdu            | Urdu                          | Whitespace words    | n/a               |          1000 |        1.232 |          1.200 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | Whitespace words    | n/a               |          1000 |        1.145 |          1.091 |
| Tatoeba   | Hindi           | English                       | Unicode code points | n/a               |          1000 |        1.000 |          1.000 |
| Tatoeba   | German          | English                       | Unicode code points | n/a               |          1000 |        1.000 |          1.000 |
| Tatoeba   | Spanish         | English                       | Unicode code points | n/a               |          1000 |        1.000 |          1.000 |
| Tatoeba   | Marathi         | English                       | Unicode code points | n/a               |          1000 |        1.000 |          1.000 |
| Tatoeba   | Bengali         | English                       | Unicode code points | n/a               |          1000 |        1.000 |          1.000 |
| Tatoeba   | Urdu            | English                       | Unicode code points | n/a               |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | Unicode code points | n/a               |          1000 |        1.028 |          1.000 |
| Tatoeba   | German          | German                        | Unicode code points | n/a               |          1000 |        1.181 |          1.160 |
| Tatoeba   | Spanish         | Spanish                       | Unicode code points | n/a               |          1000 |        1.065 |          1.049 |
| Tatoeba   | Marathi         | Marathi                       | Unicode code points | n/a               |          1000 |        1.060 |          1.000 |
| Tatoeba   | Bengali         | Bengali                       | Unicode code points | n/a               |          1000 |        1.088 |          1.044 |
| Tatoeba   | Urdu            | Urdu                          | Unicode code points | n/a               |          1000 |        1.012 |          1.000 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | Unicode code points | n/a               |          1000 |        1.279 |          1.231 |
| Tatoeba   | Hindi           | English                       | GPT-2 BPE           | 50257             |          1000 |        1.000 |          1.000 |
| Tatoeba   | German          | English                       | GPT-2 BPE           | 50257             |          1000 |        1.000 |          1.000 |
| Tatoeba   | Spanish         | English                       | GPT-2 BPE           | 50257             |          1000 |        1.000 |          1.000 |
| Tatoeba   | Marathi         | English                       | GPT-2 BPE           | 50257             |          1000 |        1.000 |          1.000 |
| Tatoeba   | Bengali         | English                       | GPT-2 BPE           | 50257             |          1000 |        1.000 |          1.000 |
| Tatoeba   | Urdu            | English                       | GPT-2 BPE           | 50257             |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | GPT-2 BPE           | 50257             |          1000 |        6.267 |          6.143 |
| Tatoeba   | German          | German                        | GPT-2 BPE           | 50257             |          1000 |        1.900 |          1.857 |
| Tatoeba   | Spanish         | Spanish                       | GPT-2 BPE           | 50257             |          1000 |        1.695 |          1.667 |
| Tatoeba   | Marathi         | Marathi                       | GPT-2 BPE           | 50257             |          1000 |        6.271 |          6.167 |
| Tatoeba   | Bengali         | Bengali                       | GPT-2 BPE           | 50257             |          1000 |        7.867 |          7.679 |
| Tatoeba   | Urdu            | Urdu                          | GPT-2 BPE           | 50257             |          1000 |        5.674 |          5.571 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | GPT-2 BPE           | 50257             |          1000 |        3.026 |          3.000 |
| Tatoeba   | Hindi           | English                       | mBERT WordPiece     | 119547            |          1000 |        1.000 |          1.000 |
| Tatoeba   | German          | English                       | mBERT WordPiece     | 119547            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Spanish         | English                       | mBERT WordPiece     | 119547            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Marathi         | English                       | mBERT WordPiece     | 119547            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Bengali         | English                       | mBERT WordPiece     | 119547            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Urdu            | English                       | mBERT WordPiece     | 119547            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | mBERT WordPiece     | 119547            |          1000 |        1.758 |          1.667 |
| Tatoeba   | German          | German                        | mBERT WordPiece     | 119547            |          1000 |        1.152 |          1.134 |
| Tatoeba   | Spanish         | Spanish                       | mBERT WordPiece     | 119547            |          1000 |        1.114 |          1.111 |
| Tatoeba   | Marathi         | Marathi                       | mBERT WordPiece     | 119547            |          1000 |        1.875 |          1.833 |
| Tatoeba   | Bengali         | Bengali                       | mBERT WordPiece     | 119547            |          1000 |        1.914 |          1.857 |
| Tatoeba   | Urdu            | Urdu                          | mBERT WordPiece     | 119547            |          1000 |        1.565 |          1.500 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | mBERT WordPiece     | 119547            |          1000 |        2.126 |          2.074 |
| Tatoeba   | Hindi           | English                       | XLM-R Unigram       | 250002            |          1000 |        1.000 |          1.000 |
| Tatoeba   | German          | English                       | XLM-R Unigram       | 250002            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Spanish         | English                       | XLM-R Unigram       | 250002            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Marathi         | English                       | XLM-R Unigram       | 250002            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Bengali         | English                       | XLM-R Unigram       | 250002            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Urdu            | English                       | XLM-R Unigram       | 250002            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | XLM-R Unigram       | 250002            |          1000 |        1.199 |          1.162 |
| Tatoeba   | German          | German                        | XLM-R Unigram       | 250002            |          1000 |        1.065 |          1.000 |
| Tatoeba   | Spanish         | Spanish                       | XLM-R Unigram       | 250002            |          1000 |        1.056 |          1.000 |
| Tatoeba   | Marathi         | Marathi                       | XLM-R Unigram       | 250002            |          1000 |        1.202 |          1.167 |
| Tatoeba   | Bengali         | Bengali                       | XLM-R Unigram       | 250002            |          1000 |        1.323 |          1.250 |
| Tatoeba   | Urdu            | Urdu                          | XLM-R Unigram       | 250002            |          1000 |        1.120 |          1.111 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | XLM-R Unigram       | 250002            |          1000 |        2.007 |          2.000 |
| Tatoeba   | Hindi           | English                       | cl100k_base         | 100261            |          1000 |        1.000 |          1.000 |
| Tatoeba   | German          | English                       | cl100k_base         | 100261            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Spanish         | English                       | cl100k_base         | 100261            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Marathi         | English                       | cl100k_base         | 100261            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Bengali         | English                       | cl100k_base         | 100261            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Urdu            | English                       | cl100k_base         | 100261            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | cl100k_base         | 100261            |          1000 |        4.248 |          4.167 |
| Tatoeba   | German          | German                        | cl100k_base         | 100261            |          1000 |        1.374 |          1.333 |
| Tatoeba   | Spanish         | Spanish                       | cl100k_base         | 100261            |          1000 |        1.309 |          1.286 |
| Tatoeba   | Marathi         | Marathi                       | cl100k_base         | 100261            |          1000 |        4.146 |          4.000 |
| Tatoeba   | Bengali         | Bengali                       | cl100k_base         | 100261            |          1000 |        5.128 |          5.000 |
| Tatoeba   | Urdu            | Urdu                          | cl100k_base         | 100261            |          1000 |        4.246 |          4.167 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | cl100k_base         | 100261            |          1000 |        2.968 |          2.889 |
| Tatoeba   | Hindi           | English                       | o200k_base          | 200000            |          1000 |        1.000 |          1.000 |
| Tatoeba   | German          | English                       | o200k_base          | 200000            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Spanish         | English                       | o200k_base          | 200000            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Marathi         | English                       | o200k_base          | 200000            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Bengali         | English                       | o200k_base          | 200000            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Urdu            | English                       | o200k_base          | 200000            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | o200k_base          | 200000            |          1000 |        1.530 |          1.500 |
| Tatoeba   | German          | German                        | o200k_base          | 200000            |          1000 |        1.211 |          1.200 |
| Tatoeba   | Spanish         | Spanish                       | o200k_base          | 200000            |          1000 |        1.157 |          1.143 |
| Tatoeba   | Marathi         | Marathi                       | o200k_base          | 200000            |          1000 |        1.843 |          1.800 |
| Tatoeba   | Bengali         | Bengali                       | o200k_base          | 200000            |          1000 |        1.702 |          1.667 |
| Tatoeba   | Urdu            | Urdu                          | o200k_base          | 200000            |          1000 |        1.568 |          1.500 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | o200k_base          | 200000            |          1000 |        2.350 |          2.286 |
| Tatoeba   | Hindi           | English                       | Qwen3-0.6B          | 151669            |          1000 |        1.000 |          1.000 |
| Tatoeba   | German          | English                       | Qwen3-0.6B          | 151669            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Spanish         | English                       | Qwen3-0.6B          | 151669            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Marathi         | English                       | Qwen3-0.6B          | 151669            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Bengali         | English                       | Qwen3-0.6B          | 151669            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Urdu            | English                       | Qwen3-0.6B          | 151669            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | Qwen3-0.6B          | 151669            |          1000 |        3.866 |          3.778 |
| Tatoeba   | German          | German                        | Qwen3-0.6B          | 151669            |          1000 |        1.365 |          1.333 |
| Tatoeba   | Spanish         | Spanish                       | Qwen3-0.6B          | 151669            |          1000 |        1.302 |          1.275 |
| Tatoeba   | Marathi         | Marathi                       | Qwen3-0.6B          | 151669            |          1000 |        3.854 |          3.800 |
| Tatoeba   | Bengali         | Bengali                       | Qwen3-0.6B          | 151669            |          1000 |        4.196 |          4.000 |
| Tatoeba   | Urdu            | Urdu                          | Qwen3-0.6B          | 151669            |          1000 |        3.006 |          3.000 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | Qwen3-0.6B          | 151669            |          1000 |        2.513 |          2.444 |
| Tatoeba   | Hindi           | English                       | BLOOM               | 250680            |          1000 |        1.000 |          1.000 |
| Tatoeba   | German          | English                       | BLOOM               | 250680            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Spanish         | English                       | BLOOM               | 250680            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Marathi         | English                       | BLOOM               | 250680            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Bengali         | English                       | BLOOM               | 250680            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Urdu            | English                       | BLOOM               | 250680            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | BLOOM               | 250680            |          1000 |        1.261 |          1.200 |
| Tatoeba   | German          | German                        | BLOOM               | 250680            |          1000 |        1.530 |          1.500 |
| Tatoeba   | Spanish         | Spanish                       | BLOOM               | 250680            |          1000 |        1.075 |          1.000 |
| Tatoeba   | Marathi         | Marathi                       | BLOOM               | 250680            |          1000 |        1.280 |          1.250 |
| Tatoeba   | Bengali         | Bengali                       | BLOOM               | 250680            |          1000 |        1.243 |          1.200 |
| Tatoeba   | Urdu            | Urdu                          | BLOOM               | 250680            |          1000 |        1.304 |          1.250 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | BLOOM               | 250680            |          1000 |        2.307 |          2.250 |
| Tatoeba   | Hindi           | English                       | MuRIL               | 197285            |          1000 |        1.000 |          1.000 |
| Tatoeba   | German          | English                       | MuRIL               | 197285            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Spanish         | English                       | MuRIL               | 197285            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Marathi         | English                       | MuRIL               | 197285            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Bengali         | English                       | MuRIL               | 197285            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Urdu            | English                       | MuRIL               | 197285            |          1000 |        1.000 |          1.000 |
| Tatoeba   | Hindi           | Hindi                         | MuRIL               | 197285            |          1000 |        1.098 |          1.000 |
| Tatoeba   | German          | German                        | MuRIL               | 197285            |          1000 |        1.755 |          1.714 |
| Tatoeba   | Spanish         | Spanish                       | MuRIL               | 197285            |          1000 |        1.623 |          1.600 |
| Tatoeba   | Marathi         | Marathi                       | MuRIL               | 197285            |          1000 |        1.083 |          1.000 |
| Tatoeba   | Bengali         | Bengali                       | MuRIL               | 197285            |          1000 |        1.061 |          1.000 |
| Tatoeba   | Urdu            | Urdu                          | MuRIL               | 197285            |          1000 |        1.183 |          1.143 |
| Tatoeba   | Hindi           | Hindi (romanized, rule-based) | MuRIL               | 197285            |          1000 |        1.823 |          1.800 |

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
| FLORES-200 | All languages   | English                       | cl100k_base         | 100261            |          1012 |        1.000 |          1.000 |
| Tatoeba    | Hindi           | English                       | cl100k_base         | 100261            |          1000 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | cl100k_base         | 100261            |          1012 |        4.830 |          4.762 |
| Tatoeba    | Hindi           | Hindi                         | cl100k_base         | 100261            |          1000 |        4.248 |          4.167 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | cl100k_base         | 100261            |          1012 |        3.362 |          3.299 |
| Tatoeba    | Hindi           | Hindi (romanized, rule-based) | cl100k_base         | 100261            |          1000 |        2.968 |          2.889 |
| FLORES-200 | All languages   | English                       | o200k_base          | 200000            |          1012 |        1.000 |          1.000 |
| Tatoeba    | Hindi           | English                       | o200k_base          | 200000            |          1000 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | o200k_base          | 200000            |          1012 |        1.586 |          1.567 |
| Tatoeba    | Hindi           | Hindi                         | o200k_base          | 200000            |          1000 |        1.530 |          1.500 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | o200k_base          | 200000            |          1012 |        2.575 |          2.545 |
| Tatoeba    | Hindi           | Hindi (romanized, rule-based) | o200k_base          | 200000            |          1000 |        2.350 |          2.286 |
| FLORES-200 | All languages   | English                       | Qwen3-0.6B          | 151669            |          1012 |        1.000 |          1.000 |
| Tatoeba    | Hindi           | English                       | Qwen3-0.6B          | 151669            |          1000 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | Qwen3-0.6B          | 151669            |          1012 |        4.490 |          4.444 |
| Tatoeba    | Hindi           | Hindi                         | Qwen3-0.6B          | 151669            |          1000 |        3.866 |          3.778 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | Qwen3-0.6B          | 151669            |          1012 |        2.849 |          2.821 |
| Tatoeba    | Hindi           | Hindi (romanized, rule-based) | Qwen3-0.6B          | 151669            |          1000 |        2.513 |          2.444 |
| FLORES-200 | All languages   | English                       | BLOOM               | 250680            |          1012 |        1.000 |          1.000 |
| Tatoeba    | Hindi           | English                       | BLOOM               | 250680            |          1000 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | BLOOM               | 250680            |          1012 |        1.288 |          1.273 |
| Tatoeba    | Hindi           | Hindi                         | BLOOM               | 250680            |          1000 |        1.261 |          1.200 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | BLOOM               | 250680            |          1012 |        2.508 |          2.474 |
| Tatoeba    | Hindi           | Hindi (romanized, rule-based) | BLOOM               | 250680            |          1000 |        2.307 |          2.250 |
| FLORES-200 | All languages   | English                       | MuRIL               | 197285            |          1012 |        1.000 |          1.000 |
| Tatoeba    | Hindi           | English                       | MuRIL               | 197285            |          1000 |        1.000 |          1.000 |
| FLORES-200 | All languages   | Hindi                         | MuRIL               | 197285            |          1012 |        1.166 |          1.150 |
| Tatoeba    | Hindi           | Hindi                         | MuRIL               | 197285            |          1000 |        1.098 |          1.000 |
| FLORES-200 | All languages   | Hindi (romanized, rule-based) | MuRIL               | 197285            |          1012 |        1.895 |          1.871 |
| Tatoeba    | Hindi           | Hindi (romanized, rule-based) | MuRIL               | 197285            |          1000 |        1.823 |          1.800 |

## Observations

**FLORES-200.** The mean ratio was lower for Hindi (romanized, rule-based) than for Hindi in **3 of 10 methods**.

- GPT-2 BPE averaged **7.51** tokens per paired English token for Hindi and **3.33** for Hindi (romanized, rule-based).

- o200k_base averaged **1.59** tokens per paired English token for Hindi and **2.58** for Hindi (romanized, rule-based).

- MuRIL averaged **1.17** tokens per paired English token for Hindi and **1.90** for Hindi (romanized, rule-based).

**Tatoeba.** The mean ratio was lower for Hindi (romanized, rule-based) than for Hindi in **3 of 10 methods**.

- GPT-2 BPE averaged **6.27** tokens per paired English token for Hindi and **3.03** for Hindi (romanized, rule-based).

- o200k_base averaged **1.53** tokens per paired English token for Hindi and **2.35** for Hindi (romanized, rule-based).

- MuRIL averaged **1.10** tokens per paired English token for Hindi and **1.82** for Hindi (romanized, rule-based).

In FLORES-200, **Tamil** had the largest mean ratio for GPT-2 (**15.77**).

In Tatoeba, **Bengali** had the largest mean ratio for GPT-2 (**7.87**).

The largest recorded unknown-token rate was **12.69%** for MuRIL on Hindi (romanized, rule-based) in FLORES-200 (pair group: All languages).

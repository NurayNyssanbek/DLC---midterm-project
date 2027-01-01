## Baseline models and evaluation

We used the six fixed ID lists with seed 42. Character TF-IDF used 3–5 character sequences and up to 20,000 features fitted on training text only. Both main models used the same feature matrix. We report PR-AUC as average precision (AP). We chose settings by validation AP and maximized validation F1 separately for each decision threshold. Test scores were computed once per fitted model after selection.

| Split | Model | Selected setting | Validation AP | Threshold |
|---|---|---|---:|---:|
| Main | Logistic regression | C = 0.5 | 0.985075 | 0.979730 |
| Main | MLP | 16 hidden units | 0.947242 | 0.951386 |
| Random | Logistic regression | C = 0.5 | 0.996857 | 0.337346 |

We compared C values of 0.5 and 2.0 and one-hidden-layer MLPs with 16 or 32 ReLU units. Adam used batches of 512 for up to 20 epochs. We stopped after three epochs without validation AP improvement and restored the best weights. The selected MLP peaked at epoch 2 and stopped at epoch 5. Timing reflects one run with numerical thread pools limited to one thread. Fit time excludes vectorization, validation and discarded candidates. Inference includes vectorization, scoring and thresholding over the full test batch, normalized to 1,000 requests.

### Main test set (11,621 requests)

| Model | AP | F1 | Precision | Recall | FPR | Fit (s) | ms / 1,000 |
|---|---:|---:|---:|---:|---:|---:|---:|
| LR | 0.945905 | 0.843772 | 0.963668 | 0.750408 | 0.048723 | 4.120 | 176.64 |
| MLP | 0.915179 | 0.855078 | 0.902281 | 0.812568 | 0.151558 | 3.036 | 202.01 |

Logistic regression had the highest validation AP, so we exported its predictions for error analysis. It also achieved higher test AP and precision. The MLP had higher F1 and recall, but flagged 15.16% of normal requests compared with 4.87% for LR. LR missed 1,835 of 7,352 SQL injections and raised 208 false alarms. The next model should improve recall while keeping the false positive rate close to or below the LR baseline.

### Split comparison

For the random split we refitted TF-IDF and LR on the raw training partition, kept C fixed and selected a new threshold on random validation data.

| LR test split | AP | F1 | Precision | Recall | FPR | Fit (s) | ms / 1,000 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Main | 0.945905 | 0.843772 | 0.963668 | 0.750408 | 0.048723 | 4.120 | 176.64 |
| Random | 0.997174 | 0.977346 | 0.980096 | 0.974611 | 0.009386 | 6.716 | 84.32 |

Random-split AP exceeded main-split AP by 0.0513. Our independent check found 17,503 exact matches among 30,000 random test requests and 18,530 template matches including exact matches, compared with zero of each on the main split. Published scores from random splits may therefore overestimate performance on unseen request patterns. Cleaning, training size and SQLi prevalence also differ, so overlap alone cannot explain the gap. The main split preserves time order within each class, and its combined time windows overlap across classes.

Template matching uses unquote_plus, lowercasing and replacement of each digit sequence with 0. Counts represent test rows whose text or template occurs in train.

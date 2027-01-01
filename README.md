# DLC Midterm — Robust Deep Learning Detection of SQL Injection Attacks

Task: from the text of an HTTP request decide whether it is an SQL injection (`label = 1`) or a normal request (`label = 0`).

## Data (Person 1)
* Dataset: **SR-BH 2020 multi-label dataset** (Sureda Riera et al.), Harvard Dataverse, <https://doi.org/10.7910/DVN/OGOIXX>, licence CC0 1.0.
* Download `data_capec_multilabel.csv` (416 MB, MD5 `173ec515308bdce5aec19cfd5b792596`) and put it in `data/`.
* The dataset and the derived files `data/raw_sample.csv`, `data/clean.csv` are **not** committed (see `.gitignore`); they are shared with the team separately.

## Run
```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace notebooks/01_data_and_splits.ipynb
```
or open the notebook and run it from top to bottom. All randomness uses `seed = 42`.

## Outputs of notebook 01
| Path | Content |
|---|---|
| `data/raw_sample.csv` | 200 000 random labelled rows: `id, timestamp, text, label` |
| `data/clean.csv` | after removing empty text, conflicting labels and exact duplicates |
| `splits/main_{train,val,test}.csv` | **main split** ids — chronological 70/15/15 within each class, then template filter. Do not change; the Endterm uses the same split |
| `splits/random_{train,val,test}.csv` | random stratified 70/15/15 split of `raw_sample.csv` (for the leakage comparison) |
| `report/person1_data_section.md` | dataset card, cleaning table, split table, leakage checks |
| `screenshots/Fig_M*_P1_*.png` | figures and tables for the report |

`id` = row number (0-based) in `data_capec_multilabel.csv`, so every split file can be joined back to `clean.csv` / `raw_sample.csv`:
```python
clean = pd.read_csv("data/clean.csv")
train = clean[clean.id.isin(pd.read_csv("splits/main_train.csv").id)]
```

## Note on the main split
All SQL injections in SR-BH 2020 occur on 17–19 July 2020. A single global time cut left validation with 82 normal vs 12 985 SQLi requests, so the team agreed to split chronologically **within each class** (earliest 70 % / next 15 % / latest 15 % of normal and of SQLi requests separately).

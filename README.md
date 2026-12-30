
# Cyber Attack Detection with Machine Learning

A supervised machine learning intrusion detection pipeline built on the **UNSW-NB15** network traffic dataset (257,673 total records across 9 modern attack families) to classify network flows as **Normal (0)** or **Attack (1)**.

## Key Highlights

* **Data Leakage Prevention:** Verified a 100% deterministic mapping between `attack_cat` and `label` (`Normal` = 0, all 9 attack categories = 1) and dropped both `attack_cat` and `id` prior to modeling.
* **Domain Feature Engineering:** Created 5 traffic-behavior features (`total_bytes`, `total_packets`, `byte_ratio`, `packet_ratio`, `load_ratio`) — four of which ranked in the **Top 7** Random Forest feature importances.
* **Zero Test-Set Leakage:** Reserved the official 82,332-record test split strictly for final evaluation; all encoding, scaling, benchmarking, and hyperparameter tuning were performed inside an 80/20 stratified validation split.
* **Real-World Generalization:** Achieved **98.44% attack recall** and **0.9797 ROC-AUC** on completely unseen test traffic despite a train-to-test class shift (68.06% → 55.06% attacks).

---

## Dataset Summary

| Split | Records | Attack (`1`) | Normal (`0`) |
|---|---:|---:|---:|
| Training & Validation | 175,341 | 68.06% | 31.94% |
| Final Unseen Test | 82,332 | 55.06% | 44.94% |

* **Source:** UNSW-NB15 (Australian Centre for Cyber Security)
* **Attack Categories:** Generic, Exploits, Fuzzers, DoS, Reconnaissance, Analysis, Backdoor, Shellcode, Worms
* **Note:** Outliers in packet/byte/rate metrics were intentionally retained because extreme traffic spikes represent authentic attack signatures rather than noise.

---

## Model Benchmarking & Results

### Stratified Validation Set (35,069 records)

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression (Scaled) | 93.71% | 92.45% | 98.83% | 0.9553 | 0.9845 |
| Decision Tree | 94.90% | 96.46% | 96.04% | 0.9625 | 0.9438 |
| XGBoost | 95.53% | 95.92% | 97.58% | 0.9674 | 0.9925 |
| Random Forest (Baseline) | 96.01% | 96.50% | 97.68% | 0.9709 | 0.9937 |
| **Random Forest (Tuned)** | **96.03%** | **96.40%** | **97.82%** | **0.9711** | **0.9940** |

### Final Unseen Test Set (82,332 records) — Tuned Random Forest

*Best Hyperparameters (via 3-fold `RandomizedSearchCV` on a 50K stratified sample, retrained on all 175,341 rows):* `n_estimators=300`, `max_features='log2'`, `max_depth=None`, `min_samples_split=2`, `min_samples_leaf=1`.

| Metric | Score |
|---|---:|
| **Accuracy** | 87.21% |
| **Precision** | 81.95% |
| **Recall (Attack Detection Rate)** | **98.44%** |
| **F1-Score** | **0.8944** |
| **ROC-AUC** | **0.9797** |

---

## Top Predictive Features (Random Forest)

1. `sttl` (Source-to-destination TTL)
2. `ct_state_ttl` (State + TTL connection count)
3. `dload` (Destination bits per second)
4. `packet_ratio` *(engineered)*
5. `byte_ratio` *(engineered)*
6. `load_ratio` *(engineered)*
7. `total_bytes` *(engineered)*

---

## Tech Stack

`Python` · `Pandas` · `NumPy` · `Scikit-Learn` · `XGBoost` · `Matplotlib` · `Seaborn`

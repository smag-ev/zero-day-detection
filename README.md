# Benign-only Zero-Day Attack Detection

Detecting unseen network attacks without ever training on attack traffic. A dense autoencoder is trained on **benign flows only**, and its reconstruction error is fused with a One-Class SVM score on the autoencoder's 16-dimensional latent space. The alert threshold is the 95th percentile of benign validation scores, so no attack label is used for training, validation or thresholding.

The pipeline is evaluated with leave-one-attack-family-out testing on **CIC-IDS2017**, **CSE-CIC-IDS2018** and **CICIoT2023**, over five random seeds, and with cross-dataset transfer from CIC-IDS2017.

![Project poster](docs/images/poster_preview.png)

## Key results

Mean over 5 seeds and held-out attack families, at about 5% in-domain false-positive rate.

| Dataset | Hybrid ROC-AUC | Hybrid F1 | Plain autoencoder F1 |
|---|---|---|---|
| CIC-IDS2017 | 0.972 | 0.912 | 0.949 |
| CSE-CIC-IDS2018 | 0.959 | 0.813 | 0.866 |
| CICIoT2023 | 0.881 | 0.644 | 0.641 |

- The hybrid is significantly better than four simplified baselines (OC-SVM, Isolation Forest, K-means, CNN + OC-SVM) but **not significantly different from a plain autoencoder** (Wilcoxon p = 0.404). The ablation shows the One-Class SVM does not improve the detector.
- **Cross-dataset transfer fails.** Trained on CIC-IDS2017, the false-positive rate rises from the 5% target to 0.441 on CSE-CIC-IDS2018 and 0.958 on CICIoT2023, so the threshold must be recalibrated on benign traffic of the target network.
- The main contribution is a leakage-free, reproducible evaluation protocol and evidence about the limits of lightweight benign-only detection, not a claim of a universally better model.

Full tables, ablations, SHAP explanations and error analysis are in [`docs/results_and_analysis.pdf`](docs/results_and_analysis.pdf) and the executed notebook.

## Project structure

```
.
├── notebooks/
│   └── zero_day_anomaly_detection.ipynb    # full pipeline, executed outputs included
├── docs/
│   ├── paper.pdf                           # full write-up
│   ├── literature_review_and_methodology.pdf
│   ├── results_and_analysis.pdf            # comparison, ablation, results analysis
│   ├── poster.pdf
│   ├── references.md                       # reviewed papers
│   └── images/
├── data/                                   # place datasets here (see data/README.md)
├── results/                                # CSV outputs are written here
├── requirements.txt
└── LICENSE
```

## Setup

```bash
git clone <https://github.com/smag-ev/zero-day-detection>
cd <zero-day-detection>
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Download the three datasets and place them under `data/datasets/` as described in [`data/README.md`](data/README.md).

## Running

Start Jupyter from the `notebooks/` folder so the relative paths resolve, then run all cells:

```bash
cd notebooks
jupyter notebook
```

The first run reads the raw files, caps them (40,000 benign flows and 5,000 flows per attack family) and caches the result in `data/cache/`. Later runs load the cache. `results.csv` and `ablation.csv` are written to `results/`.

## Method

1. **Data:** flows are mapped to five attack families (DoS/DDoS, Port Scan, Brute Force, Web Attack, Botnet) plus Benign. IP addresses, ports, flow IDs and timestamps are removed.
2. **Preprocessing (fit on benign training flows only):** constant-feature removal, signed log transform, Min-Max scaling, correlation filter (above 0.95), and the top 40 features by mutual information.
3. **Model:** dense autoencoder 64-32-16-32-64 with a 16-D latent space. Anomaly score is the average of the robustly standardised reconstruction error and the latent One-Class SVM score.
4. **Baselines:** plain autoencoder, One-Class SVM, Isolation Forest, K-means and CNN + One-Class SVM.
5. **Protocol:** benign flows split 60/20/20, one attack family hidden per run, threshold at the 95th percentile of benign validation scores.
6. **Analysis:** precision, recall, F1, ROC-AUC, PR-AUC, TPR at 5% FPR, training time, per-flow latency, Wilcoxon tests, ablations (components, feature selection, latent size, threshold percentile), confusion matrices and Kernel SHAP explanations.

## Authors

- Muhammad Aun
- Maaz Sher

Both authors contributed equally. Department of Artificial Intelligence, National University of Computer and Emerging Sciences, Islamabad, Pakistan.

## License

MIT, see [`LICENSE`](LICENSE). The datasets are subject to their own licenses.

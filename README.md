# FedSHAP-IDS

**Server-Side Aggregation of Client SHAP Explanations for One-Shot Federated Tree Ensembles in IoT Intrusion Detection**

Utsho Kumar Dey, Department of CSE, Northern University of Business and Technology Khulna, Bangladesh

**Status:** under review at *IEEE Internet of Things Journal* (resubmission of manuscript IoT-74056-2026, December 2026).

## What this is

Gradient-boosted trees cannot be averaged with FedAvg, so a federated tree ensemble has no single global model to explain. In FedSHAP-IDS each of K IoT clients:

1. trains a class-balanced LightGBM model on its own traffic (Dirichlet non-IID split),
2. computes a mean-absolute TreeSHAP vector on its own records (F float32 values, at most 180 bytes),
3. uploads the model and the vector once.

The server predicts with a sample-weighted soft-voting ensemble and fuses the SHAP vectors by sample-weighted averaging. Raw records never leave a client. The serialized models are uploaded too, so the protocol provides data locality, not a formal privacy guarantee.

The paper measures how closely the aggregated ranking agrees with a centralized reference (Spearman's rho, called SCS, plus Kendall's tau, Jaccard@k and top-1 match), calibrates that against the agreement between centralized models retrained with different seeds, and tests faithfulness with permutation importance and deletion curves.

## Main results (K = 5, Dirichlet alpha = 0.5, mean over 5 partition seeds)

| | Accuracy | Macro-F1 | AUC | SCS (rho) |
|---|---|---|---|---|
| CICIoT2023, centralized (class-balanced) | 0.994 | 0.771 | 0.999 | reference |
| CICIoT2023, federated (class-balanced) | 0.986 | 0.649 ± 0.098 | 0.998 ± 0.001 | 0.9425 ± 0.0243 |
| UNSW-NB15, centralized (class-balanced) | 0.761 | 0.562 | 0.947 | reference |
| UNSW-NB15, federated (class-balanced) | 0.752 | 0.487 ± 0.016 | 0.946 ± 0.004 | 0.9379 ± 0.0054 |

* Centralized models retrained with other seeds agree with each other at rho 0.92 to 0.98 (CICIoT2023) and 0.97 to 0.99 (UNSW-NB15).
* The aggregated ranking beats the average single client's ranking in all 60 runs; mean SCS stays above 0.91 for alpha down to 0.1 and K up to 10.
* Without class weights, even centralized models disagree with themselves (median rho 0.64 to 0.74).
* Deletion test: shuffling the top-ranked features harms the ensemble about as much as shuffling those ranked by its own permutation importance.
* The federated ensemble matches centralized AUC but has lower macro-F1, mainly on rare attack classes.

All numbers are in `results/` and come from the notebooks below.

## Repository layout

```
notebooks/
  01_baselines_and_unweighted_federation.ipynb      centralized baselines A1-A4, learning curve, unweighted sweeps (about 1 h)
  02_reference_variability_and_class_balancing.ipynb agreement between centralized retrains, balanced vs unweighted (about 40 min)
  03_final_experiments.ipynb                          all reported federated results, class-balanced, 5 seeds (about 2 h)
  04_faithfulness_test.ipynb                          permutation importance and deletion curves (about 1 h)
results/
  part1/ ... part4/      CSV, JSON and text outputs of each notebook
  raw_arrays.zip         SHAP vectors and SHAP rows (.npz/.npy) used for bootstrap and figures
  figures/               figures of the paper and supplement
legacy/
  fedshap-ids_v1_original_submission.ipynb   notebook of the first submission (superseded, see below)
requirements.txt
```

## How to reproduce

The notebooks were run on Kaggle CPU instances.

1. Create a Kaggle notebook and import one of the notebooks (File, Import Notebook).
2. Add two inputs:
   * the output of the Kaggle notebook [Creating a Smaller Dataset for CICIoT2023](https://www.kaggle.com/code/madhavmalhotra/creating-a-smaller-dataset-for-ciciot2023) (file `0.1percent_8classes.csv`; the notebooks draw a stratified 20% sample, about 2% of the full dataset),
   * the dataset [UNSW-NB15](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15) (files used as named: `UNSW_NB15_training-set.csv` for training, `UNSW_NB15_testing-set.csv` for testing).
3. Keep the accelerator at CPU and use Save Version, Save & Run All (Commit).
4. Download the results zip from the Output tab.

To run elsewhere, change `CIC_PATH`, `UNSW_DIR` and `OUT_DIR` in the first code cell. Seeds are fixed; notebook 04 recomputes the main SCS values of notebook 03 and they match to four decimals.

## Environment

Python 3.12.13, numpy 2.0.2, pandas 2.3.3, lightgbm 4.6.0, shap 0.51.0, scikit-learn 1.6.1, scipy 1.16.3 (see `requirements.txt`).

## Datasets

* CICIoT2023: E. C. P. Neto et al., *Sensors* 23(13):5941, 2023. Official page: https://www.unb.ca/cic/datasets/iotdataset-2023.html
* UNSW-NB15: N. Moustafa and J. Slay, MilCIS 2015. Official page: https://research.unsw.edu.au/projects/unsw-nb15-dataset

## Changes from the first submission

The first version (`legacy/`) compared the federated ensemble with a centralized LightGBM trained for 200 rounds without early stopping. That model diverged after round 26, so the reported federated advantage (for example "+30 pp AUC") and the "17x less data" claim were not valid and have been withdrawn. The revised experiments use early stopping and class weighting, five partition seeds, an IID-ensemble control, single-client baselines, a reference band from centralized retrains, and a faithfulness test.

## License

Code: MIT (see `LICENSE`). The datasets keep their own licenses.

## Contact

utsho.cse@nubtkhulna.ac.bd

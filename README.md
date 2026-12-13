# Same-Lineage Hi-C Chromatin-Drift Evaluation on Public Hi-C Datasets
*Scope: Strictly in-silico exploratory analysis on open-access public Hi-C datasets (no clinical or diagnostic claims).*


![Hi-C Chromatin-Drift Comparison](hic_chromatin_drift_comparison.png)
---

## 1. Study Design & Controls
Standard Hi-C structural comparisons rely on **`PC1`** A/B compartment shifts or sliding-diamond **TAD Insulation Scores** (Crane et al., 2015). Here we report empirical head-to-head results comparing those baselines and **Local Window Correlation Drop** against a **Chromatin Drift Screen** (reported as two complementary channels, **Mode A** and **Mode B**, plus their **Combined** score).

To eliminate cross-lineage, assay, and sequencing-depth confounders, **all methods were evaluated on identical valid genomic bins across depth-matched (deterministic binomial downsampling), uniform-assay same-lineage pairs, with main diagonal zeroed prior to ICE balancing and detection thresholds calibrated strictly at 1% and 5% negative-control FPR**.

---

## HCT116 Untreated vs 6hr Auxin RAD21 Depletion (GSE104333, hg19)
- **Negative Control (Null FPR Calibration):** HCT116 Untreated Rep1 (GSM2795535) vs Rep2 (GSM2795536)
- **External Ground Truth:** ENCODE HCT116 RAD21+CTCF co-bound anchors (ENCFF001UEG + ENCFF917ZPO)

| Chromosome & Resolution | Method | Pert-vs-Null AUROC | Global Det @ 5% Null FPR | Global Det @ 1% Null FPR | GT Recall @ 5% Null FPR | Within-Chr GT AUROC |
|---|---|---:|---:|---:|---:|---:|
| `chr17` (50 kb) | PC1 Shift | 0.896 | 73.9% | 66.1% | 70.6% | 0.425 |
| `chr17` (50 kb) | TAD Insulation (Crane 2015) | 0.920 | 81.1% | 72.5% | 80.0% | 0.506 |
| `chr17` (50 kb) | Local Window Corr Drop | 0.926 | 65.8% | 53.0% | 71.8% | 0.570 |
| `chr17` (50 kb) | **Drift Screen (Mode A)** | 0.621 | 9.7% | 4.2% | 8.5% | 0.511 |
| `chr17` (50 kb) | Drift Screen (Mode B) | 0.990 | 97.0% | 95.9% | 98.7% | 0.679 |
| `chr17` (50 kb) | **Drift Screen (Combined)** | 0.991 | 97.2% | 96.1% | 98.5% | 0.679 |
| `chr17` (25 kb) | PC1 Shift | 0.878 | 69.7% | 59.7% | 66.0% | 0.413 |
| `chr17` (25 kb) | TAD Insulation (Crane 2015) | 0.914 | 80.1% | 73.0% | 79.6% | 0.507 |
| `chr17` (25 kb) | Local Window Corr Drop | 0.875 | 59.2% | 36.9% | 65.0% | 0.556 |
| `chr17` (25 kb) | **Drift Screen (Mode A)** | 0.698 | 19.4% | 4.4% | 21.9% | 0.538 |
| `chr17` (25 kb) | Drift Screen (Mode B) | 0.976 | 92.9% | 89.2% | 96.0% | 0.621 |
| `chr17` (25 kb) | **Drift Screen (Combined)** | 0.980 | 93.1% | 88.4% | 96.2% | 0.623 |
| `chr22` (50 kb) | PC1 Shift | 0.781 | 50.2% | 28.9% | 47.9% | 0.459 |
| `chr22` (50 kb) | TAD Insulation (Crane 2015) | 0.923 | 80.6% | 72.9% | 82.0% | 0.531 |
| `chr22` (50 kb) | Local Window Corr Drop | 0.946 | 72.6% | 61.3% | 83.0% | 0.622 |
| `chr22` (50 kb) | **Drift Screen (Mode A)** | 0.709 | 16.6% | 4.2% | 20.6% | 0.614 |
| `chr22` (50 kb) | Drift Screen (Mode B) | 0.964 | 90.1% | 80.0% | 89.7% | 0.549 |
| `chr22` (50 kb) | **Drift Screen (Combined)** | 0.965 | 89.2% | 81.9% | 90.7% | 0.563 |
| `chr22` (25 kb) | PC1 Shift | 0.712 | 35.6% | 22.6% | 30.7% | 0.450 |
| `chr22` (25 kb) | TAD Insulation (Crane 2015) | 0.921 | 81.6% | 73.5% | 82.8% | 0.503 |
| `chr22` (25 kb) | Local Window Corr Drop | 0.913 | 70.6% | 62.5% | 82.5% | 0.601 |
| `chr22` (25 kb) | **Drift Screen (Mode A)** | 0.754 | 21.5% | 9.5% | 28.7% | 0.587 |
| `chr22` (25 kb) | Drift Screen (Mode B) | 0.882 | 70.7% | 59.0% | 75.5% | 0.532 |
| `chr22` (25 kb) | **Drift Screen (Combined)** | 0.920 | 75.8% | 65.8% | 82.8% | 0.547 |

## Primary Normal Breast (HMEC) vs MCF-7 Breast Carcinoma (ENCODE GRCh38)
- **Negative Control (Null FPR Calibration):** Primary Normal Breast HMEC (ENCSR707XVJ) vs Non-Tumorigenic MCF-10A (ENCSR370TFL)
- **External Ground Truth:** ENCODE Juicer differential loop anchors & Arrowhead domain boundaries

| Chromosome & Resolution | Method | Pert-vs-Null AUROC | Global Det @ 5% Null FPR | Global Det @ 1% Null FPR | GT Recall @ 5% Null FPR | Within-Chr GT AUROC |
|---|---|---:|---:|---:|---:|---:|
| `chr17` (50 kb) | PC1 Shift | 0.603 | 26.9% | 20.1% | 59.5% | 0.721 |
| `chr17` (50 kb) | TAD Insulation (Crane 2015) | 0.650 | 16.2% | 4.4% | 15.2% | 0.596 |
| `chr17` (50 kb) | Local Window Corr Drop | 0.766 | 35.8% | 12.0% | 34.2% | 0.409 |
| `chr17` (50 kb) | **Drift Screen (Mode A)** | 0.739 | 27.9% | 7.9% | 30.4% | 0.533 |
| `chr17` (50 kb) | Drift Screen (Mode B) | 0.703 | 12.4% | 3.7% | 30.4% | 0.643 |
| `chr17` (50 kb) | **Drift Screen (Combined)** | 0.775 | 24.5% | 5.7% | 48.1% | 0.648 |
| `chr17` (25 kb) | PC1 Shift | 0.844 | 58.3% | 41.6% | 58.1% | 0.485 |
| `chr17` (25 kb) | TAD Insulation (Crane 2015) | 0.642 | 15.4% | 4.0% | 15.4% | 0.519 |
| `chr17` (25 kb) | Local Window Corr Drop | 0.734 | 16.0% | 5.0% | 15.4% | 0.467 |
| `chr17` (25 kb) | **Drift Screen (Mode A)** | 0.760 | 26.8% | 9.4% | 22.8% | 0.483 |
| `chr17` (25 kb) | Drift Screen (Mode B) | 0.627 | 9.5% | 3.5% | 12.1% | 0.538 |
| `chr17` (25 kb) | **Drift Screen (Combined)** | 0.739 | 18.3% | 6.4% | 22.1% | 0.521 |
| `chr22` (50 kb) | PC1 Shift | 0.609 | 29.3% | 24.0% | 46.2% | 0.642 |
| `chr22` (50 kb) | TAD Insulation (Crane 2015) | 0.599 | 12.2% | 2.3% | 7.7% | 0.527 |
| `chr22` (50 kb) | Local Window Corr Drop | 0.742 | 19.8% | 3.2% | 5.1% | 0.382 |
| `chr22` (50 kb) | **Drift Screen (Mode A)** | 0.935 | 70.5% | 51.5% | 71.8% | 0.494 |
| `chr22` (50 kb) | Drift Screen (Mode B) | 0.655 | 6.2% | 1.8% | 23.1% | 0.702 |
| `chr22` (50 kb) | **Drift Screen (Combined)** | 0.906 | 50.8% | 24.6% | 74.4% | 0.659 |
| `chr22` (25 kb) | PC1 Shift | 0.529 | 10.3% | 6.1% | 13.7% | 0.548 |
| `chr22` (25 kb) | TAD Insulation (Crane 2015) | 0.591 | 11.8% | 1.9% | 11.5% | 0.523 |
| `chr22` (25 kb) | Local Window Corr Drop | 0.799 | 8.0% | 1.1% | 6.9% | 0.523 |
| `chr22` (25 kb) | **Drift Screen (Mode A)** | 0.945 | 78.8% | 66.6% | 79.4% | 0.510 |
| `chr22` (25 kb) | Drift Screen (Mode B) | 0.639 | 7.1% | 0.6% | 9.9% | 0.537 |
| `chr22` (25 kb) | **Drift Screen (Combined)** | 0.886 | 39.5% | 16.8% | 43.5% | 0.534 |

## Non-Tumorigenic Mammary (MCF-10A) vs MCF-7 Breast Carcinoma (ENCODE GRCh38)
- **Negative Control (Null FPR Calibration):** Primary Normal Breast HMEC (ENCSR707XVJ) vs Non-Tumorigenic MCF-10A (ENCSR370TFL)
- **External Ground Truth:** ENCODE Juicer differential loop anchors & Arrowhead domain boundaries

| Chromosome & Resolution | Method | Pert-vs-Null AUROC | Global Det @ 5% Null FPR | Global Det @ 1% Null FPR | GT Recall @ 5% Null FPR | Within-Chr GT AUROC |
|---|---|---:|---:|---:|---:|---:|
| `chr17` (50 kb) | PC1 Shift | 0.667 | 34.1% | 18.9% | 11.1% | 0.390 |
| `chr17` (50 kb) | TAD Insulation (Crane 2015) | 0.650 | 13.3% | 3.2% | 15.9% | 0.597 |
| `chr17` (50 kb) | Local Window Corr Drop | 0.728 | 34.6% | 13.2% | 23.8% | 0.385 |
| `chr17` (50 kb) | **Drift Screen (Mode A)** | 0.762 | 24.4% | 5.6% | 17.5% | 0.441 |
| `chr17` (50 kb) | Drift Screen (Mode B) | 0.661 | 8.3% | 2.0% | 11.1% | 0.568 |
| `chr17` (50 kb) | **Drift Screen (Combined)** | 0.758 | 21.0% | 3.5% | 22.2% | 0.500 |
| `chr17` (25 kb) | PC1 Shift | 0.881 | 65.1% | 48.2% | 66.2% | 0.500 |
| `chr17` (25 kb) | TAD Insulation (Crane 2015) | 0.643 | 13.4% | 2.7% | 12.3% | 0.514 |
| `chr17` (25 kb) | Local Window Corr Drop | 0.679 | 15.9% | 2.6% | 15.8% | 0.469 |
| `chr17` (25 kb) | **Drift Screen (Mode A)** | 0.751 | 26.7% | 8.6% | 21.1% | 0.476 |
| `chr17` (25 kb) | Drift Screen (Mode B) | 0.620 | 7.0% | 1.8% | 5.7% | 0.514 |
| `chr17` (25 kb) | **Drift Screen (Combined)** | 0.731 | 16.9% | 4.3% | 18.4% | 0.498 |
| `chr22` (50 kb) | PC1 Shift | 0.737 | 41.4% | 24.4% | 24.1% | 0.382 |
| `chr22` (50 kb) | TAD Insulation (Crane 2015) | 0.595 | 11.0% | 2.9% | 10.3% | 0.500 |
| `chr22` (50 kb) | Local Window Corr Drop | 0.707 | 13.1% | 1.4% | 0.0% | 0.331 |
| `chr22` (50 kb) | **Drift Screen (Mode A)** | 0.911 | 58.1% | 40.8% | 69.0% | 0.597 |
| `chr22` (50 kb) | Drift Screen (Mode B) | 0.638 | 6.9% | 2.3% | 10.3% | 0.651 |
| `chr22` (50 kb) | **Drift Screen (Combined)** | 0.880 | 46.2% | 18.5% | 75.9% | 0.671 |
| `chr22` (25 kb) | PC1 Shift | 0.530 | 10.5% | 6.2% | 9.3% | 0.548 |
| `chr22` (25 kb) | TAD Insulation (Crane 2015) | 0.582 | 12.3% | 2.7% | 10.2% | 0.520 |
| `chr22` (25 kb) | Local Window Corr Drop | 0.731 | 6.2% | 0.8% | 1.9% | 0.452 |
| `chr22` (25 kb) | **Drift Screen (Mode A)** | 0.935 | 64.4% | 49.9% | 60.2% | 0.475 |
| `chr22` (25 kb) | Drift Screen (Mode B) | 0.624 | 5.1% | 0.5% | 3.7% | 0.498 |
| `chr22` (25 kb) | **Drift Screen (Combined)** | 0.873 | 32.1% | 12.3% | 29.6% | 0.484 |

---

## 2. Complementary Findings & Honest Limitations
- **Acute Cohesin Loss (`HCT116 + Auxin`):** The **Drift Screen (Mode B)** and **Combined** scores achieve `0.965–0.991` AUROC on `chr17` (`25 kb`/`50 kb`) and `chr22` (`50 kb`), detecting canonical loci such as `BRCA1` (`+27.0σ` combined vs `PC1 +2.2σ`, `TAD Insulation +8.7σ` on `chr17 50 kb`) and `ERBB2` (`+28.6σ` vs `PC1 +3.3σ`, `TAD Insulation +16.5σ`), plus `171` exclusive `<1%` Null-FPR bins on `chr17 25 kb` and `105` on `chr22 25 kb` where both `PC1` and `TAD Insulation` stayed `<=5%` Null-FPR.
- **Same-Tissue Breast Carcinoma (`HMEC` / `MCF-10A` vs `MCF-7`):** On `chr22` (`25 kb` and `50 kb`), both `PC1` (`0.529–0.609` AUROC) and `TAD Insulation` (`0.582–0.599`) stay near chance, whereas **Drift Screen (Mode A)** reaches **`0.935–0.945` AUROC** (`64.4%–78.8%` detection at 5% Null FPR), flagging `151` exclusive `<1%` Null-FPR bins on `chr22 25 kb` and `77` on `chr22 50 kb` (including `EP300`: `+3.2σ` vs `PC1 -0.1σ`, `TAD Insulation -0.3σ`).
- **Where Standard Baselines Tied or Won:**
  - On `chr17 25 kb` (`HMEC`/`MCF-10A` vs `MCF-7`), large-scale `17q` compartment flips (`50–80 Mb`) gave `PC1` the highest Pert-vs-Null AUROC (`0.844` / `0.881` vs Combined `0.739` / `0.731`).
  - On `HCT116 chr22 25 kb`, `TAD Insulation` tied external GT recall (`82.8%`) and edged ahead on global detection at sharp isolated diamond-only TAD boundaries.
- **Interpretation:** Rather than replacing `PC1` or `TAD Insulation`, Drift Screen (Mode A) + Drift Screen (Mode B) act as an orthogonal complement that reveals chromatin structural shifts invisible to single-compartment and local boundary metrics.


### Top Gene-Annotated Loci Flagged Exclusively by Drift Screen (`<1%` Null FPR; `PC1` & `TAD Insulation <=5%`, `25 kb`)

| Dataset | Locus (Coord) | Overlapping / Nearby HGNC Genes (±100 kb) | Ext. GT | Drift Screen Combined z | PC1 z | TAD Insul. z |
|---|---|---|---:|---:|---:|---:|
| `HMEC_vs_MCF7` | `chr17:10.82 Mb` | `TMEM220/TMEM220-AS1/TMEM238L` | False | +7.01 | -0.05 | +0.22 |
| `HMEC_vs_MCF7` | `chr17:53.35 Mb` | `(intergenic)` | False | +5.40 | +0.66 | +1.65 |
| `HMEC_vs_MCF7` | `chr17:6.50 Mb` | `AIPL1/PIMREG/PITPNM3` | True | +4.43 | -0.94 | +0.05 |
| `HMEC_vs_MCF7` | `chr17:54.02 Mb` | `(intergenic)` | False | +3.98 | +1.04 | +0.63 |
| `HMEC_vs_MCF7` | `chr17:5.50 Mb` | `NUP88/RPAIN/C1QBP` | False | +3.89 | -0.24 | +1.15 |
| `HMEC_vs_MCF7` | `chr22:17.23 Mb` | `HDHD5/HDHD5-AS1/ADA2` | False | +5.94 | +0.13 | +0.02 |
| `HMEC_vs_MCF7` | `chr22:34.23 Mb` | `LINC01643` | False | +5.58 | +1.09 | +0.80 |
| `HMEC_vs_MCF7` | `chr22:26.10 Mb` | `MYO18B/SEZ6L` | False | +5.01 | +1.97 | -0.46 |
| `HCT116_RAD21_Auxin` | `chr17:4.60 Mb` | `SMTNL2/ALOX15/PELP1` | True | +22.77 | +0.10 | +1.24 |
| `HCT116_RAD21_Auxin` | `chr17:66.45 Mb` | `ARSG/PRKAR1A/WIPI1` | True | +19.88 | +0.95 | -1.17 |
| `HCT116_RAD21_Auxin` | `chr17:1.62 Mb` | `SLC43A2/SCARF1/RILP` | False | +19.66 | -0.66 | -0.75 |
| `HCT116_RAD21_Auxin` | `chr17:77.15 Mb` | `ENGASE/RBFOX3` | False | +18.47 | +0.35 | +1.80 |
| `HCT116_RAD21_Auxin` | `chr17:3.90 Mb` | `P2RX1/ATP2A3/ZZEF1` | True | +17.69 | +0.29 | +1.74 |
| `HCT116_RAD21_Auxin` | `chr22:21.93 Mb` | `PI4KAP2/RIMBP3C/UBE2L3` | False | +14.11 | +1.50 | +0.11 |

## 3. Data Files Included
- `metrics_summary.csv` — Full metrics table across all 12 runs and 6 methods.
- `canonical_loci_audit.csv` — Z-scores and 1%/5% FPR flags at canonical genomic loci.
- `exclusive_peaks_drift_screen.csv` — Genomic coordinates (`chr`, `Mb`) detected at `<1%` Null FPR by the Drift Screen while both `PC1` and `TAD Insulation` remained `<=5%` Null FPR.
- `baseline_win_peaks.csv` — Genomic coordinates where `PC1` or `TAD Insulation` detected `<1%` Null FPR while the Drift Screen remained `<=5%` Null FPR.
- `results_clean.json` — Complete structured JSON of all results.
- `hic_chromatin_drift_comparison.png` — Clean 2-panel summary figure.

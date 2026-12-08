# Clinician Perceptions of Clinical AI Tools: Code Co-occurrence Network Analysis

Analysis code for the network results in:

> Miller RK, et al. *Provider Perceptions of Clinical AI Tools*. Manuscript under review.

We interviewed 14 practicing clinicians about the AI tools they use, mainly ambient documentation scribes and large language model evidence retrieval tools. We coded the transcripts using the four principles of biomedical ethics (autonomy, beneficence, justice, non-maleficence) plus trust. This repository contains the code co-occurrence network analysis. It asks which ethical concerns clinicians raised together, and whether those concerns cluster by principle.

## What the analysis does

Each coded utterance is one unit. Two codes are linked when both were applied to the same utterance. The notebook produces three measures:

1. **Above-chance pairs.** For each pair of codes, the observed co-occurrence is compared with the count expected if the codes were applied independently (lift = observed ÷ expected). Significance comes from a one-sided Fisher's exact test, with Benjamini–Hochberg false discovery rate correction (q < 0.05).
2. **Cross-principle share.** For each code, this is the share of its co-occurrences that involve codes from a different principle. It is a simplified participation coefficient.
3. **Groups of codes.** Codes are grouped with Louvain community detection (200 runs, links weighted by lift). The resulting groups are compared with a grouping by principle using modularity.

Links between a parent code and its own subcode are removed. Pairs seen in only one utterance are set aside.

## Files

| File | Contents |
|---|---|
| `code_cooccurrence_network.ipynb` | The full analysis |
| `requirements.txt` | Python package versions |

Running the notebook writes these files to `outputs/`:

| Output | Manuscript item |
|---|---|
| `table3_code_measures.csv` | Table 3 |
| `figure1A_network_principle_and_group.png` | Figure 1A |
| `figure1B_network_group.png` | Figure 1B |
| `figure2_above_chance_pairs.png` | Figure 2 |
| `tableS1_node_metrics.csv` | Supplementary Table S1 |
| `tableS2_code_pairs.csv` | Supplementary Table S2 |
| `figureS1_louvain_coassignment.png` | Supplementary Figure S1 |

## Data

The coded interview data are **not included**, to protect participant confidentiality. The study was determined exempt by the Vanderbilt University Medical Center Institutional Review Board (protocol #251726).

The notebook expects one Excel file per interview in a `data/` folder, named `Utterances_Interview1.xlsx` through `Utterances_Interview14.xlsx`. Each row is one utterance. The first two columns are dropped. The column of reconciled codes holds comma-separated code numbers (e.g. `12, 15`) and is detected automatically. The codebook (code numbers, labels and principles) is defined in the notebook.

## How to run

1. Install Python 3.13 and the packages: `pip install -r requirements.txt`
2. Put the data files in a folder called `data/` next to the notebook.
3. Open the notebook in Jupyter and run all cells.

## Software

Python 3.13.7, pandas 2.3.3, NumPy 2.3.4, NetworkX 3.5, SciPy 1.16.3, matplotlib 3.10.7.

## Contact

Rachael Knight Miller, Department of Biomedical Informatics, Vanderbilt University Medical Center.

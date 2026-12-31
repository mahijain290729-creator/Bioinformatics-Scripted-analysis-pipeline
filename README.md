# Bioinformatics-Scripted-analysis-pipeline
# Globin Comparison Pipeline

A one-command pipeline that downloads globin proteins from NCBI, compares each with human beta globin and ranks them by identity.

## Question
Which of these globins is most similar to human beta globin?

## Sequences
| Accession | Protein |
|---|---|
| NP_000509.1 | Human beta globin (query) |
| P02024.2 | Gorilla beta globin |
| NP_000510.1 | Human delta globin |
| NP_000550.2 | Human gamma-1 globin |
| NP_000508.1 | Human alpha globin |

## Pipeline steps
| Step | What it does | File in `results/` |
|---|---|---|
| 1 | Downloads the sequences | `01_sequences.fasta` |
| 2 | Measures sequence lengths | `02_lengths.csv` |
| 3 | Aligns each sequence with the query | `03_identity.csv` |
| 4 | Writes a ranked report | `04_report.txt` |

## Parameters
Set at the top of `Scripted analysis pipeline.ipynb`: query, accessions, output folder and alignment scores (match 1, mismatch 0, gap -1).

## Decisions
- Global (Needleman-Wunsch) alignment, because the proteins are similar in length.
- Accession version numbers pin the input records.
- Intermediate files are kept so each step can be checked.

## Results
- Identity to query NP_000509.1
- NP_000509.1: 100.0%
- P02024.2: 99.32%
- NP_000510.1: 93.2%
- NP_000550.2: 72.79%
- NP_000508.1: 43.62%


## Interpretation
- Closest match other than the query:P02024.2
- Least similar:NP_000508.1        

## Limitations
- Only five proteins are compared.
- Simple scoring means values may differ from BLAST.
- Sequence similarity alone does not prove function.

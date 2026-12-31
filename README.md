# Bioinformatics-Scripted-analysis-pipeline
Globin Comparison Pipeline

Downloads five globin proteins from NCBI and compares each with human beta globin.

Needs Python and an internet connection. No extra packages.

Steps and files kept in results/

Download sequences: 01_sequences.fasta

Measure lengths: 02_lengths.csv

Global alignment against the query: 03_identity.csv

Report: 04_report.txt

Decisions

Accessions include version numbers, so the same records are requested each time.

All settings are at the top of pipeline.py.

Alignment uses simple scores (match 1, mismatch 0, gap -1), so values may differ slightly from BLAST.

# RNA-seq analysis with Nextflow

**Paired-end RNA-seq · Nextflow · STAR · DESeq2**

[![Source checks](https://github.com/Daniello333/POWB/actions/workflows/static-checks.yml/badge.svg)](https://github.com/Daniello333/POWB/actions/workflows/static-checks.yml)

The automated workflow checks shell/Python syntax and required entry-point files. It does not run Nextflow or validate the biological analysis.

This repository is a fork of [NatRadzik/POWB](https://github.com/NatRadzik/POWB).

## My contribution

- Updated code comments in `bin/make_heatmap.py` to clarify featureCounts parsing, gene selection and visualization ([upstream commit](https://github.com/NatRadzik/POWB/commit/62b2fe6a308d46ef0f7f11ad69a5e866ce89c2a1)).
- Added documentation for the fork and lightweight GitHub Actions checks for shell/Python syntax and required pipeline files.

The underlying RNA-seq workflow is collaborative upstream code. I do not claim authorship of the entire pipeline or a verified end-to-end run.


An educational workflow connecting read preprocessing, mapping, quantification and downstream differential-expression analysis. The pipeline is implemented in [`rnaseq.nf`](rnaseq.nf), with Conda environments and separate R/Python analysis scripts.

## Pipeline

~~~text
Paired-end FASTQ
  → Trim Galore
  → FastQC / MultiQC
  → STAR alignment
  → featureCounts
  → DESeq2 differential expression
  → plots and functional enrichment
~~~

## Repository structure

| Path | Description |
| --- | --- |
| [`rnaseq.nf`](rnaseq.nf) | Nextflow processes and channel flow |
| [`nextflow.config`](nextflow.config) | Pipeline configuration and paths |
| [`envs/`](envs/) | Conda environments for pipeline stages |
| [`bin/`](bin/) | Differential-expression, plotting and enrichment scripts |
| [`metadata/`](metadata/) | Sample metadata |
| [`get_data.sh`](get_data.sh) | Download and staging script for the educational dataset |

## Running

The workflow expects Nextflow, Java, Conda and a Linux-compatible execution environment, together with suitable FASTQ reads and reference genome files. Check paths in `nextflow.config` and the input metadata before launching.

~~~bash
nextflow run rnaseq.nf -with-conda
~~~

The command is the intended entry point; this repository does not include an end-to-end execution report. In particular, verify input-channel mapping, installed tools and the enrichment-stage outputs for your environment. The helper script `get_data.sh` downloads data and removes its temporary extraction directory.

## Scope

This project demonstrates workflow orchestration and the integration of common RNA-seq tools. Interpretation of differential expression depends on experimental design, biological replicates and appropriate quality control.

**Fork maintained by:** Daniel Drabik · **Original project:** [NatRadzik/POWB](https://github.com/NatRadzik/POWB)

# RNA-seq processing and differential expression — Nextflow workflow

**Educational bioinformatics workflow | Nextflow + Conda**

A coursework-oriented RNA-seq pipeline demonstrating how multiple command-line bioinformatics tools can be coordinated in a workflow, from raw paired-end reads to downstream differential-expression and enrichment analyses.

> **Status:** Research/educational code. The repository demonstrates pipeline design; it has **not** been packaged or verified here as a production-ready, fully reproducible workflow. Review configuration, environment files and input compatibility before running.

## Workflow overview

```text
Paired-end FASTQ
    |
    v
Trim Galore (adapter / quality trimming)
    |                  Raw + trimmed reads
    |                        |
    +--------------------> FastQC / MultiQC
    |
    v
STAR (reference genome indexing and read alignment)
    |
    v
featureCounts (gene-level counts)
    |                     |
    |                     +--> Heatmap visualization
    v
DESeq2 (differential expression)
    |
    v
Functional enrichment
```

### Tools represented

- **Nextflow:** process coordination and channel-based workflow
- **Trim Galore:** read preprocessing
- **FastQC / MultiQC:** sequencing quality reports
- **STAR:** genome index and read alignment
- **featureCounts:** gene-level read quantification
- **DESeq2:** differential-expression modeling
- **R / Python:** downstream plots and enrichment

## Repository structure

| Path | Role |
| --- | --- |
| [`rnaseq.nf`](rnaseq.nf) | Workflow and processing stages |
| [`nextflow.config`](nextflow.config) | Input paths and run parameters |
| [`envs/`](envs/) | Conda environment specifications |
| [`bin/`](bin/) | Helper scripts for analysis and plotting |
| [`metadata/`](metadata/) | Sample metadata |
| [`get_data.sh`](get_data.sh) | Script to fetch and stage an external educational dataset |

## Running (environment-dependent)

Requirements: Nextflow, Java, a working Conda installation, and a Linux-compatible environment for the command-line tools.

1. Inspect `get_data.sh` before use: it downloads and rearranges an external dataset and deletes its temporary extraction directory.
2. Prepare reads, reference FASTA/GTF, sample metadata, and Conda environments.
3. Review the path patterns and parameters in [`nextflow.config`](nextflow.config).
4. From the repository root, the intended launch command is:

```bash
nextflow run rnaseq.nf -with-conda
```

**Important:** This command describes the intended entry point, **not a verified successful end-to-end run**. The source may require fixes to directory creation, file/channel handling, tool versions or sample paths for your machine. Sample inputs are not guaranteed to be bundled.

## Scope and limitations

- Intended for demonstrating workflow structure, not direct clinical/diagnostic interpretation.
- Differential-expression results require appropriate experimental design, replicates, sample metadata and quality control.
- Functional enrichment in the current workflow uses an error-tolerant stage and should be checked separately for completion.
- No benchmark, performance claim, or biological conclusion is implied by the presence of the pipeline code.

## Skills demonstrated

Workflow automation · reproducible environments · NGS processing · RNA-seq · computational biology · data visualization

**Author:** Daniel Drabik

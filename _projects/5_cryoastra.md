---
layout: page
title: CryoASTRA
description: Atomic structure modeling from cryo-EM maps with sparse voxel representations (ICLR 2027)
img: 
importance: 2
category: research
---

## CryoASTRA (July 2026 – Sept 2026)

**Role**: Evaluation & Benchmarking, co-first author

Atomic structure modeling of proteins, nucleic acids, and ligands from high-resolution cryo-EM maps with sparse voxel representations. I took part in the pipeline discussions and carried out all of the benchmarking.

### Key Contributions

- Built a Python/SLURM benchmarking pipeline for CryoASTRA and seven baselines across 103 test cases, with resumable execution, validated result caching, and input/code provenance tracking
- Standardized prediction-to-reference matching and coverage-aware metrics for incomplete outputs; implemented matched-target comparisons and bootstrap confidence intervals to quantify performance differences
- Evaluated five generated samples per input; benchmark results showed a mean TM-score of 0.972 and 92.5% atom-placement accuracy within 3 Å across 101 protein-containing targets, with a statistically significant TM-score gain of 0.117 over CryoAtom2

### Publication

- Li, S.\*, Ling, K.\* et al. "Atomic Structure Modeling with Sparse Voxel Representations in Cryo-EM." ICLR, 2027 (\*co-first authors)

### Technologies

- Python, SLURM
- Structure-comparison metrics (TM-score, RMSD), bootstrap confidence intervals

*Conducted at [Kihara Lab](https://kiharalab.org/), Purdue University*

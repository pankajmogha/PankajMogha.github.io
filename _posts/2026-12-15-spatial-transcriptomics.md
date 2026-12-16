---
layout: post
title: Single-cell and spatial transcriptomics
date: 2026-12-15 12:00:00
description: An introduction to single-cell and spatial transcriptomics, from the first single-cell experiment to transcriptome-scale tissue atlases.
categories: [spatial-transcriptomics]
tags: [spatial-transcriptomics]
---

Single-cell transcriptomics asks what each cell is; spatial transcriptomics asks where it is. The first dissociates a tissue into its constituent cells and profiles their transcripts, destroying position in the process; the second profiles transcripts while preserving the tissue architecture. The field's current excitement comes from integrating the two, because cell identity without location is incomplete, and location without identity is just a picture.

## What the two halves contribute

- **Single-cell profiling.** droplet-based methods (Drop-seq and its descendants) profile tens of thousands of cells per experiment, resolving cell types, states, and rare populations that bulk measurements average away. The computational frameworks built for this data (Seurat and its successors) define how cell states are discovered and annotated.
- **Spatial profiling.** sequencing-based methods (the spatial transcriptomics of Ståhl et al., now a commercial platform) and imaging-based methods (seqFISH, MERFISH) recover position: which transcripts sit in which layer, niche, or tumor region. Imaging methods trade throughput for subcellular resolution; sequencing methods trade resolution for whole-transcriptome coverage.
- **Integration.** the interesting biology lives between the two: deconvolving spatial spots into cell types, mapping dissociated profiles back onto tissue coordinates, and reconstructing trajectories across time and space. These integration problems are where the field is moving.

## Why it matters for my work

My current research at UC Santa Barbara, in Siddharth Dey's laboratory, studies RNA structure and RNA modifications during development, alongside single-cell and spatial omics. Development is the field's hardest problem and its best test case: a embryo becomes an animal by letting cells acquire position-dependent fates, and the tools above are how that acquisition is now measured. The connection to my mechanobiology background is direct: the mechanical microenvironment (stiffness, flow, confinement) is one of the inputs cells integrate before committing, and single-cell spatial data is how we read the outcome of that integration at transcriptome scale.

The reading lists below collect the papers that built the field, and the ones currently moving it.
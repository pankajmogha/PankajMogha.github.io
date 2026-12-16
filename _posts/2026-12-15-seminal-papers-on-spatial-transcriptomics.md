---
layout: post
title: Seminal papers on single-cell and spatial transcriptomics
date: 2026-12-15 12:30:00
description: The foundational papers of single-cell and spatial transcriptomics, from the first single-cell transcriptome to tissue-scale atlases.
categories: [spatial-transcriptomics]
tags: [spatial-transcriptomics]
---

Single-cell and spatial transcriptomics became a field when a small number of papers made single-cell measurement routine, then made position recoverable. These are the papers that built that framework, in roughly the order they changed the field. Each entry links to the DOI so you can read the original.

1. **Tang F, Barbacioru C, Wang Y, Nordman E, Lee C, et al.** mRNA-Seq whole-transcriptome analysis of a single cell. *Nature Methods* 6(5):377-382 (2009). [doi:10.1038/nmeth.1315](https://doi.org/10.1038/nmeth.1315)

   The first whole-transcriptome sequence of a single cell: from one mouse blastomere, the authors detected 5,270 genes and identified 1,753 previously unknown splice junctions. It established that single-cell transcriptomics was feasible at genome scale and launched the field, including the question of how much of the "single-cell" signal is real biology versus amplification noise.

2. **Lubeck E, Coskun AF, Zhiyentayev T, Ahmad M, Cai L.** Single-cell in situ RNA profiling by sequential hybridization. *Nature Methods* 11(4):360-361 (2014). [doi:10.1038/nmeth.2892](https://doi.org/10.1038/nmeth.2892)

   seqFISH assigns each mRNA a barcode through sequential rounds of hybridization with a limited fluorophore set, so multiplexing capacity scales exponentially with the number of rounds. It established in situ imaging as a scalable, position-preserving alternative to sequencing-based profiling, and made it possible to read hundreds of transcripts per cell with spatial resolution.

3. **Macosko EZ, Basu A, Satija R, Nemesh J, Shekhar K, et al.** Highly parallel genome-wide expression profiling of individual cells using nanoliter droplets. *Cell* 161(5):1202-1214 (2015). [doi:10.1016/j.cell.2015.05.002](https://doi.org/10.1016/j.cell.2015.05.002)

   Drop-seq encapsulates cells in nanoliter droplets with barcoded beads, profiling thousands of cells per experiment at low cost. Applied to 44,808 mouse retinal cells it identified 39 transcriptionally distinct populations, creating the first molecular atlas of a complex mammalian tissue at single-cell resolution. It made single-cell transcriptomics routine rather than exceptional.

4. **Chen KH, Boettiger AN, Moffitt JR, Wang S, Zhuang X.** RNA imaging. Spatially resolved, highly multiplexed RNA profiling in single cells. *Science* 348(6233):aaa6090 (2015). [doi:10.1126/science.aaa6090](https://doi.org/10.1126/science.aaa6090)

   MERFISH imports error-robust encoding schemes from digital electronics (Hamming-code-based barcodes) into multiplexed FISH, imaging 100 to 1,000 RNA species per cell with error detection and correction. It established imaging-based spatial profiling as a quantitative method and enabled transcriptome-scale correlation analysis of gene regulation within single cells.

5. **Satija R, Farrell JA, Gennert D, Schier AF, Regev A.** Spatial reconstruction of single-cell gene expression data. *Nature Biotechnology* 33(5):495-502 (2015). [doi:10.1038/nbt.3192](https://doi.org/10.1038/nbt.3192)

   Seurat introduced the computational framework (normalization, clustering, integration, label transfer) that became the standard for single-cell analysis. Applied to 851 dissociated zebrafish embryos it inferred cellular localization by integrating scRNA-seq with in situ patterns, the conceptual ancestor of every single-cell-to-spatial mapping tool that followed.

6. **Ståhl PL, Salmén F, Vickovic S, Lundmark A, Fernández Navarro J, et al.** Visualization and analysis of gene expression in tissue sections by spatial transcriptomics. *Science* 353(6294):78-82 (2016). [doi:10.1126/science.aaf2403](https://doi.org/10.1126/science.aaf2403)

   The paper that named and founded spatial transcriptomics: tissue sections are positioned on arrays of barcoded reverse-transcription primers, so the transcriptome is sequenced with two-dimensional positional information intact. It demonstrated high-quality data from mouse brain and human breast cancer, and launched the field that is now a commercial platform.

7. **Eng CHL, Lawson M, Zhu Q, Dries R, Koulena N, et al.** Transcriptome-scale super-resolved imaging in tissues by RNA seqFISH+. *Nature* 568(7751):235-239 (2019). [doi:10.1038/s41586-019-1049-y](https://doi.org/10.1038/s41586-019-1049-y)

   seqFISH+ images 10,000 genes per cell at sub-diffraction resolution on a standard confocal microscope, revealing unbiased cell classes, their spatial organization, subcellular mRNA localization, and ligand-receptor pairs between neighboring cells. It showed that transcriptome-scale spatial atlases are achievable by imaging, not only by sequencing.

8. **Moffitt JR, Lundberg E, Heyn H.** The emerging landscape of spatial profiling technologies. *Nature Reviews Genetics* 23(11):741-759 (2022). [doi:10.1038/s41576-022-00515-3](https://doi.org/10.1038/s41576-022-00515-3)

   The standard reference for choosing a platform: it compares sequencing-based, imaging-based, and other spatial profiling methods across resolution, throughput, and cost, and maps the analysis pipelines each enables. It is the fastest way to understand the field's assumptions and trade-offs before committing to an experiment.
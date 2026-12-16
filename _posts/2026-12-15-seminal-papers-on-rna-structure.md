---
layout: post
title: Seminal papers on RNA structure
date: 2026-12-15 12:30:00
description: The foundational papers of RNA structural biology, from the first nucleic acid sequence to single-molecule structure determination.
categories: [rna-structure]
tags: [rna-structure]
---

RNA structure became a quantitative field when a small number of papers established that sequence determines fold, that fold determines function, and that the fold can be measured. These are the papers that built that framework, in roughly the order they changed the field. Each entry links to the DOI so you can read the original.

1. **Holley RW, Apgar J, Everett GA, Madison JT, Marquisee M, et al.** Structure of a ribonucleic acid. *Science* 147(3664):1462-1465 (1965). [doi:10.1126/science.147.3664.1462](https://doi.org/10.1126/science.147.3664.1462)

   The first nucleic acid ever sequenced: the complete sequence of a yeast alanine transfer RNA. Determining it required developing the two-dimensional gel fingerprinting method that would soon solve the genetic code, and it established that RNA has a defined, reproducible structure rather than being a flexible copying intermediate.

2. **Zuker M, Stiegler P.** Optimal computer folding of large RNA sequences using thermodynamics and auxiliary information. *Nucleic Acids Research* 9(1):133-148 (1981). [doi:10.1093/nar/9.1.133](https://doi.org/10.1093/nar/9.1.133)

   The dynamic programming algorithm behind mfold turned RNA folding into a computational problem. It finds the minimum free energy secondary structure of a sequence using published stacking energies, and it was the first method able to fold molecules of biologically relevant size. It also introduced the idea of feeding experimental reactivity data back into prediction, the conceptual ancestor of every probing-guided folding tool today.

3. **Kruger K, Grabowski PJ, Zaug AJ, Sands J, Gottschling DE, Cech TR.** Self-splicing RNA: autoexcision and autocyclization of the ribosomal RNA intervening sequence of *Tetrahymena*. *Cell* 31(1):147-157 (1982). [doi:10.1016/0092-8674(82)90414-7](https://doi.org/10.1016/0092-8674(82)90414-7)

   The group I intron splices itself, with no protein, no small nuclear RNA, and no folding factors required: only cations and a guanosine cofactor. This overturned the assumption that catalysis required protein, and it opened the RNA world hypothesis by showing that RNA can be both information carrier and enzyme.

4. **Winkler W, Nahvi A, Breaker RR.** Thiamine derivatives bind messenger RNAs directly to regulate bacterial gene expression. *Nature* 419(6910):952-956 (2002). [doi:10.1038/nature01145](https://doi.org/10.1038/nature01145)

   The first riboswitch. The Breaker lab showed that a metabolite binds an mRNA directly, without any protein cofactor, and the resulting structural change sequesters the ribosome binding site to shut off gene expression. This established riboswitches as a widespread class of regulatory RNA and made RNA structure a central topic in gene regulation.

5. **Merino EJ, Wilkinson KA, Coughlan JL, Weeks KM.** RNA structure analysis at single nucleotide resolution by selective 2'-hydroxyl acylation and primer extension (SHAPE). *Journal of the American Chemical Society* 127(12):4223-4231 (2005). [doi:10.1021/ja043822v](https://doi.org/10.1021/ja043822v)

   SHAPE measures the flexibility of every nucleotide in an RNA by acylating its 2'-hydroxyl, then reads the adducts by primer extension. Paired bases are protected, unpaired ones react, and the reactivity profile can be fed back into folding algorithms as a pseudo-free-energy restraint. This is the method that made single-nucleotide-resolution structure mapping routine.

6. **Wan Y, Qu K, Ouyang Z, Kertesz M, Li J, Tibshirani R, Makino DL, Nutter RC, Segal E, Chang HY.** Genome-wide measurement of RNA folding energies. *Molecular Cell* 48(2):169-181 (2012). [doi:10.1016/j.molcel.2012.08.008](https://doi.org/10.1016/j.molcel.2012.08.008)

   The Chang lab coupled nuclease footprinting to high-throughput sequencing to measure RNA folding energies across the yeast transcriptome, obtaining relative melting temperatures for more than 4,000 transcripts. This was the first genome-wide view of RNA structure as a quantitative energy landscape, and it established the sequencing-based probing workflow that the rest of the field now uses.

7. **Rouskin S, Zubradt M, Washietl S, Kellis M, Weissman JS.** Genome-wide probing of RNA structure reveals active unfolding of mRNA structures in vivo. *Nature* 505(7485):701-705 (2014). [doi:10.1038/nature12894](https://doi.org/10.1038/nature12894)

   The first genome-wide in vivo RNA structure map, in yeast. The key biological finding was that mRNA structures are not static: translating ribosomes actively unfold them, and the degree of unfolding correlates with expression level. This paper defined the field of in vivo RNA structure and the question of how structure encodes regulatory information.

8. **Zubradt M, Gupta P, Persad S, Lambowitz AM, Weissman JS, Rouskin S.** DMS-MaPseq for genome-wide or targeted RNA structure probing in vivo. *Nature Methods* 14(1):75-82 (2017). [doi:10.1038/nmeth.4057](https://doi.org/10.1038/nmeth.4057)

   DMS-MaPseq encodes dimethyl sulfate modifications as mutations during reverse transcription using a thermostable group II intron enzyme, rather than as truncations. The mutational profiling approach removes the biases of truncation-based methods, reports multiple modifications per molecule, and works on low-abundance transcripts. It is now the standard in vivo probing method.

9. **Mortimer SA, Kidwell MA, Doudna JA.** Insights into RNA structure and function from genome-wide studies. *Nature Reviews Genetics* 15(7):469-479 (2014). [doi:10.1038/nrg3681](https://doi.org/10.1038/nrg3681)

   The review that organized the genome-wide era: how probing chemistry, mutational profiling, and high-throughput sequencing combine to map structure transcriptome-wide, and what the resulting maps reveal about splicing, translation, and degradation.

10. **Siegfried NA, Busan S, Rice GM, Nelson JAE, Weeks KM.** RNA motif discovery by SHAPE and mutational profiling (SHAPE-MaP). *Nature Methods* 11(9):959-965 (2014). [doi:10.1038/nmeth.3029](https://doi.org/10.1038/nmeth.3029)

    SHAPE-MaP extended mutational profiling to the Weeks lab's SHAPE chemistry, enabling de novo motif discovery in complex RNAs. Applied to HIV-1, it recovered greater than 90% of accepted base pairs and revealed previously unknown elements, including validated pseudoknots, demonstrating that probing data can discover structure rather than merely confirm predicted structure.
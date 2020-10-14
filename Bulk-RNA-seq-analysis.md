# RNA-seq (Aris)
First, the quality of the RNA-seq will be assessed at the sequence level using FastQC (http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) which reports multiple quality metrics, including the distribution of average per-base and per-sequence quality, per-base and per-sequence GC content, sequence length distribution, sequence duplication levels. Read alignment and transcriptome assembly will be performed using the Cufflinks protocol (Trapnell et al., 2012). The quality of the alignments will be assessed based on the percentage of high-quality alignments obtained (MAPQ>30) and the percentage of duplicate alignments. Prinicipal component analysis (PCA) and hierarchical clustering will be used to verify that the expression profiles of the sequenced samples cluster as expected. Gene set enrichment analysis of differentially expressed genes will be performed using GSEA (Subramanian et al., 2005). 

References  
Subramanian, A., Tamayo, P., Mootha, V.K., Mukherjee, S., Ebert, B.L., Gillette, M.A., Paulovich, A., Pomeroy, S.L., Golub, T.R., Lander, E.S., et al. (2005). Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proc. Natl. Acad. Sci. U. S. A. 102, 15545–15550.  
Trapnell, C., Roberts, A., Goff, L., Pertea, G., Kim, D., Kelley, D.R., Pimentel, H., Salzberg, S.L., Rinn, J.L., and Pachter, L. (2012). Differential gene and transcript expression analysis of RNA-seq experiments with TopHat and Cufflinks. Nat. Protoc. 7, 562–578.  

# RNA-seq (Igor)

Sequencing results were demultiplexed and converted to FASTQ format using Illumina Bcl2FastQ software. Paired-end reads were aligned to the human genome (build hg19/GRCh37) using the splice-aware STAR aligner [1]. PCR duplicates were removed using the Picard toolkit [2]. HTSeq package [3] was utilized to generate counts for each gene based on how many aligned reads overlap its exons. These counts were then used to test for differential expression using negative binomial generalized linear models implemented by the DESeq2 R package [4].

1: http://www.ncbi.nlm.nih.gov/pubmed/23104886  
2: http://broadinstitute.github.io/picard/  
3: http://www.ncbi.nlm.nih.gov/pubmed/25260700  
4: http://www.ncbi.nlm.nih.gov/pubmed/25516281  

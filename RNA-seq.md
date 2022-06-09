## RNA-seq
* [Input Data Type ](#Input-Data-Type)
* [Routine Analysis ](#Routine-Analysis)
  > [Preprocessing ](#Preprocessing)<br/>
  > [Mapping ](#Mapping)<br/>
  > [Gene Expression Quantification ](#Gene-Expression-Quantification)<br/>
  > [Differential Expressed Analysis ](#Differential-Expressed-Analysis)<br/>
  > [Pathway Analysis ](#Pathway-Analysis)<br/>
* [Advanced Analysis ](#Advanced-Analysis)
  > [Alternative Splicing Analysis ](#Alternative-Splicing-Analysis)<br/>
  > [Variant Calling ](#Variant-Calling)<br/>
  > [Impute Gene Expression Profiles ](#Impute-Gene-Expression-Profiles)<br/>


***
### Input Data Type 
There are different kinds of data types that can be applied to the pipeline of bulk RNA-seq data, eg. Ribo-seq, TT-seq, GRO-seq, etc.
<br/><br/>
### Routine Analysis
#### Preprocessing
- Quality check [_FastQC_].
- Trim the adapters and low quality bases [_Trimmomatic_].

#### Mapping
- Align to reference genome [_STAR_] 

#### Gene Expression Quantification
- Generate genes-samples count matrix [_featureCounts_, _HTSeq (htseq-count)_]. 

Example: usage of sns/rna-star (https://igordot.github.io/sns/routes/rna-star) 
Using sns/rna-star pipeline can help with getting quality-controlled fastq files, BAM files, Bigwig files and raw count matrix.
(CODING EXAMPLE)

#### Differential Expressed Analysis
- Applied differential expressed analysis [_DESeq2_, _edgeR_].

Example: usage of DESeq2 
(CODING EXAMPLE)

#### Pathway Analysis
- Using web based tools to do pathway analysis [_EnrichR_, _DAVID_].
- Using IPA (Ingenuity Pathway Analysis) to do pathway analysis.

Example: usage of EnrichR
(EXAMPLE)
<br/><br/>
### Advanced Analysis
#### Alternative Splicing Analysis
- Isoform based [_Cufflinks_, _StringTie_]
- Isoform based but pseudo mapped [_Kallisto_]
- Exon usage based [_DEXseq_]
- Event based [_rMATS_]

#### Variant Calling
Aftering aligning with STAR, 
- Remove duplicate reads [_Sambamba_].
- Realign and recalibrate [_GATK_].
- Call point mutations and small insertions/deletions [_GATK HaplotypeCaller_ and _LoFreq_].

Example: sns/rna-snv (https://igordot.github.io/sns/routes/rna-snv.html) 

#### Impute Gene Expression Profiles
-	Estimate the abundances of member cell types [CIBERSORTx]


***
## Ref
-	FastQC: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/
-	Trimmomatic: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4103590/
-	STAR: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3530905/
-	featureCounts: https://academic.oup.com/bioinformatics/article/30/7/923/232889/ 
-	HTSeq (htseq-count): https://htseq.readthedocs.io/en/master/htseqcount.html
-	DESeq2: http://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html 
-	edgeR: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2796818/ 
-	EnrichR: https://maayanlab.cloud/Enrichr/ 
-	DAVID: https://david.ncifcrf.gov/ 
-	IPA: https://digitalinsights.qiagen.com/products-overview/discovery-insights-portfolio/analysis-and-visualization/qiagen-ipa/ 
-	Cufflinks: http://cole-trapnell-lab.github.io/cufflinks/cuffdiff/ 
-	StringTie: https://github.com/skovaka/stringtie2 
-	Kallisto: https://altanalyze.readthedocs.io/en/latest/Kallisto-Splice/ 
-	DEXseq: https://bioconductor.org/packages/devel/bioc/vignettes/DEXSeq/inst/doc/DEXSeq.html 
-	rMATS: http://rnaseq-mats.sourceforge.net/ 
-	Sambamba: https://lomereiter.github.io/sambamba/ 
-	GATK: https://gatk.broadinstitute.org/hc/en-us 
-	LoFreq: https://csb5.github.io/lofreq/ 
-	CIBERSORTx: https://cibersortx.stanford.edu/ 


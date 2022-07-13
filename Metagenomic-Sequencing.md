## Metagenomic Sequencing
* [Input Data Type ](#Input-Data-Type)
  > [16S/18S/ITS rRNA Gene Sequencing ](#16S/18S/ITS-rRNA-Gene-Sequencing)<br/>
  > [Shotgun Metagenomic Sequencing ](#Shotgun-Metagenomic-Sequencing)<br/>


#### 16S/18S/ITS-rRNA-Gene-Sequencing

* [Routine Analysis ](#Routine-Analysis)
  > [Preprocessing ](#Preprocessing)<br/>
  > [Mapping ](#Mapping)<br/>
  > [Gene Expression Quantification ](#Gene-Expression-Quantification)<br/>
  > [Differential Expressed Analysis ](#Differential-Expressed-Analysis)<br/>
  > [Gene Set Enrichment Analysis ](#Gene-Set-Enrichment-Analysis)<br/>
  > [Pathway Analysis ](#Pathway-Analysis)<br/>
  > [**Example** ](#Example)<br/>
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

#### Differential Expressed Analysis
- Applied differential expressed analysis [_DESeq2_, _edgeR_].

#### Gene Set Enrichment Analysis 
- Using _GSEA_ to do gene set enrichment analysis.

#### Pathway Analysis
- Using web based tools to do pathway analysis [_EnrichR_, _DAVID_].
- Using _IPA_ (Ingenuity Pathway Analysis) to do pathway analysis.

### _Example_
We are using a published RNA-seq dataset([GSE176203](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE176203)) as an example here. In this example, _sns/rna-star_ pipeline will be used to do QC, trimming, mapping and generating the raw count matrix. Then, _DESeq2_ will be used for the differential expressed analysis ,and _EnrichR_ will be used for pathway analysis.

- Download the raw data (we use two condition for this tutorial (Naive and aOX40)).
> Accession list: [SraAccList.txt](https://github.com/Ziyan-Lin/Analysis/blob/master/RNA-seq/rawdata/SraAccList.txt)
```
# we use sra toolkit to download the raw fastq files
module load sratoolkit 
cat SraAccList.txt | while read id; do prefetch $id; done
ls SRR*/* | while read id; do fastq-dump --split-files --origfmt --gzip $id; done
```
- Run _sns/rna-star_ pipeline
```
module load git 
git clone --depth 1 https://github.com/igordot/sns
sns/generate-settings mm10 #specify reference genome 
sns/gather-fastqs PATH-to-FastqFiles #specify the location of fastq files 
sns/run rns-star
```
Now, we have BAM files, Bigwig files and the raw count for each sample. The raw count files are stored under folder `quant-featureCounts`. 
- Perform differential expressed analysis with _DESeq2_.
> raw counts: [rawcounts](https://github.com/Ziyan-Lin/Analysis/tree/master/RNA-seq/rawdata/rawcounts)<br/>
> sample sheet: [sampleTable.csv](https://github.com/Ziyan-Lin/Analysis/blob/master/RNA-seq/rawdata/sampleTable.csv)<br/>
```
#the input files for DESeq2 would be the raw count files and sample sheet. 
#/rawcounts
#11.counts.rev.txt  14.counts.rev.txt  2.counts.rev.txt  5.counts.rev.txt
#12.counts.rev.txt  15.counts.rev.txt  3.counts.rev.txt
#13.counts.rev.txt  1.counts.rev.txt   4.counts.rev.txt 

#sampleTable.csv
# SampleName,fileName,group 
# Naive-1,1.counts.rev.txt,Naive
# Naive-2,2.counts.rev.txt,Naive
# Naive-3,3.counts.rev.txt,Naive
# Naive-4,4.counts.rev.txt,Naive
# Naive-5,5.counts.rev.txt,Naive
# aOX40-1,11.counts.rev.txt,aOX40
# aOX40-2,12.counts.rev.txt,aOX40
# aOX40-3,13.counts.rev.txt,aOX40
# aOX40-4,14.counts.rev.txt,aOX40
# aOX40-5,15.counts.rev.txt,aOX40
```
```
=================================
#load library
=================================
library(DESeq2)
library(ggplot2)
library(ggrepel)
library(dplyr)
library(openxlsx)
library(pheatmap)
=================================
#input data
=================================
sampleTable <- read.csv("sampleTable.csv",header=T)
sampleTable$condition <- factor(sampleTable$group, levels = c("Naive","aOX40")) #set control group 

dds <- DESeqDataSetFromHTSeqCount(sampleTable=sampleTable,directory="./rawcounts/",design= ~condition)
dds <- DESeq(dds)

=================================
#PCA plot
=================================
vsd = varianceStabilizingTransformation(dds, blind = TRUE) #calculate VST
pcaData <- plotPCA(vsd, intgroup=c("condition"), returnData=TRUE)
percentVar <- round(100 * attr(pcaData, "percentVar"))

png("PCA.png",height=3,width=4,unit="in",res=680)
ggplot(pcaData, aes(PC1, PC2, color=condition)) +
  geom_point(size=3) +
  geom_text(aes(label=name),vjust=0,nudge_y = 1,size=2.5)+
  xlab(paste0("PC1: ",percentVar[1],"% variance")) +
  ylab(paste0("PC2: ",percentVar[2],"% variance")) +
  theme_classic()
dev.off()
```
<img src="https://github.com/Ziyan-Lin/Analysis/blob/master/RNA-seq/PCA.png" width="400" height="300">

```
=================================
#Normalization
=================================
norm_counts_table = counts(dds, normalized = TRUE) %>% round(2) %>% as_tibble(rownames = "gene")

=================================
#Get DEGs
=================================
resultsNames(dds)
group_name <- "aOX40_vs_Naive"

res_unshrunk <- results(dds, name=paste0("condition_",group_name),cooksCutoff = F)
res <- lfcShrink(dds,res_unshrunk,coef=paste0("condition_",group_name),type = "ashr") ##get shirnk log fold change
res = res[order(res$padj, res$pvalue, -res$baseMean), ]# sort results 

#format the results 
res_tbl = as_tibble(res, rownames = "gene") %>% dplyr::arrange(padj, pvalue, -baseMean)
res_unshrunk_tbl = as_tibble(res_unshrunk, rownames = "gene")
res_unshrunk_tbl = dplyr::select(res_unshrunk_tbl, gene, log2FCunshrunk = log2FoldChange)
res_tbl = left_join(res_tbl, res_unshrunk_tbl, by = "gene")

res_sum <- full_join(norm_counts_table,res_tbl,by="gene") #add norm counts to the results 

res_tbl =
res_sum %>%
dplyr::mutate(
baseMean       = round(baseMean, 1),
log2FC         = round(log2FoldChange, 2),
log2FCunshrunk = round(log2FCunshrunk, 2),
pvalue         = if_else(pvalue < 0.00001, pvalue, round(pvalue, 5)),
padj           = if_else(padj < 0.00001, padj, round(padj, 5))
) %>%
dplyr::select(gene,"Naive-1","Naive-2","Naive-3","Naive-4","Naive-5","aOX40-1","aOX40-2","aOX40-3","aOX40-4","aOX40-5",baseMean, log2FC, log2FCunshrunk, pvalue, padj)

#output files 
write.csv(res_tbl,paste0(group_name,".csv"))
write.xlsx(res_tbl,paste0(group_name,".xlsx"))
write.xlsx(subset(res_tbl,padj<0.05),paste0(group_name,"-q005.xlsx"))
```
> Results: [Results](https://github.com/Ziyan-Lin/Analysis/tree/master/RNA-seq/Results)<br/>

```
=================================
#Volcano plot
=================================
res_tbl.plot <- res_tbl %>%
mutate(color = ifelse(res_tbl$log2FC > 0 & res_tbl$padj < 0.05,
                         yes = "Treated",
                        no = ifelse(res_tbl$log2FC < 0 & res_tbl$padj <0.05,
                                     yes = "Untreated",
                                     no = "none")))
dot.col = c("tomato","dodgerblue4","#636363")

my.VPlot <- ggplot(res_tbl.plot , aes(x = log2FC, y = -log10(padj), text = gene)) +
geom_point(aes(color = factor(color)),size = 1.75, alpha = 0.8, na.rm = TRUE) +# add gene points
geom_text_repel(
  data = head(res_tbl[order(res_tbl$padj),], 10),
  aes(label = gene),
  color = "black",
  size = 4,
  point.padding = 0.1
) +
theme_bw(base_size = 16) + # clean up theme
theme(legend.position = "none") + # remove legend
ggtitle(label = "Volcano Plot") +  # add title
xlab("log2 (Fold Change)") + # x-axis label
ylab("-log10 (adjusted p-value)") + # y-axis label
geom_vline(xintercept = 0, colour = "black") + # add line at 0
geom_hline(yintercept = 0, colour = "black") + # p(0.05) = 1.3
theme(axis.text.x=element_text(size=12,color="black"),
axis.text.y=element_text(size=8,color="black")) +
scale_color_manual(values = c("Treated" = dot.col[1],
                              "Untreated" = dot.col[2],
                              "none" = dot.col[3]))

png("VolcanoPlot.png",width = 5,height = 5,units = "in",res = 680)
print(my.VPlot)
dev.off()
```
<img src="https://github.com/Ziyan-Lin/Analysis/blob/master/RNA-seq/VolcanoPlot.png" width="400" height="400">

```
=================================
#Heatmap (top50 genes)
=================================
vsd = assay(varianceStabilizingTransformation(dds, blind = TRUE))
mat = vsd
samples_all = colnames(dds)

#get top 50 genes 
n_top = 50
tbl <- res_tbl
tbl_sub <- tbl[order(tbl$padj),] %>% head(n_top)
row_subset <- tbl_sub$gene
row_subset <- unique(row_subset)
row_subset = intersect(row_subset, rownames(mat))
col_subset  = samples_all

mat2 = mat[row_subset, col_subset]
cell_colors = colorRampPalette(c("#043177", "#244B88", "#FAFAFA", "#C62E2E", "#BF0F0F"))(50)

pheatmap(as.matrix(mat2) , color = cell_colors, border_color = NA, scale = "row", cluster_rows =T, cluster_cols = F, main = "Heatmap", fontsize_row = 6, fontsize_col = 12, show_rownames = T,filename = paste0("Heatmap-top",n_top,".png"), width =4,height = 6)
```
<img src="https://github.com/Ziyan-Lin/Analysis/blob/master/RNA-seq/Heatmap-top50.png" width="250" height="400">

- So, now we already got the DEGs. It will be very straightforward to do the pathway analysis. We can just copy paste our interested gene list (eg. significant genes with adjusted p value < 0.1) to EnrichR and get the results.   

<sub>For full tutorials, please check:
- <sub>sns/rna-star: https://igordot.github.io/sns/routes/rna-star<br/>
- <sub>DESeq2: http://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html<sub>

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
-	GSEA: https://www.gsea-msigdb.org/gsea/index.jsp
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
## DNA/RNA Binding Proteins & Chromatin Accessibility
* [Input Data Type ](#Input-Data-Type)
* [Routine Analysis ](#Routine-Analysis)
  > [Preprocessing ](#Preprocessing)<br/>
  > [Mapping ](#Mapping)<br/>
  > [Duplicate Reads Removal ](#Duplicate-Reads-Removal )<br/>
  > [Peak Calling ](#Peak-Calling)<br/>
  > [Peak Annotation ](#Peak-Annotation)<br/>
  > [Differential Peak Analysis ](#Differential-Peak-Analysis)<br/>
  > [Pathway Analysis ](#Pathway-Analysis)<br/>
  > [**Example** ](#Example)<br/>
* [Advanced Analysis ](#Advanced-Analysis)

***
### Input Data Type 
ATAC-seq data are used to explore the chromatin accessibility, and ChIP-seq are used to analyze protein interactions with DNA. There are some other data types can be applied to the ACAT-seq pipeline, eg. RIP-seq, CLIP-seq, PAR-CLIP, DNase-seq, FAIRE-seq, CUT&RUN sequencing, etc.
<br/><br/>
### Routine Analysis
#### Preprocessing
- Quality check [_FastQC_].

#### Mapping
- Align to reference genome [_Bowtie2_].

#### Duplicate Reads Removal
- Remove duplicate reads[_Sambamba_].

#### Peak Calling
- Call peaks [_MACS2_, _HMMRATAC_].

#### Peak Annotation 
- Annotate peaks [_ChIPseeker_].

#### Differential Peak Analysis 
- Apply differential peaks analysis [_DiffBind_].

#### Pathway Analysis
- Using web based tools to do pathway analysis [_EnrichR_, _DAVID_].
- Using _IPA_ (Ingenuity Pathway Analysis) to do pathway analysis.

### _Example_
We will use an ATAC data to show the example of the basic analysis (we will provide some bam files and peaks results for reproducing results, but not fastq files). In this example, _sns/atac_ pipeline will be used to do QC, mapping and removing duplicate reads and peak calling. Then, _ChIPseeker_ will be used to annotate peaks, and _DiffBind_ will be used for the differential peaks analysis. _EnrichR_ can be used for pathway analysis.

- Run _sns/atac pipeline
```
#suppose we have our fastq files 
module load git 
git clone --depth 1 https://github.com/igordot/sns
sns/generate-settings mm10 #specify reference genome 
sns/gather-fastqs PATH-to-FastqFiles #specify the location of fastq files 
sns/run atac
```
Now, we have deduplicated BAM files, Bigwig files and the peaks (bed files) for each sample. We will use the peaks called by MACS2 in the example. They are stored under folder `MACS2`. 

- Annotate peaks with _ChIPseeker_.
> Peaks from MACS2(bed files): [peaks-bed]()<br/>
```
#the input files for ChIPseeker would be the peak files(bed files) and sample sheet. 
#/rawcounts
```

- Perform differential expressed peaks with _DiffBind_.
> Peaks from MACS2(bed files): [peaks-bed]()<br/>
> Deduplicated BAM files: [BAM-DD]()<br/>
> sample sheet: [sampleTable.csv]()<br/>

```
#the input files for DiffBind would be the deduplicated BAM files, peak files(bed files) and sample sheet. 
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
- <sub>sns/atac (for ATAC-seq): https://igordot.github.io/sns/routes/atac.html<br/>
- <sub>sns/chip (for ChIP-seq): https://igordot.github.io/sns/routes/chip.html<br/>
- <sub>sns/chip-pairs-peaks (for ChIP-seq): https://igordot.github.io/sns/routes/chip-pairs-peaks.html<br/>
- <sub>ChIPseeker: https://bioconductor.org/packages/release/bioc/vignettes/ChIPseeker/inst/doc/ChIPseeker.html<sub>
- <sub>Diffbind: https://hbctraining.github.io/Intro-to-ChIPseq/lessons/08_diffbind_differential_peaks.html <sub>


<br/><br/>
### Advanced Analysis

***
## Ref
-	FastQC: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/
-	Bowtie2: http://bowtie-bio.sourceforge.net/bowtie2/index.shtml 
-	Sambamba: https://lomereiter.github.io/sambamba/ 
-	MACS2: https://hbctraining.github.io/Intro-to-ChIPseq/lessons/05_peak_calling_macs.html 
-	HMMRATAC: https://github.com/LiuLabUB/HMMRATAC
-	ChIPseeker: https://bioconductor.org/packages/release/bioc/vignettes/ChIPseeker/inst/doc/ChIPseeker.html
-	DiffBind: https://hbctraining.github.io/Intro-to-ChIPseq/lessons/08_diffbind_differential_peaks.html 
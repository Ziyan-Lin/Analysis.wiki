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
Now, we have deduplicated BAM files, Bigwig files and the peaks (bed files) for each sample. We will use the peaks called by MACS2 in the example. They are stored under folder `peaks-MACS-atac-q-0.05`. 

- Annotate peaks with _ChIPseeker_.
> Peaks from MACS2(bed files): [peaks-bed](https://github.com/Ziyan-Lin/Analysis/tree/master/ATAC-seq/data/peaks-bed)<br/>
```
#the input files for ChIPseeker would be the peak files(bed files) and sample sheet. 
#/peaks-bed
#KO1.peaks.bed  KO2.peaks.bed  WT1.peaks.bed  WT2.peaks.bed  WT3.peaks.bed
=================================
#load library
=================================
library(ChIPseeker)
library(openxlsx)
library(org.Mm.eg.db) #annotate to mm10 

#load mm10 database
require(TxDb.Mmusculus.UCSC.mm10.knownGene)
txdb <- TxDb.Mmusculus.UCSC.mm10.knownGene
=================================
#input data
=================================
#my files
my.files <- list(KO1="../peaks-bed/KO1.peaks.bed",KO2="../peaks-bed/KO2.peaks.bed",WT1="../peaks-bed/WT1.peaks.bed",WT2="../peaks-bed/WT2.peaks.bed",WT3="../peaks-bed/WT3.peaks.bed")

=================================
#Overall peak annotation stats
=================================
#Annotation List
my.peaksAnnoList <- lapply(my.files,annotatePeak,tssRegion=c(-3000, 3000),TxDb=txdb,annoDb = "org.Mm.eg.db")

#print AnnoList stats
sink("peaksAnnoList.txt")
print(my.peaksAnnoList)
sink()
```
> Peak annotation stats: [peaksAnnoList.txt](https://github.com/Ziyan-Lin/Analysis/blob/master/ATAC-seq/peaksAnnoList.txt)<br/>

```
=================================
#Peak annotation info for each sample
=================================
#save peak Annotation for each sample in excel sheet 
head(as.GRanges(my.peaksAnnoList[[1]]))
my.sample <- names(my.peaksAnnoList)
for(i in 1:length(my.peaksAnnoList)){
    filename <- paste0(my.sample[i],".xlsx")
    write.xlsx(as.GRanges(my.peaksAnnoList[[i]]),file = filename)
}
```
> Peak annotation info for each sample: [AnnoPeaks](https://github.com/Ziyan-Lin/Analysis/tree/master/ATAC-seq/AnnoPeaks)<br/>

```
=================================
#Annotation Barplots
=================================
#AnnoBarPlot
png("AnnoBar.png",res=680,width = 6,height = 5,units = "in")
plotAnnoBar(my.peaksAnnoList)
dev.off()
```
<img src="https://github.com/Ziyan-Lin/Analysis/blob/master/ATAC-seq/AnnoBar.png" width="400" height="300">

```
=================================
#Profile Lines
=================================
#profileLines (TSS regions)
promoter <- getPromoters(TxDb = txdb,upstream = 3000,downstream = 3000)
my.tagMatrixList <- lapply(my.files, getTagMatrix,windows=promoter)

png("ProfileLine_All.png",res=680,width = 5,height = 3.5,units = "in")
plotAvgProf(my.tagMatrixList,xlim=c(-3000,3000))
dev.off()

png("ProfileLine.png",res=680,width = 6,height = 6,units = "in")
plotAvgProf(my.tagMatrixList,xlim=c(-3000,3000),facet = "row")
dev.off()
```
<img src="https://github.com/Ziyan-Lin/Analysis/blob/master/ATAC-seq/ProfileLine_All.png" width="400" height="300">  <img src="https://github.com/Ziyan-Lin/Analysis/blob/master/ATAC-seq/ProfileLine.png" width="400" height="300">

```
=================================
#Heatmap
=================================
#Heatmaps (TSS regions)
png("Heatmap.png",res=680,width = 15,height = 5,units = "in")
tagHeatmap(my.tagMatrixList,xlim = c(-3000,3000),color = NULL)
dev.off()
```
<img src="https://github.com/Ziyan-Lin/Analysis/blob/master/ATAC-seq/Heatmap.png" width="1000" height="300">


- Perform differential expressed peaks with _DiffBind_.
> Peaks from MACS2(bed files): [peaks-bed](https://github.com/Ziyan-Lin/Analysis/tree/master/ATAC-seq/data/peaks-bed)<br/>
> Deduplicated BAM files: [BAM-DD](https://genome.med.nyu.edu/results/external/NYU/temp/ABL-wiki/ATAC-seq/BAM-DD/)<br/>
> sample sheet: [samplesheet.csv](https://github.com/Ziyan-Lin/Analysis/blob/master/ATAC-seq/samplesheet.csv)<br/>

```
#the input files for DiffBind would be the deduplicated BAM files, peak files(bed files) and sample sheet. 
#/peaks-bed
#KO1.peaks.bed  KO2.peaks.bed  WT1.peaks.bed  WT2.peaks.bed  WT3.peaks.bed

#/BAM-DD
#KO1.dd.bam      KO2.dd.bam      WT1.dd.bam      WT2.dd.bam      WT3.dd.bam
#KO1.dd.bam.bai  KO2.dd.bam.bai  WT1.dd.bam.bai  WT2.dd.bam.bai  WT3.dd.bam.bai

#samplesheet.csv 
# SampleID,Condition,bamReads,Peaks,PeakCaller
# KO1,KO,../BAM-DD/KO1.dd.bam,../peaks-bed/KO1.peaks.bed,bed
# KO2,KO,../BAM-DD/KO2.dd.bam,../peaks-bed/KO2.peaks.bed,bed
# WT1,WT,../BAM-DD/WT1.dd.bam,../peaks-bed/WT1.peaks.bed,bed
# WT2,WT,../BAM-DD/WT2.dd.bam,../peaks-bed/WT2.peaks.bed,bed
# WT3,WT,../BAM-DD/WT3.dd.bam,../peaks-bed/WT3.peaks.bed,bed
```
```
=================================
#load library
=================================
library(DiffBind)
library(openxlsx)
library(ggplot2)
library(ggrepel)
library(ChIPseeker)
library(org.Rn.eg.db)
library(dplyr)
=================================
#input data
=================================
samples <- read.csv("samplesheet.csv")
dbObj <- dba(sampleSheet = samples)

=================================
#generate affinity binding matrix
=================================
dbObj <- dba.count(dbObj, bUseSummarizeOverlaps=TRUE) #normalized counts

=================================
#PCA plot
=================================
png("PCA.png",width=5,height=5,unit="in",res=680)
dba.plotPCA(dbObj,attributes=DBA_CONDITION, label=DBA_ID)
dev.off()

=================================
#Correlation heatmap
=================================
png("Dist.png",width=6,height=6,unit="in",res=680)
plot(dbObj,main="Correlation heatmap\nusing affinity (read count) data)")
dev.off()
```
<img src="https://github.com/Ziyan-Lin/Analysis/blob/master/ATAC-seq/PCA.png" width="400" height="400"> <img src="https://github.com/Ziyan-Lin/Analysis/blob/master/ATAC-seq/Dist.png" width="400" height="400">

```
=================================
#Establishing a contrast
=================================
dbObj <- dba.contrast(dbObj, categories=DBA_CONDITION, minMembers = 2)

=================================
#Performing the differential enrichment analysis
=================================
dbObj <- dba.analyze(dbObj, method=DBA_ALL_METHODS)

=================================
#Extracting results (output DESeq2 result)
=================================
res_deseq <- dba.report(dbObj, method=DBA_DESEQ2, contrast = 1, th=1,bCounts=T)
out <- as.data.frame(res_deseq)

#formatted results
#save normalized counts
normcounts <- subset(out,select=c("seqnames","start","end", "width","strand" ,"WT1","WT2","WT3","KO1","KO2"))
write.csv(normcounts,"NormCounts.csv",quote=F,row.names=F)

#Annotate peaks (use ChIPseeker)
require(TxDb.Mmusculus.UCSC.mm10.knownGene)
txdb <- TxDb.Mmusculus.UCSC.mm10.knownGene

peakfile <- out[,1:3]
write.table(peakfile,"Peak.bed",sep="\t",quote=F,col.names=F,row.names=F)
peakAnno <- annotatePeak("Peak.bed", tssRegion=c(-3000, 3000), TxDb=txdb,annoDb = "org.Mm.eg.db")

out_Anno <- as.data.frame(as.GRanges(peakAnno))
out_Anno$Peak <- paste0(out_Anno$seqnames,":",out_Anno$start-1,"-",out_Anno$end)
rownames(out_Anno) <- out_Anno$Peak

out$Peak <- paste0(out$seqnames,":",out$start,"-",out$end)
rownames(out) <- out$Peak
out_all <- merge(out,out_Anno,by=0)
out_all$Peak <- out_all$Peak.x

out_all$mean_WT <- 2^out_all$Conc_WT
out_all$mean_KO <- 2^out_all$Conc_KO

out_all$FC <- out_all$mean_WT/out_all$mean_KO
out_all$Log2FC <- log2(out_all$FC)

out_format <- out_all %>% select("Peak","mean_KO","mean_WT","FC","Log2FC","p.value","FDR","annotation","geneChr","geneStart","geneEnd","geneLength","geneStrand","geneId","transcriptId","distanceToTSS","ENSEMBL","SYMBOL","GENENAME")

write.csv(out_format, file="WT_vs_KO_deseq2.csv", quote=F,row.names=F)
write.xlsx(out_format, file="WT_vs_KO_deseq2.xlsx")

diff.q01 <- subset(out_format,FDR<0.1)
write.xlsx(diff.q01, file="WT_vs_KO_deseq2-q01.xlsx")
```
> Results: [Results](https://github.com/Ziyan-Lin/Analysis/tree/master/ATAC-seq/Results)<br/>

```
=================================
#Volcano plot
=================================
png("Volcano.png",width =6, height =5, unit = "in", res =680)
dba.plotVolcano(dbObj,method=DBA_DESEQ2,bUsePval=T)
dev.off()

=================================
#MA plot
=================================
png("MA.png",width =6, height =6, unit = "in", res =680)
dba.plotMA(dbObj,method=DBA_DESEQ2,bUsePval=T)
dev.off()

```
<img src="https://github.com/Ziyan-Lin/Analysis/blob/master/ATAC-seq/Volcano.png" width="500" height="400"> <img src="https://github.com/Ziyan-Lin/Analysis/blob/master/ATAC-seq/MA.png" width="400" height="400">

```
=================================
#Heatmap (top50 peaks)
=================================
mat <- out_all
rownames(mat) <- mat$Peak
n_top = 50
tbl <- mat[order(mat$p.value),] %>% head(n_top)
row_subset <- tbl$Peak
col_subset <- c("KO1","KO2","WT1","WT2","WT3")

mat2 = mat[row_subset, col_subset]

#hmap <- colorRampPalette(c("red", "black", "green"))(n = 13)

cell_colors = colorRampPalette(c("#043177", "#244B88", "#FAFAFA", "#C62E2E", "#BF0F0F"))(50)

library(pheatmap)
pheatmap(as.matrix(mat2) , color = cell_colors, border_color = NA, scale = "row", cluster_rows =T, cluster_cols = F, main = "Heatmap", fontsize_row = 6, fontsize_col = 12, show_rownames = T,filename = paste0("Heatmap-top",n_top,".png"), width =4, height = 8)
```
<img src="https://github.com/Ziyan-Lin/Analysis/blob/master/ATAC-seq/Heatmap-top50.png" width="300" height="500"> 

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
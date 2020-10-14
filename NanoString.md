# NanoString nSolver
[nSolver Analysis Software](http://www.nanostring.com/products/nSolver)  
[Expression Data Analysis Guide](http://www.nanostring.com/media/pdf/MAN_nCounter_Gene_Expression_Data_Analysis_Guidelines.pdf)  

# NanoStringNorm (R package)
[NanoStringNorm on CRAN](https://cran.r-project.org/web/packages/NanoStringNorm/index.html)  
[NanoStringNorm vignette](https://cran.r-project.org/web/packages/NanoStringNorm/vignettes/NanoStringNorm_Introduction.pdf)  

example R code
```
library(NanoStringNorm)

# counts
vals = read.csv("raw.nanostringnorm.csv", header=T, stringsAsFactors=F)
head(vals)

# annotation (using grep)
samplenames = colnames(vals)[-c(1:3)]
traits = data.frame(row.names=samplenames, treatment=rep(NA, times = (ncol(vals)-3)))
traits$treatment[grepl('Pre',samplenames)] = 1
traits$treatment[grepl('Post',samplenames)] = 2
traits

vals_norm = NanoStringNorm(x=vals, traits=traits, CodeCount='geo.mean', Background='mean.2sd', SampleContent='low.cv.geo.mean', OtherNorm='quantile')

vals_norm$traits
vals_norm$sample.summary.stats.norm

write.csv(merge(vals_norm$gene.summary.stats.norm, vals_norm$normalized.data, by="row.names", all=T), row.names=F, file="nanostringnorm.stats.csv")

write.csv(vals_norm$sample.summary.stats.norm, file="nanostringnorm.samples.csv")

# plots

plot.type	
A vector of the different plots that you are interested in. Currently the following are implemented: normalization factors 'norm.factors', coefficient of variance 'cv' and mean vs sd 'mean.sd', 'volcano', 'missing', 'RNA.estimates', 'batch.effects' and 'positive.controls'. To plot all available plots you can use 'all'.

pdf("NanoStringNorm_Plots.pdf")
Plot.NanoStringNorm(vals_norm, plot.type = "all")
dev.off()

pdf("NanoStringNorm_Plots.pdf")
Plot.NanoStringNorm(vals_norm, plot.type = "mean.sd")
dev.off()

# For miRNA data the use of mRNA or RNU’s can be problematic, so change the SampleContent method to
'top.geo.mean'.

NanoString.mRNA.norm <- NanoStringNorm(
x = NanoString.mRNA,
CodeCount = 'geo.mean',
Background = 'mean.2sd',
SampleContent = 'low.cv.geo.mean',
)
```
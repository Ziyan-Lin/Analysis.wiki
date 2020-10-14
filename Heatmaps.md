### generic example

https://github.com/igordot/tutorials/blob/master/heatmaps-2016-07.R

### DESeq2-based example

setup
```
library(DESeq2)
library(RColorBrewer)
library(gplots)

# prepare values (dds is DESeq2 object)
rld = rlog(dds)
save(rld, file = "rld.RData”)
```

using a custom gene list
```
# load genes
genes = read.csv("genes.csv")
genes = as.character(genes$gene)
genes

# subset data
genes_rld = assay(rld)[genes,]
head(genes_rld)

# only expressed genes
genes_rld = genes_rld[ rowSums(genes_rld)!=0, ]
```

using significant genes
```
# count significant genes
sum(res$padj < 0.05, na.rm=TRUE)

# significant genes (padj cutoff)
res_sig = subset(res, res$padj < 0.001)
res_sig

# rlog transformed values for sig genes
genes_vsd <- assay(vsd)[rownames(res_sig),]
head(genes_vsd)
```

generate the heatmap
```
# heatmap settings
colors = colorRampPalette( c("green", "black", "red") )(50)
hclust_fun = function(x) hclust(x, method="ward.D2")
dist_fun = function(x) dist(x, method="manhattan")

pdf("heatmap.pdf", width=10, height=8)
print(
heatmap.2( genes_rld, scale="row", trace="none", dendrogram="both", Rowv=TRUE, Colv=TRUE, distfun=dist_fun, hclustfun=hclust_fun, col=colors, cexRow=0.6, cexCol=0.8, srtCol=30 )
)
dev.off()
```

### extracting genes in the proper order from the heatmap 

option 1  
```
hclust_fun = function(x) hclust(x, method="ward.D2")
dist_fun = function(x) dist(x, method="manhattan")
heatmap.2( genes, scale="row", trace="none", dendrogram="both", Rowv=TRUE, Colv=TRUE, distfun=dist_fun, hclustfun=hclust_fun, col=colors, cexCol=0.9, cexRow=0.6 )

genes_clust = hclust(dist(genes, method="manhattan"), method="ward.D2")
genes_dendrogram = reorder(as.dendrogram(genes_clust), rowMeans(data.matrix(genes), na.rm = T))
```

option 2  
```
k <- heatmap.2(mat_data,scale="row",col=my_palette,margins =c(16,12),cexRow = 1/log10(nr),
          cexCol = 0.01 + 1/log10(nc),trace="none",dendrogram="row",Colv=FALSE)
print (k)
write.table(mat_data[rev(k$rowInd), k$colInd] ,  paste(path2 ,"all_samples_heatmap_normalized_counts.txt", sep = ""), quote=FALSE, row.names=TRUE, sep = "\t")
```

option 3
```
k <- pheatmap(genes_vsd, border_color=NA,color=colors, scale="row", cluster_rows=T, cluster_cols=T, clustering_distance_rows = "euclidean", clustering_distance_cols = "euclidean", clustering_method = "complete")

k$tree_row$labels[k$tree_row$order]
or
genes_vsd[k$tree_row$order,]
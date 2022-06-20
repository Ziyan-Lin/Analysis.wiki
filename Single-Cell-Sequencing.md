## Single Cell Sequencing 
* [Input Data Type ](#Input-Data-Type)
  > [scRNA-seq ](#scRNA-seq)<br/>
  > [scRNA-seq with hashtag oligos ](#scRNA-seq-with-hashtag-oligos )<br/>
  > [scATAC-seq ](#scATAC-seq)<br/>
  > [CITE-seq ](#CITE-seq)<br/>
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
The single cell sequencing data will be preprocessed by _Cell Ranger_. The bioinformatic analysis will start from the gene expression matrix. (gene/cell matrix). There are some slight differences of the input data between different data types.
#### scRNA-seq
- Gene/cell matrix
#### scRNA-seq with hashtag oligos
- Gene/cell matrix
- HTO/cell matrix 
#### scATAC-seq
- Gene/cell matrix
- Peak/Cell matrix
- Fragment file
#### CITE-seq
- Gene/cell matrix
- ADT/cell matrix 

<br/><br/>
### Routine Analysis


<sub>For full tutorials, please check:
- <sub>sns/rna-star: https://igordot.github.io/sns/routes/rna-star<br/>
- <sub>DESeq2: http://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html<sub>

<br/><br/>
### Advanced Analysis

***
## Ref
-	Cell Ranger: https://github.com/10XGenomics/cellranger 
-	Seurat: https://satijalab.org/seurat/ 
-	iCellR: https://github.com/rezakj/iCellR 
-	Monocle: http://cole-trapnell-lab.github.io/monocle-release/ 
-	Velocyto: http://velocyto.org/  
-	scVelo: https://scvelo.readthedocs.io/ 
-	CellPhoneDB: https://www.nature.com/articles/s41596-020-0292-x 
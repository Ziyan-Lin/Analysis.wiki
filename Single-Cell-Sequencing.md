## Single Cell Sequencing 
* [Input Data Type ](#Input-Data-Type)
  > [scRNA-seq ](#scRNA-seq)<br/>
  > [scRNA-seq with hashtag oligos ](#scRNA-seq-with-hashtag-oligos )<br/>
  > [scATAC-seq ](#scATAC-seq)<br/>
  > [CITE-seq ](#CITE-seq)<br/>
* [Routine Analysis ](#Routine-Analysis)
  > [Main Steps ](#Main-Steps)<br/>
  > [**Example** ](#Example)<br/>
* [Advanced Analysis ](#Advanced-Analysis)
  > [Pseudotime Analysis ](#Pseudotime-Analysis)<br/>
  > [RNA Velocity ](#RNA-Velocity)<br/>
  > [Cell-Cell Communication ](#Cell-Cell-Communication)<br/>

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
#### Main Steps
- QC/ Filtering
- Normalization 
- (Batch Alignment)
- Dimensional Reduction (PCA, UMAP/ tSNE/ KNetL)
- Clustering 
- Cell Type Annotation 
- Proportion Analysis 
- Differential expressed Analysis/ GSEA/ Pathway Analysis 

_Seurat_, _iCellR_ and _Signac_ (for scATAC) are some popular packages for single cell analysis. We will _Seurat_ as an example here.
### _Example_
We are using a published RNA-seq dataset([GSE176203](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE176203)) as an example here. In this example, _sns/rna-star_ pipeline will be used to do QC, trimming, mapping and generating the raw count matrix. Then, _DESeq2_ will be used for the differential expressed analysis ,and _EnrichR_ will be used for pathway analysis.



<sub>For full tutorials, please check:
- <sub>Seurat: https://satijalab.org/seurat/<br/>
- <sub>iCellR: https://github.com/rezakj/iCellR<sub>
- <sub>Signac: https://satijalab.org/signac/<sub>


<br/><br/>
### Advanced Analysis
#### Pseudotime Analysis 
- Build single-cell trajectories with the software that introduced pseudotime [_Monocle_].
#### RNA Velocity 
- Estimate RNA velocity [_Velocyto_, _scVelo_].
#### Cell-Cell Communication 
- Predict enriched cellular interactions between two cell types from single-cell data [_CellPhoneDB_].

***
## Ref
-	Cell Ranger: https://github.com/10XGenomics/cellranger 
-	Seurat: https://satijalab.org/seurat/ 
-	iCellR: https://github.com/rezakj/iCellR 
-	Signac: https://satijalab.org/signac/ 
-	Monocle: http://cole-trapnell-lab.github.io/monocle-release/ 
-	Velocyto: http://velocyto.org/  
-	scVelo: https://scvelo.readthedocs.io/ 
-	CellPhoneDB: https://www.nature.com/articles/s41596-020-0292-x 
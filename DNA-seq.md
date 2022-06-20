## DNA-seq
* [Input Data Type ](#Input-Data-Type)
* [Routine Analysis ](#Routine-Analysis)
  > [Preprocessing ](#Preprocessing)<br/>
  > [Mapping ](#Mapping)<br/>
  > [Duplicate Reads Removal  ](#GDuplicate-Reads-Removal )<br/>
  > [Base Quality Realignment and Recalibration ](#Base-Quality-Realignment-and-Recalibration)<br/>
  > [Gene Set Enrichment Analysis ](#Gene-Set-Enrichment-Analysis)<br/>
  > [Variant Calling ](#Variant-Calling)<br/>
  > [VCF Annotation ](#VCF-Annotation)<br/>
  > [**Example** ](#Example)<br/>
* [Advanced Analysis ](#Advanced-Analysis)
  > [Tumor Mutation Burden ](#Tumor-Mutation-Burden)<br/>
  > [Mutational Signatures ](#Mutational-Signatures)<br/>

***
### Input data type
The main data types of DNA sequencing are WES (Whole Exome Sequencing) and WGS (Whole Genome Sequencing). WES pipeline is also available for Panel/ Targeting sequencing data.
<br/><br/>
### Routine Analysis
#### Preprocessing
- Quality check [_FastQC_].
- Trim the adapters and low quality bases [_Trimmomatic_].
#### Mapping 
- Align to reference genome [_BWA-MEM_]. 
#### Duplicate Reads Removal 
- Remove duplicate reads [_Sambamba_].
#### Base Quality Realignment and Recalibration
- Realign and recalibrate [_GATK_].
#### Variant Calling 
- Germline variant detection
  - Call point mutations and small insertions/deletions [_GATK HaplotypeCaller_ and _LoFreq_].
- Somatic variant detection 
  - Call point mutations and small insertions/deletions [_Mutect2_, _Strelka_].
  - Call copy number alterations [_Control-FREEC_].
#### VCF Annotation 
- Annotating VCF with different database [_ANNOVAR_].

#### _Example_
_sns/wes_, _sns/wes-pairs-snv_, _sns/wes-pairs-cnv_ pipelines can help us to detect variance of WES/WGS data. 

<sub>For full tutorials, please check:
- <sub>sns/wes: https://igordot.github.io/sns/routes/wes.html<br/>
- <sub>sns/wes-pairs-snv: https://igordot.github.io/sns/routes/wes-pairs-snv.html<sub>
- <sub>sns/wes-pairs-cnv: https://igordot.github.io/sns/routes/wes-pairs-cnv.html<sub>
<br/><br/>
### Advanced Analysis
#### Tumor Mutation Burden
- Measurement of mutations carried by tumor cells.
#### Mutational Signatures
- Distinctive patterns of somatic mutations hidden in cancer genomes[_deconstructSigs_].

***
## Ref
-	FastQC: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/
-	Trimmomatic: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4103590/
-	BWA-MEM: https://arxiv.org/abs/1303.3997 
-	Sambamba: https://lomereiter.github.io/sambamba/ 
-	GATK: https://gatk.broadinstitute.org/hc/en-us 
-	LoFreq: https://csb5.github.io/lofreq/ 
-	Mutect2: https://gatk.broadinstitute.org/hc/en-us/articles/360037593851-Mutect2 
-	Strelka: https://github.com/Illumina/strelka 
-	Control-FREEC: http://boevalab.inf.ethz.ch/FREEC/ 
-	ANNOVAR: https://annovar.openbioinformatics.org/en/latest/
-	deconstructSigs: https://github.com/raerose01/deconstructSigs





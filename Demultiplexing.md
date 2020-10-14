# DEMULTIPLEX STEPS

# SYNPOSIS

```
# on the cluster

# set dirs & fix sample sheet
PROJ=150101___Combo_HSQ_XXX
RUN_DIR=/ifs/data/sequence/Illumina/production/${PROJ}
BASE_CALLS_DIR=${RUN_DIR}/Data/Intensities/BaseCalls
/ifs/data/sequence/share/GTC/internal/fix-sample-sheet.sh $PROJ

# set settings if needed, example settings:
/local/apps/bcl2fastq/1.8.4/bin/configureBclToFastq.pl --fastq-cluster-count 0 \
--input-dir ${BASE_CALLS_DIR} --output-dir ${BASE_CALLS_DIR}/Unaligned \
--mismatches 1 \
--use-bases-mask y*,i6n*,n*,y*

# run demultiplexer
/ifs/data/sequence/share/GTC/internal/demultiplex.sh $PROJ
```

For bcl2fastq 2 (bcl2fastq 2 needs a different sample sheet, HiSeq 4000 requires 2.17+, NovaSeq requires 2.20+):
```
# define project and fix sample sheet
PROJ=150101___Combo_HSQ_XXX
RUN_DIR=/ifs/data/sequence/Illumina/production/${PROJ}
/ifs/data/sequence/share/GTC/internal/fix-sample-sheet.sh $PROJ

# run demultiplexer (takes mismatches and bases-mask)
/ifs/data/sequence/share/GTC/internal/demultiplex.217.sh $PROJ --use-bases-mask X --barcode-mismatches X ...
# paired-end dual index run example
/ifs/data/sequence/share/GTC/internal/demultiplex.217.sh $PROJ --use-bases-mask y*,i6n*,n*,y*
```

After demultiplexing completes successfully:
```
# copy the results
/ifs/data/sequence/share/GTC/internal/demultiplex-copy.sh $PROJ /ifs/data/sequence/results/<etc>

# copy the results with an optional filter argument
# for example, add "_LOO1_" to copy only lane 1 files
/ifs/data/sequence/share/GTC/internal/demultiplex-copy.sh $PROJ /ifs/data/sequence/results/<etc> _L001_

# checksum
qsub -j y -N checksum.generate /ifs/home/ep599/scripts/checksums.sh --generate --directory=${RUN_DIR}

# update the log
/ifs/data/sequence/share/GTC/internal/run_log.sh 
```

After demultiplexing:
```
# locally..
open /Volumes/Groups/ocs-users-01/Cores/GTC\ -\ Genomics\ Technology\ Core/GTC\ Personnel\ Shared\ folder/ILLUMINA/demultiplex_stats/Demult_status_2015-08-03
```

Shared drive (not phoenix):
```
smb://shares.nyumc.org/Groups/ocs-users-01/Cores/GTC - Genomics Technology Core/GTC Personnel Shared folder
```

Shared demultiplexing stats sheet:
```
/Volumes/GTC\ Personnel\ Shared\ folder/ILLUMINA/demultiplex_stats/Demult_status_2016.csv
```

Shared sample sheets for demultiplexing (client-submitted sheets)
```
/Volumes/GTC\ Personnel\ Shared\ folder/ILLUMINA/SEQUENCING
```

**Sending results to the client**
After the data has been demultiplexed, it should be sent to the client who requested it in an email. The email should look like this:

---

> To: Yolande@nyumc.org

> Cc: Demultiplexing@nyumc.org

> Subject: Sequencing results for Combo_HSQ_144, Lane 2, Lehmann lab, fly WGS sample

> Hi Yolande,

> Your sequencing results can be found here:

> https://genome.med.nyu.edu/results/lehmannlab/2016-01-27/fastq/

> Let me know if you have any questions. 

> Thanks,

> Stephen Kelly

> Genome Technology Center (GTC)
> NYU Langone Medical Center
> This shared resource is partially supported by the Cancer Center Support Grant, P30CA016087, at the Laura and Isaac Perlmutter Cancer Center. Please acknowledge this grant in all publications resulting from the use of this facility. Additionally, all publications resulting from the use of this facility are required to abide by the NIH Public Access Policy and be deposited into PubMed Central.

> Please download all transmitted data immediately for storage in a safe location; URL's for data access may eventually expire. 

---

Important email notes:

- Results should be sent to the lab member that requested the sequencing, not the PI in charge of the lab ( e.g. Yolande, not Dr. Lehmann).

- Make sure to Cc the Demultiplexing email group.

- The Subject field should contain the exact name of the run (e.g. 'Combo_HSQ_144', not 'Combo HSQ 144'), Lane number if applicable (combo runs only), the lab which the person who requested sequencing belongs to (e.g. Lehmann lab) or the if they are external the institution they are a part of (e.g. MSKCC), and the type of experiment the sequencing samples were from (e.g. fly WGS sample, ChIP-Seq, RNA-Seq, etc.).

- Include the http link to the lab's results directory; https://genome.med.nyu.edu/results/ for internal NYU labs, and https://genome.med.nyu.edu/results/external/ for external non-NYU institutions.

- Make sure to include the GTC citation and disclaimer about data access as shown in the example.

- If the client needs access to the lab's results directory, forward the email chain to #hpc_admins@nyumc.org and include a Cc for the lab's PI, asking the PI if the requester can have access to the lab directory (all results in the directory or just the run in question) and asking the HPC Admins to grant permissions as per the PI's approval.

---

## 0. BaseSpace and Background Info

Check the run's information in [BaseSpace](https://basespace.illumina.com/runs). Check the Run Summary, take note of how many reads there are. You can also check some of the data under the Run Summary. The 'Density (K/mm2)' values should be ~500 or higher, and the 'Cluster PF (%)' values should be as close to 100% + as possible. 

---

| Types of read |    Abbreviation   |       Notes          |
|----------------|-------------|-----------------------|
| Paired-end            |  PE | two non-index reads   |
| Single-read             |  SR | one non-index read    |
| Index             |  I       | contains the barcodes, typically shorter (fewer cycles), around 6 to 12 base pairs long; BaseSpace may report this as 7 to 13bp|   |   |

Some more information can also be found in the RunInfo.xml file under the Files tab in BaseSpace. This is a good place to get the project ID code. For example:

```
>     Kellogg_HSQ_1 Files / RunInfo.xml 

  <Run Id="150911_SN734_0532_BHF2NYADXX_Kellogg_HSQ_1" Number="532">
    <Flowcell>HF2NYADXX</Flowcell>
    <Instrument>SN734</Instrument>
    <Date>150911</Date>
    <Reads>
      <Read Number="1" NumCycles="151" IsIndexedRead="N" />
      <Read Number="2" NumCycles="9" IsIndexedRead="Y" />
      <Read Number="3" NumCycles="9" IsIndexedRead="Y" />
      <Read Number="4" NumCycles="151" IsIndexedRead="N" />
    </Reads>
```   

The Project ID here is '150911_SN734_0532_BHF2NYADXX_Kellogg_HSQ_1'. This will also tell you which reads are indexes (IsIndexedRead="Y") and how many total reads there are. This is a Paired End 150bp run with dual 8bp indexes. An extra single base is added/reported (151 vs 150); you can ignore this. 

How to read the project ID:

`150929_D00372_0330_BC6P26ANXX_Combo_HSQ_103`

- `150929` is the date, 2015-09-29

- `Combo` = Combo run; multiple different sequencing samples per plate

- `HSQ` = HiSeq

- `103` = Combo #103

Additionally...

`150911_SN734_0532_BHF2NYADXX_Kellogg_HSQ_1`

- `Kellogg` = Kellogg lab

`150918_M00595_0169_000000000-AJ108`

- notice the lack of a lab name or sequencing type; runs with these types of names are usually MiSeq

## 1. Set Directories

Project directories to be used by the demultiplexer must be defined. This and all other steps commands listed in this document are run in the bash console on the hpc cluster. 

```
PROJ=150101___Combo_HSQ_XXX
PROJ_DIR=/ifs/data/sequence/Illumina/production/${PROJ}
BASE_CALLS_DIR=${PROJ_DIR}/Data/Intensities/BaseCalls
/ifs/data/sequence/share/GTC/internal/fix-sample-sheet.sh $PROJ # don't forget this really important
```

## 2. Sample Sheet

Fix the sample sheets with this command:

`/ifs/data/sequence/share/GTC/internal/fix-sample-sheet.sh $PROJ`

Don't forget this its really important!!!

* For Blaser style runs, you can ignore the SampleSheet. 

Each project has a sample sheet, with information that is used by the demultiplexer. Check the sample sheet to make sure it is in the correct format. The file path for the sample sheet should look like this: 

`ifs/data/sequence/Illumina/production/<ProjectID>/Data/Intensities/BaseCalls/SampleSheet.csv`
 
Don't get confused and use SampleSheet.csv files found in other directories.  

Occasionally, you will have to re-create or edit the sample sheet. The SampleSheet.csv should follow this format:

FCID | Lane | SampleID | SampleRef | Index | Description | Control | Recipe | Operator | SampleProject
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
C7FCLANXX | 1 | CRBLM_f_G |  | TCCTGAGC-TATCCTCT |  | N |  | PZ | 150908-A
C7FCLANXX | 1 | GLIA1 |  | CGTACTAG-TATCCTCT |  | N |  | PZ | 150908-A

 
Make sure to check this before starting work on a run. Only include the lanes that have same length barcodes. 

If you need to generate a new sample sheet, you can get started quickly by running this command in the terminal, then copy/pasting the output into Excel. Save the file as a .csv, and input your data.



```
echo -e "FCID\tLane\tSampleID\tSampleRef\tIndex\tDescription\tControl\tRecipe\tOperator\tSampleProject"
```

Make sure that there are no extra columns or rows in the sample sheet or it will break the demultiplexing script.

Make sure that all of the Indexes are of the same length. If there are indexes of multiple lengths present, you will need to separate them into two or more separate sample sheets, each with only Indexes of one length. Then, run the demultiplexer for each one, with the filename "SampleSheet.csv". Indexes of "AAAAAAA" are placeholder 'fake' indexes, used to denote samples with index lengths that do not match the rest. These need to be separated into their own sample sheet, with the correct indexes (look these up, most likely supplied by Paul or Pete in the shared drive) and other information for the samples. 

If there are issues and you need to look up more information on the run such as sample names and barcodes/indexes, then check the lab's sample sheet listed on the shared directory. 

For example; 
`smb://shares.nyumc.org/Groups/ocs-users-01/Cores/GTC - Genomics Technology Core/GTC Personnel Shared folder/ILLUMINA/SEQUENCING/Kellogg_Danforth/kellogg_HSQ1_sample sheet.xlsx`

SampleID cannot contain . or special characters, only alphanumeric and _ or -, so make sure to fix these in the sheet

### 2.5. Check the Index Length

Barcodes come in a few different lengths

| Length       | Notes            |
|--------------|------------------|
| 6            |                  |
| 8            |                  |
| 12           | Blaser style run |
| double index |  XXXXXXXX-XXXXXXXX                |

Sometimes the lengths listed in the RunInfo.xml and on BaseSpace will include one extra base pair (e.g. index length 7 = 6bp, 9 = 8bp)

Remember to ignore the sample sheet for Blaser style runs

### 2.6. More Notes About Sample Sheets

Using CyberDuck to navigate to the location of the SampleSheet.csv, you can quick-look at the sheet by highlighting it (single click) and pressing <Space>. You can open the sheet for editing by double clicking it; usually it will open in Excel by default. When editing files hosted on the server in this way, especially in Excel, you should try to make your changes quickly and save often, since the network connection can get dropped easily without alerting you. If this happens, Excel will still appear to save the file as normal, but the save location will have been switched to a temporary folder on your local machine, not on the server. It is a good idea to keep Refreshing CyberDuck and previewing the file there while you make changes to be sure that the changes are actually making their way back to the server. Before you finally close Excel after making changes to the file, it may also be good to copy the entire file contents locally in case something horrible happens and the Duck eats your file. Bad sample sheets can cause lots of demultiplexer problems.

## 3. Set Demultiplexer Settings

Adjust the demultiplexer settings - not always necessary.


If different lanes have different length barcodes or if this is a special case
compare the sample sheet with run info from BaseSpace (Run Summary, Overview).
If sample sheet doesn't match the BaseSpace info, then need to set parameters
maybe

If the sample sheet has all the correct barcodes and there are no changes to make to it, then you don't need to set any parameters.

check BaseSpace to figure out which of the following apply
BaseSpace lists the number of runs, as seen in the Overview and Run Summary tabs
Reads with (I) next to them are index reads, don't count for determining single or paired end read
the number of non-Index reads will show if the run was Single Read (SR) or Paired End (PE)
the number of Index reads will show if it used single or dual indexes

demultiplex.sh uses this default configuration unless other arguments are specified

```
/local/apps/bcl2fastq/1.8.4/bin/configureBclToFastq.pl --fastq-cluster-count 0 \
--input-dir ${BASE_CALLS_DIR} --output-dir ${BASE_CALLS_DIR}/Unaligned \
--mismatches 1
# don't need to specify the read details if barcodes are the same length
```

### Demultiplexer settings arguments
```
/local/apps/bcl2fastq/1.8.4/bin/configureBclToFastq.pl
```

```
--mismatches 1
```
For some reads, might need to set this to 0

```
--use-bases-mask 
```
describes each read, need to pass read information here with numbers (cycles), letters (type of read; y = normal, n = ignore , i = index)
y* = normal read, entire length
i6n* = index read for 6 bases, then ignore entire rest of read
i8n* = index read for 8bp, then ignore the entire rest of the read
n* = ignore entire read length



additional parameters to add in case of missing files (the error log will tell you)
```
--ignore-missing-control --ignore-missing-stats --ignore-missing-bcl \
```


if something goes wrong with demultiplexing make sure to delete the Unaligned directory before running the demultiplexer again. For example, if you try to run the demultiplexer with incorrect settings, or set the settings incorrectly, the Unaligned directory will need to be deleted. The following terminal command can be used, or you can use CyberDuck. 
```
# rm -rfv ${BASE_CALLS_DIR}/Unaligned # DONT SCREW THIS UP!
# always be super careful with rm
```

### Examples for Special Cases



PE run with dual index read, but the samples have single 6bp (TruSeq) barcodes
```
/local/apps/bcl2fastq/1.8.4/bin/configureBclToFastq.pl --fastq-cluster-count 0 \
--input-dir ${BASE_CALLS_DIR} --output-dir ${BASE_CALLS_DIR}/Unaligned \
--mismatches 1 \
--use-bases-mask y*,i6n*,n*,y*
```

PE run with dual index read, but the samples don’t have barcodes
```
/local/apps/bcl2fastq/1.8.4/bin/configureBclToFastq.pl --fastq-cluster-count 0 \
--input-dir ${BASE_CALLS_DIR} --output-dir ${BASE_CALLS_DIR}/Unaligned \
--mismatches 1 \
--use-bases-mask y*,n*,n*,y*
```

PE run with dual 8bp (Nextera) index read
```
/local/apps/bcl2fastq/1.8.4/bin/configureBclToFastq.pl --fastq-cluster-count 0 \
--input-dir ${BASE_CALLS_DIR} --output-dir ${BASE_CALLS_DIR}/Unaligned \
--mismatches 1 \
--use-bases-mask y*,i8n*,i8n*,y*
```

SR run with dual index read, but the samples have single 6bp (TruSeq) barcodes
```
/local/apps/bcl2fastq/1.8.4/bin/configureBclToFastq.pl --fastq-cluster-count 0 \
--input-dir ${BASE_CALLS_DIR} --output-dir ${BASE_CALLS_DIR}/Unaligned \
--mismatches 1 \
--use-bases-mask y*,i6n*,n*
```

SR run with single index read, but the samples have single 6bp (TruSeq) barcodes
```
/local/apps/bcl2fastq/1.8.4/bin/configureBclToFastq.pl --fastq-cluster-count 0 \
--input-dir ${BASE_CALLS_DIR} --output-dir ${BASE_CALLS_DIR}/Unaligned \
--mismatches 1 \
--use-bases-mask y*,i6n*
```


if the barcodes are too similar, you may need to rerun without mismatches
```
/local/apps/bcl2fastq/1.8.4/bin/configureBclToFastq.pl --fastq-cluster-count 0 \
--input-dir ${BASE_CALLS_DIR} --output-dir ${BASE_CALLS_DIR}/Unaligned \
--mismatches 0
```

Blaser style (usually a  MiSeq run with 12bp index read)
for microbiomics projects because QIIME does its own demultiplexing
need to ignore the sample sheet and generate a separate index read
```
mv -v ${BASE_CALLS_DIR}/SampleSheet.csv ${BASE_CALLS_DIR}/SampleSheet.0.csv
/local/apps/bcl2fastq/1.8.4/bin/configureBclToFastq.pl --fastq-cluster-count 0 \
--input-dir ${BASE_CALLS_DIR} --output-dir ${BASE_CALLS_DIR}/Unaligned \
--use-bases-mask y*,y*,y*
```

Shannon/Maria (Aifantis Lab) style  
using internal barcodes (no separate index read)  
can be modified for other projects with internal barcodes  
```
/local/apps/bcl2fastq/1.8.4/bin/configureBclToFastq.pl --fastq-cluster-count 0 \
--input-dir ${BASE_CALLS_DIR} --output-dir ${BASE_CALLS_DIR}/Unaligned \
--mismatches 0 \
--use-bases-mask y41i5n*
```

Bea 4C (Aifantis Lab) style  
using internal barcodes (no separate index read)  
can be modified for other projects with internal barcodes  
```
/local/apps/bcl2fastq/1.8.4/bin/configureBclToFastq.pl --fastq-cluster-count 0 \
--input-dir ${BASE_CALLS_DIR} --output-dir ${BASE_CALLS_DIR}/Unaligned \
--mismatches 1 \
--use-bases-mask i6y*,n*
```

Fluidigm 800 cell chip

for a SINGLE READ run:

```
/local/apps/bcl2fastq/1.8.4/bin/configureBclToFastq.pl --fastq-cluster-count 0 \
--input-dir ${BASE_CALLS_DIR} --output-dir ${BASE_CALLS_DIR}/Unaligned \
--mismatches 1,0 \
--use-bases-mask i6n*,i8n*,y*
```

for a DUAL READ run:
```
/local/apps/bcl2fastq/1.8.4/bin/configureBclToFastq.pl --fastq-cluster-count 0 \
--input-dir ${BASE_CALLS_DIR} --output-dir ${BASE_CALLS_DIR}/Unaligned \
--mismatches 1,0 \
--use-bases-mask i6n*,i8n*,n*,y*

```

10X de novo genome assembly.  
Generate sample sheet: http://support.10xgenomics.com/de-novo-assembly/software/pipelines/latest/using/bcl2fastq-direct  
Demultiplex:
```
/ifs/data/sequence/share/GTC/internal/demultiplex.217.sh $PROJ --use-bases-mask y*,i8n*,n*,y* --create-fastq-for-index-reads --minimum-trimmed-read-length 8 --mask-short-adapter-reads 8
```

10X single cell RNA-seq.  
Generate sample sheet: http://support.10xgenomics.com/single-cell/software/pipelines/latest/using/bcl2fastq-direct  
Demultiplex Single Cell 3' v1 (i7 and i5 index):
```
/ifs/data/sequence/share/GTC/internal/demultiplex.217.sh $PROJ --use-bases-mask y98n*,y14n*,i8n*,y10n* --create-fastq-for-index-reads --minimum-trimmed-read-length 8 --mask-short-adapter-reads 8
```
Demultiplex Single Cell 3' v2 (i7 index, cell barcode and UMI in R1):
```
/ifs/data/sequence/share/GTC/internal/demultiplex.217.sh $PROJ --use-bases-mask y26n*,i8n*,n*,y98n* --create-fastq-for-index-reads --minimum-trimmed-read-length 8 --mask-short-adapter-reads 8
```
10X Single Cell requires additional steps: https://github.com/NYU-BFX/protocols/wiki/Demultiplexing-Extra


## 4. Run Demultiplexer

Now that options are set (if applicable, as above), run the demultiplex.sh script
```
/ifs/data/sequence/share/GTC/internal/demultiplex.sh $PROJ
```

## 4.5. Make Sure the Demultiplexer is Running

Make sure that the demultiplexer is actually running and outputting data. 

Check qstat to make sure the job is running

```
watch qstat
```

Check data output, you can use CyberDuck to view the contents of these sub-folders, refresh often to see updates to files and file sizes.

```
/ifs/data/sequence/Illumina/xxxxxPROJECT_IDxxxxxx/Data/Intensities/BaseCalls/Unaligned/Project_xxxxxx/Sample_xxxx/
```

With a lot of samples, it might take a minute for them to start appearing. 

### ISSUES - If It Breaks...

Sometimes the demultiplexer will break. Check qstat; if its empty but the demultiplexer still appears to be running, end the process and check the log files in your home directory on the cluster.

```
/ifs/home/user/bcl2fastq_make.e8622309 # this one is the error log for the job
/ifs/home/user/bcl2fastq_make.o8622309 # this one is the output log for the job
```

Search the error log for "error", and read the lines immediately surrounding it to try to get an idea of what went wrong. In terminal you can search for the errors like this 

```
cat bcl2fastq_make.e1370630 | grep -i "error"

```

An error might looks like this:

```
[2015-10-06 10:12:36] [node011] [Temp/L004_R2_demux_summary.xml]  make: *** [Temp/L003_R1_demux_summary.xml] Error 1
BarcodeTranslationTable::insertBarcode:CAGACC /ifs/data/sequence/Illumina/production/150929_D00372_0330_BC6P26ANXX_Combo_HSQ_103/Data/Intensities/BaseCalls/Unaligned/Project_150924-B/Sample_63B_RFPSCK
```

In this error, note the referrence to `BarcodeTranslationTable`. This suggests that there might be a problem with mismatched barcodes, and you should try re-running the demultiplexer with `--mismatches 0` as the setting instead.

Another issue that has been encountered looks like this:


```
[2015-10-20 15:15:12] [node058] [Temp/L007_R1_demux_summary.xml]  std::exception::what: Failed to read number of clusters from /ifs/data/sequence/Illumina/production/151012_D00595_0128_AC7PGWANXX_Combo_HSQ_104/Data/Intensities/BaseCalls/L007/C92.1/s_7_1103.bcl.gz
[2015-10-20 15:15:12] [node058] [Temp/L007_R1_demux_summary.xml]  : Failed to read number of clusters from /ifs/data/sequence/Illumina/production/151012_D00595_0128_AC7PGWANXX_Combo_HSQ_104/Data/Intensities/BaseCalls/L007/C92.1/s_7_1103.bcl.gz
make: *** [Temp/L007_R1_demux_summary.xml] Error 1
```

In this case, one of the .bcl files from the original data in Productions was empty. To solve this problem, the ` --ignore-missing-bcl ` option was included in the demultiplex setup arguments, like so:

```
/local/apps/bcl2fastq/1.8.4/bin/configureBclToFastq.pl --fastq-cluster-count 0 \
--input-dir ${BASE_CALLS_DIR} --output-dir ${BASE_CALLS_DIR}/Unaligned \
--mismatches 0 \
--ignore-missing-bcl \
--use-bases-mask y*,i6n*,y*
```

If you get an error saying something about the barcode being too short, even though the sample sheet has it listed as the correct length, check BaseSpace information to see if an extra base was included or not in the index read. For example, an 8bp index may have a 9bp index read listed in BaseSpace, and in the RunInfo.xml. The BclToFastq program likes to have the extra base included, so you might need to include configureBclToFastq.pl settings for the exact barcode length to force it to continue. 

## 5. Prepare To Copy Results

prepare to copy the FASTQs to the results directory   
Before copying data from the Productions directory to the Results directory, check the .htm sheet for the files to see the stats and make sure everything worked. The file should be located somewhere like here:

```
sftp://phoenix.med.nyu.edu/ifs/data/sequence/Illumina/production/150925_D00372_0327_AC6P1RANXX_Kapa_HSQ_4/Data/Intensities/BaseCalls/Unaligned/Basecall_Stats_C6P1RANXX/Demultiplex_Stats.htm
```

check the existing lab directory structure first but don't add directories  
new runs will be added to the lab dir in the same format as previous runs  
https://genome.med.nyu.edu/results/<lab> or /ifs/data/sequence/results/<lab>

For example, if this is your Project directory:

```

```

## 6. Copy Results

copy to the results directory  
may need to be done separately for each lab  
need to specify the entire output directory in the same format as the rest of the lab, but the directories do not need to exist yet when you run the script  
The results directory should be named after the date in the Project ID (when the run was started)  
```
/ifs/data/sequence/share/GTC/internal/demultiplex-copy.sh $PROJ /ifs/data/sequence/results/<etc>
```


## 7. Make Sure The Results Copied Correctly

Check that the copied files look as expected
examples:
for a PE run, there should be R1 and R2 files of similar sizes
for a Blaser style run, there should be similar size R1 and R3 files and a much smaller R2 file

```
ls -lh /ifs/data/sequence/results/<etc>
```


## 7.5. Email the Researcher

Send and email to the researcher(s) to notify them of the sequencing results. Be sure to CC the entire GTC team (Adriana, Igor, Tenzin, Betul, Stephen, Christian) and Paul or Pete depending on which did the sequencing. Include the https link to the results, e.g. <https://genome.med.nyu.edu/results/carrolllab/*date*/fastq/>

- If you don't have the client's email address, try searching the Outlook address book. Also try searching Google for `<client name> <PI name/lab name> lab <institution> ` e.g. `Geraldine Smith lab NYU`. Also search for the client's name among your emails, as someone else may have emailed them in the past. Otherwise, ask Pete or Paul if they have the contact information.


## 8. Generate MD5 checksum

If all lanes have been demultiplexed successfully, generate checksums for the entire run
there is no need to wait for this to finish

```
qsub -j y -N checksum.generate /ifs/home/ep599/scripts/checksums.sh --generate --directory=${PROJ_DIR}
```


## 9. Update The GTC Log

Update the list of completed runs. Look for the most recent workbook. It will be on the shared drive, somewhere around here:

```
# in the local terminal on your computer (OS X)
open /Volumes/Groups/ocs-users-01/Cores/GTC\ -\ Genomics\ Technology\ Core/GTC\ Personnel\ Shared\ folder/ILLUMINA/demultiplex_stats/Demult_status_2015-08-03
```

Also, pending more updates to this script, you can also run this as well:

```
/ifs/data/sequence/share/GTC/internal/run_log.sh 
```

This information can be used to update the log.

## NOTES

- To get reverse compliments for your barcodes, paste the list of them into this website: http://arep.med.harvard.edu/cgi-bin/adnan/revcomp.pl

- If you forget which project you are working on in a given `bash` window, you can run this:

```
set | grep PROJ

# example output
> PROJ=150929_D00372_0330_BC6P26ANXX_Combo_HSQ_103
> PROJ_DIR=/ifs/data/sequence/Illumina/production/150929_D00372_0330_BC6P26ANXX_Combo_HSQ_103

```

- Check the undetermined reads' indexes

```
zcat $BASE_CALLS_DIR/Unaligned/Undetermined_indices/Sample_lane1/lane1_Undetermined_L001_R1_001.fastq.gz | head -400000 | grep '^@HWI' | cut -d : -f 10 | sort | uniq -c | sort -nr | head -20
```

for old HiSeq use this instead

```
zcat $BASE_CALLS_DIR/Unaligned/Undetermined_indices/Sample_lane1/lane1_Undetermined_L001_R1_001.fastq.gz | head -400000 | grep '^@H' | cut -d : -f 10 | sort | uniq -c | sort -nr | head -20

```

Here is a version that is easier to manipulate for your specific lane!

```
Lane="1" # lane number goes here

# for HiSeq use this:
zcat $BASE_CALLS_DIR/Unaligned/Undetermined_indices/Sample_lane${Lane}/lane${Lane}_Undetermined_L00${Lane}_R1_001.fastq.gz | head -400000 | grep '^@HWI' | cut -d : -f 10 | sort | uniq -c | sort -nr | head -20

# for MiSeq try this:
zcat $BASE_CALLS_DIR/Unaligned/Undetermined_indices/Sample_lane${Lane}/lane${Lane}_Undetermined_L00${Lane}_R1_001.fastq.gz | head -400000 | grep '^@MISEQ02' | cut -d : -f 10 | sort | uniq -c | sort -nr | head -20

# here is another version of the MiSeq one, in case the above one doesn't work (changed the grep search pattern), also this one will ouput ONLY the barcodes, which can be easily copy/pasted elsewhere (e.g. http://arep.med.harvard.edu/labgc/adnan/projects/Utilities/revcomp.html)

zcat $BASE_CALLS_DIR/Unaligned/Undetermined_indices/Sample_lane${Lane}/lane${Lane}_Undetermined_L00${Lane}_R1_001.fastq.gz | head -400000 | grep '^@MISEQ' | cut -d : -f 10 | sort | uniq -c | sort -nr | head -20 | sed -e 's/ *//' -e 's/ /\t/' -e "s/'//" -e 's/ //' | cut -f2



```

---

### Variable Length Barcodes

As popularized by the Reinberg and Dynlacht labs.  

Run standard demultiplexing without barcodes. That generates a single FASTQ for each lane. Copy to the proper results directory.  

Create a tab-delimited file `barcodes.txt` like this:
```
VLB1	AT
VLB2	CAT
VLB3	GCAT
VLB4	TGCAT
```

Run from the directory where the FASTQs and barcodes.txt are:
```
fastq-multx -b -m 0 \
barcodes.txt \
X_NoIndex_L001_R1_001.fastq.gz \
-o X.%.fastq.gz
```
`X` is the sample name from the original sample sheet and `%` will be replaced by the sample names from `barcodes.txt`.  


An example can be found in: `/ifs/data/sequence/results/dynlachtlab/2013-runs/20130809-1/`

---

### Transfer to an FTP Server

Epigentek often requests that we transfer the demultiplexed data to their servers ourselves. Here are the steps to take to do it.

- __NOTE:__ You will want to run this in `screen` because if your session ends while the transfer is in progress it will break and you'll have to do it again

First, change to their results directory

```
cd /ifs/data/sequence/results/external/epigentek/
```

Log into the server with the username & password they gave us (ask someone if you dont know it)

```
ncftp -u username -p password -P 2121 cloud.epigentek.com
```

Upload the directory, where the date below is the name of the folder to be uploaded

```
put -R 2016-01-29/
```

---

### Some useful Excel tips:

- use the 'CONCATENATE' function to  splice together dual indexs, like this: `=CONCATENATE(B3,"-",A3)` . Note that often the second index listed on the MSQ sample sheet must go first. 

- use Paste Special > Values only to easily copy/paste items into Sample Sheets; no formatting is allowed in .CSV files

- Excel does not always play nice with files hosted on the server; avoid headaches by saving the file locally first, then copy the finished file back to the server. 

- Double click the small square in the bottom right corner of the selected cell to auto-fill down a column. Multiple neighboring cells can be selected and auto-filled this way to quickly fill in a Sample Sheet with repeated values. 

---

### Downloading Results in Bulk

> If you can use the terminal, you can use wget to download results (external only):  
> wget -r --no-parent --no-check-certificate https://genome.med.nyu.edu/results/external...
> 
> If you use Chrome, you can download an extension that will download all links on a webpage:  
> https://chrome.google.com/webstore/detail/chrono-download-manager/mciiogijehkdemklbdcbfkefimifhecn?hl=en  
> There is a similar one for Firefox:  
> https://addons.mozilla.org/en-US/firefox/addon/downthemall/  

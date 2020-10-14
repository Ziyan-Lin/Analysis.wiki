Sometimes demultiplexing involves an extra step (or two or more).

# 10X Single Cell RNA-Seq (Cell Ranger)

Create a cellranger directory (for example, next to the FASTQ directory in run results) and navigate to it.

Set a variable for the FASTQ directory, which might be just:
```sh
fastq_dir="../fastq"
```

Check that the directory is correct and the right files are there:
```sh
ls $fastq_dir 
```

Get the sample names based on the FASTQ files:
```sh
ls -1 $fastq_dir | grep ".fastq.gz" | perl -pe 's/_S\d+_L00.*//' | sort | uniq
```

Set sample name (manually for each sample just to be safe):
```sh
sample="foo"
```

Submit Cell Ranger job (for one sample at a time):
```sh
# phoenix
qsub -q all.q -m ae -b y -j y -cwd -pe threaded 8-16 -hard -l mem_free=128G -l mem_token=8G \
-N cellranger-${sample} -M ${USER}@nyumc.org \
bash /ifs/data/sequence/share/GTC/internal/10x-cellranger-count.sh mm10 $sample $fastq_dir
# big purple
sbatch --time=48:00:00 --job-name=cellranger-${sample} --mail-user=${USER}@nyumc.org --mail-type=FAIL,END \
--ntasks=1 --cpus-per-task=17 --mem=128G --export=NONE \
/gpfs/data/sequence/share/GTC/internal/10x-cellranger-count.sh mm10 $sample $fastq_dir
```
The genome is mm10 in this example. Change to hg38 or hg19 if needed.

Check job log file to make sure there were no errors and everything is hopefully running smoothly:
```sh
# phoenix
grep -i "err" cellranger*
# big purple
grep -i "err" slurm*
```

Check `summary.html` file for each sample.

Run `cellranger aggr` to combine multiple samples.

In the same directory, first create `cellranger aggr` sample sheet (`aggr-libraries.csv`):
```sh
echo "library_id,molecule_h5" > aggr-libraries.csv
for molh5 in $(ls -1 ./count-*/outs/molecule_info.h5 | LC_ALL=C sort) ; do
lib=$(echo $molh5 | sed 's/.*\/count-//' | sed 's/\/outs.*//')
echo -e "$lib \t $molh5"
echo "${lib},${molh5}" >> aggr-libraries.csv
done
```

Run `cellranger aggr` (should be much faster than the previous step):
```sh
# phoenix
qsub -q all.q -m ae -b y -j y -cwd -N cellranger-aggr -M ${USER}@nyumc.org \
bash /ifs/data/sequence/share/GTC/internal/10x-cellranger-aggr.sh aggr-libraries.csv
# big purple
sbatch --time=12:00:00 --job-name=cellranger-aggr --mail-user=${USER}@nyumc.org --mail-type=FAIL,END \
--ntasks=1 --cpus-per-task=8 --mem=128G --export=NONE \
/gpfs/data/sequence/share/GTC/internal/10x-cellranger-aggr.sh aggr-libraries.csv
```

Example run (two samples): https://genome.med.nyu.edu/results/koralovlab/2016-10-19/

Cell Ranger documentation: http://support.10xgenomics.com/single-cell/software/pipelines/latest/what-is-cell-ranger

Understanding output: https://support.10xgenomics.com/single-cell/software/pipelines/latest/output/overview

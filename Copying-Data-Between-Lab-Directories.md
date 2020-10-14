# archiving runs from production on HPC Isilon to MCIT storage

## login to the server with both drives mounted
Login to `hpc-vm0` (requires separate permissions from HPC):
```
ssh ${USER}@hpc-vm0.med.nyu.edu
```

## check progress
Check current storage usage 
```
df -h /ifs/data/sequence/Illumina/production
df -h /mcit/gtc-archive
```

Example output of `df -h` command:
```
Filesystem            Size  Used Avail Use% Mounted on
nfs.hpc-data.nyumc.org:/ifs/data
                       33T   30T  3.1T  91% /ifs/data
```
This shows that the quota is 33 TB and 30 TB are currently used. As you archive, the usage on `/ifs/` should decrease and the usage on `/mcit/` should increase.

## launch archive script
Launch archive script
```
/ifs/data/sequence/share/GTC/internal/archive-production.sh
```

## check progress
Check if it's running (should see multiple `rsync` processes going for a few hours):
```
top -u $USER
```
The process runs in `screen`, so don't worry if you lose connection or log out.

## repeat
The archive script runs runs in batches to prevent overloading the server. Once the current batch is finished (no more active `rsync` processes), run again to archive any remaining runs.

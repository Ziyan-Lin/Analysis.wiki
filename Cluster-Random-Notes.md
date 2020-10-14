# jobs/qsub

cluster user guide:  
<https://genome.nyumc.org/hpcf/wiki/Manual:Cluster_User_Guide>

to qlogin to a specific node:
```
qlogin -q all.q@node0XX.cm.cluster
```

see load on all nodes:
```
qstat -f
```

or

```
qstat -g c
```

see top users with number of jobs (not threads) for each:
```
qstat -u \* | awk '{print $4,$5}' | sort | uniq -c | sort -nr | grep r$
```

see the number of slots (threads) in use on the cluster:
```
qstat -f | grep -Ev '^-' | grep '@' | cut -d '/' -f2 | awk '{sum+=$1} END {print sum}'

```

a better way to see the number of slots in use on the cluster:
```bash
qstat -f | grep 'BIP' | sed -e 's|^.*BIP[[:space:]].*/\([[:digit:]].*/[[:digit:]]*\).*$|\1|g' -e 's|/|\t|g' | awk '{ sum1 += $1; sum2 += $2 } END { print sum1, "/", sum2, "cores in use"; }'
```

delete a range of jobs:
```
qdel `seq 10001 10009`
```

delete all running jobs:
```
qstat | grep "0" | cut -d " " -f 1 | xargs -n1 qdel
```

See how many slots you are currently using:

```
qstat | tail -n +3 | grep -v qw | awk '{ sum+=$9} END {print sum}'
```

A better way to see the number of slots you are using on the cluster
```bash
qstat -f | grep "$(whoami)" | tr -s ' ' | sed 's|.$||' | sed -e 's|\([0-9]*\)$|\1|' | tr ' ' '@' | sed -e 's|^.*@\([0-9]*\)$|\1|g' | awk '{sum += $1} END {print sum, "cores in use"}'
```

If your job gets status 'Eqw' then something broke, you can run this command to see what the error is:

```
qstat -j <job ID number> | grep -A 1 -B 1 error

```


Here is some stuff on qsub that might help your scripts. This is an example qsub command:

```
qsub -q all.q -wd $OutDir -o :${OutDir}/ -e :${OutDir}/ -pe threaded 32 "$Script_for_submission" "${OutDir}" "${Input_File}" 
```

Arguments for the command:

`-q all.q` : this specifies which nodes to use, 'all.q' is for regular nodes, 'gpu.q' is for the GPU nodes, 'highmem.q' is the High Memory node; without this argument, any node will be used, for a list of all the nodes type `qstat –f`

`-wd $OutDir` : this specifies the working directory to be used during the completion of the script, so you don't need to 'cd' into a directory from within the script

`-o :${OutDir}/` ,  `-e :${OutDir}/` : this tells qsub where to place the log files for the standard out and standard error streams from the script ; unless specified, the default is your home directory ; note the trailing '/' here, and the leading ':', these are both necessary

`-pe threaded 32` : this specifies how many CPU cores ('slots') to reserve for the script. You can also set a range such as '8-32'. Note that more threads are not always better since not all programs utilize multi-threads effectively, there may be diminishing returns past a certain number of threads, and the task may get bottlenecked by other factors such as memory availability from competing jobs or disk activity (thanks Igor).

As usual, you can find more available options in the manual (type 'man qsub' in the terminal on phoenix).

***

# permissions

make directory with all contents world-readable (X adds x to directories so they can be listed):
```
chmod -Rv a+rX ./dir/
```

GTC-related user groups on phoenix:
```
illupro
illuarch
secshare
results
hpchic
```

GTC-related directories:
```
/ifs/data/sequence/Illumina/production
/ifs/data/sequence/results
/ifs/data/sequence/share/GTC
```

***

# install locally on the cluster (no sudo)

using pip:
```
pip install --user <package>
```

if pip complains about setuptools and/or distribute:
```
easy_install --prefix=$HOME/.local --upgrade distribute
```

using python's setup.py:
```
./setup.py install --user
```

check locally installed python packages:
```
ls -la $HOME/.local/lib/python2.7/site-packages/
```

perl cpanminus setup:
```
wget -O- http://cpanmin.us | perl - -l $HOME/perl5 App::cpanminus local::lib
eval "$(perl -I$HOME/perl5/lib/perl5 -Mlocal::lib)"
echo 'eval "$(perl -I$HOME/perl5/lib/perl5 -Mlocal::lib)"' >> ~/.bashrc
```

perl install modules:
```
cpanm Module::Name
```

autotools:
```
./configure --prefix=${HOME}
make
make install
```

cmake:
```
module load cmake
cmake -DCMAKE_INSTALL_PREFIX:PATH=$HOME  && cmake --build . --target install
```

***

# phoenix user profile setup

create ~/.about/ and change permissions:
```
cd ~
mkdir .about
chmod o+x .
chmod -R o+rX .about
```

copy three files to ~/.about/:
* `portrait.png` - photo
* `name.en` - text file containing your name
* `profile` - text file containing text you want to display about yourself

***

# new ssh key

To generate an ssh key on a new computer to be able to access the cluster, run `ssh-keygen` and follow the prompts. This will create two files on your computer - a private key in `~/.ssh/id_rsa` and a public key in `~/.ssh/id_rsa.pub`.

If it's your first time accessing phoenix, you need to send the public key to HPC admins. You can do it via command line (add your username so they know who it is for):
```
mail -s "public key for [username]" hpc_admins@nyumc.org < ~/.ssh/id_rsa.pub
```

To allow this computer to access phoenix yourself, copy the contents of `~/.ssh/id_rsa.pub` on the local computer to `~/.ssh/authorized_keys` on phoenix.

***

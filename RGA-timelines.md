# Procedure
1. For each run we produce monitoring histograms (slurm)
2. Run timeline code to produce timelines for all runs (can run interactively)

## Monitoring histograms
* https://github.com/JeffersonLab/clas12_monitoring
* `/work/clas12/kenjo/monitoring_jobs/slurm-mon12.sh -a 1-[Number of runs]`
```
#!/bin/bash
#SBATCH --ntasks=1
#SBATCH --job-name=monv50
#SBATCH --partition=production
#SBATCH --account=clas12
#SBATCH --mem-per-cpu=1000

flist=/work/clas12/kenjo/monitoring_jobs/v50.list
srun /work/clas12/kenjo/monitoring_jobs/run-mon12.sh `sed "${SLURM_ARRAY_TASK_ID}q;d" $flist`

# for 100 runs:
# -a 1-100 

```
* `/work/clas12/kenjo/monitoring_jobs/run-mon12.sh`
```
#!/usr/bin/bash

fid=`echo $@ | md5sum | cut -f1 -d\ `

rm -rf $fid
mkdir $fid
cd $fid

pwd

ln -s $@ ./

cp -L $MONDIR/run-clas12MonFarm.sh ./
cp -L $MONDIR/clas12_monitoring/target/clas12-monitoring-v0.0-alpha.jar ./

ls *.hipo > hipofiles.txt
./run-clas12MonFarm.sh hipofiles.txt
mv plots* $OUTPUTDIR

cd ..
rm -rf $fid

```

## Timeline production
* https://github.com/JeffersonLab/clas12-timeline
* Read README to learn how to run it

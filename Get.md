## FARMII Cluster Info

For help or setting up ssh, email `help@cse.ucdavis.edu`

__To Connect:__

`ssh username@farm.cse.ucdavis.edu`

__Different Cluster Nodes__

`sinfo`

__Using Screens__

- Open separate screen to work in on head:
  - `screen`
- To temporarily close a screen
    - `ctrl + a + d`
- To Re-Open a Screen
  - `screen -r`
- To Detach a screen use
  - `screen -d`
- To Exit a screen:
  - type `exit` in current screen
- To List Screens or see screen numbers and return to a screen:
    - `screen -ls`
    - `screen -r` [number]

## Copy RADSeq Raw Data

1. Copy data from Mike's drive
`cp ~millermr/UCDavis/SOMMXXX
zless SOMM065_index05`
2. Then scan for TGCAT, roughly 50 million seq, concatenate reads from each read (4million per file).
3. Copy files from specific set (i.e., split from Michelle's plates):
  4a. `du -hs *R1* | sort -h | tail -n17 | cut -f2 | sed "s/R1/R*/g" | sed "s/S/cp S/g" | sed "s/q/q ~\//g"`
4. Copy the files over `srun cp ~millermr/UCDavis/SOMM065/SOMM065_index05* ./fylf`

## Check Data and Unzip

1. Move files `mv SOMM065_index05_ACAGTG_L004_R*  ./`
2. Then see how many files exist `ls SOMM065_index05_ACAGTG_L004_R* | wc -l`
2. Unzip files, (cd to dir and) `gunzip *.gz`

## Catenate the R1s

1. Concatenate the files `srun cat *R1* > SOMM065_index05_ACAGTG_L004_R1.fastq`
2. List the R1/R2 Files `rapeek@farm:~$ ls SOMM065_index05_ACAGTG_L004_R* | wc -l`
3. Check sizes `du -hs SOMM065_index05_ACAGTG_L004_R?.fastq`

## Need BestRadSplit8 Script

1. Need `run_BestRadSplit8.sh`
2. Need Paired End RAD `BarcodeSplitListBestRadPairedEnd.pl`

## Run `BestRadSplit8`
1. Batch and run the script to split out: **`sbatch -t 24:00:00 run_BestRadSplit.sh SOMM165_R1_TTAGGG.fastq SOMM165_R3_TTAGGG.fastq ../SOMM165_TTAGGG`**
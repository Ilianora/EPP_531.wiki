## Homework 1

For this lab, we will be running fastqc on fire ant samples from Alejandra.

### Set up your homework folder

We will first `ssh` into the centaur servers and cd into the correct directory. You can check to make sure you're in the right folders using `pwd` or `ls` to see the contents within the folders.

```
ssh <yourusername>@centaur.ag.utk.edu
cd /pickett_shared/teaching/EPP531_May2022/analyses
```
Within the analyses directory, we will make a new directory for our homework assignments. 

```
mkdir <yourusername>-hw
cd <yourusername>-hw
```
To make our homework more clear, we will make a folder within this with a specific title for organization.

```
mkdir 1_fastqc_raw_data_hw1
cd 1_fastqc_raw_data_hw1
```

### Copy your files over to your directory

These files have already been added to `/pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta`. Using this path, we can copy over the files that belong to our analyses. The raw data will include several samples, so be sure to use the samples that you have been assigned for the analysis. The sample that we will be analyzing will be: SRR6922194

I checked within the folder to see how the data is set up. 
```
cd ../../raw_data/Solenopsis_invicta/
```

We should copy over the files that we want from the raw data folder. To do that, we should make sure that we are in our correct directory again.
```
cd
cd /pickett_shared/teaching/EPP531_May2022/analyses/<yourname>-hw/1_fastqc_raw_data_hw1
```
Now, let's create the soft link to the original files.
```
ln -s ../../../raw_data/Solenopsis_invicta/SRR6922194_1.fastq
```
If you want, you can check that this worked using `ls`.

### 
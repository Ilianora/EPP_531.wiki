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

### Load fastqc

Use spack to load fastqc. 

```
spack load fastqc
```
You may get an error when using spack. It looks like:

```
==> Error: `spack load` requires spack's shell support.
  
  To set up shell support, run the command below for your shell.
  
  For bash/zsh/sh:
    . /pickett_shared/spack/share/spack/setup-env.sh
  
  For csh/tcsh:
    source /pickett_shared/spack/share/spack/setup-env.csh
  
  For fish:
    source /pickett_shared/spack/share/spack/setup-env.fish
  
  Or, if you do not want to use shell support, run one of these instead:
  
      eval `spack load --sh  ` fastqc  # bash/zsh/sh
      eval `spack load --csh ` fastqc  # csh/tcsh
      eval `spack load --fish` fastqc  # fish
```

If you do, copy the correct command depending on which shell you're using and then repeat the `spack load fastqc`. For me, since I am using zsh...

```
. /pickett_shared/spack/share/spack/setup-env.sh
spack load fastqc
```
If you're uncertain if fastqc loaded, you can use the help documentation to check. If the below code does not work, try `spack load fastqc@0.11.9%gcc@8.4.1`.

```
fastqc -h
```
### Run fastqc

Now that we've confirmed out fastqc is loaded, we will make a directory for our results.

```
mkdir results
```

If you `ls` this directory, it should contain your sample and your results directory.

Now let's run fastqc.

```
fastqc -t 6 -o results SRR6922194_1.fastq
```

### Copy results over to the main folders





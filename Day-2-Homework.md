This will be the homework for May 25th, 2022

## Homework 2

We will be mapping reads to the Solenopsis genome using BWA. 

### Beginning steps...

`ssh` into centaur, and then navigate to your homework folder.

```
cd /pickett_shared/teaching/EPP531_May2022/analyses/<yourname>-hw
```

Let's make a new directory for our BWA analysis.
```
mkdir 2_bwa_hw1
cd 2_bwa_hw1
```

### Link files

Now that we have the BWA directory, we will need to create a soft link to our genome to map to. The Solenopsis reference genome has already been saved to `/pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/genome`. Check using `ls` to see if your genome properly soft linked.

```
ln -s /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/genome
ls
```
### Index the genome

We need to index the genome before we can start. We need to load BWA before we begin. We will make a directory for our indexed genome. Let's create a soft link to our indexed files.

```
spack load bwa
mkdir solenopsis_genome_index
cd solenopsis_genome_index
ln -s ../genome/UNIL_Sinv_3.0.fasta 
```
We already have the indexed files prepared for us, but in case you need to reference it in the future:

```
bwa index <genome.fasta>
```
### Run BWA

BWA will generate a SAM file. We can simultaneously convert it to a sorted BAM file using SAMtools. Let's also load that through spack. Once we do that, we will soft link the files that we want to analyze to our `2_bwa_hw1` directory. Check that your files properly linked.

```
spack load samtools@1.9
cd ..
ln -s ../1_fastqc_raw_data_hw1/*.fastq .
ls
```
We will now run BWA. Here, we will only have the forward read. 

```
bwa mem -t 6 \
genome \
SRR6922194_1.fastq \
| samtools view -bSh \
| samtools sort  \
-@ 6 \
-o SRR6922194_1_sorted.bam
```
We will now generate stats on our file.

```
samtools flagstat SRR6922194_1_sorted.bam > SRR6922194_1_sorted.stats
```
Let's investigate how many reads mapped to our file.

```
spack load bc%gcc@8.4.1
echo $(cat <trimmed_pair1.fastq> | wc -l)/2 | bc
```

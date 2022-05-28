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
ln -s ../genome/UNIL_Sinv_3.0.fasta* .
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
solenopsis_genome_index/UNIL_Sinv_3.0.fasta \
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
Let's investigate how many reads mapped to our file. Divide the number from the `cat` output with the number provided by flagstat and that will be your % mapped reads. 
```
spack load bc%gcc@8.4.1
cat SRR6922194_1.fastq | wc -l
```
Running cat on our file returned 4,403,916 for me. We will have to divide by 4 to get our actual reads, which puts out 1,100,979. Our stats file shows me that 1,079,080 were mapped. Thus, our mapped read % is 98.01%.

### Add read groups

Sometimes read groups are necessary to add for downstream analyses.

```
cd /pickett_shared/teaching/EPP531_May2022/analyses/<yourname>-hw
mkdir 3_read_groups_hw1
cd 3_read_groups_hw1
```

Soft link the sorted BAM files.
```
ln -s ../2_bwa_hw1/*bam .
```

Run command on your sample file -

```
head -n1 /pickett_shared/teaching/EPP531_May2022/analyses/<yourname>-hw/1_fastqc_raw_data_hw1/SRR6922194_1.fastq | cut -f 1 -d ' '
```

Let's load java so that we can run Picard.

```
spack load /3gzrtef
```
Now, we can run Picard.
```
java -jar /pickett_centaur/software/picard-2.27.1/picard.jar \
                AddOrReplaceReadGroups \
                I=SRR6922194_1_sorted.bam \
                O=SRR6922194_1_read_groups.bam \
                RGSM=SSRR6922194_1 \
                RGLB=SRR6922194_1 \
                RGPL=illumina \
                RGPU=@6_2307_12408_39260_forward/1
```
Now we've made our read groups! 

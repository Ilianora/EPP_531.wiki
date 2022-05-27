Homework from May 26th, 2022

For homework, we are going to run our BWA files through GATK.

### Pre-process our data

We need to combine our read groups to our BAM files.

```

```

Just as an example, you could make this into a for loop to run through several read groups to BAM files. Do not run this chunk of code unless you are running multiple samples, otherwise it'll just be pointless.

```
for f in *.bam
do
        e=$( basename $f | sed 's/_sorted.bam*//g' )
        l=$(head -n1 /pickett_shared/teaching/EPP531_May2022/raw_data/Theobroma_cacao/${e}_1.fastq | cut -f 1 -d ' ')
        echo "f $f"
        echo "e $e"
        echo "l $l"
        
	java -jar /pickett_centaur/software/picard-2.27.1/picard.jar \
		AddOrReplaceReadGroups \
		I=$f \
		O=$f.fix \
		RGSM=$e \
		RGLB=$e \
		RGPL=illumina \
		RGPU=$l
done

mv $f.fix ${e}_sorted_rg.bam

for f in `ls *_rg.bam`
do
	samtools index $f
done
```

### Create the alignment filter directory

```
mkdir 4_alignment_filter_hw1
cd 4_alignment_filter_hw1
```
We need to load Java and Samtools for this analysis if you do not have it already loaded.

```
# To load Java for Picard Tools
spack load /3gzrtef
# To load Samtools
spack load /r67soln
```

We're going to create a soft link to our BAM files containing our read groups.
```
ln -s /pickett_shared/teaching/EPP531_May2022/analyses/lavyadav/5_add_read_groups/SRR7774171_read_groups.bam .
```

Now, we can index our BAM files.
```
samtools index SRR7774171_read_groups.bam
```
We are going to add in our reference genome via soft link.
```
ln -s /pickett_shared/teaching/EPP531_May2022/reference_genome/Theobroma_cacao/Theobroma_cacao_criollo_chr.v2.0.fna
```
As a note, after this step you would usually remove duplicates. However, the sequences we are working with are from reduced representation sequencing. Thus, using GATK's MarkDuplicates command will remove the majority of our data, which will defeat the purpose of this practice exercise. However, for note, I will include the code below. If you run this code, you will notice that you will have very few variants.
```
# Do not run this chunk for this tutorial
/pickett_centaur/software/gatk-4.2.6.1/gatk MarkDuplicatesSpark \
        -I SRR7774171_read_groups.bam \
        -M SRR7774171_metrics_dup.txt \
        -O SRR7774171_sorted_dup_reads.bam
```

### Alignment metrics using Picard

```
java -jar /pickett_centaur/software/picard-2.27.1/picard.jar CollectAlignmentSummaryMetrics \
        R=Theobroma_cacao_criollo_chr.v2.0.fna \
        INPUT=SRR7774171_sorted_dup_reads.bam \
        OUTPUT=SRR7774171_alignment_metrics.txt
```

### Pre-prepare variant calling directory

We're going to make a variant calling directory where we will organize our files.
```
mkdir 5_variant_calling
cd 5_variant_calling
```


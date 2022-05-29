## Day 4 Homework

Run assigned read set through GATK HaplotypeCaller (pre-combining the samples). Continue documentation. Put your # of SNPs and # of INDELs before and after filtering in [this sheet](https://docs.google.com/spreadsheets/d/1RY3Pg278EEPyOH1yyOiZz70zv_gw2YPVS2s-ldeOUyU/edit#gid=0).

### Identify SNPs and Indels

First we will identify our raw SNPs. Then, we will count how many raw SNPs we found. For this, we found 19964 raw SNPs.

```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R UNIL_Sinv_3.0.fasta \
        -V SRR6922194_Variant_raw.vcf \
        -select-type SNP \
        -O SRR6922194_SNP_raw.vcf
grep -v "#" SRR6922194_SNP_raw.vcf | wc -l
```
Now our indels... we will run this for indels and then count our indels. In this case, the last line gives us 3174.

```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R UNIL_Sinv_3.0.fasta \
        -V SRR6922194_Variant_raw.vcf \
        -select-type INDEL \
        -O SRR6922194_Indel_raw.vcf
grep -v "#" SRR6922194_Indel_raw.vcf | wc -l
```

### Filter SNPs and Indels

After each line, we run to see the filtered SNPs and indels. Our SNPs after being filtered: 19964. Our indels after being filtered: 3174. For this case, and I've run it twice to check, my SNPs and indels were the same before and after filtering. Don't know if this is a happy accident I've made in my code, or ...?? 

```
/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R UNIL_Sinv_3.0.fasta \
        -V SRR6922194_SNP_raw.vcf \
        -O SRR6922194_SNP_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0"
grep -v "#" SRR6922194_SNP_filtered.vcf | wc -l

/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R UNIL_Sinv_3.0.fasta \
        -V SRR6922194_Indel_raw.vcf \
        -O SRR6922194_Indel_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"
grep -v "#" SRR6922194_Indel_filtered.vcf | wc -l
```

### Remove filtered SNPs and indels

```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        --exclude-filtered \
        -V SRR6922194_SNP_filtered.vcf \
        -O SRR6922194_BR_SNP_filtered.vcf

/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        --exclude-filtered \
        -V SRR6922194_Indel_filtered.vcf \
        -O SRR6922194_BR_Indel_filtered.vcf
```

### Base recalibration

```
/pickett_centaur/software/gatk-4.2.6.1/gatk BaseRecalibrator \
        -R UNIL_Sinv_3.0.fasta  \
        -I SRR6922194_1_read_groups.bam  \
        --known-sites SRR6922194_BR_SNP_filtered.vcf \
        --known-sites SRR6922194_BR_Indel_filtered.vcf \
        -O SRR6922194_Recalibration_data.table
```

### Apply base recalibration
```
/pickett_centaur/software/gatk-4.2.6.1/gatk ApplyBQSR \
        -R UNIL_Sinv_3.0.fasta \
        -I SRR6922194_1_read_groups.bam \
        -bqsr SRR6922194_Recalibration_data.table \
        -O SRR6922194_BR_reads.bam 
```

### Variant calling
```
/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R UNIL_Sinv_3.0.fasta \
        -I SRR6922194_BR_reads.bam \
        -O SRR6922194_BR_Variant_raw.g.vcf \
        -ERC GVCF
```


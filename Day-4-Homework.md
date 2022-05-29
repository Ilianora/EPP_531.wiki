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

### Joint genotyping
We do not have joint seqs to genotype here, but this code is included.
```
/pickett_centaur/software/gatk-4.2.6.1/gatk GenomicsDBImport \
         -V /pickett_shared/teaching/EPP531_May2022/analyses/mhennige-hw/5_variant_calling/SRR6922194_BR_Variant_raw.g.vcf \
         --genomicsdb-workspace-path my_database_chrUn_random \
         -L chrUn_random
```

### Genotype GVCFs

```
/pickett_centaur/software/gatk-4.2.6.1/gatk GenotypeGVCFs \
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V gendb://my_database_chrUn_random \
        -O ChrUn_random_BR_Variant_raw.vcf

```

### Merge chromosome-level VCFs using Picard tools

```
java -jar /pickett_centaur/software/picard-2.27.1/picard.jar GatherVcfs \
        I=Chr1_BR_Variant_raw.vcf \
        I=Chr2_BR_Variant_raw.vcf \
        I=Chr3_BR_Variant_raw.vcf \
        I=Chr4_BR_Variant_raw.vcf \
        I=Chr5_BR_Variant_raw.vcf \
        I=Chr6_BR_Variant_raw.vcf \
        I=Chr7_BR_Variant_raw.vcf \
        I=Chr8_BR_Variant_raw.vcf \
        I=Chr9_BR_Variant_raw.vcf \
        I=Chr10_BR_Variant_raw.vcf \
        I=ChrUn_random_BR_Variant_raw.vcf \
        O=All_merged_final.vcf
```

### Re-extract SNPs and indels

```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V All_merged_final.vcf \
        -select-type SNP \
        -O All_merged_final_SNP_raw.vcf
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V All_merged_final.vcf \
        -select-type INDEL \
        -O All_merged_final_Indels_raw.vcf
```

### Re-filter SNPs and indels
```
/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \       
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V All_merged_final_SNP_raw.vcf \
        -O All_SNP_Filtered_Final.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0"

/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \        
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V All_merged_final_Indels_raw.vcf\
        -O All_Indel_Filtered_Final.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"
```
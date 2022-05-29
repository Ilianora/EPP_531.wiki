## Homework 5

Running SNPeff!

### Set up a directory

As always, `cd` into your analyses and prepare a directory for our SNPeff analysis. In `<yourname>-hw`, follow the following code.

```
mkdir 6_snpeff
cd 6_snpeff
```
We'll have to make sure to also run the correct version of java.

```
spack load openjdk@11.0.8_10%gcc@8.4.1
```

We'll have to have our reference directory here for SNPeff and our sequences of interest. For the purpose of this course, we're only working with the base recalibrated and filtered files. 

```
ln -s ../5_variant_calling/SRR6922194_BR_SNP_filtered.vcf* .
ln -s ../5_variant_calling/SRR6922194_BR_Indels_filtered.vcf* .
java -jar /pickett_centaur/software/snpEff/snpEff.jar download -v Solenopsis_invicta
```

### Run SNPeff

If SNPeff doesn't run properly, it will spit back errors. If it doesn't say anything, the general rule of thumb is that it worked.

```
java -jar /pickett_centaur/software/snpEff/snpEff.jar eff Solenopsis_invicta -csvStats SNP_SnpEff.csv -s SNP_SnpEff.html SRR6922194_BR_SNP_filtered.vcf > SRR6922194_SNPs_snpeff.vcf
java -jar /pickett_centaur/software/snpEff/snpEff.jar eff Solenopsis_invicta -csvStats Indel_SnpEff.csv -s Indel_SnpEff.html SRR6922194_BR_Indel_filtered.vcf > SRR6922194_BR_Indels_snpeff.vcf
```

Unfortunately, we only got errors returned per line. This is, I suppose, due to the data type.


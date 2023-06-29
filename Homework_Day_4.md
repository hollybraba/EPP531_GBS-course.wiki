# GATK HaplotypeCaller
Navigate to the homework folder. 
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/hbrabazo/hbrabazo-hw/
```
#### Add read groups
We have a sorted BAM file from day 3 homework. Now we have to add read groups. A read group is typically considered a set of reads generated from a single run of a sequencing instrument. 
```
mkdir 3_add_read_groups
```
Soft link to the sorted BAM files
```
ln -s ../2_bwa/SRR6922399_sorted.bam .
```
Picard Tools is in Java.
```
spack load /3gzrtef
```
Run this command to make read groups.
```
java -jar /pickett_centaur/software/picard-2.27.1/picard.jar \
                AddOrReplaceReadGroups \
                I=SRR6922399_sorted.bam \
                O=SRR6922399_read_groups.bam \
                RGSM=SRR6922399 \
                RGLB=SRR6922399 \
                RGPL=illumina \
                RGPU=@SRR6922399.1
```
#### Prepare for alignment filtering
```
mkdir 4_alignment_filter
cd 4_alignment_filter
```
Load SAMtools
```
spack load /r67soln
```
Soft link to the BAM file from the previous step.
```
ln -s ../3_add_read_groups/SRR6922399_read_groups.bam 
```
Index that BAM file.
```
samtools index SRR6922399_read_groups.bam
```
Soft link the the reference genome as wll
```
ln -s ../../../../raw_data/Solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta
```
#### We are skipping the remove and sort duplicates step
This removed too many reads because the data is only single-end.
#### Alignment metrics with Picard
Use the BAM file with read groups and the soft linked reference genome.
```
java -jar /pickett_centaur/software/picard-2.27.1/picard.jar CollectAlignmentSummaryMetrics \
        R=UNIL_Sinv_3.0.fasta \
        INPUT=SRR6922399_read_groups.bam \
        OUTPUT=SRR6922399_Alignment_metrics.txt
```
View alignment metrics with `less`. Quit less with `q`.
```
less SRR6922399_Alignment_metrics.txt
```
### Calling variants
Make a variant calling directory.
```
mkdir 5_variant_calling
cd 5_variant_calling
```
Soft link to sorted BAM file and reference genome.
```
ln -s ../3_add_read_groups/SRR6922399_read_groups.bam 
ln -s ../../../../raw_data/Solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta
```
The reference needs to be prepared for GATK.
```
/pickett_centaur/software/gatk-4.2.6.1/gatk CreateSequenceDictionary -R UNIL_Sinv_3.0.fasta  
samtools faidx UNIL_Sinv_3.0.fasta
```
Use `screen` to run this code because it can take a long time.
```
screen -S homework
```
Load Java and SAMtools in the new screen.
```
spack load /3gzrtef
spack load /r67soln
```
#### Call variants
Call variants in the BAM file to use for "base recalibration" in the next steps.  
Need to index BAM file again. `samtools index SRR6922399_read_groups.bam `
```
/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R UNIL_Sinv_3.0.fasta \
        -I SRR6922399_read_groups.bam \
        -O SRR6922399_variant_raw.vcf
```
To leave `screen`: `ctrl+a+d`.  
To see active `screen`s: screen -ls.  
To return to `screen`: `screen -r 306579.homework`.  
It took about 3 minutes to run.
#### Extract SNPs and INDELs
Split the SNPs and INDELs into different files for processing.
```
# SNPs
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R UNIL_Sinv_3.0.fasta \
        -V SRR6922399_variant_raw.vcf \
        -select-type SNP \
        -O SRR6922399_SNP_raw.vcf

# INDELS
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R UNIL_Sinv_3.0.fasta \
        -V SRR6922399_variant_raw.vcf \
        -select-type INDEL \
        -O SRR6922399_INDEL_raw.vcf
```
Filter the SNPs and INDELs for quality. These parameters are default, as recommended by the Broad Institute. 
https://gatk.broadinstitute.org/hc/en-us/articles/360035890471-Hard-filtering-germline-short-variants
```
/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R UNIL_Sinv_3.0.fasta \
        -V SRR6922399_SNP_raw.vcf \
        -O SRR6922399_SNP_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0" \
        -filter-name "MQRankSum_filter" -filter "MQRankSum < -12.5" \
        -filter-name "ReadPosRankSum_filter" -filter "ReadPosRankSum < -8.0"


/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R UNIL_Sinv_3.0.fasta \
        -V SRR6922399_INDEL_raw.vcf \
        -O SRR6922399_INDEL_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"
```
After running the filtering step, remove the filtered variants from the VCF before base recalibration.
```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        --exclude-filtered \
        -V SRR6922399_SNP_filtered.vcf \
        -O SRR6922399_BR_SNP_filtered.vcf

/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        --exclude-filtered \
        -V SRR6922399_INDEL_filtered.vcf \
        -O SRR6922399_BR_INDEL_filtered.vcf
```
#### Base Recalibration
The errors predicted by the sequencing machine need to be removed.
```
/pickett_centaur/software/gatk-4.2.6.1/gatk BaseRecalibrator \
        -R UNIL_Sinv_3.0.fasta \
        -I SRR6922399_read_groups.bam \
        --known-sites SRR6922399_BR_SNP_filtered.vcf \
        --known-sites SRR6922399_BR_INDEL_filtered.vcf \
        -O SRR6922399_Recalibration_data.table
```
Apply recalibration.
```
/pickett_centaur/software/gatk-4.2.6.1/gatk ApplyBQSR \
        -R UNIL_Sinv_3.0.fasta \
        -I SRR6922399_read_groups.bam \
        -bqsr SRR6922399_Recalibration_data.table \
        -O SSRR6922399_BR_reads.bam 
```
Call the variants now.
```
/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R UNIL_Sinv_3.0.fasta \
        -I SSRR6922399_BR_reads.bam \
        -O SRR6922399_BR_Variant_raw.g.vcf \
        -ERC GVCF
```

# Find the number of SNPs and INDELs before and after filtering.
```
/pickett_shared/teaching/EPP531_May2022/analyses/hbrabazo/hbrabazo-hw/5_variant_calling
```
#### SNPs before filtering:  
Find what line the header for the variants is on:  
`grep -n -2 "#CHROM" SRR6922399_SNP_raw.vcf` = `247`  
Find how long the file is total:  
`wc -l SRR6922399_SNP_raw.vcf` = `14403`   
`14403 - 247 = 14156`  
#### SNPs after filtering:  
Because `_filter` shows up in the info header, we need to cut the file down first with tail, then grep for the key word, then count the length.  
SNPs removed:  
`cat SRR6922399_SNP_filtered.vcf | tail -n 14156 | grep "_filter" | wc -l` = `3119`  
SNPs remaining:  
`cat SRR6922399_SNP_filtered.vcf | tail -n 14156 | grep "PASS" | wc -l` = `11037`  

#### INDELs before filtering:  
`grep -n -2 "#CHROM" SRR6922399_INDEL_raw.vcf` = `247`  
Find how long the file is total:  
`wc -l SRR6922399_INDEL_raw.vcf` = `2424`   
`2424 - 247 = 2177`
#### INDELs after filtering:  
INDELs removed:  
`cat SRR6922399_INDEL_filtered.vcf | tail -n 2177 | grep "_filter" | wc -l` = `3`  
INDELs remaining:  
`cat SRR6922399_INDEL_filtered.vcf | tail -n 2177 | grep "PASS" | wc -l` = `2174`  

 Results | Before filtering | After filtering
---|---|---
SNPs | 14156 | 11037
INDELs | 2177 | 2174














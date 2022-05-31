# Run the Solenopsis read through SnpEff
## SnpEff
SnpEff annotates variants with gene information. This can be used to predict if a SNP is correlated with changes in protein function.  
The Solenopsis genome was already added to the SnpEff database.  
Create a directory for SnpEff.  
```
mkdir 6_SnpEff
cd 6_SnpEff
```
SnpEff uses java.
```
spack load openjdk@11.0.8_10%gcc@8.4.1
```
Run SnpEff.
```
java -jar /pickett_centaur/software/snpEff/snpEff.jar eff Solenopsis_invicta \
-csvStats SRR6922399_SNP_SnpEff.csv \
-s SRR6922399_SNP_SnpEff.html \
SRR6922399_BR_SNP_filtered.vcf > SRR6922399_SNP_snpEff.vcf

java -jar /pickett_centaur/software/snpEff/snpEff.jar eff Solenopsis_invicta \
-csvStats SRR6922399_Indel_SnpEff.csv \
-s SRR6922399_Indel_SnpEff.html \
SRR6922399_BR_INDEL_filtered.vcf > SRR6922399_Indel_snpEff.vcf
```
## SnpSift
Now run SnpSift to filter for features you're interested in.  
### SNPs
#### Find SNPs on chromosome 2:  
```
cat SRR6922399_SNP_snpEff.vcf | java -jar /pickett_centaur/software/snpEff/SnpSift.jar filter "( CHROM = 'NC_052665.1' )" > snpEffFiltered_chr2.vcf
```
#### See how many SNPs are on chromosome 2:  
Total length of document: `wc -l snpEffFiltered_chr2.vcf` = `1109`   
Start of SNPs: `grep -n -2 "#CHROM" snpEffFiltered_chr2.vcf` = `260`   
`1109` - `260` = `849` SNPs on chromosome 2.   

#### Find SNPs with high quality on chromosome 3:
```
cat SRR6922399_SNP_snpEff.vcf | java -jar /pickett_centaur/software/snpEff/SnpSift.jar filter "( QUAL > 30 ) & ( CHROM = 'NC_052666.1' )" > snpEffFiltered_qualANDchr3.vcf
```
#### See how many high quality SNPs are on chromosome 3:  
Total length of document: `wc -l snpEffFiltered_qualANDchr3.vcf` = `1155`   
Start of SNPs: `grep -n -2 "#CHROM" snpEffFiltered_qualANDchr3.vcf` = `260`   
`1155` - `260` = `895` quality SNPs on chromosome 3.  


### INDELs
#### Find INDELs on chromosome 2:  
```
cat SRR6922399_Indel_snpEff.vcf | java -jar /pickett_centaur/software/snpEff/SnpSift.jar filter "( CHROM = 'NC_052665.1' )" > indelEffFiltered_chr2.vcf
```
#### See how many INDELs are on chromosome 2:  
Total length of document: `wc -l indelEffFiltered_chr2.vcf` = `422`   
Start of INDELs: `grep -n -2 "#CHROM" indelEffFiltered_chr2.vcf` = `257`   
`422` - `257` = `165` INDELs on chromosome 2.   

#### Find INDELs with high quality on chromosome 3:
```
cat SRR6922399_Indel_snpEff.vcf | java -jar /pickett_centaur/software/snpEff/SnpSift.jar filter "( QUAL > 30 ) & ( CHROM = 'NC_052666.1' )" > indelEffFiltered_qualANDchr3.vcf
```

#### Find INDELs with high quality on chromosome 3:
```
cat SRR6922399_Indel_snpEff.vcf | java -jar /pickett_centaur/software/snpEff/SnpSift.jar filter "( QUAL > 30 ) & ( CHROM = 'NC_052666.1' )" > indelEffFiltered_qualANDchr3.vcf
```
#### See how many high quality SNPs are on chromosome 3:  
Total length of document: `wc -l indelEffFiltered_qualANDchr3.vcf` = `451`   
Start of SNPs: `grep -n -2 "#CHROM" indelEffFiltered_qualANDchr3.vcf` = `257`   
`451` - `257` = `194` quality SNPs on chromosome 3.  

# _Solenopsis invicta_ doesn't seem to have genes mapped in the SnpEff database. SnpEff won't find high impact SNPs if it doesn't have genes to find an impact on. 

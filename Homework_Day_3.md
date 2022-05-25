# Map reads to genome
Use [BWA](http://bio-bwa.sourceforge.net/bwa.shtml) to map my Solenopsis reads to the Solenopsis genome.  
#### Make a BWA directory:
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/hbrabazo/hbrabazo-hw
mkdir 2_bwa
cd 2_bwa
```
#### Link to reference genome
The Solenopsis reference genome is available here:
```
/pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/genome
```
#### Link to index files
The genome needs to be indexed before we can align to it. I need to symbolically link to the genome file from my 2_bwa analysis directory.
```
ln -s ../../../../raw_data/Solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta .
```
```
spack load bwa
bwa index UNIL_Sinv_3.0.fasta
```
It actually looked like it was already indexed, so now I'll delete my own indexed files `rm UNIL_Sinv_3.0.fasta*` and just use the ones provided.  

Make a directory to soft link to the original index files proved.  
```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
ln -s ../../../../../raw_data/Solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta*
```
#### Link to fastq file
Soft link to the .fastq file from day 2 homework.
```
ln -s ../1_fastqc_raw_data/SRR6922399_1.fastq .
```
#### Run BWA
Load SAMTools so that I can convert the BWA output from a SAM file to a BAM file.
```
spack load samtools@1.9%gcc@8.4.1
```
Now run bwa mem.
```
bwa mem -t 6 \
solenopsis_genome_index/UNIL_Sinv_3.0.fasta \
SRR6922399_1.fastq \
| samtools view -bSh \
| samtools sort  \
-@ 6 \
-o SRR6922399_sorted.bam
```
#### Generate stats with SAMtools
After that runs, generate stats on the bam file with SAMtools.
```
samtools flagstat SRR6922399_sorted.bam > SRR6922399_sorted.stats
```
Find what percentage of reads are mapped in the sample.
```
spack load bc%gcc@8.4.1
```
Number of reads in file. (Divide by 4 because it's not paired-end reads. Divide by 2 for paired-end reads (it's actually /2*2).)
```
echo $(cat SRR6922399_1.fastq | wc -l)/4 | bc
```
Output `1091567`
Divide the number provided by flagstat `1080783` by the total number of reads '1091567'. that will be your % mapped reads.  

#### Final Results
Read accession | Total # of reads | # of reads mapped | Reads mapped
----|----|----|----
SRR6922399 | 1091567 | 1080783 | 99.01206248 %





# Bonus Challenge
Bonus challenge: Write a for loop that loops over the Solenopsis read files and prints the name of the file, then the first line of each file.

```
for file in /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/*.fastq 
do 
    echo "${file##*/}"
    head -n 1 $file
done
```
`{file##*/}` was to make sure I only printed the file name, not the entire path.  
  
Example output:
```
SRR6922148_1.fastq
@5_1101_2890_1984_forward/1
SRR6922194_1.fastq
@6_2307_12408_39260_forward/1
SRR6922233_1.fastq
@6_2307_12898_39476_forward/1
SRR6922241_1.fastq
@6_2307_12951_39449_forward/1
SRR6922276_1.fastq
@6_2307_12504_39324_forward/1
SRR6922278_1.fastq
@6_2307_13087_39398_forward/1
```





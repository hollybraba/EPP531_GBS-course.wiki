# Fastqc
#### create a new directory on centaur
```
/pickett_shared/teaching/EPP531_May2022/analyses/hbrabazo/hbrabazo-hw/1_fastqc_raw_data
```
#### Symbolically link to the assigned Solenopsis read set
```
ln -s /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/SRR6922399_1.fastq
```
```
head SRR6922399_1.fastq
```
```@7_1206_12912_84695_forward/1
TGCAGATGAATGGGTACCTTCTTCACCGGAGTACTCATCTCGCCAATTCACTGTCCACGTCACTTTCACACTATTTACTCCTCGGTACTCTAAGCT
+SRR6922399.1 7_1206_12912_84695 length=96
FFFHHHGHJJJIJJEHIJJIIJJJJJJJJJJGHHJIIIJIJIJJJJJJIJJJ)7BGGGHHFHFFFFFCEECEEDEEEEDDDDDDDBDDDDDCDDDD
@7_1206_12857_84702_forward/1
TGCAGATGTCATACACGTGTGTGTACATCAGCGTTCGTAAGTTTGGAAACGTTTGCGATTTTCTAACGAGAAGTTAAGTATACCTAAAGTGTGTTT
+SRR6922399.2 7_1206_12857_84702 length=96
FFFHHHHHIJJJJJJJJHIHIHHGIJJJJJJJJJIJIIIJJFIJIJJJJJJI)8BGIGGHFHCFEEFFDDDDDACEEDEDEFFCDDDDDCC@A?CC
@7_1206_13141_84716_forward/1
TGCAGCAACGGGCGTCGCGGGAAAAGTCCCTGCGAGACAAAGATAGTATAGAGGCGATGCAGAGGTTCAATTCACTTCAGCAGACCTACAAGCTCT
```
## Run fastqc
load fastqc
```
spack load fastqc
```
In the fastqc folder, make a results folder
```
mkdir results
```
Our Solenopsis samples are only single-end reads, so we only have one file to work with.
Run fastqc on the single sample. (6 threads, output into the results file)
```
fastqc -t 6 -o results SRR6922399_1.fastq
```
#### View the output files
The output should be a .zip file and a .html output. The html output can be secure copied to my local computer and viewed. I have my files saving to: `/Users/hollybrabazon/Documents/PhD_UTK_EPP/Course_work/EPP531_GBS-Workshop`.  
Open a new terminal window and direct to saving location.  
In that terminal window run this command:  
```
scp hbrabazo@centaur.ag.utk.edu:/pickett_shared/teaching/EPP531_May2022/analyses/hbrabazo/hbrabazo-hw/1_fastqc_raw_data/results/SRR6922399_1_fastqc.html .
```
Now look at the file. The reads look pretty good!

#### Copy the files to shared folder
```
cp SRR6922399_1_fastqc* /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/fastqc/
```
The `*` captures both the .zip file and the .html file.
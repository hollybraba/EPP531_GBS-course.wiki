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
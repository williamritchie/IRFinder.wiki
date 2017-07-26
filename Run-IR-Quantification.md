Either FASTQ files or BAM files can be used by IRFinder to quantify IR.

### FASTQ Mode (default) 
```
$ bin/IRFinder -r REF/Human-hg19-release75 -d SRR900288_irfinder \    
  SRR900288_1.fastq SRR900288_2.fastq
```  

In case you want to use IRFinder to carry out the adaptor trimming and alignment, we recommend unzipping `.fastq.gz` files first.    
An example for aligning paired-end RNA-seq with adaptor trimming (two adaptors separated by space):    
```
$ bin/IRFinder -r REF/Human-hg19-release75 -d SRR900288_irfinder \    
  -a AGATCGGAAG AGATCGGAAG \    
  SRR900288_1.fastq SRR900288_2.fastq
```

An example for aligning Single-end RNA-seq with adaptor trimming:
```
$ bin/IRFinder -r REF/Human-hg19-release75 -d SRR900288_irfinder \    
  -a AGATCGGAAG \    
  SRR900288.fastq
```


### BAM Mode
```
$ bin/IRFinder -m BAM -r REF/Human-hg19-release75 -d SRR900288_irfinder \    
  Unsorted.bam
```
**WARNING:** the input BAM file under BAM mode **MUST NOT** be sorted by coordinates.    
The above results will be saved in the new folder `SRR900288_irfinder`, indicating by `-d` option.
Then run IRFinder to analyze the experiment:  

`bin/IRFinder -m BAM -r REF/Human-hg19-release75 -d SRR900288_irfinder Human_hg19_release75/Aligned.out.bam `

13. In case you want to use IRFinder to carry out the trimming and alignment, we recommend unzipping th .fastq files first.  

`$ bin/IRFinder -r REF/Human-hg19-release75 -d SRR900288_irfinder \`  
    `SRR900288_1.fastq SRR900288_2.fastq`  

````
By default if yo use IRFinder for alignment, the sequences are trimmed. It's equivalent to the option -a AGATCGGAAG in single end and -a AGATCGGAAG AGATCGGAAG
You need to specify -a off at IRFinder call if you don't want any trimming.
````



Results will be in the new folder "SRR900288_irfinder".
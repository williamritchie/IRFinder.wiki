Trim adaptor is optional. If you're going to directly apply IRFinder on FASTQ files, IRFinder will automatically trim Illumina universal adaptors as a default mode. In the case that users want to figure out what adaptor was used during library preparation or users want to trim specific adaptors other than the universal ones, the following approach can be used:

You may wish to download some sample RNA-Seq files from a public database. eg:  
`$ wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR900/SRR900288/SRR900288_1.fastq.gz`  
`$ wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR900/SRR900288/SRR900288_2.fastq.gz`

### Adaptor Auto Detection:  
`$ bin/AdaptorDetect.pl SRR900288_1.fastq.gz SRR900288_2.fastq.gz`  
In this case it should indicate successful detection of Illumina standard adaptors: AGATCGGAAG, AGATCGGAAG.

````
===SUMMARY===  
Standard Illumina TruSeq Adaptor 1 and 2 detected: AGATCGGAAG, AGATCGGAAG
````

### Adaptor Trimming:
After knowing the sequence of adaptors, users can trim adaptor using any favorite tools. IRFinder also comes with a built-in script to trim adaptors. An example to trim the adaptors detected above is shown here:

`$ bin/util/trim SRR900288_1.fastq SRR900288_2.fastq trimmed_SRR900288_1.fastq trimmed_SRR900288_2.fastq AGATCGGAAG AGATCGGAAG`

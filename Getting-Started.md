### Getting started


Additional software required:  
* STAR for aligning RNA-Seq reads to the genome. Version 2.4.0h or higher.  
* Bedtools for the initial reference build ([bedtools manual](http://bedtools.readthedocs.org/en/latest/)).  
* Standard Linux utilities also required: awk, bash, cat, cut, perl, grep, gzip, sort, wget.  

1. Log in to a suitable bioinformatics server or cluster. On non-aligned data, the minimum RAM is 48GB for the human genome. IRFinder is optimised for great speed on server grade machines. Use of IRFinder on low memory machines is possible if analysing a BAM rather than FastQ files (IRFinder -m BAM). Please note in this BAM mode, an IRFinder reference is required as well.

2. Check you have a suitable version of STAR installed:  
````
$ STAR --version  
STAR_2.4.0h1 

***WARNING*** STAR_2.4.0h or higher is required. The error "EXITING because of fatal input ERROR..." indicates STAR is installed, but the version you are running is too old.
````  

3. Check bedtools is installed:  
````
$ bedtools --version 
bedtools v2.20.1 
# the version of bedtools is not important.
````

4. Download and initiate IRFinder  
````
$wget https://github.com/williamritchie/IRFinder/archive/VERSION.tar.gz
$tar -zxvf VERSION.tar.gz
$chmod -R a+x IRFinder-VERSION/bin

***WARNING*** make sure everything under IRFinder folder `bin` and `bin/util` is executable.   
````

5. Run IRFinder with no parameters to read the available options:  
`$ bin/IRFinder`

6. Before running IR analysis, a IRFinder reference is required. It can be build in either of the following ways:  

* **Build a reference from Ensembl FTP site**  
e.g.: for Human GRCh37 (hg19): [For other species and genomes click [here](http://mimirna.centenary.org.au/irfinder/genomes.html)]  
`$ bin/IRFinder -m BuildRef -r REF/Human-hg19-release75 \`  
    `-e REF/extra-input-files/RNA.SpikeIn.ERCC.fasta.gz \`  
    `-b REF/extra-input-files/Human_hg19_wgEncodeDacMapabilityConsensusExcludable.bed.gz \`  
    `-R REF/extra-input-files/Human_hg19_nonPolyA_ROI.bed \`  
    `ftp://ftp.ensembl.org/pub/release-75/gtf/homo_sapiens/Homo_sapiens.GRCh37.75.gtf.gz`  
This will build a reference for IRFinder in REF/Human-hg19-release75, based on GRCh37 (hg19) and the Ensembl release 75 gene annotations. 

````
All potential introns are extracted from the GTF, being the region between two exons in any transcript. 
Regions covered by a gtf feature within each intron are then excluded as they are likely to confound accurate measurement of true intron level.  
For directional sequencing, only features on the same strand as the intron are excluded. For non-directional sequencing, exclusions are omnidirectional.  
Regions of poor unique mappability are determined by mapping synthetic reads to the genome. Synthetic reads are 70bp single end, stepped at 10bp across the entire reference genome. Reads uniquely mapping to the correct location are tallied. Any 70bp stretch without at least 5 unique reads is considered poorly mappable and excluded from the measurable intron area regardless of strand/direction.
````


* **Build a reference from local files**  
Otherwise, one can build reference from local files if the genome fasta file and transcriptome gtf file have already been downloaded and unzipped:
e.g.: for `downloads/Homo_sapiens.GRCh37.75.fasta` and `downloads/Homo_sapiens.GRCh37.75.gtf`
````
$mkdir REF/Human-hg19-release75                                                         #This must be a new/clean folder
$ln -s /FULL_PATH/downloads/Homo_sapiens.GRCh37.75.fasta REF/Human-hg19-release75/genome.fa        #File name MUST be "genome.fa". Case-sensitive. FULL PATH of the original file must be given to make link work.
$ln -s /FULL_PATH/downloads/Homo_sapiens.GRCh37.75.fasta REF/Human-hg19-release75/transcripts.gtf  #File name MUST be "transcripts.gtf". Case-sensitive. FULL PATH of the original file must be given to make link work.
#Alternatively, copy the fasta and gtf file into the folder also works. Again, file names must be "genome.fa" and "transcripts.gtf".
$bin/IRFinder -m BuildRefProcess -r REF/Human-hg19-release75 -e ... -b ... -R ...       #Build reference under BuildRefProcess mode
````

7. While this process occurs, you may wish to download some sample RNA-Seq files from a public database. eg:  
`$ wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR900/SRR900288/SRR900288_1.fastq.gz`  
`$ wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR900/SRR900288/SRR900288_2.fastq.gz`

8. Try the adaptor auto detection:  
`$ bin/AdaptorDetect.pl SRR900288_1.fastq.gz SRR900288_2.fastq.gz`  
In this case it should indicate successful detection of Illumina standard adaptors: AGATCGGAAG, AGATCGGAAG.

````
===SUMMARY===  
Standard Illumina TruSeq Adaptor 1 and 2 detected: AGATCGGAAG, AGATCGGAAG
````

9. Once the reference build is complete and sample fastq files are downloaded, you can choose IRFinder to trim and align the sequences, or to do it separately.  
If IRFinder is used for alignements the memory consumption may exceed 32G of memory and cause errors during execution.

In case you want IRFinder to align the sequences, please skip the steps 10-12 and go directly to step 13

10. First trim the sequences that have been observed at step 8:  
`$ bin/util/trim SRR900288_1.fastq SRR900288_2.fastq trimmed_SRR900288_1.fastq trimmed_SRR900288_2.fastq AGATCGGAAG AGATCGGAAG`

11. You can align your sequences with STAR using the reference made at step 6:  
`STAR --genomeLoad NoSharedMemory \`  
                        `--genomeDir "REF/Human-hg19-release75/STAR" \`  
                        `--outFilterMultimapNmax 1 \`  
                        `--outSAMstrandField intronMotif \`  
                        `--outFileNamePrefix "Human_hg19_release75/" \`  
                        `--outSAMunmapped None --outSAMmode NoQS \`  
                        `--outSAMtype BAM Unsorted \`  
                        `--readFilesIn "trimmed_SRR900288_1.fastq" "trimmed_SRR900288_2.fastq"`  
````
You may want to use more than a single CPU to speed the alignment. To do so, please add the option --runThreadN N  
where N is the number of desired cpu.
````

12. Then run IRFinder to analyze the experiment:  

`bin/IRFinder -m BAM -r REF/Human-hg19-release75 -d SRR900288_irfinder Human_hg19_release75/Aligned.out.bam `

13. In case you want to use IRFinder to carry out the trimming and alignment, we recommend unzipping th .fastq files first.  

`$ bin/IRFinder -r REF/Human-hg19-release75 -d SRR900288_irfinder \`  
    `SRR900288_1.fastq SRR900288_2.fastq`  

````
By default if yo use IRFinder for alignment, the sequences are trimmed. It's equivalent to the option -a AGATCGGAAG in single end and -a AGATCGGAAG AGATCGGAAG
You need to specify -a off at IRFinder call if you don't want any trimming.
````



Results will be in the new folder "SRR900288_irfinder".
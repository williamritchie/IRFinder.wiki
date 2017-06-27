# IRFinder

Access **Intron Retention Database** [here](http://mimirna.centenary.org.au/irfinder/database/)

## Detecting intron retention from RNA-Seq experiments

### Examples

Example commands and output are provided as a template for a common use case and to assist in understanding IRFinder results.

* [Example 1](http://mimirna.centenary.org.au/irfinder/example1.html): a knock-down experiment with a small number of replicates. IRFinder identifies differential intron retention.
* [Example 2](http://mimirna.centenary.org.au/irfinder/example2.html): a file incorrectly labelled as RNA-Seq. IRFinder identifies this and warns the user.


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


### What are the files in the output folder?
* WARNINGS  
this contains a list of any issues found with your input file: eg - suspected library preparation problems, or if it appears the data was not RNA-Seq at all. While not all issues can be detected, a variety of auto-detections help catch problems early.
* IRFinder-IR-nondir.txt  
the main output file listing metrics for all measured introns. This is always output whether the data be directional or non-directional RNA-Seq.
* IRFinder-IR-dir.txt  
the equivalent main output file, only output for directional RNA-Seq, with analysis completed using strand-specific detail. There is no need to tell IRFinder if your data is non-directional / first-strand / second-strand - it decides automatically and outputs the relevant analysis.

### What do the columns in the main output files mean?

The most important columns are the IRratio that measures the ratio of transcripts with retained introns and Warnings. Content of each column is listed below:   

**1st: Chromosome**  
Chromosome of the intron.  

**2nd: Start**  
1-indexed start position of the intron.  

**3rd: End**  
1-indexed end position of the intron.  

**4th: Gene Symbol/Ensembl ID/Static Warning**  
In which gene the intron locates. Static warning indicates if an annotated intron is overlapped with other features such as an alternative exon.  

**5th: Empty**  
This column is not used. Retained to maintain the first 6 columns as BED format.

**6th: Strand**  
Strand of the intron.  

**7th: ExclBases**  
This is the number of bases within the intronic region that have been excluded from the calculation of intronic coverage because of overlapping features or mapping issues.
    
**8th: Coverage**        
Ratio of bases with mapped reads.

**9th: IntronDepth**  
Depth is the number of reads that map over a given bp. IntronDepth is the median depth of the intronic region without the excluded regions. It is used to calculate the IRratio.
Excluded regions comprise ExclBases and bases with the top and bottom 30% of intronic depth.


**10-12th: Intron25/50/75Percentile**  
25th/50th/75th percentile of intronic depth.

**13th: ExonToIntronReadsLeft**   
This is the number of reads that overlap the 5' flanking exon and the intron.

**14th: ExonToIntronReadsRight**  
This is the number of reads that overlap the 3' flanking exon and the intron.

**15-16th: IntronDepthFirst/Last50bp**  
This is the depth of intron reads in the first and last 50bp of the intron. 
  
**17th: SplicesLeft**  
This is the number of reads that map the 5' flanking exon surrounding the intron and to another exon within the same gene.

**18th: SplicesRight**  
This is the number of reads that map the 3' flanking exon surrounding the intron and to another exon within the same gene.

**19th: SplicesExact**    
This is the number of reads that map across the 3' and 5' flanking exons.

**20th: IRratio**  
IRratio = IntronDepth / (max(splices right , splices left) + IntronDepth)

**21st: Warnings**  
These warn the user of potential biases to the IR calculation. Low coverage, non uniform coverage of the intron...



## Differential IR Analysis between Conditions  
There are various ways to do downstream analysis. IRFinder provides several statistical methods to achieve differential IR comparisons between conditions. They are introduced below:  
 
### Differential IR analysis without replicates via Audic and Claverie test  
Differential IR comparison between two samples/conditions without replicate can be done using the built-in script which applies Audic and Claverie test ([paper](https://www.ncbi.nlm.nih.gov/pubmed/9331369?dopt=Abstract)).  
`$ bin/analysisWithNoReplicates.pl -A KO/IRFinder-IR-dir.txt -B WT/IRFinder-IR-dir.txt > KO-vs-WT.txt`
  

### Differential IR analysis with small replicates (no more than 3) via Audic and Claverie test  
Similarly, another built-in script can take a small amount of replicates into account when applying Audic and Claverie test. Before calling the test, we need to pooled all replicates of the same condition together and measure that pooled IR. 
`Unsorted.bam` files can be found in the IRFinder output folder of each sample/replicate.  
`$ bin/IRFinder -m BAM  -r IRFINDER_REFERENCE -d pooled_WT <(samtools cat WT_replicate1/Unsorted.bam WT_replicate2/Unsorted.bam)`  
`$ bin/IRFinder -m BAM  -r IRFINDER_REFERENCE -d pooled_KO <(samtools cat KO_replicate1/Unsorted.bam KO_replicaet2/Unsorted.bam)`  

After measure the pooled IR of each condition, we can call the comparison script:  
`$ bin/analysisWithLowReplicates.pl -A pooled_KO/IRFinder-IR-dir.txt KO_replicate1/IRFinder-IR-dir.txt KO_replicate2/IRFinder-IR-dir.txt -B pooled_WT/IRFinder-IR-dir.txt WT_replicate1/IRFinder-IR-dir.txt WT_replicate2/IRFinder-IR-dir.txt > KO-vs-WT.txt` 

### Differential IR analysis with replicates via GLM-based method  
Another way to investigate differential IR between two conditions with replicates can be achieved through fitting a model of generalize linear (GLM) regression. In this way, biological replicates of each condition are REQUIRED. IRFinder carries out GLM-based analysis by passing the result to DESeq2.

Before passing the result, we need to create TWO files: 
1) A file contains paths of all the IRFinder results, say `filePaths.txt`. Each line MUST be a FULL path of a IRFinder result. The file structure looks like:    
````
/…/…/Sample1/IRFinder-IR-dir.txt  
/…/…/Sample2/IRFinder-IR-dir.txt  
/…/…/Sample3/IRFinder-IR-dir.txt  
/…/…/Sample4/IRFinder-IR-dir.txt  
````

2) A file describe the condition and/or other design of each sample, say `experiment.txt`. The first column MUST be sample names. And the order of the sample names MUST MATCH the order in “filePath.txt”. The other columns can be any information, usually those ones used to build GLM model. A file header is optional, but strongly recommended. The file structure looks like:
````
SampleNames	Condition  
Sample1	WT  
Sample2	WT  
Sample3	KO  
Sample4	KO  
````

NOTE: The following process will pair the lines in the above two files. So please make sure each line in the second file describes the same line in the first file.

After generating these two files, using `filePaths.txt` and `experiment.txt` as an example, we can passing IRFinder result to DESeq2 in R interface:

````
library(DESeq2)
source("/SOME_PATH/IRFinder/bin/DESeq2Constructor.R")  #Load IRFinder-related function

results=read.table("filePaths.txt")
paths=as.vector(results$V1)                            #file names must be saved in a vector
experiment=read.table("experiment.txt",header=T)

metaList=DESeqDataSetFromIRFinder(filePaths=paths, designMatrix=experiment, designFormula=~1)
# The above line generate a meta list contains three slots
# First slot is a DESeq2 Object that can be directly pass to DESeq2 analysis. 
# Please be aware that size factors have been set to 1 for all samples. Re-estimation of size factors is NOT recommended and is going to bias the result.
# This is because we measure IR as a ratio where size factor is the same for denominator (total splicing) and numerator (intron depth) and has been consequently cancelled out.
# Second slot is a matrix for trimmed mean of intron depth
# Third slot  is a matrix for correct splicing depth flanking introns
# We build a “null” regression model on the interception only. 
# A “real” model can be assigned either here directly, or in the downstream step. See below

dds = metaList$DESeq2Object          # Extract DESeq2 Object with normalization factors ready
design(dds) = ~Condition             # Build a formula of GLM. Can also be given when building the meta list
dds = DESeq(dds)                     # estimate parameters and fit to model
result(dds)                          # read DESeq2 manual for more details
````

### Differential IR analysis with large replicates via _t_ test  
When replicate size in each condition is large enough, the IR ratio (log transformed) distribution in each condition follows an approximate normal distribution. In that case, _t_ test can be applied to compare the difference of log-transformed IR ratio between two conditions.


## Contact  
Please feel free to ask for technical assistance, to discuss the meaning of results, or to offer suggestions for improvement.    The IRFinder tool is intended to accurately identify differential intron-retention in both small experiments and in large data processing settings. While the initial reference build may take towards 2 hours on a typical Linux server, subsequent processing of fastq files is very fast.    
Emails are welcome to Dadi Gao at: dgao2@mgh.harvard.edu
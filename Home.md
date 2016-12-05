# IRFinder

Access the database [here](http://mimirna.centenary.org.au/irfinder/database/)

## Detecting intron retention from RNA-Seq experiments.

**Examples**

Example commands and output are provided as a template for a common use case and to assist in understanding IRFinder results.

* [Example 1](http://mimirna.centenary.org.au/irfinder/example1.html): a knock-down experiment with a small number of replicates. IRFinder identifies differential intron retention.
* [Example 2](http://mimirna.centenary.org.au/irfinder/example2.html): a file incorrectly labelled as RNA-Seq. IRFinder identifies this and warns the user.


## Quick install

Additional software required:
* STAR for aligning RNA-Seq reads to the genome. Version 2.4.0h or higher.
* Bedtools for the initial reference build ([bedtools manual](http://bedtools.readthedocs.org/en/latest/)).
* Standard Linux utilities also required: awk, bash, cat, cut, perl, grep, gzip, sort, wget.

**Getting started**

1. Log in to a suitable bioinformatics server or cluster. If the reads have not been aligned, the minimum RAM is 50GB for the human genome. IRFinder is optimised for great speed on server grade machines. Use of IRFinder on low memory machines is possible if analysing a BAM rather than FastQ files (IRFinder -m BAM).

2. Check you have a suitable version of STAR installed:  
`$ STAR --version`  
`STAR_2.4.0h1`  
`# 2.4.0h or higher is required. The error "EXITING because of fatal input ERROR..." indicates STAR is  installed,`  
`# but the version you are running is too old.`  

3. Check bedtools is installed:  
`$ bedtools --version`  
`bedtools v2.20.1`  
`# the version of bedtools is not important.`  

4. Download the IRFinder package

5. Run IRFinder with no parameters to read the available options:  
`$ bin/IRFinder`

6. Build a reference - this is quick for you, but slow for the computer.
eg: for Human GRCh37 (hg19): [For other species and genomes click [here](http://mimirna.centenary.org.au/irfinder/genomes.html)]  
`$ bin/IRFinder -m BuildRef -r REF/Human-hg19-release75 \`  
    `-e REF/extra-input-files/RNA.SpikeIn.ERCC.fasta.gz \`  
    `-b REF/extra-input-files/Human_hg19_wgEncodeDacMapabilityConsensusExcludable.bed.gz \`  
    `-R REF/extra-input-files/Human_hg19_nonPolyA_ROI.bed \`  
    `ftp://ftp.ensembl.org/pub/release-75/gtf/homo_sapiens/Homo_sapiens.GRCh37.75.gtf.gz`  

This will build a reference for IRFinder in REF/Human-hg19-release75, based on GRCh37 (hg19) and the Ensembl release 75 gene annotations.

7. While this process occurs, you may wish to download some sample RNA-Seq files from a public database. eg:  
`$ wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR900/SRR900288/SRR900288_1.fastq.gz`  
`$ wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR900/SRR900288/SRR900288_2.fastq.gz`

8. Try the adaptor auto detection:  
`$ bin/AdaptorDetect.pl SRR900288_1.fastq.gz SRR900288_2.fastq.gz`  
In this case it should indicate successful detection of Illumina standard adaptors: AGATCGGAAG, AGATCGGAAG.

`===SUMMARY===`  
`Standard Illumina TruSeq Adaptor 1 and 2 detected: AGATCGGAAG, AGATCGGAAG`  

9. Once the reference build is complete and sample fastq files are downloaded, run IRFinder to analyse this paired-end experiment. We recommend unzipping the .fastq files first.  
`$ bin/IRFinder -r REF/Human-hg19-release75 -d SRR900288_irfinder \`  
    `SRR900288_1.fastq SRR900288_2.fastq`  

Results will be in the new folder "SRR900288_irfinder".


## What are the files in the output folder?
* WARNINGS  
this contains a list of any issues found with your input file: eg - suspected library preparation problems, or if it appears the data was not RNA-Seq at all. While not all issues can be detected, a variety of auto-detections help catch problems early.
* IRFinder-IR-nondir.txt  
the main output file listing metrics for all measured introns. This is always output whether the data be directional or non-directional RNA-Seq.
* IRFinder-IR-dir.txt  
the equivalent main output file, only output for directional RNA-Seq, with analysis completed using strand-specific detail. There is no need to tell IRFinder if your data is non-directional / first-strand / second-strand - it decides automatically and outputs the relevant analysis.

## What do the columns in the main output files mean ?

The most important columns are the IRratio that measures the ratio of transcripts with retained introns and Warnings.

**ExclBases**
This is the number of bases within the intronic region that have been excluded from the calculation of intronic coverage because of overlapping features or mapping issues.
    
**Coverage**        
Ratio of bases with mapped reads.

**IntronDepth**
Depth is the number of reads that map over a given bp. IntronDepth is the median depth of the intronic region without the excluded regions. It is used to calculate the IRratio.
Excluded regions comprise ExclBases and bases with the top and bottom 30% of intronic depth.


**Intron25/50/75Percentile**
25th/50th/75th percentile of intronic depth.

**ExonToIntronReadsLeft**   
This is the number of reads that overlap the 5' flanking exon and the intron.

**ExonToIntronReadsRight**
This is the number of reads that overlap the 3' flanking exon and the intron.

**IntronDepthFirst/Last50bp**
This is the depth of intron reads in the first and last 50bp of the intron. 
  
**SplicesLeft**  
This is the number of reads that map the 5' flanking exon surrounding the intron and to another exon within the same gene.

**SplicesRight**  
This is the number of reads that map the 3' flanking exon surrounding the intron and to another exon within the same gene.

**SplicesExact**    
This is the number of reads that map across the 3' and 5' flanking exons.

**IRratio** 
IRratio = IntronDepth / (max(splices right , splices left) + IntronDepth)

**Warnings**
These warn the user of potential biases to the IR calculation. Low coverage, non uniform coverage of the intron...

## Contact  
Please feel free to ask for technical assistance, to discuss the meaning of results, or to offer suggestions for improvement.    The IRFinder tool is intended to accurately identify differential intron-retention in both small experiments and in large data processing settings. While the initial reference build may take towards 2 hours on a typical Linux server, subsequent processing of fastq files is very fast.    
Emails are welcome at: william.ritchie@igf.cnrs.fr
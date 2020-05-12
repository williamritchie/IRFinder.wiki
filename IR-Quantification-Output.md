### Files in the Ouput Folder

* `IRFinder-IR-nondir.txt`      
The main output file listing metrics for all measured introns. This is always an output no matter the input data is directional or non-directional RNA-Seq.
* `IRFinder-IR-dir.txt`     
The equivalent main output file, only output for directional RNA-Seq, with analysis completed using strand-specific detail. There is no need to tell IRFinder if your data is non-directional / first-strand / second-strand - it decides automatically and outputs the relevant analysis.    
* `IRFinder-ChrCoverage.txt`    
Number of reads mapped to each of the chromosomes. The last three columns represent total number of reads, number of reads on the positive strand and number of reads on the negative strand, respectivly.    
* `IRFinder-JuncCount.txt`    
Number of reads mapped to splice junctions, in IRFinder output format. The last three columns represent total number of reads, number of reads on the positive strand and number of reads on the negative strand, respectivly.    
* `IRFinder-ROI.txt`    
Number of reads mapped to the regions of interest (ROIs), if ROIs have been provided during IRFinder reference preparation. The last three columns represent total number of reads, number of reads on the positive strand and number of reads on the negative strand, respectivly.   
* `IRFinder-SpansPoint.txt`    
Number of reads overhang splice junctions. The last three columns represent total number of reads, number of reads on the positive strand and number of reads on the negative strand, respectivly.    
* `irfinder.stderr`    
Standard error during IRFinder execution.    
* `irfinder.stdout`    
Standard output during IRFinder execution.    
* `Log.final.out`    
STAR alignment final output log file. See [STAR manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf) for details.    
* `Log.out`    
STAR execution log file. See [STAR manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf) for details.    
* `Log.progress.out`    
STAR execution progress log file. See [STAR manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf) for details.    
* `Log.std.out`    
STAR execution standard output file. See [STAR manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf) for details.    
* `SJ.out.tab`   
Number of reads mapped to splice junctions, in STAR junction output format. See [STAR manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf) for details.    
* `trim.log`    
Trimming information implemented by IRFinder.    
* `Unsorted.bam`    
BAM output for STAR alignment, sorted by read names.    
* `unsorted.frag.bam`    
BAM output for STAR alignment, sorted by read names. Same as `Unsorted.bam` but the CIGAR string column is replaced by `*` to reduce file size. You can keep either this file or the `Unsorted.bam`. But please note, some other packages might need the CIGAR string to correctly read/process BAM file.    
* `WARNINGS`      
This file records suspicious issues when quantifying IR using your input file.    

### Column Explanation for IRFinder-IR-dir.txt and IRFinder-IR-nondir.txt
**1st: Chr**  
Chromosome of the intron.  

**2nd: Start**  
0-indexed start position of the intron.  

**3rd: End**  
0-indexed coordinate indicating the end of an intronic region. Please note, the range of an intronic region is half-open, e.g.[start,end), follows the same rule of a BED format.  

**4th: Gene Symbol/Ensembl ID/Static Warning**  
In which gene the intron locates. Static warning indicates if an annotated intron is overlapped with other features such as an alternative exon.  

**5th: Null**  
This column is not used. Retained to maintain the first 6 columns as BED format.

**6th: Strand**  
Strand of the intron.  

**7th: ExcludedBases**  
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
  
**17th: SpliceLeft**  
This is the number of reads that map the 5' flanking exon surrounding the intron and to another exon within the same gene.

**18th: SpliceRight**  
This is the number of reads that map the 3' flanking exon surrounding the intron and to another exon within the same gene.

**19th: SpliceExact**    
This is the number of reads that map across the 3' and 5' flanking exons.

**20th: IRratio**  
IRratio = IntronDepth / (max(splices right , splices left) + IntronDepth)

**21st: Warnings**  
These warn the user of potential biases to the IR calculation. See below for details.


### Definition of Warinings in the Last Column of IRFinder-IR-dir.txt and IRFinder-IR-nondir.txt 
The warining tag in the 21st column is generated from the values of previous columns, and the cutoff is hard coded. Specifically,  
```
LowCover: the overall sequencing depth for an event is low. 
Judgement: (Column19 + Column9) < 10   

LowSplicing: not enough reads supporting the correct splicing.
Judgement: Column19 < 4
 
MinorIsoform: the event is not the main/most common splicing outcome among all transcripts of this gene.
Judgement: Column19 * 1.33333333 < max(Column17, Column18)
   
NonUniformIntronCover: 
Judgement: max(Column13, Column14) > Column9 + 2 && max(Column13, Column14) > Column9 * 1.5

-: no warning
Judgement: no warning tag is generated.
```
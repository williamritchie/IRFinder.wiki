### Files in the Ouput Folder

* `IRFinder-ChrCoverage.txt`    
number of reads mapped to each of the chromosomes.
* `IRFinder-IR-nondir.txt`      
the main output file listing metrics for all measured introns. This is always an output no matter the input data is directional or non-directional RNA-Seq.
* `IRFinder-IR-dir.txt`     
the equivalent main output file, only output for directional RNA-Seq, with analysis completed using strand-specific detail. There is no need to tell IRFinder if your data is non-directional / first-strand / second-strand - it decides automatically and outputs the relevant analysis.    
* `IRFinder-JuncCount.txt`    
number of reads mapped to splice junctions, in IRFinder output format.
* `IRFinder-ROI.txt`    
number of reads mapped to the regions of interest (ROIs), if ROIs have been provided during IRFinder reference preparation.    
* `IRFinder-SpansPoint.txt`    
    
* `irfinder.stderr`    
standard error during IRFinder execution.    
* `irfinder.stdout`    
standard output during IRFinder execution.    
* `Log.final.out`    
STAR alignment final output log file. See [STAR manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf) for details.    
* `Log.out`    
STAR execution log file. See [STAR manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf) for details.    
* `Log.progress.out`    
STAR execution progress log file. See [STAR manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf) for details.    
* `Log.std.out`    
STAR execution standard output file. See [STAR manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf) for details.    
* `SJ.out.tab`   
number of reads mapped to splice junctions, in STAR junction output format. See [STAR manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf) for details.    
* `trim.log`    
trimming information implemented by IRFinder.    
* `Unsorted.bam`    
BAM output for STAR alignment, sorted by read names.    
* `unsorted.frag.bam`    
BAM output for STAR alignment, sorted by read names. Same as `Unsorted.bam` but the CIGAR column is replaced by `*` to save space.     
* `WARNINGS`      
this contains a list of any issues found with your input file: eg - suspected library preparation problems, or if it appears the data was not RNA-Seq at all. While not all issues can be detected, a variety of auto-detections help catch problems early.    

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
These warn the user of potential biases to the IR calculation. Low coverage, non uniform coverage of the intron...
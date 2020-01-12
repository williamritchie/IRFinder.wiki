### Building the reference
Before running IR analysis, a IRFinder reference is required. The details of the process is described as following:    
* All potential introns are extracted from the GTF, being the region between two exons in any transcript. Regions covered by a gtf feature within each intron are then excluded as they are likely to confound accurate measurement of true intron level. 
* For directional sequencing, only features on the same strand as the intron are excluded. For non-directional sequencing, exclusions are omnidirectional. Regions of poor unique mappability are determined by mapping synthetic reads to the genome. Synthetic reads are 70bp single end, stepped at 10bp across the entire reference genome. 
* Reads uniquely mapping to the correct location are tallied. Any 70bp stretch without at least 5 unique reads is considered poorly mappable and excluded from the measurable intron area regardless of strand/direction.

Building IRFinder reference can be done in either of the following ways:  

* **Build a reference from Ensembl FTP site**  
e.g.: for Human GRCh37 (hg19): [For other species and genomes click [here](http://mimirna.centenary.org.au/irfinder/genomes.html)]  
```
$ bin/IRFinder -m BuildRef -r REF/Human-hg19-release75 \      
    -e REF/extra-input-files/RNA.SpikeIn.ERCC.fasta.gz \      
    -b REF/extra-input-files/Human_hg19_wgEncodeDacMapabilityConsensusExcludable.bed.gz \      
    -R REF/extra-input-files/Human_hg19_nonPolyA_ROI.bed \      
    ftp://ftp.ensembl.org/pub/release-75/gtf/homo_sapiens/Homo_sapiens.GRCh37.75.gtf.gz
``` 
This will build a reference for IRFinder in REF/Human-hg19-release75, based on GRCh37 (hg19) and the Ensembl release 75 gene annotations.   

* **Build a reference from local files**  
Otherwise, one can build reference from local files if the genome FASTA file and transcriptome GTF file have already been downloaded and unzipped:
e.g.: for `downloads/Homo_sapiens.GRCh37.75.fasta` and `downloads/Homo_sapiens.GRCh37.75.gtf`
````
$ mkdir REF/Human-hg19-release75                                                         #This must be a new/clean folder
$ ln -s /FULL_PATH/downloads/Homo_sapiens.GRCh37.75.fasta REF/Human-hg19-release75/genome.fa        #File name MUST be "genome.fa". Case-sensitive. FULL PATH of the original file must be given to make link work.
$ ln -s /FULL_PATH/downloads/Homo_sapiens.GRCh37.75.fasta REF/Human-hg19-release75/transcripts.gtf  #File name MUST be "transcripts.gtf". Case-sensitive. FULL PATH of the original file must be given to make link work. 
# Alternatively, copy the fasta and gtf file into the folder also works. Again, file names must be "genome.fa" and "transcripts.gtf".
$ bin/IRFinder -m BuildRefProcess -r REF/Human-hg19-release75 -e ... -b ... -R ...       #Build reference under BuildRefProcess mode
````
**WARNING: For non-Ensembl GTF annotation**    
In the last column of GTF, IRFinder expects typical Ensembl attribution tags `transcript_biotype` and `gene_biotype`, or their alternatives (supported since v1.2.3) `transcript_type` and `gene_type`. Lacking of these tags leads to empty key files in the IRFinder reference folder. **Always** check for these tags when using a non-Ensembl GTF annotation.

**WARNING: For genomes with too many contigs/scaffolds**    
IRFinder has been widely tested on common species in various research fields. However, reference preparation for (incomplete) genomes with a lot of contigs/scaffolds might fail due to the memory usage issue.    
Suggestion here is to trim the genome FASTA file according to the GTF annotation. That is, to only keep those contigs/scaffolds which are recorded in the GTF file. This is because IRFinder detects IR in the annotated introns only. Contigs/scaffolds without GTF records contain no information for IRFinder. By doing this in most cases, the total number of contigs/scaffolds to be used in IRFinder reference should be significantly reduced. However, the downside of this approach is that it might bring in false positives of uniquely mapped reads.

### Check If the Reference Building Is Successful
 
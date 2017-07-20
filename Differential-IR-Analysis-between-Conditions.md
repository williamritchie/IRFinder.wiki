There are various ways to do downstream analysis. IRFinder provides several statistical methods to achieve differential IR comparisons between conditions. They are introduced below:  

### No replicates via Audic and Claverie test  
Differential IR comparison between two samples/conditions without replicate can be done using the built-in script which applies Audic and Claverie test ([paper](https://www.ncbi.nlm.nih.gov/pubmed/9331369?dopt=Abstract)).  
`$ bin/analysisWithNoReplicates.pl -A KO/IRFinder-IR-dir.txt -B WT/IRFinder-IR-dir.txt > KO-vs-WT.txt`
  

### Small replicate size (no more than 3) via Audic and Claverie test  
Similarly, another built-in script can take a small amount of replicates into account when applying Audic and Claverie test. Before calling the test, we need to pooled all replicates of the same condition together and measure that pooled IR. 
`Unsorted.bam` files can be found in the IRFinder output folder of each sample/replicate.  
`$ bin/IRFinder -m BAM  -r IRFINDER_REFERENCE -d pooled_WT <(samtools cat WT_replicate1/Unsorted.bam WT_replicate2/Unsorted.bam)`  
`$ bin/IRFinder -m BAM  -r IRFINDER_REFERENCE -d pooled_KO <(samtools cat KO_replicate1/Unsorted.bam KO_replicaet2/Unsorted.bam)`  

After measure the pooled IR of each condition, we can call the comparison script:  
`$ bin/analysisWithLowReplicates.pl -A pooled_KO/IRFinder-IR-dir.txt KO_replicate1/IRFinder-IR-dir.txt KO_replicate2/IRFinder-IR-dir.txt -B pooled_WT/IRFinder-IR-dir.txt WT_replicate1/IRFinder-IR-dir.txt WT_replicate2/IRFinder-IR-dir.txt > KO-vs-WT.txt` 

### Large replicate size via _t_ test  
When replicate size in each condition is large enough, the IR ratio (log transformed) distribution in each condition follows an approximate normal distribution. In that case, _t_ test can be applied to compare the difference of log-transformed IR ratio between two conditions.    

### GLM-based modeling with replicates   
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

dds = metaList$DESeq2Object                       # Extract DESeq2 Object with normalization factors ready
design(dds) = ~Condition + Condition:IRFinder     # Build a formula of GLM. 
dds = DESeq(dds)                                  # estimate parameters and fit to model
res.diff <- results(dds, contrast=list("ConditionXDP.IRFinderIR","ConditionControl.IRFinderIR"))                                       # read DESeq2 manual and [here](http://rpubs.com/mikelove/ase) for more details
````
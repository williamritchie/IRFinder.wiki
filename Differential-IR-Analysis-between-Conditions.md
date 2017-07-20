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

results = read.table("filePaths.txt")
paths = as.vector(results$V1)                                            # File names must be saved in a vector
experiment = read.table("experiment.txt",header=T)
experiment$Condition=factor(experiment$Condition,levels=c("WT","KO"))    # Set WT as the baseline in the analysis

metaList=DESeqDataSetFromIRFinder(filePaths=paths, designMatrix=experiment, designFormula=~1)
# The above line generate a meta list contains three slots
# First slot is a DESeq2 Object that can be directly pass to DESeq2 analysis.  
# Second slot is a matrix for trimmed mean of intron depth
# Third slot  is a matrix for correct splicing depth flanking introns
# We build a “null” regression model on the interception only. 
# A “real” model can be assigned either here directly, or in the downstream step. See below

dds = metaList$DESeq2Object                       # Extract DESeq2 Object with normalization factors ready
colData(dds)                                      # Check design of matrix

DataFrame with 8 rows and 3 columns
    SampleNames    Condition    IRFinder
    <factor>        <factor>    <factor>
1   Sample1               WT          IR
2   Sample2               WT          IR
3   Sample3               KO          IR
4   Sample4               KO          IR
5   Sample1               WT          Splice
6   Sample2               WT          Splice
7   Sample3               KO          Splice
8   Sample4               KO          Splice

# Please note that sample sized has been doubled and one additional column "IRFinder" has been added.
# This is because IRFinder considers each sample has two sets of counts: one for reads inside intronic region and one for the sum of reads in the intronic region and reads at splice site, indicating by "IR" and "Splice" respectively.
# "IRFinder" is considered as an additional variable in the GLM model.
# Please also be aware that size factors have been set to 1 for all samples. Re-estimation of size factors is NOT recommended and is going to bias the result.
# More details at the end of the instruction.

design(dds) = ~Condition + Condition:IRFinder     # Build a formula of GLM. Read below for more details. 
dds = DESeq(dds)                                  # Estimate parameters and fit to model
resultsNames(dds)                                 # Check the actual variable name assigned by DESeq2

[1] "Intercept"                   "Condition_KO_vs_WT"   
[3] "ConditionWT.IRFinderIR" "ConditionKO.IRFinderIR" 

testIR.WT = results(dds, name = "ConditionWT.IRFinderIR")
# This tests if the number of IR reads are significantly different from the sum of normal spliced reads and intronic reads, in the WT samples.
# We might only be interested in the "log2FoldChange" column, instead of the significance.
# This is because "log2FoldChange" represents log2(number of intronic reads/the sum of normal spliced reads and intronic reads).
# It actually equals log2(IR ratio) in the WT samples.
# So the IR ratio for each intron in WT samples can be easily extracted by the following line
IRratio.WT = 2^testIR.WT$log2FoldChange    

testIR.KO = results(dds, name = "ConditionKO.IRFinderIR")
IRratio.KO = 2^testIR.KO$log2FoldChange                         # Similarly, we can get IR ratio in the KO samples

res.diff = results(dds, contrast=list("ConditionXDP.IRFinderIR","ConditionControl.IRFinderIR"))     
# This actually returns the Wald test result of each intron for differential IR analysis.
# This is because it is testing for if the two log2-transformed fold changes are different from each other of not.
# It equals to test if the log2(IRratio.WT) is the same as log2(IRratio.KO), which actually compares the IR ratio in two conditions.
````
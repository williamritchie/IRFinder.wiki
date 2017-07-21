Differential IR comparison between two samples/conditions without replicate can be done using the built-in script which applies Audic and Claverie test ([paper](https://www.ncbi.nlm.nih.gov/pubmed/9331369?dopt=Abstract)).  
```
$ bin/analysisWithNoReplicates.pl -A KO/IRFinder-IR-dir.txt \    
  -B WT/IRFinder-IR-dir.txt > KO-vs-WT.txt
```
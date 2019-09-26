IRFinder reports both STAR alignment results and IRFinder-specific results.

### IRFinder Specific Result Files

* `WARNINGS`  
this contains a list of any issues found with your input file: eg - suspected library preparation problems, or if it appears the data was not RNA-Seq at all. While not all issues can be detected, a variety of auto-detections help catch problems early.
* `IRFinder-IR-nondir.txt`  
the main output file listing metrics for all measured introns. This is always an output no matter the input data is directional or non-directional RNA-Seq.
* `IRFinder-IR-dir.txt`  
the equivalent main output file, only output for directional RNA-Seq, with analysis completed using strand-specific detail. There is no need to tell IRFinder if your data is non-directional / first-strand / second-strand - it decides automatically and outputs the relevant analysis.
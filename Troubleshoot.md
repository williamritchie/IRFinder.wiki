### System Requirements for IRFinder:  
* Linux distro (Compatibility on MacOS is NOT guaranteed. Windows is NOT supported)   
* GCC >= 4.9.0    
* GLIBC >= 2.14    
* STAR >= 2.4.0h    
* bedtools >= 2.16    
* Perl >= 5.0   
* Linux utilities: `awk`, `bash`, `cat`, `cut`, `grep`, `gzip`, `sort`, `wget`     

### Be Aware of the Following:
* After building the IR reference, please check the `IRFinder` folder under reference directory. All files inside `IRFinder` should NOT be empty. Otherwise the reference preparation step failed. Please see `Problem 1` below for details.
* When running the IR quantification step in the BAM mode, make sure your input BAM file is sorted by names instead of by coordinates.     
    
### Problem 1: Empty reference files in the `IRFinder` folder
Make sure your bedtools version is above 2.16. Also check the number of chromosomes in your reference FASTA file. IRFinder opens the temporary files as many as the amounts of chromosomes at the same time during the reference preparation stage. However, there is a limitation of how many files can be opened at once, depending on the system setup (check by `ulimit -n`). If the chromosome number was more than the system allowance, the IRFinder would fail to generate IR reference. You will need root permission to increase the system limit.    
    
### Problem 2: No Read Mapped in the BAM Mode
Please make sure your IR reference and your BAM file using the same format of chromosome identifier. Please note, Ensembl labels chromosomes as `1,2,3,....,X,Y` while UCSC labels chromosomes as `chr1,chr2,chr3,...chrX,chrY`. The two are not compatible.
    
### Problem 3: `Broken pipe   gzip -cd "$1" 29614 Segmentation fault` or `ERROR: IRFinder appears not to have completed. It appears an unknown component crashed.` 

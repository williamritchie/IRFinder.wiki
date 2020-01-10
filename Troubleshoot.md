### System Requirements for IRFinder:  
* Linux distro supported. Compatibility on MacOS is NOT guaranteed. Windows is NOT supported.   
* GCC >= 4.9.0    
* GLIBC >= 2.14    
* STAR >= 2.4.0h ([STAR releases](https://github.com/alexdobin/STAR/releases))    
* bedtools >= 2.16 ([bedtools releases](https://github.com/arq5x/bedtools2/releases))   
* Perl >= 5.0   
* Linux utilities: `awk`, `bash`, `cat`, `cut`, `grep`, `gzip`, `sort`, `wget`     

### Please be Aware of the Following:
* After building the IR reference, please check the `IRFinder` folder under reference directory. All files inside `IRFinder` should NOT be empty. Otherwise the reference preparation step failed. Please see `Problem 1` below for details.
* When running the IR quantification step in the BAM mode, make sure your input BAM file is sorted by names instead of by coordinates.     
    
### Problem 1: Empty reference files in the `IRFinder` folder


###

### Problem 1: No Read Mapped in the BAM Mode
Please make sure your IR reference and your BAM file using the same format of chromosome identifier. Please note, Ensembl labels chromosomes as `1,2,3,....,X,Y` while UCSC labels chromosomes as `chr1,chr2,chr3,...chrX,chrY`. The two are not compatible.

### 

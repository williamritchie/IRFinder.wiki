### Dependencies:  
* STAR for aligning RNA-Seq reads to the genome. Version 2.4.0h or higher.  
* Bedtools for the initial reference build ([bedtools manual](http://bedtools.readthedocs.org/en/latest/)).  
* Standard Linux utilities also required: awk, bash, cat, cut, perl, grep, gzip, sort, wget.  

### Installation [optional]:  
* In most cases, IRFinder can run out of box. No compilation and installation is needed.  
* Occasionally, a new compilation and installation can be done using the source code coming with IRFinder package. This ensures the compatibility of IRFinder and user's system environment. The source code locates at `src/irfinder` folder inside the IRFinder package. To build from source, a GCC version higher than 4.9.0 with a GLIBC version higher than 2.14 is required. The entire installation process is as simple as the following:    
```
cd src/irfinder
make
cp irfinder ../../bin/util
```
The above steps will compile a new binary `irfinder` and replace the original one coming with the package. And now IRFinder is ready to go.   



### Getting Started:  
1. Log in to a suitable bioinformatics server or cluster. On non-aligned data, the minimum RAM is 48GB for the human genome. IRFinder is optimised for great speed on server grade machines. Use of IRFinder on low memory machines is possible if analysing a BAM rather than FastQ files (IRFinder -m BAM). Please note in this BAM mode, an IRFinder reference is required as well.

2. Check GCC version:
````
$ gcc --version
gcc (GCC) 4.9.2
Copyright (C) 2014 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
````
**WARNING:** GCC 4.9.0 or higher is required for correctly compiling C++11 features.

3. Check you have a suitable version of STAR installed:   
````
$ STAR --version  
STAR_2.4.0h1 
````  
**WARNING:** STAR_2.4.0h or higher is required. The error `EXITING because of fatal input ERROR...` indicates STAR is installed, but the version you are running is too old.

4. Check bedtools is installed:  
````
$ bedtools --version 
bedtools v2.2.0
````

5. Download and initiate IRFinder (the latest IRFinder can be found [here](https://github.com/williamritchie/IRFinder/releases))
````
$wget https://github.com/williamritchie/IRFinder/archive/v1.2.3.tar.gz
$tar -zxvf v1.2.3.tar.gz
$chmod -R a+x IRFinder-1.2.3/bin
````
**WARNING:** make sure everything under IRFinder folder `bin` and `bin/util` is executable.   

6. Run IRFinder with no parameters to read the available options:  
```
$ bin/IRFinder
```

### Quick Examples for the Impatients

Example commands and output are provided as a template for a common use case and to assist in understanding IRFinder results.

* [Example 1](http://mimirna.centenary.org.au/irfinder/example1.html): a knock-down experiment with a small number of replicates. IRFinder identifies differential intron retention.
* [Example 2](http://mimirna.centenary.org.au/irfinder/example2.html): a file incorrectly labelled as RNA-Seq. IRFinder identifies this and warns the user.
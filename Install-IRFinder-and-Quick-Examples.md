### Dependencies:  
* STAR for aligning RNA-Seq reads to the genome. Version 2.4.0h or higher.  
* Bedtools for the initial reference build ([bedtools manual](http://bedtools.readthedocs.org/en/latest/)).  
* Standard Linux utilities also required: awk, bash, cat, cut, perl, grep, gzip, sort, wget.  

### Download ([Releases](https://github.com/williamritchie/IRFinder/releases))
````
$wget https://github.com/williamritchie/IRFinder/archive/v1.2.5.tar.gz
$tar -zxvf v1.2.5.tar.gz
$chmod -R a+x IRFinder-1.2.5/bin
````  

### Installation [optional]:  
* For most machines, IRFinder can run out of box.    
* Occasionally, a new compilation and installation can be done using the source code coming with IRFinder package. This ensures the compatibility of IRFinder and user's system environment. The source code locates at `src/irfinder` folder inside the IRFinder package. To build from source, a GCC version at least 4.9.0 with a GLIBC version at least 2.14 is required. The entire installation process is as simple as the following:    

```
cd src/irfinder
make
cp irfinder ../../bin/util
```
The above steps will compile a new binary `irfinder` and replace the original one coming with the package.    
IRFinder is ready to go if everything returns no error. Common failure during compiling and their work around are provided below:    
    
*Case 1*:
```
ReadBlockProcessor_CoverageBlocks.cpp:234:9: error: ‘NAN’ was not declared in this scope
```   
*Resolution*:    
`NAN` value is a built-in feature in C++11. Make sure your GCC compiler has a version at least 4.9.0 so it is compatible with C++11. Also, newer GCC should come with glibc >=2.14 which contains `math` libraries and headers. Make sure your `glibc` is >=2.14 and you can find `libm.a` in your `$LIBRARY_PATH` variable. Please note, RHEL 6.x distros may put the libs in path not normally searched, which is at `/usr/lib/x86_64-redhat-linux5E/lib64/`. If your `libm.a` is there, you have to add that path to `$LIBRARY_PATH` by `export LIBRARY_PATH=/usr/lib/x86_64-redhat-linux5E/lib64:$LIBRARY_PATH`.    
     
*Case 2*:
```
/usr/bin/ld: cannot find -lm
```   
*Resolution*:    
This is similar to the Case 1. It suggests the compiler cannot find the `math` library which has a file name `libm`. You have to locate the `libm.a` file and add its path to `$LIBRARY_PATH`. Please note, RHEL 6.x distros may put the libs in path not normally searched, which is at `/usr/lib/x86_64-redhat-linux5E/lib64/`. If your `libm.a` is there, you have to add that path to `$LIBRARY_PATH` by `export LIBRARY_PATH=/usr/lib/x86_64-redhat-linux5E/lib64:$LIBRARY_PATH`.  
    
*Case 3*:
```
/usr/bin/ld: cannot find -lm
```   
*Resolution*:    
This is similar to the Case 1. It suggests the compiler cannot find the `math` library which has a file name `libm`. You have to locate the `libm.a` file and add its path to `$LIBRARY_PATH`. Please note, RHEL 6.x distros may put the libs in path not normally searched, which is at `/usr/lib/x86_64-redhat-linux5E/lib64/`. If your `libm.a` is there, you have to add that path to `$LIBRARY_PATH` by `export LIBRARY_PATH=/usr/lib/x86_64-redhat-linux5E/lib64:$LIBRARY_PATH`.
    
### Getting Started:  
For unaligned data, IRFinder requires a minimum 48GB RAM depending on the genome size. IRFinder is optimized for great speed on server-grade machines. Use of IRFinder on low memory machines is possible if analyzing a BAM rather than FastQ files (IRFinder -m BAM). Please note in this BAM mode, an IRFinder reference is required as well.

1. Check you have a suitable version of STAR installed. A version of 2.4.0h or higher is required. If you encountered the error `EXITING because of fatal input ERROR...`, this indicates your STAR version is too old.   
````
$ STAR --version  
STAR_2.4.0h1 
````  

2. Check bedtools is installed:  
````
$ bedtools --version 
bedtools v2.2.0
````

3. Run IRFinder with no parameters to see available options:  
```
$ bin/IRFinder
```

### Quick Examples for the Impatients

Example commands and output are provided as a template for a common use case and to assist in understanding IRFinder results.

* [Example 1](http://mimirna.centenary.org.au/irfinder/example1.html): a knock-down experiment with a small number of replicates. IRFinder identifies differential intron retention.
* [Example 2](http://mimirna.centenary.org.au/irfinder/example2.html): a file incorrectly labelled as RNA-Seq. IRFinder identifies this and warns the user.
### Dependencies:  
* Linux distro (Compatibility on MacOS is NOT guaranteed. Windows is NOT supported)   
* GCC >= 4.9.0    
* GLIBC >= 2.14    
* STAR >= 2.4.0h    
* bedtools >= 2.16    
* Perl >= 5.0   
* Linux utilities: `awk`, `bash`, `cat`, `cut`, `grep`, `gzip`, `sort`, `wget`      
    
### Download ([Releases](https://github.com/williamritchie/IRFinder/releases))
```
$wget https://github.com/williamritchie/IRFinder/archive/v1.2.5.tar.gz
$tar -zxvf v1.2.5.tar.gz
```
### Assign Execution Permissions to IRFinder scripts
 

### Installation  
* On most machines, IRFinder can run out of box. You only need to give execution permissions to IRFinder scripts and you're ready to go.    
```
$chmod -R a+x IRFinder-1.2.5/bin
$chmod -R a+x IRFinder-1.2.5/bin/util
``` 
   
### Compilation [optional]   
* Occasionally, a new compilation and installation can be done using the source code coming with IRFinder package. This ensures the compatibility of IRFinder and user's system environment. The source code locates at `src/irfinder` folder inside the IRFinder package. To build from source, a GCC version at least 4.9.0 with a GLIBC version at least 2.14 is required. The entire installation process is as simple as the following:    

```
cd src/irfinder
make
cp irfinder ../../bin/util
```
The above steps will compile a new binary `irfinder` and replace the original one coming with the package.    
IRFinder is ready to go if everything returns no error. Common failure during compiling and their work around are provided below:    
    
*Error 1*:
```
ReadBlockProcessor_CoverageBlocks.cpp:234:9: error: ‘NAN’ was not declared in this scope
```   
*Solution*:    
`NAN` value is a built-in feature in C++11. Make sure your GCC compiler has a version at least 4.9.0 so it is compatible with C++11. Also, newer GCC should come with glibc >=2.14 which contains `math` libraries and headers. Make sure your `glibc` is >=2.14 and you can find `libm.a`. Please note, RHEL 6.x distros may put the libs in path not normally searched, which is at `/usr/lib/x86_64-redhat-linux5E/lib64/`. If your `libm.a` is there, you can edit the `Makefile` and change `LDFLAGS_static := -static -static-libgcc` to `LDFLAGS_static := -static -static-libgcc -L/usr/lib/x86_64-redhat-linux5E/lib64`.    
     
*Error 2*:
```
/usr/bin/ld: cannot find -lm
```   
*Solution*:    
This is similar to the Case 1. It suggests the compiler cannot find the `math` library which has a file name `libm`. You have to locate the `libm.a` file. Please note, RHEL 6.x distros may put the libs in path not normally searched, which is at `/usr/lib/x86_64-redhat-linux5E/lib64/`. If your `libm.a` is there, you can edit the `Makefile` and change `LDFLAGS_static := -static -static-libgcc` to `LDFLAGS_static := -static -static-libgcc -L/usr/lib/x86_64-redhat-linux5E/lib64`.     
    
*Error 3*:
```
clang: error: unsupported option '-fopenmp'
```   
*Solution*:    
This is more likely to happen on MacOS. Unfortunately, we don't have much experience on MacOS. The suggestion would be to use a suitable GCC compiler instead of clang (make sure GCC is used to compile instead of Clang after installing GCC).    
    
### Check If Everything Is Ready for You:  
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

We encourage you reading all the other sessions in the wiki tutorial to fully understand IRFinder. However, if you were impatient and wanted to fire away right now, you're all set to do so with the reference of the following examples.

* [Example 1](http://mimirna.centenary.org.au/irfinder/example1.html): a knock-down experiment with a small number of replicates. IRFinder identifies differential intron retention.
* [Example 2](http://mimirna.centenary.org.au/irfinder/example2.html): a file incorrectly labelled as RNA-Seq. IRFinder identifies this and warns the user.
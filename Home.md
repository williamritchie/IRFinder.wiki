# IRFinder

## Introduction to IRFinder
IRFinder, developed at the [Massachusetts General Hospital Center for Genomic Medicine](https://cgm.massgeneral.org/), the [CNRS](http://www.cnrs.com) and the [Centenary Institute](https://www.centenary.org.au), implements an end-to-end analysis of intron retention (IR) from mRNA sequencing data in multiple species. It includes alignment via the STAR algorithm, quality controls on the sample analyzed, IR detection, and quantification and statistics for comparing IR levels between multiple samples. On pre-aligned sequencing data, IRFinder can run on a desktop computer with less than 2 GB of memory and takes approximately 10 minutes to detect IR events. Because we use STAR to align reads, our end-to-end analysis with raw reads requires at least 48 GB of memory and depends mainly on STAR runtime. IRFinder was capable of estimating IR events with low coverage or low mappability as confirmed by RT-qPCR.

## Intron Retention Database: IRBase
A database of IR in over 2000 human samples is built by IRFinder and is available at [IRBase](http://mimirna.centenary.org.au/irfinder/database/)

## Cite IRFinder
IRFinder can be reference as:    
Middleton R, Gao D, Thomas A, Singh B, Au A, Wong JJ, Bomane A, Cosson B, Eyras E, Rasko JE, Ritchie W. [Genome Biol. 2017 Mar 15;18(1):51](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-017-1184-4). doi: 10.1186/s13059-017-1184-4. [PubMed PMID: 28298237](https://www-ncbi-nlm-nih-gov.ezp-prod1.hul.harvard.edu/pubmed/28298237).

## Contact Us
Please feel free to ask for technical assistance, to discuss the meaning of results, or to offer suggestions for improvement.    The IRFinder tool is intended to accurately identify differential intron-retention in both small experiments and in large data processing settings. While the initial reference build may take towards 2 hours on a typical Linux server, subsequent processing of fastq files is very fast.    
Emails are welcome to Dadi Gao at: dgao2@mgh.harvard.edu    
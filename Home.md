# Intron Retention Assessment Using IRFinder

## About IRFinder
IRFinder, developed at the [Center for Genomic Medicine of Massachusetts General Hospital](https://cgm.massgeneral.org/), the [CNRS](http://www.cnrs.com) and the [Centenary Institute](https://www.centenary.org.au), implements an end-to-end analysis of intron retention (IR) from mRNA sequencing data in multiple species.    
IRFinder includes alignment via the STAR algorithm, quality controls on the sample analyzed, IR detection, quantification and statistical comparison between multiple samples. IRFinder was capable of estimating IR events with low coverage or low mappability as confirmed by RT-qPCR.   

## Performance     
On **pre-aligned** sequencing data, IRFinder can run on a desktop computer with less than **2 GB of memory** and takes approximately **10 minutes** to detect IR events. **End-to-end analysis with raw reads** requires at least **48 GB of memory** and depends mainly on STAR runtime. 
    
## Manual Navigation
Please use the Navigation Panel on the right side of this page to consult manual.     
    
## Intron Retention Database: IRBase
[IRBase](http://mimirna.centenary.org.au/irfinder/database/) is a database for human IR inquiry and visualization, built upon IRFinder results of over 2000 public available human RNA-Seq samples.

## Cite IRFinder
IRFinder can be referenced as:    
Middleton R, Gao D, Thomas A, Singh B, Au A, Wong JJ, Bomane A, Cosson B, Eyras E, Rasko JE, Ritchie W. **IRFinder: assessing the impact of intron retention on mammalian gene expression**. [Genome Biol. 2017 Mar 15;18(1):51](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-017-1184-4). doi: 10.1186/s13059-017-1184-4. [PubMed PMID: 28298237](https://www-ncbi-nlm-nih-gov.ezp-prod1.hul.harvard.edu/pubmed/28298237).

## Contact Us
Please join the [discussion on GitHub](https://github.com/williamritchie/IRFinder/issues) to ask for technical assistance, to explore the meaning of results, or to offer suggestions for improvement.   
Direct emails can be sent to _Dadi_ _Gao_: dgao2 at mgh dot harvard dot edu    